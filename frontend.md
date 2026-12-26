# CSS / JavaScript

LaveroAdmin uses **Bootstrap 5** and **pure Vanilla JavaScript** with zero jQuery dependency.

## Setting up the website favicon

Add the following code in `app/Admin/bootstrap.php` to set the website's favicon:

```php
use LaveroAdmin\Admin\Admin;

Admin::favicon('/your/favicon/path');
```

## Introducing CSS and JavaScript files

If you need to import CSS or JavaScript files, add them in `app/Admin/bootstrap.php`:

```php
Admin::css('/your/css/path/style.css');
Admin::js('/your/javascript/path/js.js');
```

The path is relative to the `public` directory, and external URLs are also supported:

```php
Admin::js('https://cdn.jsdelivr.net/npm/chart.js@4/dist/chart.umd.min.js');
```

## Insert JS Script Code

Use `Admin::script()` to inject inline JS code for the current request:

```php
use LaveroAdmin\Admin\Admin;

Admin::script('console.log("hello world");');
```

## Insert CSS Style

Use `Admin::style()` to inject inline CSS for the current request:

```php
use LaveroAdmin\Admin\Admin;

Admin::style('.form-control { margin-top: 10px; }');
```

## Insert HTML Code

Use `Admin::html()` to inject extra HTML markup (e.g. templates or hidden containers) into the current page:

```php
use LaveroAdmin\Admin\Admin;

Admin::html('<template id="row-tpl">...</template>');
```

## PJAX Navigation & Scripts in Views

LaveroAdmin loads pages via PJAX without `eval()`:

- Inline and external `<script>` tags inside AJAX-loaded views are executed **sequentially** via DOM script injection (no `eval()`).
- Links opened with modifier keys (`Ctrl`/`Cmd`/`Shift` or middle-click), external origins, and `download` links bypass PJAX automatically.
- PJAX dispatches `pjax:end` and `pjax:complete` events after new content and scripts are initialized.
- Guard widget initialization with `data-*-initialized` attributes and bind `document`-level event listeners only once.
- Before replacing the page container, `admin.collectGarbage()` automatically disposes Bootstrap Tooltips, Popovers, and registered page-level cleanup callbacks.

```javascript
function initMyWidget() {
    document.querySelectorAll('.my-widget:not([data-my-widget-initialized])').forEach(function (el) {
        el.setAttribute('data-my-widget-initialized', '1');
        // Initialize widget on el
    });
}

document.addEventListener('DOMContentLoaded', initMyWidget);
document.addEventListener('pjax:complete', initMyWidget);
```

### AJAX Helper (`admin.ajax`)

Use `admin.ajax.get(url, params, options)` for query-parameter GET requests (`params` are serialized cleanly into query strings) and `options.headers` are deep-merged with default CSRF/PJAX headers:

```javascript
admin.ajax.get('/admin/api/stats', { range: '7d' }).then(function (data) {
    console.log(data);
});
```

## Minify CSS and JavaScript

This feature compresses local CSS and JS assets to speed up page loads. It relies on [matthiasmullie/minify](https://github.com/matthiasmullie/minify):

```bash
composer require matthiasmullie/minify --dev
```

### Compression

Run `php artisan admin:minify` in the project root directory:

```bash
php artisan admin:minify
```

```text
JS and CSS are successfully minified:
        vendor/lavero-admin/lavero-admin.min.js
        vendor/lavero-admin/lavero-admin.min.css

Manifest successfully generated:
        vendor/lavero-admin/minify-manifest.json
```

### Cleaning up

Run `php artisan admin:minify --clear` to remove generated minified bundles:

```bash
php artisan admin:minify --clear
```

### Configuration

Exclude specific files from minification in `config/admin.php`:

```php
'minify_assets' => [
    // Assets will not be minified.
    'excepts' => [
        'vendor/lavero-admin/fields/number-input.js',
    ],
],
```
