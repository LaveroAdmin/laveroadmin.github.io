# Mail Log

Log and preview outgoing Laravel emails (`Illuminate\Mail\Events\MessageSent`) with automatic sensitive token redaction and sandboxed HTML previewing.

## Requirements

- PHP `>= 8.1`
- `laveroadmin/laveroadmin`: `^1.0`

## Installation

```bash
composer require laveroadmin/mail-log
php artisan migrate
php artisan admin:import mail-log
```

## Features

- **Automatic Capture:** Listens to `Illuminate\Mail\Events\MessageSent` and records recipient, subject, status, and preview in the `mail_logs` table.
- **Sensitive Token Redaction:** Redacts sensitive tokens and password-reset secrets before storing email previews.
- **Sandboxed HTML Preview:** Renders HTML email bodies inside a restricted `<iframe sandbox="" srcdoc="...">` with `referrerpolicy="no-referrer"` so embedded scripts or external referrers cannot execute in the admin panel.
- **Full Localization:** English and Russian (`en` / `ru`).

## Publishing Resources

Publish extension resources safely for customization (also available via the **Publish** button in **Admin → Marketplace**):

```bash
php artisan admin:publish mail-log
php artisan vendor:publish --tag=lavero-admin-mail-log-lang
php artisan vendor:publish --tag=lavero-admin-mail-log-migrations
```
