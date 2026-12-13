# Model Reference - Complete Method Documentation

## Repository Interfaces (Contracts)

All models implement interfaces in `app/Contracts/`:

### OrderRepositoryInterface
```php
interface OrderRepositoryInterface
{
    public function createWithItems(array $order, array $items, array $payment): int;
    public function findByCode(string $orderCode): ?array;
    public function getAllForAdmin(): array;
    public function countForAdmin(): int;
    public function getOrderedQuantitiesByProduct(): array;
    public function updateProductionStatus(int $orderId, string $status): bool;
    public function updatePaymentStatus(int $orderId, string $status): bool;
    public function updatePaymentProof(int $orderId, string $proofUrl): bool;
    public function delete(int $orderId): bool;
    public function deleteAllOrders(): array;  // Returns proof URLs for cleanup
    public function getDatabaseConnection(): \PDO;
}
```

### ProductRepositoryInterface
```php
interface ProductRepositoryInterface
{
    public function getList($kategori = ''): array;
    public function findById($id): ?array;
}
```

### CategoryRepositoryInterface
```php
interface CategoryRepositoryInterface
{
    public function all(): array;
    public function create(array $data): int;
    public function update(int $id, array $data): bool;
    public function delete(int $id): bool;
}
```

### PaymentMethodRepositoryInterface
```php
interface PaymentMethodRepositoryInterface
{
    public function getActive(): array;
    public function findIdByName(string $methodName): ?int;
    public function create(array $data): int;
    public function update(int $id, array $data): bool;
    public function delete(int $id): bool;
}
```

### SiteSettingRepositoryInterface
```php
interface SiteSettingRepositoryInterface
{
    public function all(): array;
    public function save(string $key, string $value): bool;
}
```

### FileStorageInterface
```php
interface FileStorageInterface
{
    public function upload(string $bucket, string $path, string $tmpFile, string $contentType): bool;
    public function uploadFromString(string $bucket, string $path, string $content, string $contentType): bool;
    public function getPublicUrl(string $bucket, string $path): string;
    public function delete(string $bucket, array $paths): array;  // Returns path => success
}
```

### SessionInterface
```php
interface SessionInterface
{
    public function start(): void;
    public function id(): string;
    public function get(string $key, $default = null);
    public function has(string $key): bool;
    public function set(string $key, $value): void;
    public function remove(string $key): void;
    public function regenerateId(): void;
    public function close(): void;
    public function flash(string $key, $value): void;
    public function getFlash(string $key, $default = null);
}
```

---

## OrderModel (`app/Models/OrderModel.php`)

Implements: `OrderRepositoryInterface`

### Properties
- `private Database $db`

### Methods

#### `createWithItems(array $order, array $items, array $payment): int`
**Creates complete order with transaction.**

```php
$order = [
    'order_code' => 'PO-20261213-ABC123',
    'customer_name' => 'John Doe',
    'customer_phone' => '08123456789',
    'customer_email' => 'john@example.com',
    'jurusan' => 'Teknik Informatika',
    'organization' => 'Polinema',
    'shipping_address' => 'Jl. Contoh No. 1',
    'province' => 'Jawa Timur',
    'city' => 'Malang',
    'courier' => '15000',  // or '0' for pickup
    'shipping_cost' => 15000,
    'subtotal' => 500000,
    'total_price' => 515000,
    'dp_amount' => 257500,
    'payment_method_id' => 1,
    'notes' => 'Catatan tambahan',
];

$items = [
    [
        'product_id' => 1,
        'product_name' => 'Varsity Jacket',
        'size' => 'L',
        'color' => 'Hitam',
        'custom_text' => 'JOHN',
        'quantity' => 2,
        'price' => 250000,
        'subtotal' => 500000,
    ]
];

$payment = [
    'scheme' => 'dp',  // or 'full'
    'total' => 515000,
    'paid' => 257500,
    'proof_url' => '',  // Set after upload
];
```

