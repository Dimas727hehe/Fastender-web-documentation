# Controller Reference - Complete Method Documentation

## 🔄 CONTROLLER FLOW CONNECTIONS (Dari Mana → Ke Mana)

### SETIAP CONTROLLER IKUTI POLA:
```
HTTP REQUEST → Controller Method → Panggil Services/Models → Return Data → Render View / Return JSON
     │                │                    │                    │
     │                │                    │                    └─▶ layouts/main.php + pages/*.php
     │                │                    │
     │                │                    ├─▶ Service::method() → Business logic
     │                │                    │
     │                │                    └─▶ Model::method() → Database query
     │                │
     │                └─▶ Validasi input, cek auth, CSRF
     │
     └─▶ Router dispatch dari config/routes.php
```

---

## Customer Controllers

### HomeController
**Path**: `app/Controllers/HomeController.php`

| Method | Route | Description |
|--------|-------|-------------|
| `index()` | `index`, `trending` | Render home page with hero settings, slider images, trending products |

**🔄 FLOW DATA:**
```
GET / (atau /trending)
    │
    ▼
HomeController::index()
    │
    ├─▶ StoreService::heroSettings() 
    │       └─▶ SiteSettingRepository::all() → SELECT * FROM site_settings
    │       → Return: title, badge, countdown_label, countdown_deadline, description, cta_text, cta_link
    │
    ├─▶ StoreService::heroSliderImages()
    │       └─▶ SiteSettingRepository::all() → hero_slider_images (JSON) / hero_banner_image
    │       → Return: array of image URLs
    │
    ├─▶ CatalogService::trendingProducts()
    │       └─▶ ProductRepository::getList() → SELECT * FROM katalog (materialized view)
    │       → Map ke: id, name, price, image (via resolveFirstImage), link
    │
    ├─▶ CatalogService::repeatForSlider() → Duplicate array until 40+ items
    │
    └─▶ StoreStatusService::isPreOrderActive()
            └─▶ SiteSettingRepository::all() → hero_countdown_deadline
            → Return: boolean (now < deadline)

    ▼
Render: $this->render('home', [...], 'home')
    │
    ▼
layouts/main.php → pages/home.php + scripts/home.php
```

**Data passed to view:**
- `hero` - Hero settings from `StoreService::heroSettings()`
- `sliderImages` - Hero slider images from `StoreService::heroSliderImages()`
- `trendingProducts` - All products mapped to card format
- `displayTrendingProducts` - Repeated for infinite slider (min 40)
- `isPoActive` - Pre-order active status

---

### CatalogController
**Path**: `app/Controllers/CatalogController.php`

| Method | Route | Description |
|--------|-------|-------------|
| `index()` | `katalog` | Render catalog with filters, sorting, search |

**🔄 FLOW DATA:**
```
GET /katalog?kategori=POLSTUFF&search=varsity&sort=price-low
    │
    ▼
CatalogController::index()
    │
    ├─▶ Request::query('kategori') → 'POLSTUFF'
    ├─▶ Request::query('search') → 'varsity'
    ├─▶ Request::query('sort') → 'price-low'
    │
    ├─▶ ProductRepository::getList('POLSTUFF')
    │       └─▶ ProductModel::getList() → SELECT * FROM katalog WHERE category_name='POLSTUFF'
    │       → Return: array of products dengan images, specs, sizes, colors
    │
    ├─▶ CatalogService::sort(products, 'price-low')
    │       └─▶ usort by price ASC
    │
    ├─▶ CatalogService::buildCards(sortedProducts, 'POLSTUFF')
    │       │
    │       ├─▶ resolveFirstImage() → Cari gambar dari: image_url, images[0], placeholder
    │       ├─▶ resolveParentCategory() → Map category_name → jenis (POLSTUFF/POLNEEDS)
    │       ├─▶ isProductMatchingCategory() → Cek kategori match (POLSTUFF subs: kaos, keychain, dll)
    │       └─▶ Return: array cards {prod, firstImg, badgeText, prodCatRaw, prodParentRaw, isInitialMatch}
    │
    └─▶ CatalogService::CATEGORY_OPTIONS → Fixed array ['Workshirt','Jas almamater',...]

    ▼
Render: $this->render('catalog', [...], 'catalog')
    │
    ▼
layouts/main.php → pages/catalog.php + scripts/catalog.php
```

**Query Parameters:**
- `kategori` / `cat` - Category filter (POLSTUFF, POLNEEDS, or specific)
- `search` / `q` - Search query
- `sort` - Sort option (popular, price-low, price-high)

