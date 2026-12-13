# Business Logic & Flow Documentation

## Overview

This document details all business rules, state machines, and process flows in the Fastender Pre-Order Platform.

---

## 🔄 KONEKSI ANTAR KOMPONEN (Dari Mana → Ke Mana)

### DATABASE → MODEL → SERVICE → CONTROLLER → VIEW

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐     ┌──────────────────┐     ┌─────────────┐
│  PostgreSQL │────▶│   Models    │────▶│  Services   │────▶│   Controllers    │────▶│    Views       │
│  (Supabase) │     │ (Repository)│     │ (Logic)     │     │ (HTTP Handler)   │     │ (HTML + JS)    │
└─────────────┘     └─────────────┘     └─────────────┘     └──────────────────┘     └─────────────┘
       ▲                                                                │                    │
       │                                                                ▼                    ▼
       └────────────────────────────────────────────────────────────────────────────────────┘
                                                      AJAX / Form Submit
```

### CONTOH KONKRIT: CHECKOUT PROCESS

```
USER SUBMIT FORM
       │
       ▼
CheckoutController::process()          ← HTTP POST /checkout/process
       │
       ├─▶ StoreStatusService::canCheckout()     ← Ambil site_settings dari SiteSettingModel
       │         │
       ├─▶ CartService::checkoutItems()          ← Ambil dari SESSION['cart']
       │         │
       ├─▶ CheckoutService::summarize()          ← Hitung subtotal, dpTotal
       │         │
       ├─▶ ProofUploadValidator::validate()      ← Cek $_FILES['bukti_pembayaran']
       │         │
       ├─▶ CheckoutService::createOrder()        ← ORCHESTRATOR UTAMA
       │         │
       │         ├─▶ OrderModel::createWithItems() ← TRANSAKSI DB (3 tabel)
       │         │         ├─▶ INSERT orders (production_status='Menunggu Konfirmasi Admin')
       │         │         │     Note: DB default is 'Menunggu Konfirmasi Admin' (not 'Menunggu Konfirmasi')
       │         │         ├─▶ INSERT order_items
       │         │         └─▶ INSERT payment_statuses (status='Menunggu Verifikasi', payment_scheme=?, total_harga=?, total_bayar=?, bukti_pembayaran=?)
       │         │
       │         ├─▶ FileStorageInterface::upload() ← Upload bukti ke Supabase
       │         │         └─▶ Return public URL
       │         │
       │         └─▶ OrderModel::updatePaymentProof() ← UPDATE payment_statuses.bukti_pembayaran
       │
       ├─▶ EmailService::sendOrderConfirmation() ← Kirim via Brevo SMTP
       │         │
       └─▶ CartService::clear()                   ← Kosongkan SESSION['cart']
       
       ▼
Return JSON {success, order_code, redirect} → JS redirect ke tracking
```

### CONTOH KONKRIT: ADMIN VERIFIKASI PEMBAYARAN

```
ADMIN KLIK "DP Terverifikasi" DI MODAL
       │
       ▼
AJAX POST /admin/pesanan/pembayaran {order_id, payment_status}
       │
       ▼
AdminOrderController::updatePayment()
       │
       ├─▶ Validasi: status IN PAYMENT_STATUSES
       │
       └─▶ OrderAdminService::verifyPayment(orderId, status)
                    │
                    ├─▶ OrderModel::updatePaymentStatus() ← UPDATE payment_statuses
                    │         └─▶ Kalau status='Lunas' → SET total_bayar = total_harga
                    │
                    └─▶ KALAU status IN ('Lunas','DP Terverifikasi'):
                              OrderModel::updateProductionStatus() ← UPDATE orders SET production_status='Diproses'
                              
       ▼
Return JSON → JS update badge di tabel
```

### CONTOH KONKRIT: TIMELINE BUILDER

```
USER BUKA TRACKING PAGE
       │
       ▼
OrderTrackingController::index()
       │
       └─▶ OrderTrackingService::findByResi(resi)
                    │
                    ├─▶ OrderModel::findByCode(resi) ← SELECT * FROM orders_detail WHERE order_code=?
                    │
                    └─▶ OrderTimelineBuilder::build(order)
                                 │
                                 ├─▶ Cek payment_status → 'Ditolak'? → Return 1 kotak "Pesanan Ditolak" (rejected=true)
                                 │
                                 ├─▶ Cek production_status → 'Dibatalkan'? → Return 1 kotak "Pesanan Dibatalkan" (cancelled=true)
                                 │
                                 └─▶ Normal: 6 stage array
                                          │
                                          ├─▶ Cek DP unpaid → Ganti stage[2] = "Menunggu Pelunasan Sisa DP"
                                          │
                                          ├─▶ Tentukan currentIndex dari production_status keyword:
                                          │         'selesai' → 5 (allDone=true)
                                          │         'dikirim' → 4
                                          │         'siap dikirim' → 3
                                          │         'produksi' → 2
                                          │         'diproses' → 1
                                          │         default → 0
                                          │
                                          └─▶ Build steps dengan done/current/pending flags
       
       ▼
