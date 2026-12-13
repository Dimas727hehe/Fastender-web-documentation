# Fastender Pre-Order Platform - Complete Technical Documentation

## Project Overview

**Fastender** adalah platform pre-order apparel & merchandise untuk angkatan 2026 (PBL Kelompok 6 Kreanova Tender Project). Aplikasi ini dibangun dengan **PHP murni** (tanpa framework full-stack) menggunakan arsitektur MVC sederhana dengan Dependency Injection.

---

## Tech Stack

| Layer | Technology |
|-------|------------|
| **Language** | PHP 8.1+ |
| **Database** | PostgreSQL (Supabase via Transaction Pooler) |
| **Architecture** | MVC + Service Layer + Repository Pattern |
| **DI Container** | Custom `App\Core\Container` (singleton-based) |
| **Routing** | Custom `App\Core\Router` (array-based) |
| **Session** | Custom cookie-backed session (`App\Core\Session`) |
| **Email** | PHPMailer via Brevo SMTP Relay |
| **Storage** | Supabase Storage / Local fallback |
| **Frontend** | Vanilla JS + Tailwind-like CSS utilities |
| **Charts/Export** | Google Apps Script Webhook + Excel/CSV export |

---

## Directory Structure

```
KELOMPOK6-KREANOVA-TENDER-PROJECT/
├── app/
│   ├── bootstrap.php           # Composition root (DI container setup)
│   ├── Contracts/              # Repository interfaces
│   ├── Controllers/            # 16 controllers (Customer + Admin)
│   ├── Core/                   # Framework core (Container, Router, Database, Request, Session, View)
│   ├── Helpers/                # Global helper functions
│   ├── Infrastructure/         # Storage implementations (Supabase, Local)
│   ├── Models/                 # 6 Models implementing Contracts
│   ├── Services/               # 14 Business logic services
│   ├── Views/
│   │   ├── layouts/            # Main & Admin layouts
│   │   ├── pages/              # Page templates
│   │   │   ├── admin/          # Admin pages
│   │   │   └── *.php           # Customer pages
│   │   └── scripts/            # Inline JavaScript per page
│   │       ├── admin/          # Admin page scripts
│   │       └── *.php           # Customer page scripts
├── config/
│   ├── database.php            # DB connection config
│   ├── mail.php                # Email config (Brevo SMTP)
│   ├── routes.php              # Route definitions
│   ├── sheets.php              # Google Sheets webhook config
│   └── storage.php             # Storage bucket config
├── public/
│   ├── index.php               # Entry point
│   ├── css/                    # style.css, admin.css, swiper-bundle.min.css
│   ├── js/                     # script.js, validation.js, swiper-bundle.min.js
│   └── assets/                 # Images, logos, placeholder
├── vendor/                     # Composer dependencies (PHPMailer)
└── DOCUMENTATION/              # This directory
```

---

## Application Entry Point

**`public/index.php`** - Single entry point:
```php
require_once __DIR__ . '/../app/bootstrap.php';
[$container, $router] = require __DIR__ . '/../app/bootstrap.php';
$router->dispatch($_SERVER['REQUEST_URI'], $container);
```

**Request Flow:**
1. `Router::dispatch()` normalizes URL path
2. Looks up route in `config/routes.php`
3. Resolves controller from DI Container
4. Calls controller action method
5. Controller uses Services/Models → renders View

---

## 🔄 ALUR UTAMA APLIKASI (Baby Language)

### 1. USER MASUK KE WEBSITE
```
USER buka browser → GET / 
    ↓
public/index.php (entry point)
    ↓
app/bootstrap.php → bikin Container (DI) + Router
    ↓
Router cari route di config/routes.php
    ↓
Dapat: HomeController::index
    ↓
HomeController pakai:
  - StoreService → ambil hero settings dari site_settings
  - CatalogService → ambil trending products dari ProductModel
  - StoreStatusService → cek toko buka/tutup + PO aktif
    ↓
Render: layouts/main.php → pages/home.php + scripts/home.php
    ↓
Browser terima HTML + JS
```

### 2. USER LIHAT KATALOG
```
USER buka /katalog?search=xxx&kategori=POLSTUFF&sort=price-low
    ↓
CatalogController::index()
    ↓
Ambil data:
  - ProductRepository::getList() → dari materialized view `katalog`
  - CatalogService::sort() → urutkan
  - CatalogService::buildCards() → bikin data card (gambar, badge, match kategori)
    ↓
Render: pages/catalog.php + scripts/catalog.php
    ↓
JS di browser: filter real-time, infinite scroll, klik "Tambah ke Keranjang"
```

