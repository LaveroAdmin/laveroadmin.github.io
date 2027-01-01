# WAFU Firewall Management

The WAFU Firewall extension provides comprehensive management for Web Application Firewall (WAF) events, IP blocks, and security settings directly within LaveroAdmin.

## Installation

```bash
composer require laveroadmin/wafu
php artisan migrate
php artisan vendor:publish --tag=wafu-config
php artisan admin:import wafu
```

## Features

- **Security Center (`wafu/center`)**: Unified offline security hub organized into four workspaces (`Overview`, `Suggestions`, `Rules`, `Remote Rules`) with the site-wide **Security Posture Score (0–100)**, pass/fail posture checks, **attack activity timeline**, vector breakdown by module, top targeted endpoints (hotspots), active unblocked attackers, **predictive early warnings** (recon-to-exploit chains, `/24` / `/64` subnet attack waves, and 5-minute burst attacks), emerging URI probe detection, stale-suggestion auto-resolution, an opt-in **predictive subnet auto-block** toggle (disabled by default), a **Rule Suggestions Queue** with severity filters, one-click **Apply Safe High-Confidence** bulk action, historical **dry-run previews** (`wafu_rule_suggestions`), inline editing, and status transitions (`pending` / `applied` / `dismissed` + revert), a **Visual Rule Builder** with live PCRE preview, examples, and dry-run samples, and a searchable/filterable **Rule Management** panel to add, edit, delete, enable, tune every module, and override **built-in signatures and URI prefixes** (disable, edit, restore, reset) plus remote ruleset preview/refresh.
- **Block Dossier (`wafu/blocks/{id}`)**: Click any IP/CIDR in **Blocked IPs** to open its forensic dossier with an **attack archetype verdict**, exact event/journal counts, **post-block hits**, **peak 5-minute burst**, active span, network scope & CIDR capacity, **overlapping block-rule links**, **inline reason editing** (`POST wafu/blocks/{id}/reason`), **Risk Score (0–100)** with gauge and contributing factors, attacker **activity timeline**, top triggered reasons, localized attack vectors, offline **User-Agent classification** (`Scanner`, `Script / CLI`, `Bot`, `Browser`) with 1-click product-token blocking (including unknown scrapers), HTTP method/status distribution, top targeted URIs with quick prefix deny, `/24` or `/64` **subnet neighbors** linked to existing dossiers with one-click block/subnet actions, **Copy Markdown IOC Report** & **Export JSON**, contextual defense recommendations, and an interactive 3-tab timeline (`Events` with module chips and search, `Journal` with decision chips and search, and `Evidence & Payloads` with formatted sanitized JSON payloads).
- **Security Events (`wafu/events`)**: View and filter detected security events in real-time using Design Kit badges, inspect suspicious payloads, attack types (SQLi, XSS, Path Traversal, Bot scanners), and HTTP headers. Create **IP blocks**, **IP whitelists**, **Route exclusions**, or jump directly to the IP's **Block Dossier** from the event toolbar.
- **Attacker Journal (`wafu/journal`)**: Browse follow-up requests stored in the database. The same block, whitelist, route-exclusion, and **Block Dossier** actions are available.
- **Blocked IPs (`wafu/blocks`)**: Manage actively blocked IP addresses and CIDR subnets, open detailed block dossiers, unblock IPs with a single click, or manually add IP blocks with custom reasons.
- **Artisan Command (`php artisan wafu:analyze`)**: Run offline heuristic analysis (`--days=7`) on demand or via Laravel Scheduler / cron to refresh `wafu_rule_suggestions`, print the current Security Posture Score, and optionally prune old events and journal rows in safe 1,000-row batches (`--prune-days=90`).
- **WAF Settings (`wafu/settings`)**:
  - Master switch, operating mode (`enforce` / `report`), **Automatic IP Blocking** (ban IP after `N` blocked violations within `M` minutes, default `5` in `10` min), trusted proxies, **IP Whitelist**, **Excluded Routes** (with `*` wildcards), **Ignored Input Fields**, and **Redacted Log Fields** (passwords and CSRF tokens are always excluded from inspection and masked as `[REDACTED]` in logs).
  - **Inspection limits** (`max_bytes`, `max_items`, `max_depth`, PCRE match/depth). Oversized input is blocked. A remote ruleset cannot change these bounds.
  - **Attacker journal** (`wafu/journal`): after a protection module matches, that client is recorded for a configurable number of minutes. Choose **Database** to browse the rows in the admin, or **Laravel log** to write them to the default log channel, or to a named channel such as `daily`. The journal is not appended to a file. Run `php artisan migrate` to create `wafu_journals`. The menu item is added on the next admin request for existing installs.
  - **Remote rules**: enable a signed ruleset URL, choose `remote_wins` or `local_wins`, and press **Update remote rules** to download it immediately. The button saves the form first. A failed download keeps the previous verified cache. Private and loopback URLs are rejected.
  - Per-module rule configuration: enable/disable modules (including HTTP method allowlist and URI allow/deny), set action (`block` 403 / `challenge` 429 / `log`), inspection targets (`query`, `body`, `cookies`, `uri`, `headers`), custom regex patterns, and numeric thresholds for Rate Limit and 404 Abuse. The same rules can be edited from the **Rule Management** section of the Security Center; URI deny prefixes and URI custom regex patterns are managed there as well.
  - JSON bodies, raw bodies, and upload filenames are included in inspection. Client IP comes from `X-Forwarded-For` only when the direct peer is a trusted proxy. `CF-Connecting-IP` and `X-Real-IP` are ignored.
  - All settings are cached permanently via `Cache::rememberForever` and refreshed automatically when saved. Derived values (runtime config, resolved kernel, custom rule lists, whitelist/exclusions, parsed ruleset, table-existence checks, and blocked-IP lookups) are cached per process and invalidated by a settings revision counter, avoiding repeated database reads on every request.
