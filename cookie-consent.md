# Cookie Consent

LaveroAdmin includes a built-in Cookie Consent notification banner, category preference manager, and automatic integration with `laveroadmin/analytics`. It works out of the box with zero jQuery, no Vite/npm build step required on the host frontend, full light/dark/glass themes, and mobile safe-area support.

## Features

- **Ready Out of the Box:** Self-contained HTML, scoped CSS, and pure Vanilla JS banner automatically injected into public `200 text/html` responses
- **Configurable Admin UI:** Manage status, auto-injection, position (`bottom-center`, `bottom-left`, `bottom-right`, `bottom-bar`, `top-bar`), theme (`auto`, `light`, `dark`, `glass`), max width, corner/button radius, shadow, backdrop dimming, custom colors, custom CSS, optional external stylesheet mode (disables all built-in styles), cookie lifetime, privacy policy URL, excluded paths, custom texts, and live interactive preview at `/{admin}/auth/cookie-consent`
- **Granular Categories & Defaults:** Built-in `necessary` (always active), `analytics` (auto-enabled when trackers exist), `advertising` (optional), plus unlimited custom categories. Each optional category can be configured as **Enabled by default** so scripts run immediately until a visitor explicitly opts out.
- **Automatic Analytics Integration:** When `laveroadmin/analytics` is installed with active Yandex Metrika, GA4, or GTM IDs, it automatically registers itself under the `analytics` category and pauses tracking scripts until visitors opt in — showing only clean service names (without counter IDs) on the public site while keeping IDs visible in the admin panel
- **Smart Cleanup & Reload:** Automatically removes matching cookies across host/root domains on opt-out and reloads the page only when a category with active scripts changes state
- **Full Localization:** English and Russian (`en` / `ru`) with optional text overrides from the admin UI and automatic multilingual editing via `laveroadmin/translations`

## Existing Installations

Fresh `php artisan admin:install` runs include the menu item and permission automatically. On existing installations upgraded to LaveroAdmin `>= 1.3.0`:

```bash
php artisan migrate
```

Then add a menu item in **Admin → Menu**:
- **Parent:** `Admin`
- **Title:** `Cookie Consent`
- **Icon:** `icon-cookie`
- **URI:** `auth/cookie-consent`

And include `/auth/cookie-consent` in your `auth.management` permission if needed.

## Configuration

Optional settings in `config/admin.php`:

```php
'cookie_consent' => [
    'enable'          => env('ADMIN_COOKIE_CONSENT', true),
    'auto_middleware' => env('ADMIN_COOKIE_CONSENT_AUTO_MIDDLEWARE', true),
    'cookie_name'     => 'cookie_consent',
    'cookie_days'     => 365,
    'table'           => 'admin_cookie_consent_settings',
],
```

## Automatic Injection vs. Manual Blade Directives

By default, `CookieConsentMiddleware` injects head scripts, body scripts, and the banner automatically on public HTML pages (skipping admin routes, AJAX/PJAX, non-200, and configured `exclude_paths`).

To place parts manually in your layout (manual directives prevent duplicate middleware injection):

```blade
<head>
    @cookieConsentHead
</head>
<body>
    @cookieConsentBody

    <footer>
        @cookieSettingsButton
        {{-- or with custom text: @cookieSettingsButton('Manage cookies') --}}
    </footer>

    @cookieBanner
</body>
```

Any button or link with `id="openCookieSettingsBtn"` or `data-cookie-consent-open` also opens the banner directly on the categories panel.

## External Stylesheet Mode

To avoid outputting inline `<style>` tags and admin-configured styling on public pages, disable **Use built-in banner styles** in **Admin → Cookie Consent → Window Styles**.

When disabled:
- The built-in `<style id="lavero-cookie-consent-styles">` and custom `<style id="lavero-cookie-consent-custom-styles">` blocks are omitted.
- The backdrop element (`#laveroCookieBackdrop`) is not rendered.
- Inline CSS variables (`style="..."`) and theme/position/shadow modifier classes (`lavero-cookie-banner--*`) are omitted — only the base `.lavero-cookie-banner` class, semantic BEM classes, IDs, ARIA attributes, and Vanilla JS logic remain.
- Previously saved style settings in the admin panel are preserved if you re-enable built-in styles later.

You can check the current mode in Blade via `CookieConsent::isStylesEnabled()`:

```blade
@unless(\LaveroAdmin\Admin\Facades\CookieConsent::isStylesEnabled())
    <link rel="stylesheet" href="{{ asset('css/cookie-banner.css') }}">
@endunless
```

Main selectors and state hooks to style in your CSS:

