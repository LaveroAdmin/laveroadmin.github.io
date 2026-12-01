# Activity Log & Audit Trail

Model change history and audit trail extension for LaveroAdmin based on [Spatie Laravel Activitylog](https://github.com/spatie/laravel-activitylog) (`^4.0` and `^5.0`).

## Requirements

- PHP >= 8.1 (PHP >= 8.4 and Laravel >= 12.0 for `spatie/laravel-activitylog` `^5.0`)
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

## Model Configuration (v5)

In Spatie Activitylog v5, add `Spatie\Activitylog\Models\Concerns\LogsActivity` (or `HasActivity`) to your tracked Eloquent models:

```php
use Spatie\Activitylog\Models\Concerns\LogsActivity;
use Spatie\Activitylog\Support\LogOptions;

class Article extends Model
{
    use LogsActivity;

    public function getActivitylogOptions(): LogOptions
    {
        return LogOptions::defaults()
            ->logOnly(['title', 'content', 'status'])
            ->logOnlyDirty();
    }
}
```

The extension automatically supports both Spatie Activitylog v5 (`attribute_changes` column and `activitylog.activity_model` table/connection resolution) and v4 (`properties` column and `activitylog.table_name`).

## Features

- **Audit Overview**: List of all recorded actions across your models (`created`, `updated`, `deleted`, `restored`).
- **Visual Diff Viewer**: Interactive modal comparing old and new values side-by-side with color highlights and automatic redaction of sensitive keys.
- **Filters**: Quickly filter records by event type and subject model class.
- **Log Pruning**: Purge historical records older than 30 days (`activitylog:clean --days=30 --force`).
