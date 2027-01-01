# Forms & Leads

Build public contact/lead forms with honeypot anti-spam protection and manage incoming submissions with statuses and manager notes inside LaveroAdmin.

## Requirements

- PHP `>= 8.1`
- `laveroadmin/laveroadmin`: `^1.0`

## Installation

```bash
composer require laveroadmin/forms
php artisan migrate
php artisan admin:import forms
```

## Features

- **Public Form Builder:** Create and manage forms (`web_forms` table) with custom field schemas.
- **Public Submission Endpoint:** Submit public forms to `POST /forms/{slug}/submit` with built-in honeypot anti-spam protection.
- **Submissions Inbox:** Review submissions (`web_form_submissions` table) with statuses, notes, and IP tracking.
- **Rate Limiting:** The public submission endpoint is throttled automatically via Laravel's `throttle` middleware.
- **Full Localization:** English and Russian (`en` / `ru`).

## Configuration

Customize the rate limit for `POST /forms/{slug}/submit` in `config/admin.php`:

```php
'extensions' => [
    'forms' => [
        'throttle' => '20,1', // 20 requests per minute
    ],
],
```

## Publishing Resources

Publish extension resources safely for customization (also available via the **Publish** button in **Admin → Marketplace**):

```bash
php artisan admin:publish forms
php artisan vendor:publish --tag=lavero-admin-forms-lang
php artisan vendor:publish --tag=lavero-admin-forms-migrations
```
