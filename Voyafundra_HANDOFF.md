# Voyafundra — Full Development Handoff to Claude

> **Repository-verified snapshot:** 2026-12-02, production `main` commit `7b3b637c58371d35ebf18ee06aad4187c67f8793`.
> **Purpose:** Transfer the complete current source and decisions without changing the deployed application.
> **Security:** The one browser Supabase publishable key is REDACTED in the embedded `supabase-conf.js`. No passwords, tokens, service-role keys or private trip/expense records are included.
> **Completeness:** Appendix A below embeds the full bytes of every UTF-8 source/config/test/docs file from this exact Git commit (43 text files). Three PNG image assets are listed by path, Git blob SHA and direct repository link; binary bytes cannot usefully be pasted as Markdown source.

## 1. Website Identity, Stack & Hosting

### Identity, audience, and scope
- **Canonical name:** Voyafundra (earlier project name **TravelVault**, which remains the GitHub/Vercel project identifier and a few code comments).
- **Purpose:** Personal, authenticated travel trip planning, budgeting, goal savings, multi-saver contributions, manually purchased USD savings, flight/stay cost comparisons, expense tracking, booking and itinerary records, checklists, countdowns, completed-trip history, downloadable reports and backups.
- **Audience:** Individual travelers and people coordinating their own travel savings. Multiple savers can be represented within one trip, but **not** as separate collaborative Supabase users with shared permissions.
- **GitHub repository:** https://github.com/Deftcryo11/travelvault .
- **Production branch / exact working baseline:** `main` @ `7b3b637c58371d35ebf18ee06aad4187c67f8793` (merged PR #6, 2026-11-13).
- **Development/testing branch:** `beta-testing` (sync it with the newest `main` before beginning any new work; its history predates the merge commit).
- **Handoff-only branch:** `docs/claude-handoff-2026-12-02`; do not deploy or merge this documentation branch.
- **Live production:** https://travelvault-ten.vercel.app/ (also https://travelvault-vaanuva.vercel.app/ ).
- **Beta preview:** https://travelvault-git-beta-testing-vaanuva.vercel.app/ .
- **Hosting:** Vercel Git integration; project name `travelvault`, project ID `prj_M20fqcXh2F8V9bg7QkFUxDzEcqyV`, Vercel team `vaanuva`.
- **Production verification on 2026-12-02:** production alias is READY and serves commit `7b3b637c`; GitHub Actions passed on that commit (97 tests, zero failures at release).

### Exact observed technology
| Layer | Current implementation |
|---|---|
| Frontend | Static HTML5 (`index.html`), vanilla browser JavaScript, CSS. No React/Next/Vue/Angular, TypeScript or Tailwind. |
| Routing | A **single-page state-based UI** in `app.js`; `currentView` and `selectedTripId` switch My Trips / Completed Trips / Settings / selected trip details. No client router package and no server routes. |
| Authentication/data SDK | Supabase JavaScript **major version 2**, loaded from `https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2`. The URL does **not** pin a minor/patch version; an exact runtime patch cannot be established from the repository. |
| Backend | Supabase Auth + PostgREST/managed PostgreSQL with RLS, PL/pgSQL revision triggers. No custom backend server, Edge Functions, ORM, CMS or admin panel. |
| Database | Existing Supabase Cloud project ref `swrhzkbrnszecywaoqrz`, with `public.trips`, `public.trip_expenses`, `public.trip_plan_items`. |
| Testing | Built-in `node --test` for `.cjs` tests; GitHub Actions uses **Node.js 22** (`actions/setup-node@v4`); local README recommends Node >=22. No Jest, Vitest or Playwright installed. |
| PWA | Manifest (`manifest.webmanifest`), iPhone icons, standalone mode, theme support, `pwa-updates.js` polling for new assets. **No service worker source exists in the repository; offline-first sync is unsupported.** |
| External APIs | Supabase Auth and database only. **No live FX rate API** and **no flight/hotel booking provider API**. Bank FX rates are user entered. |

### Build, deployment, and local commands
- Vercel project framework is `null` (static/Other); repository contains **no `package.json`, lockfile, `vercel.json`, build script or bundler configuration**.
- **Build command:** none. **Output directory:** project root (`index.html` is directly served). **Install command:** none required for production; no npm package install is needed to load the website.
- **Deploy:** Push a verified commit to `beta-testing` for a Vercel preview; merge to `main` only after confirmation so Vercel's Git integration deploys production.
- **Run locally:** Serve the repository root with a simple static HTTP server (VS Code Live Server or `python -m http.server 8000`); do not rely on `file://` for browser/auth flows. Configure Supabase Auth redirect URLs for whichever localhost/preview URL is used.
- **Test, Bash:** `for file in *.js; do node --check "$file"; done` followed by `node --test tests/*.test.cjs`.
- **Test, PowerShell:** `Get-ChildItem -Filter *.js | ForEach-Object { node --check $_.FullName }` and `node --test tests/*.test.cjs`.
- **Workflow:** `.github/workflows/verify.yml` runs on pushes and pull requests.

### Required configuration names — do not embed secrets
- **There is no `.env` file and no `.env` loader in this current pure static source.**
- **Actual browser constants in `supabase-conf.js`:** `SUPABASE_URL` and `SUPABASE_PUBLISHABLE_KEY`. They initialize `window.supabaseClient = window.supabase.createClient(...)` after the jsDelivr SDK script.
- `SUPABASE_URL` is a project endpoint, not a secret; the `SUPABASE_PUBLISHABLE_KEY` literal has been replaced by `REDACTED_SUPABASE_PUBLISHABLE_KEY` **only in this handoff**. Retrieve the public/publishable client key through the authorized Supabase project settings; **never place a service-role/secret key in browser code**.
- If Claude introduces a build system in the future, suitable opt-in env variable names would be `SUPABASE_URL` and `SUPABASE_PUBLISHABLE_KEY`, but this would be a **new architectural change**, not an existing setup.
- Auth supports email/password sign-in/sign-up, password reset, protected sessions, and a 30-minute inactivity timeout. Supabase Site URL and Redirect URL allowlisting must match development/production domains.

## 2. Directory Structure & Complete Current Code

### Full repository file tree at source commit
Every repository file is shown below, including tests, documentation, migration, styles and PNG assets:

```text
travelvault/
      ↳ verify.yml  [446 bytes]
  app.js  [67728 bytes]
  apple-touch-icon.png  [4406 bytes]
  auth.js  [17281 bytes]
  conflict-recovery.js  [8041 bytes]
    ↳ data-protection-foundation.md  [9784 bytes]
    ↳ release-audit-2026-11-08.md  [4161 bytes]
    ↳ trip-revisions.md  [3486 bytes]
    ↳ v2-release-checklist.md  [9015 bytes]
  experience.css  [9562 bytes]
  experience.js  [22372 bytes]
  favicon.svg  [254 bytes]
  icon-192.png  [4886 bytes]
  icon-512.png  [33366 bytes]
  index.html  [17451 bytes]
  manifest.webmanifest  [665 bytes]
  mobile.css  [6205 bytes]
  mobile.js  [2950 bytes]
  pwa-updates.js  [6748 bytes]
  README.md  [5547 bytes]
  recovery-drafts.js  [4759 bytes]
  styles.css  [24681 bytes]
  supabase-conf.js  [487 bytes]
      ↳ 20261109041100_add_voyafundra_v2_expenses_and_plan_items.sql  [5902 bytes]
    ↳ cloud-recovery.test.cjs  [4723 bytes]
    ↳ cloud-write.test.cjs  [7341 bytes]
    ↳ conflict-recovery.test.cjs  [9051 bytes]
    ↳ recovery-drafts.test.cjs  [9636 bytes]
    ↳ smoke.test.cjs  [3970 bytes]
    ↳ trip-backup.test.cjs  [9706 bytes]
    ↳ trip-calendar.test.cjs  [3245 bytes]
    ↳ trip-insights.test.cjs  [7154 bytes]
    ↳ trip-v2-core.test.cjs  [7033 bytes]
    ↳ trip-v2-drafts.test.cjs  [2860 bytes]
    ↳ trip-v2-integration.test.cjs  [4328 bytes]
    ↳ usd-savings.test.cjs  [5215 bytes]
  trip-backup.js  [19136 bytes]
  trip-calendar.css  [3719 bytes]
  trip-calendar.js  [11573 bytes]
  trip-features.css  [6088 bytes]
  trip-features.js  [14631 bytes]
  trip-insights.js  [6489 bytes]
  trip-v2-core.js  [13460 bytes]
  trip-v2-drafts.js  [3009 bytes]
  trip-v2.css  [7344 bytes]
  trip-v2.js  [42466 bytes]
```

### File loading and UI entry points
- `index.html` loads CSS assets in this order: `styles.css`, `mobile.css`, `experience.css`, `trip-calendar.css`, `trip-features.css`, `trip-v2.css`.
- The deferred browser JS order is **critical**: Supabase CDN SDK, `supabase-conf.js`, `trip-calendar.js`, `trip-insights.js`, `trip-features.js`, `trip-v2-core.js`, `app.js`, `trip-v2-drafts.js`, `trip-v2.js`, `recovery-drafts.js`, `auth.js`, `mobile.js`, `conflict-recovery.js`, `experience.js`, `trip-backup.js`, `pwa-updates.js`.
- `app.js` owns trip data, forms, rendering, save queue, cloud revision maps, modal helpers and global trip state.
- `trip-v2-core.js` exposes pure expense, savings, bank rate, USD wallet, plan/date, checklist and CSV calculations via `window.voyafundraV2Core`.
- `trip-v2.js` integrates the five trip tabs, per-trip expenses/itinerary, new record recovery, CSV/print/JSON reports and USD purchase forms.
- `trip-insights.js` exposes countdown, original savings charts/forecast and existing travel cost helpers; `trip-features.js` contains checklist editing and templates.
- `auth.js` handles account auth, password recovery, rehydration, inactivity session logout with safeguards.
- `conflict-recovery.js`, `recovery-drafts.js`, `trip-v2-drafts.js`, `experience.js` and `pwa-updates.js` coordinate owner-scoped recovery, user-confirmed conflict handling, online/offline/update states.
- `trip-backup.js` exports and validates V1/V2 JSON full-account backups and supports **create-only, potentially partial** restoration.

### Database schema — verified live on 2026-12-02
**Source of truth:** the existing Supabase project (not a local replacement). All three tables have RLS enabled. The repository SQL migration for new child tables is embedded completely in Appendix A. The original trip table/revision migration was applied earlier and documented in `docs/trip-revisions.md`; the exact verified bootstrap shape is provided here for reference.

```sql
-- REFERENCE / FRESH-DATABASE BOOTSTRAP ONLY. DO NOT RUN ON THE EXISTING LIVE DB.
-- auth.users belongs to Supabase Auth. New schema migration development must be additive.
create table public.trips (
  id text not null,
  user_id uuid not null references auth.users(id) on delete cascade,
  trip_data jsonb not null,
  created_at timestamptz not null default now(),
  updated_at timestamptz not null default now(),
  revision bigint not null default 1,
  constraint trips_pkey primary key (user_id, id)
);
create index trips_user_id_idx on public.trips (user_id);
alter table public.trips enable row level security;
create policy "Read own trips" on public.trips for select to authenticated
  using ((select auth.uid()) = user_id);
create policy "Create own trips" on public.trips for insert to authenticated
  with check ((select auth.uid()) = user_id);
create policy "Update own trips" on public.trips for update to authenticated
  using ((select auth.uid()) = user_id) with check ((select auth.uid()) = user_id);
create policy "Delete own trips" on public.trips for delete to authenticated
  using ((select auth.uid()) = user_id);
create or replace function public.voyafundra_set_trip_revision()
returns trigger language plpgsql security invoker set search_path = '' as $body$
begin
  if tg_op = 'INSERT' then
    new.revision := 1;
    new.updated_at := clock_timestamp();
  elsif tg_op = 'UPDATE' then
    new.revision := old.revision + 1;
    new.updated_at := greatest(clock_timestamp(), old.updated_at + interval '1 microsecond');
  end if;
  return new;
end;
$body$;
create trigger voyafundra_trip_revision_trigger
  before insert or update on public.trips for each row
  execute function public.voyafundra_set_trip_revision();
revoke execute on function public.voyafundra_set_trip_revision() from public, anon, authenticated;
-- The child-table schema, CHECK constraints, composite parent FKs, indexes,
-- owner-only RLS policies and revision triggers are in the EXACT migration file
-- embedded in Appendix A: supabase/migrations/20261109041100_add_voyafundra_v2_expenses_and_plan_items.sql
```

**Actual production schema:**
- `public.trips`: `(user_id uuid, id text)` composite PK; `trip_data jsonb not null`; `created_at`, `updated_at`; `revision bigint not null default 1`; FK `user_id → auth.users(id)` ON DELETE CASCADE.
- `public.trip_expenses`: composite `(user_id,trip_id,id)` PK and composite owner+trip FK to `public.trips` ON DELETE CASCADE; date, category, description, currency MVR/USD, original amount, rate, MVR amount, paid/planned, refund/expense, optional booking ID, notes, revision, timestamps.
- `public.trip_plan_items`: composite `(user_id,trip_id,id)` PK and same cascading parent FK; item type, date/time, timezone text, provider, booking reference/status, committed MVR, notes, revision, timestamps.
- Parent deletion cascades to expenses and itineraries: **never delete live trip data casually**.
- `voyafundra_set_trip_revision` and `voyafundra_set_activity_revision` are BEFORE INSERT/UPDATE triggers that own revision increments; client saves conditionally match existing `revision` and must reject zero-row stale results.
- RLS policies permit SELECT/INSERT/UPDATE/DELETE only when `auth.uid() = user_id`, for all three tables. Anonymous clients have no access to the new tables.
- DB migration already applied: `20261108113145_add_server_managed_trip_revision` (earlier trip revision); `20261109041100_add_voyafundra_v2_expenses_and_plan_items` (tracked source SQL file). **Do not reapply these migrations to production**.

### Current trip JSON schema, state and money semantics
- Each row's `trip_data` contains trip ID/name/destination/status/dates, `budget` in MVR, savers in `people[]`, monthly `savings[]` contributions per person, travel `options[]`, `checklist[]`, `budgetCategories`, travel notes and `usdPurchases[]`; legacy two-person fields are supported.
- **USD purchase fields:** `id`, `personId`, `purchaseDate`, `usdAmount`, `mvrPerUsd`, `mvrCost`, `note`; rates retained individually. Form validation rounds rate to six decimals and MVR cost to cents.
- **Financial invariant:** total contributed MVR remains the original saving progress. Each purchase debits the selected saver's available MVR by `usdAmount * historical mvrPerUsd` and adds to USD held; it is **not** new saving and **not** an actual trip expense.
- `ensureUsdSavingsCovered` refuses purchases or later savings edits that would give a saver negative available MVR; deleting a saver with linked purchases must be blocked.
- Expenses: only `payment_status: paid` count toward actual spending; refunds reduce spending; `planned` entries and booking `committed_mvr` are not automatically counted as paid; USD spending rows store their own exchange-rate snapshots.
- Travel options are alternative estimates, not cumulative spending. Savings, expenses, bookings and currency exchanges must remain separate to prevent double-counting.
- Full backups use `voyafundra-trip-backup-v2`, support V1, and include trip JSON plus `expenses[]` and `plan_items[]`. Restore never overwrites an existing ID, but it is not an all-or-nothing multirow transaction.

### Exact code and file contents
The following Appendix A is **part of this same Markdown file**, not a separate download. It contains all 43 text files, each sourced directly from `main` at the pinned commit. The only modified line is the **security redaction** of the Supabase publishable key literal. All other file contents are byte-for-byte GitHub source (verified by UTF-8 byte count before inclusion). The three `.png` images are binary-only and remain at the exact blob SHA links below.

## 3. Design System & UI Conventions

### Typography, color and theming
- CSS font stack: `Inter, ui-sans-serif, system-ui, -apple-system, "Segoe UI", sans-serif`. The repository does not vendor a font file or import a remote font stylesheet; fallback rendering depends on the device.
- Base light mode is `:root`; Dark Mode overrides variables using `body.dark-mode`. Theme follows the device preference by default with user override controls.
- **Light CSS tokens** (exact from `styles.css`): `--bg #f4f7fb`, `--surface #ffffff`, `--surface-alt #f5f8fc`, `--surface-hover #eaf7f7`; `--text #182b46`, `--text-secondary #6c7e91`, `--text-muted #8494a5`; `--border #e3eaf2`, `--border-strong #d6e0ea`; `--primary #177d91`, `--primary-hover #136a7b`, `--teal #168798`, `--positive #118a76`, `--negative #c7534a`; `--sidebar-bg #102b4e`, `--sidebar-text #c5d7e8`, `--sidebar-hover #254768`, `--sidebar-border #365273`; `--input-bg #ffffff`, `--table-head #f1f6f9`, `--table-foot #f4f9f8`, `--progress-bg #e6edf2`.
- **Dark CSS tokens:** `--bg #152238`, `--surface #1e3049`, `--surface-alt #253b57`, `--surface-hover #304c6b`; `--text #e5edf8`, `--text-secondary #b4c4d8`, `--text-muted #9fb0c6`; `--border #34465e`, `--border-strong #405b78`; `--primary #2399a6`, `--primary-hover #1d8290`, `--teal #55d7b1`, `--positive #55d7b1`, `--negative #ff8e87`; `--sidebar-bg #101d32`, `--sidebar-text #c5d7e8`, `--sidebar-hover #254768`, `--sidebar-border #365273`; `--input-bg #101d32`, `--table-head #253b57`, `--table-foot #263e53`, `--progress-bg #34465e`.
- Do not hardcode a new color system. Use variables and existing `.btn`, `.btn-primary`, `.btn-outline`, `.panel`, `.field`, `.modal`, `.vf2-*` patterns. Prefer rounded (~9–12px) cards, soft borders, restrained teal emphasis, and `--shadow` tokens.

### Layout, breakpoints, component behavior
- Main desktop shell: dark navy sidebar, app header, trip cards and detail panels; authenticated-only views. Desktop main navigation includes My Trips / Completed Trips / Settings & Data.
- Mobile iPhone PWA: **only two fixed bottom navigation items** (My Trips and Completed Trips); Settings uses header controls. Do not add a third bottom nav button without user approval.
- Responsive breakpoints in source: max-width **950px**, **900px**, **700px**, **650px**, **380px**; PWA-specific `(display-mode: standalone)` overrides and print-only styles. Keep safe-area and touch targets (~44px) in mind.
- Trip detail workspace uses horizontally scrollable five-tab row: Overview, Budget & Expenses, Savings, Itinerary & Bookings, Checklist. `trip-v2.js` inserts these into the DOM and reorganizes existing panels.
- Modals are created through shared `showModal()` / `closeModal()` in `app.js`; keep themed date/month pickers (`trip-calendar.js`), close buttons, validation messages and disabled state during active network requests. Don't introduce browser-native unthemed date controls unnecessarily.
- `experience.js` supplies cloud saved/saving/error/offline state, update prompts, and recovery dialogs. Live deployments fingerprint app assets every **120 seconds** rather than using service-worker offline synchronization.
- Mobile input font size avoids iPhone auto-zoom. Charts, lists and tables should collapse to readable stacked mobile cards. Themed controls must work in both Light and Dark Mode.

## 4. Accomplished vs. Unfinished

### Completed / verified on the repository commit
- Production site deployed on Vercel and the `main` source commit matches the deployed SHA; previous GitHub Actions build passed **97/97** Node regression tests on 2026-11-13.
- Supabase email/password login, signup, password recovery, account isolation with RLS, automatic inactivity logout and app-level unsaved-change checks.
- Saved trips with Planning/Upcoming/Completed status, separated completed-trip history, responsive trip list/detail editing, multiple savers/months and financial comparisons.
- Per-saver USD buying ledger with independent historical rates, MVR debit, USD holding totals, overdraft protection, editing/deleting, reports and V2 backup support. The user tested this feature and reported **"works"** before authorizing merge to `main`.
- Trip expense records (MVR and USD, paid/planned/refund), category budgets, itineraries and booking references with server-side revisions.
- Countdown, savings insights/forecasts, checklist task categories/priorities/templates/overdue styles, Settings & Data.
- CSV expenses export, printable/JSON trip reports, JSON V2 backup/preview/create-only restore; local recovery draft capture and explicit cloud conflict comparison.
- Current database tables have RLS enabled; automated/in-transaction tests for owner isolation and stale-write protection were run during development.
- Custom branded light/dark design, iPhone standalone PWA icons, themed calendars, responsive navigation and reload-after-update prompts.

### Known limitations, unverified items and maintenance debt
- **Production release passed automated tests**, but there is **no recorded complete end-to-end Playwright/iPhone test suite** for every V2 expense, itinerary and restore flow. A single user "works" confirmation for USD savings is not evidence that every feature has been manually regression-tested.
- **Supabase Auth security advisor currently warns** `auth_leaked_password_protection` is disabled. Assess and enable if supported by plan/policy, testing login/password reset.
- Supabase CDN dependency is unpinned to a specific patch; consider safe version pinning and regression testing.
- No true offline database synchronization; recovery drafts live in unencrypted browser localStorage and may disappear if browser storage is cleared. Recovery drafts are not a cloud backup.
- Concurrent trip edits are protected by revision checks, but there is **no automatic field-level merge**; conflict resolution may replace the **entire trip JSON**, including savings, travel options, checklists and USD purchases.
- V2 restore is create-only and non-transactional across all rows. An interrupted restore can partially complete; retry should skip already-existing IDs.
- No live bank FX API, real flight/hotel price APIs, push notifications, attachments, collaborative account permissions, or payment/banking integration.
- Potential follow-up UX/accessibility review: modal focus and keyboard behavior, error recovery, full mobile PWA smoke tests, performance of multi-file update polling. **Do not claim these are currently broken without reproduction.**
- Older cached app tabs running obsolete whole-trip-list writers can still pose compatibility risks; refresh and recheck active client versions before testing data across devices.
- Some internal comments still say TravelVault and a few historical docs describe earlier release gates. Avoid treating historical notes as current release status.

## 5. Architectural Decisions & Rejected Approaches

- **Keep vanilla HTML/CSS/JS** for now. No validated need for a React/Next.js rewrite; such a rewrite adds migration risk and changes almost every app file.
- **Keep same existing Supabase project**, as explicitly requested; a separate test database was proposed but declined. Use disposable trips, read-only validation and backups before destructive or schema tests.
- **Use Supabase Cloud Auth/RLS**, not app-only localStorage auth. Only authenticated ownership policies grant trip/expense/itinerary access.
- **Keep trip-scoped JSONB for legacy/planning state**, with per-trip revision guarding; use separate tables for expenses and day-by-day plan items so records can be revised independently.
- **Do not reintroduce whole-list upserts and inferred deletions**: they previously caused stale cross-device data and user-visible refresh blocks. Use conditional `revision` updates and explicit confirmations.
- **Never treat USD bought as new savings or a paid expense**: each conversion preserves its own rate and reallocates a saver's existing MVR holdings to USD. Do not retroactively recompute cost at today's rate.
- **Do not blindly refresh when unsaved cloud writes fail**. Existing design preserves or exports local snapshots and requires explicit local/cloud choice.
- **Do not replace custom themed calendars with unthemed native date pickers everywhere**: previous user-reported theme mismatches required custom date/month picker fixes.
- **Do not restore known modal bugs**: close buttons previously failed in trip/savings forms; guarded modal close and form lifecycle behavior now needs to be retained.
- **Keep iPhone bottom nav to two items**, with account controls elsewhere. Previous mobile navigation scrolling/drift issues informed CSS adjustments.
- **Do not introduce a client-visible service-role key**, and do not put stored recovery drafts or backup files in public paths.

## 6. Immediate Next Steps (Prioritized)

1. [ ] **Connect Claude to the GitHub repo** and clone the production `main` commit. Load the files below or use this complete Markdown snapshot. Do not start from old October TravelVault ZIPs or partial snippets.
2. [ ] **Establish a clean development branch** from newest `main` (or rebase/sync `beta-testing` carefully). Keep `main` production immutable until the next approved merge; this handoff docs branch is not the app development branch.
3. [ ] **Restore local Supabase browser configuration**: replace the one redacted publishable client-key value in `supabase-conf.js` from authorized settings; verify site URL/redirect allowlist. Never hardcode any secret/service-role token.
4. [ ] **Baseline regression checks** (`node --check`, `node --test tests/*.test.cjs`), verify the Vercel beta URL, sign-in, PWA update banner, and device theme. Confirm no baseline tests are silently skipped.
5. [ ] **Private backup before migrations**: export a full v2 backup of current trips and children through the app, confirm the resulting file validates, protect it offline. Same Supabase project is used by beta and production.
6. [ ] **Full PC + iPhone V2 smoke test** using a disposable trip: create/edit/delete an expense and refund, planned-vs-paid budget math, USD bank-rate snapshots, link booking and expense, checklist templates/deadlines, reports/print, V1/V2 backup preview and create-only restore, logout with pending write, PWA reload.
7. [ ] **Cross-device USD-saving test**: for example save MVR 8,000, exchange USD 200 @15.40 → available MVR 4,920 and USD 200; then USD 50 @15.70 → available MVR 4,135 and USD 250, weighted historical rate 15.46; verify independent savers, no doubled savings or expenses, and stale revisions are blocked.
8. [ ] **Review Auth/security configuration**: investigate disabled leaked-password protection; audit present RLS policies/triggers before any schema modification; keep old migrations idempotent or use new additive migrations only.
9. [ ] **Pin dependency and harden frontend** incrementally (explicit Supabase SDK patch, CSP/SRI feasibility, mobile accessibility/focus management) with tests; don't change stack casually.
10. [ ] **Agree on next product scope** with the user before new pages or third-party APIs. Candidate later features: receipt uploads/private Storage, more usable per-saver USD inventory conversions, itinerary reminders, offline sync, and more detailed reports.
11. [ ] **For every release**, verify GitHub Actions and Vercel preview, then request approval for merging. Recheck production Git SHA and actual deployed alias after merge.

## 7. Instructions for Claude

- **You are continuing an existing production app, not starting over.** Treat current `main` @ `7b3b637c` and exact Appendix A files as source of truth. Preserve existing working features and data.
- **When editing code**: match existing vanilla JS style, global conventions and file naming; avoid wholesale frameworks, large uncontrolled refactors or replacing tested helpers. Keep changes localized, readable and compatible with the defer-script order in `index.html`.
- **No `package.json` currently exists.** Don't claim `npm run build` or `npm test` works unless you intentionally add scripts and document the new process. Existing tests run via `node --test tests/*.test.cjs`.
- **Use full file contents and actual implementations.** Do not guess missing file internals from summaries; Appendix A contains them. If you choose to refactor, preserve every exported browser API and test contract.
- **Database**: existing Supabase project only; never execute test or destructive SQL against real trips. Do schema inspection first, take backups, write reviewed additive migration with RLS/foreign keys/revision triggers. Do not auto-drop tables or overwrite data.
- **Money invariants**: MVR displayed goal and savings, USD held is a separate asset from already-saved MVR, custom historical bank rates, no double-counting paid/committed/estimated values. Round at documented precision.
- **Cloud safety**: account-scoped RLS, revision-based conditional writes, preserve local drafts before uncertain writes, never silently overwrite current cloud data, protect logout and PWA reload while edits are unconfirmed.
- **UI**: preserve existing CSS tokens, dark mode, modal close behavior, themed calendars, two-item mobile bottom nav, trip workspace tabs, accessibility and iPhone PWA safe areas. Do not let new forms auto-zoom or drift.
- **Operational workflow**: develop on `beta-testing` or an agreed feature branch; run Node syntax/tests, inspect Vercel preview, have the user test on PC/iPhone and report explicitly. Only merge to `main` after approval. After merges always provide the current production Vercel link.
- **Deliver full copy-pasteable code or complete changed files**, not snippets with `// rest of code` placeholders. Give explicit migration SQL and rollback notes when needed.
- **Source privacy**: this handoff deliberately redacts the publishable client key value. Never echo private Supabase secrets, access tokens, passwords, user records or uploaded private files in chat, documentation or Git.

---

## Appendix A — Complete Textual Repository Snapshot

**Source:** `Deftcryo11/travelvault` @ `7b3b637c58371d35ebf18ee06aad4187c67f8793`.
Every text file is reproduced **entirely** under its exact repository path; no code sections omitted or abbreviated. The `supabase-conf.js` publishable key literal alone is sanitized.

### Binary assets (not textual source)

- `apple-touch-icon.png` — 4406 bytes; Git blob `2f958afb7b2677968580996faf21c66c5c197c40`; [view exact binary at source commit](https://github.com/Deftcryo11/travelvault/blob/7b3b637c58371d35ebf18ee06aad4187c67f8793/apple-touch-icon.png).
- `icon-192.png` — 4886 bytes; Git blob `ddb33e6bcae815d48fb09ddded42802a25c09892`; [view exact binary at source commit](https://github.com/Deftcryo11/travelvault/blob/7b3b637c58371d35ebf18ee06aad4187c67f8793/icon-192.png).
- `icon-512.png` — 33366 bytes; Git blob `859cf4c6a11627ade30d103b58de3cac34f2e3d5`; [view exact binary at source commit](https://github.com/Deftcryo11/travelvault/blob/7b3b637c58371d35ebf18ee06aad4187c67f8793/icon-512.png).

---

### Exact textual file contents

