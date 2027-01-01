# Task scheduling

Web interface for managing Laravel scheduled tasks, triggering manual runs, toggling task availability, and viewing execution history.

## Installation

```bash
composer require laveroadmin/scheduling
php artisan admin:import scheduling
```

Then open `http://localhost/admin/scheduling`.

## Features

- **Task Overview:** Responsive table showing each task command, cron expression, readable schedule, next run time, last run status/duration, and description.
- **Manual Run:** Trigger any scheduled task directly from the panel and inspect its output in the unified console viewer.
- **Enable / Disable Toggle:** Pause or re-enable individual tasks without modifying application code.
- **Full Localization:** All labels, headers, and statuses are translated in English and Russian (`en` / `ru`).

## Add tasks

Open `app/Console/Kernel.php` (or `routes/console.php` on Laravel 11+) and register scheduled tasks:

```php
class Kernel extends ConsoleKernel
{
    protected function schedule(Schedule $schedule)
    {
        $schedule->command('inspire')->everyTenMinutes();

        $schedule->command('route:list')->dailyAt('02:00');
    }
}
```

## Debugging

If console shows errors like `sh: : command not found`, set `PHP_BINARY` in your `.env`:

```bash
PHP_BINARY=/path/to/your/php/binary
```

## Publishing Resources

Publish extension resources safely for customization (also available via the **Publish** button in **Admin → Marketplace**):

```bash
php artisan admin:publish scheduling
php artisan vendor:publish --tag=lavero-admin-scheduling-views
php artisan vendor:publish --tag=lavero-admin-scheduling-lang
```
