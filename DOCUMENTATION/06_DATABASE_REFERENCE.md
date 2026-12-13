# Database Reference - Complete Schema Documentation

## Overview

**Database:** PostgreSQL (Supabase via Transaction Pooler)  
**Connection:** `pgsql:host=aws-0-ap-northeast-2.pooler.supabase.com;port=5432;dbname=postgres;sslmode=require`  
**Timezone:** Asia/Jakarta (set per connection)  
**Naming Convention:** `snake_case` tables/columns, `public` schema

---

## Core Tables

### 1. `public.orders` - Main Order Table

```sql
CREATE TABLE public.orders (
    id                  SERIAL PRIMARY KEY,
    admin_id            INTEGER REFERENCES public.admins(id),   -- Admin who created/processed
    order_code          VARCHAR(50) UNIQUE NOT NULL,            -- PO-YYYYMMDD-XXXXXX
    customer_name       VARCHAR(255) NOT NULL,
    customer_phone      VARCHAR(30) NOT NULL,
    customer_email      VARCHAR(255),
    jurusan             VARCHAR(100),
    organization        VARCHAR(100),
    shipping_address    TEXT,
    province            VARCHAR(100),
    city                VARCHAR(100),
    courier             VARCHAR(20),                            -- '15000', '18000', '14000', '0'
    shipping_cost       BIGINT DEFAULT 0,
    subtotal            BIGINT NOT NULL DEFAULT 0,
    total_price         BIGINT NOT NULL DEFAULT 0,
    dp_amount           BIGINT NOT NULL DEFAULT 0,
    payment_method_id   INTEGER REFERENCES public.payment_methods(id),
    production_status   VARCHAR(50) DEFAULT 'Menunggu Konfirmasi Admin',
    notes               TEXT,
    created_at          TIMESTAMP DEFAULT NOW(),
    updated_at          TIMESTAMP DEFAULT NOW()
);
```

**Indexes:**
- `orders_pkey` (PRIMARY KEY on `id`)
- `orders_order_code_key` (UNIQUE on `order_code`)
- `idx_orders_admin` on `admin_id`
- `idx_orders_code` on `order_code`
- `idx_orders_payment_method` on `payment_method_id`

**Production Status Values (DEFAULT: `Menunggu Konfirmasi Admin`):**
| Status | Description |
|--------|-------------|
| `Menunggu Konfirmasi Admin` | Default new order |
| `Diproses` | Payment verified (auto-set) |
| `Produksi` | In production |
| `Siap Dikirim` | Ready to ship |
| `Dikirim` | Shipped (requires Lunas) |
| `Selesai` | Completed |
| `Dibatalkan` | Cancelled by admin |

**Courier Values:**
| Value | Label | Cost |
|-------|-------|------|
| `15000` | JNE Reguler | 15,000 |
| `18000` | J&T Express | 18,000 |
| `14000` | SiCepat REG | 14,000 |
| `0` | Ambil di Sekretariat USMA / COD | 0 |

---

### 2. `public.order_items` - Order Line Items

```sql
CREATE TABLE public.order_items (
    id                  SERIAL PRIMARY KEY,
    order_id            INTEGER NOT NULL REFERENCES public.orders(id) ON DELETE CASCADE,
    product_id          INTEGER REFERENCES public.products(id),
    product_name        VARCHAR(255) NOT NULL,
    size                VARCHAR(30),
    color               VARCHAR(40),
    custom_text         TEXT,
    quantity            INTEGER NOT NULL DEFAULT 1,
    price               BIGINT NOT NULL DEFAULT 0,           -- Unit price at order time
    subtotal            BIGINT NOT NULL DEFAULT 0,           -- price * quantity
    created_at          TIMESTAMP DEFAULT NOW()
);
```

**Indexes:**
- `order_items_pkey` (PRIMARY KEY on `id`)
- `idx_order_items_order` on `order_id` (FK)
- `idx_order_items_product` on `product_id` (FK)

**Foreign Keys:**
- `fk_order_items_order` → `orders.id` (ON DELETE CASCADE)
- `fk_order_items_product` → `products.id`

---

### 3. `public.payment_statuses` - Payment Tracking