Render pages/order-tracking.php → Loop $foundOrder['timeline']
```

---

## 1. Order Lifecycle

## 1. Order Lifecycle

### State Machine: Production Status

```
┌─────────────────────┐
│ Menunggu Konfirmasi Admin │  ← Default (new order)
└─────────┬───────────┘
          │ Admin verifies payment (DP Terverifikasi/Lunas)
          ▼
┌─────────────────┐
│     Diproses    │  ← Auto-transition via OrderAdminService::verifyPayment()
└────────┬────────┘
         │ Admin updates manually
         ▼
┌──────────────┐
│   Produksi   │
└──────┬───────┘
       │ Admin updates
       ▼
┌────────────────┐
│  Siap Dikirim  │
└───────┬────────┘
        │ Admin updates + Payment MUST be Lunas
        ▼
┌──────────┐
│  Dikirim │  ← BLOCKED if payment not Lunas
└────┬─────┘
     │ Admin updates
     ▼
┌──────────┐
│  Selesai │
└──────────┘

TERMINAL STATES (single red box in timeline):
┌──────────────┐     ┌─────────────┐
│  Dibatalkan  │     │   Ditolak   │
│  (Admin)     │     │  (Payment)  │
└──────────────┘     └─────────────┘
```

### State Machine: Payment Status

```
┌──────────────────────┐
│ Menunggu Verifikasi  │  ← Default (new order)
└──────────┬───────────┘
           │ Admin action
           ▼
    ┌────────────────┐     ┌─────────┐
    │ DP Terverifikasi│     │  Ditolak │
    └────────┬────────┘     └─────────┘
             │
             │ Customer pays remaining (DP scheme)
             ▼
        ┌─────────┐
        │  Lunas  │  ← Auto-sets total_bayar = total_harga
        └─────────┘
```

---

## 2. Payment Schemes

### DP (Down Payment) - 50%
```php
$dpAmount = $dpTotal + $shippingCost;
// dpTotal = sum(item.dp_price * qty)
// Due amount shown to customer = $dpAmount
```
**Flow:**
1. Customer pays DP → uploads proof
2. Admin verifies → `DP Terverifikasi` → production auto `Diproses`
3. Customer sees "Bayar Sisa" button on tracking page
4. Customer uploads pelunasan proof → `Menunggu Verifikasi`
5. Admin verifies → `Lunas` → production continues

### Full (100% Lunas)
```php
$dpAmount = $totalPrice; // subtotal + shipping
```
**Flow:**
1. Customer pays full → uploads proof
2. Admin verifies → `Lunas` → production auto `Diproses`
3. No pelunasan step needed

---

## 3. Shipping & Pickup Logic

### Courier Options
| Value | Label | Cost | Condition |
|-------|-------|------|-----------|
| `15000` | JNE Reguler | 15,000 | Default |
| `18000` | J&T Express | 18,000 | - |
| `14000` | SiCepat REG | 14,000 | - |
| `0` | Ambil di Sekretariat USMA / COD | 0 | Pickup |

### Pickup USMA Detection
```php
$isPickupOrCod = ($courier === '0')
    || ($shippingCost === 0 && (empty($courier) || stripos($address, 'Sekretariat') !== false))
    || stripos($address, 'Sekretariat USMA') !== false
    || stripos($courier, 'Sekretariat') !== false
    || stripos($courier, 'Ambil') !== false
    || stripos($courier, 'COD') !== false;
```

### Address Auto-fill (Pickup)
```php
if ($isPickupUsma) {
    $address = 'Sekretariat USMA (Gedung UKM Polinema, Jl. Soekarno Hatta No. 9)';
    $province = 'Jawa Timur';
    $city = 'Kota Malang';
    $postal = '65141';
    $shippingCost = 0;
}
```

---

## 4. Store Status Gates

### StoreStatusService Decision Tree

```php
function canCheckout($hasItems): bool {
    return isStoreOpen() && isPreOrderActive() && $hasItems;
}

function isStoreOpen(): bool {
    return site_settings['store_status_toko'] === 'buka';
}

