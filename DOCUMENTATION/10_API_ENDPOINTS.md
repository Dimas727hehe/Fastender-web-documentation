# API Endpoints Reference

## Overview

All endpoints are server-rendered (no REST API). AJAX endpoints return JSON.  
Base URL: `https://yourdomain.com/` (or subdirectory)

---

## 🔄 REQUEST FLOW (Dari Browser → Controller → Database → Response)

### COMPLETE REQUEST LIFECYCLE
```
USER ACTION (klik, submit, AJAX)
       │
       ▼
BROWSER KIRIM HTTP REQUEST
       │   Method: GET/POST
       │   Headers: Cookie (session), X-CSRF-TOKEN, Content-Type
       │   Body: FormData / JSON / query params
       ▼
WEB SERVER (Apache/Nginx) → public/index.php
       │
       ▼
APP\BOOTSTRAP.PHP
       │
       ├─▶ Load .env → Env::load()
       ├─▶ Register autoloader (PSR-4 App\)
       ├─▶ Load helpers.php
       ├─▶ Bikin Container (DI) → register semua Services, Models, Controllers
       └─▶ Bikin Router → load config/routes.php
       │
       ▼
ROUTER::DISPATCH($_SERVER['REQUEST_URI'], $container)
       │
       ├─▶ Normalize path (buang base directory, .php suffix)
       ├─▶ Cari di $routes array → Dapat [Controller::class, 'method']
       ├─▶ $container->get(Controller::class) → Resolve dependencies (constructor injection)
       └─▶ $controller->method() → Jalankan action
       │
       ▼
CONTROLLER METHOD
       │
       ├─▶ requireLogin() / requirePost() / verifyCsrf() (kalau AdminController)
       ├─▶ Validasi input: Request::input(), Request::query(), Request::file()
       ├─▶ Panggil Services: Service::method() → Business logic
       │       └─▶ Services panggil Models: Model::method() → Database query
       │
       ├─▶ Kalau AJAX: $this->json([...]) → Clean JSON response (clear output buffer)
       ├─▶ Kalau Form: flashSuccess/flashError + redirect()
       └─▶ Kalau Page: $this->render() / $this->admin() → View::page() / View::admin()
       │
       ▼
VIEW RENDER
       │
       ├─▶ View::capture('pages/...', $data) → ob_start + include template
       ├─▶ Layout: layouts/main.php (customer) / layouts/admin/main.php (admin)
       └─▶ Scripts: View::capture('scripts/...', $data) → inject after footer
       │
       ▼
HTTP RESPONSE KE BROWSER
       │
       ├─▶ HTML page (kalau GET page)
       ├─▶ JSON (kalau AJAX)
       ├─▶ File download (kalau export)
       └─▶ Redirect (Location header)
```

---

## Customer Endpoints (Public)

## Customer Endpoints (Public)

