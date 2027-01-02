# Analytics (Yandex & Google)

Full-featured Yandex Metrika and Google Analytics 4 (GA4/GTM) integration for Laravel & LaveroAdmin. Synchronizes metrics over REST APIs without heavy external SDKs, provides combined and side-by-side comparative analytics, automated insights, unified conversion goals, and correlates traffic directly with Eloquent site content.

## Installation

```bash
composer require laveroadmin/analytics
php artisan migrate
php artisan admin:import analytics
```

`AnalyticsServiceProvider` automatically registers `AnalyticsMiddleware` when `admin.extensions.analytics.auto_middleware` is `true` (default).

## Admin Sections

| Menu Item | Route | Description |
| :--- | :--- | :--- |
| **Overview** | `/{admin}/analytics` | Unified top sub-navigation, 6-KPI strip with SVG sparklines & `▲/▼` deltas, smooth gradient SVG chart with metric/comparison toggles, event annotation chips, Site Health score breakdown, New vs Returning donut, channels/devices, searchable & sortable top pages with hover-revealed Webvisor/Click Map/Scroll Map links, and GA4 realtime counter |
| **YM vs GA Compare** | `/{admin}/analytics/compare` | Side-by-side Yandex Metrika vs GA4 matrix, coverage counters, overlay chart, and page-level discrepancy audit (shown only when both providers are enabled) |
| **Content Analytics** | `/{admin}/analytics/content` | Ranked Eloquent content metrics, high-bounce attention list, zero-traffic published items, unmatched URLs, and optional `laveroadmin/seo` status badges |
| **Traffic & Audience** | `/{admin}/analytics/audience` | Unified channels, sources/mediums, UTM campaigns, Yandex search phrases, devices, browsers, OS, countries, and cities |
| **Goals & Conversions** | `/{admin}/analytics/goals` | Unified goal performance report + CRUD mapping (`yandex_goal_id`, `yandex_goal_target`, `ga4_event_name`) and 1-click Yandex goal import |
| **Content Sources** | `/{admin}/analytics/sources` | Smart wizard with recursive Eloquent model discovery, column chips, live URL pattern preview against synced analytics, and automatic re-matching on save |
| **Annotations** | `/{admin}/analytics/annotations` | Manage release, SEO, campaign, content, and incident markers displayed on charts |
| **Settings & Sync** | `/{admin}/analytics/settings` | Guided onboarding (quick-paste auto-fill, Yandex counter finder, OAuth link generator, drag-and-drop GA4 JSON key), live script preview, configurable alert thresholds, DB storage stats, 1-click pruning, and sync audit logs |

## Configuration

Optional configuration in `config/admin.php`:

```php
'extensions' => [
    'analytics' => [
        'enable'          => true,
        'auto_middleware' => true,
    ],
],
```

### Adaptive Single-Provider Mode

When only **Yandex Metrika** or only **Google Analytics 4** is enabled in **Settings & Sync**:
- The **YM vs GA Compare** menu item, sub-navigation tab, and route redirect cleanly to **Overview**.
- Comparison controls (provider mode switcher, combine strategy selector, discrepancy threshold/badges, and single-provider reminder insight) are automatically hidden.
- Tables, CSV exports, goals CRUD/forms, dashboard panels, `Show` fields, and `Grid` tooltips omit columns and fields belonging to the disabled provider.
- Background and manual sync skip disabled providers, and the **Search Phrases** tab is shown only when Yandex Metrika is enabled.
- The **Site Health Score** automatically rebalances to 100 points across Traffic trend (30), Bounce quality (30), Engagement (25), and Conversions (15).

### Combined Aggregation Strategies

- **`smart` (default):** Uses `max(YM, GA)` for volume metrics to avoid double-counting shared visitors and visit-weighted averages for bounce rate and session duration.
- **`average`:** Uses the arithmetic mean across active providers for volume metrics and visit-weighted averages for rates.
- **`sum`:** Sums volume metrics across providers (useful when counters cover distinct segments).
- **`primary_fallback`:** Uses the configured primary provider (`yandex` or `google`) and falls back to the secondary when missing.