function isPreOrderActive(): bool {
    $deadline = site_settings['hero_countdown_deadline'];
    if (empty($deadline)) return true;
    return time() < strtotime($deadline);
}
```

### Checkout Blocking Scenarios
| Condition | Result | Message |
|-----------|--------|---------|
| Store closed | 403 | "Platform Fastender sedang ditutup" |
| PO ended | 403 | "Periode pre-order telah berakhir" |
| Cart empty | 400 | "Keranjang kosong" |
| Store open + PO active + has items | ✓ Proceed | - |

---

## 5. Admin Verification Rules

### Payment Verification (`OrderAdminService::verifyPayment`)

```php
VERIFIED_STATUSES = ['Lunas', 'DP Terverifikasi'];

function verifyPayment($orderId, $status) {
    $result = updatePaymentStatus($orderId, $status);
    
    if ($result && in_array($status, VERIFIED_STATUSES)) {
        // AUTO-TRANSITION: Production → Diproses
        updateProductionStatus($orderId, 'Diproses');
    }
    return $result;
}
```

### Production Status Update Rules (`AdminOrderController::updateStatus`)

```php
// BLOCK: Cannot ship unpaid orders
if ($newStatus === 'Dikirim') {
    $isLunas = in_array($paymentStatus, ['lunas', 'lunas 100%']);
    $scheme = $order['payment_scheme']; // 'dp' or 'full'
    $sisaBayar = $totalPrice - $totalBayar;
    
    if (!$isLunas || ($scheme === 'dp' && $sisaBayar > 0 && !$isLunas)) {
        throw Error: "Pesanan Belum Lunas. Status Tidak Dapat Diubah Menjadi Dikirim.";
    }
}
```

### Status Validation
```php
// Only allow defined statuses
if (!in_array($productionStatus, self::PRODUCTION_STATUSES)) {
    throw Error: "Data alur produksi tidak valid.";
}
if (!in_array($paymentStatus, self::PAYMENT_STATUSES)) {
    throw Error: "Status pembayaran tidak valid.";
}
```

---

## 6. Pelunasan (DP Settlement) Flow

### Conditions to Show "Bayar Sisa" Button
```php
$canPayDp = ($paymentScheme === 'dp')
    && ($payStatus !== 'lunas')
    && !$hasSubmittedPelunasan  // Not already uploaded
    && !$isRejected;            // Not rejected
```

### Pelunasan Submission (`CheckoutController::pelunasanProcess`)

```php
// Validations:
1. Resi format valid (alphanumeric + dash)
2. Order exists
3. Scheme = 'dp'
4. Not already Lunas
5. Not rejected
6. No pending pelunasan (proofParts >= 2 && status = 'Menunggu Verifikasi')
7. Proof file valid (2MB, JPG/PNG/PDF)

// Process:
1. Upload to customer{orderId}/pelunasan_YYYYMMDDHHMMSS_XXXXXX.jpg
2. Append to bukti_pembayaran (comma-separated)
3. Set payment_status = 'Menunggu Verifikasi'
4. Return redirect to tracking
```

---

## 7. Timeline Display Logic (`OrderTimelineBuilder`)

### Terminal States (Single Box)
```php
// Payment Ditolak
if (str_contains($payStatus, 'tolak') || str_contains($payStatus, 'ditolak')) {
    return [['rejected' => true, 'title' => 'Pesanan Ditolak', ...]];
}

// Production Dibatalkan
if (str_contains($prodStatus, 'dibatalkan')) {
    return [['cancelled' => true, 'title' => 'Pesanan Dibatalkan', ...]];
}
```

### Normal Progression (6 Stages)
```php
stages = [
    0: 'Menunggu Konfirmasi Admin',
    1: 'Diproses',
    2: 'Produksi',
    3: 'Siap Dikirim',
    4: 'Dikirim',
    5: 'Selesai'
];

// DP Unpaid override
if ($isDpUnpaid) stages[2] = 'Menunggu Pelunasan Sisa DP';

