# View Reference - Complete Template Documentation

## View Architecture

```
app/Views/
├── layouts/
│   ├── main.php          # Customer layout (header, navbar, content, footer, scripts)
│   ├── header.php        # <head> + opening <body>
│   ├── navbar.php        # Navigation bar with cart, search
│   ├── footer.php        # Footer with WhatsApp link
│   └── admin/
│       ├── main.php      # Admin layout (sidebar, topbar, content, scripts)
│       ├── sidebar.php   # Admin navigation menu
│       └── topbar.php    # Admin header with user menu
├── pages/
│   ├── home.php              # Landing page
│   ├── catalog.php           # Product catalog
│   ├── product-detail.php    # Product detail + add to cart
│   ├── cart.php              # Shopping cart
│   ├── checkout.php          # Checkout form
│   ├── order-tracking.php    # Order tracking + timeline
│   ├── admin-login.php       # Admin login page
│   ├── admin-forgot-password.php  # Forgot password flow
│   └── admin/
│       ├── dashboard.php     # Admin dashboard
│       ├── orders.php        # Order management table
│       ├── products.php      # Product list (placeholder)
│       ├── product-form.php  # Product create/edit form
│       ├── settings.php      # Store settings
│       ├── hero.php          # Hero banner settings
│       └── admins.php        # Admin user management
├── scripts/
│   ├── home.php          # (empty)
│   ├── catalog.php       # Catalog filters, search
│   ├── product-detail.php # Size/color/qty, add to cart
│   ├── cart.php          # Cart updates, checkout
│   ├── checkout.js       # Payment proof, scheme toggle
│   ├── order-tracking.php # Pelunasan upload
│   └── admin/
│       ├── dashboard.php # Store status toggle
│       ├── orders.js     # Table filter, modals, export
│       ├── products.js   # Image upload, sort, delete
│       ├── settings.js   # Bank management, QRIS
│       └── hero.php      # Hero image upload
```

---

## Layout System

### Customer Layout (`layouts/main.php`)

```php
<!DOCTYPE html>
<html lang="id">
<head>
    <?= $this->capture('layouts/header', $data) ?>
</head>
<body>
    <?= $this->capture('layouts/navbar', $data) ?>
    
    <main id="main-content">
        <?= $content ?>  <!-- Page content injected here -->
    </main>
    
    <?= $this->capture('layouts/footer', $data) ?>
    
    <?= $scriptsHtml ?>  <!-- Page-specific scripts injected after footer -->
</body>
</html>
```

**View::page() flow:**
1. Captures `pages/{page}.php` → `$content`
2. Captures `scripts/{scripts}.php` → `$scriptsHtml` (optional)
3. Renders `layouts/main.php` with `$data + ['content', 'scriptsHtml']`

### Admin Layout (`layouts/admin/main.php`)

```php
<div class="admin-layout">
    <?= $this->capture('layouts/admin/sidebar', $data) ?>
    
    <div class="admin-main">
        <?= $this->capture('layouts/admin/topbar', $data) ?>
        
        <main class="admin-content">
            <?= $content ?>
        </main>
    </div>
    
    <?= $scriptsHtml ?>
</div>
```

**View::admin() flow:** Same but uses admin layouts and `pages/admin/{page}.php`

### Standalone Pages (`View::standalone()`)
Used for login pages - no layout wrapper, direct `pages/{view}.php` render.

---

## Key Customer Pages

### home.php
**Hero Section:**
- Slider (Swiper) with `$sliderImages`
- Countdown timer from `$hero['countdown_deadline']`
- CTA button → `katalog`

**Trending Products:**
- `$displayTrendingProducts` (repeated for infinite loop)
- Card component with image, name, price, badge

### catalog.php
**Filters:**
- Category tabs: All / POLSTUFF / POLNEEDS
- Search input (debounced)
- Sort dropdown: Popular / Price Low-High / Price High-Low

**Product Grid:**
- `$productCards` array with: `prod`, `firstImg`, `badgeText`, `isInitialMatch`
- Infinite scroll via IntersectionObserver
- "Tambah ke Keranjang" → AJAX to `cart/add`