```css
.lavero-cookie-banner { /* base container */ }
.lavero-cookie-banner.is-visible { /* active visible state */ }
.lavero-cookie-banner[hidden],
.lavero-cookie-banner__settings[hidden],
.lavero-cookie-banner__btn[hidden] {
    display: none !important;
}

.lavero-cookie-banner__body { }
.lavero-cookie-banner__text { }
.lavero-cookie-banner__link { }
.lavero-cookie-banner__settings { }
.lavero-cookie-banner__option { }
.lavero-cookie-switch { }
.lavero-cookie-banner__actions { }
.lavero-cookie-banner__buttons { }
.lavero-cookie-banner__btn { }
.lavero-cookie-banner__btn--primary { }
.lavero-cookie-banner__btn--secondary { }
.lavero-cookie-banner__btn--ghost { }
.cookie-settings-trigger { }
```

## Server-Side PHP API

```php
use LaveroAdmin\Admin\Facades\CookieConsent;

$defaults = CookieConsent::defaultStates();
// ['necessary' => true, 'analytics' => bool, 'advertising' => bool, ...]

$state = CookieConsent::parse();
// ['decided' => bool, 'necessary' => true, 'analytics' => bool, 'advertising' => bool, ...]
// Before a visitor saves preferences (`decided === false`), values reflect each active category's default state.

if (CookieConsent::allowsAnalytics()) {
    // Emit custom analytics logic
}

if (CookieConsent::allows('functional')) {
    // Emit custom category logic
}
```

### Registering Custom Categories or Providers

Extensions or host apps can register categories or providers inside `ServiceProvider::boot()`:

```php
use LaveroAdmin\Admin\CookieConsent\CookieConsent;

CookieConsent::registerProvider('analytics', 'my-tracker', [
    'name'               => 'My Tracker',
    'description'        => 'Custom first-party analytics.',
    'active'             => static fn (): bool => true,
    'services'           => static fn (): array => ['My Tracker'],
    'cookie_patterns'    => ['^_mt_'],
    'settings_url'       => static fn (): string => admin_url('my-tracker'),
    'respecting_consent' => true,
]);

CookieConsent::registerCategory('chat', [
    'title'           => ['en' => 'Live Chat', 'ru' => 'Онлайн-чат'], // or plain string
    'description'     => ['en' => 'Loads the support chat widget.', 'ru' => 'Загружает виджет поддержки.'],
    'enabled'         => true,
    'default_enabled' => false,
    'cookie_patterns' => ['^chat_'],
    'head_code'       => '',
    'body_code'       => '',
]);
```

## Client-Side JavaScript API

The banner exposes `window.cookieConsent`, `window.LaveroCookieConsent`, and dispatches `cookie-consent-updated` whenever preferences are saved:

```js
window.addEventListener('cookie-consent-updated', function (event) {
    console.log('Consent updated:', event.detail);
});

// Open preferences panel programmatically
window.LaveroCookieConsent.open(true);
```

## Automatic `laveroadmin/translations` Integration

When [`laveroadmin/translations`](extensions/translations.md) is installed and enabled:
- A unified content language switcher toolbar automatically appears inside **Admin → Cookie Consent**, using the active content locales from `LocaleManager` (database or `config/translatable.php`).
- You can translate the banner message, privacy policy URL, button labels (including **Hide settings** and the footer trigger button), built-in category titles/descriptions, and custom category titles/descriptions per language, complete with completion counters, **Copy from…**, and **Clear** actions.
- On the public site, `CookieConsent` resolves the active locale automatically (`LocaleManager::current()` when explicitly set, otherwise `app()->getLocale()`, falling back to default locale) and passes it through `getCategories(false, $locale)`, `renderBanner($request, $locale)`, and `renderTrigger($label, $attributes, $locale)`.
- Resolution order for every text key: explicit per-locale override → default-locale flat override (only when viewing the default locale, so other languages never inherit the wrong language) → built-in localized file for the requested locale → fallback locale override/file.
- Programmatic categories registered via `CookieConsent::registerCategory()` accept either plain strings or locale-keyed arrays for `title` and `description`.

## Automatic `laveroadmin/analytics` Integration

Starting with `laveroadmin/analytics` `v1.3.0`:
- Active Yandex Metrika, GA4, and GTM counters are automatically registered under the `analytics` cookie category in LaveroAdmin.
- Active tracker badges appear in both **Admin → Cookie Consent** and the visitor banner settings panel.
- Tracking script injection respects `CookieConsent::allowsAnalytics()` automatically when **Respect LaveroAdmin Cookie Consent** is enabled (ON by default in **Analytics → Settings & Sync → Scripts & Privacy**).
- If GA4 Consent Mode v2 is enabled, initial `analytics_storage` / `ad_storage` defaults follow the visitor's saved consent state.

## Note on Laravel `EncryptCookies`

LaveroAdmin reads the raw HTTP `Cookie` header as a fallback if `cookie_consent` is not exempted from encryption, so client-side JSON consent works immediately. Optionally, add the cookie to `EncryptCookies::$except`:

```php
protected $except = [
    'cookie_consent',
];
```