- **Module Rules & Signatures Inspector**: Click "Rules" on any security module (SQLi, RCE, Path Traversal, IP Blocklist) to open an interactive modal with full rule definitions, regex patterns, inspection scopes, and attack payload examples.
- **Quick IP Action**: One-click IP blocking/unblocking directly from security logs and grids via asynchronous row actions.

## Security Modules & Rules Inspector

The Settings page (`admin/wafu/settings`) features security modules with a dedicated **Rules Inspector Modal**:

- **SQL Injection (SQLi)**:
  - **Inspection Targets**: `$_GET`, `$_POST`, JSON payload body, and Cookie variables.
  - **Signatures**: Detects `UNION SELECT`, `' OR '1'='1`, stacked queries, benchmark/sleep injection, and comment truncations (`--`, `/*...*/`).
  - **Live Filter**: Search regex patterns instantly and copy them with one click.
- **Remote Code Execution (RCE)**:
  - **Inspection Targets**: Request parameters, form inputs, and uploaded file headers.
  - **Signatures**: Detects dangerous PHP functions (`system`, `passthru`, `exec`, `shell_exec`, `proc_open`), base64 decoding pipelines, and shell metacharacters (`|`, `&`, `;`, backticks).
- **Path Traversal**:
  - **Inspection Targets**: Query string, file download paths, and URI parameters.
  - **Signatures**: Detects directory traversal patterns (`../`, `..\`, `%2e%2e%2f`), absolute system paths (`/etc/passwd`, `C:\Windows\System32`), and null-byte truncations (`%00`).
- **IP Blocklist**:
  - **Inspection Targets**: Client IP (`REMOTE_ADDR`, or `X-Forwarded-For` walked from the right when the direct peer is a trusted proxy).
  - **Behavior**: Immediate 403 Forbidden response with configurable block duration or permanent block.
- **HTTP Method Allowlist** and **URI Allow / Deny**: toggle the modules from Settings or the Security Center. Allowed methods stay in `config/wafu.php`; URI deny prefixes and URI custom regex patterns can be managed from the Security Center.

> [!TIP]
> You can test your security rules in the inspector modal by clicking on sample attack payloads to verify regex pattern matching and evasion resilience.

## Middleware Configuration

To protect your application routes with WAFU Firewall, attach `\LaveroAdmin\Admin\Wafu\Middleware\WafuFirewallMiddleware` (or alias `wafu.firewall`) in `bootstrap/app.php` or route groups:

```php
// bootstrap/app.php
->withMiddleware(function (Middleware $middleware) {
    $middleware->web(append: [
        \LaveroAdmin\Admin\Wafu\Middleware\WafuFirewallMiddleware::class,
    ]);
})
```

## Publishing Resources

Publish extension resources safely for customization (also available via the **Publish** button in **Admin → Marketplace**):

```bash
php artisan admin:publish wafu
php artisan vendor:publish --tag=lavero-admin-wafu-views
php artisan vendor:publish --tag=lavero-admin-wafu-lang
php artisan vendor:publish --tag=lavero-admin-wafu-migrations
```
