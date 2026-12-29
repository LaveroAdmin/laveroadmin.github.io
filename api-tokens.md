# Personal API Tokens

LaveroAdmin allows each administrator to issue and revoke personal **Bearer API tokens** directly from **User Settings** (`/admin/auth/setting`). Tokens are stored as SHA-256 hashes (`admin_api_tokens`) and are designed for authenticating **MCP servers**, automation scripts, and external HTTP integrations on behalf of an admin user.

## Installation

Publish and run the core migration:

```bash
php artisan vendor:publish --tag=lavero-admin-migrations
php artisan migrate
```

## Managing Tokens

1. Open **User Settings** (`/admin/auth/setting`).
2. Scroll to the **API Tokens** card.
3. Enter a descriptive label (for example, `MCP Claude Desktop`), optional comma-separated abilities (defaults to `*` for full access), and expiration (`Never`, `7`, `30`, `90`, or `365` days).
4. Click **Create token**.
5. Copy the generated `lav_...` token immediately — only its prefix (`lav_xxxx...`) and SHA-256 hash are stored in the database.

Revoking a token deletes it immediately, invalidating any MCP server or client using it.

## Protecting Routes & MCP Endpoints

Use the built-in `admin.api` middleware alias (`LaveroAdmin\Admin\Middleware\AuthenticateApiToken`):

```php
use Illuminate\Support\Facades\Route;

// Accept any valid, non-expired admin API token:
Route::middleware('admin.api')->group(function () {
    Route::post('/mcp', [McpController::class, 'handle']);
});

// Require specific token abilities:
Route::middleware('admin.api:mcp:read')->get('/api/admin/stats', [StatsController::class, 'index']);
```

Inside a controller or MCP tool handler:

```php
$user = Admin::user(); // or $request->user()
$token = $request->attributes->get('admin_api_token');

if (!$user->tokenCan('mcp:write')) {
    abort(403, 'Insufficient token abilities.');
}
```

## Authentication Headers

Clients can send the token via either header:

```http
Authorization: Bearer lav_your_generated_token_here
```

or:

```http
X-API-Key: lav_your_generated_token_here
```

## Configuration

The table and model names are configurable in `config/admin.php`:

```php
'database' => [
    'api_tokens_table' => 'admin_api_tokens',
    'api_tokens_model' => LaveroAdmin\Admin\Auth\Database\ApiToken::class,
],
```