```sql
CREATE TABLE public.payment_statuses (
    id                  SERIAL PRIMARY KEY,
    order_id            INTEGER UNIQUE NOT NULL REFERENCES public.orders(id) ON DELETE CASCADE,
    status_name         VARCHAR(50) NOT NULL,                -- No default in DB, set by app
    payment_scheme      VARCHAR(10) NOT NULL,                -- 'dp' or 'full'
    total_harga         BIGINT NOT NULL DEFAULT 0,           -- Order total (same as orders.total_price)
    total_bayar         BIGINT NOT NULL DEFAULT 0,           -- Amount paid so far
    bukti_pembayaran    TEXT,                                -- Comma-separated URLs (DP, Pelunasan)
    created_at          TIMESTAMP DEFAULT NOW(),
    updated_at          TIMESTAMP DEFAULT NOW()
);
```

**Indexes:**
- `payment_statuses_pkey` (PRIMARY KEY on `id`)
- `payment_statuses_order_id_key` (UNIQUE on `order_id`)
- `idx_payment_statuses_order` on `order_id`
- `idx_payment_statuses_status` on `status_name`

**Foreign Keys:**
- `fk_payment_statuses_order` → `orders.id` (ON DELETE CASCADE)

**Payment Status Values:**
| Status | Description |
|--------|-------------|
| `Menunggu Verifikasi` | Default, proof uploaded |
| `DP Terverifikasi` | Admin verified DP proof |
| `Lunas` | Fully paid (auto-sets total_bayar = total_harga) |
| `Ditolak` | Admin rejected proof |

**Bukti Pembayaran Format:**
- Single proof (Full/DP): `https://supabase.co/storage/v1/object/public/bukti_pembayaran/customer{id}/bukti_....jpg`
- Two proofs (DP + Pelunasan): `url1,url2` (DP first, pelunasan second)
- Pelunasan filename prefix: `pelunasan_`

---

### 4. `public.products` - Product Catalog

```sql
CREATE TABLE public.products (
    id                  SERIAL PRIMARY KEY,
    category_id         INTEGER NOT NULL REFERENCES public.categories(id),
    name                VARCHAR(255) NOT NULL,
    price               BIGINT NOT NULL DEFAULT 0,           -- Full price
    dp_price            BIGINT NOT NULL DEFAULT 0,           -- DP amount (usually 50%)
    badge               VARCHAR(50),
    description         TEXT,
    specs               TEXT,                                -- Comma-separated
    sizes               TEXT,                                -- Comma-separated
    colors              TEXT,                                -- Comma-separated
    icon_type           VARCHAR(30),                         -- 'varsity', 'hoodie', 'jas', 'kaos', etc.
    created_at          TIMESTAMP DEFAULT NOW(),
    updated_at          TIMESTAMP DEFAULT NOW()
);
```

**Indexes:**
- `products_pkey` (PRIMARY KEY on `id`)
- `idx_products_category_id` on `category_id` (FK)

**Foreign Keys:**
- `fk_products_category` → `categories.id`

**Note:** Columns `quota_current`, `quota_target`, `batch` from ProductModel::create() do NOT exist in database.

---

### 5. `public.product_images` - Product Images

```sql
CREATE TABLE public.product_images (
    id                  SERIAL PRIMARY KEY,
    product_id          INTEGER NOT NULL REFERENCES public.products(id) ON DELETE CASCADE,
    image_path          TEXT NOT NULL,
    is_primary          SMALLINT NOT NULL DEFAULT 0,         -- 0/1 (not boolean)
    sort_order          INTEGER NOT NULL DEFAULT 0,
    created_at          TIMESTAMP DEFAULT NOW()
);
```

**Indexes:**
- `product_images_pkey` (PRIMARY KEY on `id`)
- `idx_product_images_product` on `product_id` (FK)

**Foreign Keys:**
- `fk_product_images` → `products.id` (ON DELETE CASCADE)

**Note:** `is_primary` uses `SMALLINT` (0/1), not boolean. Exactly one per product enforced in application.

---

### 6. `public.categories` - Product Categories

```sql
CREATE TABLE public.categories (
    id                  SERIAL PRIMARY KEY,
    category_name       VARCHAR(100) NOT NULL,
    jenis               VARCHAR(50),                         -- 'POLSTUFF', 'POLNEEDS'
    created_at          TIMESTAMP DEFAULT NOW()
);
```

