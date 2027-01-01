# Translations & Multilingual Content (`laveroadmin/translations`)

Unified localization extension for LaveroAdmin combining:

1. **Language Files Manager** — side-by-side editor for PHP (`lang/{locale}/*.php`) and JSON (`lang/{locale}.json`) interface localization files.
2. **Multilingual Eloquent Content** — dedicated `{model}_translations` tables, Artisan migration generators, a single unified Form Builder language switcher, JOIN-free Grid sorting/filtering/search, explicit fallback resolution, Content Locales admin UI, and SEO integration.

---

## Requirements

- PHP `>= 8.0`
- `laveroadmin/laveroadmin`: `^1.0`
- Write permissions to `lang/` (for editing language files)

---

## Installation

```bash
composer require laveroadmin/translations
php artisan vendor:publish --tag=lavero-admin-translations-config
php artisan migrate
php artisan admin:import translations
```

This registers the **Translations** menu group with:
- **Language Files:** `/admin/translations`
- **Content Locales:** `/admin/translations/locales`

---

## Part 1: Language Files Manager

- **Side-by-Side Comparison**: Edit target translations alongside original source text in a structured two-column layout.
- **PHP & JSON Support**: Edits both nested PHP arrays (`lang/{locale}/*.php`) with atomic file writes and root JSON files (`lang/{locale}.json`).
- **Completeness Metrics**: Live progress indicator showing total, translated, and missing keys.
- **Untranslated Filter & Search**: Filter missing keys or search across keys and text.
- **Add Keys On-the-Fly**: Create new keys directly from the admin UI.
- **JSON Export / Import**: Export or import translation groups as JSON files.

---

## Part 2: Multilingual Eloquent Content

### Configuration (`config/translatable.php`)

Content locales are completely independent from `app.locale` and `app.fallback_locale`:

```php
return [
    'default_locale'  => 'ru',
    'fallback_locale' => 'ru',

    'locales' => [
        'ru' => ['name' => 'Russian', 'native_name' => 'Русский', 'flag' => 'ru', 'enabled' => true],
        'en' => ['name' => 'English', 'native_name' => 'English', 'flag' => 'gb', 'enabled' => true],
        'de' => ['name' => 'German',  'native_name' => 'Deutsch', 'flag' => 'de', 'enabled' => true],
    ],

    'fallback' => [
        'enabled'          => true,
        'empty_as_missing' => false,
    ],

    'database_locales'       => true,
    'database_locales_table' => 'translatable_locales',
];
```

### Model Setup & Migrations

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use LaveroAdmin\Admin\Translations\Contracts\TranslatableContract;
use LaveroAdmin\Admin\Translations\Seo\HasTranslatableSeo;
use LaveroAdmin\Admin\Translations\Traits\Translatable;

class Article extends Model implements TranslatableContract
{
    use Translatable;
    use HasTranslatableSeo;

    public array $translatedAttributes = [
        'title',
        'description',
        'content',
        'slug',
        'meta_title',
        'meta_description',
    ];
}
```

Generate and run migrations:

```bash
php artisan translatable:make-migration Article
# or for all registered/discovered models:
php artisan translatable:make-migrations

php artisan migrate
```

### Form Builder

```php
// Grouped API
$form->translatable(function (Form $form) {
    $form->text('title', 'Title')->rules('required');
    $form->textarea('description', 'Description');
    $form->ckeditor('content', 'Content');
    $form->text('slug', 'Slug');
});

// Or fluent per-field API
$form->text('title', 'Title')->translatable()->rules('required');

// Shared field stays fixed regardless of active language
$form->select('status', 'Status')->options([
    'draft'     => 'Draft',
    'published' => 'Published',
]);
```

Features:
- Single compact language switcher at the top of the form (no per-language tabs).
- Live green/yellow/gray completion indicators based on required field values.
- Copy from another language without auto-saving.
- Pure Vanilla JS adapters for `Text`, `Textarea`, `CKEditor 5`, `TipTap`, `Select`, `Switch`, `Checkbox`, and `Radio`.
- Atomic persistence inside a single `DB::transaction()`.

### Grid

```php
$grid->localeSwitcher();
$grid->column('title', 'Title')->translatable(['show_fallback_badge' => true])->sortable()->filter('like');
$grid->translationStatus('Languages', ['title', 'slug']);
$grid->quickSearch('title', 'slug');

$grid->filter(function (Grid\Filter $filter) {
    $filter->translatableLike('title', 'Title');
    $filter->translatableEqual('slug', 'Slug');
});
```

Translations are automatically eager-loaded to prevent N+1 queries, and sorting uses correlated scalar subqueries to avoid JOIN duplicates and keep pagination exact.

---

## Routes & Commands

| Type | Name / Path | Description |
| :--- | :--- | :--- |
| Route | `/admin/translations` | Side-by-side PHP & JSON language files editor |
| Route | `/admin/translations/locales` | Manage content locales in database (cached via `Cache::rememberForever`) |
| Command | `php artisan translatable:make-migrations` | Generate migrations for all discovered translatable models |
| Command | `php artisan translatable:make-migration {model}` | Generate a migration for a single translatable model |

---

## SEO Integration

- `Article::findBySlug($slug, $locale, $withFallback = true)`
- `new UniqueTranslation(Article::class, 'slug', $locale)`
- `$article->getLocalizedSeoData($locale)`
- `$article->getAlternateUrls($urlResolver)`
- `SeoIntegration::applyToManager($article, $locale, $urlResolver)` (soft integration with `laveroadmin/seo`)

---

## Cookie Consent Integration

When running on LaveroAdmin `>= 1.13.0`, the built-in [Cookie Consent](../cookie-consent.md) manager automatically detects `laveroadmin/translations` and adds a content language switcher for translating banner texts, buttons, privacy policy URL, built-in categories, and custom categories across all enabled content locales.

## Publishing Resources

Publish extension resources safely for customization (also available via the **Publish** button in **Admin → Marketplace**):

```bash
php artisan admin:publish translations
php artisan vendor:publish --tag=lavero-admin-translations-config
php artisan vendor:publish --tag=lavero-admin-translations-views
php artisan vendor:publish --tag=lavero-admin-translations-lang
php artisan vendor:publish --tag=lavero-admin-translations-assets
php artisan vendor:publish --tag=lavero-admin-translations-migrations
```
