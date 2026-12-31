---
title: What's New
description: Laravolt 8.0 to 8.4 — supported versions, Preline 5 and the Workbench theme, Octane-safe menus, FilePond uploads, tighter access checks — and the Laravolt 7 overhaul
nextjs:
  metadata:
    title: What's New in Laravolt 8
    description: Laravolt 8 requires PHP 8.3+ and Laravel 12.68+/13.29+, ships Preline 5 and Tailwind 4.3 in 8.1, and makes the sidebar safe for Octane and persistent caches.
---

## Laravolt 8.4

Released 24 November 2026. [Release notes](https://github.com/laravolt/laravolt/releases/tag/v8.4.0).

- **8.4.3 is a security release for lists and dropdowns. Everyone should upgrade now.** [Release notes](https://github.com/laravolt/laravolt/releases/tag/v8.4.3). The same fix is in [7.0.2](https://github.com/laravolt/laravolt/releases/tag/v7.0.2), [6.19.4](https://github.com/laravolt/laravolt/releases/tag/v6.19.4), [5.7.3](https://github.com/laravolt/laravolt/releases/tag/v5.7.3) and [5.5.2](https://github.com/laravolt/laravolt/releases/tag/v5.5.2).
- **Upgrading to 8.4.3:**
  1. `composer require laravolt/laravolt:^8.4.3 -W`. The `-W` lets Composer update the packages Laravolt depends on as well, including their security fixes.
  2. On 8.x and 7.x, check that `composer show livewire/livewire` shows 4.4.14 or newer. Older Livewire 4 versions have a critical problem in components with pagination, which every `TableView` uses ([GHSA-cj62-77f8-5j8p](https://github.com/livewire/livewire/security/advisories/GHSA-cj62-77f8-5j8p)). To update only Livewire: `composer update livewire/livewire`.
  3. Check the lists that sort by a relation. The relation method needs a return type (`public function province(): BelongsTo`), or the name must be listed in the model: `protected $sortableColumns = ['name', 'province.name'];`. Without either, the list loads in its default order.
  4. Give `autoFilter()` and `autoSort()` on `DB::table()` a list of columns as the last argument, such as `autoFilter(['name', 'roles.name'])`. Without it they do nothing.
  5. Use `%s` as the placeholder in every `dropdownDB()` query.
  6. On 7.0, 6.19, 5.7 and 5.5, grant `laravolt::manage-settings` to roles that edit settings and do not hold `*`.
  7. On 5.5 or 5.7 with Laravel 9 and PHP 8.0, move to PHP 8.1 or newer first. The fixed `symfony/http-foundation` for Laravel 9 (6.4.53) needs it.
- **8.4.2 is a security release for the media upload path. Everyone should upgrade now.** [Release notes](https://github.com/laravolt/laravolt/releases/tag/v8.4.2). The same fix is in [7.0.1](https://github.com/laravolt/laravolt/releases/tag/v7.0.1), [6.19.3](https://github.com/laravolt/laravolt/releases/tag/v6.19.3), [5.7.2](https://github.com/laravolt/laravolt/releases/tag/v5.7.2) and [5.5.1](https://github.com/laravolt/laravolt/releases/tag/v5.5.1).
  - Uploads are checked on the server against the list in the new `config/media-upload.php`.
- **Upgrading to 8.4.2:** SVG and XML are no longer accepted as media uploads by default. If your users upload file types that are not on the list, publish the config with `php artisan vendor:publish --tag=laravolt-media-config` and add them.
- **8.4.1 is a security release for apps that use Workflow. Upgrade now.** [Release notes](https://github.com/laravolt/laravolt/releases/tag/v8.4.1).
  - The public tracker opens only instances of its own module's process.
  - BPMN definition XML (`workflow::definitions.xml`) requires sign-in. Guests get the tracker diagram from `workflow::tracker.diagram`.
- **Workbench theme.** Graphite surfaces and the brand indigo, in light and dark mode. Turn it on with `LARAVOLT_UI_THEME=workbench` or **Settings > Tema**. Without that setting the look does not change: visual CI measured 0.00% difference on every classic page. See [Themes](/ui-foundation/themes).
- **Preline 5 theme tokens** (`--layer`, `--foreground`, `--primary`, ...) ship in `main.min.css`. Any other theme name renders `data-theme="theme-{name}"` for your own Preline 5 theme.
- CI also runs the test suite on PHP 8.6.

Upgrade with `composer require laravolt/laravolt:^8.4 -W`. In a `local` environment that already has `public/laravolt`, run `php artisan laravolt:extract-assets` once to get the new CSS.

## Laravolt 8.3

- **8.3.5 closes access gaps. Upgrade, and urgently if `database-monitor` is enabled.** [Release notes](https://github.com/laravolt/laravolt/releases/tag/v8.3.5).
  - Database backup routes require `laravolt::manage-database`. Before, the permission only hid the menu entry.
  - File-manager download and delete links work only for the user who was shown them.
  - Chunked uploads are kept per uploader. `chunked-upload.max_file_size` (default 100 MB) is enforced, and `validation.max_pending_uploads` (default 20) limits unfinished uploads per uploader.
  - SVG brand logos are sanitized before they are inlined.
  - `platform/dump` answers only when `APP_DEBUG` is on.
- **Upgrading to 8.3.5:** grant `laravolt::manage-database` to the roles that manage backups, and raise `max_file_size` in `config/chunked-upload.php` if you upload larger files in chunks.
- **8.3.3 tightens access checks. Upgrade, and read the steps below.** [Release notes](https://github.com/laravolt/laravolt/releases/tag/v8.3.3).
  - The Settings pages require the `laravolt::manage-settings` permission, as the menu entry already did. Users holding `*` keep access.
  - Workflow instance pages and `media::stream` require sign-in. The embedded form, the public tracker and the definition XML stay public.
  - Workflow tasks are accepted only for the module's own process. Guests may submit only unassigned tasks listed in the module's `tracker_tasks`; signed-in users may submit unassigned tasks and tasks assigned to them.
  - Every multipart step of a direct S3/R2 upload uses the upload token, and `client-upload.security.require_auth` now returns 401 to guests.
  - Dropdown search (`dropdownDB()->ajax()`) passes the search term as a bound parameter. Templates must use `%s`.
- **Upgrading to 8.3.3:**
  1. `composer require laravolt/laravolt:^8.3.3`
  2. Grant `laravolt::manage-settings` to roles that edit settings and do not hold `*`.
  3. If the app published `public/js/components/client-side-uploader.js`, publish it again: `php artisan vendor:publish --tag=laravolt-media-assets --force`.
  4. Rewrite any dropdown `query` template that uses a conversion other than `%s`.
- **File uploads use FilePond (8.3.0–8.3.2).** `form()->uploader()` is a FilePond field with drag and drop, progress, previews and checks before upload, and `form()->filepond()` loads the FilePond shipped with Laravolt. See [File uploads](/forms/uploader). The proprietary Fileuploader and the pre-v8 jQuery bundles that carried it are gone from `assets.zip`.
- **Faster pages (8.3.1).** Permission checks, the sidebar and the topbar do less work per request: VoltProcure pages are 1.17x to 1.36x faster.

## Laravolt 8.2

- **8.2.1 is a security release. Upgrade now.** Before 8.2.1, the media endpoints deleted any media record by id without checking who asked, even for visitors who were not logged in. Now a user may delete only media they own, and anything else needs your app's `delete` ability for the media model. Laravolt 7 is no longer maintained and will not get this fix, so upgrade to `laravolt/laravolt:^8.2.1`. [Release notes](https://github.com/laravolt/laravolt/releases/tag/v8.2.1).
- **`<x-volt-media-preview>`** shows an uploaded file with the browser's native viewer: images, PDF, video and audio. Other files get a download link.

```blade
<x-volt-media-preview :media="$post->getFirstMedia('attachments')" />
<x-volt-media-preview src="/storage/report.pdf" height="800px" />
```

- Guest uploads work again, and validation errors on the client-upload endpoints return 422 instead of 500.
- **Tables on phones (8.2.2–8.2.4).**
  - Cards follow the app's light or dark theme.
  - Badges and coloured values keep their colours.
  - Values line up across rows.
  - `@basictable*` directives accept an options array.

  See [Tables on phones](/ui-foundation/tables#tables-on-phones). In a `local` environment that already has `public/laravolt`, run `php artisan laravolt:extract-assets` once to get the new CSS.

## Laravolt 8.1

Released 31 October 2026. [Release notes](https://github.com/laravolt/laravolt/releases/tag/v8.1.0).

- **Preline UI 5.0 and Tailwind CSS 4.3.** The bundled CSS is now built from source in the repository and checked in CI, so `main.min.css` always matches its sources. Classes used by Laravolt's own views that were missing from the old prebuilt CSS now work: hover states, `dark:` variants, tooltip arrows, and more.
- **The menu works without the default sidebar.** Config menus and `laravolt.menu.builder` callbacks are loaded when the menu is read, so `app('laravolt.menu.sidebar')->allMenu()` works in any layout, including one that replaces `laravolt::menu.sidebar`.
- **Fixes:** `/platform/components` no longer returns 500, and the permissions page writes only changed rows.

Upgrade with `composer update laravolt/laravolt`. In a `local` environment that already has `public/laravolt`, run `php artisan laravolt:extract-assets` once to get the new CSS.

## Laravolt 8.0

- **Requirements:** PHP 8.3+ and Laravel 12.68+ or 13.29+. Laravel 11 is no longer supported. The floors exclude framework versions affected by CVE-2026-114509.
- **Leaner install:** `laravel/octane`, `barryvdh/laravel-dompdf`, `barryvdh/laravel-debugbar` and `spatie/laravel-web-tinker` are no longer installed with Laravolt. Require them yourself if your app uses them.
- **8.0.1: safe for Octane and persistent caches.** In production with a file, database or redis cache, every page after the first used to return 500 on Laravel 13. Under Octane the sidebar grew on every request. Both are fixed. Use 8.0.1 or later in production.
- **laravolt/avatar 8.0.1** fixes the same class of cache bug for avatars.

### Upgrading from v7

1. Make sure the app runs on PHP 8.3+ and Laravel 12.68+ or 13.29+.
2. If you use them, require `laravel/octane`, `barryvdh/laravel-dompdf`, `barryvdh/laravel-debugbar` or `spatie/laravel-web-tinker` directly.
3. `composer require laravolt/laravolt:^8.1`

There are no API changes between v7 and v8, so application code keeps working.

---

## Laravolt 7

Laravolt 7 is the biggest release in the platform's history: a complete UI overhaul from Fomantic UI to Preline UI + Tailwind CSS, a smarter Thunderclap generator, and a foundation modernized for the latest Laravel and PHP.

---

### Highlights

{% quick-links %}

{% quick-link title="Preline UI + Tailwind CSS" icon="theming" href="/ui-components" description="Every component rewritten on Preline UI v3 with dark mode support out of the box." /%}

{% quick-link title="Smarter Thunderclap" icon="plugins" href="/thunderclap" description="Generated modules ship with FormRequest validation and a unified permission gate." /%}

{% quick-link title="Installation" icon="installation" href="/installation" description="Start a fresh project with the Laravel starter kit." /%}

{% /quick-links %}

### A New UI Foundation: Preline UI + Tailwind CSS

Laravolt 6 and earlier were built on Fomantic UI. Version 7 replaces it entirely with [Preline UI](https://preline.co) v3 on top of Tailwind CSS:

- **All `<x-volt-*>` components rewritten** — Alert, Button, Modal, Dropdown, Switch, Input, Table, Card, Panel, Badge, and more now use Preline UI patterns and Tailwind utility classes.
- **Dark mode everywhere** — components support dark mode via Tailwind `dark:` variants.
- **New components** — `<x-volt-time-picker>` and `<x-volt-advanced-datepicker>` (with range selection, min/max constraints, and custom formats).
- **Richer variants** — buttons gain `soft`, `outline`, `ghost`, `link`, and `warning` variants, `2xs`/`xs` sizes, loading spinners, and pill shapes; modals gain header/footer slots, `centered`, `scrollable`, and `static` options.
- **Floating UI positioning** — modals and dropdowns now position with Floating UI instead of Popper.js.
- **Zero Fomantic leakage** — an automated regression test scans published views to guarantee no legacy `ui *` classes remain.

Suitable's `Label` column now renders a Preline pill badge instead of a Fomantic `ui label`. Existing `addClass()`, `addClassIf()`, and `map()` calls keep working — pass Tailwind utilities for custom palettes.

### Smarter Code Generation

Thunderclap-generated CRUD modules are now production-ready by default:

- **FormRequest-backed forms** — `Requests/Store.php` and `Requests/Update.php` extend Laravel's `FormRequest`, and controllers typehint them. Validation lives where it belongs.
- **One permission gate per module** — generated routes and sidebar menus share a single `modules.<module-name>.view` permission, enforced via `can:` middleware. Override per module in `config/{module-name}.php`: a string for a module-wide gate, `false` for open access, or an array for OR-checks.
- **Passing tests out of the box** — the generated test stub seeds an admin role with a wildcard `*` permission so CRUD tests pass under the new gate.

### Modernized Foundation

- **Latest Laravel and PHP** — the official [starter kit](https://github.com/laravolt/laravel-starter-kit) ships on Laravel 13 with PHP 8.5.
- **Docker templates** — the starter kit includes ready-to-use Docker templates for development and production.
- **Hardened permission cache** — stale serialized permission values are detected and recovered automatically.
- **Font Awesome 5 icons** — rendered through Blade Icons (`<x-volt-icon name="shield"/>`).

### Coming from v6?

Laravolt 7 is a major release with breaking changes, and there is no in-place upgrade path from v6. The recommended approach is to start a fresh v7 application from the [starter kit](https://github.com/laravolt/laravel-starter-kit) — if your v6 application was built with modular Thunderclap, you can then move your modules over one by one.

{% callout type="note" title="Staying on v6?" %}
Version 6 documentation remains available under the v6 section. New features land in the current version only.
{% /callout %}
