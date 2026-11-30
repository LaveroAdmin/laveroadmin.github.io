# CKEditor 5

Integrates **CKEditor 5** (Super Build) into LaveroAdmin `Model-Form` textarea fields with in-page Media Manager modal integration, fullscreen mode, and automatic locale translations.

## Installation

```bash
composer require laveroadmin/ckeditor
```

CKEditor 5 assets and translations are loaded automatically from CDN (`https://cdn.ckeditor.com/ckeditor5/41.4.2/super-build/`), or you can specify a local `js_path` in `config/admin.php`.

## Configuration

In the `extensions` section of `config/admin.php`:

```php
'extensions' => [
    'ckeditor' => [
        // Set to false to disable this extension
        'enable' => true,

        // Optional custom JS bundle path (overrides CDN)
        // 'js_path' => 'vendor/ckeditor5/ckeditor.js',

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
    ->language('ru')
    ->toolbar([
        'items' => ['undo', 'redo', '|', 'bold', 'italic', 'link', 'bulletedList', 'numberedList'],
    ]);

// Custom options
$form->ckeditor('content')->options(['placeholder' => 'Enter content...']);

// Disable Media Manager button
$form->ckeditor('content')->disableMediaBrowse();
```

## Troubleshooting

If the `ckeditor` form field is not recognized, clear compiled services and caches:

```bash
php artisan optimize:clear
```

## License

Licensed under [The MIT License (MIT)](https://opensource.org/licenses/MIT).
