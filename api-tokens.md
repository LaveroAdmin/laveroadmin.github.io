# Personal API Tokens

LaveroAdmin allows each administrator to issue and revoke personal **Bearer API tokens** directly from **User Settings** (`/admin/auth/setting`). Tokens are stored as SHA-256 hashes (`admin_api_tokens`) and are designed for authenticating **MCP servers**, automation scripts, and external HTTP integrations on behalf of an admin user.

## Installation

Publish and run the core migration:

```bash
php artisan vendor:publish --tag=lavero-admin-migrations
php artisan migrate
```

## Managing Tokens

1. Open **User Settings** (`/admin/auth/setting`) and switch to the **API Tokens & MCP** tab (or click the API Tokens counter pill in the profile hero).
2. Enter a descriptive label (for example, `MCP Claude Desktop`), pick abilities using the quick preset chips (`*`, `mcp:read`, `mcp:write`, `read`, `write`) or enter comma-separated scopes manually, and select an expiration (`Never`, `7`, `30`, `90`, or `365` days).
3. Click **Create token**.
4. Immediately use **Copy token**, **Copy Header**, or **Copy MCP JSON** (ready-to-paste `laravel/mcp` client snippet pre-filled with your site URL and token). Only the masked prefix (`lav_xxxx...`) and SHA-256 hash are stored in the database.

Revoking a single token or clicking **Revoke all** deletes the tokens immediately, invalidating any MCP server or client using them.

## Using with `laravel/mcp`

Register your web MCP server in `routes/ai.php` with the `admin.api` middleware (it resolves `$request->user()` and `Admin::guard()->user()` and returns `WWW-Authenticate: Bearer` on `401`):

```php
use App\Mcp\Servers\AdminServer;
use Laravel\Mcp\Facades\Mcp;

// Any valid, non-expired admin API token:
Mcp::web('/mcp/admin', AdminServer::class)
    ->middleware(['admin.api']);

// Or require a specific ability:
Mcp::web('/mcp/admin-ro', AdminServer::class)
    ->middleware(['admin.api:mcp:read']);
```

Inside a `laravel/mcp` tool handler, check the authenticated admin user and token abilities via `$request->user()` (or `Admin::user()`):

```php
use Laravel\Mcp\Request;
use Laravel\Mcp\Response;
use Laravel\Mcp\Server\Tool;

class ListUsersTool extends Tool
{
    public function handle(Request $request): Response
    {
        $user = $request->user();

        if (!$user || !$user->tokenCan('mcp:read')) {
            return Response::error('Forbidden: missing mcp:read ability.');
        }

        // Run logic on behalf of $user...
        return Response::text('Authenticated as ' . $user->username);
    }
}
```

### MCP Client Configuration Example

```json
{
    "mcpServers": {
        "lavero-admin": {
            "url": "https://your-site.com/mcp/admin",
            "headers": {
                "Authorization": "Bearer lav_your_generated_token_here"
            }
        }
    }
}
```

## Protecting Custom Routes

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