**Data passed to view:**
- `selectedCat` - Current category filter
- `initialSearch` - Search query
- `sortOptions` - Available sort options
- `selectedSort` - Current sort
- `filteredProducts` - Products filtered by category
- `productCards` - Built card data with images, badges, matching flags
- `isPolstuffActive` / `isPolneedsActive` / `isAllActive` - Tab states
- `categoryOptions` - Category display names

---

### ProductController
**Path**: `app/Controllers/ProductController.php`

| Method | Route | Description |
|--------|-------|-------------|
| `show()` | `detail` | Render product detail page |
| `image()` | `media/product-image` | Serve product image (handles data: URI fallback) |

**🔄 FLOW DATA (show()):**
```
GET /detail?id=123
    │
    ▼
ProductController::show()
    │
    ├─▶ Request::query('id') → '123'
    │
    ├─▶ ProductRepository::findById(123)
    │       └─▶ ProductModel::findById() → Loop getList() cari id match
    │       → Return: product array dengan images, specs, sizes, colors, dp_price
    │
    ├─▶ ProductModel::getImages(123)
    │       └─▶ SELECT * FROM product_images WHERE product_id=123 ORDER BY is_primary DESC, sort_order
    │       → Return: array images {id, image_path, is_primary, sort_order}
    │
    ├─▶ ProductModel::getPrimaryImage(123)
    │       └─▶ SELECT image_path FROM product_images WHERE product_id=123 ORDER BY is_primary DESC LIMIT 1
    │
    ├─▶ StoreService::settings()
    │       └─▶ SiteSettingRepository::all() → All site_settings untuk bank, QRIS, WA
    │
    ├─▶ StoreStatusService::isPreOrderActive() → Cek hero_countdown_deadline
    │
    └─▶ PaymentMethodRepository::getActive()
            └─▶ PaymentMethodModel::getActive() → SELECT * FROM payment_methods WHERE is_active=true
            → Filter: hapus yang di deleted_banks + harus punya detail (kecuali QRIS)

    ▼
Render: $this->render('product-detail', [...], 'product-detail')
    │
    ▼
layouts/main.php → pages/product-detail.php + scripts/product-detail.php
```

**Detail Page Data:**
- `product` - Full product data from `ProductModel::findById()`
- `images` - All product images from `ProductModel::getImages()`
- `primaryImage` - Primary image URL
- `storeSettings` - Store settings for bank info, QRIS
- `isPoActive` - Pre-order active status
- `paymentMethods` - Active payment methods (filtered by deleted banks)

---

### CartController
**Path**: `app/Controllers/CartController.php`

| Method | Route | Type | Description |
|--------|-------|------|-------------|
| `index()` | `keranjang` | GET | Render cart page |
| `add()` | `cart/add` | POST | Add item to cart (AJAX) |
| `update()` | `cart/update` | POST | Update qty / remove / clear (AJAX) |
| `get()` | `cart/get` | GET | Get cart as JSON (AJAX) |
| `direct()` | `cart/direct` | POST | Direct checkout "Pesan Sekarang" |

**🔄 FLOW DATA:**

#### `index()` - GET /keranjang
```
GET /keranjang
    │
    ▼
CartController::index()
    │
    ├─▶ StoreStatusService::isStoreOpen() → site_settings.store_status_toko
    ├─▶ StoreStatusService::isPreOrderActive() → hero_countdown_deadline
    ├─▶ StoreStatusService::getStoreStatus() → 'buka'/'tutup'
    ├─▶ StoreService::settings() → SiteSettingRepository::all()
    └─▶ CartService::items() → Session['cart'] array
    
    ▼
Render: pages/cart.php + scripts/cart.php
```

#### `add()` - POST /cart/add (AJAX)
```
POST /cart/add {product_id, size, qty, color, custom_text}
    │
    ▼
CartController::add()
    │
    ├─▶ Validasi input: product_id > 0, size/color default
    ├─▶ ProductRepository::findById(product_id) → Cek produk ada
    ├─▶ CartService::add(product, size, qty, color, custom_text)
    │       │
    │       ├─▶ CartService::cartKey() → "{id}_{size}_{color}"
    │       ├─▶ Ambil Session['cart'] array
    │       ├─▶ Kalau key exists → qty += new_qty, update subtotal
    │       └─▶ Kalau baru → bikin entry baru dengan aliases (nama_produk, harga, ukuran, warna, gambar, jumlah)
    │       └─▶ Simpan balik ke Session['cart']
    │
    ├─▶ CartService::totals() → Hitung count & total dari cart items
    ├─▶ Hitung dpTotal manual loop items
    └─▶ Return JSON: {success, cart_count, cart_total, subtotal, dpTotal, cart: [...]}
```

