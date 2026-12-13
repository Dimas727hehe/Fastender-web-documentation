# Service Reference - Complete Business Logic Documentation

## Service Layer Overview

Services contain all business logic, keeping controllers thin. Each service is a singleton registered in `app/bootstrap.php`.

---

## 🔄 SERVICE CONNECTION FLOW (Service ↔ Service ↔ Model)

### SERVICE DEPENDENCY GRAPH
```
┌─────────────────────────────────────────────────────────────────────────────┐
│                         CONTROLLER LAYER                                    │
└─────────────────────────────┬───────────────────────────────────────────────┘
                              │ calls
                              ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                         SERVICE LAYER (Business Logic)                      │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  ┌─────────────────┐   │
│  │CheckoutSvc  │  │OrderAdminSvc│  │CartService  │  │CatalogService   │   │
│  └──────┬──────┘  └──────┬──────┘  └──────┬──────┘  └────────┬────────┘   │
│         │                │                │                 │             │
│         │                │                │                 │             │
│         ▼                ▼                ▼                 ▼             │
│  ┌─────────────────────────────────────────────────────────────────┐     │
│  │                    MODEL LAYER (Repository)                     │     │
│  │  OrderModel  ProductModel  CartService→Session  SiteSettingMdl  │     │
│  └─────────────────────────────────────────────────────────────────┘     │
└─────────────────────────────────────────────────────────────────────────────┘
                              │ uses
                              ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                         DATABASE (PostgreSQL)                               │
└─────────────────────────────────────────────────────────────────────────────┘
```

### KEY SERVICE INTERACTIONS

#### 1. CHECKOUT SERVICE (Orchestrator)
```
CheckoutService::createOrder()
       │
       ├─▶ OrderRepository::createWithItems() ← Model (TRANSAKSI 3 tabel)
       ├─▶ FileStorageInterface::upload() ← Infrastructure (Supabase/Local)
       ├─▶ OrderRepository::updatePaymentProof() ← Model
       ├─▶ EmailService::sendOrderConfirmation() ← Service (Brevo SMTP)
       └─▶ CartService::clear() ← Service (Session)
```

#### 2. ORDER ADMIN SERVICE (Admin Actions)
```
OrderAdminService::verifyPayment()          ← Admin verifikasi pembayaran
       │
       ├─▶ OrderRepository::updatePaymentStatus() ← Model
       └─▶ OrderRepository::updateProductionStatus() ← Model (AUTO: Diproses)

OrderAdminService::updateProductionStatus() ← Admin update timeline
       └─▶ OrderRepository::updateProductionStatus() ← Model

OrderAdminService::updatePaymentStatus()    ← Admin update payment
       └─▶ OrderRepository::updatePaymentStatus() ← Model
```

#### 3. TIMELINE BUILDER (Pure Logic)
```
OrderTimelineBuilder::build(order)
       │
       ├─▶ Input: order array (dari OrderTrackingService)
       ├─▶ Logic: Cek payment_status (Ditolak) → terminal
       ├─▶ Logic: Cek production_status (Dibatalkan) → terminal
       ├─▶ Logic: Tentukan currentIndex dari production_status keyword
       ├─▶ Logic: DP unpaid override stage[2]
       └─▶ Output: Array steps {title, desc, time, done, current, pending, rejected/cancelled}
```

#### 4. CART SERVICE (Session-based)
```
CartService::add() → SessionInterface::set('cart', [...])
CartService::items() → SessionInterface::get('cart')
CartService::updateQuantity() → SessionInterface::set('cart', updated)
CartService::checkoutItems('direct') → Session::get('direct_order')
```

#### 5. STORE STATUS SERVICE (Single Source of Truth)
```
StoreStatusService::isStoreOpen() → site_settings.store_status_toko
StoreStatusService::isPreOrderActive() → hero_countdown_deadline
StoreStatusService::canCheckout() → isStoreOpen() && isPreOrderActive() && hasItems
       │
       ├─▶ Dipakai di: CheckoutController::index(), CheckoutController::process()
       ├─▶ Dipakai di: CartController::index(), CartController::direct()
       └─▶ Dipakai di: ProductController::show() (untuk tombol beli)
```

---

## AuthService (`app/Services/AuthService.php`)

## AuthService (`app/Services/AuthService.php`)

