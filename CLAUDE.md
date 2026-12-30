# CLAUDE.md

Guidance for Claude Code in this repository. **This file is a living log of the project's key changes** (see "Documentation rules").

## What this project is

An inventory system for tracking material assets, built around the MVO role (Ukrainian "матеріально відповідальна особа", the person financially responsible for assets). Stack: **Laravel 13 / PHP 8.3 + Filament 5** (admin panel at `/admin`). The UI is in Ukrainian (`APP_LOCALE=uk`). The core entity is `Asset`, surrounded by reference tables, movement documents and user roles.

Stack: Laravel 13, Filament 5, PhpSpreadsheet 5 (xlsx parsing), Vite 8 + Tailwind 4 (Filament theme), PHPUnit 12, Pint. Queues and sessions use the `database` driver.

**Environments and DB:** development is done locally on **SQLite**; production runs **MySQL** (`.env.example` contains the MySQL settings, DB `inventory_db`). Tests use SQLite `:memory:`. Code and migrations must therefore work on both engines: avoid engine-specific SQL (raw queries, `JSON` functions, `ENUM`, SQLite `ALTER` quirks) and verify migrations on both before deploying.

See also: [README.md](README.md) — a cheat sheet of Filament patterns, decisions taken and their rationale (Russian/Ukrainian). Before any non-trivial change, check whether the decision is already described there.

## Commands

```bash
composer setup        # install, .env, key:generate, migrate, npm install, build, hooks, playwright browser
composer dev          # serve + queue:listen + vite (concurrently)
composer test         # config:clear + php artisan test
php artisan test --filter=Name
vendor/bin/pint       # code formatting
php artisan assets:match-statement {file.csv}   # one-off parser for an inventory statement

npm run lint          # ESLint (JS)
npm run build         # frontend build (required before e2e)
npm run test:e2e      # Playwright e2e (chromium)
npm run test:e2e:ui   # Playwright in UI mode (for debugging)
npm run hooks:install # enable git hooks (core.hooksPath = .githooks)
```

Exports/imports run through the queue — a running `queue:listen` is needed to verify them (included in `composer dev`).

**PHP is not on PATH on this machine** (it lives in Laragon: `C:\laragon\bin\php\...`). In scripts and hooks use the wrapper `node scripts/php.mjs <args>` (looks for PHP in PATH → `PHP_BINARY` → Laragon), e.g. `node scripts/php.mjs artisan test`.

## Quality checks (pre-commit)

**Never run tests against a real database.** If `bootstrap/cache/config.php` exists, Laravel ignores `phpunit.xml` and the e2e environment and uses `.env` — `RefreshDatabase` / `migrate:fresh` would wipe that database. `tests/TestCase.php` and the e2e scripts now abort in that case; fix it with `php artisan config:clear` (the pre-commit hook and `composer test` do it automatically). Do not cache the config on a machine where you run tests.

The git hook `.githooks/pre-commit` (enabled by `npm run hooks:install`, also part of `composer setup`) first clears the config cache and then **blocks the commit** if any step fails:

1. **Pint** `--test` — only on changed (staged) PHP files. The repo has ~45 older files with style violations, so the whole project is not checked; fix them together with `vendor/bin/pint` in a separate commit.
2. **ESLint** (`eslint.config.js`).
3. **PHPUnit** (`php artisan test`).
4. **`npm run build`** — the frontend must build.
5. **Playwright e2e** (`tests/e2e`) — the mandatory frontend check.

Bypass only as a last resort: `git commit --no-verify`.

### Playwright e2e

