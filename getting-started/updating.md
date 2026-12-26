# Version Update

## View current version

```bash
composer show laveroadmin/laveroadmin
```

## Update to the latest version

```bash
composer require laveroadmin/laveroadmin
```

## Update to development version

```bash
composer require laveroadmin/laveroadmin:dev-main
```

## Update to a specific version

```bash
composer require laveroadmin/laveroadmin:^1.2
```

## Upgrading to v1.2.0

If you published `config/admin.php` or customized authentication/views on an earlier version, review these changes:

1. **Logout uses `POST /admin/auth/logout`:** Replace any custom `GET` logout links with a CSRF-protected `POST` form.
2. **Add `'auth/2fa'` to `auth.excepts`:** Ensure your published `config/admin.php` includes `'auth/2fa'` under `auth.excepts` so users completing 2FA verification are not redirected back to login.
3. **Optional upload & log redaction keys:** You can optionally add `upload.denied_extensions` (defaults to `null` to use core deny list) and `operation_log.secret_fields` to your published `config/admin.php`.
4. **Blade double encoding:** Global `Blade::withoutDoubleEncoding()` has been removed. In custom Blade views, place HTML entities such as `&nbsp;` outside `{{ ... }}` or use UTF-8 non-breaking spaces (`"\u{00A0}"`).
5. **Republish assets & clear caches** (see below).

## Post-Update Commands

Since the front-end resources of each version may be modified, run the following commands after updating:

```bash
# Force publish release assets files
php artisan vendor:publish --tag=lavero-admin-assets --force

# Force publish release lang files
php artisan vendor:publish --tag=lavero-admin-lang --force

# Clean up the view cache
php artisan view:clear
```

Finally, clear your browser cache (or hard-reload with `Ctrl+Shift+R`).
