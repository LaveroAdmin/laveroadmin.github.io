# Design System & UI Kit

LaveroAdmin ships a unified **Lemon & Slate** design system in core (`resources/assets/lavero-admin/scss/_tokens.scss`, `_buttons.scss`, `_ui-kit.scss`, `_dark-mode.scss`) so core screens and all official extensions look and behave consistently in both light and dark modes.

## Design Principles

- **Lemon Accent Discipline:** Reserve `--la-primary` (`#bef264`) strictly for primary CTA buttons (e.g., *Save*, *Install*, *Sync*) and subtle focus/active indicators (e.g., pagination active state, 2px bottom accent on active subnav/tabs). Do not flood segmented switches or toolbars with solid lemon fills.
- **Calm Neutral Surfaces:** Use Slate surfaces, tracks, and borders so content and semantic statuses remain scannable.
- **Accessible Semantic Contrast:** Every solid button meets WCAG AA/AAA contrast (`success` `#047857` / white, `info` `#0369a1` / white, `danger` `#dc2626` / white, `warning` `#f59e0b` / `#0f172a`).
- **16px Vertical Rhythm:** Separate sibling page blocks (subnav, toolbar, KPI rows, table cards) using `--la-space-4` (`16px`) via `mb-3` / `g-3` or `.la-stack`.
- **Theme-Safe Chrome:** Never hardcode `#ffffff`, `#f8f9fa`, or `#1e1e1e` inside extension templates — always consume `--la-*` CSS custom properties so `[data-bs-theme="dark"]` renders automatically.

### Theme Switcher (Light / Dark / System)

The header ships a built-in theme switcher dropdown (`Light`, `Dark`, `System`) controlled by `config('admin.theme', 'light')` and `config('admin.theme_switcher', true)`. Preferences persist in `localStorage` under `lavero-admin-theme`, apply synchronously in `<head>` to prevent FOUC, follow OS `prefers-color-scheme` in `auto` mode, and sync across open tabs.

```js
// Programmatic API
admin.theme.apply('dark');  // 'light' | 'dark' | 'auto'
admin.theme.toggle();       // flips between light and dark

// Listen for theme changes (e.g. to update charts)
document.addEventListener('lavero:theme-change', (e) => {
    console.log(e.detail.preference, e.detail.theme);
});
```

---

## CSS Custom Properties (`--la-*`)

### Brand & Focus

| Token | Light | Dark | Usage |
| --- | --- | --- | --- |
| `--la-primary` | `#bef264` | `#bef264` | Primary CTA background |
| `--la-primary-hover` | `#a3e635` | `#a3e635` | Primary hover |
| `--la-primary-active` | `#84cc16` | `#84cc16` | Active borders & accent underlines |
| `--la-primary-ink` | `#0f172a` | `#0f172a` | Text/icons on Lemon fill |
| `--la-primary-soft-bg` | `#f7fee7` | `rgba(190,242,100,.14)` | Soft Lemon surfaces / KPI icons |
| `--la-primary-soft-text` | `#3f6212` | `#bef264` | Readable text on soft Lemon |
| `--la-focus-ring` | `rgba(190,242,100,.42)` | `rgba(190,242,100,.42)` | Focus ring on controls |

### Neutral Surfaces & Elevation

| Token | Light | Dark | Usage |
| --- | --- | --- | --- |
| `--la-bg` | `#f8fafc` | `#090d14` | Page canvas |
| `--la-surface` | `#ffffff` | `#111724` | Cards, toolbars |
| `--la-surface-subtle` | `#f1f5f9` | `#172033` | Subtle cells, badges, secondary buttons |
| `--la-surface-elevated` | `#ffffff` | `#172033` | Default buttons, pills, row actions |
| `--la-track-bg` | `#f1f5f9` | `#0b101b` | Recessed track for `.la-segmented` |
| `--la-track-active-bg` | `#ffffff` | `#1e293b` | Elevated active segment / subnav item |
| `--la-track-active-border` | `#cbd5e1` | `#334155` | Active segment border |
| `--la-border` | `#e2e8f0` | `#1e293b` | Card & table dividers |
| `--la-border-strong` | `#cbd5e1` | `#334155` | Input & button borders |
| `--la-text-strong` | `#0f172a` | `#f8fafc` | Headings, KPI values |
| `--la-text` | `#1e293b` | `#e2e8f0` | Primary body text |
| `--la-text-secondary` | `#475569` | `#cbd5e1` | Secondary labels & buttons |
| `--la-text-muted` | `#64748b` | `#94a3b8` | Metadata, hints, table headers |

### Semantic Colors

| Token | Solid | Ink | Soft BG (Light) | Soft Text (Light) |
| --- | --- | --- | --- | --- |
| `--la-success` | `#047857` | `#ffffff` | `#ecfdf5` | `#047857` |
| `--la-danger` | `#dc2626` | `#ffffff` | `#fef2f2` | `#b91c1c` |
| `--la-warning` | `#f59e0b` | `#0f172a` | `#fffbeb` | `#b45309` |
| `--la-info` | `#0369a1` | `#ffffff` | `#f0f9ff` | `#0369a1` |

