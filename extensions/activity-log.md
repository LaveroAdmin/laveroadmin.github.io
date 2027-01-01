# Activity Log & Audit Trail

Model change history and audit trail extension for LaveroAdmin based on [Spatie Laravel Activitylog](https://github.com/spatie/laravel-activitylog).

## Requirements

- PHP >= 8.1 (PHP >= 8.4 and Laravel >= 12.0 for `spatie/laravel-activitylog` v5)
- `laveroadmin/laveroadmin`: `^1.0`
- `spatie/laravel-activitylog`: `^4.0 | ^5.0`

## Installation

```bash
composer require laveroadmin/activity-log
```

Publish Spatie Activitylog migration:

```bash
php artisan vendor:publish --provider="Spatie\Activitylog\ActivitylogServiceProvider" --tag="activitylog-migrations"
php artisan migrate
```

Import menu item and permissions:

```bash
php artisan admin:import activity-log
```

Open `http://localhost/admin/activity-log`.

## Model Setup

### Spatie Activitylog v5

```php
use Illuminate\Database\Eloquent\Model;
use Spatie\Activitylog\Models\Concerns\LogsActivity;
use Spatie\Activitylog\Support\LogOptions;

class Post extends Model
{
    use LogsActivity;

    public function getActivitylogOptions(): LogOptions
    {
        return LogOptions::defaults()->logFillable()->logOnlyDirty();
    }
}
```

### Spatie Activitylog v4

Use `Spatie\Activitylog\Traits\LogsActivity` and `Spatie\Activitylog\LogOptions`.

## Features

- **Audit Overview**: List of all recorded actions across your models (`created`, `updated`, `deleted`, `restored`).
- **Visual Diff Viewer**: Interactive modal reading `attribute_changes` (v5) and `properties` (v4/custom properties) side-by-side with color highlights and sensitive attribute masking.
- **Custom Model & Connection**: Resolves table and connection from `activitylog.activity_model` (v5) with fallback to `activitylog.table_name` (v4).
- **Filters**: Quickly filter records by event type and subject model class.
- **Log Pruning**: Purge historical records older than 30 days via `activitylog:clean --force`.

## Publishing Resources

Publish extension resources safely for customization (also available via the **Publish** button in **Admin → Marketplace**):

```bash
php artisan admin:publish activity-log
php artisan vendor:publish --tag=lavero-admin-activity-log-views
php artisan vendor:publish --tag=lavero-admin-activity-log-lang
```