**Indexes:**
- `categories_pkey` (PRIMARY KEY on `id`)
- `categories_category_name_key` (UNIQUE on `category_name`)

**Note:** Column is `jenis` (not `parent_category` as in some docs).

---

### 7. `public.site_settings` - Key-Value Configuration

```sql
CREATE TABLE public.site_settings (
    id                  SERIAL PRIMARY KEY,
    setting_key         VARCHAR(100) UNIQUE NOT NULL,
    setting_value       TEXT,
    created_at          TIMESTAMP DEFAULT NOW(),
    updated_at          TIMESTAMP DEFAULT NOW()
);
```

**Indexes:**
- `site_settings_pkey` (PRIMARY KEY on `id`)
- `site_settings_setting_key_key` (UNIQUE on `setting_key`)

**Note:** Uses `id` as PK (serial), `setting_key` has unique index but is NOT the primary key.

---

### 8. `public.payment_methods` - Payment Methods

```sql
CREATE TABLE public.payment_methods (
    id                  SERIAL PRIMARY KEY,
    method_name         VARCHAR(50) UNIQUE NOT NULL,         -- 'BCA', 'Mandiri', 'QRIS', etc.
    details             TEXT,                                -- Account number or QRIS URL
    is_active           BOOLEAN NOT NULL DEFAULT TRUE,
    nama_pemilik        VARCHAR(100) DEFAULT 'Fastender Konveksi',
    created_at          TIMESTAMP DEFAULT NOW(),
    updated_at          TIMESTAMP DEFAULT NOW()
);
```

**Indexes:**
- `payment_methods_pkey` (PRIMARY KEY on `id`)
- `payment_methods_method_name_key` (UNIQUE on `method_name`)

**Sync Logic:** Auto-synced from `site_settings` store_rekening_* keys.

---

### 9. `public.admins` - Admin Users

```sql
CREATE TABLE public.admins (
    id                  SERIAL PRIMARY KEY,
    nama                VARCHAR(100) NOT NULL,
    email               VARCHAR(255) UNIQUE NOT NULL,
    password            VARCHAR(255) NOT NULL,               -- bcrypt hash
    role                VARCHAR(20) NOT NULL DEFAULT 'operator',  -- 'admin' | 'super_admin' | 'operator'
    created_at          TIMESTAMP DEFAULT NOW(),
    failed_attempts     INTEGER DEFAULT 0,
    locked_until        TIMESTAMP WITH TIME ZONE,
    device_fingerprint  VARCHAR(255),
    last_failed_attempt TIMESTAMP WITH TIME ZONE
);
```

**Indexes:**
- `admins_pkey` (PRIMARY KEY on `id`)
- `admins_email_key` (UNIQUE on `email`)
- `idx_admins_device_fingerprint` on `device_fingerprint`
- `idx_admins_locked_until` on `locked_until`

**Roles:** `super_admin`, `admin`, `operator` (default: `operator`)

**Security Columns:** `failed_attempts`, `locked_until`, `device_fingerprint`, `last_failed_attempt` for brute-force protection.

---

## Views

### `orders_detail` (View)

```sql
SELECT 
    o.id,
    o.order_code,
    o.customer_name,
    o.customer_phone,
    o.customer_email,
    o.jurusan,
    o.organization,
    o.shipping_address,
    o.province,
    o.city,
    o.courier,
    o.shipping_cost,
    o.subtotal,
    o.total_price,
    o.dp_amount,
    o.payment_method_id,
    o.production_status,
    o.notes,
    o.created_at,
    o.updated_at,
    pm.method_name AS payment_method,
    ps.status_name AS payment_status,
    ps.payment_scheme,
    ps.total_harga,
    ps.total_bayar,
    ps.bukti_pembayaran,
    (
        SELECT jsonb_agg(jsonb_build_object(
            'product_name', oi.product_name,
            'size', oi.size,
            'color', oi.color,
            'custom_text', oi.custom_text,
            'quantity', oi.quantity,
            'price', oi.price,
            'subtotal', oi.subtotal
        ) ORDER BY oi.id)
        FROM order_items oi
        WHERE oi.order_id = o.id
    ) AS items
FROM orders o
JOIN payment_methods pm ON pm.id = o.payment_method_id
LEFT JOIN payment_statuses ps ON ps.order_id = o.id;
```

