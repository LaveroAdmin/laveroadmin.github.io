# Configuration

After the installation is complete, two configuration files are generated for configuring the admin panel: `config/admin.php` and `app/Admin/bootstrap.php`.

## config/admin.php

```php
<?php

return [

    /*
    |--------------------------------------------------------------------------
    | LaveroAdmin name
    |--------------------------------------------------------------------------
    |
    | This value is the name of LaveroAdmin, displayed on the login page.
    |
    */
    'name' => 'LaveroAdmin',

    /*
    |--------------------------------------------------------------------------
    | LaveroAdmin logo
    |--------------------------------------------------------------------------
    |
    | The logo of all admin pages. You can also set it as an image by using an
    | `img` tag, e.g. '<img src="https://example.com/logo.png" alt="Admin logo">'.
    |
    */
    'logo' => '<b>Lavero</b>Admin',

    /*
    |--------------------------------------------------------------------------
    | Lavero-admin mini logo
    |--------------------------------------------------------------------------
    |
    | The logo of all admin pages when the sidebar menu is collapsed.
    |
    */
    'logo-mini' => '<b>LA</b>',

    /*
    |--------------------------------------------------------------------------
    | Lavero-admin bootstrap setting
    |--------------------------------------------------------------------------
    |
    | This value is the path of the LaveroAdmin bootstrap file.
    |
    */
    'bootstrap' => app_path('Admin/bootstrap.php'),

    /*
    |--------------------------------------------------------------------------
    | Lavero-admin route settings
    |--------------------------------------------------------------------------
    |
    | The routing configuration of the admin page, including the path prefix,
    | the controller namespace, and the default middleware.
    |
    */
    'route' => [

        'prefix' => env('ADMIN_ROUTE_PREFIX', 'admin'),

        'namespace' => 'App\\Admin\\Controllers',

        'middleware' => ['web', 'admin'],
    ],

    /*
    |--------------------------------------------------------------------------
    | Lavero-admin install directory
    |--------------------------------------------------------------------------
    |
    | The installation directory of the controller and routing configuration
    | files. Must be set before running `php artisan admin:install`.
    |
    */
    'directory' => app_path('Admin'),

    /*
    |--------------------------------------------------------------------------
    | Lavero-admin html title
    |--------------------------------------------------------------------------
    */
    'title' => 'Admin',

    /*
    |--------------------------------------------------------------------------
    | Access via `https`
    |--------------------------------------------------------------------------
    |
    | When `true`, HTTPS is forced for admin routes via Middleware\Bootstrap.
    |
    */
    'https' => env('ADMIN_HTTPS', false),

    /*
    |--------------------------------------------------------------------------
    | Lavero-admin auth setting
    |--------------------------------------------------------------------------
    */
    'auth' => [

        'controller' => App\Admin\Controllers\AuthController::class,

        'guard' => 'admin',

        'guards' => [
            'admin' => [
                'driver'   => 'session',
                'provider' => 'admin',
            ],
        ],

        'providers' => [
            'admin' => [
                'driver' => 'eloquent',
                'model'  => LaveroAdmin\Admin\Auth\Database\Administrator::class,
            ],
        ],

        // Add "remember me" to login form
        'remember' => true,

        // Redirect to the specified URI when user is not authorized.
        'redirect_to' => 'auth/login',

        // Protect against brute force attacks
        'throttle_logins'   => true,
        'throttle_attempts' => 5,
        'throttle_timeout'  => 900, // in seconds

        // The URIs that should be excluded from authorization.
        'excepts' => [
            'auth/login',
            'auth/logout',
            'auth/2fa',
        ],
    ],

    /*
    |--------------------------------------------------------------------------
    | Lavero-admin upload setting
    |--------------------------------------------------------------------------
    */
    'upload' => [

        // Disk in `config/filesystems.php`.
        'disk' => 'admin',

        // Image and file upload path under the disk above.
        'directory' => [
            'image' => 'images',
            'file'  => 'files',
        ],

        // Image driver for Intervention Image v4.
        // null for auto-detect (GD or Imagick), or driver class name e.g. \Intervention\Image\Drivers\Gd\Driver::class
        'image_driver' => null,

        // Extensions denied on file uploads. Set to null to use core defaults.
        'denied_extensions' => null,
    ],

    /*
    |--------------------------------------------------------------------------
    | Lavero-admin database settings
    |--------------------------------------------------------------------------
    */
    'database' => [

        // Database connection for following tables.
        'connection' => '',

        // User tables and model.
        'users_table' => 'admin_users',
        'users_model' => LaveroAdmin\Admin\Auth\Database\Administrator::class,

        // Role table and model.
        'roles_table' => 'admin_roles',
        'roles_model' => LaveroAdmin\Admin\Auth\Database\Role::class,

        // Permission table and model.
        'permissions_table' => 'admin_permissions',
        'permissions_model' => LaveroAdmin\Admin\Auth\Database\Permission::class,

        // Menu table and model.
        'menu_table' => 'admin_menu',
        'menu_model' => LaveroAdmin\Admin\Auth\Database\Menu::class,

        // Pivot tables for the tables above.
        'operation_log_table'    => 'admin_operation_log',
        'user_permissions_table' => 'admin_user_permissions',
        'role_users_table'       => 'admin_role_users',
        'role_permissions_table' => 'admin_role_permissions',
        'role_menu_table'        => 'admin_role_menu',
    ],

    /*
    |--------------------------------------------------------------------------
    | User operation log setting
    |--------------------------------------------------------------------------
    */
    'operation_log' => [

        'enable' => true,

        /*
         * Only log allowed HTTP methods in the list.
         */
        'allowed_methods' => ['GET', 'HEAD', 'POST', 'PUT', 'DELETE', 'CONNECT', 'OPTIONS', 'TRACE', 'PATCH'],

        /*
         * Routes that will not log to database.
         */
        'except' => [
            env('ADMIN_ROUTE_PREFIX', 'admin').'/auth/logs*',
        ],

        /*
         * Replace input fields that should not be logged.
         */
        'filter_input' => [
            'token'                 => '*****-filtered-out-*****',
            'password'              => '*****-filtered-out-*****',
            'password_confirmation' => '*****-filtered-out-*****',
            'current_password'      => '*****-filtered-out-*****',
            'password_remember'     => '*****-filtered-out-*****',
            'secret'                => '*****-filtered-out-*****',
            'two_factor_secret'     => '*****-filtered-out-*****',
            'recovery_codes'        => '*****-filtered-out-*****',
            'code'                  => '*****-filtered-out-*****',
            'api_key'               => '*****-filtered-out-*****',
            'private_key'           => '*****-filtered-out-*****',
        ],

        /*
         * Additional key names or substrings redacted recursively via SensitiveDataRedactor.
         */
        'secret_fields' => [
            'password',
            'password_confirmation',
            'current_password',
            'token',
            '_token',
            'password_remember',
            'secret',
            'two_factor_secret',
            'recovery_codes',
            'code',
            'api_key',
            'private_key',
        ],
    ],

    'check_route_permission' => true,

    'check_menu_roles' => true,

    'default_avatar' => '/vendor/lavero-admin/lavero-admin/gfx/user.svg',

    // Supported: "openstreetmaps", "tencent", "google", "yandex".
    'map_provider' => 'openstreetmaps',

    // Default Lemon & Slate theme skin.
    'skin' => 'skin-lemon',

    // Default color theme: "light", "dark", or "auto" (follows OS preference).
    'theme' => 'light',

    // Show the Light / Dark / System theme switcher in the header.
    'theme_switcher' => true,

    // Supported: "fixed", "layout-boxed", "layout-top-nav", "sidebar-collapse", "sidebar-mini".
    'layout' => ['sidebar-mini', 'sidebar-collapse'],

    'login_background_image' => '',

    'show_version' => true,

    'show_environment' => true,

    'menu_bind_permission' => true,

    'enable_default_breadcrumb' => true,

    'minify_assets' => [
        'excepts' => [],
    ],

    'enable_menu_search' => true,

    // Sidebar menu caching (automatically invalidated on menu writes).
    'menu_cache_enabled' => env('ADMIN_MENU_CACHE', true),
    'menu_cache_key'     => 'admin_menu_nodes',
    'menu_cache_ttl'     => 3600,

    'enable_user_panel' => false,

    'top_alert' => '',

    // Actions::class, DropdownActions::class, or ContextMenuActions::class
    'grid_action_class' => \LaveroAdmin\Admin\Grid\Displayers\Actions\Actions::class,

    'extension_dir' => app_path('Admin/Extensions'),

    'extensions' => [],
];
```

## app/Admin/bootstrap.php

In this file you can extend or remove components and load custom front-end resources:

```php
<?php

/**
 * LaveroAdmin - admin builder based on Laravel.
 *
 * Bootstraper for Admin.
 *
 * Remove builtin form fields:
 * LaveroAdmin\Admin\Form::forget(['map', 'editor']);
 *
 * Extend custom form field:
 * LaveroAdmin\Admin\Form::extend('php', PHPEditor::class);
 *
 * Require js and css assets:
 * Admin::css('/packages/prettydocs/css/styles.css');
 * Admin::js('/packages/prettydocs/js/main.js');
 */

LaveroAdmin\Admin\Form::forget(['map', 'editor']);
```

## HTTPS Enforcement

Setting `'https' => true` (or `ADMIN_HTTPS=true` in `.env`) enforces HTTPS **only inside admin routes** via `LaveroAdmin\Admin\Middleware\Bootstrap`. Non-admin application routes are unaffected.

## Laravel Octane Support

LaveroAdmin automatically resets static per-request state (registered assets, inline scripts/styles, grid columns, and action selectors) between requests by calling `Admin::resetState()` on both Laravel Octane's `RequestTerminated` event and Laravel's `terminating()` callback. No extra configuration is required.