### Google Analytics 4 Authentication

Supports two pure-PHP authentication modes without Google gRPC/protobuf SDKs:
1. **Service Account JSON (`RS256` JWT):** Upload or paste the JSON key (encrypted at rest using Laravel `Crypt`). Requires PHP `ext-openssl`.
2. **OAuth2 Refresh Token:** Provide `client_id`, `client_secret`, and `refresh_token`.

## Tracking Injection & JS Bridge

With auto-injection enabled, scripts are inserted automatically on public `200 text/html` responses.

### Automatic LaveroAdmin Cookie Consent Integration

When running on LaveroAdmin `>= 1.3.0`, active Yandex Metrika, GA4, and GTM trackers are automatically registered inside the **Analytics** category of the built-in [Cookie Consent](../cookie-consent.md) manager. With **Respect LaveroAdmin Cookie Consent** enabled (default ON under **Settings & Sync → Scripts & Privacy**), tracking scripts obey the visitor's consent state (waiting for opt-in by default, or running immediately until opt-out when the Analytics category is set to **Enabled by default** in Cookie Consent settings), and GA4 Consent Mode v2 defaults stay synced with saved consent choices.

To place tracking scripts manually (disabling auto-injection in settings):

```blade
<head>
    <meta charset="utf-8">
    @analyticsScripts
</head>
<body>
    @analyticsBody
</body>
```

Fire unified goals/events across both Yandex Metrika and GA4:

```javascript
window.LaveroAnalytics.goal('lead_form', { value: 100 });
window.LaveroAnalytics.event('cta_click', { section: 'pricing' });
window.LaveroAnalytics.ecommerce({ purchase: { products: [] } });
```

Queue server-side events from controllers:

```php
analytics()->reachGoal('purchase', ['value' => 4500]);
analytics()->trackEvent('signup_completed');
```

## Content Correlation & Admin Integration

Register Eloquent content sources in **Analytics -> Content Sources** or in `AppServiceProvider::boot()`:

```php
use LaveroAdmin\Admin\Analytics\Analytics;

Analytics::registerContentSource('posts', [
    'label'              => 'Blog Posts',
    'model_class'        => \App\Models\Post::class,
    'url_pattern'        => '/blog/{slug}',
    'title_column'       => 'title',
    'date_column'        => 'published_at',
    'status_column'      => 'is_published',
    'status_value'       => '1',
    'admin_edit_pattern' => 'posts/{id}/edit',
]);
```

Use `HasAnalyticsColumns` on any `AdminController` to attach Grid views column (batch-preloaded without N+1), Detail summary card with SVG sparkline, and Form `topPanel()` strip:

```php
use LaveroAdmin\Admin\Analytics\Traits\HasAnalyticsColumns;

class PostController extends AdminController
{
    use HasAnalyticsColumns;
}
```

Use `HasAnalytics` on Eloquent models for direct lookups:

```php
use LaveroAdmin\Admin\Analytics\Traits\HasAnalytics;

class Post extends Model
{
    use HasAnalytics;
}

$stats = $post->analyticsStats(30);
```

Render a summary card on the main admin dashboard:

```php
$content->row(\LaveroAdmin\Admin\Analytics\Analytics::dashboardWidget(30));
```

## Console Commands

```bash
php artisan analytics:sync --provider=all --days=30
php artisan analytics:match-content
php artisan analytics:prune --days=400
```

Schedule in `routes/console.php`:

```php
Schedule::command('analytics:sync')->hourly();
Schedule::command('analytics:prune')->daily();
```

## Publishing Resources

Publish extension resources safely for customization (also available via the **Publish** button in **Admin → Marketplace**):

```bash
php artisan admin:publish analytics
php artisan vendor:publish --tag=lavero-admin-analytics-views
php artisan vendor:publish --tag=lavero-admin-analytics-lang
php artisan vendor:publish --tag=lavero-admin-analytics-migrations
```