- Config: `playwright.config.js`; tests: `tests/e2e/*.spec.js` (currently smoke tests: login page, wrong password, every `/admin/*` section opens without 5xx or JS errors, the seeded asset is listed).
- A separate SQLite database `database/e2e.sqlite` (git-ignored) is recreated from scratch on every run (`migrate:fresh --seeder=E2ESeeder`), so working data is never touched. Data comes from `database/seeders/E2ESeeder.php`: admin `admin@e2e.test` and editor `editor@e2e.test` (password `password` for both), the main asset `E2E Тестовий актив` with documents, and an "own" (`E2E Свій <status>`) and a "foreign" (`E2E Чужий <status>`) asset for every status. The assets list is paginated by 5 and sorted by creation date, so find rows with `searchTable()` from `tests/e2e/helpers.js`.
- Server: built-in `php -S` via `scripts/e2e-server.mjs` on port 8001 (`E2E_PORT`); it is single-threaded, hence `workers: 1`. Login happens once in `tests/e2e/global-setup.js` (storageState for admin and editor: `ADMIN_STATE`, `EDITOR_STATE`).
- Requires a built frontend (`public/build`) and the browser: `npm run e2e:install`. `.npmrc` has `ignore-scripts=true`, so nothing runs automatically on `npm install`.
- New panel page/resource → add it to `PAGES` in `smoke.spec.js`; new scenarios that need data → extend `E2ESeeder`.

## Architecture

### Data model (`app/Models`)

- `Asset` — name, inventory_number, serial_number, year, notes, `status` (enum `AssetStatus`); relations: `location`, `type` (`AssetType`), `custodian` (Employee — the responsible person, MVO), `holder` (Employee — the actual holder), `incomings`, `transfers`, `writeOffs`.
- `AssetIncoming` (receipt), `AssetTransfer` (transfer to a `Department`), `AssetWriteOff` (write-off) — asset movement documents; **two-phase**: creating one starts the process, filling `completed_at` finishes it and changes the asset status.
- `Employee` (status: `EmployeeStatus`), `User` (role: `UserRole`, linked via `employee_id`), `Location`, `AssetType`, `Department` — reference data / personnel.
- Models use the `#[Fillable([...])]` attribute (Laravel 13 style); casts are defined via the `casts()` method.

### Enums (`app/Enums`)

`AssetStatus` (9 states: balance, transferring, transferred, lost, written_off, not_put_in_to_operation, writing_off, capitalize, repair), `IncomingType` (new / already_in_use), `EmployeeStatus`, `UserRole` (admin / editor / viewer). All except `UserRole` implement `HasLabel`/`HasColor`; labels are in Ukrainian.

### Roles and access

- **admin** — full access, creates assets, sees all 9 statuses, the only role that can import.
- **editor** — works only with assets where `custodian_id === user->employee_id` (row-level scoping via `getEloquentQuery()` in resources + Policy); forms offer only 4 "simple" statuses (balance, not_put_in_to_operation, repair, lost).
- **viewer** — read-only.
- Every model has a Policy in `app/Policies`. Movement documents are scoped through `Asset`. New model/resource = new Policy + scoping.

### Filament (`app/Filament`)