**Note:** Uses `JOIN` (not LEFT JOIN) for `payment_methods`, so orders without payment_method are excluded.

---

### `katalog` (Materialized View)

```sql
SELECT 
    p.id,
    p.category_id,
    p.name,
    p.price,
    p.dp_price,
    p.badge,
    p.description,
    p.specs,
    p.sizes,
    p.colors,
    p.icon_type,
    p.created_at,
    p.updated_at,
    c.category_name,
    c.jenis,
    COALESCE((
        SELECT json_agg(pi.image_path ORDER BY pi.is_primary DESC, pi.sort_order, pi.id)
        FROM product_images pi
        WHERE pi.product_id = p.id
    ), '[]'::json) AS images
FROM products p
LEFT JOIN categories c ON c.id = p.category_id;
```

**Indexes:**
- `katalog_id_idx` (UNIQUE on `id`)

**Note:** Does NOT include `total_ordered` column (ProductModel::getList() expects it but it's not in the view). Refreshed by `ProductModel::refreshMaterializedView()`.

---

## Key Relationships Diagram

```
┌─────────────┐       ┌─────────────────────┐       ┌──────────────────┐
│   orders    │       │  payment_statuses   │       │ payment_methods  │
│             │       │                     │       │                  │
│ id (PK)     │◄──────│ order_id (UNIQUE FK)│       │ id (PK)          │
│ admin_id FK │       │ status_name         │       │ method_name      │
│ payment_    │       │ payment_scheme      │       │ details          │
│ method_id FK│───────┘ total_harga         │       │ is_active        │
│             │       │ total_bayar         │       └──────────────────┘
│ production_ │       │ bukti_pembayaran    │
│ status      │
└──────┬──────┘       └─────────────────────┘
       │ 1:N
       ▼
┌─────────────────┐       ┌──────────────┐
│  order_items    │       │  products    │
│                 │ N:1   │              │
│ order_id (FK)   │◄──────│ id (PK)      │
│ product_id (FK) │───────┤ category_id  │
│ quantity        │       │ price        │
│ price           │       │ dp_price     │
└────────┬────────┘       └──────┬───────┘
         │                       │
         │                       ▼
         │              ┌─────────────────┐
         │              │ product_images  │
         │              │                 │ N:1
         └──────────────│ product_id (FK) │
                        │ image_path      │
                        │ is_primary      │
                        │ sort_order      │
                        └─────────────────┘
```

---

## Foreign Keys Summary

| Table | Column | References | On Delete |
|-------|--------|------------|-----------|
| `orders` | `admin_id` | `admins.id` | SET NULL |
| `orders` | `payment_method_id` | `payment_methods.id` | SET NULL |
| `order_items` | `order_id` | `orders.id` | CASCADE |
| `order_items` | `product_id` | `products.id` | SET NULL |
| `payment_statuses` | `order_id` | `orders.id` | CASCADE |
| `products` | `category_id` | `categories.id` | SET NULL |
| `product_images` | `product_id` | `products.id` | CASCADE |

---

## Common Queries

### Get Order with Full Details (for tracking)
```sql
SELECT * FROM orders_detail WHERE order_code = 'PO-20261213-ABC123';
```

### Admin Order List (with filters)
```sql
SELECT * FROM orders_detail 
WHERE production_status = 'Diproses' 
  AND payment_status = 'DP Terverifikasi'
ORDER BY created_at DESC;
```

### Product Catalog with Category Filter
```sql
SELECT * FROM katalog 
WHERE category_name = 'Kaos' 
ORDER BY created_at DESC;
```

### Total Ordered Quantities (valid orders only)
```sql
WITH valid_orders AS (
    SELECT o.id
    FROM public.orders o
    LEFT JOIN public.payment_statuses ps ON ps.order_id = o.id
    WHERE ps.status_name IS NULL 
       OR ps.status_name NOT IN ('Ditolak', 'Dibatalkan', 'Batal')
)
SELECT oi.product_id, COALESCE(SUM(oi.quantity), 0) AS total_qty
FROM public.order_items oi
JOIN valid_orders vo ON vo.id = oi.order_id
GROUP BY oi.product_id;
```

### Dashboard Stats
```sql
-- Total orders
SELECT COUNT(*) FROM public.orders WHERE production_status != 'Keranjang';

-- Total value (paid orders)
SELECT SUM(total_price) FROM orders_detail 
WHERE payment_status IN ('Lunas', 'DP Terverifikasi');

-- In production pieces
SELECT SUM(qty) FROM (
    SELECT 
        CASE 
            WHEN production_status IN ('Diproses', 'Produksi') THEN qty_total
            WHEN production_status IN ('Siap Dikirim', 'Dikirim', 'Selesai') AND payment_status IN ('Lunas', 'DP Terverifikasi') THEN 0
            WHEN production_status NOT IN ('Dibatalkan', 'Ditolak', 'Batal') 
                 AND production_status NOT IN ('Diproses', 'Produksi', 'Siap Dikirim', 'Dikirim', 'Selesai') THEN qty_total
            ELSE 0
        END as qty
    FROM orders_detail
) sub;
```

---

## Migration Notes

### Adding New Columns
1. Add column via SQL
2. Update Model methods (`createWithItems`, `decorate`, etc.)
3. Update View templates if displayed
4. Update `orders_detail` view if needed
5. Refresh `katalog` if product-related

### Adding New Status
1. Add to `AdminOrderController::PRODUCTION_STATUSES` or `PAYMENT_STATUSES`
2. Update `AdminDashboardService` constants
3. Update `OrderTimelineBuilder` stages
4. Update `productionBadge` / `productionDotClass` in views
5. Update `OrderAdminService::VERIFIED_STATUSES` if payment status

---

*Database Reference - Complete (Updated to match actual schema)*
    updated_at          TIMESTAMP DEFAULT NOW()
);
```

**Payment Status Values:**
| Status | Description |
|--------|-------------|
| `Menunggu Verifikasi` | Default, proof uploaded |
| `DP Terverifikasi` | Admin verified DP proof |
| `Lunas` | Fully paid (auto-sets total_bayar = total_harga) |
| `Ditolak` | Admin rejected proof |

**Bukti Pembayaran Format:**
- Single proof (Full/DP): `https://supabase.co/storage/v1/object/public/bukti_pembayaran/customer{id}/bukti_....jpg`
- Two proofs (DP + Pelunasan): `url1,url2` (DP first, pelunasan second)
- Pelunasan filename prefix: `pelunasan_`