**Dependencies**: `Session`, `AdminModel`

### Methods

#### `isLoggedIn(): bool`
```php
return !empty($this->session->get('fastender_admin_logged_in'))
    && $this->session->get('fastender_admin_logged_in') === true;
```

#### `attempt(string $email, string $password): ?string`
**Returns error message or null on success.**

1. Validates email/password not empty
2. Finds admin by email via `AdminModel::findByEmail()`
3. Verifies password via `AdminModel::verifyPassword()`
4. On success:
   - `session->regenerateId()`
   - Sets: `fastender_admin_logged_in = true`, `admin_user`, `admin_id`, `admin_role`
   - Ensures `admin_csrf` exists
5. Returns null (success) or error string

#### `getCurrentAdmin(): ?array`
Returns admin data from `AdminModel::findById($session->get('admin_id'))`

#### `logout(): void`
Removes all admin session keys, regenerates session ID.

---

## CartService (`app/Services/CartService.php`)

**Dependencies**: `SessionInterface`, `ProductRepositoryInterface`

### Constants
```php
cartKey(int $productId, string $size, string $color): string
// Returns: "{productId}_{size}_{color}"
```

### Methods

#### `items(): array`
Returns session cart as array (numeric keys).

#### `totals(): array`
```php
return ['count' => total_qty, 'total' => total_price];
```

#### `count(): int`
Returns total quantity for navbar badge.

#### `add(array $product, string $size, int $qty, string $color, string $customText): void`
**Merges if same product+size+color exists.**

```php
$cart[$cartKey] = [
    'product_id' => (int)$product['id'],
    'name' => $product['name'],
    'price' => (int)$product['price'],
    'dp_price' => (int)$product['dp_price'],
    'image' => $product['image'] ?? $this->products->getPrimaryImage($product['id']),
    'size' => $size,
    'color' => $color,
    'custom_text' => $customText,
    'qty' => $qty,
    'quantity' => $qty,
    'jumlah' => $qty,
    'subtotal' => $price * $qty,
];
```
**Aliases stored**: `nama_produk`, `harga`, `ukuran`, `warna`, `gambar`, `foto_cover` (for template compatibility)

---

#### `updateQuantity(int $productId, string $size, string $color, int $delta): string`
**Returns 'update_qty' or 'removed'. Throws RuntimeException if not found.**

```php
$cart[$cartKey]['qty'] += $delta;
if ($cart[$cartKey]['qty'] <= 0) {
    unset($cart[$cartKey]);
    return 'removed';
}
$cart[$cartKey]['subtotal'] = $cart[$cartKey]['qty'] * $cart[$cartKey]['price'];
return 'update_qty';
```

#### `remove(int $productId, string $size, string $color): void`
Unsets cart key.

#### `clear(): void`
Sets cart to empty array.

---

### Direct Order ("Pesan Sekarang")

#### `setDirectOrder(array $product, string $size, string $color, string $customText, int $qty): void`
Stores single item in session key `direct_order`.

#### `directOrder(): ?array`
Returns direct order or null.

#### `clearDirectOrder(): void`
Removes direct order from session.

#### `checkoutItems(string $checkoutType): array`
```php
if ($checkoutType === 'direct') {
    return $this->session->has('direct_order') ? [$this->session->get('direct_order')] : [];
}
return $this->items();  // regular cart
```

---

## CatalogService (`app/Services/CatalogService.php`)

**Dependencies**: `ProductRepositoryInterface`

### Constants
```php
SORT_OPTIONS = [
    'popular' => 'Paling Populer',
    'price-low' => 'Harga: Rendah ke Tinggi',
    'price-high' => 'Harga: Tinggi ke Rendah',
]

CATEGORY_OPTIONS = [
    'Workshirt' => 'Workshirt',
    'Jas almamater' => 'Jas almamater',
    'Jas Lab' => 'Jas Lab',
    'Kaos' => 'Kaos',
    'Keychain' => 'Keychain',
    'Totebag' => 'Totebag',
    'Sticker' => 'Sticker',
]
```

### Methods

#### `trendingProducts(): array`
Maps all products to slider format:
```php
['id', 'name', 'price', 'image' => resolveFirstImage(), 'link' => 'detail?id=' . $id]
```

