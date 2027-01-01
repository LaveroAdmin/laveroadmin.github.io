# Log Viewer for LaveroAdmin

Real-time viewer for Laravel log files (`storage/logs/*.log`) with incremental live tail, server-side search, severity filtering, stack trace highlighting, and file management.

## Installation

```bash
composer require laveroadmin/log-viewer
php artisan admin:import log-viewer
```

Open `/admin/logs` in your browser.

## Configuration

If your web server blocks requests containing `.log` in the URL, enable URL bypass in `config/admin.php`:

```php
'extensions' => [
    'log-viewer' => [
        'enable' => true,
        'bypass_protected_urls' => true,
        // 'bypass_protected_urls_find'    => ['.'],       // default ['.']
        // 'bypass_protected_urls_replace' => ['[dot]'],   // default ['[dot]']
    ],
],
```

## Routes

| Method | URI | Name | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/admin/logs` | `log-viewer-index` | Opens the latest modified `.log` file (or an empty state if none exist) |
| `GET` | `/admin/logs/{file}` | `log-viewer-file` | Displays a log file (`offset`, `per_page`, `level`, `q` query params) |
| `GET` | `/admin/logs/{file}/tail` | `log-viewer-tail` | Returns newly appended rows from the given byte `offset` as JSON |
| `GET` | `/admin/logs/{file}/download` | `log-viewer-download` | Downloads the log file |
| `POST` | `/admin/logs/{file}/clear` | `log-viewer-clear` | Truncates the log file (checks writability) |
| `POST` | `/admin/logs/{file}/delete` | `log-viewer-delete` | Permanently deletes the log file |

## Features

- **Incremental Live Tail:** Polls `/tail` every 3 seconds, respects active filters, pauses when the browser tab is hidden, and cleans up timers on PJAX navigation.
- **Server-Side Search & Filters:** Searches the latest 4 MB of the selected file by level and case-insensitive substring; supports clickable level summary badges and `20 / 50 / 100 / 200` entries per page.
- **Stack Trace Formatting:** Highlights application frames vs. `vendor/` frames inside `.la-console` with copy buttons for both messages and full stack traces.
- **File Sidebar:** Lists all `.log` files with sizes, last-modified timestamps (`filemtime`), and instant filename search.
- **Empty States & Localization:** Graceful empty states when `storage/logs` has no `.log` files or no entries match filters, fully localized in English and Russian (`en` / `ru`).

## Safety & Performance

- Log reads are capped at **2 MB per page/tail read** and **4 MB per server-side search** to prevent memory exhaustion on large log files.
- Log file paths are strictly validated against `realpath(storage_path('logs'))`, rejecting null bytes, traversal sequences, and non-`.log` extensions.
- Sensitive values (Bearer tokens, passwords, secrets, API keys, cookies) are automatically redacted before rendering.

## License

Licensed under [The MIT License (MIT)](https://opensource.org/licenses/MIT).

## Publishing Resources

Publish extension resources safely for customization (also available via the **Publish** button in **Admin → Marketplace**):

```bash
php artisan admin:publish log-viewer
php artisan vendor:publish --tag=lavero-admin-log-viewer-views
php artisan vendor:publish --tag=lavero-admin-log-viewer-lang
```
