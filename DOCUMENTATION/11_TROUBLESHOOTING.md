# Troubleshooting Guide

## Common Issues & Solutions

---

## 🔄 DEBUG FLOW: Cara Trace Masalah (Dari Symptom → Root Cause)

### UNIVERSAL DEBUG TEMPLATE
```
SYMPTOM (User keluh)
       │
       ▼
CEK LOG: /var/log/php/error.log + /var/log/nginx/error.log
       │
       ├─▶ Ada error PHP? → Trace ke line number di Controller/Model
       ├─▶ Ada error SQL? → Cek query di Model method
       ├─▶ Ada error JS? → Buka DevTools Console + Network tab
       └─▶ Tidak ada error? → Cek response JSON/HTML di Network tab
       │
       ▼
REPRODUCE STEP BY STEP:
       │
       ├─▶ 1. Clear browser cache + incognito
       ├─▶ 2. Buka Network tab (Preserve log)
       ├─▶ 3. Lakukan aksi yg bermasalah
       ├─▶ 4. Cek request: URL, Method, Headers, Payload
       ├─▶ 5. Cek response: Status code, Body, Headers
       └─▶ 6. Trace balik ke code: Route → Controller → Service → Model
       │
       ▼
ISOLATE:
       │
       ├─▶ Test Model method langsung (CLI / test script)
       ├─▶ Test Service method langsung
       ├─▶ Test Controller dengan Postman (bypass JS)
       └─▶ Cek Database langsung (pgAdmin / Supabase SQL Editor)
```

### DEBUG FLOW PER FITUR

#### CHECKOUT GAGAL
```
USER: "Checkout tidak bisa, loading terus"
       │
       ▼
CEK NETWORK TAB:
       │
       ├─▶ Request POST /checkout/process → Status 200/400/500?
       ├─▶ Request payload: Ada bukti_pembayaran? CSRF token?
       ├─▶ Response: JSON error message apa?
       │
       ▼
COMMON CAUSES & FIX:
       │
       ├─▶ 422 "Bukti pembayaran wajib diunggah"
       │       └─▶ JS: ProofUploadValidator gagal / file tidak terkirim
       │       └─▶ Fix: Cek input name="bukti_pembayaran", enctype=multipart/form-data
       │
       ├─▶ 422 "Format file tidak valid"
       │       └─▶ ProofUploadValidator::detectMimeType() return ''
       │       └─▶ Fix: Pastikan fileinfo extension enabled, file tidak corrupt
       │
       ├─▶ 422 "Ukuran file terlalu besar"
       │       └─▶ PHP upload_max_filesize / post_max_size / nginx client_max_body_size
       │       └─▶ Fix: Set semua ke 10M+
       │
       ├─▶ 500 "Terjadi kesalahan saat memproses pesanan"
       │       └─▶ Cek error_log: "CheckoutController::process" + exception message
       │       └─▶ Trace: OrderModel::createWithItems() → DB error (FK, NOT NULL, dll)
       │
       └─▶ Success tapi tidak redirect
               └─▶ JS error di handleCheckoutSubmit() → Cek console
```

#### ADMIN VERIFIKASI TIDAK WORK
```
ADMIN: "Klik verifikasi tapi tidak berubah"
       │
       ▼
CEK NETWORK:
       │
       ├─▶ POST /admin/pesanan/pembayaran → Status?
       ├─▶ Payload: order_id, payment_status, csrf_token
       ├─▶ Response: JSON success=false? message apa?
       │
       ▼
COMMON CAUSES:
       │
       ├─▶ 403 "Sesi admin tidak valid"
       │       └─▶ CSRF token mismatch / expired
       │       └─▶ Fix: Reload halaman, cek cookie admin_csrf
       │
       ├─▶ 422 "Status pembayaran tidak valid"
       │       └─▶ Payload payment_status tidak ada di PAYMENT_STATUSES
       │       └─▶ Fix: Pastikan value persis: "Lunas" / "DP Terverifikasi" / "Ditolak"
       │
       ├─▶ 200 success tapi UI tidak update
       │       └─▶ JS di scripts/admin/orders.php: proofForm submit handler
       │       └─▶ Cek: proofSaveBtn disabled? toast muncul?
       │
       └─▶ DB tidak berubah
               └─▶ Cek OrderModel::updatePaymentStatus() → SQL query
               └─▶ Cek payment_statuses table langsung
```