---

### 4. `public.products` - Product Catalog

```sql
CREATE TABLE public.products (
    id                  SERIAL PRIMARY KEY,
    category_id         INTEGER REFERENCES public.categories(id),
    name                VARCHAR(255) NOT NULL,
    price               INTEGER NOT NULL,              -- Full price
    dp_price            INTEGER NOT NULL,              -- DP amount (usually 50%)
    badge               VARCHAR(50),                   -- 'PO Baru', 'Best Seller', etc.
    description         TEXT,
    specs               TEXT,                          -- Comma-separated
    sizes               TEXT,                          -- Comma-separated (S, M, L, XL, XXL, 3XL)
    colors              TEXT,                          -- Comma-separated (Hitam, Putih, Navy, Olive)
    icon_type           VARCHAR(30),                   -- 'varsity', 'hoodie', 'jas', 'kaos', etc.
    created_at          TIMESTAMP DEFAULT NOW(),
    updated_at          TIMESTAMP DEFAULT NOW()
);
```

**Indexes:**
- `category_id` (FK)
- `name` (for search)

---

### 5. `public.product_images` - Product Images

```sql
CREATE TABLE public.product_images (
    id                  SERIAL PRIMARY KEY,
    product_id          INTEGER NOT NULL REFERENCES public.products(id) ON DELETE CASCADE,
    image_path          TEXT NOT NULL,                 -- Supabase URL or local path
    is_primary          BOOLEAN DEFAULT FALSE,         -- Exactly one per product
    sort_order          INTEGER DEFAULT 0,             -- Display order
    created_at          TIMESTAMP DEFAULT NOW()
);
```

