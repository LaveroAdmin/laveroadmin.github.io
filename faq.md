# FAQ

### How can I overwrite system templates?

You can publish the admin view templates to your application by running:

```bash
php artisan vendor:publish --tag=lavero-admin-views
```

The template files will be copied to `resources/views/vendor/admin/`, where you can customize and override them as needed.

---

### How do I customize the Lemon & Slate theme colors?

LaveroAdmin ships with the `skin-lemon` theme using CSS custom properties. You can override primary accents, sidebar colors, or surface tones via custom CSS registered in `app/Admin/bootstrap.php`:

```php
// In app/Admin/bootstrap.php
use LaveroAdmin\Admin\Facades\Admin;

Admin::css('/css/custom-theme.css');
```

In `public/css/custom-theme.css`:

```css
:root,
.skin-lemon {
    --primary-color: #10b981;
    --primary-hover: #059669;
    --primary-text: #ffffff;
    --menu-bg: #0f172a;
    --main-bg: #f8fafc;
}
```

---

### How do I set up Two-Factor Authentication (2FA)?

2FA is natively supported in LaveroAdmin using standard Time-based One-Time Passwords (TOTP):
1. Navigate to your user profile settings at `http://your-host/admin/auth/setting`.
2. Under the **Two-Factor Authentication** section, click **Enable 2FA**.
3. Scan the locally generated SVG QR code with any TOTP authenticator app (Google Authenticator, Microsoft Authenticator, 1Password, Authy).
4. Enter the 6-digit confirmation code and save your hashed emergency recovery codes.
5. Disabling 2FA later requires confirming your current password.

Make sure `'auth/2fa'` is present in `config/admin.php` under `auth.excepts`.

---

### How does data export work for large tables?

LaveroAdmin uses `phpoffice/phpspreadsheet` for high-fidelity Excel (`.xlsx`) and CSV exports with automatic formula-injection protection:
- Model-Grid exports automatically apply currently active filters and sorting.
- For massive datasets, customize the export handler or switch to streamed chunking:

```php
$grid->export(function ($export) {
    $export->filename('users-' . date('Y-m-d'));
    $export->except(['password', 'remember_token']);
});
```

---

### How do I create a custom extension?

You can generate a new extension boilerplate with a single command:

```bash
php artisan admin:extend my-vendor/my-extension
```

Check out the full [Extension Development Guide](extensions/development.md) for step-by-step instructions.