### Radii & Spacing Scale

```css
/* Radii */
--la-radius-sm: 6px;    /* buttons, inputs, badges */
--la-radius-md: 8px;    /* segmented tracks, subnav, consoles */
--la-radius-lg: 10px;   /* cards, toolbars, KPI cards */
--la-radius-xl: 12px;   /* modals, empty icon box */
--la-radius-pill: 999px;

/* Spacing */
--la-space-1: 4px;
--la-space-2: 8px;
--la-space-3: 12px;
--la-space-4: 16px;
--la-space-5: 20px;
--la-space-6: 24px;
```

### Scrollbars (`_scrollbars.scss`)

Custom slim, rounded, arrow-free scrollbars apply globally across light, dark, and always-dark console containers (`.la-console`, `.la-art-console-wrap`, `.la-db-console`). Standard `scrollbar-width` / `scrollbar-color` properties are scoped to Firefox via `@supports (-moz-appearance: none)` so Chromium 121+ continues rendering `::-webkit-scrollbar`.

| Token | Light | Dark | Usage |
| --- | --- | --- | --- |
| `--la-scrollbar-size` | `7px` | `7px` | Scrollbar width / height |
| `--la-scrollbar-track` | `transparent` | `transparent` | Track background |
| `--la-scrollbar-thumb` | `rgba(100,116,139,.28)` | `rgba(148,163,184,.24)` | Thumb color |
| `--la-scrollbar-thumb-hover` | `rgba(71,85,105,.48)` | `rgba(148,163,184,.42)` | Thumb hover color |
| `--la-scrollbar-thumb-active` | `rgba(51,65,85,.65)` | `rgba(190,242,100,.55)` | Thumb active drag color |

---

## Button Hierarchy

| Class | Use Case |
| --- | --- |
| `.btn-primary` | Single main action per screen/toolbar (*Save*, *Install*, *Sync*) |
| `.btn-outline-secondary` / `.btn-default` | Neutral secondary actions (*Export CSV*, *Apply*, *Refresh*) |
| `.btn-secondary` | Low-emphasis actions (*Cancel*, *Reset* forms) |
| `.btn-success` / `.btn-danger` / `.btn-warning` / `.btn-info` | High-contrast solid semantic CTAs |
| `.btn-soft-primary` / `-success` / `-danger` / `-warning` / `-info` / `-secondary` | Tinted secondary semantic actions (recommended inside tables and toolbars) |
| `.btn-outline-primary` / `-success` / `-danger` / `-warning` / `-info` | Subtle bordered actions with calm hover fills |

Legacy form reset buttons (`button[type="reset"].btn-warning`) remain styled as neutral Slate secondary for backward compatibility, while all other `.btn-warning` elements render proper Amber `#f59e0b` with `#0f172a` text.

---

## Reusable UI Kit Components (`.la-*`)

### Segmented Control (`.la-segmented`) & Indicator Dots (`.la-dot`)

Use `.la-segmented` for periods, provider modes, locale switchers, and chart metric toggles instead of mixing colored `.btn-group` fills.

```html
<div class="la-segmented" role="group" aria-label="Provider Mode">
    <a href="?mode=combined" class="la-segmented__item is-active">
        <span class="la-dot la-dot--combined"></span>Combined
    </a>
    <a href="?mode=compare" class="la-segmented__item">
        <span class="la-dot la-dot--compare"></span>Compare
    </a>
    <a href="?mode=yandex" class="la-segmented__item">
        <span class="la-dot la-dot--ym"></span>YM
    </a>
    <a href="?mode=google" class="la-segmented__item">
        <span class="la-dot la-dot--ga"></span>GA4
    </a>
</div>
```

Available dot colors: `.la-dot--combined` (`#10b981`), `.la-dot--ym` (`#fc3f1d`), `.la-dot--ga` (`#3b82f6`), `.la-dot--compare` (`#64748b`), `.la-dot--success`, `.la-dot--warning`, `.la-dot--danger`, `.la-dot--info`.

### Toolbar (`.la-toolbar`)

```html
<div class="la-toolbar">
    <div class="la-toolbar-group">
        <!-- Segmented filters, date ranges -->
    </div>
    <div class="la-toolbar-group">
        <button type="button" class="btn btn-sm btn-primary">Sync</button>
        <a href="#" class="btn btn-sm btn-outline-secondary">CSV</a>
    </div>
</div>
```

### Section Subnavigation (`.la-subnav`)

```html
<nav class="la-subnav" aria-label="Section navigation">
    <a href="/admin/example" class="la-subnav__item is-active">Overview</a>
    <a href="/admin/example/settings" class="la-subnav__item">Settings</a>
</nav>
```

### Tabs (`.nav-tabs` & `.la-tabs`)