- Panel: `app/Providers/Filament/AdminPanelProvider.php` (id `admin`, brand "MVO", navigation groups: Облік майна / Довідники / Персонал / Адміністрування, database notifications polled every 30s, global non-native `DatePicker` with `uk` locale, "create another" disabled).
- Resource layout: `Resources/<Name>/{Resource, Pages, Schemas (Form/Infolist), Tables, RelationManagers}`. Resources and widgets are auto-discovered.
- `Concerns/RedirectsAfterSave` — trait for Edit pages: after saving, redirect to View (if the resource has one), otherwise to index.
- `ViewAsset` / `AssetInfolist`: the page heading is the asset name (subheading `№ <inventory number>`), so the infolist does not repeat the name; the root schema is one column (`columns(1)`) — with the default two columns the sections sit side by side. The header is one `Section` with two `Group` columns (equal height); do not use `Flex` with two sections there, their heights differ. Short facts use inline labels; full-width long text entries (`columnSpanFull`) must set `inlineLabel(false)`.
- Relation managers on `Asset`: Incomings, Transfers, WriteOffs (tab badge = record count, custom empty states, not lazy); on `Employee`: AssetsHolder. Read-only on View pages via `isReadOnly()`.
- `AssetIncomingForm` mixes `Asset` + `AssetIncoming` fields: creation goes through a custom `handleRecordCreation()`, while `EditAssetIncoming` overrides `form()` (only `AssetIncoming` fields) and has an `afterSave()` with the completion logic.
- `AssetComponent` (kind `ComponentKind`, serial, description, location, holder, `is_working`) — a unit of a workstation asset (type "Робоча станція"); managed on the station card (relation manager), listed in `AssetComponentResource`; policy inherits the station's access.
- Dashboard: custom page `app/Filament/Pages/Dashboard.php` ("Огляд майна"); the widget list and order live in its `getWidgets()` (not in the panel). Widgets: `StatsOverview`, `AssetActivityChart` (6 months), `AssetStatusChart`, `AssetsNeedingAction` (queue of assets that need action; the only widget scoped by role).
- `Exports/AssetExporter` — asynchronous Excel export; `Imports/AssetImporter` — Filament Importer (logic in `resolveRecord()`, admin only; its button in `ListAssets` is currently commented out).

### xlsx import services (`app/Services`)

They parse real documents by fixed cell coordinates / marker texts, so they are very sensitive to the file layout:

- `IncomingDocumentImporter` — detects the document type (`НАКЛАДНА` in A9 → incoming; `Акт внутрішнього переміщення` in A7 → transfer) and parses rows (incoming from row 21, transfer from row 16). Called from `ListAssetIncomings`.
- `AssetActivationImporter` — "Акт введення в експлуатацію" (commissioning act): finds blocks and their boundaries (header / "Всього:" / "Проведено огляд"), reads inventory number (A), quantity (D), serial number (AL); activates assets. Called from `ListAssets`.

## Conventions

- Asset names can be very long (several paragraphs). In headings and compact widgets use `$asset->short_name` (max 4 words), never `name`; the full name belongs on the view card.
- **CLAUDE.md is written exclusively in English, and so are all future edits to it.** Replies to the user are in the language the user writes in.
- UI texts, labels and business-logic comments in the application code are in Ukrainian.
- Asset status changes automatically through page lifecycle hooks (Create/Edit), not manually — do not break this link.
- Reference data is **not auto-created** during import (avoids duplicates); "dirty" rows are only those with an empty `name` or an unresolvable `status`.
- Formatting — Pint (run it only on the files you changed: a run on a whole folder reformats unrelated old files); tests — PHPUnit in `tests/Feature` and `tests/Unit`, e2e in `tests/e2e`.
- Dashboard layout: charts are in two equal columns from `xl`; below `md` the queue goes right after the stat tiles and before the charts (CSS `order` in `theme.css`). Keep chart card headers to one description line so the cards stay the same height.

## Plans

Implementation plans live in `docs/` as `plan-{name}.md`. Current plans:

- [docs/plan-design-review.md](docs/plan-design-review.md) — redesign of the "Огляд майна" dashboard and the asset view card (steps 0–8).
- [docs/plan-workstation-components.md](docs/plan-workstation-components.md) — components of the "Рабочая станція" asset (monitors, PC, printer, keyboard, mouse, UPS), phases 1–4.

Typical flow for a new feature: `/prd <feature>` → `docs/prd-{slug}.md`, then `/to-plan <feature>` → `docs/plan-{slug}.md` (phases), then the phases are executed on the owner's command.

Feature descriptions (PRD) live next to the plans as `docs/prd-{slug}.md` and are created with the `prd` skill (`/prd <feature>`): they say **what and why**, a plan (`docs/plan-{name}.md`) then says in which steps it is built. Write the PRD first when a feature has to be described before implementation.

How to work with plans:

- Look into `docs/` for `plan-*.md` files. A plan or step is implemented only if it is marked `[x]`; anything marked `[ ]` is not done yet.
- **Do not start an unimplemented plan on your own.** Execute it only when the user commands it (e.g. "do step 1", "continue the plan"). Execute exactly the requested step(s), one step = one commit.
- After finishing a step, mark it in the plan file: tick it in the "Progress" list and update the step's `Статус` line (`[x]`, date, commit subject — not the hash, which is unknown before the commit). Add a change log entry here as usual.
- If a step turns out to be wrong or needs changes, update the plan file first and tell the user.

## Known issues / TODO

- No duplicate protection when re-importing Assets (open question about an empty `serial_number`).
- PHPUnit covers factories/seeder, the asset view page, the history relation managers and the dashboard (page + all four widgets); there are still no tests for policies, forms, create/edit pages, imports/exports or the xlsx services. The frontend is covered by Playwright (smoke, asset card, dashboard, queue, layout at 1440/1024/390).
- ~45 PHP files do not conform to Pint (only changed files are checked in pre-commit).
- `User::canAccessPanel()` returns `true` for everyone.
- `DatabaseSeeder` only creates a test user.
- The year is still formatted with a thousands separator ("2 024") in the `AssetsHolderRelationManager` table on the employee page (fixed only on the asset card).
- On a phone the dashboard queue hides the inventory number and custodian columns and the "Очікує" column scrolls inside the card; the stat tiles and the queue use the hardcoded warehouses / global numbers by decision.

## Documentation rules

All key project changes are documented here. After every significant change (new model/migration/resource, role or access change, new business logic, import/export, dependencies, infrastructure) Claude **adds an entry to the "Change log"** below and, if needed, updates the relevant sections above. Minor edits (styles, texts, indentation) are not logged.

**Language: everything in this file is written in English only**, including all future edits and log entries.

Entry format: `- YYYY-MM-DD — what changed and why (key files)`. Newest entries on top.

## Change log