**Constraints:**
- Partial unique index on `(product_id, is_primary) WHERE is_primary = true` (enforced in application)

---

### 6. `public.categories` - Product Categories

```sql
CREATE TABLE public.categories (
    id                  SERIAL PRIMARY KEY,
    category_name       VARCHAR(100) NOT NULL,
    jenis               VARCHAR(50),                   -- 'POLSTUFF', 'POLNEEDS'
    created_at          TIMESTAMP DEFAULT NOW()
);
```

**Sample Data:**
| id | category_name | jenis |
|----|---------------|-------|
| 1 | Workshirt | POLNEEDS |
| 2 | Jas almamater | POLNEEDS |
| 3 | Jas Lab | POLNEEDS |
| 4 | Kaos | POLSTUFF |
| 5 | Keychain | POLSTUFF |
| 6 | Totebag | POLSTUFF |
| 7 | Sticker | POLSTUFF |

---

### 7. `public.site_settings` - Key-Value Configuration

```sql
CREATE TABLE public.site_settings (
    setting_key         VARCHAR(100) PRIMARY KEY,
    setting_value       TEXT,
    created_at          TIMESTAMP DEFAULT NOW(),
    updated_at          TIMESTAMP DEFAULT NOW()
);
```

**Key Settings:**

| Key | Description | Example |
|-----|-------------|---------|
| `store_status_toko` | Store open/closed | `buka` / `tutup` |
| `store_pesan_toko_tutup` | Closed message | `Pre-Order ditutup...` |
| `store_nomor_whatsapp` | WhatsApp number | `6281234567890` |
| `store_rekening_bca_no` | BCA account | `1234567890` |
| `store_rekening_bca_nama` | BCA name | `Fastender Konveksi` |
| `store_rekening_mandiri_no` | Mandiri account | `0987654321` |
| `store_rekening_mandiri_nama` | Mandiri name | `Fastender Konveksi` |
| `store_rekening_bni_no` | BNI account | `1122334455` |
| `store_rekening_bni_nama` | BNI name | `Fastender Konveksi` |
| `store_rekening_bri_no` | BRI account | `5566778899` |
| `store_rekening_bri_nama` | BRI name | `Fastender Konveksi` |
| `store_rekening_{custom}_no` | Custom bank | Dynamic |
| `store_rekening_{custom}_nama` | Custom bank name | Dynamic |
| `store_deleted_banks` | Deleted bank keys | `["bni","custom_bank"]` |
| `store_qris_image` | QRIS image URL | `https://supabase.co/.../qris_xxx.jpg` |
| `google_sheets_webhook_url` | GAS webhook | `https://script.google.com/.../exec` |
| `hero_title` | Hero title | `Pre-Order Angkatan 2026` |
| `hero_badge` | Hero badge | `Terbatas` |
| `hero_countdown_label` | Countdown label | `Berakhir dalam` |
| `hero_countdown_deadline` | Countdown deadline | `2026-12-31 23:59:59` |
| `hero_description` | Hero description | HTML/text |
| `hero_cta_text` | CTA button text | `Pesan Sekarang` |
| `hero_cta_link` | CTA link | `katalog` |
| `hero_banner_image` | Single banner | `assets/images/hero.jpg` |
| `hero_slider_images` | Slider images | `["url1","url2"]` JSON |
| `superadmin_reset_otp` | OTP state | JSON (see below) |

**OTP State JSON (`superadmin_reset_otp`):**
```json
{
    "otp_hash": "$2y$10$...",
    "expiry": 1734567890,
    "admin_id": 1,
    "attempts": 0,
    "sent_at": 1734567830,
    "send_count": 1,
    "window_start": 1734567830,
    "lock_level": 0,
    "reason": "attempts"
}
```

---

### 8. `public.payment_methods` - Payment Methods (Synced from Settings)

```sql
CREATE TABLE public.payment_methods (
    id                  SERIAL PRIMARY KEY,
    method_name         VARCHAR(50) NOT NULL,          -- 'BCA', 'Mandiri', 'QRIS', etc.
    details             TEXT,                          -- Account number or QRIS URL
    nama_pemilik        VARCHAR(100) DEFAULT 'Fastender Konveksi',
    is_active           BOOLEAN DEFAULT TRUE,
    created_at          TIMESTAMP DEFAULT NOW(),
    updated_at          TIMESTAMP DEFAULT NOW()
);
```