#### `update()` - POST /cart/update (AJAX)
```
POST /cart/update {action, product_id, size, color, delta}
    │
    ▼
CartController::update()
    │
    ├─▶ action='clear_all' → CartService::clear() → Session['cart'] = []
    ├─▶ action='update_qty' → CartService::updateQuantity()
    │       └─▶ CartService::cartKey() → cari item
    │       └─▶ qty += delta → kalau <= 0 → unset (return 'removed')
    │       └─▶ Update subtotal = qty * price
    ├─▶ action='remove_item' → CartService::remove() → unset key
    └─▶ Return JSON: updated cart, totals, dpTotal
```

#### `direct()` - POST /cart/direct (AJAX)
```
POST /cart/direct {product_id, size, qty, color, custom_text}
    │
    ▼
CartController::direct()
    │
    ├─▶ Validasi produk ada
    ├─▶ CartService::setDirectOrder() → Simpan ke Session['direct_order'] (single item)
    ├─▶ Session::close() → Write session cookie
    └─▶ Return JSON: {success, redirect: 'checkout?mode=direct'}
```

---

### CheckoutController
**Path**: `app/Controllers/CheckoutController.php`

| Method | Route | Type | Description |
|--------|-------|------|-------------|
| `index()` | `checkout` | GET | Render checkout form |
| `process()` | `checkout/process` | POST | Process order submission |
| `pelunasanProcess()` | `checkout/pelunasan/process` | POST | Process DP settlement |

**🔄 FLOW DATA:**

#### `index()` - GET /checkout
```
GET /checkout?mode=direct
    │
    ▼
CheckoutController::index()
    │
    ├─▶ StoreStatusService::isStoreOpen() + isPreOrderActive() → Guard: redirect ke keranjang kalau false
    ├─▶ Request::query('mode') === 'direct'? 
    │       ├─▶ Ya: CartService::directOrder() → Session['direct_order']
    │       └─▶ Tidak: CartService::items() → Session['cart']
    ├─▶ CheckoutService::summarize(items) → {subtotal, dpTotal}
    ├─▶ StoreService::settings() → site_settings (bank, QRIS, WA)
    ├─▶ StoreStatusService::canCheckout(!empty(items)) → bool
    ├─▶ PaymentMethodRepository::getActive() 
    │       └─▶ Filter: hapus deleted_banks + harus punya detail (kecuali QRIS)
    └─▶ Pass ke view: checkoutItems, subtotal, dpTotal, paymentMethods, bank details, QRIS, shipping options
    
    ▼
Render: pages/checkout.php + scripts/checkout.php
```

#### `process()` - POST /checkout/process (PALING PENTING)
```
POST /checkout/process (multipart/form-data)
    │
    ▼
CheckoutController::process()
    │
    ├─▶ Validasi: StoreStatusService::canCheckout() ✓
    ├─▶ CartService::checkoutItems(mode) → items array
    ├─▶ Resolve shipping: pickup USMA = 0, else courier rates (15k/18k/14k)
    ├─▶ Validasi buyer: email required + valid format
    ├─▶ Validasi payment_scheme (dp/full) + pay_method
    ├─▶ ProofUploadValidator::validate($_FILES['bukti_pembayaran']) 
    │       └─▶ Cek: UPLOAD_ERR_OK, ext JPG/PNG/PDF, size ≤2MB, MIME match content
    │
    ├─▶ CheckoutService::createOrder() ← ORCHESTRATOR
    │       │
    │       ├─▶ Hitung totalPrice = subtotal + shipping
    │       ├─▶ dpAmount = scheme='full' ? totalPrice : (dpTotal + shipping)
    │       ├─▶ Generate order_code: PO-YYYYMMDD-XXXXXX
    │       ├─▶ OrderModel::createWithItems() → TRANSAKSI DB:
    │       │       ├─▶ INSERT orders (production_status='Menunggu Konfirmasi')
    │       │       ├─▶ INSERT order_items (loop items)
    │       │       └─▶ INSERT payment_statuses (status='Menunggu Verifikasi')
    │       │
    │       ├─▶ Upload bukti ke Supabase: bukti_pembayaran/customer{id}/bukti_....jpg
    │       │       └─▶ FileStorageInterface::upload() → return public URL
    │       │
    │       └─▶ OrderModel::updatePaymentProof(orderId, proofUrl) → UPDATE payment_statuses
    │
    ├─▶ EmailService::sendOrderConfirmation() → Brevo SMTP
    │       └─▶ Log: transport='brevo_smtp', fallback=false, error=''
    │
    ├─▶ CartService::clear() atau clearDirectOrder()
    └─▶ Return JSON: {success, order: {id, order_code, due, total}, email_log, redirect}
```

