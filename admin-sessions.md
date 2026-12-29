# Active Sessions

LaveroAdmin includes built-in, driver-independent active session tracking and instant revocation under **Account Settings → Sessions** (`/admin/auth/setting?tab=sessions`). It works with every Laravel session driver (`file`, `database`, `redis`, `cookie`, etc.).

## Installation

Publish the updated migrations and run them:

```bash
php artisan vendor:publish --tag=lavero-admin-migrations
php artisan migrate
```

## Configuration

Configure session tracking in `config/admin.php`:

```php
'auth' => [
    // ...
    'sessions' => [
        'enabled'       => env('ADMIN_SESSIONS_ENABLED', true),
        'lifetime_days' => 30,
    ],
],

'database' => [
    // ...
    'sessions_table' => 'admin_sessions',
    'sessions_model' => LaveroAdmin\Admin\Auth\Database\AdminSession::class,
],
```

| Option | Default | Description |
| --- | --- | --- |
| `enabled` | `true` | Enable or disable tracking, viewing, and revocation of admin sessions. |
| `lifetime_days` | `30` | Active window (in days) for displaying sessions and pruning expired/revoked rows. |

## How It Works

- **Recorded on sign-in:** `AdminSessionTracker::recordLogin()` stores `user_id`, `session_id`, `ip_address`, `user_agent`, `auth_method` (`password`, `2fa`, `passkey`, or `session`), and timestamps in `admin_sessions`.
- **Throttled touch:** `Authenticate` middleware verifies that the current session has not been revoked and refreshes `last_activity_at` at most once every 60 seconds (or immediately when the IP address changes).
- **Instant revocation:** Revoking a session sets `revoked_at` (and also deletes the row from Laravel's `sessions` table when `session.driver` is `database`). On the revoked device's very next request, `Authenticate` logs it out, invalidates its session, and returns `401` (JSON) or redirects to `/admin/auth/login`.
- **Revoke all others:** Marks all non-current active sessions as revoked and rotates `remember_token` so old "Remember me" cookies cannot re-authenticate revoked devices (while preserving the current browser's recaller cookie if present).
- **Logout cleanup:** Explicit logout deletes the current row from `admin_sessions`.
- **Octane-safe:** `AdminSessionTracker::resetState()` clears memoized table-existence checks between requests.

## Account Settings UI

Under **Account Settings → Sessions**:

- Inspect browser, OS, device category icon, raw User-Agent tooltip, sign-in method badge (`Password`, `2FA`, `Passkey`, `Session`), IP address, last activity time, and initial sign-in time.
- The active browser session is highlighted with a **Current** badge and cannot be accidentally revoked from the table.
- Revoke any individual device or click **Revoke all other sessions** to sign out everywhere else.

## Routes

| Method | URI | Name | Auth |
| --- | --- | --- | --- |
| `DELETE` | `auth/sessions` | `admin.sessions.destroy-others` | Authenticated |
| `DELETE` | `auth/sessions/{id}` | `admin.sessions.destroy` | Authenticated |