#### `repeatForSlider(array $items, int $minimum = 40): array`
Duplicates array until length >= minimum (for infinite carousel).

#### `sort(array $products, string $sort): array`
```php
usort($products, fn($a, $b) => 
    $sort === 'price-low'  ? $a['price'] <=> $b['price'] :
    $sort === 'price-high' ? $b['price'] <=> $a['price'] :
    $b['id'] <=> $a['id']  // popular = newest first
);
```

#### `resolveParentCategory($category): string`
Builds map from product list: `category_name -> parent_category (jenis)`

#### `isProductMatchingCategory(array $product, $kategori = ''): bool`
**Category matching logic:**
- Empty/all → true
- POLSTUFF → matches kaos, keychain, totebag, sticker, polstuff (or parent = POLSTUFF)
- POLNEEDS → matches workshirt, jas almamater, jas lab, polneeds (or parent = POLNEEDS)
- Exact match on category or category_name

#### `resolveFirstImage($prod): string`
**Priority order for product image:**
1. Direct keys: `image_url`, `imageUrl`, `foto`, `gambar`, `thumbnail`, `cover`, `image`
2. `$prod['images']` array (handles JSON string, data URIs, objects)
3. Fallback: `uploadUrl('assets/images/placeholder.jpg')`

#### `buildCards(array $products, string $selectedCat): array`
Builds card data for catalog view:
```php
[
    'prod' => $product,
    'isQuotaFull' => false,
    'badgeText' => $product['badge'] ?? 'PO Baru',
    'badgeClass' => '',
    'firstImg' => resolveFirstImage($product),
    'prodCatRaw' => $product['category'],
    'prodParentRaw' => resolveParentCategory($product['category']),
    'isInitialMatch' => isProductMatchingCategory($product, $selectedCat),
]
```

---

## CheckoutService (`app/Services/CheckoutService.php`)

**Dependencies**: `OrderRepositoryInterface`, `PaymentMethodRepositoryInterface`, `FileStorageInterface`, `string $proofBucket`

### Methods

#### `summarize(array $items): array`
```php
foreach ($items as $item) {
    $qty = (int)($item['qty'] ?? $item['quantity'] ?? 1);
    $subtotal += (int)$item['price'] * $qty;
    $dpTotal += (int)$item['dp_price'] * $qty;
}
return ['subtotal' => $subtotal, 'dpTotal' => $dpTotal];
```

#### `createOrder(array $cartItems, array $buyerData, array $paymentData, array $proofFile): array`
**Complete order creation flow:**

1. **Calculate totals:**
   ```php
   $shippingCost = (int)$buyerData['shipping_cost'];
   $paymentScheme = $paymentData['payment_scheme'];  // 'dp' or 'full'
   $paymentMethod = $paymentData['pay_method'];
   $paymentMethodId = $this->paymentMethods->findIdByName($paymentMethod) ?? 0;
   
   $totalPrice = $subtotal + $shippingCost;
   $dpAmount = $paymentScheme === 'full' ? $totalPrice : ($dpTotal + $shippingCost);
   ```

2. **Generate order code:** `PO-YYYYMMDD-XXXXXX` (last 6 of uniqid)

3. **Build items array** for OrderModel

4. **Create order via OrderModel::createWithItems()** (transaction)
   - Inserts order, items, payment_status (Menunggu Verifikasi)

5. **Upload proof:**
   ```php
   $safeExt = sanitized extension
   $detectedMime = ProofUploadValidator::detectMimeType($tmpName)
   $fileName = 'bukti_YYYYMMDDHHMMSS_XXXXXX.' . $ext
   $proofPath = 'customer' . $orderId . '/' . $fileName
   $this->storage->upload($this->proofBucket, $proofPath, $tmpName, $mime)
   $proofUrl = $this->storage->getPublicUrl($this->proofBucket, $proofPath)
   ```

6. **Update payment proof:** `OrderModel::updatePaymentProof($orderId, $proofUrl)`

7. **Returns:**
```php
[
    'success' => true,
    'order' => [
        'id' => $orderId,
        'order_code' => $orderCode,
        'due' => $dpAmount,
        'total' => $totalPrice,
        'subtotal' => $subtotal,
        'shipping' => $shippingCost,
    ]
]
```

---

## EmailService (`app/Services/EmailService.php`)