#### TIMELINE TIDAK TAMPIL / SALAH
```
USER: "Timeline tidak muncul / cuma 1 kotak merah"
       │
       ▼
TRACE:
       │
       ├─▶ OrderTrackingController::index() → OrderTrackingService::findByResi()
       ├─▶ OrderTimelineBuilder::build(order) → Return array steps
       ├─▶ Cek order array: production_status, payment_status apa?
       │
       ▼
LOGIC TIMELINE:
       │
       ├─▶ Kalau payment_status = 'Ditolak' / 'Ditolak' → Return 1 kotak "Pesanan Ditolak" (rejected=true)
       ├─▶ Kalau production_status = 'Dibatalkan' → Return 1 kotak "Pesanan Dibatalkan" (cancelled=true)
       ├─▶ Normal: 6 stage → currentIndex dari keyword production_status
       ├─▶ DP unpaid → Stage[2] jadi "Menunggu Pelunasan Sisa DP"
       └─▶ Render: pages/order-tracking.php loop $foundOrder['timeline']
```

#### EXPORT GOOGLE SHEETS GAGAL
```
ADMIN: "Export Sheets loading terus / error"
       │
       ▼
CEK:
       │
       ├─▶ POST /admin/pesanan/ekspor-sheets → Timeout?
       ├─▶ Response: JSON error? redirect URL?
       │
       ▼
COMMON CAUSES:
       │
       ├─▶ Webhook URL salah / tidak deploy
       │       └─▶ Cek config/sheets.php + admin settings google_sheets_webhook_url
       │       └─▶ Pastikan Apps Script deploy: Anyone, Execute as Me
       │
       ├─▶ cURL error 60 (SSL)
       │       └─▶ cacert.pem missing di /app/Infrastructure/cert/
       │       └─▶ Download dari https://curl.se/ca/cacert.pem
       │
       ├─▶ 301/302 redirect tidak di-follow
       │       └─▶ Hosting block CURLOPT_FOLLOWLOCATION
       │       └─▶ Already handled di sendToGoogleAppsScript() manual follow
       │
       └─▶ Response parsing gagal
               └─▶ Apps Script return format beda → Cek raw response di error_log
```

---

## Common Issues & Solutions

## 1. Database Connection Issues

### "Koneksi ke database gagal"
**Symptoms:** 500 error, "Layanan database sedang tidak dapat dijangkau"
**Causes:**
- Supabase Transaction Pooler credentials wrong
- IP not allowed in Supabase dashboard
- Network timeout

**Debug:**
```php
// Check config/database.php values
var_dump(require BASE_PATH . '/config/database.php');

// Test connection manually
$pdo = new PDO(
    "pgsql:host=...;port=6543;dbname=postgres;sslmode=require",
    $user, $pass,
    [PDO::ATTR_TIMEOUT => 10]
);
```

**Fix:**
1. Verify `.env` DB credentials
2. Check Supabase → Settings → Database → Connection Pooling → Transaction Mode
3. Ensure server IP in Supabase → Network Restrictions
4. Increase `PDO::ATTR_TIMEOUT` if slow

---

### "SSL certificate problem"
**Symptoms:** cURL error 60 on Google Sheets export
**Fix:**
```php
// Ensure cacert.pem exists
$caBundle = BASE_PATH . '/app/Infrastructure/cert/cacert.pem';
if (!is_file($caBundle)) {
    // Download from https://curl.se/ca/cacert.pem
}
```

---

## 2. File Upload Issues

### "Ukuran file terlalu besar"
**Symptoms:** Upload fails at 2MB limit
**Causes:**
- PHP `upload_max_filesize` / `post_max_size` too low
- Nginx `client_max_body_size` too low

**Fix:**
```ini
; php.ini
upload_max_filesize = 10M
post_max_size = 10M

; nginx.conf
client_max_body_size 10M;
```

### "Format file tidak valid"
**Symptoms:** Valid image rejected
**Causes:**
- MIME detection fails
- File extension mismatch

**Debug:**
```php
// Test ProofUploadValidator
$validator = new ProofUploadValidator();
$error = $validator->validate($_FILES['bukti_pembayaran']);
var_dump($error, ProofUploadValidator::detectMimeType($tmpPath));
```

**Fix:**
1. Ensure `fileinfo` extension enabled
2. Check file isn't corrupted
3. Verify magic bytes match extension

### Supabase Upload Fails
**Symptoms:** "Failed to upload to storage"
**Causes:**
- Bucket doesn't exist
- Service key lacks storage permissions
- Bucket not public

**Fix:**
1. Create buckets in Supabase Storage: `bukti_pembayaran`, `image_products`, `web_data`
2. Use Service Role key (not anon key)
3. Set bucket public: `CREATE POLICY "Public read" ON storage.objects FOR SELECT USING (bucket_id = '...')`

---

## 3. Email Issues