**Transaction:**
1. INSERT into `public.orders` (production_status = 'Menunggu Konfirmasi Admin')
   - Note: DB default is 'Menunggu Konfirmasi Admin', not 'Menunggu Konfirmasi'
   - Includes `admin_id` column (FK to admins), set by app if needed
2. INSERT into `public.order_items` for each item
3. INSERT into `public.payment_statuses` (status = 'Menunggu Verifikasi', payment_scheme = ?, total_harga = ?, total_bayar = ?, bukti_pembayaran = ?)
   - Note: payment_statuses has `id` as PK (serial), `order_id` UNIQUE, `payment_scheme` column
3. Returns `orderId` (LAST_INSERT_ID)

---

#### `findByCode(string $orderCode): ?array`
**Finds order by code via `orders_detail` view.**

Returns: Full order with joined payment_statuses, payment_methods, items JSON

---

#### `getAllForAdmin(): array`
**Gets all orders for admin list via `orders_detail` view.**

```sql
SELECT * FROM orders_detail ORDER BY created_at DESC
```

---

#### `countForAdmin(): int`
```sql
SELECT COUNT(*) FROM public.orders WHERE production_status != 'Keranjang'
```

---

#### `getOrderedQuantitiesByProduct(): array`
**Returns total ordered quantities per product (valid orders only).**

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
GROUP BY oi.product_id
```

Returns: `[product_id => total_qty]`

---

#### `updateProductionStatus(int $orderId, string $status): bool`
```sql
UPDATE public.orders SET production_status = ?, updated_at = NOW() WHERE id = ?
```

---

#### `updatePaymentStatus(int $orderId, string $status): bool`
```sql
UPDATE public.payment_statuses 
SET status_name = ?,
    total_bayar = CASE WHEN ? = 'Lunas' THEN total_harga ELSE total_bayar END,
    updated_at = NOW() 
WHERE order_id = ?
```
**Note**: Auto-sets `total_bayar = total_harga` when status = 'Lunas'

---

#### `updatePaymentProof(int $orderId, string $proofUrl): bool`
```sql
UPDATE public.payment_statuses SET bukti_pembayaran = ?, updated_at = NOW() WHERE order_id = ?
```

---

#### `delete(int $orderId): bool`
**Transaction:**
1. DELETE FROM `public.order_items` WHERE order_id = ?
2. DELETE FROM `public.payment_statuses` WHERE order_id = ?
3. DELETE FROM `public.orders` WHERE id = ?

---

#### `deleteAllOrders(): array`
**Returns array of proof URLs for file cleanup.**

```sql
SELECT bukti_pembayaran FROM public.payment_statuses WHERE bukti_pembayaran IS NOT NULL AND TRIM(bukti_pembayaran) <> ''
DELETE FROM public.order_items;
DELETE FROM public.payment_statuses;
DELETE FROM public.orders;
```

---

#### `getDatabaseConnection(): PDO`
Returns raw PDO connection for complex queries.

---

## ProductModel (`app/Models/ProductModel.php`)

Implements: `ProductRepositoryInterface`

### Properties
- `private Database $db`
- `private ?array $all = null` (cached product list)

### Methods

#### `getList($kategori = ''): array`
**Returns cached product list from `katalog` materialized view.**

```php
// Cache miss: query katalog view
SELECT * FROM katalog

// Process each row:
$images = json_decode($row['images'], true);
if (empty($images)) $images = ['assets/images/placeholder.jpg'];
else foreach ($images as $idx => $imgPath) {
    if (str_starts_with($imgPath, 'data:image/')) {
        // Convert data URI to media route
        $images[$idx] = 'media/product-image?id=' . $row['id'] . '&idx=' . $idx . '&v=' . substr(md5($imgPath), 0, 12);
    }
}

