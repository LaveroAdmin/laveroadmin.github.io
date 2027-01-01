# Configuration Management

Visual Form Builder studio, tabbed Settings Form, and forever-cached runtime configuration stored in the database (`laveroadmin/config`).

## Installation

```bash
composer require laveroadmin/config
php artisan migrate
php artisan admin:import config
```

Load stored settings into Laravel's config repository inside `app/Providers/AppServiceProvider.php`:

```php
<?php

namespace App\Providers;

use Illuminate\Support\Facades\Schema;
use Illuminate\Support\ServiceProvider;
use LaveroAdmin\Admin\Config\Config;

class AppServiceProvider extends ServiceProvider
{
    public function boot(): void
    {
        if (Schema::hasTable(config('admin.extensions.config.table', 'admin_config'))) {
            Config::load();
        }
    }
}
```

Open `http://localhost/admin/config`.

## Screens & Navigation

A shared subnavigation bar links all three views and exposes cache status, **Clear Cache**, and **Import / Export**:

- **Settings Form (`/admin/config`)**: Responsive tabbed form organized by sections and 12-column widths, with cross-tab live search, unsaved-changes badge, `Ctrl+S` save shortcut, active tab preservation, reset-to-default buttons, server-side validation (type checks + custom Laravel rules), and 1-click copy for `config('...')` keys.
- **Form Builder Studio (`/admin/config/builder`)**: 3-column zero-reload studio with:
  - **Field Palette**: 21 categorized field types — click to insert or drag directly onto the canvas.
  - **Canvas**: 12-column CSS grid with width switcher pills (`1/1`, `1/2`, `1/3`), live miniature control previews, draggable tabs, drag-and-drop field reordering (including cross-tab moves via tab pills or **All Tabs** mode), rename/delete tab modals, field duplication, and **Preview** mode.
  - **Field Inspector**: Two-way live preview binding, automatic Cyrillic/Latin label-to-key transliteration for new fields, visual key-value **Choices** editor (with add/reorder/delete and **Bulk Text** toggle), prefix/suffix addons, min/max/step, rows, JSON auto-decode option, switch on/off labels, file accept filter, required toggle, and custom validation rules.
  - **Presets**: One-click starter groups (*Site Identity*, *Contacts & Social*, *Mail / SMTP*, *SEO & Analytics*, *Maintenance & Access*) that never overwrite existing keys.
- **All Keys (`/admin/config/table`)**: Filterable raw Grid table with key/label/tab/type filters and masked password values.

## Supported Field Types (21)

| Group | Types |
| :--- | :--- |
| **Basic Inputs** | `text`, `textarea`, `number`, `range`, `switch` |
| **Choices & Lists** | `select`, `radio`, `checkbox`, `tags` |
| **Data & Contact** | `email`, `url`, `tel`, `password`, `color`, `date`, `datetime` |
| **Media & Code** | `image`, `file`, `json`, `code` |
| **Layout** | `section` (visual heading/divider; never loaded into `config()`) |

## Import & Export (JSON)

- **Export (`GET /admin/config/export`)**: Downloads schema, layout options, and values as JSON. Password/secret values are omitted unless `?include_secrets=1` is explicitly checked.
- **Import (`POST /admin/config/import`)**: Upload a `.json` file (max 2 MB) or paste raw JSON in one of three modes:
  - `merge` — create/update schema and values (preserves non-empty secrets when incoming value is empty).
  - `schema_only` — update field definitions without overwriting existing values.
  - `values_only` — update values for existing keys only.

## PHP API & Artisan Command

```php
use LaveroAdmin\Admin\Config\Config;

// Read via Laravel helper or extension API
$siteTitle = config('site.title');
$perPage   = Config::get('site.per_page', 20);
$allValues = Config::all();

// Check existence
if (Config::has('mail.from.address')) {
    // ...
}

// Create or update programmatically (flushes cache & updates runtime config)
Config::set('site.tagline', 'Fast Admin Panel', [
    'label' => 'Tagline',
    'tab'   => 'General',
    'type'  => 'text',
]);

// Delete a key or flush cache
Config::forget('legacy.key');
Config::flush();
```

Flush the forever-cached configuration snapshot from the CLI:

```bash
php artisan admin:config:clear
```

## Notes on Caching & Security

- Settings are cached with `Cache::rememberForever` and invalidated automatically on save, delete, reorder, tab rename/delete, preset apply, and JSON import.
- `password` fields are masked in Grid/Show views, excluded from JSON exports by default, and preserved when left blank during form submission.
- Uploaded `image` files are checked against an image extension allowlist (`jpg`, `jpeg`, `png`, `gif`, `webp`); uploaded `file` attachments are checked against LaveroAdmin's denied-extensions list. Replacing or deleting a file removes the previous copy from the `config/` directory.

## Publishing Resources

Publish extension resources safely for customization (also available via the **Publish** button in **Admin → Marketplace**):

```bash
php artisan admin:publish config
php artisan vendor:publish --tag=lavero-admin-config-views
php artisan vendor:publish --tag=lavero-admin-config-lang
php artisan vendor:publish --tag=lavero-admin-config-migrations
```