### "Email tidak terkirim"
**Symptoms:** No confirmation email, `email_log.sent = false`
**Debug:**
```php
// Check EmailService logs
error_log('[EmailService] transport: ' . $mailer->getLastTransport());
error_log('[EmailService] error: ' . $mailer->getLastError());
error_log('[EmailService] fallback: ' . ($mailer->didFallback() ? 'yes' : 'no'));
```

**Common Causes:**
| Issue | Fix |
|-------|-----|
| Brevo SMTP key invalid | Regenerate in Brevo dashboard |
| Brevo username wrong | Use `c72f27001@smtp-brevo.com` |
| Port blocked | Ensure 587 open outbound |
| TLS failed | Check `SMTPOptions` SSL verify_peer=false |
| From address not verified | Verify sender in Brevo |

**Test SMTP manually:**
```bash
telnet smtp-relay.brevo.com 587
# Should connect
```

---

## 4. Google Sheets Export Issues

### "Google Apps Script tidak merespon"
**Symptoms:** Export hangs, timeout
**Causes:**
- Web App URL wrong
- Script not deployed as "Anyone"
- Script execution timeout

**Fix:**
1. Verify `GOOGLE_SHEETS_WEBHOOK_URL` in `.env` and admin settings
2. Apps Script → Deploy → New Deployment → Web App → Anyone
3. Increase timeout in `config/sheets.php` (default 45s)
4. Check Apps Script executions log for errors

### "URL spreadsheet tidak valid"
**Symptoms:** Export succeeds but no URL returned
**Debug:**
```php
// Check response parsing in AdminOrderController::sendToGoogleAppsScript()
var_dump($decoded); // Should have 'url' or 'spreadsheet_url'
```

**Fix:**
Ensure Apps Script returns:
```javascript
return ContentService.createTextOutput(JSON.stringify({
  status: 'success',
  url: ss.getUrl(),
  spreadsheet_url: ss.getUrl()
})).setMimeType(ContentService.MimeType.JSON);
```

### 301/302 Redirect Loop
**Symptoms:** cURL follows redirect but fails
**Fix:** Already handled in `sendToGoogleAppsScript()` - manual redirect follow for Google 301/302.

---

## 5. Session/Cookie Issues

### "Sesi admin tidak valid" / CSRF Fail
**Symptoms:** Login redirects back, forms fail with CSRF error
**Causes:**
- Cookie not set (HTTPS mismatch)
- Cookie too large (>4KB)
- Domain/path mismatch

**Debug:**
```php
// Check cookie
var_dump($_COOKIE['fastender_mvc_sess']);
// Decode
$parts = explode('.', $cookie);
$json = base64_decode($parts[0]);
var_dump(json_decode($json, true));
```

**Fix:**
1. Ensure `session.cookie_secure = 1` only on HTTPS
2. Reduce session data (cart images trimmed in `syncCookie()`)
3. Check `session.cookie_domain` matches

### Cart Lost on Checkout
**Symptoms:** Cart empty after redirect
**Causes:**
- Session cookie not sent (cross-domain)
- `session_write_close()` called too early

**Fix:**
1. Ensure same domain for all routes
2. Check `session.cookie_path = /`
3. Verify `session.use_cookies = 1`

---

## 6. Store Status/PO Active Issues

### "Pre-Order Ditutup" when should be open
**Debug:**
```php
// Check StoreStatusService
$service = new StoreStatusService($settings);
var_dump([
    'isOpen' => $service->isStoreOpen(),
    'isPoActive' => $service->isPreOrderActive(),
    'deadline' => $settings['hero_countdown_deadline'] ?? 'none',
    'now' => time(),
    'deadline_ts' => strtotime($settings['hero_countdown_deadline'] ?? ''),
]);
```

**Common Issues:**
| Issue | Fix |
|-------|-----|
| Deadline format invalid | Use `YYYY-MM-DD HH:MM:SS` or `YYYY-MM-DDTHH:MM` |
| Timezone mismatch | Server timezone must be Asia/Jakarta |
| Deadline in past | Update to future date |

---

## 7. Materialized View Issues

### "Katalog kosong" / Products not showing
**Symptoms:** Catalog empty after product creation
**Fix:**
```php
// Manual refresh
$pdo = $container->get(Database::class)->requireConnection();
$pdo->exec('REFRESH MATERIALIZED VIEW katalog');
```

**Auto-refresh:** Called in `ProductModel::create()`, `update()`, `delete()` via `refreshMaterializedView()`

---

## 8. Image Display Issues

### "Gambar tidak muncul" (broken image)
**Causes:**
- Supabase URL expired (signed URLs)
- Local path wrong
- CORS blocked