### 3. USER TAMBAH KE KERANJANG
```
USER klik "Tambah ke Keranjang" di product detail
    ↓
JS: fetch POST /cart/add {product_id, size, qty, color, custom_text}
    ↓
CartController::add()
    ↓
Validasi product_id ada di ProductModel
    ↓
CartService::add() → simpan ke SESSION['cart'] dengan key: "{id}_{size}_{color}"
    ↓
Return JSON: cart_count, subtotal, dpTotal, cart items
    ↓
JS update badge keranjang di navbar + toast "Berhasil"
```

### 4. USER CHECKOUT
```
USER klik "Lanjut ke Pembayaran" → GET /checkout
    ↓
CheckoutController::index()
    ↓
Cek: StoreStatusService::canCheckout() → toko buka? PO aktif? cart tidak kosong?
    ↓
Ambil: cart items dari CartService::checkoutItems()
    ↓
Hitung: CheckoutService::summarize() → subtotal, dpTotal
    ↓
Filter payment methods: aktif + tidak dihapus + punya detail (atau QRIS)
    ↓
Render: pages/checkout.php + scripts/checkout.php
```

### 5. USER SUBMIT CHECKOUT (PALING PENTING)
```
USER isi form + upload bukti → klik "Konfirmasi Pesanan"
    ↓
JS: compress gambar (canvas 1200px quality 0.75) → FormData → POST /checkout/process
    ↓
CheckoutController::process()
    ↓
VALIDASI:
  - StoreStatusService::canCheckout() ✓
  - Cart tidak kosong ✓
  - Email valid ✓
  - Bukti valid (ProofUploadValidator: JPG/PNG/PDF, ≤2MB, MIME match) ✓
    ↓
PROSES ORDER (CheckoutService::createOrder):
  1. Hitung total + shipping
  2. Generate order_code: PO-YYYYMMDD-XXXXXX
  3. OrderModel::createWithItems() → TRANSAKSI DB:
     - INSERT orders (production_status='Menunggu Konfirmasi')
     - INSERT order_items
     - INSERT payment_statuses (status='Menunggu Verifikasi')
  4. Upload bukti ke Supabase: bukti_pembayaran/customer{id}/bukti_....jpg
  5. Update payment_statuses.bukti_pembayaran = URL
    ↓
KIRIM EMAIL (EmailService::sendOrderConfirmation) → Brevo SMTP
    ↓
KOSONGKAN CART (CartService::clear())
    ↓
Return JSON: {success, order_code, redirect: pesanan-saya?resi=PO-XXX}
    ↓
JS: tampil modal sukses → auto redirect ke tracking 2 detik
```

### 6. ADMIN VERIFIKASI PEMBAYARAN
```
Admin buka /admin/pesanan → lihat tabel
    ↓
Klik badge "Menunggu Verifikasi" → buka modal bukti
    ↓
Lihat gambar → pilih "DP Terverifikasi" / "Lunas" / "Ditolak" → Simpan
    ↓
AJAX POST /admin/pesanan/pembayaran {order_id, payment_status}
    ↓
AdminOrderController::updatePayment()
    ↓
OrderAdminService::verifyPayment():
  1. Update payment_statuses.status_name
  2. KALAU status IN ('Lunas','DP Terverifikasi') → AUTO update production_status = 'Diproses'
    ↓
Return JSON success → JS update badge di tabel + toast
```

### 7. ADMIN UPDATE PRODUKSI (TIMELINE)
```
Admin klik icon pensil di kolom "Status Timeline" → buka modal
    ↓
Pilih status: Menunggu Konfirmasi → Diproses → Produksi → Siap Dikirim → Dikirim → Selesai
    ↓
AJAX POST /admin/pesanan/status {order_id, production_status}
    ↓
AdminOrderController::updateStatus()
    ↓
VALIDASI: Kalau pilih "Dikirim" → HARUS payment_status = 'Lunas' (kalau DP, sisa bayar = 0)
    ↓
OrderAdminService::updateProductionStatus() → UPDATE orders
    ↓
Return JSON → JS update dot badge + label di tabel
```

### 8. USER TRACKING PESANAN
```
USER buka /pesanan-saya?resi=PO-XXX
    ↓
OrderTrackingController::index()
    ↓
OrderTrackingService::findByResi():
  1. OrderModel::findByCode() → dari view `orders_detail`
  2. OrderTimelineBuilder::build() → bikin timeline steps
  3. Hitung: estimated_delivery, can_pay_dp, remaining_dp
    ↓
Render: pages/order-tracking.php
    ↓
TIMELINE LOGIC (OrderTimelineBuilder):
  - Kalau payment_status = 'Ditolak' → 1 kotak merah "Pesanan Ditolak"
  - Kalau production_status = 'Dibatalkan' → 1 kotak merah "Pesanan Dibatalkan"
  - Normal: 6 stage → cek production_status keyword → tentukan currentIndex
  - Kalau DP belum lunas & stage Produksi → ganti jadi "Menunggu Pelunasan Sisa DP"
```

