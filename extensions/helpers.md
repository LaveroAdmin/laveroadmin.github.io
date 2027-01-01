# Helpers

Developer utilities for LaveroAdmin providing a **Scaffold** generator, **Database terminal**, **Artisan terminal**, and **Route list** inspector.

## Installation

```bash
composer require laveroadmin/helpers
php artisan admin:import helpers
```

> [!NOTE]
> Some tools create or modify files in your project (make sure directory permissions allow writes). Certain interactive console commands cannot run inside a web request.

## Scaffold

Generate controllers, models, migrations, and optionally run migrations from `http://localhost/admin/helpers/scaffold`. The primary key field is generated automatically, and fields can be reordered via drag-and-drop using the standard 6-dot grip handle.

## Database Terminal

Run database queries directly from `http://localhost/admin/helpers/terminal/database` (supports `mysql`, `mongodb`, and `redis`). Switch the active connection in the top-right corner and enter a query in the terminal input.

## Artisan Terminal

Run Laravel Artisan commands from `http://localhost/admin/helpers/terminal/artisan`.

### Blocked Artisan Commands

By default, destructive or long-running Artisan commands are blocked for safety. You can customize this list in `config/admin.php`:

```php
'extensions' => [
    'helpers' => [
        'blocked_artisan_commands' => [
            'tinker',
            'db:wipe',
            'migrate:fresh',
            'migrate:reset',
            'down',
            'env:encrypt',
            'key:generate',
        ],
    ],
],
```

## Route List

Inspect and filter all registered application routes (URI, HTTP methods, name, action, and middleware) at `http://localhost/admin/helpers/routes`.

## Publishing Resources

Publish extension resources safely for customization (also available via the **Publish** button in **Admin → Marketplace**):

```bash
php artisan admin:publish helpers
php artisan vendor:publish --tag=lavero-admin-helpers-views
php artisan vendor:publish --tag=lavero-admin-helpers-lang
```
