# Frontend Reference - Complete Client-Side Documentation

## Architecture Overview

**Tech Stack:** Vanilla JavaScript (ES6+), CSS Custom Properties, No Framework  
**Build:** None - Direct inclusion in views  
**Module Pattern:** IIFE modules in `public/js/script.js` + inline scripts in views

---

## CSS System (`public/css/`)

### Design Tokens (`variables.css` + inline in `style.css`)

```css
:root {
    /* Colors */
    --color-ink-black: #111111;
    --color-electric-cobalt: #000aff;
    --color-primary: #2563eb;        /* Blue-600 */
    --color-primary-hover: #1d4ed8;  /* Blue-700 */
    --color-primary-light: #eff6ff;  /* Blue-50 */
    --color-success: #16a34a;        /* Green-600 */
    --color-error: #dc2626;          /* Red-600 */
    --color-warning: #f59e0b;        /* Amber-500 */
    --color-surface: #ffffff;
    --color-surface-plaster: #ecedee;
    --color-border: #e5e7eb;
    --color-border-light: #f3f4f6;
    --color-text-main: #111827;
    --color-text-muted: #6b7280;
    --color-ash: #737780;
    --color-fog: #d7d7d7;
    
    /* Spacing */
    --space-xs: 4px;
    --space-sm: 8px;
    --space-md: 16px;
    --space-lg: 24px;
    --space-xl: 32px;
    
    /* Border Radius */
    --radius-sm: 6px;
    --radius-md: 10px;
    --radius-lg: 16px;
    --radius-xl: 24px;
    --radius-full: 9999px;
    
    /* Shadows */
    --shadow-sm: 0 1px 2px rgba(0,0,0,0.05);
    --shadow-md: 0 4px 6px rgba(0,0,0,0.07);
    --shadow-lg: 0 10px 25px rgba(0,0,0,0.1);
    
    /* Transitions */
    --transition-fast: 150ms ease;
    --transition-normal: 250ms ease;
}
```

### Utility Classes (Tailwind-inspired)

```css
/* Layout */
.flex, .inline-flex, .grid, .block, .hidden
.items-center, .justify-center, .justify-between, .gap-1 ... gap-8
.w-full, .max-w-[xxx], .min-w-[xxx]

/* Typography */
.text-xs, .text-sm, .text-base, .text-lg, .text-xl, .text-2xl
.font-medium, .font-semibold, .font-bold, .font-extrabold
.text-gray-700, .text-gray-900, .text-primary, .text-success, .text-error
.truncate, .whitespace-nowrap

/* Colors */
.bg-white, .bg-blue-50, .bg-red-50, .bg-green-50, .bg-yellow-50
.border, .border-gray-200, .border-blue-400, .border-red-400
.rounded-sm, .rounded-md, .rounded-lg, .rounded-xl, .rounded-full, .rounded-2xl

/* Shadows */
.shadow-sm, .shadow-md, .shadow-lg, .shadow-xl

/* Transitions */
.transition-all, .transition-colors, .transition-transform
.duration-200, .duration-300

/* States */
.hover:border-blue-400, .hover:bg-blue-50, .hover:text-blue-600
.focus:outline-none, .focus:ring-2, .focus:ring-blue-100
.disabled:opacity-50, .disabled:cursor-not-allowed
```

### Component Classes

#### Buttons
```css
.btn-checkout.active    /* Blue, enabled */
.btn-checkout.disabled  /* Gray, disabled */
.btn-save-fastender     /* Blue pill, full width */
.btn-delete-all-orders  /* Red pill outline */
.btn-export-sheets      /* Blue pill */
.btn-modal-cancel       /* Gray pill */
.btn-modal-confirm-delete /* Red pill */
```

#### Form Controls
```css
.checkout-pill-input    /* Pill-shaped input */
.checkout-textarea-rounded
.fastender-select       /* Custom select styling */
.custom-dropdown        /* Upgraded select wrapper */
```

#### Badges
```css
.status-badge           /* Pill badge */
.proof-badge-trigger    /* Clickable payment badge */
.prod-status-dot        /* Timeline dot */
```