### 9. USER BAYAR SISA (PELUNASAN)
```
Di tracking page: kalau DP & belum lunas & tidak ditolak → muncul tombol "Bayar Sisa"
    ↓
Upload bukti pelunasan → POST /checkout/pelunasan/process
    ↓
CheckoutController::pelunasanProcess():
  1. Validasi: resi ada, scheme='dp', belum lunas, tidak pending pelunasan
  2. Upload ke Supabase: customer{id}/pelunasan_....jpg
  3. Append ke bukti_pembayaran (jadi 2 URL: DP + Pelunasan)
  4. Set payment_status = 'Menunggu Verifikasi'
    ↓
Admin verifikasi → jadi 'Lunas' → auto production = 'Diproses'
```

### 10. EXPORT KE GOOGLE SHEETS
```
Admin klik "Ekspor Sheets" → POST /admin/pesanan/ekspor-sheets
    ↓
AdminOrderController::exportGoogleSheets():
  1. Filter orders (search + status)
  2. Map ke 15 kolom via mapOrderToSheetRow()
  3. POST JSON ke Google Apps Script Webhook
  4. Handle redirect 301/302 manual (hosting block followlocation)
  5. Return spreadsheet URL → buka tab baru
```

---

## Routing System (`config/routes.php`)

86 routes mapped to `[Controller, action]`:

### Customer Routes (Toko)
| Path | Controller | Method |
|------|------------|--------|
| `index` | `HomeController` | `index` |
| `katalog` | `CatalogController` | `index` |
| `detail` | `ProductController` | `show` |
| `keranjang` | `CartController` | `index` |
| `cart/add` | `CartController` | `add` |
| `cart/update` | `CartController` | `update` |
| `cart/get` | `CartController` | `get` |
| `cart/direct` | `CartController` | `direct` |
| `checkout` | `CheckoutController` | `index` |
| `checkout/process` | `CheckoutController` | `process` |
| `checkout/pelunasan/process` | `CheckoutController` | `pelunasanProcess` |
| `pesanan-saya` | `OrderTrackingController` | `index` |

### Admin Auth
| Path | Controller | Method |
|------|------------|--------|
| `admin-login` | `AuthController` | `login` |
| `admin/logout` | `AuthController` | `logout` |
| `admin/forgot-password` | `AuthController` | `forgotPassword` |
| `admin/forgot-password/send` | `AuthController` | `forgotPasswordSend` |
| `admin/forgot-password/verify` | `AuthController` | `forgotPasswordVerify` |
| `admin/forgot-password/reset` | `AuthController` | `forgotPasswordReset` |

### Admin Dashboard
| Path | Controller | Method |
|------|------------|--------|
| `admin/dashboard` | `AdminDashboardController` | `index` |

### Admin Pesanan (Orders)
| Path | Controller | Method |
|------|------------|--------|
| `admin/pesanan` | `AdminOrderController` | `index` |
| `admin/pesanan/status` | `AdminOrderController` | `updateStatus` |
| `admin/pesanan/pembayaran` | `AdminOrderController` | `updatePayment` |
| `admin/pesanan/hapus` | `AdminOrderController` | `delete` |
| `admin/pesanan/hapus-semua` | `AdminOrderController` | `deleteAll` |
| `admin/pesanan/ekspor` | `AdminOrderController` | `export` |
| `admin/pesanan/ekspor-sheets` | `AdminOrderController` | `exportGoogleSheets` |

### Admin Produk (Products)
| Path | Controller | Method |
|------|------------|--------|
| `admin/produk` | `AdminProductController` | `index` |
| `admin/produk/tambah` | `AdminProductController` | `create` |
| `admin/produk/edit` | `AdminProductController` | `edit` |
| `admin/produk/update` | `AdminProductController` | `save` |
| `admin/produk/simpan` | `AdminProductController` | `save` |
| `admin/produk/hapus` | `AdminProductController` | `delete` |

### Admin Hero Banner
| Path | Controller | Method |
|------|------------|--------|
| `admin/hero` | `AdminHeroController` | `index` |
| `admin/hero/simpan` | `AdminHeroController` | `save` |

### Admin Settings
| Path | Controller | Method |
|------|------------|--------|
| `admin/pengaturan` | `AdminSettingController` | `index` |
| `admin/pengaturan/status` | `AdminSettingController` | `updateStatus` |
| `admin/pengaturan/simpan` | `AdminSettingController` | `save` |