#### `pelunasanProcess()` - POST /checkout/pelunasan/process
```
POST /checkout/pelunasan/process {resi, bukti_pembayaran}
    │
    ▼
CheckoutController::pelunasanProcess()
    │
    ├─▶ Validasi resi format + OrderModel::findByCode(resi) → order
    ├─▶ Cek: scheme='dp', payment_status != 'lunas', not rejected, not pending pelunasan
    ├─▶ ProofUploadValidator::validate() ✓
    ├─▶ Upload ke Supabase: customer{orderId}/pelunasan_....jpg
    ├─▶ Append ke bukti_pembayaran (jadi 2 URL: DP + Pelunasan)
    ├─▶ UPDATE payment_statuses SET status='Menunggu Verifikasi', bukti_pembayaran=...
    └─▶ Return JSON: {success, redirect: 'pesanan-saya?resi=PO-XXX'}
```

---

### OrderTrackingController
**Path**: `app/Controllers/OrderTrackingController.php`

| Method | Route | Description |
|--------|-------|-------------|
| `index()` | `pesanan-saya` | Render tracking page |

**Query**: `resi` - Order code to search

**Data passed:**
- `searchedResi` - Search input
- `hasSearched` - Boolean
- `foundOrder` - Order with timeline, product meta, estimated delivery, payment flags
- `paymentMethods` - Active payment methods for pelunasan

---

### AuthController (Customer-facing Admin Auth)
**Path**: `app/Controllers/AuthController.php`

| Method | Route | Description |
|--------|-------|-------------|
| `login()` | `admin-login` | Render login, handle POST |
| `logout()` | `admin/logout` | POST - Destroy session |
| `forgotPassword()` | `admin/forgot-password` | Step 1: Request OTP |
| `forgotPasswordSend()` | `admin/forgot-password/send` | Send OTP email |
| `forgotPasswordVerify()` | `admin/forgot-password/verify` | Step 2: Verify OTP |
| `forgotPasswordReset()` | `admin/forgot-password/reset` | Step 3: Reset password |

**Login Security:**
- 5 attempts → exponential backoff lockout (5min, 10min, 20min...)
- CSRF token per session
- Regenerates session ID on login

**Forgot Password Flow:**
1. Request → sends 6-digit OTP to superadmin email (Brevo SMTP)
2. Verify → validates OTP (5 attempts, 60s cooldown, 30min window, 5 sends max)
3. Reset → updates password in `public.admins`

---

## Admin Controllers (All extend AdminController)

### AdminDashboardController
**Path**: `app/Controllers/AdminDashboardController.php`

| Method | Route | Description |
|--------|-------|-------------|
| `index()` | `admin/dashboard` | Render dashboard with stats |

**Stats from `AdminDashboardService::stats()`:**
- `total_orders`, `total_value`, `in_production_pcs`, `completed_orders`, `recent`

---

### AdminOrderController
**Path**: `app/Controllers/AdminOrderController.php` (974 lines)

#### Constants
```php
PRODUCTION_STATUSES = [
    'Menunggu Konfirmasi', 'Diproses', 'Produksi', 
    'Siap Dikirim', 'Dikirim', 'Selesai', 'Dibatalkan'
]
PAYMENT_STATUSES = ['Menunggu Verifikasi', 'DP Terverifikasi', 'Lunas', 'Ditolak']
```

#### 🔄 FLOW DATA:

##### `index()` - GET /admin/pesanan
```
GET /admin/pesanan
    │
    ▼
AdminOrderController::index() → requireLogin()
    │
    ├─▶ OrderAdminService::all() → OrderModel::getAllForAdmin() → SELECT * FROM orders_detail ORDER BY created_at DESC
    │
    ├─▶ Loop orders: decorate(each) → Enrich:
    │       ├─▶ Parse items JSON → items_list, qty_total, product_summary
    │       ├─▶ Bukti pembayaran → explode comma → uploadUrl each → proof_url
    │       └─▶ Set defaults: payment_scheme='dp', payment_status='Menunggu Verifikasi', production_status='Menunggu Konfirmasi'
    │
    └─▶ Pass ke view: orders, productionStatuses (7), paymentStatuses (4)
    
    ▼
Render: pages/admin/orders.php + scripts/admin/orders.php
```