**Dot Variants:**
```css
.prod-status-dot.pending        /* Gray */
.prod-status-dot.verified       /* Blue (Menunggu Konfirmasi) */
.prod-status-dot.production     /* Blue (Diproses, Produksi) */
.prod-status-dot.shipped        /* Green (Siap Dikirim, Dikirim) */
.prod-status-dot.completed      /* Green (Selesai) */
.prod-status-dot.cancel         /* Red (Dibatalkan, Ditolak) */
.prod-status-dot.rejected       /* Red (Ditolak) */
.prod-status-dot.cancelled      /* Red (Dibatalkan) */
```

#### Timeline
```css
.timeline-step.done .timeline-content       /* Blue border, blue shadow, checkmark */
.timeline-step.current .timeline-content    /* Blue border, filled dot */
.timeline-step.pending .timeline-content    /* Gray border, empty dot */
.timeline-step.rejected .timeline-content   /* Red border, red bg, red X */
.timeline-step.cancelled .timeline-content  /* Red border, red bg, red X */
```

---

## JavaScript Modules (`public/js/script.js`)

### Module 1: Navbar Mobile Toggle
```js
// Toggles #navbar-menu.show on #navbar-toggle click
```

### Module 2: Hero Slider (Swiper)
```js
new Swiper('.hero-swiper', {
    loop: true,
    autoplay: { delay: 5000 },
    pagination: { el: '.swiper-pagination', clickable: true },
    navigation: { nextEl: '.swiper-button-next', prevEl: '.swiper-button-prev' }
});
```

### Module 3: Product Detail Page
**Elements:**
- Size/Color custom dropdowns (`.custom-dropdown`)
- Qty input with +/- buttons
- Custom text textarea
- Add to cart button
- Direct checkout button

**Events:**
```js
// Size/Color selection → updates hidden inputs
// Qty +/- → updates input value
// Add to cart → fetch('cart/add', {product_id, size, qty, color, custom_text})
// Direct checkout → fetch('cart/direct', {...}) → redirect to checkout
```

**Response Handling:**
```js
// Success: showToast('success'), update cart count badge
// Error: showToast('error')
```

### Module 4: Cart Page
**Elements:**
- Cart items with qty controls
- Courier select (JNE/J&T/SiCepat/Pickup)
- Pickup USMA toggle
- Summary: subtotal, shipping, total, DP total
- Checkout buttons

**Events:**
```js
// Qty +/− → fetch('cart/update', {action: 'update_qty', delta: ±1})
// Remove item → fetch('cart/update', {action: 'remove_item'})
// Clear all → fetch('cart/update', {action: 'clear_all'})
// Courier change → updates shipping cost, summary
// Pickup toggle → auto-fills USMA address, sets shipping to 0
// Checkout → redirects to checkout page
```

### Module 5: Checkout Page
**Key Features:**
- Payment proof drag-drop with preview
- Client-side image compression (canvas, max 1200px, quality 0.75)
- Payment scheme toggle (DP/Full) → updates due amount
- Pickup USMA toggle
- Form validation before submit

**Drag-Drop Implementation:**
```js
const dropzone = document.getElementById('payment-dropzone');
['dragenter', 'dragover', 'dragleave', 'drop'].forEach(evt => 
    dropzone.addEventListener(evt, e => { e.preventDefault(); e.stopPropagation(); })
);

dropzone.addEventListener('drop', e => {
    const file = e.dataTransfer.files[0];
    applyCompressedProof(file);  // Compress → validate → preview
});
```

**Image Compression:**
```js
async function applyCompressedProof(rawFile) {
    const compressFn = window.compressImageFile || (f => Promise.resolve(f));
    const compressed = await compressFn(rawFile, 1200, 1200, 0.75);
    // Create DataTransfer, set to file input, validateAndPreviewProofFile(compressed)
}
```

**Validation (`validateAndPreviewProofFile`):**
```js
// Allowed: image/jpeg, image/png, application/pdf
// Max size: 2MB
// Extension check: jpg, jpeg, png, pdf
// Preview: image → <img>, PDF → SVG icon
```