// Current index determination:
'selesai'       -> 5 (allDone=true)
'dibatalkan'    -> 6 (allDone=true)
'dikirim'       -> 4 (if !isDpUnpaid)
'siap dikirim'  -> 3 (if !isDpUnpaid)
'produksi'      -> 2
'diproses'      -> 1
default         -> 0
```

### Output per Stage
```php
{
    title: string,
    desc: string,
    time: 'd M Y, H:i' | '-',
    done: boolean,
    current: boolean,
    pending: boolean,
    rejected: boolean,  // terminal
    cancelled: boolean  // terminal
}
```

---

## 8. Dashboard Metrics Calculation (`AdminDashboardService`)

### Status Groups
```php
PRODUCTION_STARTED = ['Diproses', 'Produksi']
COMPLETED_STATUSES = ['Siap Dikirim', 'Dikirim', 'Selesai']
CANCELLED_STATUSES = ['Dibatalkan', 'Ditolak', 'Batal']
PAID_STATUSES = ['Lunas', 'DP Terverifikasi']
```

### Calculations
```php
foreach ($orders as $order) {
    $qty = quantityOf($order);
    $prodStatus = $order['production_status'];
    $payStatus = $order['payment_status'];
    $totalPrice = $order['total_price'];
    
    $isProductionStarted = in_array($prodStatus, PRODUCTION_STARTED);
    $isCompleted = in_array($prodStatus, COMPLETED_STATUSES);
    $isPaid = in_array($payStatus, PAID_STATUSES);
    $isCancelled = in_array($prodStatus, CANCELLED_STATUSES);
    
    // Total PO Value: Lunas + DP Terverifikasi
    if ($isPaid) $totalValue += $totalPrice;
    
    // In Production Pieces
    if ($isProductionStarted) {
        $inProductionPcs += $qty;
    } elseif ($isCompleted && $isPaid) {
        $completedOrders += 1;
    } elseif (!$isCancelled && !$isProductionStarted && !$isCompleted) {
        // Menunggu Konfirmasi Admin → counted as in production
        $inProductionPcs += $qty;
    }
}
```

---

## 9. Export Data Mapping (15 Columns)

| Col | Field | Source | Transform |
|-----|-------|--------|-----------|
| 1 | Tanggal order | `orders.created_at` | `date('d/m/Y')` |
| 2 | Nama Pembeli | `orders.customer_name` | trim |
| 3 | No. HP | `orders.customer_phone` | trim |
| 4 | Pengiriman | `orders.courier` + logic | Resolve to label |
| 5 | Alamat | address + city + province | Combine |
| 6 | Tempat COD | logic | 'Sekretariat USMA' or '-' |
| 7 | Kode Barang | order_items.product_name | Join unique |
| 8 | Size | order_items.size | Join |
| 9 | Jumlah | SUM(order_items.quantity) | Sum |
| 10 | Total | `orders.total_price` | Format Rupiah |
| 11 | DP | `payment_statuses.dp_amount` | Format or '-' |
| 12 | Lunas | `payment_statuses.status_name` | 'Lunas'/'Belum Lunas' |
| 13 | Bukti DP | `bukti_pembayaran` (1st) | Resolve URL |
| 14 | Bukti Lunas | `bukti_pembayaran` (2nd) | Resolve URL |
| 15 | Status | `orders.production_status` | As-is |

### Formula Injection Prevention
```php
function sanitizeSheetRow(array $row): array {
    foreach ($row as $idx => $val) {
        if (is_string($val) && $val !== '' && $val !== '-') {
            $first = $val[0];
            if (in_array($first, ['=', '+', '-', '@', "\t", "\r"])) {
                $row[$idx] = "'" . $val;  // Prefix with apostrophe
            }
        }
    }
    return $row;
}
```

---

## 10. File Cleanup Rules

### Order Deletion (`AdminOrderController::cleanupOrderProofFiles`)

```php
// Collect all proof URLs from deleted orders
// For each URL:
if (is Supabase URL for our bucket) {
    extract path after bucket name
    delete from Supabase
} elseif (is local /uploads/ path) {
    unlink from filesystem
}
// Return failed deletions for warning
```

### Product Deletion
```php
// Only if NO order_items reference product
// Deletes product_images (cascade)
// Deletes product record
// Deletes from Supabase storage (if not used elsewhere)
```

---

## 11. Security Rules

### CSRF Protection
- All admin POST endpoints require `csrf_token`
- Token stored in session, regenerated on login
- AJAX: sent via `X-CSRF-TOKEN` header or form field

### File Upload Validation
```php
// ProofUploadValidator::validate()
1. UPLOAD_ERR_OK
2. Extension in [jpg, jpeg, png, pdf]
3. Size ≤ 2MB
4. MIME type matches content (finfo / magic bytes)
5. Extension matches MIME (pdf→pdf, image→image)
```

### Session Security
```php
// Cookie settings:
httponly: true
secure: true (if HTTPS)
samesite: Lax
signed: HMAC-SHA256 with SUPABASE_JWT_SECRET
max size: ~4KB (cookie limit)
```

### SQL Injection Prevention
- All queries use prepared statements (`$pdo->prepare()`)
- No string concatenation in queries

### XSS Prevention
- All output: `htmlspecialchars()` or `sanitize()`
- CSV/Excel: formula injection prefix `'`

---

## 12. Email Trigger Points

| Event | Template | Transport | Recipient |
|-------|----------|-----------|-----------|
| Order created | `sendOrderConfirmation` | Brevo SMTP | Customer email |
| Forgot password OTP | `sendSuperAdminOtp` | Brevo SMTP | Superadmin email |

### Email Logging
```php
$emailLog = [
    'sent' => bool,
    'transport' => 'brevo_smtp' | 'failed',
    'fallback' => bool,
    'error' => string
];
```

---

*Business Logic & Flows - Complete*