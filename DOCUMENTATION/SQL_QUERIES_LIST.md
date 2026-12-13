# Semua query yang tersedia dalam app ini

### SiteSettingModel.php
- SELECT setting_key, setting_value FROM public.site_settings --> ambil dari database site_settings
- INSERT INTO public.site_settings (setting_key, setting_value, created_at, updated_at) VALUES  (?, ?, NOW(), NOW()) ON CONFLICT (setting_key) DO UPDATE SET setting_value = ?, updated_at = NOW() --> mengubah site_settings

### ProductModel.php
- SELECT * FROM katalog --> ambil dari materialized view katalog
- SELECT p.*, c.category_name, c.jenis as category_jenis FROM public.products p LEFT JOIN public.categories c ON c.id = p.category_id WHERE p.id = ? --> mencari produk dari id
- SELECT image_path FROM public.product_images WHERE product_id = ? ORDER BY is_primary DESC, sort_order, id LIMIT 1 --> cari path gambar primary 
- SELECT * FROM public.product_images WHERE product_id = ? ORDER BY is_primary DESC, sort_order, id --> cari gambar produk sesuai id produk
- INSERT INTO public.product_images (product_id, image_path, is_primary, sort_order, created_at) VALUES (?, ?, ?, ?, NOW()) --> mengubah/menambahkan gambar produk
- DELETE FROM public.product_images WHERE product_id = ? --> menghapus gambar produk
- SELECT * FROM public.product_images WHERE product_id = ? AND id IN (...) --> mengambil id gambar
- DELETE FROM public.product_images WHERE product_id = ? AND id IN (...) --> menghapus gambar spesifik
- SELECT 1 FROM public.product_images WHERE image_path = ? AND product_id <> ? LIMIT 1 --> memeriksa apakah gambar digunakan produk lain
- SELECT COALESCE(MAX(sort_order), -1) + 1 FROM public.product_images WHERE product_id = ? --> sort order posisi berikutnya
- UPDATE public.product_images SET is_primary = 1 WHERE id = ? AND product_id = ? --> menjadikan gambar menjadi primary atau gambar utama
- INSERT INTO public.products (category_id, name, price, dp_price, quota_current, quota_target, badge, batch, description, specs, sizes, colors, icon_type, created_at, updated_at) VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, NOW(), NOW()) --> membuat produk baru
- UPDATE public.products SET ... WHERE id = ? --> mengubah/update produk
- DELETE FROM public.order_items WHERE product_id = ? --> menghapus order akibat product delete
- DELETE FROM public.products WHERE id = ? --> menghapus produk

### PaymentMethodModel.php
- SELECT id, method_name, details, nama_pemilik FROM public.payment_methods WHERE is_active = true --> memeriksa payment_methods
- SELECT id FROM public.payment_methods WHERE LOWER(TRIM(method_name)) = LOWER(TRIM(?)) --> mencari nama payment_method
- INSERT INTO public.payment_methods (method_name, details, is_active, nama_pemilik, created_at, updated_at) VALUES (?, ?, ?, ?, NOW(), NOW()) --> menambahkan payment_method
- UPDATE public.payment_methods SET ... WHERE id = ? --> mengubah/update payment method
- DELETE FROM public.payment_methods WHERE id = ? --> menghapus payment method

### OrderModel.php
- INSERT INTO public.orders (order_code, customer_name, customer_phone, customer_email, jurusan, organization, shipping_address, province, city, courier, shipping_cost, subtotal, total_price, dp_amount, payment_method_id, notes, created_at, updated_at) VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, NOW(), NOW()) --> menambah order
- INSERT INTO public.order_items (order_id, product_id, product_name, size, color, custom_text, quantity, price, subtotal, created_at) VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?, NOW()) --> menambah item order
- INSERT INTO public.payment_statuses (order_id, status_name, payment_scheme, total_harga, total_bayar, bukti_pembayaran, created_at, updated_at) VALUES (?, ?, ?, ?, ?, ?, NOW(), NOW()) --> menambah record status pembayaran
- SELECT * FROM orders_detail WHERE ... (with filters) filtered orders_detail with php syntax
- SELECT * FROM orders_detail WHERE ... (with filters) filtered orders_detail with php syntax
- SELECT COUNT(*) FROM public.orders WHERE production_status != 'Keranjang' --> menghitung order
- SELECT o.id ... (complex join for quota checking) --> order dengan pending quota
- SELECT oi.product_id, COALESCE(SUM(oi.quantity), 0) AS total_qty FROM public.order_items oi JOIN public.orders o ON o.id = oi.order_id WHERE o.production_status != 'Keranjang' GROUP BY oi.product_id --> menghitung quota yang telah di po
- UPDATE public.orders SET production_status = ?, updated_at = NOW() WHERE id = ? --> mengubah status produksi
- UPDATE public.payment_statuses SET status_name = ?, updated_at = NOW() WHERE order_id = ? --> mengubah status pembayaran
- UPDATE public.payment_statuses SET bukti_pembayaran = ?, updated_at = NOW() WHERE order_id = ? --> mengubah/menambahkan bukti pembayaran
- DELETE FROM public.orders WHERE id = ? --> menghapus order
- DELETE FROM public.order_items -->  menghapus order_item
- DELETE FROM public.payment_statuses --> menghapus payment status
- DELETE FROM public.orders --> menghapus seluruh order

### CategoryModel.php
- SELECT * FROM public.categories ORDER BY jenis, category_name --> mengambil semua list kategori
- INSERT INTO public.categories (category_name, jenis, created_at) VALUES (?, ?, NOW()) --> menambahkan kategori
- UPDATE public.categories SET ... WHERE id = ? --> mengubah/update kategori
- DELETE FROM public.categories WHERE id = ? --> menghapus kategori

### AdminModel.php
- SELECT id, nama, email, password, role, created_at FROM public.admins WHERE email = ? --> cari admin berdasar email
- SELECT id, nama, email, password, role, created_at FROM public.admins WHERE id = ? --> cari admin berdasar id
- SELECT id, nama, email, role, created_at FROM public.admins ORDER BY created_at --> list seluruh admin yang tersedia 
- SELECT 1 FROM public.admins WHERE LOWER(email) = LOWER(?) LIMIT 1 --> memeriksa keunikan email
- INSERT INTO public.admins (nama, email, password, role) VALUES (?, ?, ?, ?) --> menambahkan admin
- DELETE FROM public.admins WHERE id = ? --> menghapus admin

### AdminProductController.php
- SELECT id FROM public.product_images WHERE product_id = ? AND id IN (...) --> memvalidasi id image sebelum mengatur ulang urutan
- UPDATE public.product_images SET sort_order = ? WHERE id = ? AND product_id = ? --> mengupdate urutan untuk gambar yang sudah diatur ulang urutannya
- UPDATE public.product_images SET is_primary = 0 WHERE product_id = ? --> membersihkan flag primary
- UPDATE public.product_images SET is_primary = 1 WHERE id = ? AND product_id = ? --> mengubah statusflag primary

### CheckoutController.php
- UPDATE public.payment_statuses SET bukti_pembayaran = ? WHERE order_id = ? --> update bukti bayar url setelah upload

---