# TipTap Editor

Modern headless TipTap WYSIWYG editor field for LaveroAdmin `Model-Form` with Media Manager integration.

## Requirements

- PHP `>= 8.1`
- `laveroadmin/laveroadmin`: `^1.0`

## Installation

```bash
composer require laveroadmin/tiptap
php artisan admin:import tiptap
```

## Features

- **Headless TipTap Editor:** Clean rich-text editing experience tailored to LaveroAdmin's Bootstrap 5 UI.
- **Media Manager Integration:** Insert images and media assets directly from `laveroadmin/media-manager` when installed.
- **Full Localization:** English and Russian (`en` / `ru`).

## Usage

```php
$form->tiptap('content', __('Content'))->height(400);
```

## Publishing Resources

Publish extension resources safely for customization (also available via the **Publish** button in **Admin → Marketplace**):

```bash
php artisan admin:publish tiptap
php artisan vendor:publish --tag=lavero-admin-tiptap-views
php artisan vendor:publish --tag=lavero-admin-tiptap-lang
```
