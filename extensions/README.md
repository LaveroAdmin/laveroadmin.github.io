# Admin Extensions

LaveroAdmin features a rich, plug-and-play extension ecosystem. Extensions allow you to effortlessly add complex administrative capabilities — from queue and backup management to WYSIWYG editors and firewalls — with minimal setup.

---

## Official Extensions Directory

| Extension | Package | Description | Docs |
| :--- | :--- | :--- | :--- |
| **Helpers** | `laveroadmin/helpers` | Code generators, scaffolding for models/controllers/migrations | [Read docs](/extensions/helpers.md) |
| **Log Viewer** | `laveroadmin/log-viewer` | Interactive log file viewer with level filters and search | [Read docs](/extensions/log-viewer.md) |
| **Backup Manager** | `laveroadmin/backup` | Database and file backups manager powered by Spatie Backup | [Read docs](/extensions/backup.md) |
| **Marketplace** | `laveroadmin/marketplace` | Extension marketplace & lifecycle manager | [Read docs](/extensions/marketplace.md) |
| **Queue Manager** | `laveroadmin/queue-manager` | Queue monitoring, failed jobs retry/forget, and batch tracking | [Read docs](/extensions/queue-manager.md) |
| **Activity Log** | `laveroadmin/activity-log` | Audit trail and user action history powered by Spatie Activitylog | [Read docs](/extensions/activity-log.md) |
| **Analytics (Yandex & Google)** | `laveroadmin/analytics` | Yandex Metrika & GA4/GTM tracking, API sync, combined & comparative metrics, insights, goals, and Eloquent content correlation | [Read docs](/extensions/analytics.md) |
| **Translations** | `laveroadmin/translations` | Unified PHP/JSON lang files editor and multilingual Eloquent content manager (migration generator, single-switcher Form Builder UI, Grid integration, fallback, Content Locales UI, SEO) | [Read docs](/extensions/translations.md) |
| **Media Manager** | `laveroadmin/media-manager` | File explorer and media manager for storage disks | [Read docs](/extensions/media-manager.md) |
| **Config Manager** | `laveroadmin/config` | Visual Form Builder studio, 21 field types, presets, JSON import/export, and cached settings manager | [Read docs](/extensions/config.md) |
| **Scheduling** | `laveroadmin/scheduling` | Crontab and scheduled tasks manager and inspector | [Read docs](/extensions/scheduling.md) |
| **Reporter** | `laveroadmin/reporter` | Exception tracker and error reporter | [Read docs](/extensions/reporter.md) |
| **WAFU Firewall** | `laveroadmin/wafu` | Web application firewall, security center with posture checks, rule suggestions, rule management, and threat logging | [Read docs](/extensions/wafu.md) |
| **Grid Sortable** | `laveroadmin/grid-sortable` | Drag & drop sorting for Model-Grid rows | [Read docs](/extensions/grid-sortable.md) |
| **CKEditor** | `laveroadmin/ckeditor` | CKEditor 5 WYSIWYG editor integration for Model-Form | [Read docs](/extensions/ckeditor.md) |
| **SEO & Redirects** | `laveroadmin/seo` | Full SEO suite: global & per-URL meta tags, `sitemap.xml` builder, wildcard/regex redirects, 404 monitor, and `robots.txt` analyzer | [Read docs](/extensions/seo.md) |
| **Site Menus** | `laveroadmin/menus` | Public site navigation menus builder with drag-and-drop hierarchy and permanent caching | [Read docs](/extensions/menus.md) |
| **Notifications** | `laveroadmin/notifications` | Alerts to Telegram, Webhook, or Email on WAFU blocks, exceptions, backups, and custom events | [Read docs](/extensions/notifications.md) |
| **Cache Manager** | `laveroadmin/cache-manager` | Cache key explorer/editor, OPcache & artifacts diagnostics, expired pruning, and Artisan optimization without SSH | [Read docs](/extensions/cache-manager.md) |
| **Forms & Leads** | `laveroadmin/forms` | Public contact/lead form builder and submissions inbox with statuses and notes | [Read docs](/extensions/forms.md) |
| **Mail Log** | `laveroadmin/mail-log` | Outgoing Laravel emails logger and previewer with sensitive token redaction | [Read docs](/extensions/mail-log.md) |
| **Sessions & Audit** | `laveroadmin/sessions` | Active admin sessions viewer, remote revocation, and login history audit | [Read docs](/extensions/sessions.md) |
| **TipTap Editor** | `laveroadmin/tiptap` | Modern headless TipTap WYSIWYG editor field for Model-Form | [Read docs](/extensions/tiptap.md) |

---

## How to Install an Extension

### Option A: Via Marketplace (Recommended)

When you install an extension through **Marketplace** (`Admin -> Marketplace`), it **automatically**:
1. Downloads and installs the package (via Composer, or as a ZIP into `app/Admin/Extensions`, falling back to `storage/app/lavero-extensions` when that directory is not writable).
2. Runs `php artisan migrate --force` to create extension database tables.
3. Runs `php artisan admin:import <extension-name>` to register admin menu items and permissions.

