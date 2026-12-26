# Installation

## Requirements

- PHP `>= 8.0`
- Laravel `^7.0 | ^8.0 | ^9.0 | ^10.0 | ^11.0 | ^12.0 | ^13.0`

First, install Laravel, and make sure that the database connection settings are correct.

```bash
composer require laveroadmin/laveroadmin
```

Then run this command to publish assets and configuration:

```bash
php artisan vendor:publish --provider="LaveroAdmin\Admin\AdminServiceProvider"
```

After running the command you can find the config file in `config/admin.php`, where you can change the install directory, database connection, or table names.

At last run the following command to finish installation:

```bash
php artisan admin:install
```

Open `http://your-host/admin/` in your browser and use username `admin` and password `admin` to log in.

## Generated files

After the installation is complete, the following files are generated in the project directory:

### Configuration file

All configuration lives in the `config/admin.php` file.

### Admin files

After installing, you will find the `app/Admin` directory where most development work takes place:

```text
app/Admin
├── Controllers
│   ├── ExampleController.php
│   └── HomeController.php
├── bootstrap.php
└── routes.php
```

`app/Admin/routes.php` is used to define routes.

`app/Admin/bootstrap.php` is the bootstrapper for LaveroAdmin — see comments inside it for usage examples.

The `app/Admin/Controllers` directory stores admin controllers. `HomeController.php` handles the admin dashboard, and `ExampleController.php` provides a starter controller example.

### Static assets

The front-end static files are published to the `/public/vendor/lavero-admin` directory.