### Home & Catalog

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/` | Home page with hero slider |
| GET | `/katalog` | Product catalog |
| GET | `/katalog?kategori=POLSTUFF` | Filter by category |
| GET | `/katalog?search=query` | Search products |
| GET | `/katalog?sort=price-low` | Sort products |
| GET | `/detail?id=123` | Product detail page |
| GET | `/media/product-image?id=123&idx=0` | Product image (handles data URI) |

### Cart

| Method | Endpoint | Type | Description |
|--------|----------|------|-------------|
| GET | `/keranjang` | Page | Cart page |
| POST | `/cart/add` | AJAX | Add to cart |
| POST | `/cart/update` | AJAX | Update qty / remove / clear |
| GET | `/cart/get` | AJAX | Get cart JSON |
| POST | `/cart/direct` | AJAX | Direct checkout "Pesan Sekarang" |

#### `POST /cart/add`
**Request:**
```json
{
  "product_id": 1,
  "size": "L",
  "quantity": 2,
  "color": "Hitam",
  "custom_text": "JOHN"
}
```
**Response (Success):**
```json
{
  "status": "success",
  "success": true,
  "message": "Produk berhasil ditambahkan ke keranjang",
  "cart_count": 5,
  "total_cart_items": 5,
  "product_name": "Varsity Jacket",
  "quantity_added": 2,
  "cart_total": 500000,
  "subtotal": 500000,
  "dpTotal": 250000,
  "cart": [...]
}
```

#### `POST /cart/update`
**Request (update qty):**
```json
{
  "action": "update_qty",
  "product_id": 1,
  "size": "L",
  "color": "Hitam",
  "delta": 1
}
```
**Request (remove):**
```json
{
  "action": "remove_item",
  "product_id": 1,
  "size": "L",
  "color": "Hitam"
}
```
**Request (clear):**
```json
{ "action": "clear_all" }
```

#### `POST /cart/direct`
**Request:**
```json
{
  "product_id": 1,
  "size": "L",
  "quantity": 1,
  "color": "Hitam",
  "custom_text": ""
}
```
**Response:**
```json
{
  "status": "success",
  "success": true,
  "message": "Direct checkout siap",
  "redirect": "checkout?mode=direct"
}
```

### Checkout

| Method | Endpoint | Type | Description |
|--------|----------|------|-------------|
| GET | `/checkout` | Page | Checkout form |
| GET | `/checkout?mode=direct` | Page | Direct checkout form |
| POST | `/checkout/process` | AJAX | Submit order |
| POST | `/checkout/pelunasan/process` | AJAX | Submit DP settlement |

#### `GET /checkout`
**Query Params:**
- `mode=direct` → Use direct order from session
- (default) → Use regular cart

#### `POST /checkout/process`
**Request (multipart/form-data):**
```
checkout_type: "regular" | "direct"
buyer_name: string
buyer_phone: string
buyer_email: string (required, valid email)
jurusan: string
organization: string
ship_address: string
ship_province: string
ship_city: string
ship_postal: string
ship_courier: "15000" | "18000" | "14000" | "0"
payment_scheme: "dp" | "full"
pay_method: "BCA" | "Mandiri" | "BRI" | "QRIS" | custom
bukti_pembayaran: file (JPG/PNG/PDF, max 2MB)
is_pickup_usma: "0" | "1"
notes: string
csrf_token: string
```

**Response (Success):**
```json
{
  "success": true,
  "order": {
    "id": 123,
    "order_code": "PO-20261213-ABC123",
    "due": 250000,
    "total": 515000,
    "subtotal": 500000,
    "shipping": 15000
  },
  "email_log": {
    "sent": true,
    "transport": "brevo_smtp",
    "fallback": false,
    "error": ""
  },
  "redirect": "pesanan-saya?resi=PO-20261213-ABC123"
}
```

**Response (Error):**
```json
{
  "success": false,
  "message": "Error description"
}
```

#### `POST /checkout/pelunasan/process`
**Request:**
```
resi: "PO-20261213-ABC123"
bukti_pembayaran: file
csrf_token: string
```

**Response:**
```json
{
  "success": true,
  "message": "Pelunasan berhasil dikirim, menunggu verifikasi admin",
  "redirect": "pesanan-saya?resi=PO-20261213-ABC123"
}
```

### Order Tracking

| Method | Endpoint | Type | Description |
|--------|----------|------|-------------|
| GET | `/pesanan-saya` | Page | Tracking page |
| GET | `/pesanan-saya?resi=PO-XXX` | Page | Tracking with result |

---

## Admin Endpoints (Protected)

### Authentication

| Method | Endpoint | Type | Description |
|--------|----------|------|-------------|
| GET | `/admin-login` | Page | Login form |
| POST | `/admin-login` | Form | Login submit |
| POST | `/admin/logout` | Form | Logout |
| GET | `/admin/forgot-password` | Page | Forgot password step 1 |
| POST | `/admin/forgot-password/send` | Form | Send OTP |
| GET | `/admin/forgot-password/verify` | Page | Verify OTP step 2 |
| POST | `/admin/forgot-password/verify` | Form | Verify OTP submit |
| POST | `/admin/forgot-password/reset` | Form | Reset password |

### Dashboard

| Method | Endpoint | Type | Description |
|--------|----------|------|-------------|
| GET | `/admin/dashboard` | Page | Admin dashboard |

### Orders

| Method | Endpoint | Type | Description |
|--------|----------|------|-------------|
| GET | `/admin/pesanan` | Page | Order list |
| POST | `/admin/pesanan/status` | AJAX | Update production status |
| POST | `/admin/pesanan/pembayaran` | AJAX | Update payment status |
| POST | `/admin/pesanan/hapus` | AJAX/Form | Delete single order |
| POST | `/admin/pesanan/hapus-semua` | AJAX/Form | Delete all orders |
| GET | `/admin/pesanan/ekspor` | Download | Export Excel/CSV |
| POST | `/admin/pesanan/ekspor-sheets` | AJAX | Export to Google Sheets |

#### `POST /admin/pesanan/status`
**Request:**
```
order_id: 123
production_status: "Menunggu Konfirmasi Admin" | "Diproses" | "Produksi" | "Siap Dikirim" | "Dikirim" | "Selesai" | "Dibatalkan"
csrf_token: string
```

**Response:**
```json
{
  "success": true,
  "status": "success",
  "message": "Status timeline \"PO-20261213-ABC123\" berhasil diperbarui menjadi Diproses.",
  "order_id": 123,
  "production_status": "Diproses"
}
```

#### `POST /admin/pesanan/pembayaran`
**Request:**
```
order_id: 123
payment_status: "Menunggu Verifikasi" | "DP Terverifikasi" | "Lunas" | "Ditolak"
csrf_token: string
```

#### `POST /admin/pesanan/hapus`
**Request:**
```
order_id: 123
csrf_token: string
```

#### `POST /admin/pesanan/hapus-semua`
**Request:**
```
confirm_text: "HAPUS SEMUA"
csrf_token: string
```

#### `GET /admin/pesanan/ekspor`
**Query Params:**
```
search: string
status: "all" | "Menunggu Konfirmasi Admin" | "Diproses" | ...
payment_status: "all" | "Menunggu Verifikasi" | ...
format: "excel" | "csv"
```

#### `POST /admin/pesanan/ekspor-sheets`
**Request:**
```
search: string
status: "all" | ...
payment_status: "all" | ...
redirect: "0" | "1"  (1 = direct redirect to spreadsheet)
csrf_token: string
```

**Response:**
```json
{
  "status": "success",
  "success": true,
  "count": 50,
  "message": "Data pesanan berhasil diekspor ke Google Sheets! (50 pesanan)",
  "url": "https://docs.google.com/spreadsheets/d/.../edit",
  "spreadsheet_url": "https://docs.google.com/spreadsheets/d/.../edit"
}
```

### Products

| Method | Endpoint | Type | Description |
|--------|----------|------|-------------|
| GET | `/admin/produk` | Page | Product list |
| GET | `/admin/produk/tambah` | Page | Create form |
| GET | `/admin/produk/edit?id=123` | Page | Edit form |
| POST | `/admin/produk/simpan` | AJAX | Create product |
| POST | `/admin/produk/update` | AJAX | Update product |
| POST | `/admin/produk/hapus` | AJAX | Delete product |

#### `POST /admin/produk/simpan` / `update`
**Request (multipart/form-data):**
```
edit_id: 123 (0 for create)
name: string (required)
price: integer (1-300000)
dp_price: integer (≤ price)
badge: string
icon_type: "varsity" | "hoodie" | "jas" | "kaos" | ...
description: string
specs: string (comma-separated)
sizes: string (comma-separated)
colors: string (comma-separated)
category_id: integer
category: string (fallback name match)
product_images[]: files (multiple, JPG/PNG/WEBP/GIF, max 2MB each)
existing_image_sort[]: integer array (reorder existing)
new_images_sort[]: integer array (sort new)
delete_image_ids[]: integer array (images to delete)
csrf_token: string
```

### Hero Banner

| Method | Endpoint | Type | Description |
|--------|----------|------|-------------|
| GET | `/admin/hero` | Page | Hero settings |
| POST | `/admin/hero/simpan` | AJAX | Save hero settings |

#### `POST /admin/hero/simpan`
**Request:**
```
hero_title: string
hero_badge: string
hero_countdown_label: string
hero_countdown_deadline: datetime-local
hero_description: string
hero_cta_text: string
hero_cta_link: string
hero_banner_image: file
hero_slider_images[]: files (multiple)
csrf_token: string
```

### Settings

| Method | Endpoint | Type | Description |
|--------|----------|------|-------------|
| GET | `/admin/pengaturan` | Page | Settings page |
| POST | `/admin/pengaturan/status` | AJAX | Toggle store status |
| POST | `/admin/pengaturan/simpan` | AJAX/Form | Save all settings |

#### `POST /admin/pengaturan/status`
**Request:**
```
status: "buka" | "tutup"
csrf_token: string
```

**Response:**
```json
{ "success": true, "status": "buka", "message": "Status operasional toko berhasil diperbarui!" }
```

#### `POST /admin/pengaturan/simpan`
**Request (multipart/form-data):**
```
status_toko: "buka" | "tutup"
status_toko_present: "on" (checkbox alternative)
pesan_toko_tutup: string
nomor_whatsapp: string
rekening_bca_no: string
rekening_bca_nama: string
rekening_mandiri_no: string
rekening_mandiri_nama: string
rekening_bni_no: string
rekening_bni_nama: string
rekening_bri_no: string
rekening_bri_nama: string
rekening_{custom}_no: string (dynamic)
rekening_{custom}_nama: string (dynamic)
deleted_banks[]: array of bank keys
new_bank_name: string
new_bank_no: string
new_bank_nama: string
qris_file: file (JPG/PNG/WEBP, max 5MB)
google_sheets_webhook_url: string
csrf_token: string
```

### Admin Users (Superadmin Only)

| Method | Endpoint | Type | Description |
|--------|----------|------|-------------|
| GET | `/admin/kelola-admin` | Page | List admins |
| POST | `/admin/kelola-admin/tambah` | Form | Create admin |
| POST | `/admin/kelola-admin/hapus` | Form | Delete admin |

---

## Error Response Format

### AJAX Errors
```json
{
  "success": false,
  "status": "error",
  "message": "Human-readable error message",
  "errors": { "field": "Validation error" }  // Optional
}
```

### HTTP Status Codes
| Code | Meaning |
|------|---------|
| 200 | Success |
| 400 | Bad Request (validation) |
| 401 | Unauthorized (session expired) |
| 403 | Forbidden (store closed, PO ended) |
| 404 | Not Found |
| 405 | Method Not Allowed |
| 422 | Unprocessable Entity (business rule violation) |
| 500 | Server Error |

---

## CSRF Token Handling

### Token Generation
- Generated on session start: `bin2hex(random_bytes(32))`
- Stored in session: `admin_csrf` (admin), `login_csrf`/`forgot_csrf` (auth)

### Submission Methods
1. **Form field:** `<input name="csrf_token" value="<?= $csrfToken ?>">`
2. **AJAX Header:** `X-CSRF-TOKEN: <token>`
3. **AJAX FormData:** Append `csrf_token` field

### Validation
```php
$submitted = $request->input('csrf_token', $_SERVER['HTTP_X_CSRF_TOKEN'] ?? '');
$expected = $session->get('admin_csrf', '');
if (!$expected || !$submitted || !hash_equals($expected, $submitted)) {
    // 403 Forbidden
}
```

---

## Rate Limiting (Login/OTP)

### Login
- Max 5 attempts → exponential backoff lockout
- Level 1: 5 min, Level 2: 10 min, Level 3: 20 min, ...

### OTP (Forgot Password)
- Max 5 sends per 30 min window
- 60 sec cooldown between sends
- Max 5 verify attempts → lockout
- OTP expiry: 24 hours
- One-time use (deleted after verify)

---

*API Endpoints Reference - Complete*