**Dependencies**: PHPMailer, config/mail.php

### Properties
- `private string $lastError = ''`
- `private string $lastTransport = ''`
- `private bool $usedFallback = false`

### Methods

#### `sendOrderConfirmation(string $toEmail, array $orderSummary, array $buyerData, array $cartItems, array $paymentData = []): bool`

**Template Data:**
- Order code, buyer name/phone/jurusan, shipping address
- Items table with size, color, qty, subtotal
- Totals: subtotal, shipping, total, paid (DP or full)
- Payment scheme label: "Pembayaran Lunas (100%)" or "Uang Muka / DP (50%)"
- Tracking URL: `tracking_url + '?resi=' + orderCode`

**Transport:** Brevo SMTP Relay (port 587, STARTTLS)
- Config from `config/mail.php`: `brevo_smtp_key`, `brevo_smtp_host`, `brevo_smtp_port`, `brevo_smtp_username`
- Sets `lastTransport = 'brevo_smtp'`, `lastError`, `usedFallback`

**HTML Template:** Responsive, Fastender branding (blue gradient header, dashed border resi box, CTA button)

**Plain Text:** Fallback for non-HTML clients

---

#### `sendSuperAdminOtp(string $toEmail, string $nama, string $otp): bool`

**Template Data:**
- Superadmin name, 6-digit OTP, expiry date
- Security warnings (don't share, 24h expiry, 1-time use)

**Same transport as order confirmation.**

---

#### Accessors
- `getLastError(): string`
- `getLastTransport(): string`
- `didFallback(): bool`

---

## OrderAdminService (`app/Services/OrderAdminService.php`)

**Dependencies**: `OrderRepositoryInterface`

### Constants
```php
VERIFIED_STATUSES = ['Lunas', 'DP Terverifikasi']
```

### Methods

#### `all(): array`
Returns `OrderRepository::getAllForAdmin()`

#### `updateProductionStatus(int $orderId, string $status): bool`
Returns `OrderRepository::updateProductionStatus()`

#### `updatePaymentStatus(int $orderId, string $status): bool`
Returns `OrderRepository::updatePaymentStatus()`

#### `count(): int`
Returns `OrderRepository::countForAdmin()`

#### `verifyPayment(int $orderId, string $status): bool`
**Called when admin verifies payment proof.**

```php
$result = $this->orders->updatePaymentStatus($orderId, $status);
if ($result && in_array($status, self::VERIFIED_STATUSES, true)) {
    $this->orders->updateProductionStatus($orderId, 'Diproses');  // Auto-transition
}
return $result;
```

#### `delete(int $orderId): bool`
Returns `OrderRepository::delete()`

#### `deleteAll(): array`
Returns `OrderRepository::deleteAllOrders()` (proof URLs for cleanup)

---

## OrderTimelineBuilder (`app/Services/OrderTimelineBuilder.php`)

**No dependencies.**

### `build(array $order): array`
**Builds timeline steps for tracking page.**

#### Stages (6 normal + 2 terminal):
```php
$stages = [
    0 => ['title' => 'Menunggu Konfirmasi Admin', 'desc' => 'Admin sedang memverifikasi bukti pembayaran Anda.'],
    1 => ['title' => 'Diproses', 'desc' => 'Pesanan sedang diproses oleh admin.'],
    2 => ['title' => 'Produksi', 'desc' => 'Pesanan masuk tahap produksi jahit dan bordir.'],
    3 => ['title' => 'Siap Dikirim', 'desc' => 'Pesanan sudah selesai diproduksi dan siap untuk dikirim.'],
    4 => ['title' => 'Dikirim', 'desc' => 'Pesanan telah dikirim melalui ekspedisi.'],
    5 => ['title' => 'Selesai', 'desc' => 'Pesanan telah selesai diproduksi dan siap diambil atau telah diterima.'],
    6 => ['title' => 'Dibatalkan', 'desc' => 'Pesanan dibatalkan oleh admin atau pemesan.'],  // terminal
]
```

#### Terminal Conditions (return single box):
1. **Payment Ditolak** → `['rejected' => true, 'title' => 'Pesanan Ditolak', ...]`
2. **Production Dibatalkan** → `['cancelled' => true, 'title' => 'Pesanan Dibatalkan', ...]`

#### Normal Progression Logic:
```php
$isDpUnpaid = !$isLunas && ($scheme === 'dp' || $sisaBayar > 0);
if ($isDpUnpaid) $stages[2] = ['title' => 'Menunggu Pelunasan Sisa DP', ...];

// Determine currentIndex based on production_status keywords:
'selesai'       -> 5 (allDone=true)
'dibatalkan'    -> 6 (allDone=true)
'dikirim'       -> 4 (if not DP unpaid)
'siap dikirim'  -> 3 (if not DP unpaid)
'produksi'      -> 2
'diproses'      -> 1
default         -> 0
```

#### Output per step:
```php
[
    'title' => $info['title'],
    'desc' => $info['desc'],
    'time' => $timeText,  // '-' or formatted datetime
    'done' => $isDone,
    'current' => $isCurrent,
    'pending' => $isPending,
    'rejected' => $isRejected,  // terminal
    'cancelled' => $isCancelled,  // terminal
]
```

---

## OrderTrackingService (`app/Services/OrderTrackingService.php`)

**Dependencies**: `OrderRepositoryInterface`, `OrderTimelineBuilder`

### `findByResi(string $resi): ?array`

1. Finds order via `OrderRepository::findByCode($resi)`
2. Builds timeline: `$order['timeline'] = $this->timeline->build($order)`
3. Adds computed fields:
   - `product_name`, `product_meta` (first item)
   - `estimated_delivery` = created_at + 21 days
   - `created_at_wib` = formatted WIB
   - `destination` = address + city + province
   - `payment_scheme`, `total_harga`, `total_bayar`, `payment_status`, `bukti_pembayaran`
   - `can_pay_dp` = DP scheme AND not Lunas AND no pending pelunasan AND not rejected
   - `remaining_dp` = max(0, total_harga - total_bayar)
   - `is_rejected` = payment status contains 'tolak'

---

## StoreService (`app/Services/StoreService.php`)

**Dependencies**: `SiteSettingRepositoryInterface`

### Methods

#### `settings(): array`
Returns all site settings.

#### `heroSettings(): array`
```php
[
    'title' => $settings['hero_title'] ?? '',
    'badge' => $settings['hero_badge'] ?? '',
    'countdown_label' => $settings['hero_countdown_label'] ?? '',
    'countdown_deadline' => $settings['hero_countdown_deadline'] ?? null,
    'description' => $settings['hero_description'] ?? '',
    'cta_text' => $settings['hero_cta_text'] ?? 'Pesan Sekarang',
    'cta_link' => $settings['hero_cta_link'] ?? 'katalog',
]
```

#### `heroSliderImages(): array`
Parses `hero_slider_images` (JSON array or comma-separated).
Fallback to `hero_banner_image` (single).

#### `updateSetting(string $key, string $value): bool`
Proxy to `SiteSettingRepository::save()`

---

## StoreStatusService (`app/Services/StoreStatusService.php`)

**Dependencies**: `SiteSettingRepositoryInterface`

**Single source of truth for store status.**

### Methods

#### `isStoreOpen(): bool`
```php
return ($settings['store_status_toko'] ?? 'buka') === 'buka';
```

#### `getStoreStatus(): string`
Returns 'buka' or 'tutup'.

#### `isPreOrderActive(): bool`
```php
$deadline = $settings['hero_countdown_deadline'] ?? '';
if ($deadline === '') return true;
$timeout = strtotime($deadline) ?: strtotime(str_replace('T', ' ', $deadline));
return $timeout === false || time() < $timeout;
```

#### `getClosedMessage(): string`
Returns `store_pesan_toko_tutup` or default.

#### `canCheckout(bool $hasItems = false): bool`
```php
return $this->isStoreOpen() && $this->isPreOrderActive() && $hasItems;
```

#### `getCheckoutButtonLabel(bool $hasItems = false): string`
- Store closed → 'Pre-Order Ditutup'
- PO ended → 'Periode PO Berakhir'
- No items → 'Keranjang Kosong'
- Default → 'Lanjut ke Pembayaran'

#### `isBuyNowDisabled(): bool`
```php
return !$this->isStoreOpen() || !$this->isPreOrderActive();
```

#### `getBuyNowLabel(): string`
Similar to checkout label but for "Pesan Sekarang" button.

---

## LayoutDataProvider (`app/Services/LayoutDataProvider.php`)

**Dependencies**: `StoreService`, `ProductRepositoryInterface`, `CartService`, `Request`

### `data(): array`
**Shared data for all layouts (navbar, footer):**
```php
[
    'cartCount' => $this->cart->count(),
    'currentSearchVal' => $request->query('search') ?? $request->query('q') ?? '',
    'footerWaNumber' => $settings['store_nomor_whatsapp'] ?? $settings['nomor_whatsapp'] ?? '',
    'footerWaLink' => formatWhatsAppUrl($footerWaNumber, 'Saya ingin bertanya tentang pre-order apparel.'),
    'serverProductsCatalog' => $this->products->getList(),
]
```

---

## ProofUploadValidator (`app/Services/ProofUploadValidator.php`)

**No dependencies.**

### Constants
```php
ALLOWED_TYPES = ['image/jpeg', 'image/jpg', 'image/png', 'application/pdf']
ALLOWED_EXTS = ['jpg', 'jpeg', 'png', 'pdf']
MAX_SIZE = 2 * 1024 * 1024  // 2MB
```

### `validate(?array $file): ?string`
**Returns error message or null if valid.**

Checks:
1. File uploaded (UPLOAD_ERR_OK)
2. Temp file exists
3. Extension in ALLOWED_EXTS
4. Size > 0 and ≤ MAX_SIZE
5. MIME type via `detectMimeType()` in ALLOWED_TYPES
6. Extension matches content (PDF ↔ application/pdf, image ↔ image/*)

---

### `detectMimeType(string $filePath): string` (static)
**Magic bytes detection:**
1. `finfo_open(FILEINFO_MIME_TYPE)` if available
2. PDF: `%PDF-` header
3. Image: `getimagesize()` mime
4. Returns '' if undetectable

---

## AdminDashboardService (`app/Services/AdminDashboardService.php`)

**Dependencies**: `OrderRepositoryInterface`

### Constants (synced with AdminOrderController)
```php
PRODUCTION_STATUSES = ['Menunggu Konfirmasi Admin', 'Diproses', 'Produksi', 'Siap Dikirim', 'Dikirim', 'Selesai', 'Dibatalkan']
PAYMENT_STATUSES = ['Menunggu Verifikasi', 'DP Terverifikasi', 'Lunas', 'Ditolak']
PRODUCTION_STARTED = ['Diproses', 'Produksi']
COMPLETED_STATUSES = ['Siap Dikirim', 'Dikirim', 'Selesai']
CANCELLED_STATUSES = ['Dibatalkan', 'Ditolak', 'Batal']
PAID_STATUSES = ['Lunas', 'DP Terverifikasi']
```

**Note:** Production status default in DB is `'Menunggu Konfirmasi Admin'` (with "Admin"), not `'Menunggu Konfirmasi'`.

### `stats(): array`
```php
foreach ($orders as $order) {
    $qty = quantityOf($order);
    $prodStatus = trim($order['production_status'] ?? '');
    $payStatus = trim($order['payment_status'] ?? '');
    $totalPrice = (int)$order['total_price'];
    
    $isProductionStarted = in_array($prodStatus, PRODUCTION_STARTED);
    $isCompleted = in_array($prodStatus, COMPLETED_STATUSES);
    $isPaid = in_array($payStatus, PAID_STATUSES);
    $isCancelled = in_array($prodStatus, CANCELLED_STATUSES);
    
    // Total value: Lunas + DP Terverifikasi
    if ($isPaid) $totalValue += $totalPrice;
    
    // In production: Diproses/Produksi + (not cancelled/completed/started = Menunggu Konfirmasi Admin)
    if ($isProductionStarted) $inProductionPcs += $qty;
    elseif ($isCompleted && $isPaid) $completedOrders += 1;
    elseif (!$isCancelled && !$isProductionStarted && !$isCompleted) $inProductionPcs += $qty;
}

return [
    'total_orders' => count($orders),
    'total_value' => $totalValue,
    'in_production_pcs' => $inProductionPcs,
    'completed_orders' => $completedOrders,
    'recent' => array_slice($orders, 0, 5),
];
```

### `quantityOf(array $order): int`
Decodes `items` JSON, sums `quantity`, minimum 1.

---

*Service Reference - Complete*