Standard Bootstrap `.nav-tabs` are globally styled in LaveroAdmin core to match the Cookie Consent tabs: `8px` top corner radius, `0.25rem` gap, muted slate inactive labels, a subtle rounded hover border, and a crisp active tab sitting flush on the `1px` bottom hairline. Both light and `[data-bs-theme="dark"]` themes are handled automatically via `--la-*` tokens, and tabs scroll horizontally on mobile (`<= 767.98px`).

**Inside a card header (preferred for tabbed pages):**

```html
<div class="card">
    <div class="card-header">
        <ul class="nav nav-tabs card-header-tabs" role="tablist">
            <li class="nav-item" role="presentation">
                <button class="nav-link active" data-bs-toggle="tab" data-bs-target="#tab-general" type="button" role="tab">
                    <i class="icon-sliders-h"></i>General
                </button>
            </li>
            <li class="nav-item" role="presentation">
                <button class="nav-link" data-bs-toggle="tab" data-bs-target="#tab-logs" type="button" role="tab">
                    <i class="icon-history"></i>Logs
                    <span class="la-badge la-badge--neutral la-tabular">4</span>
                </button>
            </li>
        </ul>
    </div>
    <div class="card-body tab-content">...</div>
</div>
```

**Standalone inside `.card-body`:** use `<ul class="nav nav-tabs mb-4" role="tablist">` without custom tab CSS overrides.

**Minimal underline tabs (`.la-tabs`):**

```html
<div class="la-tabs" role="tablist">
    <button type="button" class="la-tab is-active" role="tab">
        Failed <span class="la-badge la-badge--danger la-tabular">4</span>
    </button>
    <button type="button" class="la-tab" role="tab">Pending</button>
</div>
```

### KPI Cards (`.la-kpi`)

**Variant A — Metric with delta & sparkline:**

```html
<div class="la-kpi">
    <div class="la-kpi__top">
        <span class="la-kpi__label">Visits</span>
        <span class="la-delta la-delta--good">+14.8%</span>
    </div>
    <div class="la-kpi__value">48 920</div>
    <div class="la-kpi__meta">
        <span>Prev. 42 610</span>
        <span class="la-dot la-dot--combined"></span>
    </div>
</div>
```

**Variant B — Horizontal metric with icon (`40x40px`):**

```html
<div class="la-kpi la-kpi--row">
    <span class="la-kpi-icon la-kpi-icon--primary">
        <i class="icon-store"></i>
    </span>
    <div>
        <div class="la-kpi__label">Total Packages</div>
        <div class="la-kpi__value">22</div>
    </div>
</div>
```

Icon variants: `--primary`, `--success`, `--info`, `--warning`, `--danger`.

### Status Pills, Badges & Row Actions

```html
<span class="la-pill"><span class="la-dot la-dot--success"></span>Connected</span>
<span class="la-badge la-badge--warning">Update available</span>

<div class="la-row-actions">
    <a href="#" class="la-row-btn la-row-btn--edit" title="Edit"><i class="icon-edit"></i></a>
    <button type="button" class="la-row-btn la-row-btn--delete" title="Delete"><i class="icon-trash"></i></button>
</div>
```

### Console, Code Block, Diff & Empty State

```html
<pre class="la-console"><span class="la-console__prompt">$</span> php artisan cache:clear
<span class="la-console__ok">INFO  Application cache cleared successfully.</span></pre>

<pre class="la-code-block">{ "status": "ok" }</pre>

<div class="la-diff">
    <div class="la-diff__row">
        <div class="la-diff__key">status</div>
        <div class="la-diff__val la-diff__val--del">draft</div>
    </div>
    <div class="la-diff__row">
        <div class="la-diff__key">status</div>
        <div class="la-diff__val la-diff__val--add">published</div>
    </div>
</div>

<div class="la-empty">
    <div class="la-empty__icon"><i class="icon-search"></i></div>
    <div class="la-empty__title">No results found</div>
    <div class="la-empty__desc">Try adjusting your filters or date range.</div>
</div>
```

### Screen Panels (`HasScreenPanels`)

Attach edge-to-edge toolbars and notices to `Form`, `Widgets\Form`, `Grid`, and `Show` cards with `$screen->topPanel()` / `$screen->bottomPanel()` — never add `overflow: hidden` to `.card` or `.lavero-screen-panel`.

---

## Rules for Extension Authors

1. **Reuse `.la-*` primitives** instead of shipping per-extension duplicate KPI card, toolbar, console, or diff CSS blocks.
2. **Reserve `.btn-primary` for one main CTA** per toolbar or card footer.
3. **Never hardcode light-only colors** (`#fff`, `#f8f9fa`, `#000`, `#1e1e1e`, `#f1f1f1`, `#ffeef0`, `#e6ffed`); use `--la-*` variables.
4. **Support mobile & dark mode:** verify horizontal scroll on `.la-subnav` / `.la-segmented` and test with `data-bs-theme="dark"`.
5. **Avoid legacy Bootstrap 3 classes** (such as `.label.label-success` or `.label.label-default`) — use `.badge` or `.la-badge` / `.la-code`.
