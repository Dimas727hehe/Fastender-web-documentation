# Deployment & Configuration Reference

## Server Requirements

| Component | Minimum Version | Recommended |
|-----------|----------------|-------------|
| PHP | 8.1 | 8.2+ |
| PostgreSQL | 14+ | 15+ (Supabase) |
| Web Server | Apache 2.4 / Nginx 1.18+ | Latest stable |
| Composer | 2.0+ | Latest |
| Extensions | pdo_pgsql, gd, fileinfo, openssl, mbstring, json, curl | All enabled |

### PHP Configuration (`php.ini`)
```ini
; Session
session.gc_maxlifetime = 86400
session.cookie_lifetime = 0
session.cookie_httponly = 1
session.cookie_samesite = Lax
session.use_strict_mode = 1

; File Uploads
file_uploads = On
upload_max_filesize = 10M
post_max_size = 10M
max_file_uploads = 20

; Execution
max_execution_time = 60
memory_limit = 256M

; Error Handling (Production)
display_errors = Off
log_errors = On
error_log = /var/log/php/error.log

; Security
expose_php = Off
```

---

## Environment Variables (`.env`)

```bash
# ──────────────────────────────────────────────
# DATABASE (Supabase Transaction Pooler)
# ──────────────────────────────────────────────
DB_HOST=aws-0-ap-southeast-1.pooler.supabase.com
DB_PORT=6543
DB_NAME=postgres
DB_USER=postgres.xxxxxxxxx
DB_PASSWORD=xxxxxxxxxxxxxxxx

# ──────────────────────────────────────────────
# EMAIL (Brevo SMTP Relay)
# ──────────────────────────────────────────────
BREVO_SMTP_KEY=xkeysib-xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
BREVO_SMTP_HOST=smtp-relay.brevo.com
BREVO_SMTP_PORT=587
BREVO_SMTP_USERNAME=c72f27001@smtp-brevo.com
MAIL_FROM_ADDRESS=tenderproject26@gmail.com
MAIL_FROM_NAME=Fastender
TRACKING_URL=https://yourdomain.com/pesanan-saya

# ──────────────────────────────────────────────
# SUPABASE STORAGE
# ──────────────────────────────────────────────
SUPABASE_URL=https://xxxxxxxxxxxxxx.supabase.co
SUPABASE_SERVICE_KEY=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.xxxxxxxxxxx

# ──────────────────────────────────────────────
# GOOGLE SHEETS (Google Apps Script Webhook)
# ──────────────────────────────────────────────
GOOGLE_SHEETS_WEBHOOK_URL=https://script.google.com/macros/s/XXXXXXXXXXXXXX/exec

# ──────────────────────────────────────────────
# SECURITY
# ──────────────────────────────────────────────
SUPABASE_JWT_SECRET=your-32-char-random-secret-for-session-cookie-signing
APP_DEBUG=false
```

---

## Configuration Files

### `config/database.php`
```php
<?php
return [
    'host' => Env::get('DB_HOST'),
    'port' => (int)Env::get('DB_PORT', 5432),
    'name' => Env::get('DB_NAME'),
    'user' => Env::get('DB_USER'),
    'password' => Env::get('DB_PASSWORD'),
];
```

### `config/mail.php`
```php
<?php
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
<?php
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
<?php
return [
    'webhook_url' => Env::get('GOOGLE_SHEETS_WEBHOOK_URL'),
    'timeout' => 45,
];
```

### `config/routes.php`
See `DOCUMENTATION/02_CONTROLLER_REFERENCE.md` for complete route list.

---

## Web Server Configuration

### Apache (`.htaccess` in `public/`)

```apache
RewriteEngine On

# Security headers
Header always set X-Content-Type-Options nosniff
Header always set X-Frame-Options SAMEORIGIN
Header always set Referrer-Policy strict-origin-when-cross-origin

# Hide sensitive files
<FilesMatch "^\.env|composer\.json|composer\.lock|config/">
    Require all denied
</FilesMatch>

# Front controller
RewriteCond %{REQUEST_FILENAME} !-f
RewriteCond %{REQUEST_FILENAME} !-d
RewriteRule ^ index.php [QSA,L]

# Cache static assets
<IfModule mod_expires.c>
    ExpiresActive On
    ExpiresByType text/css "access plus 1 year"
    ExpiresByType application/javascript "access plus 1 year"
    ExpiresByType image/png "access plus 1 year"
    ExpiresByType image/jpg "access plus 1 year"
    ExpiresByType image/jpeg "access plus 1 year"
    ExpiresByType image/webp "access plus 1 year"
    ExpiresByType image/svg+xml "access plus 1 year"
    ExpiresByType image/x-icon "access plus 1 year"
</IfModule>

# Gzip compression
<IfModule mod_deflate.c>
    AddOutputFilterByType DEFLATE text/html text/css application/javascript application/json
</IfModule>
```