**Scheme Toggle:**
```js
function togglePaymentScheme() {
    const radios = document.getElementsByName('payment_scheme');
    // Updates paymentScheme variable
    // Toggles .active class on scheme cards
    // Calls renderCheckoutSummary() to update due amount
}
```

**Form Submit:**
```js
async function handleCheckoutSubmit(e) {
    e.preventDefault();
    // Validates proof file exists
    // Creates FormData from form
    // Sets compressed proof file if available
    // fetch('checkout/process', {method: 'POST', body: formData})
    // Success: shows modal, auto-redirects after 2s
    // Error: shows proof error message
}
```

### Module 6: Order Tracking Page
**Elements:**
- Resi search form
- Results: order card + timeline + pelunasan section

**Pelunasan Upload:**
```js
// File input → validate → fetch('checkout/pelunasan/process', FormData)
// Loading state on button
// Success: redirect to tracking page
```

### Module 7: Toast Notifications
```js
function showToast(message, type = 'info') {
    // Creates toast element with type-specific styling
    // Appends to #toast-container (fixed bottom-right)
    // Auto-removes after 4000ms
    // Types: 'success' (green), 'error' (red), 'info' (blue), 'warning' (yellow)
}
```

### Module 8: Admin Dashboard
```js
// Store status toggle → fetch('admin/pengaturan/status', {status})
// Updates UI on success
```

### Module 9: Admin Products
```js
// Image upload preview
// SortableJS for drag-drop reorder
// Delete checkboxes
// Form submit via AJAX (FormData)
```

### Module 10: Global Custom Dropdown (`.custom-dropdown`)
**Upgrades all `<select>` to custom pill dropdown.**

```js
// Creates wrapper.custom-dropdown with:
// - Hidden native select (for form submission)
// - button.dropdown-trigger (pill UI)
// - div.dropdown-menu with button.dropdown-option items

// Features:
// - Keeps native select in sync (form submit works)
// - MutationObserver watches for dynamic options
// - Keyboard: ESC to close, Arrow keys (planned)
// - Click outside to close
// - Sync API: window.FastenderCustomDropdown.sync(select)

// Usage in admin modals:
// <select name="production_status" id="modal-production-status" class="fastender-select">
// <option>Menunggu Konfirmasi</option>...
// </select>
// Auto-upgraded on DOMContentLoaded
```

**CSS for Custom Dropdown:**
```css
.dropdown-trigger { /* Pill button with chevron */ }
.dropdown-trigger.is-open .arrow-icon { transform: rotate(180deg); }
.dropdown-menu { /* Hidden by default, absolute positioned */ }
.dropdown-menu.hidden { display: none; }
.dropdown-option { /* Button items */ }
.dropdown-option.is-selected { background: #eff6ff; color: #2563eb; }
.dropdown-option:hover { background: #eff6ff; color: #2563eb; }
```

---

## Admin Scripts (`app/Views/scripts/admin/`)

### orders.php (740 lines)

**Components:**
- Table search/filter (real-time)
- Custom status dropdown (`fastender-dropdown`)
- Proof modal (`#proof-modal`)
- Timeline modal (`#status-modal`)
- Delete modals

**Proof Modal:**
```js
// Carousel navigation (prev/next)
// Multiple proof images from data-proof-urls (JSON)
// Payment status dropdown → AJAX to admin/pesanan/pembayaran
// Updates table badge on success
```

**Timeline Modal:**
```js
// Current status display
// Production status dropdown (7 statuses) → AJAX to admin/pesanan/status
// Validation: can't set Dikirim if not Lunas (server-side)
// Updates table dot badge + label on success
```

**Delete Modals:**
```js
// Single: confirm → fetch admin/pesanan/hapus
// All: type "HAPUS SEMUA" → fetch admin/pesanan/hapus-semua
```

**Export:**
```js
// Excel: window.location.href = 'admin/pesanan/ekspor?format=excel&search=...&status=...'
// Google Sheets: POST to admin/pesanan/ekspor-sheets → opens new tab with spreadsheet URL
```