##### `updateStatus()` - POST /admin/pesanan/status
```
POST /admin/pesanan/status {order_id, production_status}
    │
    ▼
AdminOrderController::updateStatus() → requireLogin() + requirePost() + verifyCsrf()
    │
    ├─▶ Validasi: order_id > 0, status IN PRODUCTION_STATUSES
    ├─▶ findOrder(order_id) → loop all orders cari id match
    ├─▶ BUSINESS RULE: Kalau status='Dikirim' → HARUS payment_status='Lunas' (atau DP lunas)
    │       └─▶ Cek: $isLunas = in_array($dbPayStatus, ['lunas','lunas 100%'])
    │       └─▶ Kalau scheme='dp' dan sisaBayar > 0 → TOLAK
    │
    ├─▶ OrderAdminService::updateProductionStatus(orderId, status) 
    │       └─▶ OrderModel::updateProductionStatus() → UPDATE orders SET production_status=?, updated_at=NOW()
    │
    └─▶ respondOrderMutation() → JSON {success, message, order_id, production_status} ATAU flash + redirect
```

##### `updatePayment()` - POST /admin/pesanan/pembayaran
```
POST /admin/pesanan/pembayaran {order_id, payment_status}
    │
    ▼
AdminOrderController::updatePayment() → requireLogin() + requirePost() + verifyCsrf()
    │
    ├─▶ Validasi: order_id > 0, status IN PAYMENT_STATUSES
    ├─▶ OrderAdminService::verifyPayment(orderId, status)
    │       │
    │       ├─▶ OrderModel::updatePaymentStatus() → UPDATE payment_statuses SET status_name=?, updated_at=NOW()
    │       │       └─▶ Kalau status='Lunas' → SET total_bayar = total_harga
    │       │
    │       └─▶ AUTO-TRANSITION: Kalau status IN ('Lunas','DP Terverifikasi'):
    │               OrderModel::updateProductionStatus(orderId, 'Diproses')
    │
    └─▶ respondOrderMutation() → JSON {success, message, order_id, payment_status}
```

##### `delete()` - POST /admin/pesanan/hapus
```
POST /admin/pesanan/hapus {order_id}
    │
    ▼
AdminOrderController::delete()
    │
    ├─▶ findOrder(order_id) → get bukti_pembayaran URL
    ├─▶ OrderAdminService::delete(orderId) → OrderModel::delete() → TRANSAKSI: DELETE order_items, payment_statuses, orders
    ├─▶ cleanupOrderProofFiles([proofUrl]) → Hapus dari Supabase + local uploads
    └─▶ flashSuccess + redirect ke admin/pesanan
```

##### `deleteAll()` - POST /admin/pesanan/hapus-semua
```
POST /admin/pesanan/hapus-semua {confirm_text='HAPUS SEMUA'}
    │
    ▼
AdminOrderController::deleteAll()
    │
    ├─▶ Validasi confirm_text === 'HAPUS SEMUA'
    ├─▶ OrderAdminService::deleteAll() → OrderModel::deleteAllOrders()
    │       │
    │       ├─▶ SELECT bukti_pembayaran FROM payment_statuses WHERE NOT NULL
    │       ├─▶ DELETE FROM order_items, payment_statuses, orders
    │       └─▶ Return array proof URLs
    │
    ├─▶ cleanupOrderProofFiles(allProofs) → Loop hapus Supabase + local
    └─▶ Return success/warning JSON
```

##### `export()` - GET /admin/pesanan/ekspor
```
GET /admin/pesanan/ekspor?search=xxx&status=Diproses&payment_status=Lunas&format=excel
    │
    ▼
AdminOrderController::export()
    │
    ├─▶ getFilteredOrders(search, status, paymentStatus) → Loop all orders + decorate + filter
    ├─▶ mapOrderToSheetRow(order) → 15 kolom: Tanggal, Nama, HP, Pengiriman, Alamat, COD, Kode Barang, Size, Jumlah, Total, DP, Lunas, Bukti DP, Bukti Lunas, Status
    ├─▶ sanitizeSheetRow() → Prefix '=' '+' '-' '@' dengan apostrophe (prevent formula injection)
    ├─▶ Format 'excel' → HTML table stream | 'csv' → fputcsv dengan BOM UTF-8
    └─▶ Stream download
```

