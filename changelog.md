# Releases

## v1.2.0

Major security, architecture, frontend/PJAX, accessibility, and extension-ecosystem release.

### Security & Authentication
- **HMAC-Signed Handle Endpoints:** `_handle_form_`, `_handle_action_`, `_handle_selectable_`, and `_handle_renderable_` requests are now HMAC-signed via `HandleSignature` with strict `is_subclass_of()` validation.
- **CSRF-Protected Logout:** Logout uses `POST /admin/auth/logout` via a CSRF-protected form in the header instead of `GET`.
- **Two-Factor Authentication (2FA) Hardening:** Local SVG QR code rendering (`QrCodeSvg`, no external QR API calls), server-session setup state, encrypted `two_factor_secret`, hashed recovery codes, rate limiting with TTL and replay guard, current-password confirmation to disable, and `auth/2fa` added to `auth.excepts`.
- **Upload & SVG Safety:** Added configurable `admin.upload.denied_extensions`, fixed upload validation bypasses and `MultipleFile::destroy()` deletion checks, and added automatic `DOMDocument` SVG sanitization.
- **Recursive Secret Redaction:** Added `SensitiveDataRedactor` and `admin.operation_log.secret_fields` to redact sensitive fields recursively in operation logs and extensions.
- **Grid, Form & Redirect Hardening:** Fixed SQL injection and relation sorting in `Grid\Model::setSort()`, restricted `Form::getRelationInputs()` to declared Eloquent relations, enforced same-origin `_previous_` redirects, and added CSV formula-injection neutralization on exports.
- **Entity & Proxy Fixes:** Preserved ASCII HTML entities inside `Pjax::decodeUtf8HtmlEntities()` using `mb_chr()` and tightened proxy-trust handling in `LogOperation`.

### Core & Architecture
- **Unified Screen Panels:** Added `HasScreenPanels` (`topPanel()` / `bottomPanel()`) across `Form`, `Widgets\Form`, `Grid`, and `Show` for edge-to-edge toolbars, banners, and switchers rendered inside `<form>`.
- **Laravel Octane Ready:** Added automatic per-request state reset (`Admin::resetState()`, `HasAssets::resetAssets()`, `Grid\Column::resetState()`, `Action::resetSelectors()`) hooked into `RequestTerminated` and `terminating()`.
- **Shared Core Utilities:** Added `UsesAdminConnection` trait and `Extension::menuUris()` helper.
- **Performance & Correctness:** Memoized `HasPermissions` lookups to eliminate N+1 queries, scoped `admin.https` enforcement to `Middleware\Bootstrap`, removed global `Blade::withoutDoubleEncoding()`, and excluded `scss/` sources from published assets.

### Frontend, PJAX & Accessibility
- **Zero jQuery:** Removed all remaining jQuery usages — 100% pure Vanilla JavaScript and Bootstrap 5.
- **PJAX Overhaul:** Replaced `eval()` script execution with sequential `<script>` loading, added `pjax:end` / `pjax:complete` events and `admin.collectGarbage()` listener/tooltip/popover cleanup, fixed modifier-click and external-link bypassing, and switched `admin.ajax.get()` to `params` with deep `headers` merging.
- **Bug & DOM XSS Fixes:** Fixed layout overflow clipping on `.sidebar-form .input-group` and `.table-responsive td`, stray markup in `table.blade.php`, JS bugs in form/number/checkbox/expand/fixed-table widgets, and DOM XSS in `belongsto`, `file-upload`, and `icon-picker`.
- **Accessibility & Asset Diet:** Raised `$min-contrast-ratio` to `4.5`, removed `user-scalable=no`, replaced legacy BS3 classes with BS5, and removed ~3.3 MB of dead/legacy assets.

### Extension Ecosystem (22 Official Extensions)
Expanded from 14 to **22 official extensions**, adding:
- **SEO & Redirects (`laveroadmin/seo`)**
- **Site Menus (`laveroadmin/menus`)**
- **Notifications (`laveroadmin/notifications`)**
- **Cache Manager (`laveroadmin/cache-manager`)**
- **Forms & Leads (`laveroadmin/forms`)**
- **Mail Log (`laveroadmin/mail-log`)**
- **Sessions & Audit (`laveroadmin/sessions`)**
- **TipTap Editor (`laveroadmin/tiptap`)**

Existing extensions also received security, compatibility, and UI updates (including `WafuFirewallMiddleware`, `media-manager` upload policies, `marketplace` ZIP upload limits, `log-viewer` 2 MB read cap, and `helpers` Artisan command blocklist).

---

## v1.0.0

Initial release of LaveroAdmin — a modern, beautiful, and flexible administration panel builder for Laravel.

### Core Highlights
- **Laravel Ecosystem:** Full compatibility with Laravel 10, 11, 12, and upcoming Laravel 13.
- **Pure Modern UI:** 100% Bootstrap 5 and vanilla JavaScript — zero jQuery dependency.
- **Security & 2FA:** Native Two-Factor Authentication (2FA) with TOTP QR codes and backup recovery codes.
- **Command Palette:** Global search and keyboard navigation (`Ctrl+K` / `Cmd+K`).
- **Data Export:** High-performance Excel (XLSX) and CSV exports powered by PhpSpreadsheet.
- **Image Processing:** Modern image manipulation using Intervention Image v4.
- **SPA Navigation:** Seamless, flicker-free PJAX/AJAX page transitions with auto-restored scroll states.

### Initial Extension Suite (14 Official Extensions)
1. **Activity Log (`laveroadmin/activity-log`):** Comprehensive audit trail and model attribute diffs powered by Spatie Activitylog.
2. **Backup Manager (`laveroadmin/backup`):** One-click database & file backups management powered by Spatie Backup.
3. **CKEditor 5 (`laveroadmin/ckeditor`):** Rich WYSIWYG editor integration with image upload support for Model-Form.
4. **Config Manager (`laveroadmin/config`):** Database-backed dynamic key-value settings management.
5. **Grid Sortable (`laveroadmin/grid-sortable`):** Drag-and-drop row sorting for Model-Grid with AJAX persistence.
6. **Helpers (`laveroadmin/helpers`):** Web-based scaffolding for models, controllers, migrations, and routes inspection.
7. **Log Viewer (`laveroadmin/log-viewer`):** Interactive Laravel log viewer with severity filtering and search.
8. **Marketplace (`laveroadmin/marketplace`):** Built-in extension store for discovering, installing, updating, and managing extensions.
9. **Media Manager (`laveroadmin/media-manager`):** Storage disk explorer with Table/Grid views, breadcrumbs, and form mediapicker.
10. **Queue Manager (`laveroadmin/queue-manager`):** Real-time queue monitor, failed jobs inspector, retry/delete actions, and batch tracking.
11. **Reporter (`laveroadmin/reporter`):** Automatic exception catching, stack trace inspection, and error reporting dashboard.
12. **Scheduling (`laveroadmin/scheduling`):** Artisan scheduled tasks (cron jobs) monitor, inspector, and manual runner.
13. **Translations (`laveroadmin/translations`):** Dual-column localization manager for PHP language files and JSON translations.
14. **WAFU Firewall (`laveroadmin/wafu`):** Web Application Firewall with SQLi/RCE/Path Traversal detectors, IP blocklists, and live rules inspector.