### Admin User Management (Superadmin only)
| Path | Controller | Method |
|------|------------|--------|
| `admin/kelola-admin` | `AdminUserController` | `index` |
| `admin/kelola-admin/tambah` | `AdminUserController` | `store` |
| `admin/kelola-admin/hapus` | `AdminUserController` | `delete` |

---

## Database Schema (PostgreSQL)

### Core Tables

#### `public.orders`
```sql
id                  SERIAL PRIMARY KEY
order_code          VARCHAR(50) UNIQUE NOT NULL  -- Format: PO-YYYYMMDD-XXXXXX
customer_name       VARCHAR(255) NOT NULL
customer_phone      VARCHAR(30) NOT NULL
customer_email      VARCHAR(255)
jurusan             VARCHAR(100)
organization        VARCHAR(100)
shipping_address    TEXT
province            VARCHAR(100)
city                VARCHAR(100)
courier             VARCHAR(20)       -- '15000', '18000', '14000', '0' (pickup)
shipping_cost       INTEGER DEFAULT 0
subtotal            INTEGER NOT NULL
total_price         INTEGER NOT NULL
dp_amount           INTEGER NOT NULL
payment_method_id   INTEGER REFERENCES payment_methods(id)
production_status   VARCHAR(50) DEFAULT 'Menunggu Konfirmasi'
notes               TEXT
created_at          TIMESTAMP DEFAULT NOW()
updated_at          TIMESTAMP DEFAULT NOW()
```

#### `public.order_items`
```sql
id                  SERIAL PRIMARY KEY
order_id            INTEGER REFERENCES orders(id) ON DELETE CASCADE
product_id          INTEGER REFERENCES products(id)
product_name        VARCHAR(255) NOT NULL
size                VARCHAR(30)
color               VARCHAR(40)
custom_text         VARCHAR(120)
quantity            INTEGER NOT NULL
price               INTEGER NOT NULL
subtotal            INTEGER NOT NULL
created_at          TIMESTAMP DEFAULT NOW()
```

#### `public.payment_statuses`
```sql
order_id            INTEGER PRIMARY KEY REFERENCES orders(id) ON DELETE CASCADE
status_name         VARCHAR(50) DEFAULT 'Menunggu Verifikasi'
payment_scheme      VARCHAR(10) DEFAULT 'dp'  -- 'dp' or 'full'
total_harga         INTEGER DEFAULT 0
total_bayar         INTEGER DEFAULT 0
bukti_pembayaran    TEXT                -- Comma-separated URLs (DP, Pelunasan)
created_at          TIMESTAMP DEFAULT NOW()
updated_at          TIMESTAMP DEFAULT NOW()
```

#### `public.products`
```sql
id                  SERIAL PRIMARY KEY
category_id         INTEGER REFERENCES categories(id)
name                VARCHAR(255) NOT NULL
price               INTEGER NOT NULL
dp_price            INTEGER NOT NULL
badge               VARCHAR(50)
description         TEXT
specs               TEXT              -- Comma-separated
sizes               TEXT              -- Comma-separated
colors              TEXT              -- Comma-separated
icon_type           VARCHAR(30)       -- 'varsity', 'hoodie', etc.
created_at          TIMESTAMP DEFAULT NOW()
updated_at          TIMESTAMP DEFAULT NOW()
```

#### `public.product_images`
```sql
id                  SERIAL PRIMARY KEY
product_id          INTEGER REFERENCES products(id) ON DELETE CASCADE
image_path          TEXT NOT NULL       -- Supabase URL or local path
is_primary          BOOLEAN DEFAULT false
sort_order          INTEGER DEFAULT 0
created_at          TIMESTAMP DEFAULT NOW()
```

#### `public.categories`
```sql
id                  SERIAL PRIMARY KEY
category_name       VARCHAR(100) NOT NULL
jenis               VARCHAR(50)         -- 'POLSTUFF', 'POLNEEDS', etc.
created_at          TIMESTAMP DEFAULT NOW()
```

#### `public.site_settings` (Key-Value Store)
```sql
setting_key         VARCHAR(100) PRIMARY KEY
setting_value       TEXT
created_at          TIMESTAMP DEFAULT NOW()
updated_at          TIMESTAMP DEFAULT NOW()
```
Key settings:
- `store_status_toko` = 'buka'|'tutup'
- `hero_countdown_deadline` = ISO datetime
- `hero_slider_images` = JSON array
- `store_rekening_{bank}_no` / `_nama`
- `store_deleted_banks` = JSON array
- `google_sheets_webhook_url`
- `superadmin_reset_otp` = JSON (OTP state)