##### `exportGoogleSheets()` - POST /admin/pesanan/ekspor-sheets
```
POST /admin/pesanan/ekspor-sheets {search, status, payment_status, redirect=1}
    │
    ▼
AdminOrderController::exportGoogleSheets()
    │
    ├─▶ getFilteredOrders() → filter
    ├─▶ Map ke 15 kolom
    ├─▶ POST JSON ke Google Apps Script Webhook (config/sheets.php webhook_url)
    ├─▶ Handle 301/302 redirect manual (hosting block FOLLOWLOCATION)
    ├─▶ Parse response JSON → extract spreadsheet_url
    ├─▶ Kalau redirect=1 → header Location: spreadsheet_url
    └─▶ Return JSON {success, url, count, message}
```

---

### AdminProductController
**Path**: `app/Controllers/AdminProductController.php` (530 lines)

| Method | Route | Type | Description |
|--------|-------|------|-------------|
| `index()` | `admin/produk` | GET | Product list table |
| `create()` | `admin/produk/tambah` | GET | Create form |
| `edit()` | `admin/produk/edit` | GET/POST | Edit form / handle POST save |
| `save()` | `admin/produk/simpan` / `update` | POST | Create/Update product |
| `delete()` | `admin/produk/hapus` | POST | Delete product |

**🔄 FLOW DATA:**

##### `index()` - GET /admin/produk
```
GET /admin/produk
    │
    ▼
AdminProductController::index() → requireLogin()
    │
    ├─▶ CategoryRepository::all() → SELECT * FROM categories ORDER BY jenis, category_name
    ├─▶ ProductModel::getList() → SELECT * FROM katalog (materialized view)
    └─▶ Pass: storedProducts, allCategories, flashSuccess, flashError
    
    ▼
Render: pages/admin/products.php + scripts/admin/products-table.php
```

##### `save()` - POST /admin/produk/simpan (CREATE + UPDATE)
```
POST /admin/produk/simpan (multipart/form-data)
    │
    ▼
AdminProductController::save() → requireLogin() + verifyCsrf()
    │
    ├─▶ Validasi: name required, price 1-300000, dp_price ≤ price
    ├─▶ Resolve category: category_id dari form ATAU cari by name di allCategories
    ├─▶ handleUploadedImages(productId) → Upload ke Supabase image_products/produk{id}/
    │       └─▶ Validasi: 2MB, JPG/PNG/WEBP/GIF, getimagesize() valid
    │       └─▶ Return array public URLs
    │
    EDIT MODE (edit_id > 0):
    ├─▶ ProductModel::update(edit_id, productData) → UPDATE products SET ... updated_at=NOW()
    ├─▶ Hapus gambar marked: ProductModel::deleteImagesByIds(edit_id, delete_image_ids)
    ├─▶ Reorder existing: reorderExistingImages(edit_id, existing_image_sort)
    ├─▶ Tambah gambar baru: ProductModel::addImage() dengan sort_order
    ├─▶ Pastikan primary image ada: ensurePrimaryImage()
    ├─▶ Hapus file storage yg tidak dipakai lain: isImagePathUsedElsewhere()
    └─▶ ProductModel::refreshMaterializedView() → REFRESH MATERIALIZED VIEW katalog
    
    CREATE MODE (edit_id = 0):
    ├─▶ ProductModel::create(productData) → INSERT products → return new_id
    ├─▶ Upload gambar (handleUploadedImages baru pake new_id)
    ├─▶ Loop addImage(new_id, url, is_primary=first, sort_order)
    ├─▶ Kalau tidak ada gambar → addImage placeholder
    └─▶ refreshMaterializedView()
    
    ▼
Return JSON (AJAX) atau flash + redirect
```

##### `delete()` - POST /admin/produk/hapus
```
POST /admin/produk/hapus {id}
    │
    ▼
AdminProductController::delete()
    │
    ├─▶ ProductModel::hasOrderItems(id) → SELECT 1 FROM order_items WHERE product_id=? LIMIT 1
    │       └─▶ Kalau TRUE → Return error "Masih punya riwayat pesanan"
    │
    ├─▶ ProductModel::delete(id) → TRANSAKSI:
    │       ├─▶ deleteImages(id) → DELETE FROM product_images WHERE product_id=?
    │       ├─▶ DELETE FROM products WHERE id=?
    │       └─▶ refreshMaterializedView()
    │
    └─▶ Return JSON success/error
```

---

### AdminHeroController
**Path**: `app/Controllers/AdminHeroController.php`

