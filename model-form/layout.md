# Form layout

## Fieldset

> **Preview:** *Layout fieldset*

groups fields into a fieldset

```php
$form->fieldset('Basic info', function ($form) {

    $form->text('title', __('Title'));
    $form->textarea('intro', __('Intro'));

})->fieldset('Seo', function ($form) {
    ...
})->fieldset('Images', function ($form) {
    ...
});
```

## Tab

> **Preview:** *Layout tabs*

Groups fields into a tab

```php
$form->tab('Basic info', function ($form) {

    $form->text('Step', __('Step'));
    $form->textarea('intro', __('Intro'));
    $form->date('date', __('Date'));

})->tab('Seo', function ($form) {

    $form->text('meta_title', __('Meta Title'));
    $form->textarea('meta_description', __('Meta Description'));

})->tab('Images', function ($form) {
    ...
});
```

## Column

> **Preview:** *Layout column*

Similar to the left and right column layouts shown above, you can refer to the following code to achieve

```php
$form = new Form(new Document);

// The first column occupies 1/2 of the page width
$form->column(1/2, function ($form) {

                // Add a form item to this column
                
                $form->text('title', __('Title'))->rules('min:10');
                
                $form->textarea('desc', __('Desc'))->required();
                
                $form->select('uploader_id', __('Uploader'))
                                ->options(User::all()->pluck('name', 'id'))
                                ->rules('required');
                ;

                $form->file('path', __('Path'))->required();
});

// The second column occupies 1/2 of the page width to the right
$form->column(1/2, function ($form) {
                $form->number('view_count', __('View count'))->default(0);
                
                $form->number('download_count', __('Download count'))->default(0);
                
                $form->number('rate', __('Rate'))->default(0);
                
                $form->radio('privilege', __('Privilege'))
                                ->options(Document::$privileges)
                                ->stacked()
                                ->default(1);

                $form->datetimeRange('created_at', 'updated_at');
});

return $form;
```

> The layout of the form is displayed using the grid layout system of bootstrap. The width ratio of the columns can be set to `1/2`, `1/3`, `1/4`, `1/6`.

## Screen Panels (`topPanel` / `bottomPanel`)

Attach edge-to-edge contextual toolbars, banners, or status bars to the top or bottom of a `Form`, `Widgets\Form`, `Grid`, or `Show` card without fighting inner form padding or negative margins.

On `Form` and `Widgets\Form`, panels render **inside** the `<form>` element so hidden inputs inside a panel are submitted with the form automatically.

```php
// Simple HTML or View / Renderable / Htmlable panel
$form->topPanel('<i class="icon-info-circle me-1"></i> Changes require moderation.', [
    'variant' => 'warning',
]);

// Lazy Closure (receives the Form / Grid / Show / Widgets\Form instance)
$form->topPanel(function ($form) {
    return view('admin.partials.article-toolbar', [
        'model' => $form->model(),
    ]);
}, [
    'key'      => 'article-toolbar',
    'variant'  => 'flush',
    'priority' => 10,
]);

// Bottom panel right above the form footer
$form->bottomPanel('Last synced 5 minutes ago.', [
    'variant' => 'muted',
]);
```

The same API is available on `Grid`, `Show` (and `$show->panel()`), and `Widgets\Form`:

```php
$grid->topPanel('<span class="small">Showing active warehouse stock.</span>', [
    'variant' => 'info',
]);

$show->panel()->topPanel('Read-only audit snapshot.', [
    'variant' => 'muted',
]);

$widgetForm->topPanel('Fill in API credentials below.', [
    'variant' => 'white',
]);
```

### Options

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `variant` | `string` | `'default'` | Visual style: `default`, `white`, `plain`, `muted`, `info`, `success`, `warning`, `danger`, `flush` (zero padding and transparent background for custom toolbars). |
| `key` | `string\|null` | `null` | Unique identifier within the slot. Re-registering with the same `key` replaces the previous panel. |
| `priority` | `int` | `100` | Sort order (lower values render first; equal priorities keep insertion order). |
| `class` | `string` | `''` | Extra CSS classes added to `.lavero-screen-panel`. |
| `attributes` | `array` | `[]` | Extra HTML attributes added to `.lavero-screen-panel`. |

### Managing Panels

```php
// Check if panels are registered
$form->hasTopPanels();
$form->hasBottomPanels();

// Remove a keyed panel from both slots, or a specific slot ('top' / 'bottom')
$form->removePanel('article-toolbar');
$form->removePanel('article-toolbar', 'top');
```
