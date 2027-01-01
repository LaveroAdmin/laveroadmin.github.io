# CKEditor 5

Integrates local **CKEditor 5** (`v49.1.0`) into LaveroAdmin `Model-Form` textarea fields with in-page Media Manager modal integration, fullscreen mode, and automatic locale translations — without external CDN requests.

## Installation

```bash
composer require laveroadmin/ckeditor

php artisan vendor:publish --tag=lavero-admin-ckeditor --force
```

All CKEditor 5 scripts, styles, and translations are bundled locally inside the package. Publishing copies them into `public/vendor/lavero-admin-ckeditor` for direct static serving (with an automatic package fallback route if not yet published).

## Configuration

In the `extensions` section of `config/admin.php`:

```php
'extensions' => [
    'ckeditor' => [
        // Set to false to disable this extension
        'enable' => true,

        // Optional custom local JS/CSS bundle paths
        // 'js_path' => 'vendor/ckeditor5/ckeditor5.umd.js',
        // 'css_path' => 'vendor/ckeditor5/ckeditor5.css',

        // Optional extra scripts and styles
        // 'js' => ['path/to/custom.js'],
        // 'css' => ['path/to/custom.css'],

        // Toggle Media Manager button (default true)
        // 'media_browse' => true,

        // CKEditor 5 configuration options
        'config' => [
            'language' => 'ru',
        ],
    ],
],
```

Available editor options can be found in the [CKEditor 5 Documentation](https://ckeditor.com/docs/ckeditor5/latest/getting-started/index.html).

## Usage

Use `$form->ckeditor()` in your form definition:

```php
$form->ckeditor('content');

// Fluent configuration
$form->ckeditor('content')
    ->height(500)
    ->language('ru')
    ->toolbar([
        'items' => ['undo', 'redo', '|', 'bold', 'italic', 'link', 'bulletedList', 'numberedList'],
    ]);

// Custom options
$form->ckeditor('content')->options(['height' => 400, 'placeholder' => 'Enter content...']);

// Disable Media Manager button
$form->ckeditor('content')->disableMediaBrowse();
```

## Troubleshooting

If the `ckeditor` form field is not recognized or assets were updated, run:

```bash
php artisan vendor:publish --tag=lavero-admin-ckeditor --force
php artisan optimize:clear
```

## License

Licensed under [The MIT License (MIT)](https://opensource.org/licenses/MIT). CKEditor 5 is bundled under GPL-2.0-or-later.

## Publishing Resources

Publish extension resources safely for customization (also available via the **Publish** button in **Admin → Marketplace**):

```bash
php artisan admin:publish ckeditor
php artisan vendor:publish --tag=lavero-admin-ckeditor-views
php artisan vendor:publish --tag=lavero-admin-ckeditor-lang
php artisan vendor:publish --tag=lavero-admin-ckeditor-assets
```