#### `public.payment_methods`
```sql
id                  SERIAL PRIMARY KEY
method_name         VARCHAR(50)         -- 'BCA', 'Mandiri', 'QRIS', etc.
details             TEXT                -- Rekening number or QRIS image URL
nama_pemilik        VARCHAR(100) DEFAULT 'Fastender Konveksi'
is_active           BOOLEAN DEFAULT true
created_at          TIMESTAMP DEFAULT NOW()
updated_at          TIMESTAMP DEFAULT NOW()
```

#### `public.admins`
```sql
id                  SERIAL PRIMARY KEY
nama                VARCHAR(100) NOT NULL
email               VARCHAR(255) UNIQUE NOT NULL
password            VARCHAR(255) NOT NULL  -- bcrypt hash
role                VARCHAR(20) DEFAULT 'admin'  -- 'admin' | 'super_admin'
created_at          TIMESTAMP DEFAULT NOW()
```

#### Materialized View: `katalog`
```sql
-- Auto-refreshed by ProductModel::refreshMaterializedView()
-- Combines products + categories + primary images + ordered quantities
```

---

## Configuration Files

### `config/database.php`
```php
return [
    'host' => Env::get('DB_HOST'),
    'port' => (int)Env::get('DB_PORT', 5432),
    'name' => Env::get('DB_NAME'),
    'user' => Env::get('DB_USER'),
    'password' => Env::get('DB_PASSWORD'),
];
```

### `config/mail.php` (Brevo SMTP)
```php
return [
    'brevo_smtp_key' => Env::get('BREVO_SMTP_KEY'),
    'brevo_smtp_host' => Env::get('BREVO_SMTP_HOST', 'smtp-relay.brevo.com'),
    'brevo_smtp_port' => (int)Env::get('BREVO_SMTP_PORT', 587),
    'brevo_smtp_username' => Env::get('BREVO_SMTP_USERNAME', 'c72f27001@smtp-brevo.com'),
    'from_address' => Env::get('MAIL_FROM_ADDRESS', 'tenderproject26@gmail.com'),
    'from_name' => Env::get('MAIL_FROM_NAME', 'Fastender'),
    'tracking_url' => Env::get('TRACKING_URL'),
    'timeout' => 10,
];
```

### `config/storage.php`
```php
return [
    'supabase' => [
        'url' => Env::get('SUPABASE_URL'),
        'service_key' => Env::get('SUPABASE_SERVICE_KEY'),
    ],
    'local_path' => PUBLIC_PATH . '/uploads',
    'local_url' => '/uploads',
    'buckets' => [
        'bukti_pembayaran' => 'bukti_pembayaran',
        'image_products' => 'image_products',
        'web_data' => 'web_data',
    ],
];
```

### `config/sheets.php`
```php
return [
    'webhook_url' => Env::get('GOOGLE_SHEETS_WEBHOOK_URL'),
    'timeout' => 45,
];
```

---

## Environment Variables (`.env`)

```env
# Database (Supabase Transaction Pooler)
DB_HOST=aws-0-ap-southeast-1.pooler.supabase.com
DB_PORT=6543
DB_NAME=postgres
DB_USER=postgres.xxxxx
DB_PASSWORD=xxxxxx

# Email (Brevo SMTP)
BREVO_SMTP_KEY=xkeysib-xxxxx
BREVO_SMTP_HOST=smtp-relay.brevo.com
BREVO_SMTP_PORT=587
BREVO_SMTP_USERNAME=c72f27001@smtp-brevo.com
MAIL_FROM_ADDRESS=tenderproject26@gmail.com
MAIL_FROM_NAME=Fastender
TRACKING_URL=https://yourdomain.com/pesanan-saya

# Supabase Storage
SUPABASE_URL=https://xxxxx.supabase.co
SUPABASE_SERVICE_KEY=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...

# Google Sheets
GOOGLE_SHEETS_WEBHOOK_URL=https://script.google.com/macros/s/xxxx/exec

# Security
SUPABASE_JWT_SECRET=your-secret-key-for-session-cookie-signing
APP_DEBUG=false
```

---

## Key Architectural Patterns

### 1. Dependency Injection Container
- **`App\Core\Container`** - Singleton-based DI
- All services/controllers registered in `app/bootstrap.php`
- Interfaces → Implementations bound at composition root

### 2. Repository Pattern
- **Contracts** in `app/Contracts/` define interfaces
- **Models** in `app/Models/` implement interfaces
- Controllers depend on interfaces, not concrete classes

### 3. Service Layer
- Business logic extracted to **Services** (`app/Services/`)
- Controllers are thin - only handle HTTP, validation, response
- Services are stateless, single-responsibility

