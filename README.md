# Fastender Pre-Order Platform - Complete Documentation

## Project Overview

**Fastender** adalah platform pre-order apparel & merchandise untuk angkatan 2026 (PBL Kelompok 6 Kreanova Tender Project). Aplikasi ini dibangun dengan **PHP murni** (tanpa framework full-stack) menggunakan arsitektur MVC sederhana dengan Dependency Injection.

**Tech Stack:**
- **Language:** PHP 8.1+
- **Database:** PostgreSQL (Supabase via Transaction Pooler)
- **Architecture:** MVC + Service Layer + Repository Pattern
- **DI Container:** Custom `App\Core\Container` (singleton-based)
- **Routing:** Custom `App\Core\Router` (array-based)
- **Session:** Custom cookie-backed session (`App\Core\Session`)
- **Email:** PHPMailer via Brevo SMTP Relay
- **Storage:** Supabase Storage / Local fallback
- **Frontend:** Vanilla JS + Tailwind-like CSS utilities

---

## Documentation Index

### Core Architecture
| File | Description |
|------|-------------|
| [`01_PROJECT_OVERVIEW.md`](01_PROJECT_OVERVIEW.md) | Complete project overview, tech stack, directory structure, routing, database schema, configuration, architectural patterns, security features, file upload flow, email system, Google Sheets export, production/payment status flows, store status logic, cart system, product catalog, admin features, helper functions, frontend architecture, deployment notes, testing checklist |

### Controller Reference
| File | Description |
|------|-------------|
| [`02_CONTROLLER_REFERENCE.md`](02_CONTROLLER_REFERENCE.md) | All 16 controllers with methods, routes, request/response formats, base classes, response patterns, route registration flow |

### Model Reference
| File | Description |
|------|-------------|
| [`03_MODEL_REFERENCE.md`](03_MODEL_REFERENCE.md) | All 6 models implementing Contracts, infrastructure models (LocalStorage, SupabaseStorage), database views (orders_detail, katalog), key relationships, common queries |

### Service Reference
| File | Description |
|------|-------------|
| [`04_SERVICE_REFERENCE.md`](04_SERVICE_REFERENCE.md) | All 14 services with methods, constants, business logic implementations (AuthService, CartService, CatalogService, CheckoutService, EmailService, OrderAdminService, OrderTimelineBuilder, OrderTrackingService, StoreService, StoreStatusService, LayoutDataProvider, ProofUploadValidator, AdminDashboardService) |

### View Reference
| File | Description |
|------|-------------|
| [`05_VIEW_REFERENCE.md`](05_VIEW_REFERENCE.md) | View architecture, layout system, all customer/admin pages, scripts architecture (10 modules), custom components (pill dropdown, custom select, toast, modal), data flow to views, template helpers |

### Database Reference
| File | Description |
|------|-------------|
| [`06_DATABASE_REFERENCE.md`](06_DATABASE_REFERENCE.md) | Complete schema for 9 tables + 2 views, relationships diagram, common queries, migration notes, backup strategy |

### Frontend Reference
| File | Description |
|------|-------------|
| [`07_FRONTEND_REFERENCE.md`](07_FRONTEND_REFERENCE.md) | CSS design tokens, utility classes, component classes, JavaScript modules (10 modules), admin scripts, custom components, image handling, responsive breakpoints, accessibility, performance, browser support |

### Deployment & Configuration
| File | Description |
|------|-------------|
| [`08_DEPLOYMENT_CONFIG.md`](08_DEPLOYMENT_CONFIG.md) | Server requirements, environment variables, config files, web server config (Apache/Nginx), Supabase setup, Google Apps Script setup, deployment checklist, monitoring, backup strategy, scaling considerations |

### Business Logic & Flows
| File | Description |
|------|-------------|
| [`09_BUSINESS_LOGIC_FLOWS.md`](09_BUSINESS_LOGIC_FLOWS.md) | Order lifecycle state machines, payment schemes, shipping logic, store status gates, admin verification rules, pelunasan flow, timeline display logic, dashboard metrics, export mapping, file cleanup rules, security rules, email triggers |