For most extensions, **no additional commands are needed** after Marketplace installation.

### Option B: Via Composer CLI

```bash
composer require laveroadmin/<extension-name>
php artisan migrate
php artisan admin:import <extension-name>
```

---

## What Needs Manual Setup After Installation?

| Setup Type | Extensions | What to Do After Marketplace Install |
| :--- | :--- | :--- |
| **Plug & Play (No extra steps)** | `cache-manager`, `config`, `forms`, `helpers`, `log-viewer`, `mail-log`, `marketplace`, `notifications`, `scheduling`, `translations` | Works immediately — open the new item in the admin sidebar. |
| **One-time publish / Artisan step** | `analytics`, `backup`, `activity-log`, `media-manager`, `queue-manager`, `sessions` | `analytics`: enter YM/GA4 credentials in Settings & schedule `analytics:sync`; `backup`: publish `spatie/laravel-backup` config; `activity-log`: publish Spatie migrations & `migrate`; `media-manager`: ensure `storage:link`; `queue-manager`: create `failed_jobs` / `job_batches` tables if missing; `sessions`: set `SESSION_DRIVER=database` for remote revocation. |
| **Register Middleware / Handler** | `seo`, `wafu`, `reporter` | `seo`: append `SeoMiddleware` (or `RedirectMiddleware`) to `web` middleware and add `@seoMeta` in layout `<head>`; `wafu`: append `WafuFirewallMiddleware` (optional `vendor:publish --tag=wafu-config`); `reporter`: call `Reporter::report($e)` in your exception handler. |
| **Use in Forms / Grids / Blade** | `ckeditor`, `tiptap`, `grid-sortable`, `menus`, `translations` | Call `$form->ckeditor('field')`, `$form->tiptap('field')`, `$grid->sortable()`, `site_menu('header')`, or `$form->text('title')->translatable()` / `$form->translatable(...)` in your controllers/views. |

---

## Publishing & Customizing Extension Resources

Every extension with customizable resources registers standardized Laravel publish tags following the pattern `lavero-admin-<extension>-<type>` (`views`, `lang`, `assets`, `config`, `migrations`). You can safely publish and edit files without losing your changes on package updates.

### Via Artisan CLI

List every registered LaveroAdmin core and extension publish tag:

```bash
php artisan admin:publish --list
```

Publish all or selected resources for an extension:

```bash
php artisan admin:publish seo
php artisan admin:publish seo --views --lang
php artisan admin:publish analytics --migrations
php artisan admin:publish ckeditor --assets --force
```

Or use standard Laravel `vendor:publish`:

```bash
php artisan vendor:publish --tag=lavero-admin-seo-views
php artisan vendor:publish --tag=lavero-admin-seo-lang
php artisan vendor:publish --tag=lavero-admin-seo-migrations
```

Publish core LaveroAdmin Blade views explicitly when needed (the default `php artisan admin:publish` without flags omits core views for backward compatibility):

```bash
php artisan admin:publish --views
php artisan admin:publish --all
```

### Via Marketplace UI (No SSH Required)

On installed extension cards in **Admin → Marketplace**, click the **Publish** button to choose resource types (`views`, `lang`, `assets`, `config`, `migrations`), optionally overwrite existing edits (`--force`), and run `vendor:publish` directly from the admin panel.

### Where Published Files Live

| Resource | Destination | Notes |
| :--- | :--- | :--- |
| **Views** | `resources/views/vendor/<namespace>/` | Laravel automatically prefers your published Blade files |
| **Language files** | `lang/vendor/<namespace>/<locale>/` | Automatically overrides package translations; editable right inside **Translations → Language Files** as `vendor/<namespace>/<group>` |
| **Assets** | `public/vendor/<namespace>/` | Static JS/CSS files (`ckeditor` and `reporter` also keep legacy tags `lavero-admin-ckeditor` / `lavero-admin-reporter`) |
| **Config** | `config/<file>.php` | Currently used by `translations` (`config/translatable.php`) |
| **Migrations** | `database/migrations/` | Extensions skip their bundled migration when a file with the same filename is already published in `database/migrations/`, while new migrations added in future updates still run automatically |

> [!NOTE]
> Three extensions use shorter view/translation namespaces than their package key:
> - `cache-manager` → `resources/views/vendor/lavero-admin-cache/` and `lang/vendor/lavero-admin-cache/`
> - `log-viewer` → `resources/views/vendor/lavero-admin-logs/` and `lang/vendor/lavero-admin-logs/`
> - `media-manager` → `resources/views/vendor/lavero-admin-media/` and `lang/vendor/lavero-admin-media/`

---

## Extension Configuration

Extensions can be customized in `config/admin.php` under the `extensions` key:

```php
'extensions' => [
    'backup' => [
        'enable' => true,
    ],
    'queue-manager' => [
        'enable' => true,
    ],
    'activity-log' => [
        'enable' => true,
    ],
    'translations' => [
        'enable' => true,
    ],
],
```

---

## Creating Your Own Extensions

You can build custom extensions and share them with the community. Learn more in our [Extension Development Guide](/extensions/development.md).