### 4. Controller Base Classes
- `Controller` - Base for customer controllers
- `AdminController` - Extends Controller, adds auth guard, CSRF, flash messages

### 5. View Rendering
- `View::page()` - Customer layout (layouts/main.php)
- `View::admin()` - Admin layout (layouts/admin/main.php)
- `View::standalone()` - No layout (login pages)
- Scripts injected via `$scriptsHtml` after footer

### 6. Session Management
- Custom `Session` class with signed cookie backup
- Cart & direct order stored in session
- Flash messages for redirects
- CSRF tokens per session

### 7. File Storage Abstraction
- `FileStorageInterface` with `SupabaseStorage` / `LocalStorage`
- Upload returns public URL
- Used for: payment proofs, product images, QRIS, hero banners

---

## Security Features

1. **CSRF Protection** - Per-session tokens, validated on all POST
2. **SQL Injection Prevention** - All queries use prepared statements
3. **XSS Prevention** - `htmlspecialchars()` on all output, `sanitize()` helper
4. **File Upload Validation** - MIME type detection via magic bytes, extension whitelist, 2MB limit
5. **Password Hashing** - bcrypt via `password_hash()` / `password_verify()`
6. **Session Security** - HttpOnly, Secure, SameSite=Lax cookies; signed cookie payload
7. **Rate Limiting** - Login/OTP attempts with exponential backoff
8. **Formula Injection Prevention** - CSV/Excel export sanitizes `=`, `+`, `-`, `@` prefixes
9. **SSL Verification** - cURL with CA bundle for Google Apps Script

---

## File Upload Flow

### Payment Proof (Checkout)
1. User selects file → `ProofUploadValidator::validate()` checks MIME, size, extension
2. `CheckoutService::createOrder()` uploads to `bukti_pembayaran/customer{orderId}/`
3. Filename: `bukti_YYYYMMDDHHMMSS_XXXXXX.jpg`
4. Updates `payment_statuses.bukti_pembayaran` with Supabase public URL

### Pelunasan (DP Settlement)
1. User uploads on `pesanan-saya` page
2. `CheckoutController::pelunasanProcess()` validates, uploads to same folder
3. Filename: `pelunasan_YYYYMMDDHHMMSS_XXXXXX.jpg`
4. Appends to existing `bukti_pembayaran` (comma-separated)

### Product Images (Admin)
1. Admin uploads multiple images in product form
2. `AdminProductController::handleUploadedImages()` uploads to `image_products/produk{id}/`
3. Filename: `prod_YYYYMMDDHHMMSS_XXXXXX.jpg`
4. Stores in `product_images` table with sort_order, is_primary

### QRIS Image (Settings)
1. Admin uploads in settings page
2. `AdminSettingController::save()` uploads to `web_data/qris/`
3. Filename: `qris_YYYYMMDDHHMMSS_XXX.jpg`
4. Updates `store_qris_image` setting + syncs to `payment_methods` table

---

## Email System

### Order Confirmation Email
- **Trigger**: Successful checkout (`CheckoutController::process()`)
- **Transport**: Brevo SMTP Relay (port 587, STARTTLS)
- **Template**: HTML + Plain text (responsive, Fastender branding)
- **Content**: Order code, items, totals, payment info, tracking link
- **Tracking**: Logs transport (brevo_smtp), fallback status, errors

### Superadmin OTP Email
- **Trigger**: Forgot password flow (`AuthController::forgotPasswordSend()`)
- **Content**: 6-digit OTP, 24h expiry, security warnings
- **Rate Limits**: 5 sends/30min, 5 attempts, 60s cooldown, exponential backoff lockout

---

## Google Sheets Export

### `AdminOrderController::exportGoogleSheets()`
1. Filters orders by search + status
2. Maps to 15-column format
3. POSTs JSON to Google Apps Script Webhook
4. Handles 301/302 redirects manually (hosting restriction)
5. Returns spreadsheet URL for new tab redirect

### Column Format (15 cols)
1. Tanggal order
2. Nama Pembeli
3. No. HP
4. Pengiriman
5. Alamat
6. Tempat COD
7. Kode Barang
8. Size
9. Jumlah
10. Total
11. DP
12. Lunas
13. Bukti Pembayaran DP
14. Bukti Pembayaran Lunas
15. Status

### Local Export (Excel/CSV)
- `AdminOrderController::export()` generates HTML table (Excel) or CSV with BOM
- Same 15-column format
- Formula injection prevention on all text cells

---

## Production Status Flow (7 Stages)

```
AdminOrderController::PRODUCTION_STATUSES:
0. Menunggu Konfirmasi     (default new order)
1. Diproses                (auto-set when payment verified: DP Terverifikasi/Lunas)
2. Produksi
3. Siap Dikirim
4. Dikirim                 (requires Lunas payment)
5. Selesai
6. Dibatalkan              (terminal - shows single red box in timeline)
```

