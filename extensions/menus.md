# Site Menus Builder

Build and manage public site navigation menus (`header`, `footer`, `sidebar`) with per-menu drag-and-drop hierarchy and permanent caching.

## Installation

```bash
composer require laveroadmin/menus
php artisan migrate
php artisan admin:import menus
```

## Managing Menu Items

1. Open **Site Menus** (`/admin/site-menus`) and click **Items (N)** on any menu row, or open **Menu Items** and switch between menus using the top selector bar.
2. Reorder and nest items via drag-and-drop within the selected menu and click **Save** — changes are saved and cached automatically for that menu only.
3. Add new items directly from the quick-create panel on the right (`parent_id` options are automatically filtered to the active menu).

## Usage in Blade

```php
@foreach(site_menu('header') as $item)
    <a href="{{ $item['url'] }}" target="{{ $item['target'] }}">{{ $item['title'] }}</a>
@endforeach
```

## Publishing Resources

Publish extension resources safely for customization (also available via the **Publish** button in **Admin → Marketplace**):

```bash
php artisan admin:publish menus
php artisan vendor:publish --tag=lavero-admin-menus-views
php artisan vendor:publish --tag=lavero-admin-menus-lang
php artisan vendor:publish --tag=lavero-admin-menus-migrations
```
