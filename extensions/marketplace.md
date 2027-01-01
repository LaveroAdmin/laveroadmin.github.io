# Extension Marketplace

Visual extension manager and official marketplace for LaveroAdmin panel.

## Requirements

- PHP >= 8.1
- `laveroadmin/laveroadmin`: `^1.0`

## Installation

```bash
composer require laveroadmin/marketplace
```

Then import the menu item and permissions:

```bash
php artisan admin:import marketplace
```

Open `http://localhost/admin/marketplace`.

## Features

- **Dynamic Repositories**: Fetch extensions from remote or local repositories without updating the marketplace package.
- **Environment Compatibility Matrix**: Automatic verification of PHP version, Laravel Framework, LaveroAdmin version, and required PHP extensions with visual badges and warnings.
- **Extensions Catalog**: Filter by category (*Tools*, *Content*, *System*, *Security*), repository source, or search by keywords.
- **Installed Status**: Track installed versions of packages and identify missing extensions.
- **Interactive Actions**:
  - One-click Install, Update, and Remove via Composer CLI (when `proc_open` is available) **or** pure-PHP ZIP extraction on shared hosting without Composer. ZIP packages are written to `app/Admin/Extensions` (`config('admin.extension_dir')`). If that directory cannot be created or written, installation falls back to `storage/app/lavero-extensions`. Copies already stored in either directory are loaded on boot; the next update moves a storage copy into `app/Admin/Extensions` when that directory is writable.
  - Upload `.zip` extension archives directly from the Marketplace UI.
  - Automatic version comparison (`Update to vX.Y.Z` badge when a newer version is available).
  - Re-import assets and migrations (`migrate --force` + `admin:import`).
  - Pre-installation compatibility alerts.
- **Live Terminal Log**: View real-time console output during operations.
- **Manual CLI Modal**: Copy pre-formatted terminal commands for environments with restricted execution rights.

## Repository Configuration

You can configure official, custom, and local repositories in `config/admin.php`:

```php
'marketplace' => [
    'repositories' => [
        'official' => [
            'name'      => 'Official Repository',
            'type'      => 'remote',
            'url'       => 'https://raw.githubusercontent.com/LaveroAdmin/marketplace/master/repository.json',
            'cache_ttl' => 3600,
        ],
        'my-company' => [
            'name'      => 'Company Private Repo',
            'type'      => 'remote',
            'url'       => 'https://repo.example.com/lavero-extensions.json',
            'cache_ttl' => 1800,
        ],
        'local' => [
            'name' => 'Local Development',
            'type' => 'local',
            'path' => base_path('packages/extensions'),
        ],
    ],
],
```

Click **"Refresh Sources"** in the Marketplace toolbar to flush repository caches and instantly load new packages.

## Security & ZIP Upload Limits

ZIP installation enforces zip-slip path traversal protection, entry-count limits, and total uncompressed size limits. Configure these options in `config/admin.php`:

```php
'extensions' => [
    'marketplace' => [
        'allow_zip_upload'           => true,
        'max_zip_entries'            => 5000,
        'max_zip_uncompressed_bytes' => 150 * 1024 * 1024, // 150 MB
    ],
],
```

## Publishing Resources

Publish extension resources safely for customization (also available via the **Publish** button in **Admin → Marketplace**):

```bash
php artisan admin:publish marketplace
php artisan vendor:publish --tag=lavero-admin-marketplace-views
php artisan vendor:publish --tag=lavero-admin-marketplace-lang
```