**Sync Logic (AdminSettingController):**
- Reads all `store_rekening_*_no` from site_settings
- Creates/updates payment_methods
- Deactivates if bank in `store_deleted_banks` or no account number
- QRIS always active if `store_qris_image` exists

---

### 9. `public.admins` - Admin Users

```sql
CREATE TABLE public.admins (
    id                  SERIAL PRIMARY KEY,
    nama                VARCHAR(100) NOT NULL,
    email               VARCHAR(255) UNIQUE NOT NULL,
    password            VARCHAR(255) NOT NULL,         -- bcrypt hash
    role                VARCHAR(20) DEFAULT 'admin',   -- 'admin' | 'super_admin'
    created_at          TIMESTAMP DEFAULT NOW()
);
```

**Roles:**
- `admin` - Standard admin (orders, products, settings)
- `super_admin` - Can manage admin users (`admin/kelola-admin`)

---

## Views

### `orders_detail` (View)

Combines orders + payment_statuses + payment_methods + order_items (JSON)

```sql
CREATE VIEW orders_detail AS
SELECT 
    o.*,
    pm.method_name as payment_method,
    ps.status_name as payment_status,
    ps.payment_scheme,
    ps.total_harga,
    ps.total_bayar,
    ps.bukti_pembayaran,
    (
        SELECT json_agg(json_build_object(
            'product_id', oi.product_id,
            'product_name', oi.product_name,
            'size', oi.size,
            'color', oi.color,
            'custom_text', oi.custom_text,
            'quantity', oi.quantity,
            'price', oi.price,
            'subtotal', oi.subtotal
        ))
        FROM public.order_items oi
        WHERE oi.order_id = o.id
    ) as items
FROM public.orders o
LEFT JOIN public.payment_statuses ps ON ps.order_id = o.id
LEFT JOIN public.payment_methods pm ON pm.id = o.payment_method_id;
```

**Columns:** All order columns + payment_method, payment_status, payment_scheme, total_harga, total_bayar, bukti_pembayaran, items (JSON array)

---

### `katalog` (Materialized View)

Pre-computed catalog for fast frontend queries.

```sql
CREATE MATERIALIZED VIEW katalog AS
SELECT 
    p.id,
    p.name,
    p.price,
    p.dp_price,
    p.badge,
    p.icon_type,
    p.category_id,
    c.category_name,
    c.jenis,
    COALESCE(
        (SELECT json_agg(json_build_object('image_path', pi.image_path, 'is_primary', pi.is_primary, 'sort_order', pi.sort_order)
         ORDER BY pi.is_primary DESC, pi.sort_order, pi.id)
         FROM public.product_images pi WHERE pi.product_id = p.id),
        '[]'::json
    ) as images,
    p.specs,
    p.sizes,
    p.colors,
    p.description,
    COALESCE((
        SELECT SUM(oi.quantity)::int
        FROM public.order_items oi
        JOIN public.orders o ON o.id = oi.order_id
        LEFT JOIN public.payment_statuses ps ON ps.order_id = o.id
        WHERE oi.product_id = p.id
          AND (ps.status_name IS NULL OR ps.status_name NOT IN ('Ditolak', 'Dibatalkan', 'Batal'))
    ), 0) as total_ordered
FROM public.products p
LEFT JOIN public.categories c ON c.id = p.category_id
ORDER BY p.created_at DESC;
```

**Refreshed by:** `ProductModel::refreshMaterializedView()` after every product create/update/delete.

**Columns:** All product fields + `category_name`, `jenis`, `images` (JSON), `total_ordered`

---

## Key Relationships Diagram

