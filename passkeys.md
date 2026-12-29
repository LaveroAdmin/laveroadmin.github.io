# Passkeys (WebAuthn / FIDO2)

LaveroAdmin includes native passwordless **Passkey (WebAuthn / FIDO2)** sign-in and management with **zero external Composer dependencies**. It uses pure PHP and the built-in `openssl` extension to verify `ES256` (ECDSA P-256) and `RS256` (RSA) credentials, supporting Touch ID, Face ID, Windows Hello, Android Biometrics, iCloud Keychain, Google Password Manager, 1Password, and hardware security keys such as YubiKey.

## Requirements

- **HTTPS (or `localhost`):** Browsers expose `navigator.credentials` only in secure contexts (`https://` or `http://localhost`, `http://127.0.0.1`, `http://[::1]`).
- **PHP `ext-openssl`:** Enabled by default in standard PHP installations.
- **Database Migration:** Run migrations to create the `admin_passkeys` table.

## Installation

Publish the updated migrations and run them:

```bash
php artisan vendor:publish --tag=lavero-admin-migrations
php artisan migrate
```

If you have already published `config/admin.php`, the public passkey login endpoints (`auth/passkeys/login/options` and `auth/passkeys/login/verify`) are automatically excluded from authentication by the `Authenticate` and `Permission` middleware when passkeys are enabled. You can optionally add the `auth.passkeys` and `database.passkeys_*` keys from the package config to customize behavior.

## Configuration

Configure passkeys in `config/admin.php`:

```php
'auth' => [
    // ...
    'excepts' => [
        'auth/login',
        'auth/logout',
        'auth/2fa',
        'auth/passkeys/login/options',
        'auth/passkeys/login/verify',
    ],

    'passkeys' => [
        'enabled'           => env('ADMIN_PASSKEYS_ENABLED', true),
        'rp_id'             => env('ADMIN_PASSKEYS_RP_ID', null),
        'rp_name'           => env('ADMIN_PASSKEYS_RP_NAME', null),
        'origins'           => [],
        'timeout'           => 60000,
        'user_verification' => 'preferred', // required | preferred | discouraged
        'bypass_two_factor' => true,
    ],
],

'database' => [
    // ...
    'passkeys_table' => 'admin_passkeys',
    'passkeys_model' => LaveroAdmin\Admin\Auth\Database\Passkey::class,
],
```

| Option | Default | Description |
| --- | --- | --- |
| `enabled` | `true` | Enable or disable passkey sign-in and registration globally. |
| `rp_id` | `null` | Relying Party ID (domain). Defaults to the current request host. |
| `rp_name` | `null` | Human-readable name shown in browser prompts. Defaults to `admin.name`. |
| `origins` | `[]` | Additional allowed origins (e.g. when running behind a reverse proxy or multi-domain setup). |
| `timeout` | `60000` | Prompt timeout in milliseconds. |
| `user_verification` | `'preferred'` | WebAuthn user verification requirement (`required`, `preferred`, or `discouraged`). |
| `bypass_two_factor` | `true` | Skip the TOTP 2FA challenge when signing in with a user-verified (`UV`) passkey. |

## Signing In & Two-Factor Authentication

1. Open the admin login page (`/admin/auth/login`).
2. When the browser supports WebAuthn over HTTPS (or `localhost`) and the `admin_passkeys` table exists, a dedicated **Sign in with a Passkey** button appears below the password form.
3. Click the button and approve the prompt using biometrics, PIN, password manager, or hardware key. The **Remember me** checkbox is honored.
4. **2FA Interaction:** By default, a verified passkey assertion with `UV=true` satisfies multi-factor authentication and bypasses the TOTP 2FA screen. If `bypass_two_factor` is set to `false` or the authenticator did not perform user verification (`UV=false`), users with 2FA enabled are still redirected to `/admin/auth/2fa`.

## Managing Passkeys

Authenticated administrators manage their passkeys under **Account Settings → Security** (`/admin/auth/setting?tab=security`):

- **Register:** Enter a device label (e.g., `MacBook Touch ID`, `iPhone`, `YubiKey`) and click **Add Passkey**.
- **Inspect:** View the COSE algorithm (`ES256` / `RS256`), synced status badge, creation date, and last-used timestamp/IP.
- **Rename / Delete:** Update device labels or revoke compromised devices immediately.

If the site is opened over plain HTTP (non-localhost), the UI displays an HTTPS requirement notice and disables registration.

## Security Details

- **Single-use challenges:** 32-byte cryptographically random challenges are stored in session with a 5-minute TTL and pulled on verification.
- **Origin & RP ID binding:** Both `clientDataJSON.origin` and `authenticatorData.rpIdHash` are verified against normalized allowed origins and the RP ID.
- **Signature counter replay check:** Hardware authenticators with non-zero counters are protected against counter regressions; `0 → 0` is permitted for synced passkeys per the WebAuthn specification.
- **No user enumeration:** Discoverable credentials omit `allowCredentials` on login.
- **Rate limiting:** Login verification attempts are throttled using `admin.auth.throttle_attempts` and `admin.auth.throttle_timeout`.
- **Safe indexing:** `credential_id_hash` stores a unique SHA-256 hash so long credential IDs stay within MySQL `utf8mb4` index byte limits.

## Routes

| Method | URI | Name | Auth |
| --- | --- | --- | --- |
| `POST` | `auth/passkeys/login/options` | `admin.passkeys.login.options` | Public |
| `POST` | `auth/passkeys/login/verify` | `admin.passkeys.login.verify` | Public |
| `POST` | `auth/passkeys/register/options` | `admin.passkeys.register.options` | Authenticated |
| `POST` | `auth/passkeys/register/verify` | `admin.passkeys.register.verify` | Authenticated |
| `PUT` | `auth/passkeys/{id}` | `admin.passkeys.rename` | Authenticated |
| `DELETE` | `auth/passkeys/{id}` | `admin.passkeys.destroy` | Authenticated |