### product-detail.php
**Gallery:** Main image + thumbnails (Swiper)
**Variants:**
- Size dropdown (from `sizes` comma-separated)
- Color dropdown (from `colors` comma-separated)
- Quantity input (1-99)
- Custom text input (optional, max 120 chars)
**Actions:**
- "Tambah ke Keranjang" → `cart/add` AJAX
- "Pesan Sekarang" → `cart/direct` AJAX → redirect to checkout

### cart.php
**Cart Table:**
- Item image, name, size, color, custom text
- Quantity controls (-/+) → `cart/update` AJAX
- Remove button → `cart/update` action=remove_item
- "Kosongkan Keranjang" → action=clear_all

**Summary:**
- Subtotal, Shipping (selected courier), Total
- DP Total (for DP scheme)
- Courier selector: JNE (15k), J&T (18k), SiCepat (14k), Pickup USMA (0)
- "Ambil di Sekretariat USMA" toggle → sets address auto
- "Lanjut ke Pembayaran" → `checkout` (regular)
- "Pesan Sekarang" for single item → `cart/direct`

### checkout.php
**Form Sections:**
1. **Buyer Info:** Name, Phone, Email (required, validated), Jurusan, Organisasi
2. **Shipping:** Address, Province, City, Postal Code
   - Pickup USMA toggle → auto-fills USMA address, free shipping
3. **Payment:**
   - Scheme: DP (50%) / Full (100%) - radio cards
   - Method: Bank cards (BCA, Mandiri, BRI, QRIS) - from `$paymentMethods`
   - Bank details shown for selected method
4. **Proof Upload:**
   - Drag-drop zone with preview
   - Validation: JPG/PNG/PDF, max 2MB
   - Compresses images client-side (canvas, 1200px, 0.75 quality)
5. **Terms Checkbox** + Submit

**JavaScript (`scripts/checkout.php`):**
- Payment proof drag-drop, preview, validation
- Scheme toggle updates due amount
- Pickup USMA toggle
- Form validation before submit
- AJAX submit to `checkout/process`
- Success modal → auto redirect to tracking

### order-tracking.php
**Search Form:** Resi input → GET `pesanan-saya?resi=XXX`

**Results:**
- **Not searched:** Empty state
- **Not found:** Error state
- **Found:** Order card + Timeline + Pelunasan section

**Timeline (`$foundOrder['timeline']`):**
```php
foreach ($timeline as $step) {
    $statusClass = 'done' | 'current' | 'pending' | 'rejected' | 'cancelled';
    // Card border: blue (done/current), gray (pending), red (rejected/cancelled)
    // Dot: checkmark (done), circle (current), X red (rejected/cancelled), empty (pending)
}
```

**Pelunasan Section (if `$can_pay_dp`):**
- Shows remaining amount
- Proof upload → `checkout/pelunasan/process`
- Loading state during upload

---

## Key Admin Pages

### admin/orders.php
**Header:** Total orders count, Delete All button, Export button

**Toolbar:**
- Search input (real-time filter)
- Status dropdown (custom pill dropdown): All, Menunggu Verifikasi, Menunggu Konfirmasi, Diproses, Produksi, Siap Dikirim, Dikirim, Selesai, Ditolak

**Table Columns:**
1. No. Resi + Date
2. Customer + Jurusan
3. Product Summary + Qty
4. Total + Scheme badge (DP/FULL) + Paid amount
5. Payment Status badge (click → Proof Modal)
6. Production Timeline (click → Timeline Modal)
7. Delete button

**Proof Modal (`#proof-modal`):**
- Image carousel (multiple proofs)
- Customer info, scheme, total
- Payment status dropdown → Save via AJAX `admin/pesanan/pembayaran`

**Timeline Modal (`#status-modal`):**
- Current status display
- Production status dropdown (7 statuses) → Save via AJAX `admin/pesanan/status`

**Delete Confirmation Modal**
**Delete All Confirmation Modal** (requires typing "HAPUS SEMUA")

**JavaScript (`scripts/admin/orders.php`):**
- Table filtering (search + status)
- Custom dropdown component
- Modal open/close (ESC, click overlay)
- Proof carousel navigation
- AJAX form submissions with loading states
- Export Excel/Google Sheets buttons

