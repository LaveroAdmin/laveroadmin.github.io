# Cache & System Optimizer

Explore and manage Laravel cache keys, inspect OPcache and compiled artifacts, prune expired entries, run cache store self-tests, and execute Artisan optimization commands from the admin panel without SSH (ideal for shared hosting).

## Installation

```bash
composer require laveroadmin/cache-manager
php artisan admin:import cache-manager
```

## Features

- **Cache Explorer & Key Manager**:
  - Browse, search, and filter active/expired entries on `file`, `database`, and `redis` (`SCAN`) stores
  - Direct key lookup, inspect, create/update (string or JSON with TTL), and delete on any cache driver
  - Sensitive key redaction (`password`, `token`, `secret`, `api_key`, etc.)
  - Prune expired entries on `file` and `database` drivers without wiping active cache
- **Diagnostics & Multi-Store Switcher**:
  - Cache store write/read/delete self-test with latency measurement
  - Inspector for `bootstrap/cache/*` artifacts and compiled Blade views count/size
  - PHP OPcache memory bar, hit rate, cached scripts, and timestamp validation settings
  - Overview and switching across all configured stores in `config/cache.php`
- **Optimization Commands**:
  - `optimize`, `optimize:clear`, `config:cache`/`clear`, `route:cache`/`clear`, `view:cache`/`clear`, `event:cache`/`clear`, `opcache_reset()`, and confirmed `cache:clear` / `flush()`

## Publishing Resources

Publish extension resources safely for customization (also available via the **Publish** button in **Admin → Marketplace**):

```bash
php artisan admin:publish cache-manager
php artisan vendor:publish --tag=lavero-admin-cache-manager-views
php artisan vendor:publish --tag=lavero-admin-cache-manager-lang
```
