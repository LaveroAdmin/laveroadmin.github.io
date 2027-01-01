# Notifications (Telegram / Webhook / Email)

Unified notification channels and delivery logs for LaveroAdmin alerts (WAFU blocks, exceptions, backups, and custom events).

## Requirements

- PHP `>= 8.1`
- `laveroadmin/laveroadmin`: `^1.0`

## Installation

```bash
composer require laveroadmin/notifications
php artisan migrate
php artisan admin:import notifications
```

## Features

- **Multiple Channels:** Configure Telegram Bot API, Webhook, and Email channels directly in the admin panel.
- **Test Delivery:** Send test notifications from the UI to verify credentials.
- **Delivery History Log:** Inspect sent and failed notifications in the `notification_logs` table.
- **Webhook SSRF Protection:** Outgoing webhooks block private and loopback IP targets by default.
- **Full Localization:** English and Russian (`en` / `ru`).

## Configuration

To allow webhooks targeting private/internal networks, opt in explicitly in `config/admin.php`:

```php
'extensions' => [
    'notifications' => [
        'allow_private_webhooks' => false,
    ],
],
```

## Usage

```php
use LaveroAdmin\Admin\Notifications\NotificationService;

NotificationService::dispatch(
    'wafu.block',
    'Blocked IP',
    'IP 1.2.3.4 was blocked by WAFU'
);
```

## Publishing Resources

Publish extension resources safely for customization (also available via the **Publish** button in **Admin → Marketplace**):

```bash
php artisan admin:publish notifications
php artisan vendor:publish --tag=lavero-admin-notifications-lang
php artisan vendor:publish --tag=lavero-admin-notifications-migrations
```