### products.php
```js
// Image upload preview (multiple)
// Drag-drop reorder (updates hidden sort inputs)
// Delete checkboxes per image
// Primary badge on first image
// Form submit via AJAX
```

### settings.php
```js
// Bank management:
// - Delete checkboxes → adds to deleted_banks array
// - "Tambah Bank" dynamic form → generates keys
// QRIS upload preview
// Store status toggle (AJAX)
```

### hero.php
```js
// Single banner upload preview
// Slider multi-upload preview
// Form submit
```

---

## Key UI Patterns

### Modal System
```js
// Overlay: .modal-overlay (fixed inset-0 bg-gray-900/40 backdrop-blur-sm)
// Dialog: .modal-dialog (centered, max-width)
// Open: modal.classList.add('active')
// Close: modal.classList.remove('active'), ESC key, click overlay
// Focus trap: not implemented (TODO)
```

### Loading States
```js
// Buttons: disabled + "Menyimpan..." / "Mengunggah..." text
// Spinner SVG: animated rotation
// Toast on completion
```

### Form Validation
```js
// Client-side: required fields, email format, file type/size
// Server-side: returns 400/422 with error message
// Display: showToast(error, 'error') or inline error message
```

### Real-time Filtering
```js
// Orders table: search input + status dropdown
// Applies filter on input/change events
// Shows/hides rows, updates empty state
```

---

## Image Handling

### Product Images
- Multiple per product (`product_images` table)
- Drag-drop sort → `sort_order` column
- Primary flag → `is_primary` (exactly one)
- Admin: upload to `image_products/produk{id}/`
- Frontend: served from Supabase CDN or local `/uploads/`

### Payment Proofs
- Single (Full) or Double (DP + Pelunasan)
- Stored in `bukti_pembayaran` comma-separated
- Upload to `bukti_pembayaran/customer{orderId}/`
- Filenames: `bukti_YYYYMMDDHHMMSS_XXXXXX.jpg`, `pelunasan_YYYYMMDDHHMMSS_XXXXXX.jpg`

### Hero/QRIS/QRIS
- Hero: `web_data/hero/`
- QRIS: `web_data/qris/`
- Settings: `web_data/`

---

## Responsive Breakpoints

```css
/* Mobile First */
@media (min-width: 640px)  { /* sm */ }
@media (min-width: 768px)  { /* md */ }
@media (min-width: 1024px) { /* lg */ }
@media (min-width: 1280px) { /* xl */ }
```

**Common Patterns:**
- `w-full sm:w-auto` - Full width on mobile, auto on desktop
- `grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3` - Responsive grids
- `hidden sm:block` - Hide on mobile
- `text-xs sm:text-sm` - Responsive text

---

## Accessibility

### ARIA Attributes
- `aria-haspopup="listbox"` on dropdown triggers
- `aria-expanded="true/false"` on dropdown state
- `role="listbox"` on dropdown menus
- `role="option"` on dropdown items
- `aria-selected="true/false"` on options
- `aria-label` on icon-only buttons

### Keyboard Navigation
- ESC closes modals/dropdowns
- Tab through form fields
- Enter/Space on buttons

### Focus Management
- `focus:outline-none focus:ring-2 focus:ring-blue-100` on interactive elements
- Focus trap in modals: NOT IMPLEMENTED (TODO)

---

## Performance

### Image Optimization
- Client-side compression on checkout (1200px, 0.75 quality)
- Supabase CDN for production images
- Placeholder fallback for missing images

### Caching
- Static assets: browser cache via headers
- Product catalog: client-side in `serverProductsCatalog` (LayoutDataProvider)
- Session: cookie-backed, syncs on every change

### Lazy Loading
- Product images: IntersectionObserver for infinite scroll (catalog)
- Not implemented for other images (TODO)

---

## Browser Support

- Chrome 90+
- Firefox 88+
- Safari 14+
- Edge 90+
- Mobile browsers (iOS Safari, Chrome Android)

**Polyfills needed for older browsers:**
- `fetch` (polyfill.io)
- `Promise` (polyfill.io)
- `IntersectionObserver` (polyfill.io)

---

*Frontend Reference - Complete*