| Method | Route | Type | Description |
|--------|-------|------|-------------|
| `index()` | `admin/hero` | GET | Hero banner settings form |
| `save()` | `admin/hero/simpan` | POST | Save hero settings |

**Settings Saved:**
- `hero_title`, `hero_badge`, `hero_countdown_label`, `hero_countdown_deadline`
- `hero_description`, `hero_cta_text`, `hero_cta_link`
- `hero_banner_image` (single) / `hero_slider_images` (multiple JSON)
- Image upload to `web_data/hero/` via `FileStorageInterface`

---

### AdminSettingController
**Path**: `app/Controllers/AdminSettingController.php` (399 lines)

| Method | Route | Type | Description |
|--------|-------|------|-------------|
| `index()` | `admin/pengaturan` | GET | Settings page |
| `updateStatus()` | `admin/pengaturan/status` | POST | Toggle store open/closed (AJAX) |
| `save()` | `admin/pengaturan/simpan` | POST | Save all settings |

**🔄 FLOW DATA:**

##### `index()` - GET /admin/pengaturan
```
GET /admin/pengaturan
    │
    ▼
AdminSettingController::index() → requireLogin()
    │
    ├─▶ SiteSettingRepository::all() → SELECT setting_key, setting_value FROM site_settings
    ├─▶ Build storeSettings array:
    │       ├─▶ Fixed: status_toko, pesan_toko_tutup, nomor_whatsapp
    │       ├─▶ Fixed banks: BCA, Mandiri, BNI, BRI (no, nama)
    │       ├─▶ Dynamic banks: Loop all settings cari store_rekening_*_no → extract custom bank keys
    │       ├─▶ QRIS: store_qris_image
    │       └─▶ Google Sheets: google_sheets_webhook_url
    ├─▶ store_deleted_banks → JSON decode
    ├─▶ syncPaymentMethodsFromSettings(storeSettings, deletedBanks) → SYNC KE payment_methods TABLE
    │       │
    │       ├─▶ Fixed banks: BCA, Mandiri, BNI, BRI
    │       │       └─▶ Kalau di deleted_banks → deactivatePaymentMethod()
    │       │       └─▶ Kalau no rekening ada → syncPaymentMethod(nama, no, pemilik)
    │       │       └─▶ Kalau kosong → deactivate
    │       │
    │       ├─▶ Custom banks: Loop storeSettings cari rekening_*_no
    │       │       └─▶ Skip fixed + deleted
    │       │       └─▶ syncPaymentMethod(methodName, no, nama)
    │       │
    │       └─▶ QRIS: Kalau store_qris_image ada → syncPaymentMethod('QRIS', url, 'Fastender Konveksi')
    │
    └─▶ Pass ke view: settings, deletedBanks, isOpen
    
    ▼
Render: pages/admin/settings.php + scripts/admin/settings.php
```

##### `updateStatus()` - POST /admin/pengaturan/status (AJAX)
```
POST /admin/pengaturan/status {status='buka'|'tutup'}
    │
    ▼
AdminSettingController::updateStatus() → requireLogin() + verifyCsrf()
    │
    ├─▶ Normalize: 'tutup'/'closed'/'0'/'off' → 'tutup', else 'buka'
    ├─▶ SiteSettingRepository::save('store_status_toko', status)
    └─▶ Return JSON {success, status, message}
```

##### `save()` - POST /admin/pengaturan/simpan
```
POST /admin/pengaturan/simpan (multipart/form-data)
    │
    ▼
AdminSettingController::save() → requireLogin() + verifyCsrf()
    │
    ├─▶ Status toko: status_toko input → normalize → save
    ├─▶ Pesan tutup: pesan_toko_tutup → save
    ├─▶ WhatsApp: nomor_whatsapp → normalizeWaNumber() → save
    ├─▶ Deleted banks: deleted_banks[] → JSON encode → save store_deleted_banks
    ├─▶ Loop $_POST cari rekening_*_no:
    │       ├─▶ Extract bankKey (bca, mandiri, custom_bank, dll)
    │       ├─▶ Skip kalau di deleted_banks atau sudah diproses
    │       ├─▶ Save store_rekening_{bank}_no + _nama
    │       ├─▶ syncPaymentMethod(methodName, no, nama) → CREATE/UPDATE payment_methods
    │       └─▶ Kalau no kosong → deactivatePaymentMethod()
    │
    ├─▶ Fixed banks (BCA, Mandiri, BNI, BRI) yg tidak di loop:
    │       └─▶ Save + syncPaymentMethod / deactivate
    │
    ├─▶ New bank inline: new_bank_name + new_bank_no + new_bank_nama
    │       └─▶ Generate bankKey dari nama → save + sync
    │
    ├─▶ Google Sheets: google_sheets_webhook_url → save
    ├─▶ QRIS upload: $_FILES['qris_file'] → validate → upload web_data/qris/ → save store_qris_image + sync QRIS
    └─▶ Return JSON success / flash + redirect
```

