# Custom authentication

If you do not use the `LaveroAdmin` built-in authentication login logic, you can refer to the following way to customize the login authentication logic.

First of all, define a `UserProvider` used to obtain the user identity, such as `app/Providers/CustomUserProvider.php`:

```php
<?php

namespace App\Providers;

use Illuminate\Contracts\Auth\Authenticatable;
use Illuminate\Contracts\Auth\UserProvider;

class CustomUserProvider implements UserProvider
{
    public function retrieveById($identifier)
    {}

    public function retrieveByToken($identifier, $token)
    {}

    public function updateRememberToken(Authenticatable $user, $token)
    {}

    public function retrieveByCredentials(array $credentials)
    {
        // Use $credentials to get the user data, and return an object implementing `Illuminate\Contracts\Auth\Authenticatable`
    }

    public function validateCredentials(Authenticatable $user, array $credentials)
    {
        // Verify the user with the username and password in $credentials, return `true` or `false`
    }
}
```

In `retrieveByCredentials` and `validateCredentials`, `$credentials` is the username and password array submitted from the login page.

The definition of `Illuminate\Contracts\Auth\Authenticatable`:

```php
<?php

namespace Illuminate\Contracts\Auth;

interface Authenticatable
{
    public function getAuthIdentifierName();
    public function getAuthIdentifier();
    public function getAuthPassword();
    public function getRememberToken();
    public function setRememberToken($value);
    public function getRememberTokenName();
}
```

For more details on custom authentication, see Laravel's documentation on [adding custom user providers](https://laravel.com/docs/authentication#adding-custom-user-providers).

After creating your custom user provider, register it with Laravel:

```php
<?php

namespace App\Providers;

use Illuminate\Foundation\Support\Providers\AuthServiceProvider as ServiceProvider;
use Illuminate\Support\Facades\Auth;

class AuthServiceProvider extends ServiceProvider
{
    /**
     * Register any application authentication / authorization services.
     *
     * @return void
     */
    public function boot()
    {
        $this->registerPolicies();

        Auth::provider('custom', function ($app, array $config) {
            return new CustomUserProvider();
        });
    }
}
```

Finally, update the `auth` section in `config/admin.php`:

```php
'auth' => [
    'guards' => [
        'admin' => [
            'driver'   => 'session',
            'provider' => 'admin',
        ],
    ],

    'providers' => [
        'admin' => [
            'driver' => 'custom',
        ],
    ],
],
```

## Logout (`POST /admin/auth/logout`)

As of `v1.2.0`, LaveroAdmin logs out via `POST /admin/auth/logout` with a CSRF-protected form rendered in the header menu. Custom templates should submit a `POST` form with `@csrf` rather than linking to a `GET` logout URL:

```blade
<form action="{{ admin_url('auth/logout') }}" method="POST">
    @csrf
    <button type="submit" class="dropdown-item">
        {{ __('admin.logout') }}
    </button>
</form>
```

## Two-Factor Authentication (2FA TOTP)

LaveroAdmin includes hardened native TOTP Two-Factor Authentication:

- **Local SVG QR Code Generation:** QR codes are rendered locally as inline SVG via `LaveroAdmin\Admin\Auth\TwoFactor\QrCodeSvg` — no external QR API calls are made.
- **Server-Side Setup State:** Pending 2FA secrets are held in the server session until confirmed with a valid 6-digit code.
- **Encrypted Secrets & Hashed Recovery Codes:** `two_factor_secret` is stored encrypted, and emergency recovery codes are stored hashed.
- **Rate Limiting & Replay Guard:** Verification attempts are rate-limited with TTL tracking and TOTP replay protection.
- **Password Confirmation to Disable:** Disabling 2FA requires confirming the administrator's current password.
- **Auth Exclusion:** Ensure `'auth/2fa'` is listed in `config/admin.php` under `auth.excepts` so pending 2FA challenges are not intercepted by the auth middleware.
