# Media manager

Local and cloud filesystem explorer and file manager for LaveroAdmin.

## Installation

```bash
composer require laveroadmin/media-manager
php artisan admin:import media-manager
```

## Configuration

Open `config/admin.php` and specify the disk you want to manage:

```php
'extensions' => [
    'media-manager' => [
        'disk' => 'public', // Points to the disk set in config/filesystems.php

        // Optional: restrict uploads to an explicit allowlist of extensions
        // 'allowed_extensions' => ['jpg', 'jpeg', 'png', 'webp', 'pdf'],

        // Optional: override the default deny list of executable/active-content extensions
        // 'denied_extensions' => ['php', 'phtml', 'phar', 'sh', 'exe', 'html', 'svg'],
    ],
],
```

Access the media manager at `http://localhost/admin/media`.

> [!NOTE]
> To preview images stored on the `public` disk, ensure the `url` option is configured in `config/filesystems.php` and run `php artisan storage:link`.

```php
'disks' => [
    'public' => [
        'driver'     => 'local',
        'root'       => storage_path('app/public'),
        'url'        => env('APP_URL').'/storage',
        'visibility' => 'public',
    ],
],
```

## Upload Security

- All relative paths (browse, upload, move, rename, delete) are sanitized to prevent directory traversal.
- Executable and active-content file extensions are blocked by default. Both the client extension and MIME-guessed extension are checked against `allowed_extensions` (if configured) or `denied_extensions`.

## Features & Usage

### 1. View Modes
- **Table View:** Compact list displaying file name, icon/thumbnail, file size, last modified timestamp, and action buttons.
- **Grid View:** Card-based thumbnail view ideal for image galleries and browsing.

### 2. File & Directory Management
- **Upload:** Upload multiple files at once directly to the current working directory.
- **New Folder:** Create nested directory structures with a single click.
- **Navigation:** Breadcrumbs bar showing current folder hierarchy with quick navigation.
- **Delete / Move / Rename:** Safely manage files and directories with confirmation modals.

### 3. Model-Form Integration (Mediapicker)

Use Media Manager as an interactive modal file picker inside any `Model-Form`:

```php
use LaveroAdmin\Admin\Form;

$form = new Form(new Post());

// Image field with media picker
$form->image('cover_image')->pickFile('media');

// Document or attachment field
$form->file('pdf_attachment')->pickFile('media');
```

## Publishing Resources

Publish extension resources safely for customization (also available via the **Publish** button in **Admin → Marketplace**):

```bash
php artisan admin:publish media-manager
php artisan vendor:publish --tag=lavero-admin-media-manager-views
php artisan vendor:publish --tag=lavero-admin-media-manager-lang
```