### admin/product-form.php
**Mode:** Create (`$isEditMode = false`) or Edit (`$isEditMode = true`, `$editProduct`)

**Fields:**
- Category (dropdown from `$allCategories`)
- Name, Price, DP Price
- Badge (optional)
- Icon Type (varsity, hoodie, etc.)
- Description, Specs, Sizes, Colors (comma-separated)

**Image Upload:**
- Multi-file input `product_images[]`
- Preview grid with drag-drop sort (SortableJS)
- Primary badge on first image
- Delete checkbox per image
- Sort order inputs: `existing_image_sort[]`, `new_images_sort`

**JavaScript (`scripts/admin/products.php`):**
- Image preview on select
- Drag-drop reorder updates hidden sort inputs
- Delete checkbox toggles
- AJAX submit with FormData

### admin/settings.php
**Sections:**

1. **Status Toko:** Toggle (buka/tutup) + Custom message textarea
2. **WhatsApp:** Input (auto-normalizes to 62 format)
3. **Bank Accounts:**
   - Fixed: BCA, Mandiri, BRI, BNI (No Rekening + Nama)
   - "Hapus" checkbox per bank → adds to `deleted_banks`
   - "Tambah Bank Baru" inline form → dynamic key generation
4. **QRIS:** File upload → preview → saves to `web_data/qris/`
5. **Google Sheets:** Webhook URL input

**JavaScript (`scripts/admin/settings.js`):**
- Bank delete checkbox handling
- Dynamic "Tambah Bank" form
- QRIS upload preview
- Store status toggle (AJAX)
- Form submit with loading state

### admin/hero.php
**Fields:**
- Title, Badge, Countdown Label, Countdown Deadline (datetime-local)
- Description, CTA Text, CTA Link
- **Banner Image:** Single upload
- **Slider Images:** Multi-upload → JSON array

**JavaScript (`scripts/admin/hero.php`):**
- Image upload previews
- Countdown deadline picker

### admin/admins.php (Superadmin only)
**Table:** ID, Nama, Email, Role, Created At
**Actions:** Tambah Admin modal, Hapus button

---

## Scripts Architecture

### Global Script (`public/js/script.js`)

**Module 1: Navbar Mobile Toggle**
```js
document.getElementById('navbar-toggle') → toggles #navbar-menu.show
```

**Module 2: Hero Slider (Swiper)**
```js
new Swiper('.hero-swiper', { loop: true, autoplay: 5000, pagination, navigation })
```

**Module 3: Product Detail**
- Size/Color dropdowns (custom pill dropdown)
- Qty input with +/- buttons
- Custom text input
- Add to cart → `fetch('cart/add', ...)`
- Direct checkout → `fetch('cart/direct', ...)`

**Module 4: Cart Page**
- Qty update buttons → `fetch('cart/update', {action: 'update_qty', delta: ±1})`
- Remove item → `action: 'remove_item'`
- Clear all → `action: 'clear_all'`
- Courier select → updates shipping cost
- Pickup USMA toggle → auto-fill address

**Module 5: Checkout**
- Payment proof drag-drop zone
- File validation (type, size)
- Image compression (canvas, max 1200px, quality 0.75)
- Scheme toggle (DP/Full) → updates due amount
- Pickup USMA toggle
- Form validation → `fetch('checkout/process', FormData)`
- Success modal with auto-redirect

**Module 6: Order Tracking**
- Resi search form
- Pelunasan upload → `fetch('checkout/pelunasan/process', FormData)`

**Module 7: Toast Notifications**
```js
window.showToast(message, type) // success, error, info, warning
```

**Module 8: Admin Dashboard**
- Store status toggle → `fetch('admin/pengaturan/status', ...)`

**Module 9: Admin Products**
- Image upload preview
- SortableJS for drag-drop reorder
- Delete checkboxes
- Form submit via AJAX

**Module 10: Global Custom Dropdown (`.custom-dropdown`)**
```js
window.FastenderCustomDropdown = {
    upgradeAll: () => document.querySelectorAll('select').forEach(upgradeSelect),
    sync: (select) => syncSelect(select),  // Updates custom UI from native select
    refresh: (select) => refreshSelect(select)
}
```
- Upgrades all `<select>` to custom pill dropdown
- Keeps native select hidden for form submission
- Syncs on `change` event
- MutationObserver watches for dynamic options

