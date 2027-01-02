# Helpers

Developer utilities for LaveroAdmin providing a **Scaffold** generator, interactive **Artisan terminal & parameter builder**, **Database terminal**, and **Route list** inspector.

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

Run Laravel Artisan commands from `http://localhost/admin/helpers/terminal/artisan` using an interactive command explorer and visual parameter builder.

### Key Capabilities

- **Command Explorer:** Browse commands grouped by namespace with live search (matches name, aliases, group, description, argument names, and option names), keyboard shortcuts (`/` or `Ctrl+K` to search, `Ctrl+Enter` to run), hidden command toggle, and live catalog refresh (`GET /helpers/terminal/artisan/commands`).
- **Visual Parameter Builder:** Introspects Symfony Console definitions and renders tailored controls for:
  - required, optional, and repeatable (`is_array`) arguments;
  - boolean flags in a compact grid;
  - negatable options (`Default` / `--option` / `--no-option`);
  - required-value and optional-value options (including repeatable options and bare optional flags);
  - smart `<datalist>` autocomplete presets from your app config (`databases`, `cache_stores`, `disks`, `queue_connections`, `environments`, `publish_tags`, `publish_providers`).
- **Global Options & Extra Args:** Collapsible panel for `--no-interaction` (`-n`, enabled by default), `--ansi`, verbosity (`Normal`, `-v`, `-vv`, `-vvv`, `--quiet`), `--env`, and extra raw arguments.
- **Live CLI Bar:** Real-time synchronized `php artisan ...` input box supporting quoted arguments and direct manual editing (with a one-click **Sync from form** button to return to structured mode).
- **ANSI Console Output:** Safe HTML-escaped ANSI color rendering, exit code and execution duration (`ms`) badges, word-wrap toggle, and per-entry copy/re-run buttons.
- **Viewport-Locked Workbench Layout:** On desktop screens, the CLI input bar with the **Run** button and the console output stay permanently visible without scrolling the page, while the command explorer and parameter builder scroll independently. Collapse/expand the parameter builder or maximize the console output in one click.
- **Favorites & History:** Pin frequently used commands and revisit the last 50 executions (click any history entry to restore its builder snapshot or re-run it immediately).

### Blocked Artisan Commands

By default, destructive or long-running Artisan commands are blocked for safety (checked against both canonical names and aliases). You can customize this list in `config/admin.php`:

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
