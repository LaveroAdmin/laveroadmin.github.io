# Log viewer for LaveroAdmin

Interactive Laravel log file viewer with severity filtering and search.

## Installation

```bash
composer require laveroadmin/log-viewer
php artisan admin:import log-viewer
```

Open `http://localhost/admin/logs`.

## Configuration

If your web server blocks requests containing `.log` in the URL, enable URL bypass in `config/admin.php`:

```php
'extensions' => [
    'log-viewer' => [
        'bypass_protected_urls' => true,
        // 'bypass_protected_urls_find'    => ['.'],       // default ['.']
        // 'bypass_protected_urls_replace' => ['[dot]'],   // default ['[dot]']
    ],
],
```

## Safety & Performance

- Log reads are capped at **2 MB per read** (`MAX_READ_BYTES`) to prevent memory exhaustion on very large log files.
- Log file paths are validated against the configured logs directory to prevent path traversal.

## License

Licensed under [The MIT License (MIT)](https://opensource.org/licenses/MIT).