- 2026-12-30 — The warehouse `Склад-327` is now called `Склад`: dashboard tiles (`StatsOverview::WAREHOUSES`, shared with the components tiles), the default location of the incoming-document import, `E2ESeeder` and tests. The location must exist under exactly this name.
- 2026-11-11 — Workstation components plan, phase 4 (roles and integrity): `AssetComponentPolicy` follows the station — admin everything, editor only components of stations where he is the custodian (`custodian_id === employee_id`), viewer read-only; the general list is scoped for editor in `AssetComponentResource::getEloquentQuery()`. Deleting a station deletes its components (FK cascade); changing the station's category keeps the components linked (they stay in the general list). The migration was verified on SQLite (tests) and on the local MySQL. `E2ESeeder`: viewer `viewer@e2e.test` (`VIEWER_STATE`), editor's own station `E2E Станція редактора` with one monitor (+1 "на балансі": 11). A viewer sees the components block without tabs (it has no other histories). Tests: `AssetComponentsAccessTest`, `components.spec.js`. All phases of `docs/plan-workstation-components.md` are done.
- 2026-11-11 — Workstation components plan, phase 3: list-only resource `AssetComponentResource` (menu "Облік майна → Комплектуючі", `/admin/asset-components`): all units of all stations, filter by kind, search by serial / description / station inventory number, columns kind, serial, description, holder and location (own or "як у станції"), working flag, kit inventory number and station; a row opens the station card; units are created/edited only on the station card (`canCreate()` is false). Added to `PAGES` in `smoke.spec.js`. Tests: `AssetComponentsListTest`, `components.spec.js`.
- 2026-11-11 — Workstation components plan, phase 2: block "Склад станції" on the workstation card (`AssetInfolist`, Blade view `resources/views/filament/assets/composition.blade.php`, data from `Asset::compositionByKind()` — kinds in `ComponentKind` order, empty kinds skipped); a unit with no own location/holder shows the station's ("як у станції", `AssetComponent::effectiveLocationName()/effectiveHolderName()`); editing one unit (the existing relation-manager edit action) is covered as independent from the others. Blade note: do not name a loop variable `$component` inside Filament components. Tests: `AssetCompositionTest`, `components.spec.js`.
- 2026-11-11 — Asset stat tiles "Наявність на складах" now also include the asset types `ДБЖ` and `БФП` (six tiles: 2 per row on phones, 3x2 from md, one row from xl); the types must exist in the catalogue under exactly these names, otherwise the tile shows "0 шт". Tests: `StatsOverviewTest`, `dashboard.spec.js`, `layout.spec.js`.
- 2026-11-11 — Workstation components plan, phase 5 (added to the plan on request): dashboard block "Комплектуючі на складах" (`ComponentsStockOverview`, sort 2, one grouped query) with five tiles — ПК, Монітор, Ноутбук, ДБЖ, Принтер (комплектуючі) — counting components located on Склад-327/Склад-915 regardless of the working flag; asset tiles are unchanged. New kind `ComponentKind::LAPTOP`; later widgets' `$sort` shifted to 3/4/5. `E2ESeeder` got 1 broken monitor (Склад-915) and 2 UPS (Склад-327) for the station. Tests: `ComponentsStockOverviewTest`, `dashboard.spec.js`.
- 2026-11-11 — Workstation components plan, phase 1 (tracer bullet): table `asset_components` (kind, serial, description, location, holder, `is_working`), model `AssetComponent` + factory, enum `ComponentKind` (monitor, pc, printer, keyboard, mouse, ups), `AssetComponentPolicy` (admin only until phase 4), relation manager `ComponentsRelationManager` ("Комплектуючі" tab on the asset card, not read-only on the view page), shown only when `Asset::isWorkstation()` (type name `AssetType::WORKSTATION_NAME` = "Робоча станція"). `E2ESeeder` got a workstation asset (+1 "на балансі" in the status chart: 10). Tests: `AssetComponentsTest`, `tests/e2e/components.spec.js`.
- 2026-11-11 — Added `docs/plan-workstation-components.md`: 4-phase plan (tracer bullet, composition by kind, general list, roles and integrity) for workstation components; none implemented yet.
- 2026-11-11 — Added `docs/prd-workstation-components.md`: PRD for tracking separate components (monitors, PC, printer, keyboard, mouse, UPS) of a workstation asset with serial, holder, location and working state; not implemented yet.
- 2026-11-11 — `README.md` brought in line with the project: added the project overview, quick start, checks/tests and documentation map; new cheat-sheet patterns 10-16 (short asset name, dashboard page, role-scoped queue widget, charts, history tabs, theme CSS scoping, tests and the DB-safety lesson); the status section, the dashboard sections and the known issues were rewritten to the current state; the xlsx document imports (`IncomingDocumentImporter`, `AssetActivationImporter`) are documented; the removed `NotIntroducedAssets` widget is no longer described as current.
- 2026-11-11 — `to-plan` skill: testing after every phase is mandatory — each phase has a "Тесты" block (Playwright when the frontend is touched, PHPUnit when logic is touched, both when both), new tests must fail without the change, and a phase is done only when the whole pre-commit check passes.
- 2026-11-11 — Added the project skill `to-plan` (`.agents/skills/to-plan/SKILL.md`, `/to-plan [feature]`): turns an unfinished `docs/prd-{slug}.md` into `docs/plan-{slug}.md` — phases (the first is a Tracer Bullet, at most 5 tasks each, each phase stoppable and with a verifiable "done when"), every PRD acceptance criterion covered (numbered C1..Cn, coverage table), nothing added that the PRD does not ask for; asks clarifying questions first when the PRD is ambiguous.
- 2026-11-11 — Added the project skill `prd` (`.agents/skills/prd/SKILL.md`, available as `/prd <feature>` through the `.claude/skills` junction): writes a short PRD to `docs/prd-{slug}.md` (title, date, goal, user scenarios, scope, out of scope, technical constraints, verifiable acceptance criteria) before a feature is implemented, and asks clarifying questions first when the description is short.
- 2026-11-11 — Plan step 8 (responsive check and wrap-up): verified the dashboard and the asset card at 1440 / 1024 / 390 px (no page-level horizontal scroll; tables scroll inside their cards). Fixes found by the check: stat tiles 2x2 on phones (`StatsOverview::$columns`), the queue is placed right after the tiles and before the charts below `md` (CSS `order` in `theme.css`), history tabs fit a phone (smaller tab padding), long status labels of the status chart are wrapped into two lines (`AssetStatusChart::wrapLabel`, smaller axis font), the queue hides the inventory number column on phones. Tests: `tests/e2e/layout.spec.js`, `AssetStatusChartTest`. All steps of `docs/plan-design-review.md` are done.
- 2026-11-11 — Queue ordering: `AssetsNeedingAction` is ordered by urgency group first (`PRIORITY_GROUPS`: 1. transferring + writing off, 2. lost, 3. not put into operation, 4. repair), then by waiting time (oldest `updated_at` first) inside a group. The group rank is a portable `CASE` expression (SQLite and MySQL). Repair was not mentioned by the owner and is placed last. Tests in `AssetsNeedingActionTest` and `needs-attention.spec.js`.
- 2026-11-11 — Plan step 7 (queue): new widget `AssetsNeedingAction` ("Потребує уваги", full width, last on the dashboard) lists assets in the statuses that need action (`STATUSES`: not put into operation, transferring, writing off, repair, lost). It is the only dashboard widget scoped by role: the query is `AssetResource::getEloquentQuery()`, so an editor sees only their own assets. Columns: monospace copyable inventory number, name via `short_name`, status badge, custodian (from `md`), "Очікує" (`updated_at` relative); urgency group first (transfer/write-off, lost, not introduced, repair), then longest-waiting; 5 rows per page; a row opens the asset card; empty state "Усе в порядку". The dead `NotIntroducedAssets` widget was deleted. E2E global setup now also saves an editor session (`EDITOR_STATE`). Tests: `AssetsNeedingActionTest`, `needs-attention.spec.js`, `DashboardPageTest`.
- 2026-11-11 — Status chart track = the biggest group instead of the total number of assets (the dominant "на балансі" made the other statuses hairlines): the biggest pill is full, the others are compared to it; the x scale ends at the biggest group; `minBarLength` keeps even one asset visible. Track dataset label is "Найбільша група".
- 2026-11-11 — Step 6 follow-up (chart look): status bars are thin fully rounded "pills" over a light full-width track (second dataset "Усього" = total number of assets, `grouped: false`, track color `AssetStatusChart::TRACK_COLOR`), x axis hidden and ending exactly at the total, tooltip off (counts are in the labels); data and options share one query. Both dashboard charts now have a one-line description and `.fi-wi-chart > .fi-section { height: 100% }` in `theme.css`, so the two cards always have the same height. Tests: `AssetStatusChartTest`, `dashboard.spec.js`.
- 2026-11-11 — Plan step 6 (status chart): `AssetStatusChart` is a horizontal bar chart (no legend, whole-number axis), sorted from the biggest group, the count is part of each label ("на балансі — 9"), one query. Colors come from the enum: `AssetStatus::getChartColor()` translates the badge color name from `getColor()` through `AssetStatus::CHART_COLORS`, so a status looks the same on the chart and in its badge (the hardcoded hex map in the widget is gone; "списано" is now gray like its badge). Layout change: on `xl` the dashboard has 2 columns and both charts take half of the width each (labels were cut off in a third). Tests: `AssetStatusChartTest`, `AssetStatusChartColorTest`, `dashboard.spec.js`, `DashboardPageTest`.
- 2026-11-11 — Plan step 5 (activity chart): `AssetActivityChart` is a line chart (straight segments) with a whole-number Y axis starting at 0, a description saying that documents (not assets) are counted, series "Надходження" / "Передачі"; 6 calendar months ending with the current one; two queries instead of twelve (`whereDate` range + grouping by month in PHP, so it behaves the same on SQLite and MySQL). Tests: `AssetActivityChartTest`, `dashboard.spec.js`.
- 2026-11-11 — Plan step 4 (warehouse tiles): `StatsOverview` keeps the hardcoded types/warehouses and global (unscoped) numbers, but now loads all tiles with one grouped query, shows a heading and a description of what is counted, always renders the four tiles in a fixed order (`TYPES`) with `0 шт` for missing ones; polling disabled on both chart widgets as well (they polled every 5s). Tests: `StatsOverviewTest`, `dashboard.spec.js`.
- 2026-11-11 — Safety: a cached config (`bootstrap/cache/config.php`) makes Laravel ignore environment variables, so PHPUnit (`RefreshDatabase`) and the e2e setup (`migrate:fresh`) ran against the `.env` database (local MySQL `inventory_db`) and wiped it. Added guards: `tests/TestCase.php` refuses to run unless the app uses in-memory SQLite; `assertE2eDatabase()` (`scripts/e2e-env.mjs`) is called by `scripts/e2e-server.mjs` and `tests/e2e/global-setup.js`; the pre-commit hook runs `config:clear` first (step 0).
- 2026-11-11 — Plan step 3 (dashboard page): new `AppFilamentPagesDashboard` ("Огляд майна" title and menu label) replaces the stock Filament dashboard (registered in `AdminPanelProvider`, panel-level `->widgets([...])` list removed); explicit widget order (`StatsOverview` → `AssetActivityChart` → `AssetStatusChart`), responsive columns (1 / 2 from `md`; later changed to 2 on `xl` too, see step 6), unique `$sort` values (1/2/3), `StatsOverview` no longer polls every 5s and spans the full width. Tests: `tests/Feature/Filament/DashboardPageTest.php`, `tests/e2e/dashboard.spec.js`.
- 2026-11-11 — Plan step 2 (history tabs): relation managers on `Asset` show a record counter in the tab badge (hidden at 0), a Ukrainian empty state (icon + heading + description) instead of the English default, Ukrainian `$modelLabel`/`$pluralModelLabel` (fixes the English `aria-label`), and `$isLazy = false` (a lazy block stayed an empty white area until scrolled into view). Tests: `tests/Feature/Filament/AssetHistoryTabsTest.php`, `asset-card.spec.js`.
- 2026-11-11 — Asset view card: long full-width entries ("Повна назва", "Примітки") use `inlineLabel(false)` (label above the value); with inline labels Filament gives the label a third of the row, which pushed the value far to the right. Test in `asset-card.spec.js`.
- 2026-11-11 — Long asset names: `Asset::short_name` accessor (whitespace/paragraphs squished, max 4 words, hard cap 60 chars, `…` suffix); the asset view heading uses it, the full name is shown as "Повна назва" in the infolist (3-line clamp + tooltip). `E2ESeeder` got an asset with a long multi-paragraph name (id 2, `LONG_NAME_ASSET_ID`). Tests: `AssetShortNameTest` (unit), `ViewAssetTest`, `asset-card.spec.js`.
- 2026-11-11 — Step 1 follow-up after review: the "single frame" rule in `resources/css/filament/admin/theme.css` (tabs + table in one bordered container) is now scoped to list pages (`.fi-resource-list-records-page`); on view pages it wrapped all infolist cards into one big card. On view pages only the relation-manager block (tabs + table) is a separate card. The asset header is a single `Section` with two `Group` columns instead of two `Flex` cards of different height. Tests added to `tests/e2e/asset-card.spec.js` (page grid has no border, history block is its own card, list page keeps its single frame).
- 2026-11-11 — Plan step 1 (asset view card): `ViewAsset` heading = asset name, subheading = `№ <inventory number>`; `AssetInfolist` rebuilt as a single-column schema: two-zone `Flex` header (copyable monospace inventory number + large status badge | location, type, year with inline labels), "Відповідальність та ідентифікація" section (inline labels, 2 columns from `lg`), collapsed "Службова інформація" (relative timestamps with full-date tooltip); year no longer formatted with a thousands separator; placeholders kept only for custodian/holder/serial/notes. Tests: `tests/Feature/Filament/ViewAssetTest.php`, `tests/e2e/asset-card.spec.js`.
- 2026-11-11 — Plan step 0 (test foundation): `HasFactory` on all domain models; factories for Employee, Location, AssetType, Department, Asset (`status()`, `custodian()`, `heldBy()` states), AssetIncoming, AssetTransfer, AssetWriteOff (`completed()` states) and role states on `UserFactory` (`admin()`, `editor($employee)`, `viewer()`); `E2ESeeder` now seeds admin + editor, the dashboard stat-tile types/warehouses, the main asset with documents and an own/foreign asset for every status; new tests `FactoriesTest`, `E2ESeederTest` (PHPUnit) and `seed-data.spec.js` (editor sees only own assets); `smoke.spec.js` finds the asset through the table search (list is paginated by 5); installed the `laravel-filament-v5` skill.
- 2026-11-11 — Added `docs/plan-design-review.md` (dashboard + asset card redesign plan, steps 0–8, none implemented yet) and a "Plans" section here describing how plans are tracked and executed on command.
- 2026-11-11 — Installed the third-party skill `laravel:code-review-requests` (from `jpcaparas/superpowers-laravel`, via `npx skills add`) into `.agents/skills/laravel-code-review-requests`; it is available through the `.claude/skills` junction and recorded in `skills-lock.json`.
- 2026-11-11 — Translated CLAUDE.md into English and made English the mandatory language for this file and all future edits (replies to the user stay in the user's language).
- 2026-11-11 — Added Playwright (`@playwright/test`, chromium) with e2e smoke tests of the panel (`tests/e2e`, `playwright.config.js`, `E2ESeeder`, separate DB `database/e2e.sqlite`); ESLint (`eslint.config.js`); pre-commit hook `.githooks/pre-commit` (Pint on staged files → ESLint → PHPUnit → vite build → Playwright), enabled via `npm run hooks:install` (also in `composer setup`); `scripts/php.mjs` wrapper to locate PHP (Laragon, not on PATH).
- 2026-11-11 — Project skills live in `.agents/skills` (`filament-pro`, `laravel-best-practices`, `laravel-filament-v5-ui-ux`, `ui-craft-dense-dashboard`); a directory junction `.claude/skills` → `.agents/skills` was added for Claude Code (a real symlink could not be created on Windows without admin rights; on a new machine recreate with `New-Item -ItemType Junction -Path .claude\skills -Target <abs>\.agents\skills`).
- 2026-11-11 — Documented environments: local development on SQLite, production on MySQL (migrations/queries must be compatible with both).
- 2026-11-11 — Created CLAUDE.md: project analysis, architecture, roles, commands, log-keeping rules.
- Earlier (from git history): added `AssetActivationImporter` (commissioning-act import); widgets `AssetActivityChart` and `AssetStatusChart`; xlsx import of incoming documents (waybill + transfer act) via `IncomingDocumentImporter`; Policies for `AssetType` and `Location`; assets table filters (searchable, preload, modal layout); titles and hidden date columns in the Incomings/Transfers/WriteOffs relation managers; asynchronous asset export + database notifications; Filament Importer for assets; roles, row-level scoping and Policies; two-phase movement documents (receipt/transfer/write-off).