**Fix:**
1. Use public URLs: `storage->getPublicUrl()` returns permanent public URL
2. Check bucket is public
3. For local: ensure `/uploads/` symlinked or accessible

### Product Images as Data URIs
**Symptoms:** `data:image/...` in catalog
**Fix:** `ProductModel::getList()` converts data URIs to media route:
```php
if (str_starts_with($imgPath, 'data:image/')) {
    $images[$idx] = 'media/product-image?id=' . $id . '&idx=' . $idx . '&v=' . substr(md5($imgPath), 0, 12);
}
```
Controller `ProductController::image()` serves the actual image.

---

## 9. Export Formula Injection

### "Excel shows #NAME? error"
**Cause:** Cells starting with `=`, `+`, `-`, `@` interpreted as formulas
**Fix:** Already implemented in `AdminOrderController::sanitizeSheetRow()`:
```php
if (in_array($first, ['=', '+', '-', '@', "\t", "\r"])) {
    $row[$idx] = "'" . $val;  // Prefix with apostrophe
}
```

---

## 10. JavaScript Errors

### "FastenderCustomDropdown is not defined"
**Cause:** Script load order - dropdown used before `script.js` loads
**Fix:** Ensure `script.js` loads before inline scripts, or use:
```js
if (window.FastenderCustomDropdown) {
    window.FastenderCustomDropdown.sync(select);
}
```

### Swiper Not Working
**Cause:** Swiper JS/CSS not loaded
**Fix:** Check `public/js/swiper-bundle.min.js` and `public/css/swiper-bundle.min.css` included in layout.

### Toast Not Showing
**Cause:** `#toast-container` missing
**Fix:** Ensure `layouts/main.php` includes `<div id="toast-container"></div>`

---

## 11. Debugging Checklist

### Enable Debug Mode
```bash
# .env
APP_DEBUG=true
```

### Check Logs
```bash
# PHP errors
tail -f /var/log/php/error.log

# Nginx
tail -f /var/log/nginx/error.log

# Application logs (grep for context)
grep "CheckoutController" /var/log/php/error.log
grep "EmailService" /var/log/php/error.log
```

### Debug Variables in Views
```php
<!-- Temporary debug in view -->
<pre><?= htmlspecialchars(var_export($variable, true)) ?></pre>
```

### SQL Query Debug
```php
// In Model
$stmt = $pdo->prepare($sql);
$stmt->execute($params);
var_dump($stmt->queryString, $params); // See actual query
```

---

## 12. Performance Issues

### Slow Page Load
**Check:**
1. `katalog` materialized view fresh? `REFRESH MATERIALIZED VIEW katalog;`
2. Database indexes on `orders.created_at`, `order_items.order_id`
3. N+1 queries in views (use `orders_detail` view)
4. Large session cookie (trim cart images in `syncCookie()`)

### Slow Checkout
**Check:**
1. Image compression (client-side canvas) - disable for debug
2. Supabase upload latency - check network
3. Email sending blocking - should be async (TODO)

---

## 13. Deployment Issues

### "Class not found" after deploy
**Fix:** Run `composer dump-autoload -o`

### Permission Denied on Uploads
```bash
chown -R www-data:www-data /var/www/fastender/public/uploads
chmod -R 775 /var/www/fastender/public/uploads
```

### .env Not Loading
```php
// Check Env::load() called in bootstrap.php
Env::load(BASE_PATH . '/.env');
var_dump(Env::get('DB_HOST')); // Should not be empty
```

---

## 14. Quick Reference: Error Codes

| Error | Location | Fix |
|-------|----------|-----|
| `422: Pesanan Belum Lunas` | AdminOrderController::updateStatus | Payment must be Lunas before Dikirim |
| `422: Status pembayaran tidak valid` | AdminOrderController::updatePayment | Status must be in PAYMENT_STATUSES |
| `422: Data alur produksi tidak valid` | AdminOrderController::updateStatus | Status must be in PRODUCTION_STATUSES |
| `403: Sesi admin tidak valid` | AdminController::verifyCsrf | CSRF token mismatch/expired |
| `401: Sesi admin telah berakhir` | AdminController::requireLogin | Session expired, re-login |
| `400: Bukti pembayaran wajib diunggah` | ProofUploadValidator | File required |
| `400: Format file tidak valid` | ProofUploadValidator | JPG/PNG/PDF only |
| `400: Ukuran file terlalu besar` | ProofUploadValidator | Max 2MB |
| `500: Gagal memproses pesanan` | CheckoutController::process | Check error_log for details |

---

*Troubleshooting Guide - Complete*