```
┌─────────────┐       ┌─────────────────────┐       ┌──────────────────┐
│   orders    │───────│  payment_statuses   │       │ payment_methods  │
│             │ 1:1   │                     │       │                  │
│ id (PK)     │◄──────│ order_id (PK, FK)   │       │ id (PK)          │
│ payment_    │       │ status_name         │       │ method_name      │
│ method_id   │───────┘ payment_scheme      │       │ details          │
│             │       │ total_harga         │       │ is_active        │
│ production_ │       │ total_bayar         │       └──────────────────┘
│ status      │       │ bukti_pembayaran    │
└──────┬──────┘       └─────────────────────┘
       │ 1:N
       ▼
┌─────────────────┐       ┌──────────────┐
│  order_items    │       │  products    │
│                 │ N:1   │              │
│ order_id (FK)   │◄──────│ id (PK)      │
│ product_id (FK) │───────┤ category_id  │
│ quantity        │       │ price        │
│ price           │       │ dp_price     │
└────────┬────────┘       └──────┬───────┘
         │                       │
         │                       ▼
         │              ┌─────────────────┐
         │              │ product_images  │
         │              │                 │ N:1
         └──────────────│ product_id (FK) │
                        │ image_path      │
                        │ is_primary      │
                        │ sort_order      │
                        └─────────────────┘
```

---

## Common Queries

### Get Order with Full Details (for tracking)
```sql
SELECT * FROM orders_detail WHERE order_code = 'PO-20261213-ABC123';
```

### Admin Order List (with filters)
```sql
SELECT * FROM orders_detail 
WHERE production_status = 'Diproses' 
  AND payment_status = 'DP Terverifikasi'
ORDER BY created_at DESC;
```

### Product Catalog with Category Filter
```sql
SELECT * FROM katalog 
WHERE category_name = 'Kaos' 
ORDER BY created_at DESC;
```

### Total Ordered Quantities (valid orders only)
```sql
WITH valid_orders AS (
    SELECT o.id
    FROM public.orders o
    LEFT JOIN public.payment_statuses ps ON ps.order_id = o.id
    WHERE ps.status_name IS NULL 
       OR ps.status_name NOT IN ('Ditolak', 'Dibatalkan', 'Batal')
)
SELECT oi.product_id, COALESCE(SUM(oi.quantity), 0) AS total_qty
FROM public.order_items oi
JOIN valid_orders vo ON vo.id = oi.order_id
GROUP BY oi.product_id;
```

### Dashboard Stats
```sql
-- Total orders
SELECT COUNT(*) FROM public.orders WHERE production_status != 'Keranjang';

-- Total value (paid orders)
SELECT SUM(total_price) FROM orders_detail 
WHERE payment_status IN ('Lunas', 'DP Terverifikasi');

-- In production pieces
SELECT SUM(qty) FROM (
    SELECT 
        CASE 
            WHEN production_status IN ('Diproses', 'Produksi') THEN qty_total
            WHEN production_status IN ('Siap Dikirim', 'Dikirim', 'Selesai') AND payment_status IN ('Lunas', 'DP Terverifikasi') THEN 0
            WHEN production_status NOT IN ('Dibatalkan', 'Ditolak', 'Batal') 
                 AND production_status NOT IN ('Diproses', 'Produksi', 'Siap Dikirim', 'Dikirim', 'Selesai') THEN qty_total
            ELSE 0
        END as qty
    FROM orders_detail
) sub;
```

---

## Migration Notes

### Adding New Columns
1. Add column via SQL
2. Update Model methods (`createWithItems`, `decorate`, etc.)
3. Update View templates if displayed
4. Update `orders_detail` view if needed
5. Refresh `katalog` if product-related

### Adding New Status
1. Add to `AdminOrderController::PRODUCTION_STATUSES` or `PAYMENT_STATUSES`
2. Update `AdminDashboardService` constants
3. Update `OrderTimelineBuilder` stages
4. Update `productionBadge` / `productionDotClass` in views
5. Update `OrderAdminService::VERIFIED_STATUSES` if payment status

---

## Backup & Maintenance

### Supabase Point-in-Time Recovery
- Automatic daily backups
- PITR available for 7 days (Pro) / 30 days (Enterprise)

### Manual Backup (pg_dump)
```bash
pg_dump -h aws-0-ap-southeast-1.pooler.supabase.com -p 6543 -U postgres -d postgres > backup.sql
```

### Materialized View Refresh
```sql
REFRESH MATERIALIZED VIEW katalog;
-- Called automatically by ProductModel::refreshMaterializedView()
```

---

*Database Reference - Complete*