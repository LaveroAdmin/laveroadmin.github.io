# Quick create

After enabling this feature in the grid, a form is added to the table header to create records inline without navigating to the create page.

> **UI Preview:** An inline single-row input form embedded directly into the table header for rapid data entry.

```php
$grid->quickCreate(function (Grid\Tools\QuickCreate $create) {
    $create->text('name', 'Name');
    $create->email('email', 'Email');
});
```

The form supports all fields available to the form class. Please refer to [Built-in form fields](../model-form/fields.md).