return [
    'id' => (int)$row['id'],
    'name' => $row['name'],
    'category' => $row['category_name'],
    'category_name' => $row['category_name'],
    'parent_category' => strtoupper($row['jenis']),  // Note: column is 'jenis' not 'parent_category'
    'price' => (int)$row['price'],
    'dp_price' => (int)$row['dp_price'],
    'badge' => $row['badge'],
    'images' => $images,
    'specs' => split($row['specs']),
    'sizes' => split($row['sizes']),
    'colors' => split($row['colors']),
    'description' => $row['description'],
    'icon_type' => $row['icon_type'],
    // Note: 'total_ordered' NOT in katalog view (expected by some code but not in materialized view)
];
```

**Category filter:** `strtolower($product['category_name']) === $kategori`

**Note:** `katalog` materialized view does NOT include `total_ordered` column. ProductModel::getOrderedQuantitiesByProduct() computes this separately via separate query.

---

#### `findById($id): ?array`
**Returns single product from cached list.**

---

#### `findRawById(int $id): ?array`
**Direct DB query for admin edit form (includes images_list).**

```sql
SELECT p.*, c.category_name, c.jenis as category_jenis 
FROM public.products p 
LEFT JOIN public.categories c ON c.id = p.category_id 
WHERE p.id = ?
```
Returns: Product row + `images_list` from `getImages($id)`

---

#### `getPrimaryImage(int $productId): string`
```sql
SELECT image_path FROM public.product_images 
WHERE product_id = ? 
ORDER BY is_primary DESC, sort_order, id LIMIT 1
```

---

#### `getImages(int $productId): array`
```sql
SELECT * FROM public.product_images 
WHERE product_id = ? 
ORDER BY is_primary DESC, sort_order, id
```

---

#### `addImage(int $productId, string $imagePath, bool $isPrimary = false, int $sortOrder = 0): int`
```sql
INSERT INTO public.product_images (product_id, image_path, is_primary, sort_order, created_at) 
VALUES (?, ?, ?, ?, NOW())
```
Returns: new image ID

---

#### `deleteImages(int $productId): bool`
```sql
DELETE FROM public.product_images WHERE product_id = ?
```

---

#### `getImagesByIds(int $productId, array $imageIds): array`
Returns images for given IDs (validated to belong to product).

---

#### `deleteImagesByIds(int $productId, array $imageIds): bool`
Deletes specific images by ID.

---

#### `isImagePathUsedElsewhere(string $imagePath, int $excludeProductId = 0): bool`
```sql
SELECT 1 FROM public.product_images WHERE image_path = ? AND product_id <> ? LIMIT 1
```
Used before deleting from storage.

---

#### `getNextImageSortOrder(int $productId): int`
```sql
SELECT COALESCE(MAX(sort_order), -1) + 1 FROM public.product_images WHERE product_id = ?
```

---

#### `ensurePrimaryImage(int $productId): void`
Ensures at least one image has `is_primary = true` (sets first image if none).

---

#### `refreshMaterializedView(): bool`
```sql
REFRESH MATERIALIZED VIEW katalog
```
Clears `$this->all` cache. Called after every product create/update/delete.

---

#### `create(array $data): int`
```sql
INSERT INTO public.products (category_id, name, price, dp_price, badge, description, specs, sizes, colors, icon_type, created_at, updated_at)
VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?, ?, NOW(), NOW())
```
Refreshes materialized view. Returns new product ID.

**Note:** Columns `quota_current`, `quota_target`, `batch` from older code versions do NOT exist in database. The `katalog` materialized view does NOT include `total_ordered` column.

---

#### `update(int $id, array $data): bool`
Updates allowed fields: `category_id, name, price, dp_price, badge, description, specs, sizes, colors, icon_type`
Adds `updated_at = NOW()`.
Refreshes materialized view on success.

**Note:** Does NOT update `quota_current`, `quota_target`, `batch` - these columns don't exist in database.

---

#### `hasOrderItems(int $id): bool`
```sql
SELECT 1 FROM public.order_items WHERE product_id = ? LIMIT 1
```
Used to prevent deletion of products with order history.

---

#### `delete(int $id): bool`
**Transaction:**
1. `deleteImages($id)` - cascade delete product_images
2. DELETE FROM `public.products` WHERE id = ?
3. Refreshes materialized view
Returns false if has order items.

---

## CategoryModel (`app/Models/CategoryModel.php`)

Implements: `CategoryRepositoryInterface`

### Methods

#### `all(): array`
```sql
SELECT * FROM public.categories ORDER BY jenis, category_name
```

#### `create(array $data): int`
```sql
INSERT INTO public.categories (category_name, jenis, created_at) VALUES (?, ?, NOW())
```

#### `update(int $id, array $data): bool`
Updates `category_name`, `jenis`.

#### `delete(int $id): bool`
```sql
DELETE FROM public.categories WHERE id = ?
```

---

## SiteSettingModel (`app/Models/SiteSettingModel.php`)

Implements: `SiteSettingRepositoryInterface`

### Properties
- `private ?array $cache = null` (per-request cache)

### Methods

#### `all(): array`
```php
if ($this->cache === null) {
    $this->cache = $pdo->query('SELECT setting_key, setting_value FROM public.site_settings')
        ->fetchAll(\PDO::FETCH_KEY_PAIR);
}
return $this->cache;
```

#### `save(string $key, string $value): bool`
```sql
INSERT INTO public.site_settings (setting_key, setting_value, created_at, updated_at)
VALUES (?, ?, NOW(), NOW())
ON CONFLICT (setting_key) DO UPDATE SET setting_value = ?, updated_at = NOW()
```
Updates cache on success.

---

## PaymentMethodModel (`app/Models/PaymentMethodModel.php`)

Implements: `PaymentMethodRepositoryInterface`

### Methods

#### `getActive(): array`
```sql
SELECT id, method_name, details, nama_pemilik 
FROM public.payment_methods 
WHERE is_active = true 
ORDER BY id
```

#### `findIdByName(string $methodName): ?int`
```sql
SELECT id FROM public.payment_methods WHERE LOWER(TRIM(method_name)) = LOWER(TRIM(?))
```

#### `create(array $data): int`
```sql
INSERT INTO public.payment_methods (method_name, details, is_active, nama_pemilik, created_at, updated_at)
VALUES (?, ?, ?, ?, NOW(), NOW())
```
Defaults: `is_active = true`, `nama_pemilik = 'Fastender Konveksi'`

#### `update(int $id, array $data): bool`
Updates: `method_name`, `details`, `is_active`, `nama_pemilik`. Adds `updated_at = NOW()`.

#### `delete(int $id): bool`
```sql
DELETE FROM public.payment_methods WHERE id = ?
```

---

## AdminModel (`app/Models/AdminModel.php`)

No interface (direct usage in AuthService/AuthController).

**Actual DB Schema:** `failed_attempts`, `locked_until`, `device_fingerprint`, `last_failed_attempt` columns exist. Role default is `'operator'` (not `'admin'`).

### Methods

#### `findByEmail(string $email): ?array`
```sql
SELECT id, nama, email, password, role, created_at 
FROM public.admins 
WHERE LOWER(email) = LOWER(?)
```

#### `findById(int $id): ?array`
Same query with `WHERE id = ?`

#### `verifyPassword(string $inputPassword, string $hashedPassword): bool`
```php
return password_verify($inputPassword, $hashedPassword);
```

#### `all(): array`
```sql
SELECT id, nama, email, role, created_at 
FROM public.admins 
ORDER BY id ASC
```

#### `emailExists(string $email): bool`
```sql
SELECT 1 FROM public.admins WHERE LOWER(email) = LOWER(?) LIMIT 1
```

#### `create(string $nama, string $email, string $plainPassword, string $role = 'admin'): int`
```php
$hashed = password_hash($plainPassword, PASSWORD_DEFAULT);
INSERT INTO public.admins (nama, email, password, role) VALUES (?, ?, ?, ?) RETURNING id
```
**Note:** DB default for `role` is `'operator'`, not `'admin'`. Extra columns (`failed_attempts`, `locked_until`, `device_fingerprint`, `last_failed_attempt`) use defaults.

#### `delete(int $id): bool`
```sql
DELETE FROM public.admins WHERE id = ?
```
Returns `rowCount() > 0`.

#### `getPdo(): PDO`
Returns raw PDO connection.

---

## Infrastructure Models

### LocalStorage (`app/Infrastructure/LocalStorage.php`)
Implements: `FileStorageInterface`

**Upload:** Moves file to `local_path/bucket/path`, returns `local_url/bucket/path`

**UploadFromString:** Writes content to file

**GetPublicUrl:** Returns `local_url/bucket/path`

**Delete:** Unlinks files from filesystem

### SupabaseStorage (`app/Infrastructure/SupabaseStorage.php`)
Implements: `FileStorageInterface`

**Upload:** POST to Supabase Storage API (`/storage/v1/object/bucket/path`)

**UploadFromString:** Same with string content

**GetPublicUrl:** Returns `SUPABASE_URL/storage/v1/object/public/bucket/path`

**Delete:** DELETE to Supabase Storage API, returns `path => success` array

---

## Database Views

### `orders_detail` (View)
**Definition:**
```sql
SELECT 
    o.id, o.order_code, o.customer_name, o.customer_phone, o.customer_email,
    o.jurusan, o.organization, o.shipping_address, o.province, o.city,
    o.courier, o.shipping_cost, o.subtotal, o.total_price, o.dp_amount,
    o.payment_method_id, o.production_status, o.notes, o.created_at, o.updated_at,
    pm.method_name AS payment_method,
    ps.status_name AS payment_status,
    ps.payment_scheme,
    ps.total_harga,
    ps.total_bayar,
    ps.bukti_pembayaran,
    (
        SELECT jsonb_agg(jsonb_build_object(
            'product_name', oi.product_name, 'size', oi.size, 'color', oi.color,
            'custom_text', oi.custom_text, 'quantity', oi.quantity, 'price', oi.price, 'subtotal', oi.subtotal
        ) ORDER BY oi.id)
        FROM order_items oi WHERE oi.order_id = o.id
    ) AS items