##### `syncPaymentMethod()` - Private Helper
```
syncPaymentMethod(name, details, owner)
    │
    ├─▶ Kalau details kosong → return
    ├─▶ PaymentMethodModel::findIdByName(name) → SELECT id FROM payment_methods WHERE LOWER(TRIM(method_name))=LOWER(TRIM(?))
    ├─▶ Kalau ADA id → UPDATE payment_methods SET details=?, nama_pemilik=?, is_active=true, updated_at=NOW()
    └─▶ Kalau TIDAK ADA → INSERT payment_methods (method_name, details, is_active, nama_pemilik, created_at, updated_at)
    │       └─▶ Catch duplicate key → fallback UPDATE
```

##### `deactivatePaymentMethod()` - Private Helper
```
deactivatePaymentMethod(name)
    │
    └─▶ findIdByName(name) → kalau ada → UPDATE payment_methods SET is_active=false
```

---

### AdminUserController (Superadmin only)
**Path**: `app/Controllers/AdminUserController.php`

| Method | Route | Type | Description |
|--------|-------|------|-------------|
| `index()` | `admin/kelola-admin` | GET | List admins |
| `store()` | `admin/kelola-admin/tambah` | POST | Create admin |
| `delete()` | `admin/kelola-admin/hapus` | POST | Delete admin |

---

### AdminPlaceholderController
**Path**: `app/Controllers/AdminPlaceholderController.php`

| Method | Route | Description |
|--------|-------|-------------|
| `index()` | Various placeholder routes | Renders placeholder pages |

---

## Controller Base Classes

### Controller (`app/Core/Controller.php`)
```php
protected function render(string $page, array $data = [], ?string $scripts = null): void
protected function json(array $payload, int $status = 200): void
protected function redirect(string $location): void
```
- `render()` - Uses `View::page()` with layout data
- `json()` - Clean JSON response (clears output buffer)
- `redirect()` - HTTP redirect with session write close

### AdminController (`app/Controllers/AdminController.php`)
```php
protected function requireLogin(): void          // Redirects to login if not authenticated
protected function requirePost(): void           // Redirects back if not POST
protected function verifyCsrf(): void            // Validates CSRF token (exits on fail)
protected function admin(string $page, array $data = [], ?string $scripts = null): void
protected function csrfToken(): string           // Generates/returns session CSRF token
protected function flashSuccess(string $msg): void
protected function flashError(string $msg): void
protected function backToOrders(): void          // Redirect to admin/pesanan
```
- Adds to view data: `activePage`, `adminName`, `adminRole`, `orderCount`, `csrfToken`, `baseUrl`, `flashSuccess`, `flashError`

---

## Response Patterns

### AJAX Success
```php
$this->json([
    'success' => true,
    'message' => 'Operation successful',
    'data' => [...]
]);
```

### AJAX Error
```php
$this->json([
    'success' => false,
    'message' => 'Error description',
    'errors' => [...] // optional validation errors
], 422); // or 400, 404, 500
```

### Flash + Redirect (Non-AJAX)
```php
$this->flashSuccess('Success message');
$this->redirect(appUrl('admin/pesanan'));
// or
$this->flashError('Error message');
$this->backToOrders();
```

### Unified Mutation Response (`AdminOrderController::respondOrderMutation()`)
```php
private function respondOrderMutation(bool $ok, string $message, array $payload = [], int $status = 200): void
{
    if ($this->request->isAjax()) {
        $this->json(array_merge([
            'success' => $ok,
            'status'  => $ok ? 'success' : 'error',
            'message' => $message,
        ], $payload), $status);
    } else {
        if ($ok) $this->flashSuccess($message);
        else $this->flashError($message);
        $this->backToOrders();
    }
}
```

---

## Route Registration Flow

1. `config/routes.php` returns array of `['path', Controller::class, 'method']`
2. `app/bootstrap.php` creates `Router`, iterates routes → `$router->add()`
3. `public/index.php` calls `$router->dispatch($_SERVER['REQUEST_URI'], $container)`
4. `Router::dispatch()` normalizes path, looks up route, resolves controller from container, calls action

---

*Controller Reference - Complete*