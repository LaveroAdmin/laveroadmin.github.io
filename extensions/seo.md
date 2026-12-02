# SEO & Redirects

Complete SEO management suite for Laravel & LaveroAdmin: global and per-URL meta tags (`<title>`, `description`, `canonical`, OpenGraph, Twitter Cards, verification codes, JSON-LD), cached `sitemap.xml` builder, exact/wildcard/regex redirects with CSV import/export, 404 monitor, `robots.txt` analyzer, and a local URL inspector.

## Installation

```bash
composer require laveroadmin/seo
php artisan migrate
php artisan admin:import seo
```

`SeoServiceProvider` automatically registers global `SeoMiddleware` and Laravel `RequestHandled` 404 logging out of the box (so unmatched routes and `abort(404)` are tracked without extra setup). If you want manual registration in `bootstrap/app.php`:

```php
->withMiddleware(function (Middleware $middleware) {
    $middleware->append([
        \LaveroAdmin\Admin\Seo\Middleware\SeoMiddleware::class,
    ]);
})
```

> If you upgraded from `v1.0.x` with `RedirectMiddleware`, run `php artisan migrate` and `php artisan admin:import seo` to upgrade the tables and menu items. `RedirectMiddleware` remains backwards-compatible.

## Admin Sections

| Menu Item | Route | Description |
| :--- | :--- | :--- |
| **Overview** | `/{admin}/seo` | KPI metrics, SEO health checklist, top redirects/404s, and local URL inspector |
| **Meta Settings** | `/{admin}/seo/settings` | Global defaults, title template, OpenGraph/Twitter, verification, JSON-LD Organization, 404 & sitemap options |
| **Page Meta** | `/{admin}/seo/meta` | Per-URL exact & wildcard meta tag rules with live SERP preview and character counters |
| **Redirects** | `/{admin}/seo/redirects` | `301`/`302`/`307`/`308`/`410` rules (`exact`, `wildcard`, `regex`), query preservation, loop protection, CSV export/import |
| **404 Monitor** | `/{admin}/seo/404` | Public 404 tracking with 1-click redirect creation |
| **Sitemap** | `/{admin}/seo/sitemap` | Public `/sitemap.xml` summary, XML preview, cache rebuild, and manual URL manager |
| **robots.txt** | `/{admin}/seo/robots` | Editor for `public/robots.txt` with syntax validation and rule presets |

## Frontend Meta Tags

Place `@seoMeta` in your public layout `<head>`:

```html
<head>
    <meta charset="utf-8">
    @seoMeta
</head>
```

Override tags dynamically from a controller or view:

```php
seo()->setTitle('Catalog')
    ->setDescription('Browse all available categories')
    ->setOg(['image' => '/storage/catalog-cover.jpg']);

// Or automatically from an Eloquent model using HasSeo trait:
seo()->forModel($article);
```

Resolution priority:

1. Runtime values set via `seo()` / `HasSeo`
2. Exact URL rule in **Page Meta** (`seo_meta`)
3. Highest-priority wildcard rule in **Page Meta**
4. Global defaults in **Meta Settings** (`seo_settings`)

> Optionally enable **Auto-inject meta tags before `</head>`** in **Meta Settings** if you use `SeoMiddleware` and do not want to edit existing Blade layouts (tags are never duplicated if `@seoMeta` was already called).

## Dynamic Sitemap Sources

Public routes `/sitemap.xml` and `/sitemap-{page}.xml` (automatically chunked into `<sitemapindex>` above 10,000 URLs) are cached permanently via `Cache::rememberForever`. URLs with active redirects or `noindex` meta rules are excluded automatically.

Register Eloquent models or custom URLs in `AppServiceProvider::boot()`:

```php
use LaveroAdmin\Admin\Seo\Seo;

Seo::registerSitemapSource('pages', function () {
    return \App\Models\Page::query()
        ->where('published', true)
        ->get()
        ->map(fn ($page) => [
            'loc'        => '/' . ltrim($page->slug, '/'),
            'lastmod'    => $page->updated_at?->toAtomString(),
            'changefreq' => 'weekly',
            'priority'   => 0.8,
        ]);
});
```

Or define callables in `config/admin.php`:

```php
'extensions' => [
    'seo' => [
        'sitemap' => [
            'sources' => [
                \App\Services\CustomSitemapProvider::class, // implements static getSitemapEntries(): iterable
            ],
        ],
    ],
],
```