### Business Rules
- **Auto-transition**: Payment verified → `Diproses` (via `OrderAdminService::verifyPayment()`)
- **Shipping Gate**: Cannot set `Dikirim` unless `payment_status = 'Lunas'`
- **Terminal States**: `Ditolak` (payment) or `Dibatalkan` (admin) → single red timeline box
- **DP Unpaid**: Stage 2 becomes "Menunggu Pelunasan Sisa DP"

### Timeline Display (`OrderTimelineBuilder`)
- Normal orders: 6-stage progression with checkmarks
- `Ditolak`: Single "Pesanan Ditolak" box (red X, red border)
- `Dibatalkan`: Single "Pesanan Dibatalkan" box (red X, red border)
- Current stage: Blue dot, pending: gray dot, done: green checkmark

---

## Payment Status Flow (4 Statuses)

```
AdminOrderController::PAYMENT_STATUSES:
0. Menunggu Verifikasi    (default new order)
1. DP Terverifikasi       (admin verifies DP proof)
2. Lunas                  (full payment or DP + pelunasan verified)
3. Ditolak                (admin rejects proof - terminal)
```

### Payment Schemes
- **DP (50%)**: `dp_amount = sum(dp_price * qty) + shipping`
- **Full (100%)**: `dp_amount = total_price`

### Pelunasan Flow
1. Customer sees "Bayar Sisa" button on tracking page (if DP, not Lunas, not rejected)
2. Uploads pelunasan proof → `CheckoutController::pelunasanProcess()`
3. Appends to `bukti_pembayaran`, sets status `Menunggu Verifikasi`
4. Admin verifies → `Lunas` → auto `Diproses` production

---

## Store Status Logic (`StoreStatusService`)

| Check | Logic |
|-------|-------|
| `isStoreOpen()` | `store_status_toko === 'buka'` |
| `isPreOrderActive()` | `now < hero_countdown_deadline` (or true if no deadline) |
| `canCheckout()` | `isStoreOpen() && isPreOrderActive() && hasItems` |
| `getCheckoutButtonLabel()` | Dynamic label based on status |
| `isBuyNowDisabled()` | `!isStoreOpen() || !isPreOrderActive()` |

---

## Cart System (`CartService`)

### Regular Cart (keranjang)
- Key: `{product_id}_{size}_{color}`
- Stores: product_id, name, price, dp_price, image, size, color, custom_text, qty
- Session key: `cart`

### Direct Order ("Pesan Sekarang")
- Single item bypassing cart
- Session key: `direct_order`
- Used for immediate checkout from product detail

### Checkout Items Resolution
```php
checkoutItems('direct') → [direct_order] if exists
checkoutItems('regular') → cart items
```

---

## Product Catalog

### Categories
- **POLSTUFF**: Kaos, Keychain, Totebag, Sticker
- **POLNEEDS**: Workshirt, Jas almamater, Jas Lab

### Sorting Options
- `popular` (default) - by ID desc (newest first)
- `price-low` - ascending
- `price-high` - descending

### Image Handling
- Multiple images per product in `product_images` table
- Primary image marked with `is_primary = true`
- Sort order via `sort_order` column
- Fallback to `assets/images/placeholder.jpg`
- Materialized view `katalog` refreshed on every product change

---

## Admin Features

### Dashboard Metrics (`AdminDashboardService`)
- `total_orders` - count all orders
- `total_value` - sum of total_price where paid (Lunas/DP Terverifikasi)
- `in_production_pcs` - qty in Diproses/Produksi + Menunggu Konfirmasi
- `completed_orders` - count where completed (Siap Dikirim/Dikirim/Selesai) AND paid
- `recent` - latest 5 orders

### Order Management
- Search by resi/nama/produk/phone
- Filter by production status + payment status
- Inline status update modals (Payment + Production)
- Delete single / Delete all (with file cleanup)
- Export Excel/CSV/Google Sheets

### Product Management
- CRUD with multi-image upload
- Drag-drop reorder images
- Set primary image
- Delete protection if has order_items
- Auto-refresh materialized view

### Settings Management
- Store status (buka/tutup) + custom closed message
- WhatsApp number (auto-normalize to 62 format)
- Bank accounts (BCA, Mandiri, BNI, BRI + custom)
- Delete banks (marks inactive in payment_methods)
- QRIS image upload
- Google Sheets webhook URL
- Hero banner (title, badge, countdown, description, CTA, slider images)

### User Management (Superadmin)
- List admins
- Add new admin (email, password, role)
- Delete admin

