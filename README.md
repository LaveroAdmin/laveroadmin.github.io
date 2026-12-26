# LaveroAdmin Documentation

> **LaveroAdmin** is a modern, high-performance administrative interface builder for Laravel that helps you build full-featured, responsive CRUD backends with just a few lines of code.

---

### Requirements

* **PHP:** `>= 8.0`
* **Laravel:** `^7.0 | ^8.0 | ^9.0 | ^10.0 | ^11.0 | ^12.0 | ^13.0`

---

### Key Highlights

* **Pure Vanilla JavaScript & Bootstrap 5:** Built completely without jQuery for modern browser standards and high performance.
* **Full CRUD & Unified Screen Panels:** Intuitive `Model-Grid`, `Model-Form`, and `Model-Show` APIs with edge-to-edge `topPanel()` / `bottomPanel()` slots.
* **Security Hardened by Default:** HMAC-signed `_handle_*` endpoints, local SVG Two-Factor Authentication (2FA TOTP), `POST`-only CSRF-protected logout, SVG sanitization, `SensitiveDataRedactor`, and CSV formula-injection protection.
* **Laravel Octane & Modern DX:** Per-request state reset (`Admin::resetState()`), Command Palette (`Ctrl+K`), PJAX navigation without `eval()`, and PhpSpreadsheet data export.
* **Rich Extension Ecosystem:** 22 official extensions — Media Manager, Log Viewer, Backup, Queue Manager, Activity Log, Translations, WAFU Firewall, Scheduling, SEO & Redirects, Site Menus, Forms & Leads, Notifications, Cache Manager, TipTap, and more.

---

## Quick Navigation

| Section | Description |
| :--- | :--- |
| **[Installation](getting-started/installation.md)** | Step-by-step installation via Composer and Artisan setup |
| **[Quick Start](getting-started/quick-start.md)** | Create your first admin controller, route, and menu item |
| **[Configuration](getting-started/configuration.md)** | Guide to `config/admin.php` and custom settings |
| **[Model Grid](model-grid/)** | Tables, column formatters, inline editing, and filters |
| **[Model Form](model-form/)** | 50+ built-in form fields, validation, and file uploads |
| **[Model Show](model-show/)** | Detail view pages and relations display |
| **[Extensions](extensions/)** | Built-in extensions directory and extension development guide |
| **[Commands](commands.md)** | Artisan console commands reference |

---

## Quick Installation

Require the package via Composer:

```bash
composer require laveroadmin/laveroadmin
```

Publish assets and configuration:

```bash
php artisan vendor:publish --provider="LaveroAdmin\Admin\AdminServiceProvider"
```

Run the installer:

```bash
php artisan admin:install
```

Open `http://your-host/admin/` in your browser and log in with default credentials `admin` / `admin`.

---

## Architecture & Conventions

* **Configuration:** `config/admin.php`
* **Admin Routes:** `app/Admin/routes.php`
* **Admin Controllers:** `app/Admin/Controllers/`
* **Bootstrapper:** `app/Admin/bootstrap.php`

---

## Credits & Thanks

LaveroAdmin is built on the foundation of [laravel-admin](https://github.com/z-song/laravel-admin) and [open-admin](https://github.com/open-admin-org/open-admin).

* Special thanks to **[open-admin](https://github.com/open-admin-org/open-admin)** (`open-admin-org` and contributors) for open-admin development and modernization.
* Special thanks to **[z-song](https://github.com/z-song)** and contributors for the original development of **[laravel-admin](https://github.com/z-song/laravel-admin)**.