### Nginx (`/etc/nginx/sites-available/fastender`)

```nginx
server {
    listen 80;
    listen [::]:80;
    server_name yourdomain.com www.yourdomain.com;
    root /var/www/fastender/public;
    index index.php;

    # Security headers
    add_header X-Content-Type-Options nosniff;
    add_header X-Frame-Options SAMEORIGIN;
    add_header Referrer-Policy strict-origin-when-cross-origin;

    # Hide sensitive files
    location ~ /\.(env|git) {
        deny all;
    }
    location ~ ^/config/ {
        deny all;
    }
    location ~ ^/vendor/ {
        deny all;
    }

    # Front controller
    location / {
        try_files $uri $uri/ /index.php?$query_string;
    }

    # PHP handling
    location ~ \.php$ {
        fastcgi_pass unix:/run/php/php8.2-fpm.sock;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
        fastcgi_param SCRIPT_NAME $fastcgi_script_name;
        include fastcgi_params;
        fastcgi_intercept_errors on;
        fastcgi_buffer_size 16k;
        fastcgi_buffers 4 16k;
    }

    # Static assets caching
    location ~* \.(css|js|png|jpg|jpeg|gif|ico|svg|webp|woff|woff2)$ {
        expires 1y;
        add_header Cache-Control "public, immutable";
    }

    # Gzip
    gzip on;
    gzip_vary on;
    gzip_min_length 1024;
    gzip_types text/plain text/css application/json application/javascript text/xml application/xml application/xml+rss text/javascript;
}
```

---

## Supabase Setup

### Database
1. Create Supabase project
2. Go to Settings → Database → Connection Pooling → Transaction Mode
3. Copy host, port, user, password
4. Run migrations (see below)

### Storage Buckets
Create 3 buckets in Storage:
| Bucket | Public | Purpose |
|--------|--------|---------|
| `bukti_pembayaran` | Yes | Payment proofs |
| `image_products` | Yes | Product images |
| `web_data` | Yes | Hero, QRIS, settings images |

**Policies (for public read):**
```sql
-- For each bucket
CREATE POLICY "Public read access" ON storage.objects
FOR SELECT USING (bucket_id = 'bucket_name');
```

### Database Migrations