---

## Helper Functions (`app/Helpers/helpers.php`)

Key helpers:
- `appUrl($path)` - Generate full URL with base path
- `appBaseUrl()` - Get base URL
- `uploadUrl($path)` - Convert storage path to public URL
- `formatRupiah($amount)` - Format as "Rp X.XXX"
- `formatWibDateTime($datetime)` - Format as "d M Y, H:i WIB"
- `sanitize($input)` - Strip tags, trim, htmlspecialchars
- `formatWhatsAppUrl($number, $message)` - Generate wa.me link

---

## Frontend Architecture

### CSS (`public/css/style.css`, `admin.css`)
- Custom utility classes (Tailwind-inspired)
- CSS variables for theming
- Responsive breakpoints
- Animations (spin, fade, slide)
- Custom dropdown components (`.custom-dropdown`, `.fastender-dropdown`)

### JavaScript (`public/js/script.js`)
- **Module 1**: Navbar mobile toggle
- **Module 2**: Hero slider (Swiper)
- **Module 3**: Product detail - size/color/qty selection, add to cart
- **Module 4**: Cart - update qty, remove, checkout
- **Module 5**: Checkout - payment proof drag-drop, validation, scheme toggle
- **Module 6**: Order tracking - search, pelunasan upload
- **Module 7**: Toast notifications
- **Module 8**: Admin dashboard - store status toggle
- **Module 9**: Admin products - image upload, sort, delete
- **Module 10**: Global Custom Dropdown (`.custom-dropdown` → `FastenderCustomDropdown`)

### Admin Scripts (`app/Views/scripts/admin/`)
- `orders.js` - Table filtering, modals (proof, timeline, delete), export
- `products.js` - Image upload preview, sort, delete
- `settings.js` - Bank management, QRIS upload, hero slider
- `dashboard.js` - Store status toggle

---

## Deployment Notes

### Requirements
- PHP 8.1+ with PDO PostgreSQL, GD, Fileinfo, OpenSSL
- Composer for PHPMailer
- Web server (Apache/Nginx) with rewrite to `public/index.php`
- Supabase project (DB + Storage)
- Brevo account for SMTP
- Google Apps Script deployed as Web App for Sheets export

### Apache `.htaccess` (in `public/`)
```apache
RewriteEngine On
RewriteCond %{REQUEST_FILENAME} !-f
RewriteCond %{REQUEST_FILENAME} !-d
RewriteRule ^ index.php [QSA,L]
```

### Nginx Config
```nginx
location / {
    try_files $uri $uri/ /index.php?$query_string;
}
location ~ \.php$ {
    fastcgi_pass unix:/run/php/php8.1-fpm.sock;
    fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
    include fastcgi_params;
}
```

---

## Testing Checklist

### Customer Flow
- [ ] Home page loads with hero slider
- [ ] Catalog filters by category (POLSTUFF/POLNEEDS)
- [ ] Product detail: size/color/qty selection works
- [ ] Add to cart → cart page shows items
- [ ] Cart qty update / remove / clear works
- [ ] "Pesan Sekarang" direct checkout works
- [ ] Checkout form validation (required fields, email format)
- [ ] Payment proof upload (drag-drop, preview, validation)
- [ ] DP/Full scheme toggle updates totals
- [ ] Order created → redirect to tracking page
- [ ] Email confirmation received
- [ ] Tracking page shows timeline
- [ ] Pelunasan upload works (if DP)

### Admin Flow
- [ ] Login with rate limiting
- [ ] Dashboard shows metrics
- [ ] Orders list: search, filter, sort
- [ ] Payment proof modal: view, verify/reject
- [ ] Production timeline modal: update status
- [ ] Status validation (can't ship unpaid)
- [ ] Delete single order (with file cleanup)
- [ ] Delete all orders (confirmation + file cleanup)
- [ ] Export Excel/CSV/Google Sheets
- [ ] Products CRUD with images
- [ ] Settings: store status, banks, QRIS, WhatsApp, hero
- [ ] User management (superadmin)
- [ ] Forgot password OTP flow

---

## Known Limitations / TODO

1. **No automated tests** - Manual testing only
2. **Single admin role** - No granular permissions
3. **No inventory management** - Quota not tracked
4. **No customer accounts** - Guest checkout only
5. **No payment gateway integration** - Manual bank transfer only
6. **Google Sheets webhook** - Requires external Apps Script deployment
7. **Session in cookie** - Limited to 4KB, large carts may hit limit
8. **No API** - Server-rendered only
9. **Image optimization** - No automatic compression/resize
10. **Audit log** - No admin action logging

---

*Documentation generated from codebase analysis on 2026-12-13*