### API Endpoints
| File | Description |
|------|-------------|
| [`10_API_ENDPOINTS.md`](10_API_ENDPOINTS.md) | All customer/admin endpoints with request/response formats, error codes, CSRF handling, rate limiting |

### Troubleshooting
| File | Description |
|------|-------------|
| [`11_TROUBLESHOOTING.md`](11_TROUBLESHOOTING.md) | Database connection, file upload, email, Google Sheets, session, store status, materialized view, images, formula injection, JavaScript, debugging checklist, performance, deployment issues, error code reference |

---

## Quick Start

### Development Setup
```bash
# 1. Clone & install
git clone <repo>
cd KELOMPOK6-KREANOVA-TENDER-PROJECT
composer install

# 2. Configure environment
cp .env.example .env
# Edit .env with your credentials

# 3. Run migrations (see 06_DATABASE_REFERENCE.md)
# 4. Configure web server (Apache/Nginx) pointing to public/
# 5. Set up Supabase buckets
# 6. Deploy Google Apps Script for Sheets export
```

### Key Entry Points
- **Customer:** `/` (home), `/katalog` (catalog), `/checkout` (checkout), `/pesanan-saya` (tracking)
- **Admin:** `/admin-login` (login), `/admin/dashboard` (dashboard), `/admin/pesanan` (orders), `/admin/produk` (products), `/admin/pengaturan` (settings)

---

## Architecture Highlights

### Dependency Injection
All dependencies wired in `app/bootstrap.php`:
```php
$container->singleton(Service::class, fn($c) => new Service($c->get(Dependency::class)));
```

### Repository Pattern
Controllers → Services → Repository Interfaces → Models → Database

### Service Layer
Business logic isolated in `app/Services/` - controllers only handle HTTP.

### Custom Router
Simple array-based routing in `config/routes.php` → `App\Core\Router`.

### View System
- `View::page()` - Customer layout
- `View::admin()` - Admin layout  
- `View::standalone()` - No layout (login)

---

## Key Business Rules

1. **Order Flow:** Checkout → Menunggu Konfirmasi → (Admin verifies) → Diproses → Produksi → Siap Dikirim → (Payment Lunas) → Dikirim → Selesai
2. **Terminal States:** Ditolak (payment) / Dibatalkan (admin) → Single red timeline box
3. **DP Scheme:** 50% upfront → pelunasan later → cannot ship until Lunas
4. **Store Gates:** Must be open + PO active + cart not empty
5. **Auto-transitions:** Payment verified → production auto `Diproses`

---

## Security Features

- CSRF on all POST endpoints
- Prepared statements (SQL injection prevention)
- XSS prevention via `htmlspecialchars()` / `sanitize()`
- File upload validation (MIME magic bytes, extension, size)
- bcrypt password hashing
- Signed session cookies (HMAC-SHA256)
- Formula injection prevention in exports
- Rate limiting on login/OTP

---

## External Integrations

| Service | Purpose | Config |
|---------|---------|--------|
| **Supabase** | Database + Storage | `config/database.php`, `config/storage.php` |
| **Brevo SMTP** | Transactional emails | `config/mail.php` |
| **Google Apps Script** | Sheets export | `config/sheets.php` |

---

## Maintenance Commands

```bash
# Refresh materialized view (after product changes)
php -r "require 'app/bootstrap.php'; \$c=require 'app/bootstrap.php'; \$c[0]->get(\App\Models\ProductModel::class)->refreshMaterializedView();"

# Clear cache (if any)
rm -rf var/cache/*

# Backup database
pg_dump -h $DB_HOST -p $DB_PORT -U $DB_USER -d $DB_NAME | gzip > backup_$(date +%Y%m%d).sql.gz
```

---

## Support

For issues, check:
1. [`11_TROUBLESHOOTING.md`](11_TROUBLESHOOTING.md) - Common problems
2. Log files: `/var/log/php/error.log`, `/var/log/nginx/error.log`
3. Enable `APP_DEBUG=true` in `.env` for detailed errors

---

*Documentation generated from codebase analysis*
*Last updated: 2026-12-13*