```sql
-- 1. Categories
CREATE TABLE public.categories (
    id SERIAL PRIMARY KEY,
    category_name VARCHAR(100) NOT NULL,
    jenis VARCHAR(50),
    created_at TIMESTAMP DEFAULT NOW()
);

-- 2. Products
CREATE TABLE public.products (
    id SERIAL PRIMARY KEY,
    category_id INTEGER REFERENCES public.categories(id),
    name VARCHAR(255) NOT NULL,
    price INTEGER NOT NULL,
    dp_price INTEGER NOT NULL,
    badge VARCHAR(50),
    description TEXT,
    specs TEXT,
    sizes TEXT,
    colors TEXT,
    icon_type VARCHAR(30),
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW()
);

-- 3. Product Images
CREATE TABLE public.product_images (
    id SERIAL PRIMARY KEY,
    product_id INTEGER NOT NULL REFERENCES public.products(id) ON DELETE CASCADE,
    image_path TEXT NOT NULL,
    is_primary BOOLEAN DEFAULT FALSE,
    sort_order INTEGER DEFAULT 0,
    created_at TIMESTAMP DEFAULT NOW()
);

-- 4. Payment Methods
CREATE TABLE public.payment_methods (
    id SERIAL PRIMARY KEY,
    method_name VARCHAR(50) NOT NULL,
    details TEXT,
    nama_pemilik VARCHAR(100) DEFAULT 'Fastender Konveksi',
    is_active BOOLEAN DEFAULT TRUE,
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW()
);

-- 5. Admins
CREATE TABLE public.admins (
    id SERIAL PRIMARY KEY,
    nama VARCHAR(100) NOT NULL,
    email VARCHAR(255) UNIQUE NOT NULL,
    password VARCHAR(255) NOT NULL,
    role VARCHAR(20) DEFAULT 'admin',
    created_at TIMESTAMP DEFAULT NOW()
);

-- 6. Site Settings
CREATE TABLE public.site_settings (
    setting_key VARCHAR(100) PRIMARY KEY,
    setting_value TEXT,
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW()
);

-- 7. Orders
CREATE TABLE public.orders (
    id SERIAL PRIMARY KEY,
    order_code VARCHAR(50) UNIQUE NOT NULL,
    customer_name VARCHAR(255) NOT NULL,
    customer_phone VARCHAR(30) NOT NULL,
    customer_email VARCHAR(255),
    jurusan VARCHAR(100),
    organization VARCHAR(100),
    shipping_address TEXT,
    province VARCHAR(100),
    city VARCHAR(100),
    courier VARCHAR(20),
    shipping_cost INTEGER DEFAULT 0,
    subtotal INTEGER NOT NULL,
    total_price INTEGER NOT NULL,
    dp_amount INTEGER NOT NULL,
    payment_method_id INTEGER REFERENCES public.payment_methods(id),
    production_status VARCHAR(50) DEFAULT 'Menunggu Konfirmasi',
    notes TEXT,
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW()
);

-- 8. Order Items
CREATE TABLE public.order_items (
    id SERIAL PRIMARY KEY,
    order_id INTEGER NOT NULL REFERENCES public.orders(id) ON DELETE CASCADE,
    product_id INTEGER REFERENCES public.products(id),
    product_name VARCHAR(255) NOT NULL,
    size VARCHAR(30),
    color VARCHAR(40),
    custom_text VARCHAR(120),
    quantity INTEGER NOT NULL,
    price INTEGER NOT NULL,
    subtotal INTEGER NOT NULL,
    created_at TIMESTAMP DEFAULT NOW()
);

-- 9. Payment Statuses
CREATE TABLE public.payment_statuses (
    order_id INTEGER PRIMARY KEY REFERENCES public.orders(id) ON DELETE CASCADE,
    status_name VARCHAR(50) DEFAULT 'Menunggu Verifikasi',
    payment_scheme VARCHAR(10) DEFAULT 'dp',
    total_harga INTEGER DEFAULT 0,
    total_bayar INTEGER DEFAULT 0,
    bukti_pembayaran TEXT,
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW()
);

-- 10. Orders Detail View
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

-- 11. Katalog Materialized View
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

-- Indexes
CREATE INDEX idx_orders_created_at ON public.orders(created_at DESC);
CREATE INDEX idx_order_items_order_id ON public.order_items(order_id);
CREATE INDEX idx_product_images_product_id ON public.product_images(product_id);
CREATE INDEX idx_products_category_id ON public.products(category_id);
```

---

## Google Apps Script Setup (Google Sheets Export)

### 1. Create Google Sheet
- New spreadsheet: "Laporan Pesanan Fastender"
- Note the spreadsheet ID from URL: `https://docs.google.com/spreadsheets/d/{SPREADSHEET_ID}/edit`

### 2. Create Apps Script Project
- Extensions → Apps Script
- Replace `Code.gs` with:

```javascript
function doPost(e) {
  try {
    const data = JSON.parse(e.postData.contents);
    const { title, headers, rows } = data;
    
    const ss = SpreadsheetApp.openById('YOUR_SPREADSHEET_ID');
    const sheet = ss.getSheetByName('Data') || ss.insertSheet('Data');
    
    // Clear existing
    sheet.clear();
    
    // Write headers
    sheet.getRange(1, 1, 1, headers.length).setValues([headers]);
    sheet.getRange(1, 1, 1, headers.length).setFontWeight('bold').setBackground('#1e3a8a').setFontColor('#ffffff');
    
    // Write rows
    if (rows.length > 0) {
      sheet.getRange(2, 1, rows.length, headers.length).setValues(rows);
    }
    
    // Auto-resize columns
    sheet.autoResizeColumns(1, headers.length);
    
    // Freeze header row
    sheet.setFrozenRows(1);
    
    return ContentService.createTextOutput(JSON.stringify({
      status: 'success',
      url: ss.getUrl(),
      spreadsheet_url: ss.getUrl()
    })).setMimeType(ContentService.MimeType.JSON);
    
  } catch (error) {
    return ContentService.createTextOutput(JSON.stringify({
      status: 'error',
      message: error.toString()
    })).setMimeType(ContentService.MimeType.JSON);
  }
}
```

