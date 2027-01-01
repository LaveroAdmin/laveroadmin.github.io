# Sessions & Login Audit

View active admin sessions, revoke sessions remotely, and inspect login, logout, and failed login history in LaveroAdmin.

## Requirements

- PHP `>= 8.1`
- `laveroadmin/laveroadmin`: `^1.0`

## Installation

```bash
composer require laveroadmin/sessions
php artisan migrate
php artisan admin:import sessions
```

## Features

- **Login Audit History:** Automatically records admin login, logout, and failed login attempts in the `admin_login_logs` table.
- **Active Sessions Viewer:** Inspect active sessions with IP address, User-Agent, and last activity timestamp.
- **Remote Session Revocation:** Terminate active administrator sessions remotely when using `SESSION_DRIVER=database`.
- **Full Localization:** English and Russian (`en` / `ru`).

## Configuration

Set the database session driver in `.env` to enable active session listing and remote revocation:

```ini
SESSION_DRIVER=database
```

## Publishing Resources

Publish extension resources safely for customization (also available via the **Publish** button in **Admin → Marketplace**):

```bash
php artisan admin:publish sessions
php artisan vendor:publish --tag=lavero-admin-sessions-views
php artisan vendor:publish --tag=lavero-admin-sessions-lang
php artisan vendor:publish --tag=lavero-admin-sessions-migrations
```