### Admin Scripts (`app/Views/scripts/admin/`)

#### orders.php (740 lines)
- Table search/filter
- Custom status dropdown (fastender-dropdown)
- Proof modal: carousel, status update
- Timeline modal: status update
- Delete modals
- Export buttons

#### products.php
- Image upload preview
- Drag-drop sort (updates hidden inputs)
- Delete handling

#### settings.js
- Bank management UI
- QRIS upload
- Store status toggle

#### hero.php
- Image upload previews

---

## Custom Components

### Pill Dropdown (`.fastender-dropdown`)
Used in admin orders toolbar.
```html
<div class="fastender-dropdown" id="order-status-dropdown">
    <input type="hidden" id="filter-order-status" value="all">
    <button id="order-status-dropdown-btn" aria-haspopup="listbox" aria-expanded="false">
        <span id="order-status-dropdown-label">Semua Status</span>
        <svg class="fastender-dropdown-chevron">...</svg>
    </button>
    <ul class="fastender-dropdown-menu" id="order-status-dropdown-menu" role="listbox">
        <li><button class="fastender-dropdown-item is-active" data-value="all">Semua Status</button></li>
        <li><button class="fastender-dropdown-item" data-value="Menunggu Konfirmasi">Menunggu Konfirmasi</button></li>
        ...
    </ul>
</div>
```
JS handles: toggle, item selection, filter update, keyboard (ESC), click outside.

### Custom Select (`.custom-dropdown`)
Upgraded from native `<select>` by `FastenderCustomDropdown`.
```js
// Creates: wrapper.custom-dropdown > select(hidden) + button.dropdown-trigger + div.dropdown-menu
// Options become button.dropdown-option
// Syncs on native select change
// MutationObserver re-builds on option changes
```

### Toast System
```js
function showToast(message, type = 'info') {
    // Creates toast element, appends to #toast-container
    // Auto-removes after 4s
    // Types: success (green), error (red), info (blue), warning (yellow)
}
```

---

## Data Flow to Views

### Customer Pages (via `LayoutDataProvider::data()`)
Every page receives:
- `cartCount` - for navbar badge
- `currentSearchVal` - for search input persistence
- `footerWaNumber` / `footerWaLink` - WhatsApp contact
- `serverProductsCatalog` - full product list (for client-side filtering)

### Admin Pages (via `AdminController::admin()`)
Every admin page receives:
- `activePage` - current page identifier
- `adminName` / `adminRole` - from session
- `orderCount` - for sidebar badge
- `csrfToken` - for forms
- `baseUrl` - for asset URLs
- `flashSuccess` / `flashError` - one-time messages

### Page-Specific Data
Each controller adds its own data array to `render()` or `admin()`.

---

## Template Helpers (in views)

### `formatRupiah(int $amount): string`
```php
'Rp ' . number_format($amount, 0, ',', '.')
```

### `formatWibDateTime(?string $datetime): string`
```php
$dt = $datetime ? new DateTime($datetime) : new DateTime();
return $dt->format('d M Y, H:i') . ' WIB';
```

### `formatWhatsAppUrl(string $number, string $message): string`
```php
$num = preg_replace('/\D/', '', $number);
if (str_starts_with($num, '0')) $num = '62' . substr($num, 1);
return 'https://wa.me/' . $num . '?text=' . urlencode($message);
```

### `sanitize($input): string`
```php
htmlspecialchars(strip_tags(trim($input)), ENT_QUOTES, 'UTF-8')
```

### `appUrl(string $path): string`
```php
$base = rtrim((string)($_SERVER['SCRIPT_NAME'] ?? ''), 'index.php');
return $base . ltrim($path, '/');
```

### `appBaseUrl(): string`
```php
$base = rtrim((string)($_SERVER['SCRIPT_NAME'] ?? ''), 'index.php');
return $base;
```

### `uploadUrl(string $path): string`
Converts storage path to public URL (Supabase or local).

---

*View Reference - Complete*