### 3. Deploy as Web App
- Deploy → New Deployment → Web App
- Execute as: Me
- Who has access: Anyone
- Copy Web App URL → set as `GOOGLE_SHEETS_WEBHOOK_URL` in `.env` and admin settings

### 4. Set Permissions
- First run: Authorize script to access your spreadsheets
- Test via admin panel export button

---

## Deployment Checklist

### Pre-Deployment
- [ ] `.env` configured with production values
- [ ] `APP_DEBUG=false`
- [ ] Supabase project created with buckets
- [ ] Database migrations run
- [ ] Google Apps Script deployed and authorized
- [ ] Brevo SMTP configured and tested
- [ ] Domain DNS pointing to server
- [ ] SSL certificate (Let's Encrypt)

### Deployment Steps
```bash
# 1. Clone repository
git clone <repo> /var/www/fastender
cd /var/www/fastender

# 2. Install dependencies
composer install --no-dev --optimize-autoloader

# 3. Set permissions
chown -R www-data:www-data /var/www/fastender
chmod -R 755 /var/www/fastender
chmod -R 775 /var/www/fastender/public/uploads

# 4. Configure web server (Apache/Nginx)
# Copy config, enable site, reload

# 5. Test
curl -I https://yourdomain.com
# Should return 200 OK
```

### Post-Deployment
- [ ] Admin login works
- [ ] Store status toggle works
- [ ] Product CRUD works
- [ ] Checkout flow works (test order)
- [ ] Email confirmation received
- [ ] Order tracking works
- [ ] Export Excel/CSV works
- [ ] Export Google Sheets works
- [ ] File uploads work (proof, product images, QRIS)
- [ ] HTTPS enforced
- [ ] Security headers present

---

## Monitoring & Logs

### Log Locations
| Log | Location |
|-----|----------|
| PHP Errors | `/var/log/php/error.log` |
| Nginx Access | `/var/log/nginx/access.log` |
| Nginx Error | `/var/log/nginx/error.log` |
| Application | `error_log()` calls in code |

### Key Log Patterns
```bash
# Checkout errors
grep "CheckoutController" /var/log/php/error.log

# Email failures
grep "EmailService" /var/log/php/error.log

# Google Sheets export
grep "exportGoogleSheets" /var/log/php/error.log

# Database connection
grep "DB connection error" /var/log/php/error.log
```

### Health Check Endpoint
Create `public/health.php`:
```php
<?php
require_once __DIR__ . '/../app/bootstrap.php';
[$container] = require __DIR__ . '/../app/bootstrap.php';

try {
    $db = $container->get(\App\Core\Database::class);
    $pdo = $db->requireConnection();
    $pdo->query('SELECT 1');
    echo json_encode(['status' => 'ok', 'db' => 'connected']);
} catch (Exception $e) {
    http_response_code(503);
    echo json_encode(['status' => 'error', 'message' => $e->getMessage()]);
}
```

---

## Backup Strategy

### Automated (Supabase)
- Daily backups (PITR available)
- Point-in-time recovery: 7 days (Pro) / 30 days (Enterprise)

### Manual Backup Script
```bash
#!/bin/bash
# /usr/local/bin/backup-fastender.sh

DATE=$(date +%Y%m%d_%H%M%S)
BACKUP_DIR="/backups/fastender"
mkdir -p $BACKUP_DIR

# Database
pg_dump -h $DB_HOST -p $DB_PORT -U $DB_USER -d $DB_NAME | gzip > $BACKUP_DIR/db_$DATE.sql.gz

# Uploads (if local storage)
tar -czf $BACKUP_DIR/uploads_$DATE.tar.gz /var/www/fastender/public/uploads

# Keep last 30 days
find $BACKUP_DIR -type f -mtime +30 -delete
```

### Cron
```cron
0 2 * * * /usr/local/bin/backup-fastender.sh
```

---

## Scaling Considerations

### Current Limitations
- Single server (no horizontal scaling)
- Session in cookie (4KB limit, not shared)
- File uploads to Supabase (handles scale)
- Database connection pooling via Supabase Transaction Pooler

### Future Improvements
1. **Redis for Sessions** - Replace cookie session with Redis-backed
2. **Queue Workers** - Move email/export to background jobs
3. **CDN** - Cloudflare for static assets
4. **Read Replicas** - For heavy reporting queries
5. **API Layer** - Separate frontend/backend for mobile app

---

*Deployment & Configuration Reference - Complete*