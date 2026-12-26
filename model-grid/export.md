# Data export

## CSV Export

`model-grid` has built-in export to CSV files powered by the grid exporter. By default, the data displayed in the list is exported with currently active filters and sorting applied.

```php
$grid->export(function ($export) {

    // Filename for export, the default is `table name.csv`
    $export->filename('Filename.csv');

    // Exclude columns from the export
    $export->except(['column1', 'column2']);

    // Specify which columns should be exported
    $export->only(['column3', 'column4']);

    // Export raw database values instead of display-modified values
    $export->originalValue(['column1', 'column2']);

    // Customize the export content of specific columns
    $export->column('column_5', function ($value, $original) {
        return $value;
    });
});
```

You can disable export on a grid with:

```php
$grid->disableExport();
```

### CSV Formula-Injection Protection

LaveroAdmin automatically neutralizes spreadsheet formula injection in exported CSV cells by escaping leading formula-triggering characters (`=`, `+`, `-`, `@`, `\t`, `\r`) so exported spreadsheets cannot execute unintended formulas when opened in Excel or LibreOffice.

## Excel Export

You can export to Excel (`.xlsx`) using `phpoffice/phpspreadsheet` or `maatwebsite/excel`.

```bash
composer require maatwebsite/excel
```

Create an export class:

```php
<?php

namespace App\Admin\Extensions;

use LaveroAdmin\Admin\Grid\Exporters\ExcelExporter;

class PageExporter extends ExcelExporter
{
    protected $fileName = 'Article list.xlsx';

    protected $columns = [
        'id'    => 'ID',
        'title' => 'Title',
        'body'  => 'Body',
    ];
}
```

Then attach this export class to the Grid:

```php
use App\Admin\Extensions\PageExporter;

$grid->exporter(new PageExporter());
```