FROM orders o
JOIN payment_methods pm ON pm.id = o.payment_method_id
LEFT JOIN payment_statuses ps ON ps.order_id = o.id;
```

**Note:** Uses `JOIN` (not LEFT JOIN) for `payment_methods`, so orders without payment_method are excluded. Does NOT include `admin_id`.

### `katalog` (Materialized View)
**Definition:**
```sql
SELECT 
    p.id, p.category_id, p.name, p.price, p.dp_price, p.badge, p.description,
    p.specs, p.sizes, p.colors, p.icon_type, p.created_at, p.updated_at,
    c.category_name, c.jenis,
    COALESCE((
        SELECT json_agg(pi.image_path ORDER BY pi.is_primary DESC, pi.sort_order, pi.id)
        FROM product_images pi WHERE pi.product_id = p.id
    ), '[]'::json) AS images
FROM products p
LEFT JOIN categories c ON c.id = p.category_id;
```

**Indexes:** `katalog_id_idx` (UNIQUE on `id`)

**Note:** Does NOT include `total_ordered` column. ProductModel::getList() expects it but it's not in the view. ProductModel::getOrderedQuantitiesByProduct() computes separately. Refreshed by `ProductModel::refreshMaterializedView()` on every product change.

---

## Key Relationships

```
orders (1) ─────< (N) order_items
orders (1) ───── (1) payment_statuses    -- order_id UNIQUE in payment_statuses
orders (N) ─────> (1) payment_methods
orders (N) ─────> (1) admins             -- admin_id FK
order_items (N) ─────> (1) products
products (1) ─────< (N) product_images
products (N) ─────> (1) categories
payment_statuses (1) ───── (1) orders    -- order_id UNIQUE FK
```

**Foreign Keys:**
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

*Model Reference - Complete*