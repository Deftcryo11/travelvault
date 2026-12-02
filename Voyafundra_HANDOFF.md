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


### SOURCE: `.github/workflows/verify.yml`

Source Git blob: `c1e943d95edeb73cc47979ed8a9aaf632d47f44d` · 446 original UTF-8 bytes.

````````yaml
name: Voyafundra checks
on:
  push:
  pull_request:
jobs:
  tests:
    runs-on: ubuntu-latest
    permissions:
      contents: read
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '22'
      - name: Check JavaScript syntax
        run: |
          for file in *.js; do node --check "$file"; done
      - name: Run static smoke tests
        run: node --test tests/*.test.cjs
````````

### SOURCE: `app.js`

Source Git blob: `1cb8f60b8c77620621a1697ce47e54ee2d68d13c` · 67728 original UTF-8 bytes.

````````javascript
"use strict";

/* ==========================================
   TRAVELVAULT - APPLICATION CONFIGURATION
========================================== */

const STORAGE_KEY = "travelvault.trips.v1";
const THEME_KEY = "travelvault-theme";

const $ = (selector) => document.querySelector(selector);

/* ==========================================
   APPLICATION STATE
========================================== */

// Trips are loaded from Supabase after login.
let trips = [];

let selectedTripId = null;
let currentView = "all";
let toastTimer = null;

// Cloud connection state.
let cloudUserId = null;
let cloudReady = false;

// Used to invalidate operations after account changes.
let cloudEpoch = 0;

// Ensures cloud writes execute in order.
let cloudWriteQueue = Promise.resolve();
// Guard against refreshing or closing with pending/failed saves.
let cloudWritesPending = 0;
let cloudSaveError = null;
// Last confirmed database version of each individual trip.
let cloudTripVersions = new Map();
// Server-generated integer revision provides an authoritative compare-and-swap.
let cloudTripRevisions = new Map();
// Failed changes remain visible until a successful retry of that trip.
let cloudUnsavedTripIds = new Set();
// Distinguishes successive saves for the same trip while writes are queued.
let cloudTripSaveSequence = new Map();
// Invalidates an in-flight refresh if a new local write is queued.
let cloudWriteGeneration = 0;
// Saved drafts are staged until the signed-in user explicitly reviews them.
let cloudRecoveryPendingDrafts = [];
let cloudRestoredDrafts = new Map();
let cloudRecoveryStorageFaults = new Set();
let cloudRecoveryReadError = null;

/* ==========================================
   GENERAL HELPERS
========================================== */

function num(value) {
  const number = Number(value);
  return Number.isFinite(number) ? number : 0;
}

function formatCurrency(value, currency = "MVR") {
  return `${currency} ${num(value).toLocaleString("en-US", {
    minimumFractionDigits: 2,
    maximumFractionDigits: 2,
  })}`;
}

function money(value) {
  return formatCurrency(value, "MVR");
}

function usd(value) {
  return formatCurrency(value, "USD");
}

function escapeHTML(value) {
  return String(value ?? "").replace(/[&<>"']/g, (char) => {
    const entities = {
      "&": "&amp;",
      "<": "&lt;",
      ">": "&gt;",
      '"': "&quot;",
      "'": "&#39;",
    };

    return entities[char];
  });
}

function generateId() {
  return (
    globalThis.crypto?.randomUUID?.() ||
    `${Date.now()}-${Math.random().toString(36).slice(2)}`
  );
}

function today() {
  const date = new Date();

  return [
    date.getFullYear(),
    String(date.getMonth() + 1).padStart(2, "0"),
    String(date.getDate()).padStart(2, "0"),
  ].join("-");
}

function defaultStartMonth() {
  return today().slice(0, 7);
}

function nextMonth(start, index) {
  const [year, month] = start.split("-").map(Number);

  const date = new Date(Date.UTC(year, month - 1 + index, 1));

  return date.toLocaleDateString("en-GB", {
    month: "short",
    year: "numeric",
    timeZone: "UTC",
  });
}

function niceDate(value) {
  if (!value) return "Date not set";

  const date = new Date(`${value}T12:00:00`);

  if (Number.isNaN(date.getTime())) {
    return value;
  }

  return date.toLocaleDateString("en-GB", {
    day: "numeric",
    month: "short",
    year: "numeric",
  });
}

/* ==========================================
   SUPABASE CLOUD STORAGE
========================================== */

/**
 * Return the currently selected trip.
 */
function getSelectedTrip() {
  return trips.find((trip) => trip.id === selectedTripId);
}

/**
 * Load a user's trips from Supabase.
 *
 * Important:
 * This function never reads old LocalStorage trips.
 */
async function loadCloudTrips(user) {
  const epoch = ++cloudEpoch;

  cloudUserId = user.id;
  cloudReady = false;
  window.voyafundraUX?.setStatus("loading", "Loading your trips...");

  // Immediately clear data from any previous account.
  trips = [];
  selectedTripId = null;
  currentView = "all";

  render();

  const { data, error } = await supabaseClient
    .from("trips")
    .select("id, trip_data, updated_at, revision")
    .eq("user_id", user.id)
    .order("created_at", {
      ascending: false,
    });

  // An account change occurred during loading.
  if (epoch !== cloudEpoch) {
    return false;
  }

  if (error) {
    throw new Error(`Could not load trips: ${error.message}`);
  }

  trips = (data || [])
    .filter((row) => row.trip_data && typeof row.trip_data === "object")
    .map((row) => ({
      ...row.trip_data,
      id: row.id,
    }));

  cloudTripVersions = new Map((data || []).map((row) => [row.id, row.updated_at]));
  cloudTripRevisions = new Map((data || []).map((row) => [row.id, row.revision]));
  cloudUnsavedTripIds.clear();
  cloudTripSaveSequence.clear();
  cloudRestoredDrafts.clear();
  cloudRecoveryStorageFaults.clear();
  cloudRecoveryPendingDrafts = [];
  cloudRecoveryReadError = null;
  try {
    cloudRecoveryPendingDrafts = window.voyafundraDrafts?.list(user.id) || [];
  } catch (draftError) {
    cloudRecoveryReadError = draftError;
  }
  cloudReady = true;
  cloudSaveError = cloudRecoveryReadError;
  window.voyafundraUX?.setStatus(
    cloudRecoveryReadError || cloudRecoveryPendingDrafts.length ? "error" : "saved",
    cloudRecoveryReadError
      ? "Recovery storage could not be read — do not clear site data"
      : cloudRecoveryPendingDrafts.length
        ? "Saved drafts found — review before editing"
        : "Trips up to date"
  );

  if (window.voyafundraV2?.load) {
    await window.voyafundraV2.load(user.id);
    if (epoch !== cloudEpoch) return false;
  }
  render();

  return true;
}

/**
 * Refresh the current user's trips without clearing existing data first.
 * Read failures leave the dashboard intact; account transitions cancel refresh.
 * Call only when there are no pending or failed local writes.
 */
async function refreshCloudTripsSafely(userId, options = {}) {
  // Failed edits are never discarded by normal Refresh. The recovery panel
  // requires explicit confirmation to opt into discarding local changes.
  const discardUnsaved = options.discardUnsaved === true;
  if (!cloudReady || !cloudUserId || cloudUserId !== userId ||
      cloudWritesPending > 0 || cloudRecoveryPendingDrafts.length ||
      cloudRecoveryReadError || window.voyafundraV2?.status().unconfirmed ||
      (!discardUnsaved && (cloudSaveError || cloudUnsavedTripIds.size))) {
    throw new Error("Finish or resolve unsaved changes before refreshing.");
  }

  const epoch = cloudEpoch;
  const writeGeneration = cloudWriteGeneration;
  const { data, error } = await supabaseClient
    .from("trips")
    .select("id, trip_data, updated_at, revision")
    .eq("user_id", userId)
    .order("created_at", { ascending: false });

  if (error) throw new Error(`Could not refresh trips: ${error.message}`);
  if (epoch !== cloudEpoch || cloudUserId !== userId || !cloudReady) {
    throw new Error("Your account session changed during refresh.");
  }
  if (cloudWritesPending > 0 || writeGeneration !== cloudWriteGeneration ||
      (!discardUnsaved && (cloudSaveError || cloudUnsavedTripIds.size))) {
    throw new Error("Trips changed while refreshing. Try again after saving.");
  }

  // If storage cleanup fails, keep the current local recovery copy intact.
  if (discardUnsaved && window.voyafundraDrafts) {
    for (const id of cloudUnsavedTripIds) {
      window.voyafundraDrafts.forget(userId, id);
    }
  }
  // Nothing in local memory is replaced unless the server read succeeded.
  trips = (data || [])
    .filter((row) => row.trip_data && typeof row.trip_data === "object")
    .map((row) => ({ ...row.trip_data, id: row.id }));
  cloudTripVersions = new Map((data || []).map((row) => [row.id, row.updated_at]));
  cloudTripRevisions = new Map((data || []).map((row) => [row.id, row.revision]));

  if (discardUnsaved) {
    // The user reviewed the warning and explicitly discarded a *test* edit.
    // Reset the old rejected queue only when all writes have finished.
    cloudSaveError = null;
    cloudUnsavedTripIds.clear();
    cloudTripSaveSequence.clear();
    cloudRestoredDrafts.clear();
    cloudRecoveryStorageFaults.clear();
    cloudWriteQueue = Promise.resolve();
  }
  selectedTripId = null;
  currentView = "all";
  await window.voyafundraV2?.load?.(userId);
  render();
  window.voyafundraUX?.setStatus("saved", "Trips refreshed from the cloud");
  return true;
}

/**
 * A private, on-demand export of unsaved local snapshots. Does not write
 * the snapshots to browser storage or send them to any external service.
 */
function getCloudRecoverySnapshot() {
  const unsaved = Array.from(cloudUnsavedTripIds).map((id) => {
    const trip = trips.find((item) => item.id === id);
    return trip
      ? { action: "save", trip: JSON.parse(JSON.stringify(trip)) }
      : { action: "delete", trip_id: id };
  });
  return {
    format: "voyafundra-unsaved-drafts-v1",
    created_at: new Date().toISOString(),
    error: cloudSaveError?.message || null,
    unsaved,
  };
}



/**
 * Explicit local restoration only. Nothing is written to Supabase here.
 * Reuse the ORIGINAL cloud version token so stale drafts cannot silently
 * overwrite newer cloud data when they are eventually resolved.
 */
function restoreSavedDraftsForReview() {
  if (!cloudReady || !cloudUserId || cloudWritesPending ||
      cloudRecoveryReadError) {
    throw new Error("Finish loading and saving before restoring drafts.");
  }
  const saved = window.voyafundraDrafts?.list(cloudUserId) || [];
  if (!saved.length) {
    cloudRecoveryPendingDrafts = [];
    return 0;
  }
  for (const draft of saved) {
    if (draft.action !== "save" || !draft.trip || draft.trip.id !== draft.tripId) {
      // Never replay deletion intentions automatically.
      continue;
    }
    const local = JSON.parse(JSON.stringify(draft.trip));
    const idx = trips.findIndex((item) => item.id === draft.tripId);
    if (idx >= 0) trips[idx] = local;
    else trips.unshift(local);
    if (draft.baseVersion) cloudTripVersions.set(draft.tripId, draft.baseVersion);
    else cloudTripVersions.delete(draft.tripId);
    cloudRestoredDrafts.set(draft.tripId, { baseVersion: draft.baseVersion });
    cloudUnsavedTripIds.add(draft.tripId);
    cloudTripSaveSequence.set(draft.tripId, 1);
  }
  cloudRecoveryPendingDrafts = [];
  if (cloudUnsavedTripIds.size) {
    cloudSaveError = new Error("Recovered drafts require review before saving.");
    window.voyafundraUX?.setStatus("error", "Recovered local edits — compare with cloud");
  }
  render();
  return cloudUnsavedTripIds.size;
}

/** Discard staged recovery drafts without modifying any cloud trip. */
function discardSavedDrafts() {
  if (!cloudReady || !cloudUserId || cloudWritesPending) {
    throw new Error("Finish loading and saving first.");
  }
  const saved = window.voyafundraDrafts?.list(cloudUserId) || [];
  for (const draft of saved) {
    window.voyafundraDrafts.forget(cloudUserId, draft.tripId, draft.token);
  }
  cloudRecoveryPendingDrafts = [];
  cloudRecoveryReadError = null;
  if (cloudUnsavedTripIds.size === 0) cloudSaveError = null;
  window.voyafundraUX?.setStatus("saved", "Stored drafts discarded by request");
  return saved.length;
}

/** No trip mutation can replace an unreviewed, older local recovery copy. */
function canStartTripEdit(tripId = null) {
  if (window.voyafundraBackup?.isBusy?.()) {
    notify("Finish the backup restore before editing trips.");
    return false;
  }
  if (cloudRecoveryPendingDrafts.length || cloudRecoveryReadError) {
    notify("Please review saved recovery drafts before editing.");
    window.voyafundraUX?.showDrafts?.();
    return false;
  }
  if (tripId && cloudRestoredDrafts.has(tripId)) {
    notify("Compare and resolve this recovered trip before editing it.");
    window.voyafundraUX?.showRecovery?.();
    return false;
  }
  return true;
}

/**
 * Clear all trip information from application memory.
 *
 * This is called when the user signs out.
 * It does not delete anything from Supabase.
 */
function clearCloudTrips() {
  cloudEpoch++;
  window.voyafundraV2?.reset?.();

  cloudUserId = null;
  cloudReady = false;
  cloudSaveError = null;
  cloudTripVersions.clear();
  cloudTripRevisions.clear();
  cloudUnsavedTripIds.clear();
  cloudTripSaveSequence.clear();
  cloudRestoredDrafts.clear();
  cloudRecoveryPendingDrafts = [];
  cloudRecoveryStorageFaults.clear();
  cloudRecoveryReadError = null;
  window.voyafundraUX?.setStatus("loading", "Sign in to sync trips");

  trips = [];
  selectedTripId = null;
  currentView = "all";

  render();
}

/**
 * Persist exactly one edited trip or explicit deletion. This must never
 * infer deletions from the device's cached list of trip IDs.
 *
 * Existing records use the database-managed integer revision for atomic
 * compare-and-swap. Another device's write increments the server revision,
 * so a stale edit or deletion matches zero rows.
 */
function saveTrips(tripId, options = {}) {
  if (!cloudReady || !cloudUserId || !tripId) {
    notify("Sign in before saving changes.");
    return false;
  }
  if (window.voyafundraBackup?.isBusy?.()) {
    notify("Finish restoring the backup before editing trips.");
    return false;
  }
  if (cloudRecoveryPendingDrafts.length || cloudRecoveryReadError) {
    notify("Review saved recovery drafts before changing trips.");
    window.voyafundraUX?.showDrafts?.();
    return false;
  }

  const deleting = options.deleteTrip === true;
  const trip = trips.find((item) => item.id === tripId);
  if (!deleting && !trip) {
    notify("Cannot save a trip that is no longer available.");
    return false;
  }
  const snapshot = deleting ? null : JSON.parse(JSON.stringify(trip));
  const userId = cloudUserId;
  const epoch = cloudEpoch;
  // Journal a snapshot synchronously before starting the network request.
  // If browser storage fails, keep the unsaved warning and prevent unsafe
  // automatic logout, rather than claiming we have a recoverable draft.
  let draftToken = null;
  if (!deleting && window.voyafundraDrafts) {
    try {
      draftToken = window.voyafundraDrafts.record(
        userId, tripId, "save", snapshot, cloudTripVersions.get(tripId) ?? null
      );
      cloudRecoveryStorageFaults.delete(tripId);
    } catch (draftError) {
      cloudRecoveryStorageFaults.add(tripId);
      notify("Local recovery failed: " + draftError.message +
        " Keep this app open until the cloud save is confirmed.");
    }
  } else if (!deleting) {
    cloudRecoveryStorageFaults.add(tripId);
    notify("Local recovery is unavailable. Keep this app open until saved.");
  }
  cloudWritesPending += 1;
  cloudWriteGeneration += 1;
  cloudUnsavedTripIds.add(tripId);
  const saveSequence = (cloudTripSaveSequence.get(tripId) || 0) + 1;
  cloudTripSaveSequence.set(tripId, saveSequence);
  window.voyafundraUX?.setStatus("saving", "Saving trip changes...");

  // Each operation runs after earlier operations, and reads the confirmed
  // version only when its own turn begins.
  const write = cloudWriteQueue.catch(() => {}).then(async () => {
    if (epoch !== cloudEpoch || userId !== cloudUserId) return;

    const previous = cloudTripVersions.get(tripId);
    const previousRevision = cloudTripRevisions.get(tripId);
    let newVersion;
    let newRevision;

    if (deleting) {
      if (!previous || !Number.isSafeInteger(previousRevision)) {
        throw new Error("Trip revision is missing. Refresh before deleting.");
      }
      const { data, error } = await supabaseClient.from("trips")
        .delete()
        .eq("user_id", userId)
        .eq("id", tripId)
        .eq("revision", previousRevision)
        .select("id");
      if (error) throw error;
      if (!data || data.length !== 1) {
        throw new Error("Deletion blocked: this trip changed on another device.");
      }
    } else if (previous) {
      // A guaranteed later timestamp ensures consecutive writes from this
      // device do not retain an identical comparison token.
      if (!Number.isSafeInteger(previousRevision)) {
        throw new Error("Trip revision is missing. Refresh before saving.");
      }
      const { data, error } = await supabaseClient.from("trips")
        .update({ trip_data: snapshot })
        .eq("user_id", userId)
        .eq("id", tripId)
        .eq("revision", previousRevision)
        .select("updated_at, revision");
      if (error) throw error;
      if (!data || data.length !== 1) {
        throw new Error("Save blocked: this trip changed on another device.");
      }
      newVersion = data[0].updated_at;
      newRevision = data[0].revision;
    } else {
      // INSERT rather than UPSERT: a concurrent new record cannot be
      // silently overwritten if the same ID already exists.
      const { data, error } = await supabaseClient.from("trips")
        .insert({ id: tripId, user_id: userId, trip_data: snapshot })
        .select("updated_at, revision");
      if (error) throw error;
      if (!data || data.length !== 1) {
        throw new Error("Could not confirm the new trip was created.");
      }
      newVersion = data[0].updated_at;
      newRevision = data[0].revision;
    }

    if (epoch !== cloudEpoch || userId !== cloudUserId) return false;
    if (deleting) {
      cloudTripVersions.delete(tripId);
      cloudTripRevisions.delete(tripId);
    } else {
      cloudTripVersions.set(tripId, newVersion);
      cloudTripRevisions.set(tripId, newRevision);
    }
    // Earlier queued writes cannot clear the unsaved marker for a newer
    // snapshot of the same trip that has not yet been confirmed.
    if (cloudTripSaveSequence.get(tripId) === saveSequence) {
      // Older queued saves must not erase newer recovery snapshots.
      if (draftToken && window.voyafundraDrafts) {
        try {
          window.voyafundraDrafts.forget(userId, tripId, draftToken);
        } catch (journalError) {
          console.warn("Could not clear a confirmed draft:", journalError);
        }
      }
      cloudUnsavedTripIds.delete(tripId);
      cloudTripSaveSequence.delete(tripId);
      cloudRestoredDrafts.delete(tripId);
      cloudRecoveryStorageFaults.delete(tripId);
    }
    if (cloudUnsavedTripIds.size === 0) cloudSaveError = null;
    console.log("Voyafundra: Trip change confirmed by Supabase.");
    return true;
  });

  cloudWriteQueue = write;
  // Report failures, retaining local data and the unsaved-trip marker.
  void write.catch((error) => {
    if (epoch !== cloudEpoch || userId !== cloudUserId) return;
    cloudSaveError = error;
    console.error("Voyafundra cloud save failed:", error);
    window.voyafundraUX?.setStatus("error", "Save not confirmed — keep app open");
    notify((error.message || "Cloud save failed.") +
      " Keep this app open and retry the trip edit.");
  }).finally(() => {
    if (epoch !== cloudEpoch || userId !== cloudUserId) return;
    cloudWritesPending = Math.max(0, cloudWritesPending - 1);
    if (cloudWritesPending === 0 && !cloudSaveError &&
        cloudUnsavedTripIds.size === 0) {
      window.voyafundraUX?.setStatus("saved", "All changes saved");
    }
  });
  return write;
}

/**
 * Wait for pending cloud saves.
 */
async function waitForCloudSaves() {
  await cloudWriteQueue;
}

/* ==========================================
   NOTIFICATIONS
========================================== */

function notify(message) {
  const toast = $("#toast");

  toast.textContent = message;
  toast.classList.remove("hidden");

  clearTimeout(toastTimer);

  toastTimer = setTimeout(() => {
    toast.classList.add("hidden");
  }, 4000);
}

/* ==========================================
   SAVINGS CALCULATIONS
========================================== */

function getPeople(trip) {
  if (Array.isArray(trip.people) && trip.people.length) {
    return trip.people;
  }

  // Support older trips with W and H columns.
  return [
    {
      id: "legacy-a",
      name: trip.personA || "W",
      monthlyTarget: 0,
    },
    {
      id: "legacy-b",
      name: trip.personB || "H",
      monthlyTarget: 0,
    },
  ];
}

function getContribution(row, person, type) {
  const contribution = row.contributions?.[person.id];

  if (contribution) {
    return num(contribution[type]);
  }

  // Support savings recorded in older versions.
  if (person.id === "legacy-a") {
    return num(row[type === "planned" ? "planA" : "savedA"]);
  }

  if (person.id === "legacy-b") {
    return num(row[type === "planned" ? "planB" : "savedB"]);
  }

  return 0;
}

function totalContributions(trip, type) {
  const people = getPeople(trip);

  return (trip.savings || []).reduce((total, row) => {
    const rowTotal = people.reduce(
      (sum, person) => sum + getContribution(row, person, type),
      0,
    );

    return total + rowTotal;
  }, 0);
}

function totalSaved(trip) {
  return totalContributions(trip, "saved");
}

function totalPlanned(trip) {
  return totalContributions(trip, "planned");
}

function monthlyTarget(trip) {
  return getPeople(trip).reduce(
    (total, person) => total + num(person.monthlyTarget),
    0,
  );
}

function savingsProgress(trip) {
  const budget = num(trip.budget);

  if (budget <= 0) return 0;

  return Math.max(0, Math.min(100, (totalSaved(trip) / budget) * 100));
}

/* ==========================================
   TRAVEL COST CALCULATIONS
========================================== */

function travelCost(option) {
  const ticket = num(option.ticket);
  const dollars = num(option.dollars);
  const rate = num(option.rate);
  const stay = num(option.stay);
  const other = num(option.other);

  return ticket + dollars * rate + stay + other;
}

function getStatusClass(trip) {
  if (trip.status === "Completed") return "completed";
  if (trip.status === "Upcoming") return "upcoming";

  return "";
}

/* ==========================================
   REUSABLE HTML COMPONENTS
========================================== */

function statCard(label, value, note, className = "") {
  return `
    <div class="stat">
      <div class="stat-label">${label}</div>

      <div class="stat-value ${className}">
        ${value}
      </div>

      <div class="stat-note">${note}</div>
    </div>
  `;
}

function progressBar(percent) {
  return `
    <div class="progress">
      <div style="width: ${percent}%"></div>
    </div>
  `;
}

function tripCard(trip) {
  const progress = savingsProgress(trip);

  return `
    <article
      class="trip-card"
      data-action="open"
      data-id="${escapeHTML(trip.id)}"
      tabindex="0"
      role="button"
      aria-label="Open ${escapeHTML(trip.name)}"
    >
      <div class="trip-heading">
        <div class="trip-name">
          ${escapeHTML(trip.name)}
        </div>

        <span class="badge ${getStatusClass(trip)}">
          ${escapeHTML(trip.status)}
        </span>
      </div>

      <div class="trip-destination">
        ${escapeHTML(trip.destination)}
      </div>

      <div class="trip-date">
        ◷ ${niceDate(trip.departure)}
        —
        ${niceDate(trip.returnDate)}
      </div>

      <div class="card-bottom">
        <div>
          <span>Budget</span>
          <strong>${money(trip.budget)}</strong>
        </div>

        <div class="number">
          <span>Saved</span>
          <strong class="teal">
            ${money(totalSaved(trip))}
          </strong>
        </div>
      </div>

      ${window.voyafundraFeatures?.cardCountdown(trip) || ''}

      ${(trip.usdPurchases || []).length
        ? (() => {
            const wallet = window.voyafundraV2Core?.usdSavingsWallet(trip);
            return wallet
              ? `<div class="vf2-trip-currency">
                  <span>Available MVR: <strong>${money(wallet.mvrAvailable)}</strong></span>
                  <span>USD held: <strong>USD ${wallet.usdHeld.toFixed(2)}</strong></span>
                </div>`
              : "";
          })()
        : ""}

      ${progressBar(progress)}

      <div class="progress-caption">
        ${progress.toFixed(1)}% of savings goal
      </div>
    </article>
  `;
}

/* ==========================================
   NAVIGATION & PAGE RENDERING
========================================== */

function updateNavigation() {
  $("#allTripsNav").classList.toggle("active", currentView === "all");

  $("#historyNav").classList.toggle("active", currentView === "history");
  $("#settingsNav").classList.toggle("active", currentView === "settings");
}

function render() {
  updateNavigation();
  if (currentView === "settings") {
    selectedTripId = null;
    renderSettings();
    return;
  }
  if (selectedTripId && getSelectedTrip()) {
    renderTripDetails();
    window.voyafundraV2?.enhanceTrip?.(getSelectedTrip());
    return;
  }

  selectedTripId = null;
  renderTripList();
  window.voyafundraV2?.enhanceList?.();
}

function renderSettings() {
  $("#pageTitle").textContent = "Settings & Data";
  $("#pageSubtitle").textContent =
    "Manage your appearance, backups, sessions and cloud workspace.";
  $("#appContent").innerHTML =
    '<section class="panel vf2-section">'+
    '<h2>Appearance</h2><p>Voyafundra follows your device theme by default. '+
    'Use the existing theme control to switch between Light and Dark Mode.</p>'+
    '<div class="vf2-toolbar"><button type="button" class="btn btn-outline" '+
    'data-action="settings-theme">Toggle app theme</button></div></section>'+
    '<section class="panel vf2-section"><h2>Data backup &amp; restore</h2>'+
    '<p>Export a private Version 2 backup of trips, savings, expenses and bookings. '+
    'Restore always previews first and never overwrites an existing record.</p>'+
    '<div class="vf2-toolbar"><button type="button" class="btn btn-primary" '+
    'data-action="settings-backup">Open backup &amp; restore</button>'+
    '<button type="button" class="btn btn-outline" '+
    'data-action="settings-refresh">Refresh saved trips</button></div></section>'+
    '<section class="panel vf2-section"><h2>Privacy &amp; account</h2>'+
    '<p>Emergency drafts are stored in this browser and are not encrypted. '+
    'Use a trusted personal device. Logout is guarded when unsaved data remains.</p>'+
    '<div class="vf2-toolbar"><button type="button" class="btn btn-outline" '+
    'data-action="settings-logout">Log out safely</button></div></section>';
}

/* ==========================================
   MY TRIPS & COMPLETED TRIPS
========================================== */

function renderTripList() {
  const isHistory = currentView === "history";

  const visibleTrips = trips.filter((trip) => {
    return isHistory
      ? trip.status === "Completed"
      : trip.status !== "Completed";
  });

  const totalBudget = visibleTrips.reduce(
    (total, trip) => total + num(trip.budget),
    0,
  );

  const totalSavings = visibleTrips.reduce(
    (total, trip) => total + totalSaved(trip),
    0,
  );

  const completedCount = trips.filter(
    (trip) => trip.status === "Completed",
  ).length;

  $("#pageTitle").textContent = isHistory ? "Trip history" : "My trips";

  $("#pageSubtitle").textContent = isHistory
    ? "Look back on every completed adventure."
    : "Plan smarter. Save confidently. Remember every trip.";

  let html = `
    <div class="stats">
      ${statCard("Total trips", visibleTrips.length, "Trips in this view")}

      ${statCard(
        "Combined budgets",
        money(totalBudget),
        "Across displayed trips",
      )}

      ${statCard(
        "Total savings recorded",
        money(totalSavings),
        "All savings entries",
        "teal",
      )}

      ${statCard(
        "Completed trips",
        completedCount,
        "Preserved in your history",
      )}
    </div>

    <div class="section-head">
      <h2>
        ${isHistory ? "Past adventures" : "Your travel plans"}
      </h2>

      <span class="subtle">
        ${visibleTrips.length}
        ${visibleTrips.length === 1 ? "trip" : "trips"}
      </span>
    </div>
  `;

  if (visibleTrips.length === 0) {
    html += isHistory
      ? `
        <div class="empty completed-empty">
          <div class="emoji">🗃️</div>

          <h2>No trips currently completed</h2>

          <p>
            Once a trip is marked as Completed,
            it will appear here.
          </p>
        </div>
      `
      : `
        <div class="empty">
          <div class="emoji">🧳</div>

          <h2>Your next adventure starts here</h2>

          <p>
            Create a trip to start comparing flights,
            planning spending and tracking savings.
          </p>

          <button class="btn btn-primary" data-action="new">
            + Create a trip
          </button>
        </div>
      `;
  } else {
    html += `
      <div class="trip-grid">
        ${visibleTrips.map(tripCard).join("")}
      </div>
    `;
  }

  $("#appContent").innerHTML = html;
}

/* ==========================================
   TRIP DETAIL DASHBOARD
========================================== */

function renderTripDetails() {
  const trip = getSelectedTrip();

  if (!trip) return;

  const budget = num(trip.budget);
  const saved = totalSaved(trip);
  const remaining = budget - saved;
  const progress = savingsProgress(trip);

  $("#pageTitle").textContent = trip.destination;
  $("#pageSubtitle").textContent = trip.name;

  let html = `
    <button class="btn-link back" data-action="back">
      ← All trips
    </button>

    <div class="detail-meta">
      <span class="badge ${getStatusClass(trip)}">
        ${escapeHTML(trip.status)}
      </span>

      <span>
        📅 ${niceDate(trip.departure)}
        —
        ${niceDate(trip.returnDate)}
      </span>
    </div>

    <div class="detail-top">
      <div class="pill-row">
        <span class="pill">
          ${(trip.options || []).length} travel options
        </span>

        <span class="pill">
          ${(trip.savings || []).length} saving periods
        </span>
      </div>

      <div class="detail-actions">
        <button
          class="btn btn-outline btn-small"
          data-action="edit-trip"
        >
          Edit trip
        </button>

        <button
          class="btn btn-outline btn-small"
          data-action="change-status"
        >
          Change status
        </button>

        <button
          class="btn btn-danger btn-small"
          data-action="delete-trip"
        >
          Delete
        </button>
      </div>
    </div>

    <div class="stats" style="margin-top: 19px">
      ${statCard("Savings target", money(budget), "Your full trip budget")}

      ${statCard(
        "Currently saved",
        money(saved),
        "Recorded contributions",
        "teal",
      )}

      ${statCard(
        "Still to save",
        money(Math.max(0, remaining)),
        remaining < 0
          ? `${money(-remaining)} over target`
          : "Until you reach your goal",
        remaining <= 0 ? "positive" : "",
      )}

      ${statCard(
        "Savings progress",
        `${budget > 0 ? ((saved / budget) * 100).toFixed(2) : "0.00"}%`,
        "Of your savings target",
      )}
    </div>

    <section class="panel">
      <div class="panel-head">
        <div>
          <h2>Savings progress</h2>
          <p>
            ${money(saved)} saved out of ${money(budget)}
          </p>
        </div>
      </div>

      ${progressBar(progress)}
    </section>
  `;

  html += window.voyafundraFeatures?.renderInsights(trip) || "";
  html += renderTravelOptions(trip);
  html += renderSavingsTracker(trip);
  html += window.voyafundraFeatures?.renderChecklist(trip) || "";

  html += `
    <section class="panel">
      <div class="panel-head">
        <div>
          <h2>Trip notes</h2>

          <p>
            ${
              trip.notes
                ? escapeHTML(trip.notes)
                : "Add notes from Edit trip to keep booking details, ideas, and memories together."
            }
          </p>
        </div>
      </div>
    </section>
  `;

  $("#appContent").innerHTML = html;
}

/* ==========================================
   FLIGHT & TRAVEL COMPARISON TABLE
========================================== */

function renderTravelOptions(trip) {
  const options = trip.options || [];
  const budget = num(trip.budget);

  let html = `
    <section class="panel">
      <div class="panel-head">
        <div>
          <h2>✈ Flight & trip cost comparison</h2>

          <p>
            Ticket in MVR + bank USD purchase × MVR rate
            + stay + extras
          </p>
        </div>

        <button
          class="btn btn-primary btn-small"
          data-action="add-option"
        >
          ＋ Add option
        </button>
      </div>
  `;

  if (options.length === 0) {
    html += `
      <div class="no-data">
        No options yet. Add flight prices and stay costs
        to compare total budgets.
      </div>
    `;
  } else {
    const rows = options
      .map((option) => {
        const cost = travelCost(option);
        const remaining = budget - cost;

        return `
        <tr>
          <td>
            <strong>${escapeHTML(option.name)}</strong>
          </td>

          <td class="number">${money(option.ticket)}</td>
          <td class="number">${usd(option.dollars)}</td>
          <td class="number">${num(option.rate).toFixed(3)}</td>
          <td class="number">${money(option.stay)}</td>
          <td class="number">${money(option.other)}</td>

          <td class="number">
            <strong>${money(cost)}</strong>
          </td>

          <td class="number ${remaining >= 0 ? "positive" : "negative"}">
            ${money(remaining)}
          </td>

          <td>
            <div class="inline-actions">
              <button
                class="btn-link"
                data-action="edit-option"
                data-id="${escapeHTML(option.id)}"
              >
                Edit
              </button>

              <button
                class="btn-link negative"
                data-action="delete-option"
                data-id="${escapeHTML(option.id)}"
              >
                ×
              </button>
            </div>
          </td>
        </tr>
      `;
      })
      .join("");

    html += `
      <div class="table-scroll">
        <table class="data-table">
          <thead>
            <tr>
              <th>Option</th>
              <th class="number">Ticket</th>
              <th class="number">Bank USD</th>
              <th class="number">Rate</th>
              <th class="number">Stay</th>
              <th class="number">Extras</th>
              <th class="number">Total cost</th>
              <th class="number">Budget left</th>
              <th>Actions</th>
            </tr>
          </thead>

          <tbody>${rows}</tbody>
        </table>
      </div>
    `;
  }

  const cheapest = options.length ? Math.min(...options.map(travelCost)) : null;

  html += `
    <div class="rate-info">
      Bank USD is the amount of dollars you intend
      to purchase, not the ticket price in USD.

      Exchange rates are entered manually.

      ${
        cheapest === null
          ? ""
          : `
            Cheapest option: ${money(cheapest)}
            (${money(budget - cheapest)} budget remaining).
          `
      }
    </div>
    </section>
  `;

  return html;
}

/* ==========================================
   MONTHLY SAVINGS TRACKER
========================================== */

function renderSavingsTracker(trip) {
  const people = getPeople(trip);
  const savings = trip.savings || [];

  let html = `
    <section class="panel">
      <div class="panel-head">
        <div>
          <h2>💰 Monthly savings tracker</h2>

          <p>
            ${people.length} saver${people.length === 1 ? "" : "s"}
            · Monthly target ${money(monthlyTarget(trip))}
            · Total planned ${money(totalPlanned(trip))}
          </p>
        </div>

        <button
          class="btn btn-primary btn-small"
          data-action="add-saving"
        >
          ＋ Add month
        </button>
      </div>
  `;

  if (savings.length === 0) {
    html += `
      <div class="no-data">
        No monthly entries yet. Add your first savings
        month, or edit the trip to set a starting month.
      </div>
    `;
  } else {
    const plannedHeaders = people
      .map(
        (person) => `
        <th class="number">
          ${escapeHTML(person.name)} target
        </th>
      `,
      )
      .join("");

    const savedHeaders = people
      .map(
        (person) => `
        <th class="number">
          ${escapeHTML(person.name)} saved
        </th>
      `,
      )
      .join("");

    const rows = savings
      .map((row) => {
        const plannedTotal = people.reduce(
          (total, person) => total + getContribution(row, person, "planned"),
          0,
        );

        const savedTotal = people.reduce(
          (total, person) => total + getContribution(row, person, "saved"),
          0,
        );

        return `
        <tr>
          <td>
            <strong>${escapeHTML(row.month)}</strong>
          </td>

          ${people
            .map(
              (person) => `
            <td class="number">
              ${money(getContribution(row, person, "planned"))}
            </td>
          `,
            )
            .join("")}

          <td class="number">
            ${money(plannedTotal)}
          </td>

          ${people
            .map(
              (person) => `
            <td class="number">
              ${money(getContribution(row, person, "saved"))}
            </td>
          `,
            )
            .join("")}

          <td class="number teal">
            <strong>${money(savedTotal)}</strong>
          </td>

          <td>
            <div class="inline-actions">
              <button
                class="btn-link"
                data-action="edit-saving"
                data-id="${escapeHTML(row.id)}"
              >
                Edit
              </button>

              <button
                class="btn-link negative"
                data-action="delete-saving"
                data-id="${escapeHTML(row.id)}"
              >
                ×
              </button>
            </div>
          </td>
        </tr>
      `;
      })
      .join("");

    const plannedFooters = people
      .map(
        (person) => `
      <td class="number">
        ${money(
          savings.reduce(
            (total, row) => total + getContribution(row, person, "planned"),
            0,
          ),
        )}
      </td>
    `,
      )
      .join("");

    const savedFooters = people
      .map(
        (person) => `
      <td class="number">
        ${money(
          savings.reduce(
            (total, row) => total + getContribution(row, person, "saved"),
            0,
          ),
        )}
      </td>
    `,
      )
      .join("");

    html += `
      <div class="table-scroll">
        <table class="data-table">
          <thead>
            <tr>
              <th>Month</th>
              ${plannedHeaders}
              <th class="number">Planned total</th>
              ${savedHeaders}
              <th class="number">Saved total</th>
              <th>Actions</th>
            </tr>
          </thead>

          <tbody>${rows}</tbody>

          <tfoot>
            <tr>
              <td>Total</td>
              ${plannedFooters}

              <td class="number">
                ${money(totalPlanned(trip))}
              </td>

              ${savedFooters}

              <td class="number">
                ${money(totalSaved(trip))}
              </td>

              <td></td>
            </tr>
          </tfoot>
        </table>
      </div>
    `;
  }

  html += `
    <div class="rate-info">
      Savings target still to reach:
      <strong>
        ${money(Math.max(0, num(trip.budget) - totalSaved(trip)))}
      </strong>.

      Planned remaining contributions:
      <strong>
        ${money(Math.max(0, totalPlanned(trip) - totalSaved(trip)))}
      </strong>.

      These measure different things.
    </div>
    </section>
  `;

  return html;
}

/* ==========================================
   FORM FIELD HELPERS
========================================== */

function field(name, label, value = "", type = "text", options = {}) {
  const required = options.required ? "required" : "";
  const numberAttributes = type === "number" ? 'min="0" step="any"' : "";

  const placeholder = options.placeholder
    ? `placeholder="${escapeHTML(options.placeholder)}"`
    : "";

  return `
    <div class="field ${options.full ? "full" : ""}">
      <label for="f-${escapeHTML(name)}">
        ${escapeHTML(label)}
      </label>

      <input
        id="f-${escapeHTML(name)}"
        name="${escapeHTML(name)}"
        type="${type}"
        value="${escapeHTML(value)}"
        ${required}
        ${numberAttributes}
        ${placeholder}
      >

      <span class="hint">
        ${escapeHTML(options.hint || "")}
      </span>
    </div>
  `;
}

function selectField(name, label, value, choices) {
  const options = choices
    .map(
      (choice) => `
    <option
      value="${escapeHTML(choice)}"
      ${value === choice ? "selected" : ""}
    >
      ${escapeHTML(choice)}
    </option>
  `,
    )
    .join("");

  return `
    <div class="field">
      <label for="f-${escapeHTML(name)}">
        ${escapeHTML(label)}
      </label>

      <select
        name="${escapeHTML(name)}"
        id="f-${escapeHTML(name)}"
      >
        ${options}
      </select>
    </div>
  `;
}

/* ==========================================
   MODAL MANAGEMENT
========================================== */

function showModal(title, body, onSubmit) {
  $("#modalHeading").textContent = title;

  $("#modalBody").innerHTML = `
    <form id="activeForm">
      <div class="form-grid">
        ${body}
      </div>

      <div class="modal-actions">
        <button
          type="button"
          class="btn btn-outline"
          id="cancelModal"
        >
          Cancel
        </button>

        <button
          type="submit"
          class="btn btn-primary"
        >
          Save changes
        </button>
      </div>
    </form>
  `;

  $("#modalLayer").classList.remove("hidden");

  // Both the × button and Cancel must close every type of trip form.
  $("#cancelModal").onclick = closeModal;
  $("#modalClose").onclick = closeModal;

  // Replace only date/month inputs with Voyafundra-themed calendars.
  // Their original names/ISO values remain available to FormData.
  window.voyafundraCalendar?.mount($("#activeForm"));

  $("#activeForm").onsubmit = (event) => {
    event.preventDefault();

    const data = Object.fromEntries(
      new FormData(event.currentTarget).entries(),
    );

    if (onSubmit(data) !== false) {
      closeModal();
      render();
    }
  };

  $("#modalBody input, #modalBody select")?.focus();
}

function closeModal() {
  if (window.voyafundraV2?.status?.().writes > 0) {
    notify("Wait for the current expense or itinerary save to finish.");
    return;
  }
  window.voyafundraCalendar?.closeAll();
  $("#modalLayer").classList.add("hidden");
  $("#modalBody").innerHTML = "";
}

/* ==========================================
   SAVER EDITOR
========================================== */

function saverRow(person, index) {
  return `
    <div
      class="saver-row"
      data-id="${escapeHTML(person.id)}"
    >
      <div class="field">
        <label>Saver ${index + 1} name</label>

        <input
          data-saver-name
          required
          maxlength="50"
          value="${escapeHTML(person.name)}"
          placeholder="Name"
        >
      </div>

      <div class="field">
        <label>Monthly target (MVR)</label>

        <input
          data-saver-target
          type="number"
          min="0"
          step="any"
          required
          value="${num(person.monthlyTarget)}"
        >
      </div>

      <button
        class="btn btn-outline btn-small saver-remove"
        type="button"
        data-remove-saver
        aria-label="Remove saver"
      >
        ×
      </button>
    </div>
  `;
}

function readSavers() {
  return [...document.querySelectorAll("#peopleEditor .saver-row")].map(
    (row) => ({
      id: row.dataset.id,
      name: row.querySelector("[data-saver-name]").value.trim(),
      monthlyTarget: num(row.querySelector("[data-saver-target]").value),
    }),
  );
}

/* ==========================================
   CREATE & EDIT TRIP
========================================== */

function tripForm(existing = null) {
  const trip = existing || {};
  const people = getPeople(trip);
  const isNew = !existing;

  const locationInput = `
    <div class="field full location-wrap">
      <label for="f-destination">
        Destination (city)
      </label>

      <input
        id="f-destination"
        name="destination"
        type="text"
        autocomplete="off"
        required
        value="${escapeHTML(trip.destination || "")}"
        placeholder="Start typing Colombo, Malé, Dubai..."
      >

      <div
        class="location-suggestions hidden"
        id="locationSuggestions"
        role="listbox"
      ></div>

      <span class="hint" id="locationHint">
        Choose a suggested location when online.
        You can type manually if offline.
      </span>
    </div>
  `;

  const saverEditor = `
    <div class="field full">
      <label>People saving for this trip</label>

      <div id="peopleEditor" class="people-editor">
        ${people.map(saverRow).join("")}
      </div>

      <button
        class="btn btn-outline btn-small"
        type="button"
        id="addSaver"
      >
        ＋ Add saver
      </button>

      <span class="hint">
        Set each person's monthly savings target.
      </span>
    </div>
  `;

  const body = [
    field("name", "Trip name", trip.name || "", "text", {
      required: true,
      placeholder: "January getaway",
    }),

    locationInput,

    field("departure", "Departure date", trip.departure || "", "date"),

    field("returnDate", "Return date", trip.returnDate || "", "date"),

    field(
      "budget",
      "Savings target / trip budget (MVR)",
      trip.budget ?? 34000,
      "number",
      { required: true },
    ),

    selectField("status", "Trip status", trip.status || "Planning", [
      "Planning",
      "Upcoming",
      "Completed",
    ]),

    saverEditor,

    field(
      "startMonth",
      "First savings month",
      trip.startMonth || defaultStartMonth(),
      "month",
      {
        hint: "Used to generate monthly savings rows.",
      },
    ),

    field(
      "monthCount",
      "Number of savings months",
      trip.monthCount ?? 4,
      "number",
      {
        hint: "Maximum 60 months. Existing savings are preserved.",
      },
    ),

    field("notes", "Trip notes", trip.notes || "", "text", {
      full: true,
      placeholder: "Optional notes",
    }),
  ].join("");

  showModal(existing ? "Edit trip" : "Create a trip", body, (data) => {
    const savers = readSavers();

    if (!savers.length || savers.some((p) => !p.name)) {
      notify("Add at least one saver with a name.");
      return false;
    }

    if (data.departure && data.returnDate && data.returnDate < data.departure) {
      notify("Return date must be after departure.");
      return false;
    }

    const monthCount = Number(data.monthCount);

    if (!Number.isInteger(monthCount) || monthCount < 0 || monthCount > 60) {
      notify("Savings months must be between 0 and 60.");
      return false;
    }

    const updated = {
      ...trip,
      id: existing?.id || generateId(),
      name: data.name.trim(),
      destination: data.destination.trim(),
      departure: data.departure,
      returnDate: data.returnDate,
      budget: num(data.budget),
      status: data.status,
      people: savers,
      startMonth: data.startMonth || defaultStartMonth(),
      monthCount,
      notes: data.notes.trim(),
      options: existing?.options || [],
      savings: existing?.savings
        ? JSON.parse(JSON.stringify(existing.savings)) : [],
      checklist: existing?.checklist || [],
      createdAt: existing?.createdAt || new Date().toISOString(),
    };

    if (!updated.name || !updated.destination) {
      notify("Enter a trip name and destination.");
      return false;
    }

    if (isNew) {
      for (let index = 0; index < monthCount; index++) {
        updated.savings.push({
          id: generateId(),
          month: nextMonth(updated.startMonth, index),
          contributions: Object.fromEntries(
            savers.map((person) => [
              person.id,
              {
                planned: person.monthlyTarget,
                saved: 0,
              },
            ]),
          ),
        });
      }
    } else {
      // Preserve existing monthly savings.
      for (const row of updated.savings) {
        if (!row.contributions) {
          row.contributions = {};

          for (const person of people) {
            row.contributions[person.id] = {
              planned: getContribution(row, person, "planned"),
              saved: getContribution(row, person, "saved"),
            };
          }
        }

        for (const person of savers) {
          if (!row.contributions[person.id]) {
            row.contributions[person.id] = {
              planned: person.monthlyTarget,
              saved: 0,
            };
          }
        }
      }
    }

    // A saver who owns USD savings must not be removed by editing the roster.
    // A reduction in recorded MVR must never leave USD purchases unfunded.
    try {
      if ((existing?.usdPurchases || []).some(purchase =>
        !savers.some(person => person.id === purchase.personId))) {
        throw new Error(
          "A saver has USD purchases. Delete or reassign those purchases before removing them."
        );
      }
      window.voyafundraV2Core?.ensureUsdSavingsCovered(updated);
    } catch (error) {
      notify(error.message);
      return false;
    }

    if (existing) {
      Object.assign(existing, updated);
    } else {
      trips.unshift(updated);
      selectedTripId = updated.id;
    }

    saveTrips(updated.id);
    notify("Trip change queued — wait for cloud confirmation.");

    return true;
  });

  $("#addSaver").onclick = () => {
    const wrapper = document.createElement("div");

    wrapper.innerHTML = saverRow(
      {
        id: generateId(),
        name: "",
        monthlyTarget: 0,
      },
      $("#peopleEditor").children.length,
    );

    $("#peopleEditor").append(wrapper.firstElementChild);
  };

  $("#peopleEditor").onclick = (event) => {
    const removeButton = event.target.closest("[data-remove-saver]");

    if (!removeButton) return;

    if ($("#peopleEditor").children.length <= 1) {
      notify("A trip needs at least one saver.");
      return;
    }

    removeButton.closest(".saver-row").remove();
  };

  setupLocationAutocomplete();
}

/* ==========================================
   LOCATION AUTOCOMPLETE
========================================== */

function setupLocationAutocomplete() {
  const input = $("#f-destination");
  const list = $("#locationSuggestions");
  const hint = $("#locationHint");

  let timer;
  let controller;
  let choices = [];

  input.addEventListener("input", () => {
    clearTimeout(timer);
    controller?.abort();

    const query = input.value.trim();

    list.classList.add("hidden");

    if (query.length < 3) {
      hint.textContent = "Enter at least 3 characters for suggestions.";

      return;
    }

    hint.textContent = "Searching real locations…";

    timer = setTimeout(async () => {
      try {
        controller = new AbortController();

        const url =
          "https://geocoding-api.open-meteo.com/v1/search" +
          `?name=${encodeURIComponent(query)}` +
          "&count=8&language=en&format=json";

        const response = await fetch(url, {
          signal: controller.signal,
        });

        if (!response.ok) {
          throw new Error("Location service unavailable");
        }

        const data = await response.json();

        if (input.value.trim() !== query) return;

        choices = (data.results || []).map((place) => {
          return [place.name, place.admin1, place.country]
            .filter(Boolean)
            .filter((value, index, array) => array.indexOf(value) === index)
            .join(", ");
        });

        list.innerHTML = choices
          .map(
            (name, index) => `
          <button
            type="button"
            class="location-option"
            data-index="${index}"
            role="option"
          >
            ${escapeHTML(name)}
          </button>
        `,
          )
          .join("");

        list.classList.toggle("hidden", choices.length === 0);

        hint.textContent = choices.length
          ? "Select a suggestion to use its official place name."
          : "No matching cities found. You can type manually.";
      } catch (error) {
        if (error.name !== "AbortError") {
          hint.textContent = "Location lookup unavailable. Enter manually.";
        }
      }
    }, 320);
  });

  list.addEventListener("click", (event) => {
    const button = event.target.closest("[data-index]");

    if (!button) return;

    input.value = choices[Number(button.dataset.index)];

    list.classList.add("hidden");
    hint.textContent = "Location selected.";
  });

  input.addEventListener("keydown", (event) => {
    if (event.key === "Escape") {
      list.classList.add("hidden");
    }
  });
}

/* ==========================================
   ADD & EDIT TRAVEL OPTIONS
========================================== */

function travelOptionForm(existing = null) {
  const trip = getSelectedTrip();
  const option = existing || {};

  const body = [
    field("name", "Option name", option.name || "", "text", {
      required: true,
      full: true,
      placeholder: "FlyDubai – Morning flight",
    }),

    field("ticket", "Ticket price (MVR)", option.ticket ?? 0, "number", {
      required: true,
    }),

    field("dollars", "USD purchased from bank", option.dollars ?? 0, "number", {
      required: true,
    }),

    field("rate", "Bank rate (MVR per USD)", option.rate ?? 15.42, "number", {
      required: true,
      hint: "Example: 15.42 MVR for 1 USD",
    }),

    field("stay", "Stay / accommodation (MVR)", option.stay ?? 0, "number", {
      required: true,
    }),

    field("other", "Other planned expenses (MVR)", option.other ?? 0, "number"),
  ].join("");

  showModal(
    existing ? "Edit travel option" : "Add travel option",
    body,
    (data) => {
      if (!data.name.trim()) {
        notify("Enter an option name.");
        return false;
      }

      const updated = {
        id: existing?.id || generateId(),
        name: data.name.trim(),
        ticket: num(data.ticket),
        dollars: num(data.dollars),
        rate: num(data.rate),
        stay: num(data.stay),
        other: num(data.other),
      };

      if (existing) {
        Object.assign(existing, updated);
      } else {
        trip.options.push(updated);
      }

      saveTrips(trip.id);
      notify("Travel option queued — wait for cloud confirmation.");

      return true;
    },
  );
}

/* ==========================================
   ADD & EDIT MONTHLY SAVINGS
========================================== */

function savingsForm(existing = null) {
  const trip = getSelectedTrip();
  const row = existing || {};
  const people = getPeople(trip);

  let body = field("month", "Month / period", row.month || "", "text", {
    required: true,
    full: true,
    placeholder: "Oct 2026",
  });

  for (const person of people) {
    body += field(
      `plan_${person.id}`,
      `${person.name} planned (MVR)`,
      existing ? getContribution(row, person, "planned") : person.monthlyTarget,
      "number",
      { required: true },
    );

    body += field(
      `saved_${person.id}`,
      `${person.name} actually saved (MVR)`,
      existing ? getContribution(row, person, "saved") : 0,
      "number",
      { required: true },
    );
  }

  showModal(
    existing ? "Edit savings month" : "Add savings month",
    body,
    (data) => {
      if (!data.month.trim()) {
        notify("Enter the month or period.");
        return false;
      }

      const contributions = Object.fromEntries(
        people.map((person) => [
          person.id,
          {
            planned: num(data[`plan_${person.id}`]),
            saved: num(data[`saved_${person.id}`]),
          },
        ]),
      );

      const updated = {
        ...row,
        id: existing?.id || generateId(),
        month: data.month.trim(),
        contributions,
      };

      // Do not allow an edited savings month to reduce the saver’s balance
      // below MVR already exchanged for USD at historical purchase rates.
      try {
        const newSavings=existing
          ? trip.savings.map(row => row.id === existing.id ? updated : row)
          : [...trip.savings, updated];
        window.voyafundraV2Core?.ensureUsdSavingsCovered({
          ...trip, savings:newSavings
        });
      } catch(error) {
        notify(error.message);
        return false;
      }

      if (existing) {
        Object.assign(existing, updated);
      } else {
        trip.savings.push(updated);
      }

      saveTrips(trip.id);
      notify("Savings change queued — wait for cloud confirmation.");

      return true;
    },
  );
}

/* ==========================================
   CHANGE TRIP STATUS
========================================== */

function changeTripStatus(trip) {
  const choices = ["Planning", "Upcoming", "Completed"];

  const body = selectField(
    "status",
    "Choose trip status",
    trip.status,
    choices,
  );

  showModal("Change trip status", body, (data) => {
    trip.status = data.status;

    saveTrips(trip.id);

    // Return to the appropriate trip list.
    selectedTripId = null;

    currentView = data.status === "Completed" ? "history" : "all";

    notify("Trip status change queued — wait for cloud confirmation.");

    return true;
  });
}

/* ==========================================
   DELETE CONFIRMATION
========================================== */

function confirmRemove(message, callback, tripId, options = {}) {
  if (!window.confirm(message)) return;

  if (options.deleteTrip) {
    // Keep the complete trip on screen until Supabase confirms the delete.
    // If a newer version exists on another device, leave this copy intact.
    const pending = saveTrips(tripId, { deleteTrip: true });
    if (!pending) return;
    notify("Deleting trip from the cloud...");
    void pending.then((confirmed) => {
      if (!confirmed) return;
      callback();
      render();
      notify("Trip deleted.");
    }).catch(() => {
      notify("Deletion not confirmed. Your trip is still available.");
    });
    return;
  }

  callback();
  saveTrips(tripId);
  render();
  notify("Change recorded; synchronizing...");
}

/* ==========================================
   DARK MODE
========================================== */

function initializeTheme() {
  const toggle = $("#themeToggle");
  const icon = $("#themeIcon");
  const label = $("#themeLabel");
  if (!toggle) return;

  // New preference key intentionally starts in "system" mode even if an
  // older release saved a fixed light/dark preference.
  const systemThemeKey = "travelvault-theme-mode-v2";
  const deviceTheme = window.matchMedia("(prefers-color-scheme: dark)");

  function readMode() {
    try {
      const value = localStorage.getItem(systemThemeKey);
      return ["system", "light", "dark"].includes(value) ? value : "system";
    } catch {
      return "system";
    }
  }

  let mode = readMode();

  function applyTheme() {
    const dark = mode === "system" ? deviceTheme.matches : mode === "dark";
    document.body.classList.toggle("dark-mode", dark);
    document.documentElement.style.colorScheme = dark ? "dark" : "light";

    if (icon) icon.textContent = mode === "system" ? "◐" : dark ? "☀️" : "🌙";
    if (label) {
      label.textContent = mode === "system" ? "Device Theme" :
        mode === "dark" ? "Dark Mode" : "Light Mode";
    }
    toggle.setAttribute("aria-label", "Theme: " +
      (mode === "system" ? "follow device" : mode) +
      ". Activate to change theme mode.");
    toggle.setAttribute("title", "Theme mode: " + mode);
    toggle.setAttribute("aria-pressed", String(mode !== "system"));
  }

  toggle.addEventListener("click", () => {
    // Device → Light → Dark → Device.
    mode = mode === "system" ? "light" : mode === "light" ? "dark" : "system";
    try {
      localStorage.setItem(systemThemeKey, mode);
    } catch {
      // Theme still works for the current session if storage is unavailable.
    }
    applyTheme();
  });

  // Keep following phone/PC changes unless the user chose an override.
  const onDeviceChange = () => {
    if (mode === "system") applyTheme();
  };
  if (typeof deviceTheme.addEventListener === "function") {
    deviceTheme.addEventListener("change", onDeviceChange);
  } else if (typeof deviceTheme.addListener === "function") {
    deviceTheme.addListener(onDeviceChange);
  }

  window.addEventListener("storage", (event) => {
    if (event.key === systemThemeKey) {
      mode = readMode();
      applyTheme();
    }
  });
  applyTheme();
}

/* ==========================================
   NAVIGATION EVENT LISTENERS
========================================== */

$("#newTripBtn").addEventListener("click", () => {
  if (canStartTripEdit()) tripForm();
});

$("#allTripsNav").addEventListener("click", () => {
  selectedTripId = null;
  currentView = "all";

  render();
});

$("#historyNav").addEventListener("click", () => {
  selectedTripId = null;
  currentView = "history";

  render();
});
$("#settingsNav").addEventListener("click", () => {
  selectedTripId = null;
  currentView = "settings";
  render();
});
$("#mobileSettingsBtn").addEventListener("click", () => $("#settingsNav").click());

/* ==========================================
   MODAL - SAFE OUTSIDE CLICK HANDLING
========================================== */

// Track where the mouse press started.
let modalPointerStartedOutside = false;

// Record whether the initial mouse press
// happened on the modal background.
$("#modalLayer").addEventListener("pointerdown", (event) => {
  modalPointerStartedOutside = event.target === event.currentTarget;
});

// Only close when both the press and release
// happen directly on the modal background.
$("#modalLayer").addEventListener("pointerup", (event) => {
  const endedOutside = event.target === event.currentTarget;

  if (modalPointerStartedOutside && endedOutside) {
    closeModal();
  }

  modalPointerStartedOutside = false;
});

// Reset if the gesture is cancelled.
$("#modalLayer").addEventListener("pointercancel", () => {
  modalPointerStartedOutside = false;
});

/* ==========================================
   TRIP ACTION EVENT HANDLING
========================================== */

// Trip cards need Enter/Space activation as well as pointer clicks.
$("#appContent").addEventListener("keydown", (event) => {
  if (event.key !== "Enter" && event.key !== " ") return;
  const card = event.target.closest('.trip-card[data-action="open"]');
  if (!card || event.target !== card) return;
  event.preventDefault();
  card.click();
});

$("#appContent").addEventListener("click", (event) => {
  const button = event.target.closest("[data-action]");

  if (!button) return;

  const action = button.dataset.action;
  const id = button.dataset.id;
  const trip = getSelectedTrip();

  if (["new", "edit-trip", "change-status", "delete-trip", "add-option",
       "edit-option", "delete-option", "add-saving", "edit-saving",
       "delete-saving", "checklist-starter", "checklist-add",
       "checklist-edit", "checklist-toggle", "checklist-delete"].includes(action) &&
      !canStartTripEdit(trip?.id || null)) return;

  if (action.startsWith("checklist-")) {
    if (trip) window.voyafundraFeatures?.handleChecklistAction(action, trip, id, {
      field, selectField, showModal, saveTrips, notify, render, generateId, confirmRemove,
    });
    return;
  }

  switch (action) {
    case "settings-theme":
      $("#themeToggle").click();
      break;
    case "settings-backup": {
      const backup = $("#tripBackupPanel");
      if (backup) {backup.open = true; backup.scrollIntoView({behavior:"smooth"});}
      break;
    }
    case "settings-refresh":
      $("#refreshTripsBtn").click();
      break;
    case "settings-logout":
      $("#logoutBtn").click();
      break;
    case "new":
      tripForm();
      break;

    case "open":
      selectedTripId = id;
      render();
      break;

    case "back":
      selectedTripId = null;
      currentView = "all";
      render();
      break;

    case "edit-trip":
      if (trip) tripForm(trip);
      break;

    case "change-status":
      if (trip) changeTripStatus(trip);
      break;

    case "delete-trip":
      if (!trip) break;
      if (window.voyafundraV2?.status().unconfirmed) {
        notify("Resolve unconfirmed expense and itinerary drafts before deleting this trip.");
        break;
      }

      confirmRemove(
        `Permanently delete "${trip.name}" and all its data?`,
        () => {
          trips = trips.filter((item) => item.id !== trip.id);

          selectedTripId = null;
        },
        trip.id,
        { deleteTrip: true },
      );
      break;

    case "add-option":
      if (trip) travelOptionForm();
      break;

    case "edit-option":
      if (!trip) break;

      travelOptionForm(trip.options.find((option) => option.id === id));
      break;

    case "delete-option":
      if (!trip) break;

      confirmRemove("Delete this travel option?", () => {
        trip.options = trip.options.filter((option) => option.id !== id);
      }, trip.id);
      break;

    case "add-saving":
      if (trip) savingsForm();
      break;

    case "edit-saving":
      if (!trip) break;

      savingsForm(trip.savings.find((row) => row.id === id));
      break;

    case "delete-saving":
      if (!trip) break;
      try {
        window.voyafundraV2Core?.ensureUsdSavingsCovered({
          ...trip, savings: trip.savings.filter((row) => row.id !== id)
        });
      } catch (error) {
        notify(error.message);
        break;
      }

      confirmRemove("Delete this monthly savings entry?", () => {
        trip.savings = trip.savings.filter((row) => row.id !== id);
      }, trip.id);
      break;
  }
});

/* ==========================================
   VOYAFUNDRA FOOTER
========================================== */

const yearElement = document.getElementById("currentYear");

if (yearElement) {
  yearElement.textContent = new Date().getFullYear();
}

/* ==========================================
   INITIALIZE APPLICATION
========================================== */
// Follow the device theme by default, with optional manual overrides.
initializeTheme();

// Show an empty application until authentication
// has loaded the current user's cloud trips.
render();

// Authentication and cloud loading start in auth.js.
````````

### SOURCE: `auth.js`

Source Git blob: `96e031d99e1b4a09f29654c87654c444e306ea08` · 17281 original UTF-8 bytes.

````````javascript
"use strict";

/* ==========================================
   TRAVELVAULT AUTHENTICATION
========================================== */

const authScreen = document.getElementById("authScreen");
const authForm = document.getElementById("authForm");
const authEmail = document.getElementById("authEmail");
const authPassword = document.getElementById("authPassword");
const authMessage = document.getElementById("authMessage");

const signInBtn = document.getElementById("signInBtn");
const signUpBtn = document.getElementById("signUpBtn");
const logoutBtn = document.getElementById("logoutBtn");

/* ==========================================
   VOYAFUNDRA PASSWORD RECOVERY
========================================== */

const forgotPasswordBtn = document.getElementById("forgotPasswordBtn");
const forgotPasswordForm = document.getElementById("forgotPasswordForm");
const forgotEmail = document.getElementById("forgotEmail");
const sendResetBtn = document.getElementById("sendResetBtn");
const forgotBackBtn = document.getElementById("forgotBackBtn");
const resetPasswordForm = document.getElementById("resetPasswordForm");
const newPassword = document.getElementById("newPassword");
const confirmNewPassword = document.getElementById("confirmNewPassword");
const saveNewPasswordBtn = document.getElementById("saveNewPasswordBtn");
const resetBackBtn = document.getElementById("resetBackBtn");

// This marker prevents normal sign-in from loading private trips
// while Supabase is processing a recovery link.
const recoveryParameters = new URLSearchParams(window.location.search);
const recoveryHash = new URLSearchParams(window.location.hash.slice(1));
let recoveryActive =
  recoveryParameters.get("reset") === "1" ||
  recoveryHash.get("type") === "recovery";
let recoveryVerified = false;

function showSignInForm() {
  authForm.hidden = false;
  signUpBtn.hidden = false;
  forgotPasswordBtn.hidden = false;
  forgotPasswordForm.hidden = true;
  resetPasswordForm.hidden = true;
}

function showForgotPasswordForm() {
  authForm.hidden = true;
  signUpBtn.hidden = true;
  forgotPasswordBtn.hidden = true;
  resetPasswordForm.hidden = true;
  forgotPasswordForm.hidden = false;
  forgotEmail.value = authEmail.value.trim();
  showAuthMessage("");
  forgotEmail.focus();
}

function showRecoveryForm() {
  authForm.hidden = true;
  signUpBtn.hidden = true;
  forgotPasswordBtn.hidden = true;
  forgotPasswordForm.hidden = true;
  resetPasswordForm.hidden = false;
  setAuthenticated(false);
}

function clearRecoveryAddress() {
  // Recovery tokens should not remain in the displayed address.
  window.history.replaceState(null, "", window.location.pathname);
}

resetBackBtn.addEventListener("click", async () => {
  recoveryActive = false;
  recoveryVerified = false;
  clearRecoveryAddress();
  newPassword.value = "";
  confirmNewPassword.value = "";
  showSignInForm();
  try {
    // A recovery link can establish a temporary signed-in session.
    await supabaseClient.auth.signOut();
  } catch (error) {
    showAuthMessage("Could not exit the reset session. Reload the page.", "error");
    return;
  }
  showAuthMessage("You can request a fresh reset link if the previous one expired.");
});

forgotPasswordBtn.addEventListener("click", showForgotPasswordForm);
forgotBackBtn.addEventListener("click", () => {
  showSignInForm();
  showAuthMessage("");
});

forgotPasswordForm.addEventListener("submit", async (event) => {
  event.preventDefault();
  if (!forgotPasswordForm.reportValidity()) return;

  sendResetBtn.disabled = true;
  showAuthMessage("Requesting a password reset...");

  try {
    const redirectTo =
      window.location.origin + window.location.pathname + "?reset=1";
    const { error } = await supabaseClient.auth.resetPasswordForEmail(
      forgotEmail.value.trim(),
      { redirectTo },
    );
    if (error) throw error;

    // Same message whether or not the account exists.
    showAuthMessage(
      "If an account exists for this email, a reset link will be sent. Check your inbox and spam folder.",
      "success",
    );
  } catch (error) {
    showAuthMessage(
      error.message || "Could not send the reset link. Please try again.",
      "error",
    );
  } finally {
    sendResetBtn.disabled = false;
  }
});

resetPasswordForm.addEventListener("submit", async (event) => {
  event.preventDefault();
  if (!resetPasswordForm.reportValidity()) return;

  if (!recoveryVerified) {
    showAuthMessage(
      "This reset link could not be verified. Request a new reset email.",
      "error",
    );
    return;
  }

  if (newPassword.value !== confirmNewPassword.value) {
    showAuthMessage("Passwords do not match.", "error");
    return;
  }

  saveNewPasswordBtn.disabled = true;
  showAuthMessage("Updating password...");

  try {
    const { error } = await supabaseClient.auth.updateUser({
      password: newPassword.value,
    });
    if (error) throw error;

    newPassword.value = "";
    confirmNewPassword.value = "";
    recoveryActive = false;
    recoveryVerified = false;
    clearRecoveryAddress();
    showSignInForm();
    // End the temporary recovery session. The user must sign in again.
    const { error: signOutError } = await supabaseClient.auth.signOut();
    if (signOutError) throw signOutError;

    showAuthMessage(
      "Password updated. Sign in with your new password.",
      "success",
    );
  } catch (error) {
    showAuthMessage(
      error.message || "Password update failed. Try again.",
      "error",
    );
  } finally {
    saveNewPasswordBtn.disabled = false;
  }
});

/* ==========================================
   SESSION SETTINGS
========================================== */

const IDLE_TIMEOUT = 30 * 60 * 1000;
const ACTIVITY_THROTTLE = 3000;

let activeUserId = null;
let authSequence = 0;

let idleTimer = null;
let lastActivityRecorded = 0;
let logoutInProgress = false;

/* ==========================================
   AUTH UI
========================================== */

function showAuthMessage(message, type = "") {
  authMessage.textContent = message;
  authMessage.className = `auth-message ${type}`;
}

function setAuthenticated(authenticated) {
  document.body.classList.toggle("authenticated", authenticated);

  authScreen.classList.toggle("hidden", authenticated);

  logoutBtn.hidden = !authenticated;

  // Remove the loading screen only after
  // the correct account state is ready.
  document.body.classList.remove("auth-pending");

  if (authenticated) {
    authPassword.value = "";
    showAuthMessage("");
  }
}

function showAuthLoading(message) {
  document.body.classList.add("auth-pending");

  const loadingText = document.querySelector(".loading-content p");

  if (loadingText) {
    loadingText.textContent = message;
  }
}

/* ==========================================
   ACTIVITY STORAGE
========================================== */

function activityKey(userId) {
  return `travelvault.lastActivity.${userId}`;
}

function getLastActivity(userId) {
  try {
    return Number(localStorage.getItem(activityKey(userId))) || 0;
  } catch {
    return 0;
  }
}

function setLastActivity(userId, timestamp) {
  try {
    localStorage.setItem(activityKey(userId), String(timestamp));
  } catch {
    // Storage may be disabled.
  }
}

function clearLastActivity(userId) {
  if (!userId) return;

  try {
    localStorage.removeItem(activityKey(userId));
  } catch {
    // Ignore storage cleanup errors.
  }
}

/* ==========================================
   INACTIVITY TIMER
========================================== */

function stopIdleTimer() {
  clearTimeout(idleTimer);
  idleTimer = null;
}

function scheduleIdleCheck() {
  stopIdleTimer();

  if (!activeUserId || !cloudReady) {
    return;
  }

  const lastActivity = getLastActivity(activeUserId);
  const elapsed = Date.now() - lastActivity;

  const remaining = Math.max(0, IDLE_TIMEOUT - elapsed);

  idleTimer = setTimeout(() => {
    void checkIdleTimeout();
  }, remaining);
}

async function checkIdleTimeout() {
  if (!activeUserId || !cloudReady) {
    return;
  }

  const lastActivity = getLastActivity(activeUserId);

  if (Date.now() - lastActivity >= IDLE_TIMEOUT) {
    await logoutUser(true);
  } else {
    scheduleIdleCheck();
  }
}

function recordActivity() {
  if (!activeUserId || !cloudReady || logoutInProgress) {
    return;
  }

  const now = Date.now();

  if (now - lastActivityRecorded < ACTIVITY_THROTTLE) {
    return;
  }

  lastActivityRecorded = now;

  setLastActivity(activeUserId, now);
  scheduleIdleCheck();
}

function startIdleTracking(userId) {
  activeUserId = userId;

  // Preserve an existing activity timestamp
  // when restoring a session after refresh.
  if (!getLastActivity(userId)) {
    setLastActivity(userId, Date.now());
  }

  lastActivityRecorded = 0;
  scheduleIdleCheck();
}

/* ==========================================
   SIGN OUT
========================================== */

async function logoutUser(isAutomatic = false) {
  if (logoutInProgress) return;
  logoutInProgress = true;
  stopIdleTimer();
  logoutBtn.disabled = true;

  const userId = activeUserId;
  try {
    // A submitted edit can still fail after its promise settles. Never
    // equate "the queue is empty" with "everything reached Supabase".
    try {
      await waitForCloudSaves();
    } catch (saveError) {
      console.warn("Sign-out check found a failed cloud write:", saveError);
    }

    if (cloudWritesPending > 0 || window.voyafundraBackup?.isBusy?.()) {
      throw new Error("Wait for the backup restore or current saves to finish.");
    }
    // Full-account restoration uses its own write loop rather than the
    // ordinary per-trip queue. Never sign out while those writes are active.
    if (cloudWritesPending > 0 || window.voyafundraBackup?.isBusy?.()) {
      throw new Error("Wait for the current trip save or backup restore to finish.");
    }

    const openEditor = !document.getElementById("modalLayer")
      ?.classList.contains("hidden");
    if (openEditor) {
      throw new Error("Close or save the open form before signing out.");
    }

    const v2Status = window.voyafundraV2?.status?.();
    const unconfirmed = !!cloudSaveError || cloudUnsavedTripIds.size > 0 ||
      cloudRecoveryPendingDrafts.length > 0 || !!cloudRecoveryReadError ||
      !!v2Status?.unconfirmed;
    if (unconfirmed) {
      if (!isAutomatic) {
        window.voyafundraUX?.showRecovery?.();
        window.voyafundraUX?.showDrafts?.();
        window.voyafundraV2?.showDrafts?.();
        throw new Error(
          "Some trip changes have not been confirmed by Supabase. " +
          "Review the saved drafts or conflicts before logging out."
        );
      }

      // Privacy: automatic sign-out may proceed after inactivity ONLY when
      // all in-memory unsaved edits have verified persistent recovery copies.
      // Restored-but-unreviewed drafts stay stored for the next login.
      const stored = !!window.voyafundraDrafts &&
        window.voyafundraDrafts.covers(userId,
          Array.from(cloudUnsavedTripIds));
      if (!stored || cloudRecoveryStorageFaults.size > 0 ||
          cloudRecoveryReadError || v2Status?.protected === false ||
          (v2Status?.writes || 0) > 0) {
        throw new Error(
          "Session expiration delayed: unconfirmed edits have no verified local backup."
        );
      }
    }

    const { error } = await supabaseClient.auth.signOut();
    if (error) throw error;
    clearLastActivity(userId);
    if (isAutomatic) {
      console.log("Voyafundra: Session closed after inactivity.");
    }
    // Session listener clears only in-memory trip data. Stored recovery
    // drafts are scoped to this account and remain available at next login.
  } catch (error) {
    console.error("Logout paused:", error);
    if (isAutomatic) {
      // Keep the local copy available when browser storage is unavailable.
      // Retry the idle check in one minute instead of looping immediately.
      showAuthMessage(error.message +
        " Keep this browser tab open and secure the changes.", "error");
      window.voyafundraUX?.setStatus("error",
        "Automatic sign-out paused: unresolved edits need protection");
      idleTimer = setTimeout(() => void checkIdleTimeout(), 60 * 1000);
    } else {
      window.alert("Could not log out safely: " + error.message);
      scheduleIdleCheck();
    }
  } finally {
    logoutBtn.disabled = false;
    logoutInProgress = false;
  }
}

logoutBtn.addEventListener("click", () => {
  void logoutUser(false);
});

/* ==========================================
   AUTHENTICATION SESSION
========================================== */

async function handleAuthSession(session) {
  const sequence = ++authSequence;

  if (recoveryActive) {
    // Reset links create a temporary Supabase auth session.
    // Do not treat that session as normal app sign-in.
    stopIdleTimer();
    activeUserId = null;
    clearCloudTrips();
    showRecoveryForm();
    if (!recoveryVerified) {
      showAuthMessage(
        "Verifying your reset link. If it does not complete, request a new link.",
      );
    }
    return;
  }
  const user = session?.user;

  if (!user) {
    stopIdleTimer();

    activeUserId = null;

    clearCloudTrips();
    setAuthenticated(false);

    return;
  }

  // A loaded session does not need reloading.
  if (activeUserId === user.id && cloudReady) {
    return;
  }

  showAuthLoading("Loading your trips...");

  const lastActivity = getLastActivity(user.id);

  // Do not restore a session that has been
  // inactive for 30 minutes or longer.
  if (lastActivity && Date.now() - lastActivity >= IDLE_TIMEOUT) {
    activeUserId = user.id;

    await logoutUser(true);
    return;
  }

  try {
    const loaded = await loadCloudTrips(user);

    if (sequence !== authSequence || !loaded) {
      return;
    }

    startIdleTracking(user.id);
    setAuthenticated(true);

    console.log("TravelVault: Account and trips loaded.");
  } catch (error) {
    if (sequence !== authSequence) {
      return;
    }

    activeUserId = null;

    stopIdleTimer();
    clearCloudTrips();
    setAuthenticated(false);

    showAuthMessage(error.message || "Could not load your trips.", "error");
  }
}

/* ==========================================
   SIGN IN
========================================== */

authForm.addEventListener("submit", async (event) => {
  event.preventDefault();

  signInBtn.disabled = true;
  showAuthMessage("Signing in...");

  try {
    const { error } = await supabaseClient.auth.signInWithPassword({
      email: authEmail.value.trim(),
      password: authPassword.value,
    });

    if (error) {
      throw error;
    }

    // Auth listener handles the dashboard.
  } catch (error) {
    showAuthMessage(error.message, "error");
  } finally {
    signInBtn.disabled = false;
  }
});

/* ==========================================
   SIGN UP
========================================== */

signUpBtn.addEventListener("click", async () => {
  if (!authForm.reportValidity()) {
    return;
  }

  signUpBtn.disabled = true;
  showAuthMessage("Creating your account...");

  try {
    const { data, error } = await supabaseClient.auth.signUp({
      email: authEmail.value.trim(),
      password: authPassword.value,

      options: {
        emailRedirectTo: window.location.origin + window.location.pathname,
      },
    });

    if (error) {
      throw error;
    }

    if (!data.session) {
      showAuthMessage("Check your email for a confirmation link.", "success");
    }
  } catch (error) {
    showAuthMessage(error.message, "error");
  } finally {
    signUpBtn.disabled = false;
  }
});

/* ==========================================
   USER ACTIVITY LISTENERS
========================================== */

["pointerdown", "keydown", "scroll", "mousemove", "touchstart"].forEach(
  (eventName) => {
    document.addEventListener(eventName, recordActivity, { passive: true });
  },
);

// Check when returning to an inactive tab.
document.addEventListener("visibilitychange", () => {
  if (!document.hidden) {
    void checkIdleTimeout();
  }
});

// Check the persisted timeout when returning
// to a page from the browser's back/forward cache.
window.addEventListener("pageshow", () => {
  void checkIdleTimeout();
});

// React to activity updates from another
// tab on the same browser origin.
window.addEventListener("storage", (event) => {
  if (activeUserId && event.key === activityKey(activeUserId)) {
    scheduleIdleCheck();
  }
});

/* ==========================================
   SUPABASE AUTH LISTENER
========================================== */

supabaseClient.auth.onAuthStateChange((event, session) => {
  if (event === "PASSWORD_RECOVERY") {
    recoveryActive = true;
    recoveryVerified = true;
    setTimeout(() => {
      showRecoveryForm();
      showAuthMessage("Reset link verified. Enter your new password.", "success");
    }, 0);
    return;
  }

  if (
    event === "INITIAL_SESSION" ||
    event === "SIGNED_IN" ||
    event === "SIGNED_OUT"
  ) {
    // Avoid running async Supabase queries
    // directly inside the auth callback.
    setTimeout(() => {
      void handleAuthSession(session);
    }, 0);
  }
});
````````

### SOURCE: `conflict-recovery.js`

Source Git blob: `ef2c6acf0440e8d133f11bdd3fa999ae60ca68e0` · 8041 original UTF-8 bytes.

````````javascript
"use strict";

/* Cross-device conflict review. Never merge or overwrite without an
   explicit choice. The server increments revision on every trip change,
   and stale updates/deletes are rejected by revision filters. */
(() => {
  const clone = (value) => value == null ? null : JSON.parse(JSON.stringify(value));

  function assertReady(id) {
    if (!cloudReady || !cloudUserId || !id ||
        !cloudUnsavedTripIds.has(id)) {
      throw new Error("This trip no longer has an unresolved save.");
    }
    if (!navigator.onLine) throw new Error("Reconnect before reviewing cloud changes.");
    if (cloudWritesPending > 0) {
      throw new Error("Wait for current trip saves to finish.");
    }
  }

  function assertReviewFresh(review, expectedGeneration) {
    if (!review || cloudUserId !== review.userId ||
        cloudEpoch !== review.epoch || !cloudReady ||
        cloudWriteGeneration !== expectedGeneration ||
        !cloudUnsavedTripIds.has(review.id)) {
      throw new Error("The trip or account changed. Review the latest versions again.");
    }
    const local = trips.find((item) => item.id === review.id) || null;
    if (JSON.stringify(local) !== JSON.stringify(review.local)) {
      throw new Error("Local trip changed. Review it again before resolving.");
    }
  }

  async function readCloudRow(id, userId) {
    const { data, error } = await supabaseClient
      .from("trips")
      .select("id, trip_data, updated_at, revision")
      .eq("user_id", userId)
      .eq("id", id)
      .maybeSingle();
    if (error) throw new Error("Could not compare with the cloud: " + error.message);
    return data;
  }

  async function review(id) {
    assertReady(id);
    const userId = cloudUserId;
    const epoch = cloudEpoch;
    const generation = cloudWriteGeneration;
    const local = clone(trips.find((item) => item.id === id) || null);
    const row = await readCloudRow(id, userId);
    const result = {
      id, userId, epoch, generation, local,
      remote: row?.trip_data && typeof row.trip_data === "object"
        ? clone({ ...row.trip_data, id: row.id }) : null,
      updatedAt: row?.updated_at ?? null,
      revision: row?.revision ?? null,
      // A second tab may save a newer draft while the comparison is open.
      // Never erase that other tab's journal entry after resolving this one.
      draftToken: window.voyafundraDrafts
        ? window.voyafundraDrafts.readEntry(userId, id)?.token ?? null
        : null,
    };
    assertReviewFresh(result, generation);
    return result;
  }

  function finishResolution(id, message, draftToken) {
    // Only delete the journal entry that belonged to this comparison.
    // Another tab may have replaced the entry with a newer local edit.
    if (window.voyafundraDrafts && cloudUserId && draftToken) {
      window.voyafundraDrafts.forget(cloudUserId, id, draftToken);
    }
    cloudRestoredDrafts.delete(id);
    cloudRecoveryStorageFaults.delete(id);
    cloudUnsavedTripIds.delete(id);
    cloudTripSaveSequence.delete(id);
    if (cloudUnsavedTripIds.size === 0) {
      cloudSaveError = null;
      // The old rejected queue has settled; allow logout/update checks again.
      if (cloudWritesPending === 0) cloudWriteQueue = Promise.resolve();
      window.voyafundraUX?.setStatus("saved", message);
    } else {
      window.voyafundraUX?.setStatus("error",
        "Other trip edits are still unconfirmed — review them too");
    }
  }

  async function useCloud(reviewed) {
    if (!reviewed) throw new Error("Review the latest versions first.");
    assertReady(reviewed.id);
    assertReviewFresh(reviewed, reviewed.generation);
    const row = await readCloudRow(reviewed.id, reviewed.userId);
    assertReviewFresh(reviewed, reviewed.generation);
    if ((row?.revision ?? null) !== reviewed.revision) {
      throw new Error("Cloud version changed again. Compare both versions again.");
    }

    const idx = trips.findIndex((item) => item.id === reviewed.id);
    if (row && row.trip_data && typeof row.trip_data === "object") {
      const remote = clone({ ...row.trip_data, id: row.id });
      if (idx >= 0) trips[idx] = remote;
      else trips.unshift(remote);
      cloudTripVersions.set(reviewed.id, row.updated_at);
      cloudTripRevisions.set(reviewed.id, row.revision);
    } else {
      // A deletion on the other device is also an explicit choice to accept.
      if (idx >= 0) trips.splice(idx, 1);
      cloudTripVersions.delete(reviewed.id);
      cloudTripRevisions.delete(reviewed.id);
      if (selectedTripId === reviewed.id) selectedTripId = null;
    }
    finishResolution(reviewed.id, "Cloud version accepted for this trip",
      reviewed.draftToken);
    render();
    return true;
  }

  async function useLocal(reviewed) {
    if (!reviewed) throw new Error("Review the latest versions first.");
    assertReady(reviewed.id);
    assertReviewFresh(reviewed, reviewed.generation);
    const restoringNewTrip = !!reviewed.local && !reviewed.remote &&
      !reviewed.updatedAt && cloudRestoredDrafts.has(reviewed.id) &&
      cloudRestoredDrafts.get(reviewed.id).baseVersion == null;
    if (!reviewed.local ||
        (!restoringNewTrip && (!reviewed.remote ||
          !Number.isSafeInteger(reviewed.revision)))) {
      throw new Error("A cloud trip was deleted or is missing; export your draft instead.");
    }

    const userId = cloudUserId;
    const epoch = cloudEpoch;
    const snapshot = clone(reviewed.local);
    const generation = ++cloudWriteGeneration;
    cloudWritesPending += 1;
    const sequence = (cloudTripSaveSequence.get(reviewed.id) || 0) + 1;
    cloudTripSaveSequence.set(reviewed.id, sequence);
    window.voyafundraUX?.setStatus("saving", "Saving your chosen trip version...");

    const task = cloudWriteQueue.catch(() => {}).then(async () => {
      assertReviewFresh(reviewed, generation);
      let data, error;
      if (restoringNewTrip) {
        // Only a journaled, previously NEW trip can be recreated explicitly.
        // INSERT rejects duplicate IDs rather than overwriting them.
        ({ data, error } = await supabaseClient.from("trips")
          .insert({ id: reviewed.id, user_id: userId, trip_data: snapshot })
          .select("updated_at, revision"));
      } else {
        // Database increments the revision and timestamp.
        ({ data, error } = await supabaseClient.from("trips")
          .update({ trip_data: snapshot })
          .eq("user_id", userId)
          .eq("id", reviewed.id)
          .eq("revision", reviewed.revision)
          .select("updated_at, revision"));
      }
      if (error) throw error;
      if (!data || data.length !== 1) {
        throw new Error("Cloud changed again; your version was not saved. Review again.");
      }
      if (cloudEpoch !== epoch || cloudUserId !== userId) return false;
      cloudTripVersions.set(reviewed.id, data[0].updated_at);
      cloudTripRevisions.set(reviewed.id, data[0].revision);
      // If another edit was queued in the meantime, it still needs saving.
      if (cloudTripSaveSequence.get(reviewed.id) === sequence) {
        finishResolution(reviewed.id, "Your chosen trip version saved",
          reviewed.draftToken);
      }
      return true;
    });

    cloudWriteQueue = task;
    try {
      return await task;
    } catch (error) {
      if (cloudEpoch === epoch && cloudUserId === userId) {
        cloudSaveError = error;
        window.voyafundraUX?.setStatus("error",
          "Conflict remains — your local changes were not overwritten");
      }
      throw error;
    } finally {
      if (cloudEpoch === epoch && cloudUserId === userId) {
        cloudWritesPending = Math.max(0, cloudWritesPending - 1);
        if (cloudWritesPending === 0 && cloudUnsavedTripIds.size === 0 &&
            !cloudSaveError) {
          cloudWriteQueue = Promise.resolve();
          window.voyafundraUX?.setStatus("saved", "All changes saved");
        }
      }
    }
  }

  window.voyafundraConflicts = { review, useCloud, useLocal };
})();
````````

### SOURCE: `docs/data-protection-foundation.md`

Source Git blob: `759cb41faab01f79277e1027ff3baafa2cac1e6b` · 9784 original UTF-8 bytes.

````````markdown
# Voyafundra: Data Protection Foundation

> **Development branch only. Do not merge to `main` yet.**
>
> This work is under review and must not trigger changes to the live Supabase
> schema. The currently connected Supabase project is production.

## Phase 1: guard against silent overwrite and unintended deletion

Before this branch, every local save upserted **all** locally cached trips, then
deleted any cloud trips missing from the local snapshot. A stale iPhone session
could therefore overwrite or delete trips saved on a PC.

The first branch changes:

- Each save targets only the trip being changed.
- Existing trip changes use a conditional `updated_at` equality filter,
  which is evaluated atomically by the database. A 0-row update is treated as
  a conflict; it must not report success.
- New trips use INSERT instead of UPSERT.
- Deleting a trip targets only its ID and last known version; the trip remains
  in the UI until Supabase confirms deletion.
- Failed saves keep an unsaved marker and show an error; refresh and update
  actions must not discard local changes.
- Saving unrelated trips never infers deletion of other rows.

## Important limitations before production release

- `updated_at` is a transitional optimistic-concurrency token. A separate,
  reviewed migration should add a server-managed integer `revision`, and the
  frontend should use it before the release is considered fully protected.
- Other sessions running **older Voyafundra code** can still issue unsafe
  whole-collection saves. Deployment sequencing matters; old-client support
  needs a deliberate strategy.
- Locally pending edits are not durable across forced iOS termination. This
  requires a separate account-scoped recovery-draft feature.
- Conflicts are currently blocked and reported; a detailed comparison/recovery
  UI remains in the next phase.
- Never promise that an update or deletion succeeded before Supabase returns
  a matching row. Never automatically retry a rejected conflict.
- No production Supabase migrations or real-user data changes are authorized
  by checking in source code.

## Acceptance tests before release

1. Desktop edits trip A and iPhone edits trip B: both changes survive.
2. Two devices edit trip A from the same base version: one saves, the stale
   writer is rejected, and the newer database record stays intact.
3. An older phone snapshot cannot delete a trip created on desktop.
4. Two devices attempt to delete/edit the same trip: stale deletion fails.
5. Creating a trip never upserts an existing ID.
6. A failed network save retains an unsaved warning and blocks refresh, logout
   and applying app updates until it can be safely resolved.
7. Unrelated saves do not clear unsaved markers for failed trips.
8. Auth account transitions do not leak trip records between users.
9. Existing budgets, savings and flight details remain unchanged.
10. Mobile and desktop navigation, dark mode and PWA update prompts still work.

## Deployment sequence

1. Review GitHub Actions and inspect changes on the draft PR.
2. Test with dummy accounts/records, preferably against a **separate Supabase
   test project** with production-equivalent RLS policies.
3. Back up production data; verify it can be restored.
4. Design and review the server-managed revision migration separately.
5. Test rolling deployment and stale-client behavior.
6. Merge only after tests pass and the user explicitly authorizes release.

## Rollback

At this stage the live database is unchanged. A rollback would revert only
application code, but a future schema migration must have its own reviewed
rollback procedure and data preservation plan. Never drop trip records as part
of rollback.

## Beta testing policy (November 2026)

- All new Voyafundra UI, security, reliability, and regression-test changes
  are committed to `beta-testing` and tracked in draft PR #5.
- Production `main` is frozen until the user explicitly approves a release.
- The old `feature/data-protection-foundation` work is preserved in the
  `beta-testing` commit history. PR #4 was closed without merging.
- The beta Vercel preview currently uses the existing Supabase project.
  Use disposable trips in a dedicated test account.
- The preview now includes manual side-by-side comparison of a conflicting
  trip's local and cloud values. Users must explicitly confirm whether to
  accept the cloud copy or overwrite a newer cloud copy with the local one.
- Saving a local version uses an `updated_at` compare-and-swap; if another
  device changed that row since the review, the overwrite is rejected.
- Only the selected trip is resolved. Unconfirmed changes in other trips
  are preserved, and no automatic field-level merge occurs.
- Conflict handling and recovery are still **beta**. A server-managed
  revision column, durable offline recovery, and comprehensive device tests
  remain release requirements.

### Beta conflict test matrix

1. Open the same test trip on PC and iPhone, edit and save the PC version,
   then save the older phone copy: save must be blocked.
2. Review unsaved changes on phone, choose the trip, and compare local/cloud.
   The comparison must not modify the database.
3. Accept the cloud copy: only that trip's local conflict resolves.
4. Repeat the conflict and explicitly select local version, after reviewing
   its impact on options and savings. Confirm the result on PC.
5. Change the cloud copy again *after* opening the comparison, before choosing
   local: the stale overwrite must be rejected.
6. Delete the cloud trip on one device and review an older local draft:
   the app must not silently recreate the deleted trip.
7. Keep an unrelated unsaved trip in the same account: resolving one trip
   must not discard the other draft.
8. Check the above behavior on both iPhone Home Screen mode and desktop.


## Beta recovery update — safe logout and interrupted saves

The beta now writes emergency recovery snapshots using browser localStorage
**synchronously before starting each trip save request**. Journal keys are
scoped by the authenticated Supabase user ID and trip ID. Only confirmed writes,
explicit acceptance of the cloud copy, or an explicit user discard clear a
matching saved snapshot. A failed save leaves its recovery draft in place.

After an interrupted session:
1. Sign back into the **same account and same browser/device**.
2. The "Unsaved trip drafts found on this device" banner appears before any
   trip editing. No cloud data is overwritten automatically.
3. You may download a private JSON backup. Click "Restore for review" to stage
   the saved trip in memory (without sending it to Supabase).
4. Open "Review unsaved", select the trip, and compare device versus cloud.
5. Explicitly choose "Use cloud version" or "Save my version to cloud."
   Recovered **new** trips may be inserted only by an explicit choice and only
   if no cloud trip with that ID exists. Existing trips use conditional
   \`updated_at\` checks; a changed cloud revision rejects the overwrite.
6. If the drafts are disposable, use the separate discard option with its
   acknowledgement and confirmation.

Sign-out safety:
- Manual logout is blocked if there are unconfirmed in-memory changes,
  unresolved restored drafts, or staged recovery records.
- Inactivity sign-out can proceed while there are unsaved edits only if every
  unsaved trip has a verified local journal copy.
- If the browser disallows local storage, automatic sign-out is temporarily
  delayed and retried to avoid destroying unprotected edits. This is a
  **privacy tradeoff** and requires follow-up session-lock design.
- Open edit forms must be submitted or closed before logout.

Limitations and privacy:
- These emergency drafts are local browser storage, **not encrypted**, not a
  cloud backup, and not available automatically on other devices.
- Anyone with access to the same browser profile or same-origin script may
  be able to inspect local storage. Use trusted personal devices only.
- Browser/private-mode storage can be cleared or denied. Quota limits are
  enforced; a storage failure generates a warning rather than a false promise.
- Different tabs editing the same trip may overwrite the same per-trip journal
  key; token-checked clearing prevents an older save from deleting a newer
  journal entry, but this is not full multi-tab synchronization.
- Edits inside an **unsubmitted** modal are not yet journaled.
- Failed deletions are not automatically replayed on a future login.
- Never use genuine trip information to test the beta while it still shares
  the production Supabase project.

### Testing to complete on PC and iPhone

1. Create and save a disposable trip. Confirm "All changes saved" and that
   refreshing does NOT show a recovery banner for a successful write.
2. Trigger a failed save (e.g. airplane mode immediately before submission).
   Verify the unconfirmed warning appears. A manual logout must be blocked.
3. Reopen the app on the **same device and same account**. Verify a local
   recovery banner appears, and no draft was uploaded automatically.
4. Download a backup, restore for review, compare versions, accept cloud.
   Verify no unrelated trip changed and the banner no longer appears.
5. Repeat using "Save my version to cloud"; confirm from another device.
6. Repeat with a newly created trip that failed to save: explicit review must
   allow creating it if absent remotely, but not overwrite a newer cloud copy.
7. Test another account in the same browser profile: its recovery banner
   must not show the first account's records.
8. Test iPhone PWA closure/reopening, dark mode, and older app sessions.

Do not merge until server-managed revisions, RLS checks, and end-to-end
integration testing are completed.
````````

### SOURCE: `docs/release-audit-2026-11-08.md`

Source Git blob: `5b08973b1c4760f15e0e9904be79efcf5c7d3400` · 4161 original UTF-8 bytes.

````````markdown
# Voyafundra release review — 2026-11-08

## Requested release scope

The beta release combines four requested workstreams:

1. Reliability, cross-device conflict protection and backups.
2. Smarter trip budgeting and monthly savings insights.
3. Departure countdowns and per-trip travel checklists.
4. Code, functionality and UX review before merging to main.

## Code and architecture audit

- Static frontend; no bundler, secrets or service-role key in frontend.
- Supabase email authentication, per-user trips and owner-only RLS.
- Server-managed revision increments and per-trip revision-guarded
  updates/deletes reject stale changes in the modern app.
- Local recovery drafts are account-scoped, verified when possible,
  and not automatically replayed.
- User-initiated full-account export reads the cloud. Imported backups
  are validated for format and matching account; restores insert only
  missing trip IDs, with explicit preview/confirmation.
- Budget insight formulas use recorded contributions. Travel options
  are alternatives, not cumulative expenses or actual spending.
- Countdown math uses the user's local calendar date. Trip checklists
  are stored within the existing trip JSON row.
- Existing theme-aware calendars, edit form close controls and iPhone
  responsive styles remain in place.
- Trip cards respond to Enter/Space in addition to pointer input.
- Updated documentation accurately reflects Supabase cloud storage,
  backups, and the feature set.

## Automated verification

GitHub Actions workflow run 42479114472 completed successfully:
59 tests passed; no failures. A second pull-request workflow also passed.
Covered by Node-based tests: syntax, static asset links, auth smoke,
cloud writes and stale revisions, conflict resolution, recovery drafts,
calendar date validity, local savings/forecast math, checklists, backup
schema and account checks, and create-only import safeguards.

Vercel reported the beta branch deployment ready.

The live Supabase revision trigger was previously tested with an
authenticated disposable trip in a rolled-back transaction. The two
pre-existing trips remained intact.

## Remaining manual and operational checks

These are not certified by static/unit tests and should not be
misrepresented as having been performed automatically:

- Open the deployed production app on a real iPhone Home Screen PWA and
  Windows desktop, then exercise login, create/edit/delete, checklists,
  calendar selection, budget insight display, refresh and logout.
- Download a full-trip backup and verify the file was saved privately.
- Preview a backup and restore one missing **disposable** trip.
- Test simultaneous device edits and explicit conflict resolution with
  disposable data after both devices have refreshed to the new release.
- Confirm password reset email redirect on the production domain.
- Observe cloud status, iPhone safe-area layout, and the update prompt
  in a previously installed Home Screen app.

## Known operational limitations

- Older browser tabs running the legacy whole-list saver can overwrite or
  delete newer trips despite the new server revision column. Users should
  close/reload all older tabs before editing after release.
- Browser recovery drafts are stored locally and are not encrypted or
  guaranteed to survive storage clearing/private mode.
- Backup import is create-only; it intentionally does not overwrite trips.
- There is no automatic cross-device field-by-field merge, live FX feed,
  transactional expense tracker, or offline-first write queue.
- Supabase security advisor reported leaked-password protection disabled;
  this should be enabled in Auth settings when supported.

## Release / rollback

Keep beta-testing for subsequent feature development. Do not remove the
server-managed revision column when rolling back the frontend: its trigger
is additive and legacy client-compatible. If a release regression occurs,
revert the frontend via GitHub/Vercel first, without deleting database
records. Always export a new private data backup before destructive
database operations.

Production release proceeds only on explicit user authorization.
````````

### SOURCE: `docs/trip-revisions.md`

Source Git blob: `c995fd84c009be01e9b9be35bbc1853df13e3867` · 3486 original UTF-8 bytes.

````````markdown
# Voyafundra server-managed trip revisions

## Applied on existing Supabase project

Migration `20261108113145_add_server_managed_trip_revision` was applied to the
**existing** TravelVault Supabase project's `public.trips` on 2026-11-08.
No separate testing database was created.

The migration is additive: a `revision bigint not null default 1` column and
a `BEFORE INSERT OR UPDATE` trigger were added. The trigger:
- sets revision to 1 on insert;
- increments revision from the previous stored revision on update;
- assigns `updated_at` on the server (strictly increasing even if necessary
  to advance the microsecond timestamp).

All existing trip records are retained. A full JSON snapshot of the two rows
was exported privately before migration and **must not be committed to GitHub**.

### New beta client contract

- `loadCloudTrips()` and `refreshCloudTripsSafely()` select `revision`.
- Each per-trip UPDATE and DELETE filters by `user_id`, `id`, and its
  last confirmed `revision`. Stale revisions match zero rows.
- An UPDATE sends only `trip_data` and reads back `updated_at,revision`.
- New-trip INSERT uses `insert`, never upsert. It reads the server-generated
  revision from the response.
- Conflict review checks the current revision before accepting the cloud copy.
- Choosing to overwrite with a local copy requires explicit user confirmation
  and a revision-guarded update, so edits made after review are rejected.

### Compatibility and known release gate

Before the beta-to-main release, `main` used full-list upserts and
snapshot-inferred deletions. The database trigger keeps those older client
columns compatible but **does not prevent already-open legacy tabs from
overwriting newer edits or deleting trips inferred from stale snapshots**.

The database revision migration alone is not enough to eliminate those
legacy-client hazards. Keep production and beta sessions from editing the
same real trip concurrently; use disposable test trips until the old
full-list writer is phased out safely. Do not merge until all users' active
clients are addressed and PC/iPhone end-to-end tests pass.

### Database verification

- Owner-only SELECT/INSERT/UPDATE/DELETE policies were inspected and RLS is on.
- Two existing trips remained at revision 1 immediately after migration.
- A disposable authenticated trip INSERT, revision-guarded UPDATE and a
  stale revision-guarded UPDATE were tested in a rolled-back transaction.
  Both the increment and the zero-row stale write behavior were verified.
- No disposable trip record remained afterwards.
- Supabase security advisors reported one existing configuration warning:
  leaked-password protection is disabled. Consult:
  https://supabase.com/docs/guides/auth/password-security#password-strength-and-leaked-password-protection

### Backout / rollback order

1. **First** revert beta frontend to a version using `updated_at` guards,
   or otherwise pause client edits. Do not drop the revision trigger while
   revision-dependent beta code is deployed.
2. Confirm that all trips are backed up and no client is still writing.
3. To revert server-managed revision support, remove the trigger and
   function, then drop the revision column **only after confirming no active
   client needs it**. Dropping a column is destructive to its revision
   metadata; do not do so automatically.
4. Keep existing trip rows and `updated_at` values intact.

No rollback was performed. Production `main` code was not changed.
````````

### SOURCE: `docs/v2-release-checklist.md`

Source Git blob: `20ee0adee9ec5a696ac0a40afaa47dc13969f08e` · 9015 original UTF-8 bytes.

````````markdown
# Voyafundra 2.0 — Beta rollout and release verification

## Scope
This beta adds the approved Voyafundra 2.0 feature expansion while retaining
the existing account, trips, savings records, themes, and iPhone PWA layout.

- Trip workspace tabs: Overview, Budget & Expenses, Savings,
  Itinerary & Bookings, Checklist.
- Distinct actual spending vs planned spending vs recorded savings.
- USD/MVR expense rate snapshots, completed refunds, linked booking IDs,
  category budgets, per-person savings projections, CSV and printable reports.
- Itinerary / bookings by day with destination-local times and optional zone,
  provider, confirmation reference, confirmed/pending/cancelled status.
- Checklist categories, priorities, due-date sorting, overdue markers and
  reusable General, International and Weekend templates.
- Settings & Data view, keeping the two-item iPhone bottom navigation.
- Version 2 full-account backup containing all three data collections. The
  import accepts legacy v1 and v2 and **inserts missing records only**.

## Database

Existing Supabase project; no separate test project. Applied migration
\`20261109041100_add_voyafundra_v2_expenses_and_plan_items\` is additive.

Tables:

- \`public.trips\` (existing, RLS, server revision, JSON trip settings).
- \`public.trip_expenses\` (new, owner/parent composite FK, RLS, server revision).
- \`public.trip_plan_items\` (new, owner/parent composite FK, RLS, server revision).

No existing trip rows were intentionally rewritten. The new tables use
\`ON DELETE CASCADE\` from their parent trip; permanently deleting a trip
permanently deletes its expense and itinerary records as well.

The new tables support individually revision-guarded INSERT/UPDATE/DELETE.
If another device edits a record first, the stale operation matches zero rows.
No shared-account collaboration, fully offline sync, or automatic merge is
implemented. Keep booking references and exported backups private.

## Required test conditions

Use a **disposable trip** in the existing authenticated account. Do not delete,
restore, or overwrite trips whose history you want to preserve. Both devices
should start from an updated beta preview version.

### Stage A — Baseline, login, and existing trip compatibility

- Log in on desktop and iPhone PWA. Existing trips and savings values should
  match. Dark mode, calendars and open/close form actions must still work.
- Change and save a disposable trip's budget and a savings entry, refresh and
  confirm both persist. Confirm cloud status shows fully saved.
- Inspect a legacy two-saver trip: historical contributions must remain visible.
- Verify My Trips, Completed Trips, trip details, Settings & Data and back.

### Stage B — Actual expenses and financial rules

- Enter a paid MVR expense, a planned expense, a USD expense with your bank
  rate, and a paid refund. Check that paid minus refunds equals net spending,
  planned isn't counted in net spending, and savings remain unchanged.
- Edit and delete disposable expenses; confirm totals and refresh.
- Set categories; compare actual vs category budgets and overall budget.
- Verify empty/invalid dates, negative amounts, zero rates, refunds in planned
  status, and overlarge amounts are rejected.
- Export CSV and verify the downloaded data includes currency and rate.

### Stage C — Itinerary and booking linkage

- Add an activity, flight and hotel with local start time, date, provider,
  booking status and a reference. Verify day sorting.
- Link one paid expense to a booking. Confirm the booking cost and expense
  payment are NOT added together as actual spending.
- Edit an item, cancel a booking and check upcoming count changes.
- Delete an itinerary item and confirm linked expenses remain as financial
  records. Check no sensitive card details were entered.
- Confirm end dates before start dates are rejected.

### Stage D — Savings, checklists and deadline UX

- Verify each saver's recorded amount and monthly target against known values.
- Test missing departure dates, departure today, past trips, and overdue tasks.
- Add an International checklist template, then add it again: no duplicates.
- Add Weekend template; edit category, priority, due date, mark complete, and
  verify order/overdue highlighting after refresh.
- Confirm the existing standalone savings editor remains available.

### Stage D2 — USD savings conversion ledger

- Use a disposable trip with MVR 8,000 already recorded as savings.
  Purchase USD 200 at MVR 15.40/USD. Expected: MVR 3,080 exchanged,
  MVR 4,920 still available, USD 200 held, goal progress unchanged.
- Purchase another USD 50 at MVR 15.70. Expected: MVR 3,865 total
  exchanged, MVR 4,135 available, USD 250 held; the first rate remains
  15.40 and the weighted historical rate is 15.46.
- Verify purchases are assigned to the correct saver and cannot exceed that
  saver's recorded MVR contributions (even if another saver has funds).
- Edit and delete one purchase. Check USD holdings and MVR balances
  recalculate without changing the other purchase's rate.
- Reduce or delete a monthly MVR savings entry used to buy USD. The app
  must block an overdraft and explain which saver needs more savings.
- Remove a saver with USD purchases. The editor must block this until
  their conversion transactions are removed or reassigned.
- Check the trip list, trip overview, Savings tab, JSON trip report and
  printable report all distinguish MVR available, USD held and total
  recorded savings. USD conversion must not count as trip spending.
- Export and preview a Version 2 full backup. Verify every purchase's
  amount, date, saver, rate and MVR cost are preserved and tampered rates
  or unsupported duplicate IDs are rejected.
- Repeat on PC and iPhone, including a stale cross-device purchase edit;
  the trip revision guard must prevent replacing a newer cloud copy.

Implementation: USD purchases are in each trip's `trip_data.usdPurchases`
JSON array. This uses the existing trip-level server revision and does not
require a new Supabase table or schema migration. Rates are entered manually
for each conversion and never retroactively updated. No new money is created
or spent: saved value at historical cost is simply divided between MVR cash
and purchased USD.

### Stage E — Full backups, recovery and security

- Download a **private v2 JSON full backup** and confirm it has \`trips\`,
  \`expenses\`, and \`plan_items\` arrays.
- Preview a v1 backup (legacy) and a v2 backup. Existing records must always
  be skipped, never overwritten. Prefer a disposable missing trip for a real
  restore test. Confirm all restored child records are visible after reload.
- Make an offline or interrupted new expense edit. Check the on-device draft
  warning; logout and update prompts must not silently lose the draft.
- Compare the local draft with the cloud, explicitly choose the desired
  version, and verify that stale revisions cannot overwrite another device.
- Use another account on the same browser (if available): it must not see
  the first account's records. RLS was independently tested with a rolled-back
  authenticated SQL transaction; rerun after future schema changes.
- Close modals during a save: actions must remain blocked until completion.
- Check backup import invalid IDs, corrupted JSON, oversized files,
  cross-account files, and duplicate records are rejected.

### Stage F — Desktop/iPhone release audit

- Test narrow iPhone screens, device light/dark modes, Home Screen PWA resume,
  navigation and safe-area alignment.
- Check responsive forms, date calendars, native time inputs, large tables,
  tab keyboard navigation, screen-reader labels, disabled/loading states,
  and budget/savings currency formatting.
- Test reloading when the PWA update banner appears; an in-flight or
  unconfirmed save must prevent an unsafe reload.
- Run GitHub Actions Node regression suite with zero failures.
- Run Supabase security and performance advisors; review known Auth leaked-
  password-protection warning if supported by the project plan.
- Verify the live beta commit/alias and audit the PR diff for unintentional
  changes. Merge to \`main\` only after the above manual gates pass.

## Rollback and limitations

- \`main\` remains unchanged until release approval and all checks pass.
- Reverting the frontend should not automatically drop the additive new
  tables; doing so would destroy data entered after release.
- Backups are account-specific, locally downloaded and not encrypted. V2
  restore is create-only and is **not a transaction across all rows**:
  if a connection fails, a partial restore is reported; retrying inserts
  only records that remain missing.
- Browser recovery drafts can be lost if local storage is cleared. They are
  not a remote offline-first synchronization service.
- Live exchange rates, uploads, push reminders, automatic field-level merges
  and multi-account trip collaboration remain out of scope for this release.
````````

### SOURCE: `experience.css`

Source Git blob: `0e3dc747d36d4c727caf0aca2ee9d8cda6b44925` · 9562 original UTF-8 bytes.

````````css
/* Penvoria-inspired usability enhancements.
   Deliberately reuse Voyafundra's existing colors and theme variables. */
.cloud-toolbar {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 12px;
  flex-wrap: wrap;
  margin: -7px 0 20px;
  padding: 11px 14px;
  background: var(--surface);
  color: var(--text);
  border: 1px solid var(--border);
  border-radius: 12px;
}
.cloud-status { display: flex; align-items: center; gap: 9px; min-width: 0; font-size: 12px; font-weight: 650; overflow-wrap: anywhere; }
.cloud-status-indicator { width: 9px; height: 9px; border-radius: 50%; background: var(--text-muted); flex-shrink: 0; }
.cloud-status[data-state="saved"] .cloud-status-indicator { background: var(--positive); }
.cloud-status[data-state="saving"] .cloud-status-indicator,
.cloud-status[data-state="loading"] .cloud-status-indicator { background: var(--primary); }
.cloud-status[data-state="error"] .cloud-status-indicator,
.cloud-status[data-state="offline"] .cloud-status-indicator { background: var(--negative); }
.cloud-toolbar-actions { display: flex; align-items: center; gap: 8px; }
.cloud-toolbar .cloud-refresh { min-height: 39px; display: inline-flex; align-items: center; gap: 7px; padding: 9px 12px; }
.cloud-toolbar .cloud-refresh:disabled { opacity: .6; }
.connection-banner {
  margin: -8px 0 18px;
  padding: 11px 14px;
  background: var(--surface);
  border: 1px solid var(--negative);
  border-radius: 10px;
  color: var(--text);
  font-size: 12px;
  line-height: 1.5;
}
.mobile-nav-item svg {
  display: block;
  width: 22px;
  height: 22px;
  fill: none;
  stroke: currentColor;
  stroke-width: 1.9;
  stroke-linecap: round;
  stroke-linejoin: round;
}
@media (max-width: 700px) {
  .cloud-toolbar { margin: 0 0 16px; padding: 10px 12px; gap: 8px; }
  .cloud-toolbar-actions { margin-left: auto; }
  .cloud-toolbar .cloud-refresh { min-height: 44px; }
  .mobile-nav-item { transition: color .15s ease, background-color .15s ease; }
  .mobile-nav-item:focus-visible { outline: 2px solid var(--primary); outline-offset: -2px; }
  .mobile-nav-item:active { background: var(--surface-hover); }
  .modal-layer:not(.hidden) { overscroll-behavior: contain; }
  .modal-layer:not(.hidden) .modal { overscroll-behavior-y: contain; }
  body:has(.modal-layer:not(.hidden)) { overflow: hidden; }
  .auth-card input, .modal input, .modal textarea, .modal select { font-size: 16px; }
  .modal-header { background: var(--surface); }
}
@media (max-width: 700px) and (display-mode: standalone) {
  /* iPhone Home Screen mode: keep scrolling inside app content, not under the tab bar. */
  html, body { height: 100%; }
  body.authenticated:not(:has(.modal-layer:not(.hidden))) .app-shell { height: 100dvh; min-height: 0; overflow: hidden; }
  body.authenticated:not(:has(.modal-layer:not(.hidden))) .main {
    height: calc(100dvh - 60px);
    overflow-y: auto;
    -webkit-overflow-scrolling: touch;
    overscroll-behavior-y: contain;
    padding-bottom: calc(94px + env(safe-area-inset-bottom, 0px));
  }
  body:has(.modal-layer:not(.hidden)) .main { overflow: hidden; }
}

/* Penvoria-style safe update prompt. Uses existing Voyafundra palette. */
.version-update-notice {
  position: fixed;
  z-index: 110;
  top: calc(env(safe-area-inset-top, 0px) + 12px);
  right: 16px;
  width: min(440px, calc(100vw - 32px));
  padding: 17px 18px;
  background: var(--surface);
  color: var(--text);
  border: 1px solid var(--border-strong);
  border-radius: 14px;
  box-shadow: 0 16px 50px rgba(0, 0, 0, .18);
}
.version-update-notice[hidden] { display: none !important; }
.version-update-notice strong { display: block; font-size: 15px; }
.version-update-notice p { font-size: 13px; margin: 8px 0; }
.version-update-actions { display: flex; flex-wrap: wrap; gap: 9px; margin-top: 14px; }
.version-update-actions .btn { min-height: 42px; flex: 1; }
.version-update-message { overflow-wrap: anywhere; }
@media (max-width: 700px) {
  .version-update-notice { left: 12px; right: 12px; width: auto; }
}


/* Recoverable cloud sync errors: never auto-discard local changes. */
#reviewCloudIssueBtn[hidden], #cloudRecoveryPanel[hidden] { display: none !important; }
#reviewCloudIssueBtn { min-height: 39px; font-size: 12px; font-weight: 700; }
.cloud-recovery-panel {
  margin: -4px 0 16px;
  padding: 17px 18px;
  background: var(--surface);
  color: var(--text);
  border: 1px solid var(--border-strong);
  border-left: 4px solid var(--negative);
  border-radius: 12px;
  box-shadow: var(--shadow);
}
.cloud-recovery-panel h2 { font-size: 17px; margin: 0 0 8px; }
.cloud-recovery-panel p { overflow-wrap: anywhere; font-size: 13px; }
.cloud-recovery-actions { display: flex; flex-wrap: wrap; gap: 9px; margin: 12px 0; }
.cloud-recovery-actions .btn, #discardRecoveryBtn { min-height: 42px; }
.cloud-recovery-confirm {
  display: flex;
  align-items: flex-start;
  gap: 10px;
  margin: 15px 0 12px;
  color: var(--text);
  font-size: 13px;
  line-height: 1.5;
}
.cloud-recovery-confirm input { width: 18px; height: 18px; flex-shrink: 0; margin-top: 2px; }
#discardRecoveryBtn { border-color: var(--negative); color: var(--text); }
#cloudRecoveryMessage { font-weight: 650; }
@media (max-width: 700px) {
  .cloud-recovery-panel { padding: 15px 13px; }
  .cloud-recovery-actions { flex-direction: column; }
  .cloud-recovery-actions .btn, #discardRecoveryBtn { width: 100%; min-height: 44px; }
  #reviewCloudIssueBtn { min-height: 44px; }
}

/* Beta: manual per-trip cloud conflict comparison. */
.cloud-conflict-review {
  margin: 18px 0;
  padding: 15px;
  border: 1px solid var(--border);
  border-radius: 12px;
  background: var(--surface-alt);
}
.cloud-conflict-review h3 { margin: 0 0 6px; font-size: 15px; }
.cloud-conflict-review p { font-size: 12px; line-height: 1.5; }
.cloud-conflict-select-row {
  display: grid;
  grid-template-columns: 1fr auto;
  align-items: end;
  gap: 8px;
  margin: 12px 0;
}
.cloud-conflict-select-row label {
  grid-column: 1 / -1;
  font-weight: 700;
  font-size: 12px;
}
.cloud-conflict-select-row select {
  min-height: 43px;
  width: 100%;
  min-width: 0;
  border: 1px solid var(--border-strong);
  border-radius: 9px;
  background: var(--input-bg);
  color: var(--text);
  padding: 9px 11px;
  font-size: 13px;
}
.cloud-conflict-select-row .btn { min-height: 43px; }
#cloudConflictComparison[hidden] { display: none !important; }
.cloud-conflict-notice { font-weight: 700; }
.cloud-conflict-table {
  border: 1px solid var(--border-strong);
  border-radius: 10px;
  overflow: hidden;
  margin-top: 12px;
}
.cloud-conflict-row {
  display: grid;
  grid-template-columns: minmax(90px, .9fr) minmax(0, 1fr) minmax(0, 1fr);
  border-bottom: 1px solid var(--border);
  background: var(--surface);
}
.cloud-conflict-row:last-child { border-bottom: 0; }
.cloud-conflict-row > * {
  min-width: 0;
  padding: 9px 8px;
  overflow-wrap: anywhere;
  font-size: 12px;
  line-height: 1.5;
}
.cloud-conflict-row > :first-child { font-weight: 750; }
.cloud-conflict-row > :not(:last-child) { border-right: 1px solid var(--border); }
.cloud-conflict-heading { background: var(--surface-alt); }
.cloud-conflict-row.is-changed { box-shadow: inset 3px 0 var(--primary); }
.cloud-conflict-details { padding: 8px 11px; border-bottom: 1px solid var(--border); }
.cloud-conflict-details summary {
  cursor: pointer;
  font-size: 12px;
  font-weight: 700;
  color: var(--primary);
}
.cloud-conflict-raw {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 8px;
  margin: 9px 0 0;
}
.cloud-conflict-raw pre {
  min-width: 0;
  max-height: 260px;
  overflow: auto;
  margin: 0;
  padding: 10px;
  border-radius: 8px;
  background: var(--surface-alt);
  color: var(--text);
  font-size: 11px;
  white-space: pre-wrap;
  overflow-wrap: anywhere;
}
.cloud-conflict-disclaimer {
  margin-top: 12px;
  padding: 10px 12px;
  border: 1px solid var(--border-strong);
  border-radius: 9px;
}
.cloud-conflict-actions { display: flex; flex-wrap: wrap; gap: 8px; }
.cloud-conflict-actions .btn { flex: 1 1 180px; min-height: 44px; }
@media (max-width: 700px) {
  .cloud-conflict-review { padding: 12px; }
  .cloud-conflict-select-row { grid-template-columns: 1fr; }
  .cloud-conflict-select-row label { grid-column: auto; }
  .cloud-conflict-row { grid-template-columns: minmax(75px, .8fr) repeat(2, minmax(0, 1fr)); }
  .cloud-conflict-row > * { font-size: 11px; padding: 9px 6px; }
  .cloud-conflict-raw { grid-template-columns: 1fr; }
  .cloud-conflict-actions { flex-direction: column; }
}


/* On-device recovery drafts: explicit review and privacy notice. */
.saved-drafts-banner {
  margin: -4px 0 16px;
  padding: 17px 18px;
  color: var(--text);
  background: var(--surface);
  border: 1px solid var(--border-strong);
  border-left: 4px solid var(--primary);
  border-radius: 12px;
  box-shadow: var(--shadow);
}
.saved-drafts-banner[hidden] { display: none !important; }
.saved-drafts-banner h2 { margin: 0 0 10px; font-size: 17px; }
.saved-drafts-banner p { font-size: 13px; line-height: 1.55; overflow-wrap: anywhere; }
.saved-drafts-actions { display: flex; gap: 9px; flex-wrap: wrap; margin: 13px 0; }
.saved-drafts-actions .btn, #discardSavedDraftsBtn { min-height: 44px; }
#discardSavedDraftsBtn { border-color: var(--negative); color: var(--text); }
#savedDraftsMessage { font-weight: 700; }
@media (max-width: 700px) {
  .saved-drafts-banner { padding: 15px 13px; }
  .saved-drafts-actions { flex-direction: column; }
  .saved-drafts-actions .btn, #discardSavedDraftsBtn { width: 100%; }
}
````````

### SOURCE: `experience.js`

Source Git blob: `baa2bf0705cf0f6f5b69cc8cc39ecd8f027b6feb` · 22372 original UTF-8 bytes.

````````javascript
"use strict";

/* Cloud status, explicit refresh, and reviewable recovery of failed saves.
   This module never silently discards local edits. */
(() => {
  const status = document.querySelector(".cloud-status");
  const statusText = document.getElementById("cloudStatusText");
  const refreshButton = document.getElementById("refreshTripsBtn");
  const offlineBanner = document.getElementById("connectionBanner");
  const reviewButton = document.getElementById("reviewCloudIssueBtn");
  const recoveryPanel = document.getElementById("cloudRecoveryPanel");
  const recoveryDetails = document.getElementById("cloudRecoveryDetails");
  const recoveryMessage = document.getElementById("cloudRecoveryMessage");
  const downloadBackupButton = document.getElementById("downloadRecoveryBackupBtn");
  const closeRecoveryButton = document.getElementById("closeCloudRecoveryBtn");
  const discardButton = document.getElementById("discardRecoveryBtn");
  const acknowledgeDiscard = document.getElementById("acknowledgeRecoveryDiscard");
  const compareTripSelect = document.getElementById("cloudConflictTripSelect");
  const compareButton = document.getElementById("compareCloudTripBtn");
  const compareSection = document.getElementById("cloudConflictComparison");
  const compareTable = document.getElementById("cloudConflictTable");
  const compareNotice = document.getElementById("cloudConflictChangeNotice");
  const acceptCloudButton = document.getElementById("acceptCloudTripBtn");
  const acceptLocalButton = document.getElementById("acceptLocalTripBtn");
  const acknowledgeConflict = document.getElementById("acknowledgeConflictChoice");
  const savedDraftsBanner = document.getElementById("savedDraftsBanner");
  const savedDraftsDetails = document.getElementById("savedDraftsDetails");
  const savedDraftsMessage = document.getElementById("savedDraftsMessage");
  const restoreSavedDraftsButton = document.getElementById("restoreSavedDraftsBtn");
  const downloadSavedDraftsButton = document.getElementById("downloadSavedDraftsBtn");
  const discardSavedDraftsButton = document.getElementById("discardSavedDraftsBtn");
  const acknowledgeSavedDiscard = document.getElementById("acknowledgeSavedDraftDiscard");

  if (!status || !statusText || !refreshButton || !offlineBanner ||
      !reviewButton || !recoveryPanel || !recoveryDetails ||
      !recoveryMessage || !downloadBackupButton || !closeRecoveryButton ||
      !discardButton || !acknowledgeDiscard || !compareTripSelect ||
      !compareButton || !compareSection || !compareTable || !compareNotice ||
      !acceptCloudButton || !acceptLocalButton || !acknowledgeConflict ||
      !savedDraftsBanner || !savedDraftsDetails || !savedDraftsMessage ||
      !restoreSavedDraftsButton || !downloadSavedDraftsButton ||
      !discardSavedDraftsButton || !acknowledgeSavedDiscard) return;

  let state = "loading";
  let lastMessage = "Checking cloud connection...";
  let refreshing = false;
  let recovering = false;
  let comparing = false;
  let currentComparison = null;

  const view = {
    setStatus(nextState, message) {
      state = nextState;
      lastMessage = message;
      redraw();
    },
    showRecovery: () => showRecovery(),
    showDrafts: () => showDrafts(),
  };
  window.voyafundraUX = view;

  function hasUnconfirmedChanges() {
    return !!cloudSaveError || cloudUnsavedTripIds.size > 0;
  }

  function updateRecoveryDetails() {
    const names = Array.from(cloudUnsavedTripIds).map((id) => {
      const trip = trips.find((item) => item.id === id);
      return trip ? trip.name || "Unnamed trip" : "Trip pending deletion";
    });
    const message = cloudSaveError?.message || "A trip edit has not been confirmed.";
    recoveryDetails.textContent =
      "Last save issue: " + message +
      ". Unconfirmed trip(s): " + (names.join(", ") || "none identified") + ".";
  }

  function redraw() {
    const offline = !navigator.onLine;
    const loggedIn = document.body.classList.contains("authenticated");
    const unsaved = loggedIn && hasUnconfirmedChanges();
    const pendingDrafts = loggedIn && (cloudRecoveryPendingDrafts.length > 0 ||
      !!cloudRecoveryReadError);
    savedDraftsBanner.hidden = !pendingDrafts;
    if (pendingDrafts) {
      savedDraftsDetails.textContent = cloudRecoveryReadError
        ? "Recovery storage could not be read: " + cloudRecoveryReadError.message +
          ". Do not clear site data."
        : cloudRecoveryPendingDrafts.length + " saved draft(s) require review.";
    }
    restoreSavedDraftsButton.disabled = !!cloudRecoveryReadError || !navigator.onLine;
    discardSavedDraftsButton.disabled = !!cloudRecoveryReadError;
    downloadSavedDraftsButton.disabled = !!cloudRecoveryReadError;
    offlineBanner.hidden = !offline || !loggedIn;
    status.dataset.state = offline ? "offline" : state;
    statusText.textContent = offline
      ? "Offline — cloud access unavailable"
      : pendingDrafts
        ? "Recovery drafts found — review before editing"
        : unsaved && !cloudWritesPending
          ? "Unsaved changes — review before refreshing"
          : lastMessage;
    refreshButton.disabled = offline || refreshing || recovering ||
      !loggedIn || !cloudReady || cloudWritesPending > 0;
    reviewButton.hidden = !unsaved || cloudWritesPending > 0;
    reviewButton.disabled = offline || refreshing || recovering;
    if (!recoveryPanel.hidden) {
      compareButton.disabled = offline || refreshing || recovering ||
        comparing || cloudWritesPending > 0 || !compareTripSelect.value;
    }
    if (!loggedIn || !unsaved) {
      recoveryPanel.hidden = true;
      acknowledgeDiscard.checked = false;
    } else if (!recoveryPanel.hidden) {
      updateRecoveryDetails();
    }
  }

  function updateConflictChoices() {
    const previousId = compareTripSelect.value;
    compareTripSelect.replaceChildren();
    for (const id of cloudUnsavedTripIds) {
      const trip = trips.find((item) => item.id === id);
      const option = document.createElement("option");
      option.value = id;
      option.textContent = trip?.name || "Trip pending deletion";
      compareTripSelect.appendChild(option);
    }
    if (cloudUnsavedTripIds.has(previousId)) compareTripSelect.value = previousId;
    compareButton.disabled = !compareTripSelect.value || comparing || recovering ||
      cloudWritesPending > 0 || !navigator.onLine;
  }

  function clearComparison() {
    currentComparison = null;
    compareSection.hidden = true;
    acknowledgeConflict.checked = false;
    compareTable.replaceChildren();
  }

  function showDrafts() {
    redraw();
    if (cloudRecoveryPendingDrafts.length || cloudRecoveryReadError) {
      savedDraftsBanner.scrollIntoView({ behavior: "smooth", block: "nearest" });
    } else if (hasUnconfirmedChanges()) {
      showRecovery();
    }
  }

  function showRecovery() {
    if (!hasUnconfirmedChanges() || !cloudReady) return;
    updateRecoveryDetails();
    updateConflictChoices();
    clearComparison();
    recoveryMessage.textContent = "";
    recoveryPanel.hidden = false;
    recoveryPanel.scrollIntoView({ behavior: "smooth", block: "nearest" });
  }

  function displayValue(trip, key) {
    if (!trip) return "Trip not available";
    const value = trip[key];
    if (Array.isArray(value)) return value.length + " entries";
    if (value === null || value === undefined || value === "") return "Not set";
    return String(value);
  }

  function renderConflictComparison(review) {
    compareTable.replaceChildren();
    const fields = [
      ["Trip name", "name"],
      ["Destination", "destination"],
      ["Departure date", "departure"],
      ["Return date", "returnDate"],
      ["Trip budget (MVR)", "budget"],
      ["Status", "status"],
      ["First savings month", "startMonth"],
      ["Savings months", "monthCount"],
      ["Notes", "notes"],
      ["Savers", "people"],
      ["Travel options", "options"],
      ["Savings entries", "savings"],
    ];
    const heading = document.createElement("div");
    heading.className = "cloud-conflict-row cloud-conflict-heading";
    for (const label of ["Field", "This device", "Saved cloud"]) {
      const cell = document.createElement("strong");
      cell.textContent = label;
      heading.appendChild(cell);
    }
    compareTable.appendChild(heading);
    let differences = 0;
    for (const [label, key] of fields) {
      const row = document.createElement("div");
      row.className = "cloud-conflict-row";
      const changed = JSON.stringify(review.local?.[key] ?? null) !==
        JSON.stringify(review.remote?.[key] ?? null);
      if (changed) {
        differences++;
        row.classList.add("is-changed");
      }
      const field = document.createElement("strong");
      field.textContent = label + (changed ? " · different" : "");
      const local = document.createElement("span");
      local.textContent = displayValue(review.local, key);
      const remote = document.createElement("span");
      remote.textContent = displayValue(review.remote, key);
      row.append(field, local, remote);
      compareTable.appendChild(row);

      // Detailed comparisons for embedded lists are opt-in, so the main
      // panel stays compact even with long savings histories.
      if (["people", "options", "savings"].includes(key) && changed) {
        const detail = document.createElement("details");
        detail.className = "cloud-conflict-details";
        const summary = document.createElement("summary");
        summary.textContent = "View " + label.toLowerCase() + " details";
        const columns = document.createElement("div");
        columns.className = "cloud-conflict-raw";
        for (const [side, trip] of [
          ["This device", review.local], ["Cloud", review.remote],
        ]) {
          const pre = document.createElement("pre");
          pre.textContent = side + "\n" + JSON.stringify(trip?.[key] ?? null, null, 2);
          columns.appendChild(pre);
        }
        detail.append(summary, columns);
        compareTable.appendChild(detail);
      }
    }
    const isRecoverableNewTrip = !!review.local && !review.remote &&
      cloudRestoredDrafts.has(review.id) &&
      cloudRestoredDrafts.get(review.id).baseVersion == null;
    compareNotice.textContent = review.remote
      ? differences + " field(s) differ. Cloud last updated: " +
        new Date(review.updatedAt).toLocaleString() + "."
      : isRecoverableNewTrip
        ? "This new trip was interrupted before reaching the cloud. " +
          "You can insert it only after explicitly reviewing and confirming."
        : "This trip no longer exists in the cloud. You can accept its removal " +
          "or export the local draft. Existing deleted trips are not recreated automatically.";
    acceptLocalButton.disabled = !(review.local && (review.remote || isRecoverableNewTrip));
    compareSection.hidden = false;
  }

  async function compareUnsavedTrip() {
    if (comparing || recovering || !compareTripSelect.value ||
        cloudWritesPending > 0 || !navigator.onLine) return;
    comparing = true;
    compareButton.disabled = true;
    clearComparison();
    const id = compareTripSelect.value;
    recoveryMessage.textContent = "Reading the latest cloud copy...";
    try {
      await verifyAccount();
      const review = await window.voyafundraConflicts.review(id);
      if (compareTripSelect.value !== id) {
        throw new Error("Selected trip changed. Compare again.");
      }
      currentComparison = review;
      renderConflictComparison(review);
      recoveryMessage.textContent = "Comparison ready. No changes have been saved or discarded.";
    } catch (error) {
      recoveryMessage.textContent = error.message || "Could not compare trip versions.";
    } finally {
      comparing = false;
      updateConflictChoices();
    }
  }

  async function chooseConflictVersion(choice) {
    if (recovering || comparing || !currentComparison) return;
    if (!acknowledgeConflict.checked) {
      recoveryMessage.textContent = "Please acknowledge the replacement warning first.";
      return;
    }
    const reviewed = currentComparison;
    const local = choice === "local";
    const warning = local
      ? "Replace the saved CLOUD trip with this device's entire trip, " +
        "including its savings and travel options? This will not merge changes."
      : "Replace this device's unsaved trip with the latest CLOUD version? " +
        "Download your backup first if you may need your local changes.";
    if (!window.confirm(warning)) return;
    recovering = true;
    acceptCloudButton.disabled = true;
    acceptLocalButton.disabled = true;
    recoveryMessage.textContent = "Verifying and applying your choice...";
    try {
      await verifyAccount();
      if (local) await window.voyafundraConflicts.useLocal(reviewed);
      else await window.voyafundraConflicts.useCloud(reviewed);
      clearComparison();
      updateConflictChoices();
      if (hasUnconfirmedChanges()) {
        recoveryMessage.textContent =
          "Trip resolved. Other unsaved trips still need review.";
        updateRecoveryDetails();
      } else {
        recoveryPanel.hidden = true;
        recoveryMessage.textContent = "";
      }
    } catch (error) {
      clearComparison();
      recoveryMessage.textContent =
        (error.message || "Resolution failed.") + " No local edits were discarded.";
    } finally {
      recovering = false;
      updateConflictChoices();
      redraw();
    }
  }

  async function verifyAccount() {
    const currentId = cloudUserId;
    const { data, error } = await supabaseClient.auth.getUser();
    if (error || !data?.user || !currentId || data.user.id !== currentId) {
      throw new Error("Your account changed. Please sign in again.");
    }
    return currentId;
  }

  async function refreshTrips() {
    if (refreshing || recovering || !navigator.onLine || !cloudReady || !cloudUserId) return;
    if (cloudWritesPending > 0) {
      view.setStatus("saving", "Wait for current saves before refreshing");
      return;
    }
    if (cloudRecoveryPendingDrafts.length || cloudRecoveryReadError) {
      view.setStatus("error", "Review local recovery drafts before refreshing");
      showDrafts();
      return;
    }
    if (cloudSaveError || cloudUnsavedTripIds.size) {
      view.setStatus("error", "Unsaved changes detected — refresh blocked");
      showRecovery();
      return;
    }
    if (!document.getElementById("modalLayer")?.classList.contains("hidden")) {
      alert("Close the trip editor before refreshing.");
      return;
    }
    if (!window.confirm("Reload trips from the cloud? This returns you to My Trips.")) return;
    refreshing = true;
    refreshButton.disabled = true;
    view.setStatus("loading", "Refreshing trips...");
    try {
      await waitForCloudSaves();
      if (cloudSaveError || cloudWritesPending > 0 || cloudUnsavedTripIds.size) {
        throw new Error("An unsaved trip change is still pending.");
      }
      const currentId = await verifyAccount();
      await refreshCloudTripsSafely(currentId);
      view.setStatus("saved", "Trips refreshed from the cloud");
    } catch (error) {
      view.setStatus("error", error.message || "Unable to refresh trips");
      recoveryMessage.textContent = error.message || "Unable to refresh trips";
    } finally {
      refreshing = false;
      redraw();
    }
  }

  function downloadUnsavedBackup() {
    if (!hasUnconfirmedChanges()) {
      recoveryMessage.textContent = "There are no unconfirmed trip edits to export.";
      return;
    }
    const snapshot = getCloudRecoverySnapshot();
    if (!snapshot.unsaved.length) {
      recoveryMessage.textContent = "No unsaved trip snapshots are available.";
      return;
    }
    // Download is user-initiated. We cannot verify that the file was saved,
    // so the discard acknowledgement must still be checked by the user.
    const contents = JSON.stringify(snapshot, null, 2);
    const blob = new Blob([contents], { type: "application/json" });
    const url = URL.createObjectURL(blob);
    const link = document.createElement("a");
    link.href = url;
    link.download = "voyafundra-unsaved-" +
      new Date().toISOString().slice(0, 10) + ".json";
    document.body.appendChild(link);
    link.click();
    link.remove();
    setTimeout(() => URL.revokeObjectURL(url), 20000);
    recoveryMessage.textContent =
      "Backup download requested. Confirm it was saved before discarding edits.";
  }

  async function discardAndRefresh() {
    if (recovering || !hasUnconfirmedChanges()) return;
    if (!acknowledgeDiscard.checked) {
      recoveryMessage.textContent =
        "First save a backup or confirm these are disposable test changes.";
      return;
    }
    if (!navigator.onLine || cloudWritesPending > 0) {
      recoveryMessage.textContent = "Reconnect and finish pending writes first.";
      return;
    }
    if (!document.getElementById("modalLayer")?.classList.contains("hidden")) {
      recoveryMessage.textContent = "Close the trip editor before continuing.";
      return;
    }
    if (!window.confirm(
      "Discard this device's unconfirmed trip changes and reload the saved " +
      "version from Supabase? Changes in the downloaded backup will NOT " +
      "automatically be restored."
    )) return;

    recovering = true;
    discardButton.disabled = true;
    recoveryMessage.textContent = "Checking the account and reloading cloud trips...";
    try {
      const currentId = await verifyAccount();
      // This operation replaces local trips ONLY after a successful cloud
      // read with the same account and no intervening local writes.
      await refreshCloudTripsSafely(currentId, { discardUnsaved: true });
      recoveryPanel.hidden = true;
      acknowledgeDiscard.checked = false;
      view.setStatus("saved", "Trips refreshed — local test edits discarded");
    } catch (error) {
      recoveryMessage.textContent =
        "Recovery was not completed: " + (error.message || String(error));
      view.setStatus("error", "Unsaved changes — recovery not completed");
    } finally {
      recovering = false;
      discardButton.disabled = false;
      redraw();
    }
  }


  function downloadStoredDrafts() {
    if (!cloudUserId || !window.voyafundraDrafts) return;
    const entries = window.voyafundraDrafts.list(cloudUserId);
    if (!entries.length) {
      savedDraftsMessage.textContent = "No recovery drafts remain.";
      return;
    }
    const payload = JSON.stringify({
      format: "voyafundra-recovery-export-v1",
      created_at: new Date().toISOString(),
      drafts: entries,
    }, null, 2);
    const url = URL.createObjectURL(new Blob([payload], {
      type: "application/json",
    }));
    const link = document.createElement("a");
    link.href = url;
    link.download = "voyafundra-recovered-" +
      new Date().toISOString().slice(0, 10) + ".json";
    document.body.appendChild(link);
    link.click();
    link.remove();
    setTimeout(() => URL.revokeObjectURL(url), 20000);
    savedDraftsMessage.textContent =
      "Backup download requested. Check that the file was saved.";
  }

  function stageStoredDrafts() {
    if (!navigator.onLine) {
      savedDraftsMessage.textContent = "Reconnect to compare drafts with the cloud.";
      return;
    }
    if (!window.confirm(
      "Restore local drafts for comparison? They will replace the local " +
      "displayed copy of affected trips, but NO data will be sent to the cloud."
    )) return;
    try {
      const count = restoreSavedDraftsForReview();
      redraw();
      if (count > 0) showRecovery();
      else savedDraftsMessage.textContent =
        "No save drafts were available to restore.";
    } catch (error) {
      savedDraftsMessage.textContent =
        "Draft restoration failed: " + (error.message || String(error));
    }
  }

  function discardStoredDrafts() {
    if (!acknowledgeSavedDiscard.checked) {
      savedDraftsMessage.textContent =
        "Confirm the drafts are disposable or saved in a backup first.";
      return;
    }
    if (!window.confirm(
      "Permanently discard the stored recovery drafts from THIS browser? " +
      "Cloud trips will not be changed."
    )) return;
    try {
      discardSavedDrafts();
      acknowledgeSavedDiscard.checked = false;
      savedDraftsMessage.textContent = "";
      redraw();
    } catch (error) {
      savedDraftsMessage.textContent =
        "Could not discard stored drafts: " + (error.message || String(error));
    }
  }

  restoreSavedDraftsButton.addEventListener("click", stageStoredDrafts);
  downloadSavedDraftsButton.addEventListener("click", () => {
    try {
      downloadStoredDrafts();
    } catch (error) {
      savedDraftsMessage.textContent =
        "Backup failed: " + (error.message || String(error));
    }
  });
  discardSavedDraftsButton.addEventListener("click", discardStoredDrafts);

  compareButton.addEventListener("click", () => void compareUnsavedTrip());
  compareTripSelect.addEventListener("change", () => {
    clearComparison();
    recoveryMessage.textContent = "";
  });
  acceptCloudButton.addEventListener("click",
    () => void chooseConflictVersion("cloud"));
  acceptLocalButton.addEventListener("click",
    () => void chooseConflictVersion("local"));
  refreshButton.addEventListener("click", () => void refreshTrips());
  reviewButton.addEventListener("click", showRecovery);
  closeRecoveryButton.addEventListener("click", () => {
    recoveryPanel.hidden = true;
  });
  downloadBackupButton.addEventListener("click", () => {
    try {
      downloadUnsavedBackup();
    } catch (error) {
      recoveryMessage.textContent = "Backup failed: " + (error.message || String(error));
    }
  });
  discardButton.addEventListener("click", () => void discardAndRefresh());

  window.addEventListener("online", redraw);
  window.addEventListener("offline", redraw);
  new MutationObserver(redraw).observe(document.body, {
    attributes: true,
    attributeFilter: ["class"],
  });

  window.addEventListener("beforeunload", (event) => {
    if (!cloudUserId ||
        (cloudWritesPending === 0 && !cloudSaveError &&
         cloudUnsavedTripIds.size === 0)) return;
    event.preventDefault();
    event.returnValue = "";
  });
  redraw();
})();
````````

### SOURCE: `favicon.svg`

Source Git blob: `e15a0c7a5e73dc3872380c2a53d3f37711402e05` · 254 original UTF-8 bytes.

````````xml

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 64 64">

  <rect width="64" height="64" rx="14" fill="#1c8ca1"></rect>

  <path d="M55 29H37L24 10h-8l8 19H12l-6-7H1l4 10-4 10h5l6-7h12l-8 19h8l13-19h18a3 3 0 0 0 0-6Z" fill="#ffffff"></path>

</svg>
````````

### SOURCE: `index.html`

Source Git blob: `97f1dcb2b11b57e20cf1f75ccf02603150239ade` · 17451 original UTF-8 bytes.

````````html
<!doctype html>
<html lang="en">
  <head>
    <!-- Basic Page Settings -->
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover" />
    <meta name="theme-color" content="#112c50" />

    <!-- Website Title -->
    <title>Voyafundra | Your travel budgets, organized</title>

    <!-- Website Styles -->
    <link rel="stylesheet" href="styles.css" />
    <link rel="stylesheet" href="mobile.css" />
    <link rel="stylesheet" href="experience.css" />
    <link rel="stylesheet" href="trip-calendar.css" />
    <link rel="stylesheet" href="trip-features.css" />
    <link rel="stylesheet" href="trip-v2.css" />
    <link rel="manifest" href="manifest.webmanifest" />
    <meta name="apple-mobile-web-app-capable" content="yes" />
    <meta name="mobile-web-app-capable" content="yes" />
    <meta name="apple-mobile-web-app-title" content="Voyafundra" />
    <meta name="apple-mobile-web-app-status-bar-style" content="default" />

    <!-- iPhone Home Screen and installable PWA icons -->
    <link rel="apple-touch-icon" sizes="180x180" href="apple-touch-icon.png" />
    <link rel="icon" type="image/png" sizes="192x192" href="icon-192.png" />
    <link rel="icon" type="image/png" sizes="512x512" href="icon-512.png" />

    <!-- Browser Tab Icon -->
    <link rel="icon" type="image/svg+xml" href="favicon.svg" />

    <!-- Supabase JavaScript Library -->
    <script
      defer
      src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2"
    ></script>

    <!-- Supabase Configuration -->
    <script defer src="supabase-conf.js"></script>

    <!-- Voyafundra Application -->
    <script defer src="trip-calendar.js"></script>
    <script defer src="trip-insights.js"></script>
    <script defer src="trip-features.js"></script>
    <script defer src="trip-v2-core.js"></script>
    <script defer src="app.js"></script>
    <script defer src="trip-v2-drafts.js"></script>
    <script defer src="trip-v2.js"></script>

    <!-- User Authentication -->
    <script defer src="recovery-drafts.js"></script>
    <script defer src="auth.js"></script>
    <script defer src="mobile.js"></script>
    <script defer src="conflict-recovery.js"></script>
    <script defer src="experience.js"></script>
    <script defer src="trip-backup.js"></script>
    <script defer src="pwa-updates.js"></script>
  </head>

  <body class="auth-pending">
    <script>
      // Set the theme before the loading screen paints.
      // Old fixed-theme preferences do not override the new device default.
      (() => {
        let mode = "system";
        try {
          const saved = localStorage.getItem("travelvault-theme-mode-v2");
          if (saved === "light" || saved === "dark") mode = saved;
        } catch {}
        const dark = mode === "dark" ||
          (mode === "system" && window.matchMedia("(prefers-color-scheme: dark)").matches);
        document.body.classList.toggle("dark-mode", dark);
        document.documentElement.style.colorScheme = dark ? "dark" : "light";
      })();
    </script>
    <div
      id="appLoadingScreen"
      class="app-loading-screen"
      role="status"
      aria-live="polite"
    >
      <div class="loading-content">
        <div class="loading-logo">✈</div>

        <h2>Voyafundra</h2>

        <div class="loading-spinner"></div>

        <p>Loading your travel workspace...</p>
      </div>
    </div>

    <section id="authScreen" class="auth-screen">
      <div class="auth-card">
        <div class="auth-logo">✈</div>

        <h1>Voyafundra</h1>

        <p>Sign in to manage your trips and travel budgets.</p>

        <form id="authForm">
          <div class="field">
            <label for="authEmail">Email address</label>

            <input
              id="authEmail"
              type="email"
              autocomplete="email"
              placeholder="you@example.com"
              required
            />
          </div>

          <div class="field">
            <label for="authPassword">Password</label>

            <input
              id="authPassword"
              type="password"
              autocomplete="current-password"
              placeholder="Enter your password"
              minlength="6"
              required
            />
          </div>

          <button
            id="signInBtn"
            type="submit"
            class="btn btn-primary auth-submit"
          >
            Sign In
          </button>
        </form>

        <button id="signUpBtn" type="button" class="btn-link">
          Don't have an account? Sign Up
        </button>


        <button id="forgotPasswordBtn" type="button" class="btn-link auth-recovery-link">
          Forgot password?
        </button>

        <form id="forgotPasswordForm" class="auth-extra-form" hidden>
          <h2>Reset your password</h2>
          <p>Enter your account email and we'll send a reset link.</p>
          <div class="field">
            <label for="forgotEmail">Email address</label>
            <input id="forgotEmail" type="email" autocomplete="email" required />
          </div>
          <button id="sendResetBtn" type="submit" class="btn btn-primary auth-submit">
            Send reset link
          </button>
          <button id="forgotBackBtn" type="button" class="btn-link">Back to sign in</button>
        </form>

        <form id="resetPasswordForm" class="auth-extra-form" hidden>
          <input type="email" name="username" autocomplete="username" aria-label="Account email" hidden />
          <h2>Choose a new password</h2>
          <p>Use at least 8 characters.</p>
          <div class="field">
            <label for="newPassword">New password</label>
            <input id="newPassword" type="password" autocomplete="new-password" minlength="8" required />
          </div>
          <div class="field">
            <label for="confirmNewPassword">Confirm new password</label>
            <input id="confirmNewPassword" type="password" autocomplete="new-password" minlength="8" required />
          </div>
          <button id="saveNewPasswordBtn" type="submit" class="btn btn-primary auth-submit">
            Update password
          </button>
          <button id="resetBackBtn" type="button" class="btn-link">Back to sign in</button>
        </form>

        <p id="authMessage" class="auth-message"></p>
      </div>
    </section>

    <div class="app-shell">
      <aside class="sidebar" id="appSidebar">
        <a class="brand" href="#" aria-label="Voyafundra home"
          ><span class="brand-icon">✈</span> Voya<span>fundra</span></a
        >
        <div class="side-label">WORKSPACE</div>
        <button class="nav-link active" id="allTripsNav">
          ▦ <span>My trips</span>
        </button>
        <button class="nav-link" id="historyNav">
          ◷ <span>Completed trips</span>
        </button>
        <button class="nav-link" id="settingsNav" type="button">
          ⚙ <span>Settings &amp; Data</span>
        </button>
      </aside>
      <main class="main">
        <header class="topbar">
          <div class="topbar-info">
            <div class="eyebrow">YOUR TRAVEL WORKSPACE</div>

            <h1 id="pageTitle">My trips</h1>

            <p id="pageSubtitle">
              Plan smarter. Save confidently. Remember every trip.
            </p>
          </div>

          <div class="topbar-actions">
            <div class="topbar-actions-row" id="accountActions">
              <button id="mobileSettingsBtn" class="btn btn-outline mobile-settings-btn"
                type="button" aria-label="Settings and data" title="Settings and data">⚙</button>
              <!-- Theme toggle -->
              <button id="themeToggle" type="button" class="theme-toggle">
                <span id="themeIcon">🌙</span>
                <span id="themeLabel">Dark Mode</span>
              </button>

              <!-- Logout -->
              <button
                id="logoutBtn"
                aria-label="Log out"
                type="button"
                class="btn btn-outline"
                hidden
              >
                Log Out
              </button>
            </div>

            <button
              id="newTripBtn"
              type="button"
              class="btn btn-primary new-trip-btn"
            >
              ＋ New Trip
            </button>
          </div>
        </header>

        <!-- Penvoria-inspired cloud status: read-only until a user explicitly refreshes. -->
        <section class="cloud-toolbar" aria-label="Cloud synchronization">
          <div class="cloud-status" role="status" aria-live="polite">
            <span class="cloud-status-indicator" id="cloudStatusIndicator" aria-hidden="true"></span>
            <span id="cloudStatusText">Checking cloud connection...</span>
          </div>
          <div class="cloud-toolbar-actions">
            <button class="btn btn-outline" type="button" id="reviewCloudIssueBtn" hidden>Review unsaved</button>
            <button class="btn btn-outline cloud-refresh" id="refreshTripsBtn" type="button">
              <svg viewBox="0 0 24 24" width="17" height="17" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
                <path d="M20 11a8 8 0 1 0-2.2 5.6"/><path d="M20 4v7h-7"/>
              </svg>
              <span>Refresh</span>
            </button>
          </div>
        </section>
        <section class="saved-drafts-banner" id="savedDraftsBanner" aria-label="Saved trip recovery" hidden>
          <h2>Unsaved trip drafts found on this device</h2>
          <p id="savedDraftsDetails"></p>
          <p>These are local copies from a previous interrupted session. They have NOT been sent back to the cloud. Restoring them only stages them for comparison; nothing is overwritten automatically.</p>
          <p>Local recovery copies are stored in this browser and are not encrypted. Keep this device private and download a backup before discarding any data.</p>
          <div class="saved-drafts-actions">
            <button type="button" class="btn btn-primary" id="restoreSavedDraftsBtn">Restore for review</button>
            <button type="button" class="btn btn-outline" id="downloadSavedDraftsBtn">Download backup</button>
          </div>
          <label class="cloud-recovery-confirm">
            <input type="checkbox" id="acknowledgeSavedDraftDiscard">
            I have downloaded a backup, or these are disposable test drafts.
          </label>
          <button type="button" class="btn btn-outline" id="discardSavedDraftsBtn">Discard stored drafts</button>
          <p id="savedDraftsMessage" role="status" aria-live="polite"></p>
        </section>
        <section class="cloud-recovery-panel" id="cloudRecoveryPanel" aria-labelledby="cloudRecoveryTitle" hidden>
          <h2 id="cloudRecoveryTitle">Review unsaved trip changes</h2>
          <p id="cloudRecoveryDetails"></p>
          <p>These unconfirmed edits are currently on this device, with recovery copies stored locally when the browser permits. Download a backup before discarding changes. Keep your backup private.</p>
          <div class="cloud-recovery-actions">
            <button class="btn btn-outline" type="button" id="downloadRecoveryBackupBtn">Download unsaved backup</button>
            <button class="btn btn-outline" type="button" id="closeCloudRecoveryBtn">Keep my edits</button>
          </div>
          <div class="cloud-conflict-review" id="cloudConflictReview">
            <h3>Compare this device with the cloud</h3>
            <p>Review one unsaved trip at a time. Nothing is overwritten just by comparing.</p>
            <div class="cloud-conflict-select-row">
              <label for="cloudConflictTripSelect">Unsaved trip</label>
              <select id="cloudConflictTripSelect" aria-label="Unsaved trip to compare"></select>
              <button class="btn btn-outline" type="button" id="compareCloudTripBtn">Compare versions</button>
            </div>
            <div id="cloudConflictComparison" hidden>
              <p id="cloudConflictChangeNotice" class="cloud-conflict-notice"></p>
              <div class="cloud-conflict-table" id="cloudConflictTable" aria-label="Comparison of local and cloud trip versions"></div>
              <p class="cloud-conflict-disclaimer">Choosing a version replaces the <strong>entire trip</strong>, including travel options and savings. No fields are merged automatically. Download an unsaved backup first if needed.</p>
              <label class="cloud-recovery-confirm">
                <input type="checkbox" id="acknowledgeConflictChoice" />
                I reviewed both versions and understand that the other version may be lost for this trip.
              </label>
              <div class="cloud-conflict-actions">
                <button class="btn btn-outline" type="button" id="acceptCloudTripBtn">Use cloud version</button>
                <button class="btn btn-outline" type="button" id="acceptLocalTripBtn">Save my version to cloud</button>
              </div>
            </div>
          </div>
          <label class="cloud-recovery-confirm">
            <input type="checkbox" id="acknowledgeRecoveryDiscard" />
            I have saved a backup, or these edits are disposable test data.
          </label>
          <button class="btn btn-outline" type="button" id="discardRecoveryBtn">Discard local changes and reload cloud</button>
          <p id="cloudRecoveryMessage" role="status" aria-live="polite"></p>
        </section>
        <details class="trip-backup-panel" id="tripBackupPanel">
          <summary>Data backup &amp; restore</summary>
          <div class="trip-backup-body">
            <p>Download a private Version 2 JSON backup of trips, savings, expenses, itineraries, bookings and checklists. Version 1 files are still accepted for restoration. Keep this file secure.</p>
            <button type="button" id="exportTripsBtn" class="btn btn-outline">Download complete backup</button>
            <div class="field full">
              <label for="importTripsFile">Restore a Voyafundra full backup</label>
              <input id="importTripsFile" type="file" accept=".json,application/json" />
              <span class="hint">Only missing trips can be restored. Existing trips will not be overwritten or deleted.</span>
            </div>
            <pre id="tripBackupPreview" class="trip-backup-preview" role="status">Choose a Voyafundra full backup to preview its contents.</pre>
            <label class="cloud-recovery-confirm">
              <input type="checkbox" id="approveTripRestore" />
              I reviewed the preview and want to restore only the missing trips.
            </label>
            <button type="button" id="restoreTripsBtn" class="btn btn-outline" disabled>Restore missing trips</button>
            <p id="tripBackupMessage" role="status" aria-live="polite"></p>
          </div>
        </details>
        <div class="connection-banner" id="connectionBanner" role="status" hidden>
          You're offline. Cloud changes can't be saved or refreshed until you reconnect.
        </div>

        <div id="appContent"></div>

        <footer class="footer">
          © <span id="currentYear"></span> Voyafundra. Plan your journey. Fund
          your adventure.
        </footer>
      </main>
    </div>
    <div class="modal-layer hidden" id="modalLayer" role="presentation">
      <div
        class="modal"
        role="dialog"
        aria-modal="true"
        aria-labelledby="modalHeading"
      >
        <div class="modal-header">
          <h2 id="modalHeading"></h2>
          <button type="button" class="close-btn" id="modalClose" aria-label="Close form">
            ×
          </button>
        </div>
        <div id="modalBody"></div>
      </div>
    </div>
    <nav id="mobileNav" class="mobile-nav" aria-label="Mobile navigation" hidden>
      <button type="button" class="mobile-nav-item active" data-mobile-action="trips" aria-label="My Trips" aria-current="page">
        <svg viewBox="0 0 24 24" aria-hidden="true"><rect x="3" y="3" width="7" height="7" rx="1.5"/><rect x="14" y="3" width="7" height="7" rx="1.5"/><rect x="3" y="14" width="7" height="7" rx="1.5"/><rect x="14" y="14" width="7" height="7" rx="1.5"/></svg>
        <span>My Trips</span>
      </button>
      <button type="button" class="mobile-nav-item" data-mobile-action="history" aria-label="Completed Trips">
        <svg viewBox="0 0 24 24" aria-hidden="true"><path d="M3 5v5h5"/><path d="M4 10a9 9 0 1 1 2 8"/><path d="M12 7v5l3 2"/></svg>
        <span>Completed</span>
      </button>
    </nav>
    <section id="versionUpdateNotice" class="version-update-notice" aria-label="Application update" aria-live="polite" hidden>
      <strong>Voyafundra update available</strong>
      <p>A newer version is ready. Save your work before updating.</p>
      <div class="version-update-actions">
        <button type="button" class="btn btn-primary" id="applyVersionUpdate">Update now</button>
        <button type="button" class="btn btn-outline" id="deferVersionUpdate">Later</button>
      </div>
      <p id="versionUpdateMessage" class="version-update-message" role="status"></p>
    </section>
    <div id="toast" class="toast hidden" role="status" aria-live="polite"></div>
  </body>
</html>
````````

### SOURCE: `manifest.webmanifest`

Source Git blob: `352e66ffc4ee8d25d5f885a299da59727a85d1b4` · 665 original UTF-8 bytes.

````````json
{
  "name": "Voyafundra - Travel Planner",
  "short_name": "Voyafundra",
  "description": "Plan journeys, compare travel costs and track savings.",
  "id": "./",
  "start_url": "./",
  "scope": "./",
  "display": "standalone",
  "background_color": "#102b4e",
  "theme_color": "#102b4e",
  "icons": [
    {
      "src": "./icon-192.png",
      "sizes": "192x192",
      "type": "image/png",
      "purpose": "any"
    },
    {
      "src": "./icon-512.png",
      "sizes": "512x512",
      "type": "image/png",
      "purpose": "any"
    },
    {
      "src": "./favicon.svg",
      "sizes": "any",
      "type": "image/svg+xml",
      "purpose": "any"
    }
  ]
}
````````

### SOURCE: `mobile.css`

Source Git blob: `88e8cfc605e0c89c472726bebcb4fb1aec0555f2` · 6205 original UTF-8 bytes.

````````css
/* Voyafundra: mobile layout. Desktop styles remain in styles.css. */
.mobile-nav { display: none; }
html { -webkit-text-size-adjust: 100%; }
body { overscroll-behavior-x: none; }
button, input, select, textarea { -webkit-tap-highlight-color: transparent; }
@media (max-width: 700px) {
  .app-shell { display: block; min-height: 100dvh; }
  .sidebar { display: flex; justify-content: center; align-items: center; width: 100%; min-height: 0; padding: 12px 16px; border-bottom: 1px solid var(--sidebar-border); }
  .sidebar .brand { margin: 0; font-size: 20px; }
  .sidebar .side-label, .sidebar .nav-link, .sidebar .sidebar-bottom { display: none; }
  .main { max-width: 100%; padding: 20px 16px calc(105px + env(safe-area-inset-bottom, 0px)); }
  .topbar { flex-direction: column; align-items: stretch; gap: 14px; }
  .topbar h1 { font-size: 27px; overflow-wrap: anywhere; }
  .topbar-info p { font-size: 13px; }
  .topbar-actions { width: 100%; }
  .topbar-actions-row { display: flex; width: 100%; gap: 10px; }
  .topbar-actions-row > button { flex: 1 1 0; min-width: 0; min-height: 44px; }
  .topbar-actions .new-trip-btn { display: inline-flex; align-items: center; justify-content: center; width: min(100%, 210px); min-height: 44px; margin: 0 0 0 auto; font-weight: 750; }
  .stats { grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 10px; }
  .stat { min-width: 0; padding: 16px 12px; }
  .stat-value { font-size: clamp(17px, 4.5vw, 23px); overflow-wrap: anywhere; }
  .trip-grid { grid-template-columns: minmax(0, 1fr); }
  .trip-card { width: 100%; padding: 18px; }
  .card-bottom { gap: 10px; }
  .card-bottom > div { min-width: 0; }
  .card-bottom strong { display: block; overflow-wrap: anywhere; }
  .detail-actions, .panel-head { flex-wrap: wrap; }
  .detail-actions .btn { min-height: 44px; }
  .panel { padding: 16px 14px; }
  .panel-head h2 { font-size: 18px; }
  .panel-head .btn { min-height: 44px; }
  .table-scroll { max-width: 100%; overflow-x: auto; -webkit-overflow-scrolling: touch; overscroll-behavior-x: contain; }
  .data-table { min-width: 650px; font-size: 12px; }
  .modal-layer { align-items: end; padding: 0; }
  .modal { width: 100%; max-width: 100%; max-height: 88dvh; padding: 20px 16px calc(20px + env(safe-area-inset-bottom, 0px)); border-radius: 20px 20px 0 0; overflow-y: auto; overscroll-behavior: contain; -webkit-overflow-scrolling: touch; }
  .modal-header { position: sticky; top: -20px; z-index: 5; padding: 8px 0 14px; background: var(--surface); }
  .form-grid { grid-template-columns: minmax(0, 1fr); }
  .field input, .field select, .field textarea, .auth-card input { min-height: 46px; max-width: 100%; font-size: 16px; }
  .modal-actions { position: sticky; bottom: 0; padding-top: 12px; background: var(--surface); }
  .modal-actions .btn { flex: 1; min-height: 46px; }
  .saver-row { grid-template-columns: minmax(0, 1fr); gap: 10px; }
  .saver-row .field label { font-size: 12px; }
  .saver-remove { width: 100%; min-height: 42px; }
  .location-option { min-height: 44px; }
  .auth-screen { min-height: 100dvh; padding: max(20px, env(safe-area-inset-top, 0px)) 18px max(20px, env(safe-area-inset-bottom, 0px)); }
  .auth-card { width: 100%; padding: 28px 20px; }
  .toast { left: 16px; right: 16px; bottom: calc(85px + env(safe-area-inset-bottom, 0px)); text-align: center; }
  .mobile-nav:not([hidden]) { position: fixed; z-index: 25; left: 0; right: 0; bottom: 0; display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); min-height: 65px; padding: 7px 10px calc(7px + env(safe-area-inset-bottom, 0px)); background: var(--surface); border-top: 1px solid var(--border); box-shadow: 0 -6px 24px rgba(0, 0, 0, .08); }
  .mobile-nav-item { display: flex; flex-direction: column; justify-content: center; align-items: center; gap: 3px; min-width: 0; min-height: 48px; padding: 5px; background: transparent; color: var(--text-secondary); border: 0; border-radius: 12px; font-size: 11px; font-weight: 700; }
  .mobile-nav-icon { font-size: 24px; line-height: 1; }
  .mobile-nav-item.active { background: var(--surface-alt); color: var(--primary); }
  body:not(.authenticated) .mobile-nav, body.auth-pending .mobile-nav, body:has(.modal-layer:not(.hidden)) .mobile-nav { display: none !important; }
  .footer { text-align: center; line-height: 1.5; }
}
@media (max-width: 380px) {
  .main { padding-left: 12px; padding-right: 12px; }
  .stat { padding: 13px 10px; }
  .stat-value { font-size: 17px; }
  .topbar-actions-row > button { font-size: 12px; padding: 8px; }
}

/* Phone navigation: brand + compact account controls, action in content. */
@media (max-width: 700px) {
  .sidebar#appSidebar {
    flex-direction: row;
    flex-wrap: nowrap;
    justify-content: space-between;
    gap: 8px;
    padding: calc(10px + env(safe-area-inset-top, 0px)) 12px 10px;
    min-height: 64px;
  }
  .sidebar#appSidebar .brand {
    margin: 0;
    min-width: 0;
    font-size: clamp(16px, 4.6vw, 20px);
    letter-spacing: -0.6px;
  }
  #appSidebar .brand-icon {
    width: 30px;
    height: 30px;
    margin-right: 2px;
    font-size: 19px;
  }
  #appSidebar #accountActions {
    display: flex;
    flex: 0 0 auto;
    width: auto;
    gap: 7px;
    align-items: center;
    margin-left: auto;
  }
  #appSidebar #accountActions > button {
    flex: none;
    display: inline-flex;
    justify-content: center;
    align-items: center;
    width: 42px;
    height: 42px;
    min-height: 42px;
    padding: 0;
    border-radius: 12px;
  }
  #appSidebar #accountActions #themeLabel { display: none; }
  #appSidebar #accountActions #themeIcon { font-size: 19px; }
  #appSidebar #logoutBtn { font-size: 0; }
  #appSidebar #logoutBtn::before {
    content: "⎋";
    font-size: 24px;
    line-height: 1;
  }
  .topbar-actions { align-items: flex-end; gap: 0; }
  .topbar-actions .new-trip-btn { max-width: 210px; }
  .mobile-nav:not([hidden]) { grid-template-columns: repeat(2, minmax(0, 1fr)); }
}
@media (max-width: 380px) {
  #appSidebar #accountActions > button { width: 39px; height: 39px; min-height: 39px; }
  #appSidebar #accountActions { gap: 5px; }
  #appSidebar .brand { font-size: 16px; }
  .topbar-actions .new-trip-btn { max-width: 100%; }
}
````````

### SOURCE: `mobile.js`

Source Git blob: `3a1c5c6fa41a6639067b73b004c40b45adf245f5` · 2950 original UTF-8 bytes.

````````javascript
"use strict";

/* iPhone bottom navigation calls the existing application controls.
   No authentication, database, or trip logic is duplicated here. */
(function initMobileNavigation() {
  const nav = document.getElementById("mobileNav");
  const trips = document.getElementById("allTripsNav");
  const history = document.getElementById("historyNav");
  const settings = document.getElementById("settingsNav");
  const content = document.getElementById("appContent");
  if (!nav || !trips || !history || !content) return;

  function syncNavigation() {
    const active = settings?.classList.contains("active") ? "settings" :
      history.classList.contains("active") ? "history" : "trips";
    nav.querySelectorAll("[data-mobile-action]").forEach((button) => {
      const selected = button.dataset.mobileAction === active;
      button.classList.toggle("active", selected);
      if (selected) button.setAttribute("aria-current", "page");
      else button.removeAttribute("aria-current");
    });
  }

  nav.addEventListener("click", (event) => {
    const button = event.target.closest("[data-mobile-action]");
    if (!button) return;
    switch (button.dataset.mobileAction) {
      case "trips": trips.click(); break;
      case "history": history.click(); break;
      default: return;
    }
    syncNavigation();
    document.querySelector(".main")?.scrollTo({ top: 0, behavior: "instant" });
    window.scrollTo(0, 0);
  });

  trips.addEventListener("click", syncNavigation);
  history.addEventListener("click", syncNavigation);
  settings?.addEventListener("click", syncNavigation);
  new MutationObserver(syncNavigation).observe(content, { childList: true });
  new MutationObserver(() => {
    nav.hidden = !document.body.classList.contains("authenticated");
  }).observe(document.body, { attributes: true, attributeFilter: ["class"] });
  nav.hidden = !document.body.classList.contains("authenticated");
  syncNavigation();
})();


/* Move the existing controls (not clones) beside the brand on phones.
   Preserves all theme and logout listeners when switching screen sizes. */
(function placeAccountActions() {
  const sidebar = document.getElementById("appSidebar");
  const actions = document.getElementById("accountActions");
  const originalParent = document.querySelector(".topbar-actions");
  const firstChild = originalParent?.firstElementChild;
  if (!sidebar || !actions || !originalParent || firstChild !== actions) return;
  const mobile = window.matchMedia("(max-width: 700px)");

  function arrange() {
    if (mobile.matches) {
      sidebar.appendChild(actions);
    } else if (actions.parentNode !== originalParent) {
      originalParent.insertBefore(actions, originalParent.firstChild);
    }
  }
  if (typeof mobile.addEventListener === "function") {
    mobile.addEventListener("change", arrange);
  } else if (typeof mobile.addListener === "function") {
    mobile.addListener(arrange);
  }
  arrange();
})();
````````

### SOURCE: `pwa-updates.js`

Source Git blob: `cbfaf633ed81ad468e143aa627e7bb2c79a940a1` · 6748 original UTF-8 bytes.

````````javascript
"use strict";

/*
  Voyafundra update prompt, adapted from Penvoria's user-approved update UX.
  Compare the deployed application's public, same-origin source assets.
  This avoids service-worker caching private trips and works for both browser
  and iPhone Home Screen installs. A changed deployed asset prompts to reload.
*/
(() => {
  const notice = document.getElementById("versionUpdateNotice");
  const applyButton = document.getElementById("applyVersionUpdate");
  const laterButton = document.getElementById("deferVersionUpdate");
  const message = document.getElementById("versionUpdateMessage");
  if (!notice || !applyButton || !laterButton || !message) return;

  // Detect HTML, desktop/mobile styling, authentication and app code changes.
  // Fetch source files without involving any private Supabase data.
  const FILES = [
    "index.html", "app.js", "auth.js", "styles.css",
    "mobile.css", "mobile.js", "experience.css", "experience.js",
    "trip-calendar.js", "trip-calendar.css", "conflict-recovery.js",
    "recovery-drafts.js", "trip-insights.js", "trip-features.js",
    "trip-features.css", "trip-backup.js",
    "trip-v2.js", "trip-v2-core.js", "trip-v2-drafts.js",
    "trip-v2.css",
    "pwa-updates.js", "manifest.webmanifest"
  ];
  const CHECK_INTERVAL_MS = 120000;
  let baseline = null;
  let pendingVersion = null;
  let dismissedVersion = null;
  let checking = false;
  let applying = false;

  // Lightweight deterministic hash. Not a security hash; only change detection.
  function fingerprint(value) {
    let hash = 2166136261;
    for (let index = 0; index < value.length; index += 1) {
      hash ^= value.charCodeAt(index);
      hash = Math.imul(hash, 16777619);
    }
    return (hash >>> 0).toString(16);
  }

  async function deployedVersion() {
    // A protected Vercel preview may redirect assets to Vercel SSO.
    // If any asset is inaccessible, skip this check rather than showing
    // a misleading update prompt.
    const parts = await Promise.all(FILES.map(async (path) => {
      const assetUrl = new URL(path, document.baseURI);
      const response = await fetch(assetUrl, {
        method: "GET",
        cache: "no-store",
        credentials: "same-origin",
        redirect: "follow"
      });
      const finalUrl = new URL(response.url);
      if (!response.ok || finalUrl.origin !== location.origin ||
          finalUrl.pathname !== assetUrl.pathname) {
        throw new Error("Update check asset unavailable: " + path);
      }
      const source = await response.text();
      return path + ":" + source.length + ":" + fingerprint(source);
    }));
    return fingerprint(parts.join("|"));
  }

  function blocker() {
    if (!navigator.onLine) return "Reconnect to the internet before updating.";
    if (document.body.classList.contains("auth-pending")) {
      return "Finish loading your account before updating.";
    }
    if (document.body.classList.contains("authenticated")) {
      if (typeof cloudReady === "undefined" || !cloudReady) {
        return "Your cloud workspace is still loading.";
      }
      if (typeof cloudSaveError !== "undefined" && cloudSaveError) {
        return "A cloud save failed. Resolve unsaved trip changes before updating.";
      }
      if (typeof cloudWritesPending !== "undefined" && cloudWritesPending > 0) {
        return "Trip changes are still saving. Try again when all changes are saved.";
      }
      if (typeof cloudUnsavedTripIds !== "undefined" &&
          cloudUnsavedTripIds.size > 0) {
        return "Unconfirmed trip edits must be resolved before updating.";
      }
      if (typeof cloudRecoveryPendingDrafts !== "undefined" &&
          cloudRecoveryPendingDrafts.length > 0) {
        return "Review saved recovery drafts before updating.";
      }
      if (typeof cloudRecoveryReadError !== "undefined" &&
          cloudRecoveryReadError) {
        return "Recovery storage must be checked before updating.";
      }
      if (window.voyafundraV2?.status?.().unconfirmed) {
        return "Resolve unconfirmed expense and itinerary drafts before updating.";
      }
    }
    const modal = document.getElementById("modalLayer");
    if (modal && !modal.classList.contains("hidden")) {
      return "Finish or close the trip editor before updating.";
    }
    return null;
  }

  async function checkForUpdate() {
    if (checking || !navigator.onLine || document.hidden || applying) return;
    checking = true;
    try {
      const version = await deployedVersion();
      if (baseline === null) {
        baseline = version;
      } else if (version !== baseline) {
        pendingVersion = version;
        if (version !== dismissedVersion) {
          notice.hidden = false;
          message.textContent = "";
        }
      } else {
        pendingVersion = null;
        notice.hidden = true;
      }
    } catch (error) {
      // Authentication-protected previews and transient network errors
      // should not interrupt a running trip editor.
      console.debug("Voyafundra update check unavailable:", error.message);
    } finally {
      checking = false;
    }
  }

  applyButton.addEventListener("click", async () => {
    if (applying || !pendingVersion) return;
    applying = true;
    applyButton.disabled = true;
    message.textContent = "Checking trip changes before updating...";

    try {
      // Wait for queued writes and respect any cloud error.
      if (typeof waitForCloudSaves === "function") {
        await waitForCloudSaves();
      }
      const reason = blocker();
      if (reason) {
        message.textContent = reason;
        return;
      }
      // The selected update should still exist on the server.
      const latest = await deployedVersion();
      if (latest === baseline) {
        message.textContent = "The update is no longer available.";
        pendingVersion = null;
        notice.hidden = true;
        return;
      }
      message.textContent = "Opening the updated version...";
      window.location.reload();
    } catch (error) {
      message.textContent = "Update paused: " + (error.message || String(error));
    } finally {
      applying = false;
      applyButton.disabled = false;
    }
  });

  laterButton.addEventListener("click", () => {
    dismissedVersion = pendingVersion;
    notice.hidden = true;
  });

  document.addEventListener("visibilitychange", () => {
    if (!document.hidden) void checkForUpdate();
  });
  window.addEventListener("focus", () => void checkForUpdate());
  window.addEventListener("online", () => void checkForUpdate());

  // Initial snapshot then periodic checks; no automatic page reload.
  void checkForUpdate();
  setInterval(() => void checkForUpdate(), CHECK_INTERVAL_MS);
})();
````````

### SOURCE: `README.md`

Source Git blob: `dc6ba51fc1eb29a9288280fa55d35a9fc7f06048` · 5547 original UTF-8 bytes.

````````markdown
# Voyafundra

Voyafundra is a responsive travel budget, savings and checklist planner. The frontend uses plain HTML, CSS and JavaScript. Supabase provides authentication and per-user trip storage; Vercel hosts the site.

## Features

- Separate trips with Planning, Upcoming and Completed status and a history view.
- A multi-person savings tracker with monthly targets and recorded contributions.
- Savings insights: monthly amount needed before departure, recent planned-versus-saved progress, and travel budget comparison.
- Travel options: ticket price in MVR, USD purchased at a manually entered bank rate, stay and extras.
- Countdown to each trip's departure date, using the device's calendar date.
- Editable per-trip travel checklists with completion state and optional due dates.
- Theme-aware date/month pickers, device theme support and responsive iPhone PWA layout.
- Actual expense tracking: paid, planned and refunded entries, MVR/USD conversion
  with saved bank-rate snapshots, category allocations, and expense CSV exports.
- Trip itineraries and bookings with day-by-day plans, provider references,
  local travel times, confirmation status and costs kept separate from spending.
- USD savings purchases: buy dollars from already-recorded MVR savings at
  a manually entered bank rate on each transaction. A saver’s available MVR
  decreases by USD bought × its own stored rate, and USD held increases.
  Conversion is **not** extra savings or a trip expense. Purchase history
  supports editing/deletion, preserves different exchange rates, and is
  included in full backups and trip reports.
- Saved-by-person forecasts and reusable travel checklist templates with
  categories, priorities and overdue indicators.
- Per-trip printable/JSON reports and a Settings & Data screen.
- Version 2 full-account JSON backup of trips, expenses and itinerary records,
  with create-only restoration and support for earlier Version 1 files.
- Independent trip saves, server-managed revision checks, unsaved-edit review and local recovery drafts.

## Getting started

1. Open the deployed Voyafundra site and sign up or log in.
2. Select New Trip. Set a destination, travel dates, budget, savers and savings schedule.
3. Save and wait for the cloud indicator to confirm all changes have been saved.
4. Open a trip to compare flight costs, track savings, review budget insights and manage the travel checklist.
5. Use Data backup & restore to download a private copy of all saved trips or restore missing ones from your own account's backup.
6. Find completed trips under Completed Trips.

## Financial definitions

All budgets and savings are displayed in MVR.

Estimated travel option cost = ticket MVR + USD purchased × MVR/USD exchange rate + accommodation MVR + extras MVR.

Travel options are alternatives, not cumulative expenses. They are also not treated as spending that has already occurred.

The monthly amount needed is remaining savings divided by the number of calendar months from the current month through the departure month (inclusive). This is a planning estimate, not a guarantee that the target will be met.

## Cloud synchronization and security

The public.trips table stores one JSON trip per user/id, with user ownership enforced by Supabase RLS. The server increments a numeric revision on every insert/update. The current app checks that revision before changing or deleting an existing trip; a stale revision is rejected.

Unconfirmed edits can be reviewed before refreshing, and an emergency draft is attempted in account-scoped browser storage before each trip save. Browser storage is NOT encrypted or a substitute for a private JSON backup. Keep recovery and full backup files private. Old browser tabs running earlier whole-list writers should be closed/refreshed before editing the same trips as the new version.

Import restores only absent trip IDs after confirming the same account and a preview. Existing trip IDs are never overwritten by the import feature.

## Development and testing

This is a static JavaScript app with no build step. Node.js 22 or newer is recommended for the tests. In a shell from the project root, run:

    for file in *.js; do node --check "$file"; done
    node --test tests/*.test.cjs

On Windows PowerShell, run the checks using a PowerShell-compatible loop:

    Get-ChildItem -Filter *.js | ForEach-Object { node --check $_.FullName }
    node --test tests/*.test.cjs

Changes are developed and tested on the beta-testing branch. GitHub Actions runs syntax checks and automated regression tests for cloud saves, recovery, savings, checklists and backup validation. Desktop and iPhone UI testing remains an important manual release check.

Vercel hosts deployments and Supabase handles authenticated data. Use disposable test trips for destructive testing when beta and production share the database.

## Current limitations

- No automatic exchange-rate feed or direct banking integration.
- No fully supported offline synchronization.
- No automatic field-by-field merge of simultaneous trip changes.
- Recovery drafts on a device are not synchronized across devices.
- Full-backup restore inserts only missing trips, expenses and itinerary records;
  it does not replace existing records and may be partially completed if interrupted.
- A backup belongs to the account from which it was exported.

Full Voyafundra 2.0 test and release gates are in `docs/v2-release-checklist.md`.

More detail is in docs/data-protection-foundation.md and docs/trip-revisions.md.
````````

### SOURCE: `recovery-drafts.js`

Source Git blob: `4db850ea2940d0c533a01b648fb915fa2a73afd6` · 4759 original UTF-8 bytes.

````````javascript
"use strict";

/*
 * Per-account, per-trip emergency journal.
 *
 * Write synchronously BEFORE starting a cloud request, then remove only after
 * confirmed successful persistence (or a user's explicit discard).
 * These drafts are NOT encrypted and remain in this browser's origin storage.
 * Never store passwords, access tokens, or Supabase secrets here.
 */
(() => {
  const PREFIX = "voyafundra.recovery.v1.";
  const MAX_ENTRY_BYTES = 400 * 1024;
  const MAX_ACCOUNT_BYTES = 2 * 1024 * 1024;
  const MAX_ACCOUNT_DRAFTS = 40;

  const validId = (value) =>
    typeof value === "string" && value.length > 0 &&
    value.length <= 150 && /^[A-Za-z0-9_.-]+$/.test(value);
  const prefixFor = (userId) => {
    if (!validId(userId)) throw new Error("Invalid account for recovery storage.");
    return PREFIX + userId + ".";
  };
  const storageKey = (userId, tripId) => {
    if (!validId(tripId)) throw new Error("Invalid trip for recovery storage.");
    return prefixFor(userId) + tripId;
  };
  const byteSize = (value) => new TextEncoder().encode(value).length;
  const copy = (value) => JSON.parse(JSON.stringify(value));

  function readEntry(userId, tripId) {
    const raw = localStorage.getItem(storageKey(userId, tripId));
    if (raw === null) return null;
    let value;
    try {
      value = JSON.parse(raw);
    } catch {
      throw new Error("A saved recovery draft is damaged. Do not clear site data.");
    }
    if (value?.schema !== "voyafundra-recovery-v1" ||
        value.userId !== userId || value.tripId !== tripId ||
        typeof value.token !== "string" ||
        (value.action !== "save" && value.action !== "delete") ||
        (value.action === "save" && (!value.trip || value.trip.id !== tripId))) {
      throw new Error("Recovery draft format is invalid. Do not clear site data.");
    }
    return value;
  }

  function list(userId) {
    const prefix = prefixFor(userId);
    const keys = [];
    for (let i = 0; i < localStorage.length; i++) {
      const key = localStorage.key(i);
      if (typeof key === "string" && key.startsWith(prefix)) keys.push(key);
    }
    // A missing/damaged entry must not silently be deleted.
    return keys.sort().map((key) => readEntry(userId, key.slice(prefix.length)));
  }

  function record(userId, tripId, action, trip, baseVersion) {
    if (action !== "save" && action !== "delete") {
      throw new Error("Unsupported recovery draft action.");
    }
    const existing = readEntry(userId, tripId);
    if (action === "save" && (!trip || trip.id !== tripId)) {
      throw new Error("Recovery draft and trip IDs do not match.");
    }
    // Preserve the earliest known cloud version across queued writes.
    // If the first save was acknowledged but a later one was interrupted,
    // a stale version will cause an explicit conflict rather than data loss.
    const token = Date.now().toString(36) + "-" +
      Math.random().toString(36).slice(2);
    const entry = {
      schema: "voyafundra-recovery-v1",
      userId, tripId, action,
      trip: action === "save" ? copy(trip) : null,
      baseVersion: existing ? existing.baseVersion : (baseVersion ?? null),
      writtenAt: new Date().toISOString(),
      token,
    };
    const raw = JSON.stringify(entry);
    const size = byteSize(raw);
    if (size > MAX_ENTRY_BYTES) {
      throw new Error("Trip draft exceeds the local recovery size limit.");
    }
    const current = list(userId).filter((item) => item.tripId !== tripId);
    if (current.length >= MAX_ACCOUNT_DRAFTS ||
        current.reduce((total, item) => total + byteSize(JSON.stringify(item)), size) >
          MAX_ACCOUNT_BYTES) {
      throw new Error("Local recovery storage is full; export existing drafts.");
    }
    localStorage.setItem(storageKey(userId, tripId), raw);
    if (readEntry(userId, tripId)?.token !== token) {
      throw new Error("Could not verify that this draft was saved locally.");
    }
    return token;
  }

  function forget(userId, tripId, token) {
    const existing = readEntry(userId, tripId);
    if (!existing) return false;
    // A previous queued save must never erase a newer draft.
    if (token && existing.token !== token) return false;
    localStorage.removeItem(storageKey(userId, tripId));
    if (localStorage.getItem(storageKey(userId, tripId)) !== null) {
      throw new Error("Could not clear the recovery draft.");
    }
    return true;
  }

  function covers(userId, ids) {
    try {
      return ids.every((id) => {
        const saved = readEntry(userId, id);
        return !!saved && saved.action === "save" &&
          saved.trip?.id === id;
      });
    } catch {
      return false;
    }
  }

  window.voyafundraDrafts = { record, list, forget, readEntry, covers };
})();
````````

### SOURCE: `styles.css`

Source Git blob: `9e7a9b905637fc820ad63889229d7e99c42ce8b0` · 24681 original UTF-8 bytes.

````````css
/* ==========================================
   TRAVELVAULT - MAIN STYLESHEET
========================================== */

/* ---------- THEME VARIABLES ---------- */

:root {
  font-family:
    Inter,
    ui-sans-serif,
    system-ui,
    -apple-system,
    "Segoe UI",
    sans-serif;

  font-synthesis: none;

  --bg: #f4f7fb;
  --surface: #ffffff;
  --surface-alt: #f5f8fc;
  --surface-hover: #eaf7f7;

  --text: #182b46;
  --text-secondary: #6c7e91;
  --text-muted: #8494a5;

  --border: #e3eaf2;
  --border-strong: #d6e0ea;

  --primary: #177d91;
  --primary-hover: #136a7b;
  --teal: #168798;
  --positive: #118a76;
  --negative: #c7534a;

  --sidebar-bg: #102b4e;
  --sidebar-text: #c5d7e8;
  --sidebar-hover: #254768;
  --sidebar-border: #365273;

  --input-bg: #ffffff;
  --table-head: #f1f6f9;
  --table-foot: #f4f9f8;
  --progress-bg: #e6edf2;

  --shadow: 0 5px 19px rgba(29, 58, 91, 0.035);

  color: var(--text);
  background: var(--bg);
}

/* ---------- DARK MODE VARIABLES ---------- */

body.dark-mode {
  color-scheme: dark;

  --bg: #152238;
  --surface: #1e3049;
  --surface-alt: #253b57;
  --surface-hover: #304c6b;

  --text: #e5edf8;
  --text-secondary: #b4c4d8;
  --text-muted: #9fb0c6;

  --border: #34465e;
  --border-strong: #405b78;

  --primary: #2399a6;
  --primary-hover: #1d8290;
  --teal: #55d7b1;
  --positive: #55d7b1;
  --negative: #ff8e87;

  --sidebar-bg: #101d32;
  --sidebar-text: #c5d7e8;
  --sidebar-hover: #254768;
  --sidebar-border: #365273;

  --input-bg: #101d32;
  --table-head: #253b57;
  --table-foot: #263e53;
  --progress-bg: #34465e;

  --shadow: 0 5px 19px rgba(0, 0, 0, 0.12);
}

/* ==========================================
   GLOBAL RESET
========================================== */

* {
  box-sizing: border-box;
}

body {
  margin: 0;
  background: var(--bg);
  color: var(--text);
}

button,
input,
select,
textarea {
  font: inherit;
}

button {
  cursor: pointer;
}

button:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}

button:focus-visible,
a:focus-visible,
label[for]:focus-visible {
  outline: 2px solid #70adff;
  outline-offset: 3px;
}

h1 {
  font-size: 32px;
  letter-spacing: -1px;
  margin: 7px 0;
}

h2 {
  font-size: 21px;
  letter-spacing: -0.5px;
  margin: 0;
}

h3 {
  margin: 0 0 6px;
  font-size: 16px;
}

p {
  line-height: 1.5;
  margin: 6px 0;
  color: var(--text-secondary);
}

.hidden {
  display: none !important;
}

/* ==========================================
   APPLICATION LAYOUT
========================================== */

.app-shell {
  display: flex;
  min-height: 100vh;
}

.main {
  flex: 1;
  min-width: 0;
  max-width: 1600px;
  padding: 35px clamp(18px, 4vw, 64px) 22px;
  background: var(--bg);
}

/* ==========================================
   SIDEBAR
========================================== */

.sidebar {
  display: flex;
  flex-direction: column;

  width: 238px;
  flex: 0 0 238px;
  min-height: 100vh;

  padding: 28px 16px;

  background: var(--sidebar-bg);
  color: #ffffff;
}

/* ---------- BRAND ---------- */

.brand {
  margin: 2px 8px 55px;

  color: #ffffff;
  font-size: 24px;
  font-weight: 800;
  letter-spacing: -1px;

  text-decoration: none;
  white-space: nowrap;
}

.brand span:last-child {
  color: #6ac7d0;
}

.brand-icon {
  display: inline-grid;
  place-items: center;

  width: 36px;
  height: 36px;
  margin-right: 4px;

  background: #1c8ca1;
  border-radius: 11px;

  color: #ffffff;
  letter-spacing: 0;
}

/* ---------- NAVIGATION ---------- */

.side-label {
  margin: 0 14px 12px;

  color: #91a6be;
  font-size: 11px;
  letter-spacing: 1.6px;
}

.sidebar .nav-link {
  display: flex;
  align-items: center;
  gap: 12px;

  width: 100%;
  margin: 2px 0;
  padding: 13px 15px;

  background: transparent;
  color: var(--sidebar-text);

  border: 1px solid transparent;
  border-radius: 10px;

  text-align: left;
  font-weight: 650;

  transition:
    background-color 0.2s ease,
    color 0.2s ease;
}

.sidebar .nav-link:hover {
  background: var(--sidebar-hover);
  color: #ffffff;
}

.sidebar .nav-link.active,
.sidebar .nav-link.active:hover {
  background: #ffffff;
  color: #102b4d;
  border-color: #d6e0ea;
}

/* ==========================================
   TOPBAR
========================================== */

.topbar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 20px;

  margin-bottom: 27px;
}

.topbar-info {
  min-width: 0;
}

.eyebrow {
  color: #268497;

  font-size: 11px;
  font-weight: 800;
  letter-spacing: 1.8px;
  text-transform: uppercase;
}

.topbar-actions {
  display: flex;
  align-items: center;
  gap: 12px;
  flex-shrink: 0;
}

.topbar-actions .btn,
.topbar-actions .theme-toggle {
  min-height: 42px;
  margin: 0;
  white-space: nowrap;
}

/* ---------- THEME TOGGLE ---------- */

.theme-toggle {
  padding: 10px 16px;

  background: var(--surface);
  color: var(--text);

  border: 1px solid var(--border-strong);
  border-radius: 10px;

  font-size: 14px;
  font-weight: 600;

  transition:
    background-color 0.2s ease,
    color 0.2s ease;
}

.theme-toggle:hover {
  background: var(--surface-hover);
}

/* ==========================================
   BUTTONS
========================================== */

.btn {
  padding: 11px 17px;

  border: 1px solid transparent;
  border-radius: 10px;

  font-size: 13px;
  font-weight: 750;
  white-space: nowrap;

  transition: 0.15s ease;
}

.btn:hover {
  filter: brightness(0.96);
}

.btn-primary {
  background: var(--primary);
  color: #ffffff;
}

.btn-primary:hover {
  background: var(--primary-hover);
}

.btn-outline {
  background: var(--surface);
  border-color: var(--border-strong);
  color: var(--text);
}

.btn-outline:hover {
  background: var(--surface-hover);
}

.btn-danger {
  background: #fff3f1;
  color: #be423a;
  border-color: #f8d5d0;
}

.btn-small {
  padding: 8px 11px;
  font-size: 12px;
}

.btn-link {
  padding: 7px;

  background: transparent;
  border: 0;

  color: var(--primary);
  font-weight: 750;
}

/* ==========================================
   DASHBOARD STATISTICS
========================================== */

.stats {
  display: grid;
  grid-template-columns: repeat(4, minmax(0, 1fr));
  gap: 15px;

  margin: 0 0 23px;
}

.stat,
.panel,
.trip-card {
  background: var(--surface);
  border: 1px solid var(--border);
  border-radius: 16px;
  box-shadow: var(--shadow);
}

.stat {
  padding: 19px 20px;
}

.stat-label {
  color: var(--text-secondary);
  font-size: 12px;
  font-weight: 650;
}

.stat-value {
  margin: 11px 0 3px;

  color: var(--text);
  font-size: clamp(19px, 2.2vw, 28px);
  font-weight: 850;
  letter-spacing: -0.9px;

  overflow-wrap: anywhere;
}

.stat-note {
  color: var(--text-muted);
  font-size: 12px;
}

/* ---------- VALUE COLORS ---------- */

.positive {
  color: var(--positive) !important;
}

.negative {
  color: var(--negative) !important;
}

.teal {
  color: var(--teal) !important;
}

/* ==========================================
   TRIP LIST
========================================== */

.section-head {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 12px;

  margin: 22px 0 13px;
}

.section-head h2 {
  font-size: 19px;
}

.trip-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(275px, 1fr));
  gap: 17px;
}

/* ---------- TRIP CARDS ---------- */

.trip-card {
  padding: 21px;
  cursor: pointer;

  transition:
    transform 0.2s ease,
    box-shadow 0.2s ease;
}

.trip-card:hover {
  transform: translateY(-2px);
  box-shadow: 0 9px 28px rgba(0, 0, 0, 0.12);
}

.trip-card:focus-visible {
  outline: 2px solid var(--primary);
  outline-offset: 3px;
}

.trip-heading {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  gap: 8px;
}

.trip-name {
  color: var(--text-secondary);
  font-size: 13px;
}

.trip-destination {
  margin: 11px 0 3px;

  color: var(--text);
  font-size: 19px;
  font-weight: 800;
}

.trip-date {
  margin: 13px 0 19px;

  color: var(--text-muted);
  font-size: 12px;
}

/* ---------- TRIP STATUS ---------- */

.badge {
  display: inline-block;

  padding: 6px 9px;

  background: #e7f4f4;
  color: #117e85;

  border-radius: 20px;

  font-size: 11px;
  font-weight: 800;
}

.badge.upcoming {
  background: #eef1ff;
  color: #5768a9;
}

.badge.completed {
  background: #e9edf4;
  color: #65758d;
}

body.dark-mode .badge {
  background: #164953;
  color: #78e1dd;
}

body.dark-mode .badge.upcoming {
  background: #303d6a;
  color: #bbc9ff;
}

body.dark-mode .badge.completed {
  background: #354259;
  color: #d5e0ef;
}

/* ---------- CARD BUDGET ---------- */

.card-bottom {
  display: flex;
  justify-content: space-between;
  gap: 10px;

  padding-top: 16px;
  border-top: 1px solid var(--border);
}

.card-bottom span {
  display: block;

  margin-bottom: 6px;

  color: var(--text-muted);
  font-size: 11px;
}

.card-bottom strong {
  color: var(--text);
  font-size: 15px;
}

.card-bottom strong.teal {
  color: var(--teal);
}

/* ---------- PROGRESS BAR ---------- */

.progress {
  height: 8px;
  margin-top: 13px;

  background: var(--progress-bg);
  border-radius: 10px;
  overflow: hidden;
}

.progress div {
  height: 100%;

  background: linear-gradient(90deg, #2399a6, #64cbb3);

  border-radius: 10px;
  transition: width 0.2s ease;
}

.progress-caption {
  margin-top: 8px;

  color: var(--text-muted);
  font-size: 11px;
}

/* ==========================================
   TRIP DETAILS
========================================== */

.panel {
  padding: 22px;
  margin: 17px 0;
}

.panel-head {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 10px;

  margin-bottom: 18px;
}

.panel-head p {
  font-size: 13px;
}

.detail-top {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 12px;
  flex-wrap: wrap;
}

.detail-actions {
  display: flex;
  gap: 8px;
  flex-wrap: wrap;
}

.detail-meta {
  display: flex;
  align-items: center;
  gap: 10px;
  flex-wrap: wrap;

  margin-bottom: 17px;

  color: var(--text-secondary);
  font-size: 13px;
}

.back {
  display: inline-block;
  margin-bottom: 16px;
}

.two-col {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 17px;
}

/* ---------- PILLS ---------- */

.pill-row {
  display: flex;
  gap: 6px;
  flex-wrap: wrap;
}

.pill {
  padding: 5px 8px;

  background: var(--surface-alt);
  color: var(--text-secondary);

  border-radius: 20px;
  font-size: 11px;
}

/* ==========================================
   TABLES
========================================== */

.table-scroll {
  overflow-x: auto;
}

.data-table {
  width: 100%;
  min-width: 540px;

  border-collapse: collapse;

  color: var(--text);
  text-align: left;
  font-size: 13px;
}

.data-table th {
  padding: 12px 10px;

  background: var(--table-head);
  color: var(--text-secondary);

  font-size: 11px;
  font-weight: 800;
  letter-spacing: 0.3px;
}

.data-table td {
  padding: 13px 10px;

  border-bottom: 1px solid var(--border);
  vertical-align: middle;
}

.data-table tr:last-child td {
  border-bottom: 0;
}

.data-table tfoot td {
  background: var(--table-foot);
  font-weight: 850;
}

.number {
  text-align: right;
  white-space: nowrap;
  font-variant-numeric: tabular-nums;
}

.inline-actions {
  display: flex;
  align-items: center;
  gap: 5px;
}

/* ==========================================
   EMPTY TRIP STATES
========================================== */

.empty {
  padding: 65px 15px;

  background: var(--surface);
  border: 1px dashed var(--border-strong);
  border-radius: 16px;

  text-align: center;
}

.empty .emoji {
  margin-bottom: 15px;
  font-size: 48px;
}

.empty h2 {
  margin-bottom: 9px;
}

.empty p {
  max-width: 390px;
  margin: 0 auto 18px;
}

/* Completed Trips - no create button */

.completed-empty {
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;

  min-height: 300px;
  padding: 40px 20px;
}

.completed-empty p {
  max-width: 380px;
  margin-top: 10px;
}

/* ==========================================
   MODALS
========================================== */

.modal-layer {
  position: fixed;
  inset: 0;
  z-index: 30;

  display: grid;
  place-items: center;

  padding: 15px;
  background: rgba(13, 36, 64, 0.66);
}

.modal {
  width: min(100%, 620px);
  max-height: min(90vh, 850px);

  padding: 24px;

  background: var(--surface);
  color: var(--text);

  border-radius: 17px;
  box-shadow: 0 25px 80px rgba(0, 0, 0, 0.25);

  overflow: auto;
}

.modal-header {
  display: flex;
  align-items: center;
  justify-content: space-between;

  margin-bottom: 20px;
}

.close-btn {
  display: grid;
  place-items: center;

  width: 32px;
  height: 32px;

  background: var(--surface-alt);
  color: var(--text-secondary);

  border: 0;
  border-radius: 9px;

  font-size: 24px;
}

/* ==========================================
   FORMS
========================================== */

.form-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 15px;
}

.field {
  display: flex;
  flex-direction: column;
  gap: 6px;

  min-width: 0;
}

.field.full {
  grid-column: 1 / -1;
}

.field label {
  color: var(--text-secondary);
  font-size: 12px;
  font-weight: 750;
}

.field input,
.field select,
.field textarea {
  width: 100%;
  min-width: 0;
  padding: 11px;

  background: var(--input-bg);
  color: var(--text);

  border: 1px solid var(--border-strong);
  border-radius: 9px;
}

.field input:focus,
.field select:focus,
.field textarea:focus {
  outline: 2px solid #70bbca;
  outline-offset: 1px;
}

.field input::placeholder,
.field textarea::placeholder {
  color: var(--text-muted);
}

.field .hint {
  color: var(--text-muted);
  font-size: 11px;
  line-height: 1.4;
}

.modal-actions {
  display: flex;
  justify-content: flex-end;
  gap: 9px;
  flex-wrap: wrap;

  margin-top: 22px;
}

/* ==========================================
   MULTIPLE SAVERS
========================================== */

.people-editor {
  display: flex;
  flex-direction: column;
  gap: 9px;
}

.saver-row {
  display: grid;
  grid-template-columns:
    minmax(0, 1fr)
    minmax(0, 1fr)
    auto;

  align-items: end;
  gap: 9px;

  padding: 10px;

  background: var(--surface-alt);
  border: 1px solid var(--border);
  border-radius: 10px;
}

.saver-remove {
  height: 42px;
  font-size: 19px;
}

/* ==========================================
   LOCATION AUTOCOMPLETE
========================================== */

.location-wrap {
  position: relative;
}

.location-suggestions {
  position: absolute;
  top: 70px;
  left: 0;
  right: 0;
  z-index: 12;

  max-height: 220px;

  background: var(--surface);
  border: 1px solid var(--border-strong);
  border-radius: 10px;

  box-shadow: 0 12px 28px rgba(21, 57, 87, 0.18);
  overflow-y: auto;
}

.location-option {
  display: block;

  width: 100%;
  padding: 11px 13px;

  background: var(--surface);
  color: var(--text);

  border: 0;
  border-bottom: 1px solid var(--border);

  text-align: left;
  cursor: pointer;
}

.location-option:hover,
.location-option:focus {
  background: var(--surface-hover);
}

.location-option:last-child {
  border-bottom: 0;
}

/* ==========================================
   INFORMATION & MESSAGES
========================================== */

.subtle {
  color: var(--text-muted);
  font-size: 12px;
}

.no-data {
  padding: 16px 0;

  color: var(--text-muted);
  font-size: 13px;
}

.info-banner {
  margin: 15px 0;
  padding: 13px 15px;

  background: var(--surface-alt);
  color: var(--text-secondary);

  border-radius: 10px;

  font-size: 12px;
  line-height: 1.5;
}

.rate-info {
  margin: 9px 0;
  padding: 10px 13px;

  background: var(--surface-alt);
  color: var(--text-secondary);

  border-radius: 8px;
  font-size: 12px;
}

.warning {
  margin-top: 9px;
  padding: 10px 13px;

  background: #fff5e3;
  color: #946625;

  border-radius: 9px;
  font-size: 12px;
}

.highlight {
  background: var(--surface-hover);
}

.status-select {
  padding: 8px 11px;

  background: var(--input-bg);
  color: var(--text);

  border: 1px solid var(--border-strong);
  border-radius: 9px;
}

/* ---------- TABS ---------- */

.tabs {
  display: flex;
  gap: 8px;
  flex-wrap: wrap;

  margin: 8px 0 15px;
}

.tabs button {
  padding: 8px 13px;

  background: var(--surface);
  color: var(--text-secondary);

  border: 1px solid var(--border);
  border-radius: 9px;

  font-weight: 700;
}

.tabs button.active {
  background: var(--primary);
  color: #ffffff;
  border-color: var(--primary);
}

/* ---------- TOAST ---------- */

.toast {
  position: fixed;
  right: 26px;
  bottom: 25px;
  z-index: 60;

  padding: 13px 20px;

  background: #173d53;
  color: #ffffff;

  border-radius: 10px;
  box-shadow: 0 10px 32px rgba(23, 61, 83, 0.25);

  font-size: 13px;
}

/* ---------- FOOTER ---------- */

.footer {
  padding: 30px 0 0;

  color: var(--text-muted);
  font-size: 11px;
}

/* ==========================================
   RESPONSIVE - TABLET
========================================== */

@media (max-width: 950px) {
  .sidebar {
    width: 190px;
    flex-basis: 190px;
  }

  .stats {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }

  .two-col {
    grid-template-columns: 1fr;
  }

  .topbar {
    flex-wrap: wrap;
  }

  .topbar-actions {
    flex-wrap: wrap;
  }
}

/* ==========================================
   RESPONSIVE - MOBILE
========================================== */

@media (max-width: 650px) {
  .app-shell {
    display: block;
  }

  .sidebar {
    display: flex;
    flex-direction: row;
    align-items: center;
    gap: 8px;
    flex-wrap: wrap;

    width: 100%;
    min-height: auto;
    padding: 12px 15px;
  }

  .brand {
    margin: 0 auto 0 0;
    font-size: 18px;
  }

  .brand-icon {
    width: 29px;
    height: 29px;
  }

  .side-label,
  .sidebar-bottom {
    display: none;
  }

  .sidebar .nav-link {
    width: auto;
    padding: 9px;
    font-size: 12px;
  }

  .sidebar .nav-link span {
    display: none;
  }

  .main {
    padding: 23px 15px;
  }

  .topbar {
    align-items: flex-start;
    flex-wrap: wrap;
  }

  .topbar h1 {
    font-size: 26px;
  }

  .topbar-actions {
    display: flex;
    justify-content: flex-end;
    gap: 8px;
    flex-wrap: wrap;

    width: 100%;
  }

  .topbar-actions .btn,
  .topbar-actions .theme-toggle {
    min-height: 40px;
    padding: 9px 12px;
    font-size: 12px;
  }

  .stats {
    gap: 9px;
  }

  .stat {
    padding: 15px;
  }

  .stat-value {
    font-size: 19px;
  }

  .trip-grid {
    grid-template-columns: 1fr;
  }

  .form-grid {
    grid-template-columns: 1fr;
  }

  .modal {
    padding: 20px;
  }

  .detail-top {
    align-items: flex-start;
  }

  .saver-row {
    grid-template-columns: 1fr 1fr auto;
    gap: 5px;
  }

  .saver-row .field label {
    font-size: 10px;
  }
}

/* ==========================================
   TRAVELVAULT AUTHENTICATION
========================================== */

body:not(.authenticated) .app-shell {
  display: none !important;
}

.auth-screen {
  display: flex;
  justify-content: center;
  align-items: center;

  min-height: 100vh;
  padding: 24px;

  background: #f4f7fb;
}

.auth-screen.hidden {
  display: none;
}

.auth-card {
  width: 100%;
  max-width: 420px;
  padding: 36px;

  background: #ffffff;
  color: #182b46;

  border: 1px solid #e3eaf2;
  border-radius: 18px;

  box-shadow: 0 12px 40px rgba(29, 58, 91, 0.08);

  text-align: center;
}

.auth-logo {
  display: grid;
  place-items: center;

  width: 56px;
  height: 56px;
  margin: 0 auto 18px;

  background: #1c8ca1;
  color: #ffffff;

  border-radius: 14px;
  font-size: 29px;
}

.auth-card h1 {
  margin-bottom: 6px;
}

.auth-card p {
  margin-bottom: 24px;
  font-size: 14px;
}

.auth-card .field {
  margin-bottom: 16px;
  text-align: left;
}

.auth-card .field input {
  background: #ffffff;
  color: #182b46;
}

.auth-submit {
  width: 100%;
  margin: 8px 0 16px;
  padding: 13px;
}

.auth-message {
  min-height: 20px;
  margin-top: 16px;
  font-size: 13px;
  overflow-wrap: anywhere;
}

.auth-message.error {
  color: #c7534a;
}

.auth-message.success {
  color: #118a76;
}

body.dark-mode .auth-screen {
  background: #152238;
}

body.dark-mode .auth-card {
  background: #1e3049;
  color: #e5edf8;
  border-color: #34465e;
}

body.dark-mode .auth-card p,
body.dark-mode .auth-card h1 {
  color: #e5edf8;
}

body.dark-mode .auth-card .field label {
  color: #b4c4d8;
}

body.dark-mode .auth-card .field input {
  background: #101d32;
  color: #ffffff;
  border-color: #34465e;
}

body.dark-mode .auth-message.error {
  color: #ff8e87;
}

body.dark-mode .auth-message.success {
  color: #55d7b1;
}

/* ==========================================
   MODAL TEXT SELECTION
========================================== */

.modal {
  user-select: text;
  -webkit-user-select: text;
}

.modal input,
.modal textarea {
  user-select: text;
  -webkit-user-select: text;
}

/* ==========================================
   HEADER BUTTON LAYOUT
========================================== */

.topbar-actions {
  display: flex;
  flex-direction: column;
  align-items: stretch;
  gap: 10px;
  flex-shrink: 0;
}

.topbar-actions-row {
  display: flex;
  align-items: center;
  gap: 10px;
}

.topbar-actions-row > button {
  flex: 1;
  min-height: 42px;
}

.topbar-actions .new-trip-btn {
  width: 100%;
  min-height: 42px;
}

/* Keep HTML hidden buttons hidden */
[hidden] {
  display: none !important;
}

/* ==========================================
   INITIAL LOADING SCREEN
========================================== */

.app-loading-screen {
  position: fixed;
  inset: 0;
  z-index: 100;

  display: flex;
  justify-content: center;
  align-items: center;

  background: var(--bg);
  color: var(--text);
}

.loading-content {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 14px;

  padding: 32px;
  text-align: center;
}

.loading-logo {
  display: grid;
  place-items: center;

  width: 64px;
  height: 64px;

  background: #1c8ca1;
  color: #ffffff;

  border-radius: 16px;
  font-size: 32px;
}

.loading-content h2 {
  font-size: 24px;
}

.loading-content p {
  color: var(--text-secondary);
  font-size: 13px;
}

.loading-spinner {
  width: 30px;
  height: 30px;

  border: 3px solid var(--border);
  border-top-color: var(--primary);
  border-radius: 50%;

  animation: travelvault-spin 0.8s linear infinite;
}

@keyframes travelvault-spin {
  to {
    transform: rotate(360deg);
  }
}

/* Hide both app and login until auth is checked */
body.auth-pending .app-shell,
body.auth-pending .auth-screen {
  display: none !important;
}

body:not(.auth-pending) .app-loading-screen {
  display: none;
}

/* ==========================================
   SIDEBAR BACKUPS
========================================== */

/* Hide Import Backup for now */
.sidebar .import-label {
  display: none;
}

/* Keep Export Backup accessible */
.sidebar .sidebar-button {
  margin-top: 12px;
}

/* ==========================================
   VOYAFUNDRA BRANDING
========================================== */

.brand {
  font-size: 22px;
  letter-spacing: -0.8px;
}

.brand span:last-child {
  color: #69d9ce;
}

.brand-icon,
.auth-logo,
.loading-logo {
  background: linear-gradient(135deg, #168a9c, #24a9ad);
}

.brand-icon {
  box-shadow: 0 4px 12px rgba(22, 138, 156, 0.2);
}

.auth-card h1,
.loading-content h2 {
  font-weight: 800;
  letter-spacing: -0.8px;
}

@media (max-width: 650px) {
  .brand {
    font-size: 18px;
  }
}

/* ==========================================
   MOBILE HEADER
========================================== */

@media (max-width: 650px) {
  .topbar-actions {
    width: 100%;
  }

  .topbar-actions-row {
    width: 100%;
  }

  .topbar-actions-row > button {
    min-width: 0;
  }

  .topbar-actions .new-trip-btn {
    width: 100%;
  }
}


/* ==========================================
   VOYAFUNDRA PASSWORD RECOVERY
========================================== */

.auth-card .auth-extra-form {
  margin-top: 16px;
  text-align: left;
}

.auth-card .auth-extra-form h2,
.auth-card .auth-extra-form > p {
  text-align: center;
}

.auth-card .auth-extra-form h2 {
  font-size: 21px;
  margin-bottom: 8px;
}

.auth-card .auth-extra-form > p {
  margin-bottom: 20px;
}

.auth-recovery-link {
  display: block;
  margin: 0 auto 8px;
  min-height: 40px;
}

.auth-card .auth-extra-form button {
  min-height: 44px;
}

.auth-card .auth-extra-form .field input {
  width: 100%;
  font-size: 16px;
}

@media (max-width: 700px) {
  .auth-card .auth-extra-form { margin-top: 14px; }
  .auth-card .auth-extra-form .auth-submit { width: 100%; }
}
````````

### SOURCE: `supabase-conf.js`

Source Git blob: `96c58487f9062e4470f87c02dee1d6f66659b6d5` · 487 original UTF-8 bytes · credential literal redacted.

````````javascript

"use strict";

/* ==========================================
   TRAVELVAULT SUPABASE CONNECTION
========================================== */

const SUPABASE_URL =
  "https://swrhzkbrnszecywaoqrz.supabase.co";

const SUPABASE_PUBLISHABLE_KEY =
  "REDACTED_SUPABASE_PUBLISHABLE_KEY";

// Create the Supabase client
window.supabaseClient = window.supabase.createClient(
  SUPABASE_URL,
  SUPABASE_PUBLISHABLE_KEY
);

console.log("TravelVault: Supabase client initialized.");
````````

### SOURCE: `supabase/migrations/20261109041100_add_voyafundra_v2_expenses_and_plan_items.sql`

Source Git blob: `320c6c2b6fa72a597cb4d4de0b089ed3e5fb796f` · 5902 original UTF-8 bytes.

````````sql
-- Applied to the existing Supabase project as
-- 20261109041100_add_voyafundra_v2_expenses_and_plan_items.
-- Additive only: existing public.trips rows remain untouched.
create or replace function public.voyafundra_set_activity_revision()
returns trigger language plpgsql security invoker set search_path = ''
as $$
begin
  if tg_op = 'INSERT' then
    new.revision := 1;
    new.created_at := clock_timestamp();
    new.updated_at := new.created_at;
  elsif tg_op = 'UPDATE' then
    new.revision := old.revision + 1;
    new.created_at := old.created_at;
    new.updated_at := greatest(clock_timestamp(), old.updated_at + interval '1 microsecond');
    new.user_id := old.user_id;
    new.trip_id := old.trip_id;
    new.id := old.id;
  end if;
  return new;
end;
$$;

create table if not exists public.trip_expenses (
  id text not null,
  user_id uuid not null,
  trip_id text not null,
  expense_date date not null,
  category text not null default 'Other' check (length(category) between 1 and 70),
  description text not null check (length(description) between 1 and 250),
  original_amount numeric(14,2) not null check (original_amount >= 0 and original_amount <= 1000000000),
  currency text not null default 'MVR' check (currency in ('MVR','USD')),
  exchange_rate numeric(14,6) not null default 1 check (exchange_rate > 0 and exchange_rate <= 1000000),
  amount_mvr numeric(14,2) not null check (amount_mvr >= 0 and amount_mvr <= 1000000000),
  entry_type text not null default 'expense' check (entry_type in ('expense','refund')),
  payment_status text not null default 'paid' check (payment_status in ('paid','planned')),
  booking_id text,
  notes text not null default '' check (length(notes) <= 2000),
  revision bigint not null default 1 check (revision >= 1),
  created_at timestamptz not null default now(),
  updated_at timestamptz not null default now(),
  constraint trip_expenses_pkey primary key (user_id,trip_id,id),
  constraint trip_expenses_parent_fkey foreign key (user_id,trip_id)
    references public.trips (user_id,id) on delete cascade,
  constraint trip_expenses_booking_len check
    (booking_id is null or length(booking_id) between 1 and 150)
);

create table if not exists public.trip_plan_items (
  id text not null,
  user_id uuid not null,
  trip_id text not null,
  kind text not null default 'activity'
    check (kind in ('flight','hotel','transport','activity','meal','custom')),
  title text not null check (length(title) between 1 and 250),
  start_date date not null,
  start_time time without time zone,
  end_date date,
  end_time time without time zone,
  time_zone text not null default '' check (length(time_zone) <= 80),
  location text not null default '' check (length(location) <= 250),
  provider text not null default '' check (length(provider) <= 160),
  booking_reference text not null default '' check (length(booking_reference) <= 160),
  booking_status text not null default 'idea' check (booking_status in ('idea','pending','confirmed','cancelled')),
  committed_mvr numeric(14,2) not null default 0 check (committed_mvr >= 0 and committed_mvr <= 1000000000),
  notes text not null default '' check (length(notes) <= 2000),
  revision bigint not null default 1 check (revision >= 1),
  created_at timestamptz not null default now(),
  updated_at timestamptz not null default now(),
  constraint trip_plan_items_pkey primary key (user_id,trip_id,id),
  constraint trip_plan_items_parent_fkey foreign key (user_id,trip_id)
    references public.trips (user_id,id) on delete cascade,
  constraint trip_plan_items_end_after_start
    check (end_date is null or end_date >= start_date)
);

create index if not exists trip_expenses_by_trip_date
  on public.trip_expenses(user_id,trip_id,expense_date desc);
create index if not exists trip_plan_items_by_trip_date
  on public.trip_plan_items(user_id,trip_id,start_date,start_time);

drop trigger if exists voyafundra_expense_revision on public.trip_expenses;
create trigger voyafundra_expense_revision
  before insert or update on public.trip_expenses for each row
  execute function public.voyafundra_set_activity_revision();
drop trigger if exists voyafundra_plan_revision on public.trip_plan_items;
create trigger voyafundra_plan_revision
  before insert or update on public.trip_plan_items for each row
  execute function public.voyafundra_set_activity_revision();

alter table public.trip_expenses enable row level security;
alter table public.trip_plan_items enable row level security;

create policy "Read own expenses" on public.trip_expenses
  for select to authenticated using ((select auth.uid())=user_id);
create policy "Create own expenses" on public.trip_expenses
  for insert to authenticated with check ((select auth.uid())=user_id);
create policy "Update own expenses" on public.trip_expenses
  for update to authenticated using ((select auth.uid())=user_id)
  with check ((select auth.uid())=user_id);
create policy "Delete own expenses" on public.trip_expenses
  for delete to authenticated using ((select auth.uid())=user_id);

create policy "Read own plan items" on public.trip_plan_items
  for select to authenticated using ((select auth.uid())=user_id);
create policy "Create own plan items" on public.trip_plan_items
  for insert to authenticated with check ((select auth.uid())=user_id);
create policy "Update own plan items" on public.trip_plan_items
  for update to authenticated using ((select auth.uid())=user_id)
  with check ((select auth.uid())=user_id);
create policy "Delete own plan items" on public.trip_plan_items
  for delete to authenticated using ((select auth.uid())=user_id);

grant select,insert,update,delete on
  public.trip_expenses,public.trip_plan_items to authenticated;
revoke all on public.trip_expenses,public.trip_plan_items from anon;
revoke execute on function public.voyafundra_set_activity_revision()
  from public,anon,authenticated;
````````

### SOURCE: `tests/cloud-recovery.test.cjs`

Source Git blob: `f84edfaad5024065362f5f7e5144e2834f2af3dd` · 4723 original UTF-8 bytes.

````````javascript
"use strict";
const test = require("node:test");
const assert = require("node:assert/strict");
const fs = require("node:fs");
const path = require("node:path");
const vm = require("node:vm");

const app = fs.readFileSync(path.resolve(__dirname, "../app.js"), "utf8");
const ui = fs.readFileSync(path.resolve(__dirname, "../experience.js"), "utf8");
const start = app.indexOf("async function refreshCloudTripsSafely(");
const end = app.indexOf("\n/**\n * Clear all trip information", start);
assert.ok(start > 0 && end > start, "Recovery functions must exist");
const codeUnderTest = app.slice(start, end);

function createSession(options = {}) {
  const remote = options.remote ?? [{
    id: "trip-a", trip_data: { id: "trip-a", name: "Newer cloud copy" },
    updated_at: "2026-11-01T10:00:00Z"
  }];
  const ctx = vm.createContext({
    window: { voyafundraUX: { setStatus() {} } },
    render() {},
    supabaseClient: {
      from(name) {
        assert.equal(name, "trips");
        const query = {
          select() { return query; },
          eq() { return query; },
          async order() {
            if (options.onRead) options.onRead(ctx);
            if (options.readError) return { data: null, error: Error("Cloud unavailable") };
            return { data: remote, error: null };
          }
        };
        return query;
      }
    }
  });
  vm.runInContext(`
    let trips = [{ id: "trip-a", name: "Unsaved local edit" }];
    let cloudTripVersions = new Map([["trip-a", "2026-10-31T20:00:00Z"]]);
    let cloudTripRevisions = new Map([["trip-a", 1]]);
    let cloudUnsavedTripIds = new Set(["trip-a"]);
    let cloudTripSaveSequence = new Map([["trip-a", 2]]);
    let cloudWriteQueue = Promise.reject(new Error("Previous conflict"));
    cloudWriteQueue.catch(() => {});
    let cloudSaveError = Error("Previous conflict");
    let cloudReady = true;
    let cloudUserId = "user-1";
    let cloudEpoch = 1;
    let cloudWritesPending = 0;
    let cloudWriteGeneration = 7;
    let cloudRecoveryPendingDrafts = [];
    let cloudRecoveryReadError = null;
    let cloudRestoredDrafts = new Map();
    let cloudRecoveryStorageFaults = new Set();
    let selectedTripId = "trip-a";
    let currentView = "detail";
  ` + codeUnderTest, ctx);
  async function run(discardUnsaved = false) {
    ctx.discardUnsavedValue = discardUnsaved;
    return vm.runInContext(
      "refreshCloudTripsSafely('user-1', { discardUnsaved: discardUnsavedValue })",
      ctx
    );
  }
  return { ctx, run };
}

test("regular refresh blocks unconfirmed edits and preserves local trip", async () => {
  const { ctx, run } = createSession();
  await assert.rejects(run(), /resolve unsaved changes/);
  assert.equal(vm.runInContext("trips[0].name", ctx), "Unsaved local edit");
  assert.equal(vm.runInContext("cloudUnsavedTripIds.size", ctx), 1);
});

test("explicit discard refresh loads the cloud version and clears old error", async () => {
  const { ctx, run } = createSession();
  assert.equal(await run(true), true);
  assert.equal(vm.runInContext("trips[0].name", ctx), "Newer cloud copy");
  assert.equal(vm.runInContext("cloudUnsavedTripIds.size", ctx), 0);
  assert.equal(vm.runInContext("cloudSaveError === null", ctx), true);
  assert.equal(vm.runInContext("cloudTripSaveSequence.size", ctx), 0);
  await vm.runInContext("cloudWriteQueue", ctx);
});

test("failed cloud read must not discard unsaved edits or errors", async () => {
  const { ctx, run } = createSession({ readError: true });
  await assert.rejects(run(true), /Could not refresh trips/);
  assert.equal(vm.runInContext("trips[0].name", ctx), "Unsaved local edit");
  assert.equal(vm.runInContext("cloudUnsavedTripIds.size", ctx), 1);
  assert.equal(vm.runInContext("cloudSaveError !== null", ctx), true);
});

test("new write during refresh cancels the discard", async () => {
  const { ctx, run } = createSession({
    onRead(ctx) { vm.runInContext("cloudWriteGeneration += 1", ctx); }
  });
  await assert.rejects(run(true), /changed while refreshing/);
  assert.equal(vm.runInContext("trips[0].name", ctx), "Unsaved local edit");
});

test("recovery UI requires explicit confirmation and offers backup first", () => {
  const html = fs.readFileSync(path.resolve(__dirname, "../index.html"), "utf8");
  for (const id of ["reviewCloudIssueBtn", "cloudRecoveryPanel", "downloadRecoveryBackupBtn",
    "acknowledgeRecoveryDiscard", "discardRecoveryBtn"]) {
    assert.match(html, new RegExp('id="' + id + '"'));
  }
  assert.match(ui, /acknowledgeDiscard\.checked/);
  assert.match(ui, /window\.confirm\(/);
  assert.match(ui, /getCloudRecoverySnapshot/);
  assert.match(ui, /refreshCloudTripsSafely\(currentId, \{ discardUnsaved: true \}\)/);
});
````````

### SOURCE: `tests/cloud-write.test.cjs`

Source Git blob: `b935d1e57113ca982a8b89432e7e580321e134dd` · 7341 original UTF-8 bytes.

````````javascript
"use strict";

// Behavioral tests for the app's guarded per-trip storage function.
// Run it with a tiny in-memory PostgREST-style adapter; no Supabase test
// credentials or production data are required.
const test = require("node:test");
const assert = require("node:assert/strict");
const fs = require("node:fs");
const path = require("node:path");
const vm = require("node:vm");

const source = fs.readFileSync(path.resolve(__dirname, "../app.js"), "utf8");
const start = source.indexOf("function saveTrips(tripId, options = {}) {");
const end = source.indexOf("\n/**\n * Wait for pending cloud saves.", start);
assert.ok(start >= 0 && end > start, "Save function must be present");

function fakeDatabase(initial) {
  const records = new Map(initial.map((row) => [row.id, { ...row }]));
  const calls = [];
  return {
    records, calls,
    from(table) {
      assert.equal(table, "trips");
      let operation, payload;
      const filters = {};
      const query = {
        insert(row) { operation = "insert"; payload = row; return query; },
        update(row) { operation = "update"; payload = row; return query; },
        delete() { operation = "delete"; return query; },
        eq(field, value) { filters[field] = value; return query; },
        async select() {
          calls.push({ operation, filters: { ...filters } });
          if (operation === "insert") {
            if (records.has(payload.id)) return { data: null, error: Error("duplicate") };
            const item = { ...payload, updated_at: "2026-11-01T00:00:00.000Z", revision: 1 };
            records.set(item.id, item);
            return { data: [{ updated_at: item.updated_at, revision: item.revision }], error: null };
          }
          const row = records.get(filters.id);
          const matched = row && Object.entries(filters)
            .every(([key, value]) => row[key] === value);
          if (!matched) return { data: [], error: null };
          if (operation === "update") {
            const next = { ...row, ...payload, revision: row.revision + 1,
              updated_at: new Date(Date.parse(row.updated_at) + 1000).toISOString() };
            records.set(row.id, next);
            return { data: [{ updated_at: next.updated_at, revision: next.revision }], error: null };
          }
          if (operation === "delete") {
            records.delete(row.id);
            return { data: [{ id: row.id }], error: null };
          }
          throw Error("Unexpected database operation");
        },
      };
      return query;
    },
  };
}

function setup({ rows = [], trips = [] } = {}) {
  const db = fakeDatabase(rows);
  const alerts = [];
  const context = vm.createContext({
    db, trips, alerts, supabaseClient: db,
    notify(message) { alerts.push(message); },
    window: { voyafundraUX: { setStatus() {} }, voyafundraDrafts: { record() { return "token"; }, forget() { return true; } } },
    console: { log() {}, error() {} },
  });
  const setupCode = `
    let cloudReady = true;
    let cloudUserId = "test-user";
    let cloudEpoch = 1;
    let cloudTripVersions = new Map(Array.from(db.records.entries(), ([id, row]) => [id, row.updated_at]));
    let cloudTripRevisions = new Map(Array.from(db.records.entries(), ([id, row]) => [id, row.revision]));
    let cloudWriteQueue = Promise.resolve();
    let cloudWritesPending = 0;
    let cloudSaveError = null;
    let cloudUnsavedTripIds = new Set();
    let cloudTripSaveSequence = new Map();
    let cloudWriteGeneration = 0;
    let cloudRecoveryPendingDrafts = [];
    let cloudRecoveryReadError = null;
    let cloudRestoredDrafts = new Map();
    let cloudRecoveryStorageFaults = new Set();
  `;
  vm.runInContext(setupCode + source.slice(start, end), context);
  return { db, alerts, context,
    save(id, options) {
      context.targetId = id;
      context.targetOptions = options || {};
      return vm.runInContext("saveTrips(targetId, targetOptions)", context);
    },
  };
}

const baseTime = "2026-10-01T00:00:00.000Z";
function row(id, name, updated_at = baseTime) {
  return { id, user_id: "test-user", updated_at, revision: updated_at === baseTime ? 1 : 2, trip_data: { id, name } };
}

test("updating one trip does not overwrite or delete another trip", async () => {
  const env = setup({
    rows: [row("a", "original"), row("b", "untouched")],
    trips: [{ id: "a", name: "edited" }, { id: "b", name: "old local" }],
  });
  assert.equal(await env.save("a"), true);
  assert.equal(env.db.records.get("a").trip_data.name, "edited");
  assert.equal(env.db.records.get("b").trip_data.name, "untouched");
  assert.deepEqual(env.db.calls.map((c) => c.operation), ["update"]);
  assert.equal(env.db.calls[0].filters.revision, 1);
});

test("stale edit is rejected instead of overwriting newer cloud data", async () => {
  const env = setup({ rows: [row("a", "PC edit", "2026-11-01T10:00:00.000Z")],
    trips: [{ id: "a", name: "phone edit" }] });
  vm.runInContext(`cloudTripVersions.set("a", "${baseTime}");cloudTripRevisions.set("a", 1)`, env.context);
  await assert.rejects(env.save("a"), /changed on another device/);
  assert.equal(env.db.records.get("a").trip_data.name, "PC edit");
  assert.equal(env.context.alerts.length, 1);
});

test("new trip uses insert and cannot overwrite an existing record", async () => {
  const env = setup({ rows: [row("a", "other")],
    trips: [{ id: "a", name: "other" }, { id: "new", name: "first trip" }] });
  assert.equal(await env.save("new"), true);
  assert.equal(env.db.records.get("a").trip_data.name, "other");
  assert.equal(env.db.records.get("new").trip_data.name, "first trip");
  assert.deepEqual(env.db.calls.map((c) => c.operation), ["insert"]);
});

test("explicit delete targets one row with the version condition", async () => {
  const env = setup({ rows: [row("a", "delete me"), row("b", "keep me")],
    trips: [ { id: "a", name: "delete me" }, { id: "b", name: "keep me" } ] });
  assert.equal(await env.save("a", { deleteTrip: true }), true);
  assert.equal(env.db.records.has("a"), false);
  assert.equal(env.db.records.has("b"), true);
  assert.deepEqual(env.db.calls.map((c) => c.operation), ["delete"]);
  assert.equal(env.db.calls[0].filters.id, "a");
  assert.equal(env.db.calls[0].filters.revision, 1);
});

test("stale delete is rejected and retains the cloud trip", async () => {
  const env = setup({ rows: [row("a", "newer", "2026-11-01T10:00:00.000Z")],
    trips: [{ id: "a", name: "older" }] });
  vm.runInContext(`cloudTripVersions.set("a", "${baseTime}");cloudTripRevisions.set("a", 1)`, env.context);
  await assert.rejects(env.save("a", { deleteTrip: true }), /changed on another device/);
  assert.equal(env.db.records.get("a").trip_data.name, "newer");
});

test("no trip ID means no database write", () => {
  const env = setup({ rows: [row("a", "unchanged")], trips: [] });
  assert.equal(env.save(), false);
  assert.equal(env.db.calls.length, 0);
});

test("no whole-collection upsert or inferred deletion remains", () => {
  const saveCode = source.slice(start, end);
  assert.doesNotMatch(saveCode, /\.upsert\(/);
  assert.doesNotMatch(saveCode, /deletedIds|\.in\("id"/);
  assert.match(saveCode, /\.eq\("revision", previousRevision\)/);
  assert.match(source, /if \(options\.deleteTrip\)/);
  assert.match(source, /pending\.then\(\(confirmed\)/);
});
````````

### SOURCE: `tests/conflict-recovery.test.cjs`

Source Git blob: `a498d6ece434602a314bd7837252f410e0a9e40d` · 9051 original UTF-8 bytes.

````````javascript
"use strict";
const test = require("node:test"), assert = require("node:assert/strict");
const fs = require("node:fs"), path = require("node:path"), vm = require("node:vm");
const root = path.resolve(__dirname, "..");
const source = fs.readFileSync(path.join(root, "conflict-recovery.js"), "utf8");
const html = fs.readFileSync(path.join(root, "index.html"), "utf8");
const ui = fs.readFileSync(path.join(root, "experience.js"), "utf8");

const row = (id, name, timestamp = "2026-11-01T01:00:00.000Z") =>
  ({ id, user_id: "user-1", updated_at: timestamp,
     revision: timestamp === "2026-11-01T01:00:00.000Z" ? 1 : 2,
     trip_data: { id, name, budget: 100, options: [], savings: [] } });

function setup({ remote = [row("a", "PC copy")],
  local = [{ id: "a", name: "Phone edit", budget: 150, options: [], savings: [] }],
  pending = ["a"] } = {}) {
  const records = new Map(remote.map(r => [r.id, JSON.parse(JSON.stringify(r))]));
  const calls = [];
  const client = {
    from(name) {
      assert.equal(name, "trips");
      const filter = {};
      let action = "read", payload;
      const query = {
        eq(k,v) { filter[k]=v; return query; },
        update(body) { action="update"; payload=body; return query; },
        insert(body) { action="insert"; payload=body; return query; },
        select() {
          if (action === "insert") {
            calls.push({ action, id:payload.id });
            if (records.has(payload.id)) {
              return Promise.resolve({ data:null, error:Error("duplicate trip") });
            }
            const inserted={ ...JSON.parse(JSON.stringify(payload)),
              updated_at:"2026-11-08T00:00:00.000Z", revision:1 };
            records.set(payload.id,inserted);
            return Promise.resolve({ data:[{updated_at:inserted.updated_at,revision:inserted.revision}],error:null });
          }
          if (action !== "update") return query;
          calls.push({ action, ...filter });
          const stored = records.get(filter.id);
          if (!stored || Object.entries(filter).some(([k,v]) => stored[k]!==v)) {
            return Promise.resolve({ data:[], error:null });
          }
          const changed = { ...stored, ...JSON.parse(JSON.stringify(payload)),
            revision:stored.revision + 1,
            updated_at:new Date(Date.parse(stored.updated_at)+1000).toISOString() };
          records.set(stored.id, changed);
          return Promise.resolve({ data:[{updated_at:changed.updated_at,revision:changed.revision}],error:null });
        },
        async maybeSingle() {
          calls.push({ action:"read",...filter });
          const stored=records.get(filter.id);
          return { data:stored && stored.user_id===filter.user_id
            ? JSON.parse(JSON.stringify(stored)) : null, error:null };
        },
      };
      return query;
    }
  };
  const ctx=vm.createContext({
    window:{voyafundraUX:{setStatus() {}},voyafundraDrafts:{forget() { return true; }, readEntry() { return { token: "review-token" }; }}},
    navigator:{onLine:true},supabaseClient:client,
    initialLocal:local, initialPending:pending, Date, render() {}
  });
  const globals=[
    'let trips=JSON.parse(JSON.stringify(initialLocal));',
    'let cloudReady=true, cloudUserId="user-1", cloudEpoch=1;',
    'let cloudTripVersions=new Map([["a","2026-10-01T01:00:00.000Z"]]);',
    'let cloudTripRevisions=new Map([["a",1]]);',
    'let cloudUnsavedTripIds=new Set(initialPending);',
    'let cloudTripSaveSequence=new Map([["a",1]]);',
    'let cloudWriteGeneration=5, cloudWritesPending=0;',
    'let cloudSaveError=Error("conflict");',
    'let cloudRestoredDrafts=new Map();let cloudRecoveryStorageFaults=new Set();',
    'let cloudWriteQueue=Promise.reject(Error("conflict")); cloudWriteQueue.catch(()=>{});',
    'let selectedTripId="a";'
  ].join("\n");
  vm.runInContext(globals+"\n"+source,ctx);
  return {ctx, api:ctx.window.voyafundraConflicts, records, calls};
}

test("comparison is read-only and preserves both versions",async()=>{
  const x=setup(), prev=JSON.stringify(x.records.get("a"));
  const v=await x.api.review("a");
  assert.equal(v.remote.name,"PC copy");
  assert.equal(v.local.name,"Phone edit");
  assert.equal(JSON.stringify(x.records.get("a")),prev);
  assert.equal(x.calls.filter(c=>c.action==="update").length,0);
});

test("accepting cloud resolves only selected trip",async()=>{
  const x=setup({remote:[row("a","PC copy"),row("b","Other cloud")],
    local:[{id:"a",name:"Phone edit"},{id:"b",name:"Pending other"}],pending:["a","b"]});
  const v=await x.api.review("a");
  assert.equal(await x.api.useCloud(v),true);
  assert.equal(vm.runInContext('trips.find(t=>t.id==="a").name',x.ctx),"PC copy");
  assert.equal(vm.runInContext('trips.find(t=>t.id==="b").name',x.ctx),"Pending other");
  assert.equal(vm.runInContext('cloudUnsavedTripIds.has("b")',x.ctx),true);
  assert.equal(x.calls.filter(c=>c.action==="update").length,0);
});

test("user-approved local version uses atomic server revision condition",async()=>{
  const x=setup({remote:[row("a","PC copy"),row("b","Other cloud")]});
  const v=await x.api.review("a");
  assert.equal(await x.api.useLocal(v),true);
  assert.equal(x.records.get("a").trip_data.name,"Phone edit");
  assert.equal(x.records.get("b").trip_data.name,"Other cloud");
  const writes=x.calls.filter(c=>c.action==="update");
  assert.equal(writes.length,1);
  assert.equal(writes[0].revision,v.revision);
  assert.equal(vm.runInContext('cloudUnsavedTripIds.size',x.ctx),0);
});

test("newer cloud changes reject stale local overwrite",async()=>{
  const x=setup(), v=await x.api.review("a");
  x.records.set("a",row("a","More recent", "2026-11-01T02:00:00.000Z"));
  await assert.rejects(x.api.useLocal(v),/Cloud changed again/);
  assert.equal(x.records.get("a").trip_data.name,"More recent");
  assert.equal(vm.runInContext('trips[0].name',x.ctx),"Phone edit");
  assert.equal(vm.runInContext('cloudUnsavedTripIds.has("a")',x.ctx),true);
});

test("newer cloud changes reject stale cloud acceptance",async()=>{
  const x=setup(), v=await x.api.review("a");
  x.records.set("a",row("a","More recent", "2026-11-01T02:00:00.000Z"));
  await assert.rejects(x.api.useCloud(v),/Cloud version changed again/);
  assert.equal(vm.runInContext('trips[0].name',x.ctx),"Phone edit");
});

test("new local edit and account switch invalidate an old comparison",async()=>{
  const x=setup(), v=await x.api.review("a");
  vm.runInContext('trips[0].budget=180',x.ctx);
  await assert.rejects(x.api.useCloud(v),/Local trip changed/);
  vm.runInContext('cloudUserId="other-user"',x.ctx);
  await assert.rejects(x.api.useLocal(v),/The trip or account changed|no longer has an unresolved save/);
});

test("deleted cloud trip cannot be silently recreated by overwrite",async()=>{
  const x=setup({remote:[]}), v=await x.api.review("a");
  assert.equal(v.remote,null);
  await assert.rejects(x.api.useLocal(v),/deleted or is missing/);
  assert.equal(x.records.size,0);
});


test("explicit restoration may insert a truly new trip without an upsert",async()=>{
  const x=setup({remote:[]});
  vm.runInContext('cloudRestoredDrafts.set("a",{baseVersion:null});cloudTripVersions.delete("a");',x.ctx);
  const review=await x.api.review("a");
  assert.equal(review.remote,null);
  assert.equal(await x.api.useLocal(review),true);
  assert.equal(x.records.get("a").trip_data.name,"Phone edit");
  assert.equal(x.calls.filter(c=>c.action==="insert").length,1);
  assert.equal(vm.runInContext('cloudUnsavedTripIds.size',x.ctx),0);
});

test("an interrupted new trip cannot overwrite a concurrent insert",async()=>{
  const x=setup({remote:[]});
  vm.runInContext('cloudRestoredDrafts.set("a",{baseVersion:null});cloudTripVersions.delete("a");',x.ctx);
  const review=await x.api.review("a");
  x.records.set("a",row("a","Other device created trip"));
  await assert.rejects(x.api.useLocal(review),/duplicate trip/);
  assert.equal(x.records.get("a").trip_data.name,"Other device created trip");
  assert.equal(vm.runInContext('cloudUnsavedTripIds.has("a")',x.ctx),true);
});

test("accepting cloud version passes its original journal token for safe cleanup",async()=>{
  const x=setup();
  const tokens=[];
  x.ctx.window.voyafundraDrafts.forget=(_,__,token)=>{
    tokens.push(token);
    return true;
  };
  const v=await x.api.review("a");
  await x.api.useCloud(v);
  assert.deepEqual(tokens,["review-token"]);
});

test("review UI presents user-confirmed choices, never automatic merge",()=>{
  for(const id of ["cloudConflictTripSelect","compareCloudTripBtn",
    "cloudConflictComparison","acceptCloudTripBtn","acceptLocalTripBtn",
    "acknowledgeConflictChoice"]) assert.match(html,new RegExp('id="'+id+'"'));
  assert.match(ui,/acknowledgeConflict\.checked/);
  assert.match(ui,/window\.confirm\(warning\)/);
  assert.match(ui,/voyafundraConflicts\.review/);
  assert.match(ui,/voyafundraConflicts\.useCloud/);
  assert.match(ui,/voyafundraConflicts\.useLocal/);
  assert.match(html,/src="conflict-recovery\.js"/);
});
````````

### SOURCE: `tests/recovery-drafts.test.cjs`

Source Git blob: `4886d1fe85440a9873c4e633322e8157dfb76bee` · 9636 original UTF-8 bytes.

````````javascript
"use strict";
const test = require("node:test");
const assert = require("node:assert/strict");
const fs = require("node:fs");
const path = require("node:path");
const vm = require("node:vm");
const { TextEncoder } = require("node:util");
const root = path.resolve(__dirname, "..");
const draftsCode = fs.readFileSync(path.join(root, "recovery-drafts.js"), "utf8");
const app = fs.readFileSync(path.join(root, "app.js"), "utf8");
const auth = fs.readFileSync(path.join(root, "auth.js"), "utf8");

function storage() {
  const data = new Map();
  return {
    get length() { return data.size; },
    key(index) { return [...data.keys()][index] ?? null; },
    getItem(key) { return data.has(key) ? data.get(key) : null; },
    setItem(key, value) { data.set(key, String(value)); },
    removeItem(key) { data.delete(key); },
    data,
  };
}
function makeJournal(store = storage()) {
  const ctx = vm.createContext({
    window: {}, localStorage: store, TextEncoder,
    Date, Math,
  });
  vm.runInContext(draftsCode, ctx);
  return { draft: ctx.window.voyafundraDrafts, store };
}
const trip = (id, name) => ({ id, name, budget: 1500, savings: [],
  options: [] });

test("emergency journal saves private per-account snapshots and requires explicit cleanup", () => {
  const { draft, store } = makeJournal();
  const token = draft.record("user-1", "trip-a", "save", trip("trip-a", "Japan"), null);
  assert.ok(token);
  assert.equal(draft.list("user-1").length, 1);
  assert.equal(draft.list("user-2").length, 0);
  assert.equal(draft.list("user-1")[0].trip.name, "Japan");
  assert.equal(draft.covers("user-1", ["trip-a"]), true);
  assert.equal(draft.covers("user-2", ["trip-a"]), false);
  assert.equal(store.data.size, 1);
  assert.equal(draft.forget("user-1", "trip-a", token), true);
  assert.equal(draft.list("user-1").length, 0);
});

test("an earlier queued save cannot erase a newer journal revision", () => {
  const { draft } = makeJournal();
  const a = draft.record("user-1", "trip-a", "save", trip("trip-a", "Before"), "v1");
  const b = draft.record("user-1", "trip-a", "save", trip("trip-a", "After"), "v2");
  assert.notEqual(a, b);
  assert.equal(draft.forget("user-1", "trip-a", a), false);
  assert.equal(draft.list("user-1")[0].trip.name, "After");
  assert.equal(draft.list("user-1")[0].baseVersion, "v1");
  assert.equal(draft.forget("user-1", "trip-a", b), true);
});

test("failed storage writes cannot be described as saved recovery copies", () => {
  const store = storage();
  store.setItem = () => { throw Error("Storage denied"); };
  const { draft } = makeJournal(store);
  assert.throws(() =>
    draft.record("user-1", "trip-a", "save", trip("trip-a", "Test"), null),
    /Storage denied/);
  assert.equal(draft.covers("user-1", ["trip-a"]), false);
});

test("oversized recovery draft is rejected without erasing existing drafts", () => {
  const { draft } = makeJournal();
  draft.record("user-1", "trip-a", "save", trip("trip-a", "Original"), null);
  assert.throws(() => draft.record("user-1", "trip-a", "save",
    { id: "trip-a", name: "X".repeat(450000) }, null), /size limit/);
  assert.equal(draft.list("user-1")[0].trip.name, "Original");
});

test("damaged drafts are not silently deleted or overwritten", () => {
  const store = storage();
  const { draft } = makeJournal(store);
  store.setItem("voyafundra.recovery.v1.user-1.trip-a", "{broken");
  assert.throws(() => draft.list("user-1"), /damaged/);
  assert.equal(store.length, 1);
  assert.throws(() => draft.record("user-1", "trip-a", "save",
    trip("trip-a", "New"), null), /damaged/);
  assert.equal(store.length, 1);
});

test("restoration overlays local memory only on explicit user action", () => {
  const start = app.indexOf("function restoreSavedDraftsForReview()");
  const end = app.indexOf("\n/**\n * Clear all trip information", start);
  assert.ok(start >= 0 && end > start, "restore helper should exist");
  const { draft } = makeJournal();
  draft.record("user-1", "trip-a", "save", trip("trip-a", "Local recovery"), "old");
  const ctx = vm.createContext({
    window: { voyafundraDrafts: draft, voyafundraUX: { setStatus() {} } },
    render() {}, notify() {},
  });
  const init = [
    'let cloudReady=true, cloudUserId="user-1", cloudWritesPending=0;',
    'let cloudRecoveryReadError=null, cloudSaveError=null;',
    'let cloudRecoveryPendingDrafts=[{tripId:"trip-a"}];',
    'let cloudRestoredDrafts=new Map(), cloudRecoveryStorageFaults=new Set();',
    'let cloudUnsavedTripIds=new Set(), cloudTripSaveSequence=new Map();',
    'let cloudTripVersions=new Map([["trip-a","newer"]]);',
    'let trips=[{id:"trip-a",name:"Cloud version"}];'
  ].join("\n");
  vm.runInContext(init + "\n" + app.slice(start, end), ctx);
  assert.equal(vm.runInContext('trips[0].name', ctx), "Cloud version");
  assert.equal(vm.runInContext('restoreSavedDraftsForReview()', ctx), 1);
  assert.equal(vm.runInContext('trips[0].name', ctx), "Local recovery");
  assert.equal(vm.runInContext('cloudTripVersions.get("trip-a")', ctx), "old");
  assert.equal(vm.runInContext('cloudUnsavedTripIds.has("trip-a")', ctx), true);
  assert.equal(draft.list("user-1").length, 1);
});

test("manual logout blocks a failed cloud edit even when queue is settled", async () => {
  const start = auth.indexOf("async function logoutUser(isAutomatic = false)");
  const end = auth.indexOf('\nlogoutBtn.addEventListener(', start);
  assert.ok(start >= 0 && end > start);
  let signOutCount = 0, alerts = [];
  const ctx = vm.createContext({
    supabaseClient: { auth: { async signOut() { signOutCount++; return { error: null }; } } },
    document: { getElementById() {
      return { classList: { contains() { return true; } } };
    }},
    window: {
      alert(msg) { alerts.push(msg); },
      voyafundraUX: { showRecovery() {}, showDrafts() {}, setStatus() {} },
      voyafundraDrafts: { covers() { return true; } }
    },
    logoutBtn: { disabled: false }, console: { warn() {}, error() {}, log() {} },
    stopIdleTimer() {}, scheduleIdleCheck() {}, clearLastActivity() {},
    showAuthMessage() {}, waitForCloudSaves: async () => {},
    setTimeout() { return 1; }
  });
  const init = [
    'let logoutInProgress=false, activeUserId="user-1", idleTimer=null;',
    'let cloudSaveError=Error("Not saved");',
    'let cloudUnsavedTripIds=new Set(["trip-a"]);',
    'let cloudRecoveryPendingDrafts=[], cloudRecoveryReadError=null; let cloudWritesPending=0;',
    'let cloudRecoveryStorageFaults=new Set();'
  ].join("\n");
  vm.runInContext(init + "\n" + auth.slice(start, end), ctx);
  await vm.runInContext("logoutUser(false)", ctx);
  assert.equal(signOutCount, 0);
  assert.ok(alerts.some(msg => /not been confirmed/.test(msg)));
  await vm.runInContext("logoutUser(true)", ctx);
  assert.equal(signOutCount, 1, "verified recoverable drafts allow secure idle logout");
});

test("unprotected failed edits delay automatic logout", async () => {
  const begin = auth.indexOf("async function logoutUser(isAutomatic = false)");
  const end = auth.indexOf("\nlogoutBtn.addEventListener(", begin);
  let signOutCount = 0, retries = 0;
  const ctx=vm.createContext({
    supabaseClient:{auth:{async signOut(){signOutCount++;return{error:null};}}},
    window:{alert(){},voyafundraUX:{setStatus(){},showRecovery(){},showDrafts(){}},
      voyafundraDrafts:{covers(){return false;}}},
    document:{getElementById(){return{classList:{contains(){return true;}}};}},
    console:{warn(){},error(){},log(){}}, logoutBtn:{disabled:false},
    stopIdleTimer(){},waitForCloudSaves:async()=>{},clearLastActivity(){},
    scheduleIdleCheck(){},showAuthMessage(){},checkIdleTimeout(){},
    setTimeout(){retries++;return 42;}
  });
  vm.runInContext([
    'let logoutInProgress=false, activeUserId="user-1", idleTimer=null;',
    'let cloudSaveError=Error("Failed");let cloudUnsavedTripIds=new Set(["trip-a"]);',
    'let cloudRecoveryPendingDrafts=[],cloudRecoveryReadError=null;let cloudWritesPending=0;',
    'let cloudRecoveryStorageFaults=new Set();'
  ].join("\n")+"\n"+auth.slice(begin,end),ctx);
  await vm.runInContext("logoutUser(true)",ctx);
  assert.equal(signOutCount,0);
  assert.equal(retries,1);
});

test("logout never interrupts a full-account restore in progress", async()=>{
  const start=auth.indexOf("async function logoutUser(isAutomatic = false)");
  const end=auth.indexOf("\nlogoutBtn.addEventListener(",start);
  let signOutCount=0,retries=0;
  const ctx=vm.createContext({
    window:{
      alert(){},
      voyafundraBackup:{isBusy(){return true;}},
      voyafundraUX:{setStatus(){},showRecovery(){},showDrafts(){}},
      voyafundraDrafts:{covers(){return true;}}
    },
    document:{getElementById(){return {classList:{contains(){return true;}}};}},
    supabaseClient:{auth:{async signOut(){signOutCount++;return{error:null};}}},
    logoutBtn:{disabled:false},console:{warn(){},error(){},log(){}},
    stopIdleTimer(){},waitForCloudSaves:async()=>{},scheduleIdleCheck(){},
    showAuthMessage(){},clearLastActivity(){},checkIdleTimeout(){},
    setTimeout(){retries++;return 1;}
  });
  vm.runInContext([
    'let logoutInProgress=false,activeUserId="user-1",idleTimer=null;',
    'let cloudSaveError=null,cloudWritesPending=1;',
    'let cloudUnsavedTripIds=new Set(),cloudRecoveryPendingDrafts=[];',
    'let cloudRecoveryReadError=null,cloudRecoveryStorageFaults=new Set();'
  ].join("\n")+"\n"+auth.slice(start,end),ctx);
  await vm.runInContext("logoutUser(false)",ctx);
  assert.equal(signOutCount,0);
  await vm.runInContext("logoutUser(true)",ctx);
  assert.equal(signOutCount,0);
  assert.equal(retries,1);
});
````````

### SOURCE: `tests/smoke.test.cjs`

Source Git blob: `090b7d3d54f9d793423c0f13068ce32128ad1eea` · 3970 original UTF-8 bytes.

````````javascript
"use strict";
const test = require("node:test");
const assert = require("node:assert/strict");
const fs = require("node:fs");
const path = require("node:path");

const root = path.resolve(__dirname, "..");
const read = (name) => fs.readFileSync(path.join(root, name), "utf8");

test("Voyafundra retains login and trip controls", () => {
  const html = read("index.html");
  for (const id of ["authScreen", "authForm", "allTripsNav",
    "historyNav", "newTripBtn", "appContent", "modalLayer"]) {
    assert.match(html, new RegExp('id="' + id + '"'));
  }
});

test("iPhone navigation and cloud controls exist", () => {
  const html = read("index.html");
  for (const id of ["mobileNav", "refreshTripsBtn", "cloudStatusText",
    "connectionBanner"]) {
    assert.match(html, new RegExp('id="' + id + '"'));
  }
  assert.match(html, /viewport-fit=cover/);
  assert.match(html, /manifest\.webmanifest/);
});

test("all local script and stylesheet references exist", () => {
  const html = read("index.html");
  for (const match of html.matchAll(/<(?:script|link)\b[^>]*\b(?:src|href)="([^"]+)"[^>]*>/g)) {
    const url = match[1];
    if (/^(https?:|\/\/|#)/.test(url)) continue;
    assert.ok(fs.existsSync(path.join(root, url)), "Missing resource: " + url);
  }
});

test("manifest is valid and preserves standalone install mode", () => {
  const manifest = JSON.parse(read("manifest.webmanifest"));
  assert.equal(manifest.display, "standalone");
  assert.ok(Array.isArray(manifest.icons) && manifest.icons.length > 0);
  for (const icon of manifest.icons) {
    assert.ok(fs.existsSync(path.join(root, icon.src)), "Missing icon: " + icon.src);
  }
});

test("public Supabase config never contains a service-role or secret key", () => {
  assert.doesNotMatch(read("supabase-conf.js"), /sb_secret_|service_role|SUPABASE_SERVICE_ROLE_KEY/i);
});

test("cloud refresh refuses to discard failed saves", () => {
  const code = read("experience.js");
  assert.match(code, /cloudSaveError/);
  assert.match(code, /cloudWritesPending/);
  assert.match(code, /refreshCloudTripsSafely/);
  const app = read("app.js");
  assert.match(app, /async function refreshCloudTripsSafely/);
  assert.match(app, /if \(error\) throw new Error/);
});

test("update prompt checks deployed code and guards pending trip saves", () => {
  const html = read("index.html");
  for (const id of ["versionUpdateNotice", "applyVersionUpdate", "deferVersionUpdate"]) {
    assert.match(html, new RegExp('id="' + id + '"'));
  }
  const code = read("pwa-updates.js");
  assert.match(code, /cache: "no-store"/);
  assert.match(code, /cloudSaveError/);
  assert.match(code, /cloudWritesPending/);
  assert.match(code, /waitForCloudSaves/);
  assert.match(code, /modalLayer/);
  assert.match(code, /window\.location\.reload/);
  assert.doesNotMatch(code, /skipWaiting|caches\.open|supabase\.co/);
});

test("theme follows device by default and can be manually overridden", () => {
  const app = read("app.js");
  const html = read("index.html");
  assert.match(app, /prefers-color-scheme: dark/);
  assert.match(app, /travelvault-theme-mode-v2/);
  assert.match(app, /mode === "system" \? deviceTheme\.matches/);
  assert.match(app, /deviceTheme\.addEventListener\("change"/);
  assert.match(app, /mode === "light" \? "dark" : "system"/);
  assert.match(html, /prefers-color-scheme: dark/);
});

test("mobile account actions and two-tab navigation retain original controls", () => {
  const html = read("index.html");
  const mobile = read("mobile.js");
  const css = read("mobile.css");
  assert.match(html, /id="appSidebar"/);
  assert.match(html, /id="accountActions"/);
  assert.match(html, /id="newTripBtn"/);
  assert.doesNotMatch(html, /data-mobile-action="new"/);
  assert.match(mobile, /sidebar\.appendChild\(actions\)/);
  assert.match(mobile, /originalParent\.insertBefore\(actions/);
  assert.match(css, /repeat\(2, minmax\(0, 1fr\)\)/);
  assert.match(css, /#appSidebar #accountActions/);
});
````````

### SOURCE: `tests/trip-backup.test.cjs`

Source Git blob: `f4b7ccbafd33538ec2374fc7da2435111a10a30f` · 9706 original UTF-8 bytes.

````````javascript
"use strict";
const test = require("node:test");
const assert = require("node:assert/strict");
const fs = require("node:fs");
const path = require("node:path");
const vm = require("node:vm");
const root = path.resolve(__dirname, "..");
const js = fs.readFileSync(path.join(root, "trip-backup.js"), "utf8");
const core = fs.readFileSync(path.join(root, "trip-v2-core.js"), "utf8");
const html = fs.readFileSync(path.join(root, "index.html"), "utf8");
const app = fs.readFileSync(path.join(root, "app.js"), "utf8");
const ids = [
  "tripBackupPanel", "exportTripsBtn", "importTripsFile",
  "restoreTripsBtn", "tripBackupPreview", "tripBackupMessage", "approveTripRestore",
];

function setup() {
  const nodes = Object.fromEntries(ids.map((id) => [id, {
    id, disabled: false, value: "", checked: false, textContent: "",
    addEventListener() {},
  }]));
  const ctx = vm.createContext({
    document:{getElementById(id){return nodes[id] ?? null;}},
    window:{voyafundraInsights:{
      dateUTC(value) {
        if (!/^\d{4}-\d{2}-\d{2}$/.test(value)) return null;
        const d = new Date(value+"T00:00:00Z");
        return Number.isNaN(d.getTime()) ? null : d;
      },
    }},
    Date, Number, JSON, console,
  });
  vm.runInContext(core + "\n" + js, ctx);
  return { api:ctx.window.voyafundraBackup, nodes, ctx };
}

function trip() {
  return {
    id:"trip-1", name:"Malaysia", destination:"Kuala Lumpur", budget:30000,
    status:"Planning", departure:"2027-01-15", returnDate:"2027-01-20",
    startMonth:"2026-11", monthCount:2, createdAt:"2026-11-01T00:00:00Z",
    people:[{id:"p-1",name:"Saver",monthlyTarget:5000}],
    options:[{id:"o-1",name:"Flight",ticket:5000,dollars:200,rate:15,stay:1500,other:200}],
    savings:[{id:"s-1",month:"Nov 2026",contributions:{
      "p-1":{saved:2000,planned:5000}}}],
    checklist:[{id:"task-1",title:"Book flight",done:true,dueDate:"2026-12-01"}],
    notes:"Flight change possible"
  };
}
const wrap = (list, account="account-1") => JSON.stringify({
  format:"voyafundra-trip-backup-v1",account_id:account,trips:list,
});

test("backup UI controls are present and live before update checker", () => {
  for(const id of ids) assert.match(html,new RegExp('id="'+id+'"'));
  assert.ok(html.indexOf('src="trip-insights.js"') <
    html.indexOf('src="app.js"'));
  assert.ok(html.indexOf('src="trip-features.js"') <
    html.indexOf('src="app.js"'));
  assert.ok(html.indexOf('src="trip-backup.js"') <
    html.indexOf('src="pwa-updates.js"'));
});

test("full backup parsing validates account and retains trip data", () => {
  const api=setup().api;
  const result=api.parseBackup(wrap([trip()]),"account-1");
  assert.equal(result.trips.length,1);
  assert.equal(result.trips[0].savings[0].contributions["p-1"].saved,2000);
  assert.equal(result.trips[0].checklist[0].done,true);
  assert.equal(result.trips[0].options[0].ticket,5000);
  assert.equal(result.trips[0].people[0].monthlyTarget,5000);
  assert.equal(result.trips[0].notes,"Flight change possible");
});

test("another account's file is rejected and never loaded", () => {
  const api=setup().api;
  assert.throws(()=>api.parseBackup(wrap([trip()],"other-account"),"account-1"),
    /not a supported backup/);
});

test("invalid ids, duplicate trips, unreasonable size, and negative inputs rejected", () => {
  const api=setup().api;
  assert.throws(()=>api.parseBackup(wrap([{...trip(),id:"!bad"}]),"account-1"),/Invalid trip/);
  assert.throws(()=>api.parseBackup(wrap([trip(),trip()]),"account-1"),/duplicate/);
  assert.throws(()=>api.parseBackup(wrap([{...trip(),budget:-1}]),"account-1"),/invalid amount/);
  assert.throws(()=>api.parseBackup(wrap([{...trip(),checklist:
    [{id:"t-2",title:"Invalid",done:false,dueDate:"bad"}]}]),"account-1"),/invalid date/);
  assert.throws(()=>api.parseBackup("{}", "account-1"),/not a supported backup/);
});

test("a backup cannot inject extra fields into the restored trip schema", () => {
  const api=setup().api;
  const sanitized=api.validateTrip({...trip(),hidden:"malicious",__proto__:null});
  assert.equal(Object.hasOwn(sanitized,"hidden"),false);
  assert.equal(sanitized.options[0].rate,15);
  assert.equal(sanitized.checklist[0].title,"Book flight");
});

test("restore only inserts missing trip records after explicit acknowledgement", () => {
  assert.match(js,/candidate\.account_id!==userId/);
  assert.match(js,/if \(!candidate \|\| !approval\.checked \|\| restoring\) return/);
  assert.match(js,/window\.confirm\(/);
  assert.match(js,/\.from\("trips"\)\.insert\(\{/);
  assert.match(js,/\.from\(table\)\.insert\(\{/);
  assert.doesNotMatch(js,/\.upsert\(/);
  assert.doesNotMatch(js,/\.update\(\{ trip_data/);
  assert.doesNotMatch(js,/\.delete\(\)/);
  assert.match(js,/cloudTripRevisions\.set/);
  assert.match(app,/window\.voyafundraBackup\?\.isBusy\?\.\(\)/);
});


test("v2 full backup preserves expense, booking and enhanced checklist records",()=>{
  const api=setup().api;
  const newer={...trip(),budgetCategories:{Flights:10000,Food:2000},
    checklist:[{id:"task-1",title:"Passport",done:false,dueDate:"2026-12-01",
      category:"Documents",priority:"High"}]};
  const expense={id:"expense-1",trip_id:"trip-1",expense_date:"2026-11-09",
    category:"Flights",description:"Airfare",original_amount:200,
    currency:"USD",exchange_rate:15,amount_mvr:3000,entry_type:"expense",
    payment_status:"paid",booking_id:"plan-1",notes:""};
  const plan={id:"plan-1",trip_id:"trip-1",kind:"flight",title:"Morning flight",
    start_date:"2027-01-15",start_time:"09:00",end_date:null,end_time:null,
    time_zone:"Asia/Colombo",location:"CMB",provider:"Airline",
    booking_reference:"REF-1",booking_status:"confirmed",committed_mvr:3000,notes:""};
  const payload=JSON.stringify({format:"voyafundra-trip-backup-v2",
    account_id:"account-1",trips:[newer],expenses:[expense],plan_items:[plan]});
  const parsed=api.parseBackup(payload,"account-1");
  assert.equal(parsed.expenses.length,1);
  assert.equal(parsed.expenses[0].amount_mvr,3000);
  assert.equal(parsed.plan_items[0].booking_reference,"REF-1");
  assert.equal(parsed.trips[0].checklist[0].priority,"High");
  assert.equal(parsed.trips[0].checklist[0].category,"Documents");
  assert.equal(parsed.trips[0].budgetCategories.Flights,10000);
});

test("v2 import rejects malformed expenses and duplicate itinerary records",()=>{
  const api=setup().api;
  const row={id:"a",trip_id:"trip-1",expense_date:"2026-11-09",
    category:"Food",description:"Lunch",original_amount:100,
    amount_mvr:999,currency:"MVR",entry_type:"expense",payment_status:"paid"};
  const wrap2=(expenses,plan_items)=>JSON.stringify({
    format:"voyafundra-trip-backup-v2",account_id:"account-1",
    trips:[trip()],expenses,plan_items});
  assert.throws(()=>api.parseBackup(wrap2([row],[]),"account-1"),/inconsistent/);
  const plan={id:"p",trip_id:"trip-1",kind:"hotel",title:"Stay",
    start_date:"2027-01-15",booking_status:"confirmed",committed_mvr:500};
  assert.throws(()=>api.parseBackup(wrap2([], [plan,plan]),"account-1"),/duplicate/);
  assert.throws(()=>api.parseBackup(wrap2([],[]),"other-account"),/not a supported/);
});

test("backward-compatible version 1 imports keep empty activity collections",()=>{
  const parsed=setup().api.parseBackup(wrap([trip()]),"account-1");
  assert.equal(parsed.format,"voyafundra-trip-backup-v1");
  assert.equal(parsed.expenses.length,0);
  assert.equal(parsed.plan_items.length,0);
});

test("complete backup export reads all three tables and imports never overwrite",()=>{
  assert.match(js,/from\("trip_expenses"\)/);
  assert.match(js,/from\("trip_plan_items"\)/);
  assert.match(js,/format:FORMAT/);
  assert.match(js,/known\.has\(key\)/);
  assert.match(js,/tripIds\.has\(record\.trip_id\)/);
  assert.doesNotMatch(js,/\.upsert\(/);
  assert.doesNotMatch(js,/\.delete\(\)/);
});


test("V2 backups retain USD savings purchases with their original bank rates",()=>{
  const api=setup().api;
  const t=trip();
  t.usdPurchases=[{
    id:"usd-1",personId:"p-1",purchaseDate:"2026-11-13",
    usdAmount:100,mvrPerUsd:15.42,mvrCost:1542,note:"Bank promotion"
  }];
  const json=JSON.stringify({
    format:"voyafundra-trip-backup-v2",account_id:"account-1",
    trips:[t],expenses:[],plan_items:[]
  });
  const parsed=api.parseBackup(json,"account-1");
  assert.equal(parsed.trips[0].usdPurchases.length,1);
  assert.equal(parsed.trips[0].usdPurchases[0].usdAmount,100);
  assert.equal(parsed.trips[0].usdPurchases[0].mvrPerUsd,15.42);
  assert.equal(parsed.trips[0].usdPurchases[0].mvrCost,1542);
  assert.equal(parsed.trips[0].savings[0].contributions["p-1"].saved,2000);
  assert.equal(parsed.trips[0].usdPurchases[0].note,"Bank promotion");
});

test("V2 backups reject tampered rates, overdrafts, and repeated USD purchase IDs",()=>{
  const api=setup().api;
  const row={id:"usd-1",personId:"p-1",purchaseDate:"2026-11-13",
    usdAmount:100,mvrPerUsd:15.42,mvrCost:1542,note:""};
  const format=t=>JSON.stringify({
    format:"voyafundra-trip-backup-v2",account_id:"account-1",
    trips:[t],expenses:[],plan_items:[]
  });
  assert.throws(()=>api.parseBackup(format({
    ...trip(),usdPurchases:[{...row,mvrCost:1400}]
  }),"account-1"),/does not match/);
  assert.throws(()=>api.parseBackup(format({
    ...trip(),usdPurchases:[{...row,usdAmount:200,mvrCost:3084}]
  }),"account-1"),/more USD than/);
  assert.throws(()=>api.parseBackup(format({
    ...trip(),usdPurchases:[row,row]
  }),"account-1"),/duplicate USD/);
});

test("legacy backups without USD purchases remain supported",()=>{
  const data=setup().api.parseBackup(wrap([trip()]),"account-1");
  assert.equal(data.trips[0].usdPurchases.length,0);
});
````````

### SOURCE: `tests/trip-calendar.test.cjs`

Source Git blob: `342cd0224619604f7501cb6b5aa67cc413b0a2cb` · 3245 original UTF-8 bytes.

````````javascript
"use strict";
const test = require("node:test");
const assert = require("node:assert/strict");
const fs = require("node:fs");
const path = require("node:path");
const vm = require("node:vm");

const root = path.resolve(__dirname, "..");
const read = (name) => fs.readFileSync(path.join(root, name), "utf8");
const calendar = read("trip-calendar.js");
const app = read("app.js");
const markup = read("index.html");
const css = read("trip-calendar.css");
const window = {};
vm.runInNewContext(calendar, {
  window,
  document: { addEventListener() {} },
  Date,
  Intl,
  String,
  Number,
});
const { parseDate, parseMonth, shiftMonth, daysInMonth, mondayIndex, dateLabel } =
  window.voyafundraCalendar.utils;

test("trip and savings month calendars are loaded before app.js", () => {
  assert.ok(markup.indexOf('src="trip-calendar.js"') < markup.indexOf('src="app.js"'));
  assert.match(markup, /href="trip-calendar\.css"/);
  assert.match(app, /voyafundraCalendar\?\.mount\(\$\("#activeForm"\)\)/);
});

test("X close, Cancel, and calendar cleanup are wired for all modals", () => {
  assert.match(markup, /type="button" class="close-btn" id="modalClose"/);
  assert.match(app, /\$\("#modalClose"\)\.onclick = closeModal;/);
  assert.match(app, /\$\("#cancelModal"\)\.onclick = closeModal;/);
  assert.match(app, /function closeModal\(\)/);
  assert.match(app, /voyafundraCalendar\?\.closeAll\(\)/);
  assert.match(app, /voyafundraV2\?\.status/);
  assert.match(app, /#\s*modalLayer|modalPointerStartedOutside/);
});

test("date picker rejects invalid calendar days and supports leap years", () => {
  assert.deepEqual(JSON.parse(JSON.stringify(parseDate("2028-02-29"))),
    { year: 2028, month: 1, day: 29 });
  assert.equal(parseDate("2027-02-29"), null);
  assert.equal(parseDate("2026-04-31"), null);
  assert.equal(parseDate("not-a-date"), null);
  assert.equal(daysInMonth(2028, 1), 29);
  assert.equal(daysInMonth(2027, 1), 28);
});

test("calendar moves across December/January boundaries", () => {
  assert.deepEqual(JSON.parse(JSON.stringify(shiftMonth(2026, 11, 1))),
    { year: 2027, month: 0 });
  assert.deepEqual(JSON.parse(JSON.stringify(shiftMonth(2026, 0, -1))),
    { year: 2025, month: 11 });
  assert.equal(mondayIndex(2026, 10, 1), 6);
});

test("month picker preserves ISO values for FormData", () => {
  assert.deepEqual(JSON.parse(JSON.stringify(parseMonth("2026-11"))),
    { year: 2026, month: 10 });
  assert.equal(parseMonth("2026-13"), null);
  assert.equal(dateLabel("2026-11", "month"), "November 2026");
  assert.equal(dateLabel("2026-11-01", "date"), "1 Nov 2026");
  assert.match(calendar, /input\.type = "hidden"/);
  assert.match(calendar, /input\.dispatchEvent\(new Event\("change"/);
});

test("calendar uses the app's existing theme variables and iPhone-safe styling", () => {
  for (const token of ["--surface", "--input-bg", "--text", "--border-strong", "--primary"]) {
    assert.ok(css.includes("var(" + token + ")"));
  }
  assert.match(css, /\.vf-calendar-panel\[hidden\]/);
  assert.match(css, /max-width: 700px/);
  assert.match(calendar, /panel\.closest\("\.modal"\)/);
  assert.match(calendar, /key === "Escape"/);
  assert.doesNotMatch(calendar, /fetch\(|supabaseClient|localStorage/);
});
````````

### SOURCE: `tests/trip-insights.test.cjs`

Source Git blob: `7ab6dcc9b62ac367b5826ae05fd2ad0b6b298505` · 7154 original UTF-8 bytes.

````````javascript
"use strict";
const test = require("node:test");
const assert = require("node:assert/strict");
const fs = require("node:fs"), path = require("node:path");
const vm = require("node:vm");
const root = path.resolve(__dirname, "..");
const code = fs.readFileSync(path.join(root, "trip-insights.js"), "utf8");
const features = fs.readFileSync(path.join(root, "trip-features.js"), "utf8");
const ctx = vm.createContext({ window: {}, Date, Number, Math });
vm.runInContext(code + "\n" + features, ctx);
const api = ctx.window.voyafundraInsights;
const ui = ctx.window.voyafundraFeatures;
const trip = {
  id: "a", name: "Japan", destination: "Tokyo", departure: "2027-01-15",
  budget: 34000, status: "Planning",
  people: [
    { id: "p1", name: "A", monthlyTarget: 3000 },
    { id: "p2", name: "B", monthlyTarget: 4000 }
  ],
  savings: [
    { id: "s1", month: "Nov 2026",
      contributions: { p1: {planned:3000,saved:2000}, p2:{planned:4000,saved:1000} } },
    { id: "s2", month: "Dec 2026",
      contributions: { p1: {planned:3000,saved:0}, p2:{planned:4000,saved:0} } },
  ],
  options: [
    { id:"o1",name:"Option A",ticket:8000,dollars:500,rate:15,stay:3000,other:1000 },
    { id:"o2",name:"Option B",ticket:10000,dollars:200,rate:15,stay:4000,other:600 },
  ],
};
test("calendar countdown is timezone-stable, includes today and past dates", () => {
  assert.equal(api.countdown("2027-01-15", "2027-01-14").days, 1);
  assert.equal(api.countdown("2027-01-15", "2027-01-15").phase, "today");
  assert.equal(api.countdown("2027-01-15", "2027-01-16").days, -1);
  assert.equal(api.countdown("2024-02-29", "2024-02-28").days, 1);
  assert.equal(api.countdown("2027-02-29", "2027-02-28").phase, "unset");
  assert.equal(api.countdown("", "2027-01-01").phase, "unset");
});

test("savings insights preserve existing contributions and define monthly goal", () => {
  const forecast = api.savingsForecast(trip, "2026-11-08");
  assert.equal(forecast.saved, 3000);
  assert.equal(forecast.remaining, 31000);
  assert.equal(forecast.monthlyTarget, 7000);
  assert.equal(forecast.remainingMonths, 3);
  assert.equal(forecast.monthlyNeeded, 10333.33);
  assert.equal(forecast.onTrack, false);
  assert.equal(forecast.history[0].planned, 7000);
  assert.equal(forecast.history[0].saved, 3000);
  assert.equal(forecast.savingsHistory, undefined);
  const complete = api.savingsForecast({ budget: 10, savings:[], people:[] },
    "2026-11-08");
  assert.equal(complete.monthlyNeeded, null);
});

test("travel costs use one alternative, with currency conversion counted once", () => {
  const cheapest = api.cheapestTravelOption(trip);
  assert.equal(cheapest.name, "Option B");
  assert.equal(cheapest.exchange, 3000);
  assert.equal(cheapest.total, 17600);
  assert.equal(cheapest.budgetLeft, 16400);
  assert.equal(cheapest.overBudget, false);
  assert.equal(api.cheapestTravelOption({ options:[] }), null);
});

test("legacy savers and saved values remain supported", () => {
  const old = { budget: 1000, personA: "W", personB: "H",
    savings:[{id:"1",month:"Jan 2027",savedA:200,savedB:50,planA:500,planB:500}] };
  const x = api.savingsForecast(old, "2026-11-08");
  assert.equal(x.saved, 250);
  assert.equal(x.history[0].planned, 1000);
});

test("checklist summary and starter tasks remain optional", () => {
  assert.equal(api.checklistSummary(trip).total, 0);
  assert.equal(api.STARTER_CHECKLIST.length >= 5, true);
  const sum = api.checklistSummary({
    checklist:[{done:true},{done:false},{done:true}]
  });
  assert.equal(sum.done, 2);
  assert.equal(sum.percent, 67);
});

test("rendered insights and checklist escape untrusted strings", () => {
  const unsafe = { ...trip, options:[{...trip.options[0],name:'<script>alert(1)</script>'}],
    checklist:[{id:"t1",title:"<img src=x onerror=alert(1)>",done:false,dueDate:""}] };
  const html=ui.renderInsights(unsafe)+ui.renderChecklist(unsafe);
  assert.doesNotMatch(html,/<script>|<img src=x/);
  assert.match(html,/&lt;script&gt;/);
  assert.match(html,/&lt;img/);
  assert.match(html,/Budget &amp; savings insights/);
  assert.match(html,/aria-pressed="false"/);
  assert.match(ui.cardCountdown(trip),/until departure|Departure was/);
});

test("checklist starter, toggle, edit, delete actions use the per-trip save path", () => {
  const t={...trip,checklist:[]};
  const events=[];
  let submit;
  let counter=0;
  const app={
    generateId(){return "g-"+(++counter);},
    saveTrips(id){events.push("save:"+id);return Promise.resolve(true);},
    notify(msg){events.push("notice:"+msg);},
    render(){events.push("render");},
    field(name){return "<input name='"+name+"'>";},
    selectField(name){return "<select name='"+name+"'></select>";},
    showModal(title,body,handler){submit=handler;events.push("modal");},
    confirmRemove(prompt,fn){fn();events.push("confirmed");app.saveTrips(t.id);app.render();},
  };
  assert.equal(ui.handleChecklistAction("checklist-starter",t,null,app),true);
  assert.equal(t.checklist.length,api.STARTER_CHECKLIST.length);
  const id=t.checklist[0].id;
  ui.handleChecklistAction("checklist-toggle",t,id,app);
  assert.equal(t.checklist[0].done,true);
  ui.handleChecklistAction("checklist-edit",t,id,app);
  assert.equal(submit({taskTitle:"Ticket confirmed",taskDue:"2027-01-01",taskCategory:"Bookings",taskPriority:"High"}),true);
  assert.equal(t.checklist[0].title,"Ticket confirmed");
  assert.equal(t.checklist[0].dueDate,"2027-01-01");
  ui.handleChecklistAction("checklist-add",t,"",app);
  assert.equal(submit({taskTitle:"",taskDue:""}),false);
  assert.equal(submit({taskTitle:"Pack bags",taskDue:"",taskCategory:"Packing",taskPriority:"Normal"}),true);
  assert.equal(t.checklist.length,api.STARTER_CHECKLIST.length+1);
  ui.handleChecklistAction("checklist-delete",t,id,app);
  assert.equal(t.checklist.some(x=>x.id===id),false);
  assert.ok(events.some(x=>x==="save:a"));
});

test("international and weekend templates add tasks without duplicating existing ones",()=>{
 const t={id:"trip-a",checklist:[{id:"existing",title:"Check passport validity",done:true}]};
 const events=[];let submit;let id=0;
 const app={
   generateId(){return "new-"+(++id);},
   saveTrips(tripId){events.push("save:"+tripId);return Promise.resolve(true);},
   notify(text){events.push(text);},
   render(){events.push("render");},
   selectField(){return "<select name='taskTemplate'></select>";},
   showModal(_,__,handler){submit=handler;},
 };
 ui.handleChecklistAction("checklist-template",t,null,app);
 assert.equal(submit({taskTemplate:"International travel"}),true);
 assert.equal(t.checklist.filter(x=>x.title==="Check passport validity").length,1);
 assert.ok(t.checklist.some(x=>x.title.includes("visa")));
 assert.ok(t.checklist.some(x=>x.category==="Documents"));
 assert.ok(events.includes("save:trip-a"));
 const length=t.checklist.length;
 assert.equal(submit({taskTemplate:"International travel"}),false);
 assert.equal(t.checklist.length,length);
 ui.handleChecklistAction("checklist-template",t,null,app);
 assert.equal(submit({taskTemplate:"Weekend getaway"}),true);
 assert.ok(t.checklist.some(x=>x.title==="Pack essentials"));
});
````````

### SOURCE: `tests/trip-v2-core.test.cjs`

Source Git blob: `29986de29cf3fc84414267bb24c9cc96532da14a` · 7033 original UTF-8 bytes.

````````javascript
"use strict";
const test=require("node:test");
const assert=require("node:assert/strict");
const fs=require("node:fs"),path=require("node:path"),vm=require("node:vm");
const root=path.resolve(__dirname,"..");
const code=fs.readFileSync(path.join(root,"trip-v2-core.js"),"utf8");
const ctx=vm.createContext({window:{},Date,Number,Math});
vm.runInContext(code,ctx);
const c=ctx.window.voyafundraV2Core;
const plain=x=>JSON.parse(JSON.stringify(x));

test("expense calculator records actual MVR and exchange-rate snapshot",()=>{
 const x=c.expenseInput({expense_date:"2026-11-09",description:"Hotel",
  category:"Accommodation",original_amount:"100.20",currency:"USD",
  exchange_rate:"15.42",entry_type:"expense",payment_status:"paid",
  notes:"",booking_id:"booking-1"});
 assert.equal(x.amount_mvr,1545.08);
 assert.equal(x.exchange_rate,15.42);
 assert.equal(x.booking_id,"booking-1");
 assert.equal(c.expenseInput({...x,currency:"MVR",exchange_rate:99}).exchange_rate,1);
});

test("refunds affect net spending only when completed; planned costs are separate",()=>{
 const rows=[
  {category:"Flights",amount_mvr:4500,entry_type:"expense",payment_status:"paid"},
  {category:"Food",amount_mvr:1500,entry_type:"expense",payment_status:"planned"},
  {category:"Flights",amount_mvr:500,entry_type:"refund",payment_status:"paid"}
 ];
 const sum=c.expenseSummary(rows,10000);
 assert.equal(sum.spent,4000);
 assert.equal(sum.planned,1500);
 assert.equal(sum.refunds,500);
 assert.equal(sum.remaining,6000);
 assert.equal(sum.categories.find(x=>x.category==="Flights").actual,4000);
});

test("zero expense, invalid date, rate, currency and future-dated refunds are rejected",()=>{
 const valid={expense_date:"2026-11-09",description:"Test",category:"Food",
  original_amount:0,currency:"MVR",entry_type:"expense",payment_status:"paid"};
 assert.equal(c.expenseInput(valid).amount_mvr,0);
 assert.throws(()=>c.expenseInput({...valid,expense_date:"2026-02-30"}),/date/);
 assert.throws(()=>c.expenseInput({...valid,currency:"EUR"}),/currency/);
 assert.throws(()=>c.expenseInput({...valid,currency:"USD",exchange_rate:0}),/rate/);
 assert.throws(()=>c.expenseInput({...valid,original_amount:-1}),/non-negative/);
 assert.throws(()=>c.expenseInput({...valid,entry_type:"refund",payment_status:"planned"}),/Refunds/);
 assert.throws(()=>c.expenseInput({...valid,original_amount:""}),/valid amount/);
});

test("plan events validate local date/times and prevent backwards durations",()=>{
 const valid={kind:"hotel",title:"Check in",start_date:"2027-01-12",
  start_time:"14:00",end_date:"2027-01-14",end_time:"10:00",
  time_zone:"Asia/Colombo",booking_status:"confirmed",committed_mvr:1500};
 assert.equal(c.itineraryInput(valid).start_time,"14:00");
 assert.throws(()=>c.itineraryInput({...valid,end_date:"2027-01-10"}),/End date/);
 assert.throws(()=>c.itineraryInput({...valid,start_time:"25:00"}),/24-hour/);
 assert.throws(()=>c.itineraryInput({...valid,title:""}),/title/);
 assert.throws(()=>c.itineraryInput({...valid,kind:"bad"}),/type/);
});

test("itinerary sorting groups by day and local time without changing records",()=>{
 const rows=[{start_date:"2027-01-10",start_time:"14:00",title:"B"},
  {start_date:"2027-01-09",start_time:null,title:"A"},
  {start_date:"2027-01-10",start_time:"07:00",title:"C"}];
 const groups=plain(c.groupItinerary(rows));
 assert.equal(groups.length,2);
 assert.equal(groups[0].date,"2027-01-09");
 assert.equal(groups[1].items[0].title,"C");
 assert.equal(rows[0].title,"B");
});

test("saver forecasts retain historical contributions and count local months",()=>{
 const trip={budget:10000,departure:"2027-01-12",
  people:[{id:"p",name:"A",monthlyTarget:2500}],
  savings:[{month:"Nov 2026",contributions:{p:{saved:1500,planned:2500}}}]};
 const f=c.saverForecast(trip,"2026-11-09");
 assert.equal(f.remaining,8500);
 assert.equal(f.months,3);
 assert.equal(f.requiredMonthly,2833.33);
 assert.equal(f.people[0].saved,1500);
 assert.equal(f.people[0].projectedAdditional,7500);
});

test("categories, overdue tasks and CSV formula injection are handled safely",()=>{
 const trip={budget:2000,budgetCategories:{Flights:800,Food:500},
  checklist:[{id:"1",title:"Visa",done:false,dueDate:"2026-11-01"},
    {id:"2",title:"Pack",done:true,dueDate:"2026-11-10"}]};
 const rows=[{category:"Flights",amount_mvr:300,payment_status:"paid",entry_type:"expense"}];
 const cats=plain(c.categoryBudgets(trip,rows));
 assert.equal(cats[0].variance,500);
 assert.equal(c.checklistUpcoming(trip,"2026-11-09")[0].overdue,true);
 assert.ok(c.csvSafe('=HYPERLINK("x")').startsWith('"\'='));
 assert.equal(c.dateValid("2027-02-29"),false);
 assert.equal(c.dateValid("2028-02-29"),true);
});

test("version 2 integration loads before auth and prevents unsafe refresh or logout",()=>{
 const html=fs.readFileSync(path.join(root,"index.html"),"utf8");
 const app=fs.readFileSync(path.join(root,"app.js"),"utf8");
 const auth=fs.readFileSync(path.join(root,"auth.js"),"utf8");
 const pwa=fs.readFileSync(path.join(root,"pwa-updates.js"),"utf8");
 for(const asset of ["trip-v2.js","trip-v2-core.js","trip-v2-drafts.js","trip-v2.css"])
   assert.ok(html.includes(asset),asset);
 assert.ok(html.indexOf('src="trip-v2-core.js"')<
   html.indexOf('src="trip-v2.js"'));
 assert.ok(html.indexOf('src="trip-v2.js"')<
   html.indexOf('src="auth.js"'));
 assert.match(app,/voyafundraV2\?\.enhanceTrip/);
 assert.match(app,/voyafundraV2\?\.load/);
 assert.match(auth,/v2Status\?\.unconfirmed/);
 assert.match(pwa,/voyafundraV2\?\.status/);
});

test("legacy two-person contributions remain visible in new savings panel",()=>{
  const old={budget:5000,departure:"2027-01-09",personA:"A",personB:"B",
    savings:[{month:"Nov 2026",savedA:300,savedB:450,planA:500,planB:600}]};
  const data=plain(c.saverForecast(old,"2026-11-09"));
  assert.equal(data.totalSaved,750);
  assert.equal(data.people[0].saved,300);
  assert.equal(data.people[1].saved,450);
  assert.equal(data.people[0].name,"A");
});

test("USD conversion uses stored six-digit rate before rounding MVR",()=>{
  const form={expense_date:"2026-11-09",description:"Conversion",
    category:"Other",original_amount:999999,currency:"USD",
    exchange_rate:15.123456789,entry_type:"expense",payment_status:"paid"};
  const x=c.expenseInput(form);
  assert.equal(x.exchange_rate,15.123457);
  assert.equal(x.amount_mvr,15123441.88);
  assert.throws(()=>c.expenseInput({...form,exchange_rate:0.0000001}),/too small/);
});

test("recovery reuses the same expense and itinerary record identifiers",()=>{
  const script=fs.readFileSync(path.join(root,"trip-v2.js"),"utf8");
  assert.match(script,/const formRecord = existing \|\| \{ id: generateId\(\), revision: null \}/);
  assert.match(script,/const original=remote\?/);
  assert.match(script,/\{id:draft\.id,revision:null\}/);
  assert.match(script,/if \(!confirmed\) throw Error/);
  assert.match(fs.readFileSync(path.join(root,"app.js"),"utf8"),
    /Wait for the current expense or itinerary save to finish/);
});
````````

### SOURCE: `tests/trip-v2-drafts.test.cjs`

Source Git blob: `a01fdd1f687028a092308be4e43b2e753e0411e2` · 2860 original UTF-8 bytes.

````````javascript
"use strict";
const test=require("node:test"),assert=require("node:assert/strict");
const fs=require("node:fs"),path=require("node:path"),vm=require("node:vm");
const code=fs.readFileSync(path.resolve(__dirname,"../trip-v2-drafts.js"),"utf8");
const store=new Map();
const storage={
  get length(){return store.size;},
  key(i){return [...store.keys()][i]??null;},
  getItem(k){return store.has(k)?store.get(k):null;},
  setItem(k,v){store.set(k,String(v));},
  removeItem(k){store.delete(k);}
};
const ctx=vm.createContext({window:{},localStorage:storage,Date,Math,JSON});
vm.runInContext(code,ctx);
const drafts=ctx.window.voyafundraV2Drafts;
const user="11111111-2222-4333-8444-555555555555";
const row={id:"tripExpense",trip_id:"trip-one",description:"Lunch",amount_mvr:230};

test("version 2 drafts are isolated by account, table, and record",()=>{
  store.clear();
  const token=drafts.store(user,"trip_expenses","item-1","trip-one",row,1);
  assert.equal(drafts.list(user).length,1);
  assert.equal(drafts.list("11111111-2222-4333-8444-666666666666").length,0);
  assert.equal(drafts.list(user)[0].baseRevision,1);
  assert.equal(drafts.forget(user,"trip_expenses","item-1",token),true);
  assert.equal(drafts.list(user).length,0);
});

test("a queued older write cannot erase a newer expense draft",()=>{
  store.clear();
  const first=drafts.store(user,"trip_expenses","item-1","trip-one",row,2);
  const newer=drafts.store(user,"trip_expenses","item-1","trip-one",
    {...row,amount_mvr:500},3);
  assert.notEqual(first,newer);
  assert.equal(drafts.forget(user,"trip_expenses","item-1",first),false);
  assert.equal(drafts.list(user)[0].baseRevision,2);
  assert.equal(drafts.list(user)[0].record.amount_mvr,500);
  assert.equal(drafts.forget(user,"trip_expenses","item-1",newer),true);
});

test("damaged local drafts are not silently deleted",()=>{
  store.clear();
  storage.setItem("voyafundra.v2.draft."+user+".trip_expenses.item-1","{invalid");
  assert.throws(()=>drafts.list(user),/damaged/);
  assert.equal(store.size,1);
  store.clear();
});

test("only activity tables with safe IDs may be journalled",()=>{
  store.clear();
  assert.throws(()=>drafts.store(user,"trips","x","trip-one",row,1),/Invalid/);
  assert.throws(()=>drafts.store(user,"trip_expenses","../bad","trip-one",row,1),/Invalid/);
  assert.equal(store.size,0);
});

test("new expense/plan writers use revision guards and journal first",()=>{
 const source=fs.readFileSync(path.resolve(__dirname,"../trip-v2.js"),"utf8");
 assert.match(source,/journal\(\)\.store\(/);
 assert.match(source,/\.eq\("revision",baseRevision\)/);
 assert.match(source,/\.eq\("revision",record\.revision\)/);
 assert.match(source,/\.insert\(payload\)/);
 assert.doesNotMatch(source,/\.upsert\(/);
 assert.match(source,/window\.voyafundraV2\s*=/);
 assert.match(source,/window\.confirm\(/);
});
````````

### SOURCE: `tests/trip-v2-integration.test.cjs`

Source Git blob: `0c5558969839285c00c6017bee2d6f279fd72de4` · 4328 original UTF-8 bytes.

````````javascript
"use strict";
const test=require("node:test"),assert=require("node:assert/strict");
const fs=require("node:fs"),path=require("node:path"),vm=require("node:vm");
const root=path.resolve(__dirname,"..");
const source=fs.readFileSync(path.join(root,"trip-v2.js"),"utf8");
const pure=fs.readFileSync(path.join(root,"trip-v2-core.js"),"utf8");

function harness({errorTable=null}={}) {
  const handlers={};
  const queries=[];
  const element={addEventListener(type,cb){handlers[type]=cb;}};
  const account="account-1";
  const expenses=[
    {id:"a",user_id:account,trip_id:"trip-1",category:"Food",
      amount_mvr:"500",payment_status:"paid",entry_type:"expense"},
    {id:"b",user_id:account,trip_id:"trip-1",category:"Food",
      amount_mvr:"100",payment_status:"paid",entry_type:"refund"},
    {id:"c",user_id:account,trip_id:"trip-2",category:"Food",
      amount_mvr:"250",payment_status:"paid",entry_type:"expense"}
  ];
  const plans=[{id:"book-1",user_id:account,trip_id:"trip-1",
    start_date:"2027-01-10",title:"Hotel",committed_mvr:2000}];
  const client={
    from(table) {
      const options={table,where:{}};
      const q={
        select(){return q;},
        eq(k,v){options.where[k]=v;return q;},
        async order(){
          queries.push(options);
          if(table===errorTable)return {data:null,error:Error("Test cloud unavailable")};
          return {data:(table==="trip_expenses"?expenses:plans)
            .filter(x=>x.user_id===options.where.user_id),error:null};
        }
      };
      return q;
    }
  };
  const context=vm.createContext({
    document:{getElementById(id){return id==="appContent"?element:
      id==="modalBody"?{addEventListener(){}}:null;}},
    window:{voyafundraV2Drafts:{list(){return[];}}},
    supabaseClient:client,console,Date,Math,
    cloudUserId:account,cloudReady:true,
    trips:[{id:"trip-1",budget:10000},{id:"trip-2",budget:2000}],
    notify(){},render(){}
  });
  vm.runInContext(pure+"\n"+source,context);
  return {api:context.window.voyafundraV2,context,queries,handlers,account};
}

test("v2 workspace loads only signed-in owner records from both new tables",async()=>{
 const h=harness();
 assert.equal(await h.api.load(h.account),true);
 assert.equal(h.queries.length,2);
 assert.deepEqual(h.queries.map(q=>q.where.user_id),[h.account,h.account]);
 assert.equal(h.api.exportRows().expenses.length,3);
 assert.equal(h.api.exportRows().plan_items.length,1);
 assert.equal(h.api.status().loadError,null);
});

test("trip spending is independent of savings, booking commitments, and other trips",async()=>{
 const h=harness();
 await h.api.load(h.account);
 const sum=h.api.expenseSummary("trip-1");
 assert.equal(sum.spent,400);
 assert.equal(sum.categories[0].actual,400);
 assert.equal(h.api.expenseSummary("trip-2").spent,250);
 assert.equal(h.api.expenseSummary("missing").spent,0);
 // The itinerary's 2000 MVR committed estimate is not a paid expense.
 assert.equal(h.api.exportRows().plan_items[0].committed_mvr,2000);
});

test("account/session reset removes all cached account-specific records",async()=>{
 const h=harness();
 await h.api.load(h.account);
 h.api.reset();
 assert.equal(h.api.exportRows().expenses.length,0);
 assert.equal(h.api.exportRows().plan_items.length,0);
 assert.equal(h.api.status().unconfirmed,false);
});

test("loading failure is visible and prevents unsafe editing",async()=>{
 const h=harness({errorTable:"trip_plan_items"});
 assert.equal(await h.api.load(h.account),false);
 assert.match(h.api.status().loadError,/unavailable/);
 assert.equal(h.api.exportRows().expenses.length,0);
});

test("trip workspace and Settings integration retain existing navigation",()=>{
 const html=fs.readFileSync(path.join(root,"index.html"),"utf8");
 const app=fs.readFileSync(path.join(root,"app.js"),"utf8");
 const css=fs.readFileSync(path.join(root,"trip-v2.css"),"utf8");
 const mobile=fs.readFileSync(path.join(root,"mobile.js"),"utf8");
 assert.match(html,/id="settingsNav"/);
 assert.match(html,/id="mobileSettingsBtn"/);
 assert.match(app,/renderSettings\(\)/);
 assert.match(source,/data-vf2-panel/);
 assert.match(source,/aria-selected/);
 assert.match(source,/ArrowRight/);
 assert.match(css,/@media\(max-width:700px\)/);
 assert.match(mobile,/const settings = document\.getElementById\("settingsNav"\)/);
});
````````

### SOURCE: `tests/usd-savings.test.cjs`

Source Git blob: `906c55be01c92f6c1cb02edefeb0691542d0d503` · 5215 original UTF-8 bytes.

````````javascript
"use strict";
const test=require("node:test");
const assert=require("node:assert/strict");
const fs=require("node:fs"),path=require("node:path"),vm=require("node:vm");
const root=path.resolve(__dirname,"..");
const source=fs.readFileSync(path.join(root,"trip-v2-core.js"),"utf8");
const ctx=vm.createContext({window:{},Date,Number,Math});
vm.runInContext(source,ctx);
const core=ctx.window.voyafundraV2Core;
const copy=x=>JSON.parse(JSON.stringify(x));
const trip=()=>({
  id:"trip-1",budget:20000,departure:"2027-03-01",
  people:[
    {id:"a",name:"Me",monthlyTarget:3000},
    {id:"b",name:"Friend",monthlyTarget:2500}
  ],
  savings:[
    {id:"nov",month:"Nov 2026",contributions:{
      a:{planned:5000,saved:5000},b:{planned:3000,saved:3000}
    }}
  ],
  usdPurchases:[]
});
const input=(usd,rate,person="a")=>core.usdPurchaseInput({
  purchaseDate:"2026-11-13",personId:person,
  usdAmount:usd,mvrPerUsd:rate,note:"Bank exchange"
});

test("buying USD deducts exactly the historical MVR cost, not the saved total",()=>{
  const t=trip();
  t.usdPurchases=[{id:"usd-1",...input(200,15.4)}];
  const w=copy(core.ensureUsdSavingsCovered(t));
  assert.equal(w.contributedMvr,8000);
  assert.equal(w.mvrConverted,3080);
  assert.equal(w.mvrAvailable,4920);
  assert.equal(w.usdHeld,200);
  assert.equal(w.people[0].mvrAvailable,1920);
  assert.equal(w.people[0].usdHeld,200);
  assert.equal(core.saverForecast(t).totalSaved,8000,"currency conversion is not added saving");
});

test("different bank rates remain attached to each purchase",()=>{
  const t=trip();
  t.usdPurchases=[
    {id:"usd-1",...input(200,15.4)},
    {id:"usd-2",...input(50,15.7)},
  ];
  const w=copy(core.ensureUsdSavingsCovered(t));
  assert.equal(t.usdPurchases[0].mvrCost,3080);
  assert.equal(t.usdPurchases[1].mvrCost,785);
  assert.equal(w.mvrConverted,3865);
  assert.equal(w.usdHeld,250);
  assert.equal(w.mvrAvailable,4135);
  assert.equal(w.effectiveRate,15.46);
});

test("per-person wallets do not spend somebody else's MVR savings",()=>{
  const t=trip();
  t.usdPurchases=[{id:"usd-1",...input(150,15.5,"b")}];
  const w=copy(core.ensureUsdSavingsCovered(t));
  assert.equal(w.people[0].mvrAvailable,5000);
  assert.equal(w.people[0].usdHeld,0);
  assert.equal(w.people[1].mvrAvailable,675);
  assert.equal(w.people[1].usdHeld,150);
  t.usdPurchases.push({id:"usd-2",...input(100,15.5,"b")});
  assert.throws(()=>core.ensureUsdSavingsCovered(t),/more USD than/);
});

test("edit and delete recalculate balances without changing earlier rates",()=>{
  const t=trip();
  const old={id:"usd-1",...input(100,15.25)};
  t.usdPurchases=[old];
  const edited={id:"usd-1",...input(120,15.6)};
  const alternate={...t,usdPurchases:[edited]};
  assert.equal(core.ensureUsdSavingsCovered(alternate).mvrAvailable,6128);
  assert.equal(t.usdPurchases[0].mvrPerUsd,15.25,"editing must replace a row, not mutate original");
  assert.equal(core.ensureUsdSavingsCovered({...t,usdPurchases:[]}).usdHeld,0);
  assert.equal(core.ensureUsdSavingsCovered({...t,usdPurchases:[]}).mvrAvailable,8000);
});

test("negative, zero, bad dates, invalid savers, fractional cents and rates are rejected",()=>{
  assert.throws(()=>input(0,15.4),/positive USD/);
  assert.throws(()=>input(-10,15.4),/positive USD/);
  assert.throws(()=>input(10.001,15.4),/two decimal/);
  assert.throws(()=>input(50,0),/positive bank rate/);
  assert.throws(()=>core.usdPurchaseInput({
    purchaseDate:"2026-02-30",personId:"a",usdAmount:5,mvrPerUsd:15
  }),/valid USD purchase date/);
  assert.throws(()=>core.ensureUsdSavingsCovered({
    ...trip(),usdPurchases:[{id:"x",...input(10,15.2,"missing")}]
  }),/missing saver/);
});

test("reducing or deleting an already-exchanged monthly saving is blocked",()=>{
  const t=trip();
  t.usdPurchases=[{id:"usd-1",...input(200,15.4)}];
  const reduced=copy(t);
  reduced.savings[0].contributions.a.saved=2000;
  assert.throws(()=>core.ensureUsdSavingsCovered(reduced),/more USD than/);
  assert.throws(()=>core.ensureUsdSavingsCovered({...t,savings:[]}),/more USD than/);
});

test("legacy two-person trips can record per-saver USD purchases",()=>{
 const legacy={id:"old",budget:10000,personA:"A",personB:"B",
   savings:[{id:"j",month:"Jan 2026",savedA:4000,savedB:1000}]};
 legacy.usdPurchases=[{id:"bought",...input(100,15,"legacy-a")}];
 const w=copy(core.ensureUsdSavingsCovered(legacy));
 assert.equal(w.contributedMvr,5000);
 assert.equal(w.mvrAvailable,3500);
 assert.equal(w.people[0].mvrAvailable,2500);
 assert.equal(w.people[1].mvrAvailable,1000);
});

test("UI and savings edits use revision-protected trip persistence",()=>{
 const app=fs.readFileSync(path.join(root,"app.js"),"utf8");
 const ui=fs.readFileSync(path.join(root,"trip-v2.js"),"utf8");
 assert.match(ui,/function usdWalletSection\(trip\)/);
 assert.match(ui,/function usdPurchaseForm\(trip,existing=null\)/);
 assert.match(ui,/mvrCost/);
 assert.match(ui,/usdPurchases=candidate/);
 assert.match(ui,/saveTrips\(trip.id\)/);
 assert.match(app,/ensureUsdSavingsCovered\(\{\s*\.\.\.trip, savings:newSavings/);
 assert.match(app,/ensureUsdSavingsCovered\(updated\)/);
 assert.match(app,/savings: trip.savings.filter\(\(row\) => row.id !== id\)/);
});
````````

### SOURCE: `trip-backup.js`

Source Git blob: `1ba7f7e605710d41213693d4c7cd38b3cd4b9b15` · 19136 original UTF-8 bytes.

````````javascript
"use strict";

/*
 * Explicit full-account trip backup / restore.
 *
 * Backups belong to the logged-in Supabase account, are downloaded locally,
 * and include savings, travel comparisons, checklist, and notes.
 * Restores are create-only: existing trip IDs are never overwritten/deleted.
 */
(() => {
  const panel = document.getElementById("tripBackupPanel");
  const exportBtn = document.getElementById("exportTripsBtn");
  const importInput = document.getElementById("importTripsFile");
  const restoreBtn = document.getElementById("restoreTripsBtn");
  const preview = document.getElementById("tripBackupPreview");
  const message = document.getElementById("tripBackupMessage");
  const approval = document.getElementById("approveTripRestore");
  if (!panel || !exportBtn || !importInput || !restoreBtn || !preview ||
      !message || !approval) return;

  const FORMAT = "voyafundra-trip-backup-v2";
  const LEGACY_FORMAT = "voyafundra-trip-backup-v1";
  const MAX_FILE_BYTES = 12 * 1024 * 1024;
  const MAX_RECORDS = 1000;
  const MAX_TRIPS = 120;
  let restoring = false;
  let candidate = null;

  const text = (value, max = 500) => {
    if (typeof value !== "string" || value.length > max) {
      throw new Error("Backup contains an invalid text field.");
    }
    return value;
  };
  const optionalText = (value, max) => text(value ?? "", max);
  const number = (value, max = 1e10) => {
    const n = Number(value);
    if (!Number.isFinite(n) || n < 0 || n > max) {
      throw new Error("Backup contains an invalid amount.");
    }
    return n;
  };
  const validId = (value) => typeof value === "string" &&
    /^[A-Za-z0-9_.-]{1,150}$/.test(value);
  const safeDate = (value) => {
    if (value === "" || value == null) return "";
    if (!window.voyafundraInsights?.dateUTC(value)) {
      throw new Error("Backup contains an invalid date.");
    }
    return value;
  };

  function validateTrip(t) {
    if (!t || typeof t !== "object" || Array.isArray(t) ||
        !validId(t.id)) throw new Error("Invalid trip record in backup.");
    const people = (Array.isArray(t.people) ? t.people : []).map((p) => {
      if (!p || !validId(p.id)) throw new Error("Invalid saver ID.");
      return {
        id: p.id,
        name: text(p.name, 120),
        monthlyTarget: number(p.monthlyTarget ?? 0),
      };
    });
    if (people.length > 30) throw new Error("Too many savers.");
    const options = (Array.isArray(t.options) ? t.options : []).map((option) => {
      if (!option || !validId(option.id)) throw new Error("Invalid travel option.");
      return {
        id: option.id, name: text(option.name, 200),
        ticket: number(option.ticket ?? 0), dollars: number(option.dollars ?? 0),
        rate: number(option.rate ?? 0), stay: number(option.stay ?? 0),
        other: number(option.other ?? 0),
      };
    });
    if (options.length > 150) throw new Error("Too many travel options.");
    const savings = (Array.isArray(t.savings) ? t.savings : []).map((row) => {
      if (!row || !validId(row.id)) throw new Error("Invalid savings entry.");
      const contributions = Object.create(null);
      if (row.contributions && typeof row.contributions === "object") {
        for (const [personId, contribution] of Object.entries(row.contributions)) {
          if (!validId(personId) || !contribution || typeof contribution !== "object") {
            throw new Error("Invalid savings contribution.");
          }
          contributions[personId] = {
            planned: number(contribution.planned ?? 0),
            saved: number(contribution.saved ?? 0),
          };
        }
      }
      return {
        id: row.id, month: text(row.month, 35), contributions,
        // Preserve legacy savings in older exports.
        planA: number(row.planA ?? 0), savedA: number(row.savedA ?? 0),
        planB: number(row.planB ?? 0), savedB: number(row.savedB ?? 0),
      };
    });
    if (savings.length > 120) throw new Error("Too many savings entries.");
    const usdPurchases = (Array.isArray(t.usdPurchases) ? t.usdPurchases : [])
      .map((purchase) => {
        if(!purchase || !validId(purchase.id)) {
          throw new Error("Invalid USD savings purchase ID.");
        }
        if(!window.voyafundraV2Core?.usdPurchaseInput) {
          throw new Error("USD savings validation is unavailable.");
        }
        const parsed=window.voyafundraV2Core.usdPurchaseInput(purchase);
        if(!Number.isFinite(Number(purchase.mvrCost)) ||
           Math.abs(Number(purchase.mvrCost)-parsed.mvrCost)>0.005) {
          throw new Error("Backup USD purchase MVR cost does not match its saved rate.");
        }
        return {id:purchase.id,...parsed};
      });
    if (usdPurchases.length > 250 ||
        new Set(usdPurchases.map(item => item.id)).size !== usdPurchases.length) {
      throw new Error("Backup has too many or duplicate USD purchases.");
    }
    const checklist = (Array.isArray(t.checklist) ? t.checklist : []).map((item) => {
      if (!item || !validId(item.id)) throw new Error("Invalid checklist item.");
      return {
        id: item.id, title: text(item.title, 160),
        done: item.done === true, dueDate: safeDate(item.dueDate ?? ""),
        category: optionalText(item.category, 60) || "Preparation",
        priority: ["Low","Normal","High"].includes(item.priority)
          ? item.priority : "Normal",
      };
    });
    if (checklist.length > 100) throw new Error("Too many checklist tasks.");
    const status = t.status ?? "Planning";
    if (!["Planning", "Upcoming", "Completed"].includes(status)) {
      throw new Error("Invalid trip status.");
    }
    const monthCount = Number(t.monthCount ?? 0);
    if (!Number.isInteger(monthCount) || monthCount < 0 || monthCount > 60) {
      throw new Error("Invalid savings month count.");
    }
    const startMonth = t.startMonth ?? "";
    if (startMonth && !/^\d{4}-(0[1-9]|1[0-2])$/.test(startMonth)) {
      throw new Error("Invalid starting month.");
    }
    const categorySource = t.budgetCategories ?? {};
    if (!categorySource || typeof categorySource !== "object" ||
        Array.isArray(categorySource) ||
        Object.keys(categorySource).length > 40) {
      throw new Error("Invalid budget categories.");
    }
    const budgetCategories = Object.create(null);
    for (const [category, allocation] of Object.entries(categorySource)) {
      if (!text(category,70)) throw new Error("Empty budget category.");
      budgetCategories[category] = number(allocation);
    }
    const checkedUsdWallet=window.voyafundraV2Core?.ensureUsdSavingsCovered({
      ...t, people, savings, usdPurchases
    });
    if(!checkedUsdWallet)throw new Error("Could not validate USD savings in backup.");
    return {
      id: t.id,
      name: text(t.name, 160),
      destination: text(t.destination, 250),
      budget: number(t.budget ?? 0),
      status,
      departure: safeDate(t.departure),
      returnDate: safeDate(t.returnDate),
      startMonth,
      monthCount,
      notes: optionalText(t.notes, 4000),
      createdAt: optionalText(t.createdAt, 60),
      people, options, savings, checklist, budgetCategories, usdPurchases,
      schemaVersion: 2,
      personA: optionalText(t.personA, 120),
      personB: optionalText(t.personB, 120),
    };
  }


  function validateExpense(item) {
    if (!item || !validId(item.id) || !validId(item.trip_id)) {
      throw new Error("Invalid expense record.");
    }
    const safe = window.voyafundraV2Core?.expenseInput(item);
    if (!safe) throw new Error("Expense parser unavailable.");
    if (Math.abs(Number(item.amount_mvr)-safe.amount_mvr)>0.01) {
      throw new Error("Expense currency conversion is inconsistent.");
    }
    return {id:item.id, trip_id:item.trip_id, ...safe};
  }
  function validatePlan(item) {
    if (!item || !validId(item.id) || !validId(item.trip_id)) {
      throw new Error("Invalid itinerary record.");
    }
    const safe = window.voyafundraV2Core?.itineraryInput(item);
    if (!safe) throw new Error("Itinerary parser unavailable.");
    return {id:item.id, trip_id:item.trip_id, ...safe};
  }

  function parseBackup(raw, userId) {
    if (typeof raw !== "string" || raw.length > MAX_FILE_BYTES) {
      throw new Error("Backup file exceeds the allowed size.");
    }
    let parsed;
    try { parsed = JSON.parse(raw); }
    catch { throw new Error("The selected file is not valid JSON."); }
    const legacy=parsed?.format===LEGACY_FORMAT;
    if (!parsed || (!legacy && parsed.format!==FORMAT) ||
        !validId(parsed.account_id) || parsed.account_id!==userId ||
        !Array.isArray(parsed.trips) || parsed.trips.length>MAX_TRIPS) {
      throw new Error("This is not a supported backup for the signed-in account.");
    }
    if (!legacy && (!Array.isArray(parsed.expenses) ||
        !Array.isArray(parsed.plan_items) ||
        parsed.expenses.length>MAX_RECORDS ||
        parsed.plan_items.length>MAX_RECORDS)) {
      throw new Error("Invalid version 2 records or size.");
    }
    const tripList=parsed.trips.map(validateTrip);
    const expenses=(legacy?[]:parsed.expenses).map(validateExpense);
    const plan_items=(legacy?[]:parsed.plan_items).map(validatePlan);
    for (const records of [tripList,expenses,plan_items]) {
      const ids=records.map(item=>item.id);
      if (new Set(ids).size!==ids.length) {
        throw new Error("Backup contains duplicate record IDs.");
      }
    }
    return {
      format:parsed.format,account_id:parsed.account_id,
      trips:tripList,expenses,plan_items
    };
  }

  function readyForTransfer() {
    if (!cloudReady || !cloudUserId || cloudWritesPending > 0 ||
        cloudSaveError || cloudUnsavedTripIds.size ||
        cloudRecoveryPendingDrafts.length || cloudRecoveryReadError ||
        window.voyafundraV2?.status?.().unconfirmed || restoring) {
      throw new Error("Resolve all pending, failed, or recovered trip edits first.");
    }
    if (!document.getElementById("modalLayer")?.classList.contains("hidden")) {
      throw new Error("Close the trip editor before backing up or restoring.");
    }
  }

  const download = (payload, filename) => {
    const url = URL.createObjectURL(new Blob([JSON.stringify(payload, null, 2)], {
      type: "application/json",
    }));
    const a = document.createElement("a");
    a.download = filename;
    a.href = url;
    document.body.appendChild(a);
    a.click();
    a.remove();
    setTimeout(() => URL.revokeObjectURL(url), 20000);
  };

  async function verifyAccount(expectedUser) {
    const { data, error } = await supabaseClient.auth.getUser();
    if (error || !data?.user || data.user.id !== expectedUser) {
      throw new Error("Account changed while preparing the backup.");
    }
  }

  async function exportAll() {
    readyForTransfer();
    exportBtn.disabled = true;
    message.textContent = "Verifying your account and exporting saved cloud trips...";
    try {
      const userId = cloudUserId;
      const epoch = cloudEpoch;
      await verifyAccount(userId);
      // Read independently from Supabase, never export stale dashboard caches.
      const [tripResult,expenseResult,planResult]=await Promise.all([
        supabaseClient.from("trips").select("id, trip_data")
          .eq("user_id",userId).order("created_at",{ascending:false}),
        supabaseClient.from("trip_expenses").select("*")
          .eq("user_id",userId).order("expense_date",{ascending:false}),
        supabaseClient.from("trip_plan_items").select("*")
          .eq("user_id",userId).order("start_date",{ascending:true}),
      ]);
      if (tripResult.error || expenseResult.error || planResult.error) {
        throw tripResult.error||expenseResult.error||planResult.error;
      }
      if (epoch !== cloudEpoch || cloudUserId !== userId) {
        throw new Error("Account changed during export.");
      }
      const saved=(tripResult.data||[]).map(row=>validateTrip({
        ...row.trip_data,id:row.id
      }));
      const expenses=(expenseResult.data||[]).map(validateExpense);
      const plan_items=(planResult.data||[]).map(validatePlan);
      if(saved.length>MAX_TRIPS||expenses.length>MAX_RECORDS||
        plan_items.length>MAX_RECORDS)throw Error("Backup exceeds record limits.");
      download({
        format:FORMAT,created_at:new Date().toISOString(),
        account_id:userId,trips:saved,expenses,plan_items
      },"voyafundra-complete-backup-"+new Date().toISOString().slice(0,10)+".json");
      message.textContent = "Backup download requested. Keep the file private.";
    } catch (error) {
      message.textContent = "Export failed: " + (error.message || String(error));
    } finally {
      exportBtn.disabled = false;
    }
  }

  function updatePreview() {
    if (!candidate) {
      preview.textContent="Choose a Voyafundra backup to preview its contents.";
      restoreBtn.disabled=true;
      return;
    }
    const currentTrips=new Set(trips.map(x=>x.id));
    const v2=window.voyafundraV2?.exportRows?.()||{expenses:[],plan_items:[]};
    const expenseKeys=new Set(v2.expenses.map(x=>x.trip_id+"|"+x.id));
    const planKeys=new Set(v2.plan_items.map(x=>x.trip_id+"|"+x.id));
    const missingTrip=candidate.trips.filter(x=>!currentTrips.has(x.id));
    const missingExpense=candidate.expenses.filter(x=>!expenseKeys.has(x.trip_id+"|"+x.id));
    const missingPlan=candidate.plan_items.filter(x=>!planKeys.has(x.trip_id+"|"+x.id));
    preview.textContent =
      candidate.format+" backup:\n"+
      candidate.trips.length+" trips ("+missingTrip.length+" possibly missing)\n"+
      candidate.expenses.length+" expense entries ("+missingExpense.length+" possibly missing)\n"+
      candidate.plan_items.length+" itinerary entries ("+missingPlan.length+" possibly missing)\n"+
      "Existing record IDs are never overwritten. Missing records are checked again on Supabase before restore.\n"+
      missingTrip.map(x=>"• "+x.name+" — "+x.destination).join("\n");
    restoreBtn.disabled=(!missingTrip.length&&!missingExpense.length&&
      !missingPlan.length)||!approval.checked||restoring;
  }

  async function readFile() {
    candidate = null;
    approval.checked = false;
    restoreBtn.disabled = true;
    const file = importInput.files?.[0];
    if (!file) return updatePreview();
    try {
      readyForTransfer();
      if (file.size > MAX_FILE_BYTES) throw new Error("Backup file is too large.");
      candidate = parseBackup(await file.text(), cloudUserId);
      updatePreview();
      message.textContent = "Preview ready. Nothing has been written.";
    } catch (error) {
      preview.textContent = "";
      message.textContent = "Cannot import: " + (error.message || String(error));
    }
  }

  async function restoreMissing() {
    if (!candidate || !approval.checked || restoring) return;
    readyForTransfer();
    const userId=cloudUserId;
    if(candidate.account_id!==userId)throw Error("Wrong account backup.");
    if(!window.confirm("Restore ONLY missing trips, expense entries and itinerary "+
      "records from this backup? Existing records will not be overwritten."))return;
    restoring=true;
    cloudWritesPending++;
    cloudWriteGeneration++;
    restoreBtn.disabled=true;
    const count={trips:0,expenses:0,plan_items:0};
    try{
      const epoch=cloudEpoch;
      await verifyAccount(userId);
      // Query current cloud IDs; this matters when another device has added
      // a record since the preview. Conflicting INSERTs fail safely.
      const [tripResult,expResult,planResult]=await Promise.all([
        supabaseClient.from("trips").select("id").eq("user_id",userId),
        supabaseClient.from("trip_expenses").select("id,trip_id").eq("user_id",userId),
        supabaseClient.from("trip_plan_items").select("id,trip_id").eq("user_id",userId)
      ]);
      if(tripResult.error||expResult.error||planResult.error)
        throw tripResult.error||expResult.error||planResult.error;
      if(epoch!==cloudEpoch||cloudUserId!==userId)
        throw Error("Account changed during restore.");
      const tripIds=new Set((tripResult.data||[]).map(x=>x.id));
      const expIds=new Set((expResult.data||[]).map(x=>x.trip_id+"|"+x.id));
      const planIds=new Set((planResult.data||[]).map(x=>x.trip_id+"|"+x.id));

      for(const trip of candidate.trips){
        if(tripIds.has(trip.id))continue;
        if(epoch!==cloudEpoch||cloudUserId!==userId)
          throw Error("Account changed during restore.");
        const {data,error}=await supabaseClient.from("trips").insert({
          id:trip.id,user_id:userId,trip_data:trip
        }).select("id,updated_at,revision");
        if(error)throw error;
        if(!data||data.length!==1)throw Error("Trip insertion not confirmed.");
        tripIds.add(trip.id);
        cloudTripVersions.set(trip.id,data[0].updated_at);
        cloudTripRevisions.set(trip.id,data[0].revision);
        trips.unshift(trip);count.trips++;
      }
      for(const [table,records,known,kind] of [
        ["trip_expenses",candidate.expenses,expIds,"expenses"],
        ["trip_plan_items",candidate.plan_items,planIds,"plan_items"]
      ]){
        for(const record of records){
          const key=record.trip_id+"|"+record.id;
          if(known.has(key))continue;
          if(!tripIds.has(record.trip_id)) {
            throw Error("Backup contains a record without a valid parent trip.");
          }
          if(epoch!==cloudEpoch||cloudUserId!==userId)
            throw Error("Account changed during restore.");
          const {data,error}=await supabaseClient.from(table).insert({
            ...record,user_id:userId
          }).select("id");
          if(error)throw error;
          if(!data||data.length!==1)throw Error("Record insertion not confirmed.");
          known.add(key);count[kind]++;
        }
      }
      await window.voyafundraV2?.reload?.();
      render();
      message.textContent="Restore confirmed: "+count.trips+" trips, "+
        count.expenses+" expenses, "+count.plan_items+
        " itinerary entries. Existing records were not overwritten.";
      candidate=null;importInput.value="";approval.checked=false;
    }catch(error){
      message.textContent="Partial restore: "+count.trips+" trips, "+
        count.expenses+" expenses and "+count.plan_items+
        " itinerary entries inserted before an error: "+(error.message||String(error))+
        ". No existing records were overwritten. Verify cloud status before retrying.";
      await window.voyafundraV2?.reload?.();
    }finally{
      restoring=false;
      cloudWritesPending=Math.max(0,cloudWritesPending-1);
      updatePreview();
    }
  }

  exportBtn.addEventListener("click", () => void exportAll());
  importInput.addEventListener("change", () => void readFile());
  approval.addEventListener("change", updatePreview);
  restoreBtn.addEventListener("click", () => void restoreMissing().catch((error) => {
    message.textContent = "Restore cancelled: " + (error.message || String(error));
  }));
  window.voyafundraBackup = {
    parseBackup, validateTrip,
    isBusy: () => restoring,
  };
})();
````````

### SOURCE: `trip-calendar.css`

Source Git blob: `ee88b18a3b3286455063ac0e805e9efb19ac0443` · 3719 original UTF-8 bytes.

````````css
/* Voyafundra's native-looking, fully theme-aware trip date / month calendar.
   Uses existing light/dark variables instead of introducing a new palette. */
.vf-calendar { width: 100%; min-width: 0; }
.vf-calendar-trigger {
  width: 100%;
  min-height: 46px;
  padding: 10px 12px;
  display: flex;
  align-items: center;
  gap: 10px;
  text-align: left;
  border: 1px solid var(--border-strong);
  border-radius: 9px;
  background: var(--input-bg);
  color: var(--text);
  font-size: 14px;
  cursor: pointer;
}
.vf-calendar-trigger > svg { width: 19px; height: 19px; flex: none; }
.vf-calendar-trigger > svg:first-child { color: var(--primary); }
.vf-calendar-trigger > svg:last-child { color: var(--text-secondary); width: 15px; height: 15px; }
.vf-calendar-trigger .vf-calendar-label { flex: 1; min-width: 0; overflow-wrap: anywhere; }
.vf-calendar-trigger[aria-expanded="true"] {
  border-color: var(--primary);
  box-shadow: 0 0 0 2px var(--border-strong);
}
.vf-calendar-panel {
  width: 100%;
  min-width: 0;
  margin-top: 8px;
  padding: 10px;
  background: var(--surface);
  color: var(--text);
  border: 1px solid var(--border-strong);
  border-radius: 12px;
  box-shadow: var(--shadow);
}
.vf-calendar-panel[hidden] { display: none !important; }
.vf-calendar-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 7px;
  background: var(--surface-alt);
  border-radius: 9px;
  padding: 5px 6px;
  font-size: 13px;
}
.vf-calendar-header strong { text-align: center; min-width: 0; }
.vf-calendar-arrow {
  width: 36px; height: 36px; flex: none;
  border: 0; border-radius: 8px;
  color: var(--text);
  background: transparent;
  font-size: 28px; line-height: 1;
}
.vf-calendar-arrow:hover, .vf-calendar-arrow:focus-visible { background: var(--surface-hover); }
.vf-calendar-weekdays, .vf-calendar-days {
  display: grid;
  grid-template-columns: repeat(7, minmax(0, 1fr));
  gap: 3px;
}
.vf-calendar-weekdays { margin-top: 9px; text-align: center; }
.vf-calendar-weekdays span {
  color: var(--text-secondary);
  font-size: 10px;
  font-weight: 750;
  padding: 5px 0;
}
.vf-calendar-days { margin-top: 5px; }
.vf-calendar-day, .vf-calendar-month {
  display: grid;
  place-items: center;
  min-width: 0; width: 100%;
  min-height: 36px;
  padding: 3px 0;
  border: 1px solid transparent;
  border-radius: 8px;
  background: transparent;
  color: var(--text);
  font-size: 12px;
  font-weight: 650;
  touch-action: manipulation;
}
.vf-calendar-day:hover, .vf-calendar-month:hover { background: var(--surface-hover); }
.vf-calendar-day.is-today:not(.is-selected),
.vf-calendar-month.is-today:not(.is-selected) { border-color: var(--primary); }
.vf-calendar-day.is-selected, .vf-calendar-month.is-selected {
  background: var(--primary);
  color: #fff;
  border-color: var(--primary);
}
.vf-calendar-months {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 7px;
  margin-top: 12px;
}
.vf-calendar-month { min-height: 42px; }
.vf-calendar-footer { display: flex; justify-content: space-between; gap: 8px; margin-top: 12px; }
.vf-calendar-footer button {
  min-height: 36px;
  padding: 7px 12px;
  border: 1px solid var(--border-strong);
  border-radius: 8px;
  background: var(--surface-alt);
  color: var(--text);
  font-size: 12px;
  font-weight: 700;
}
.vf-calendar-footer button:hover { background: var(--surface-hover); }
@media (max-width: 700px) {
  .vf-calendar-trigger { min-height: 46px; font-size: 16px; }
  .vf-calendar-panel { padding: 10px; }
  .vf-calendar-day { min-height: 42px; font-size: 13px; }
  .vf-calendar-month { min-height: 44px; font-size: 14px; }
  .modal .close-btn { flex: 0 0 auto; min-width: 44px; min-height: 44px; }
}
````````

### SOURCE: `trip-calendar.js`

Source Git blob: `f5a38d2657506f0edeac0fb129a7b0322dbfaa2c` · 11573 original UTF-8 bytes.

````````javascript
"use strict";

/* Voyafundra trip-form calendar.
   Theme-aware in-page date/month selection, without a third-party CDN.
   The original ISO form field names and values remain unchanged. */
(() => {
  const pad = (value) => String(value).padStart(2, "0");
  const datePattern = /^(\d{4})-(0[1-9]|1[0-2])-(0[1-9]|[12]\d|3[01])$/;
  const monthPattern = /^(\d{4})-(0[1-9]|1[0-2])$/;
  const monthNames = ["January", "February", "March", "April", "May", "June",
    "July", "August", "September", "October", "November", "December"];
  const weekdays = ["Mon", "Tue", "Wed", "Thu", "Fri", "Sat", "Sun"];
  let opened = null;

  function daysInMonth(year, monthIndex) {
    return new Date(year, monthIndex + 1, 0).getDate();
  }

  function parseDate(value) {
    const match = datePattern.exec(value || "");
    if (!match) return null;
    const year = Number(match[1]);
    const month = Number(match[2]) - 1;
    const day = Number(match[3]);
    if (year < 100 || year > 9999 || day > daysInMonth(year, month)) return null;
    return { year, month, day };
  }

  function parseMonth(value) {
    const match = monthPattern.exec(value || "");
    if (!match) return null;
    const year = Number(match[1]);
    if (year < 100 || year > 9999) return null;
    return { year, month: Number(match[2]) - 1 };
  }

  function shiftMonth(year, month, delta) {
    const total = year * 12 + month + delta;
    return { year: Math.floor(total / 12), month: ((total % 12) + 12) % 12 };
  }

  function mondayIndex(year, month, day) {
    return (new Date(year, month, day).getDay() + 6) % 7;
  }

  function dateLabel(value, kind) {
    if (!value) return kind === "month" ? "Choose a month" : "Choose a date";
    const parsed = kind === "month" ? parseMonth(value) : parseDate(value);
    if (!parsed) return kind === "month" ? "Choose a month" : "Choose a date";
    if (kind === "month") return monthNames[parsed.month] + " " + parsed.year;
    return parsed.day + " " + monthNames[parsed.month].slice(0, 3) +
      " " + parsed.year;
  }

  function closeAll() {
    if (!opened) return;
    opened.close(false);
    opened = null;
  }

  function mount(form) {
    if (!form) return;
    closeAll();
    form.querySelectorAll('input[type="date"], input[type="month"]').forEach((input) => {
      const kind = input.type;
      const field = input.closest(".field");
      if (!field || input.dataset.voyafundraCalendar) return;
      const label = field.querySelector("label");
      const accessibleName = label?.textContent?.trim() ||
        (kind === "month" ? "Month" : "Date");
      const key = input.id;
      input.dataset.voyafundraCalendar = kind;
      // The original input remains the source of truth for FormData.
      // Trip dates and savings start month are optional in the existing form.
      input.type = "hidden";
      input.hidden = true;

      const root = document.createElement("div");
      root.className = "vf-calendar";
      const trigger = document.createElement("button");
      trigger.type = "button";
      trigger.id = key + "-picker";
      trigger.className = "vf-calendar-trigger";
      trigger.setAttribute("aria-haspopup", "dialog");
      trigger.setAttribute("aria-expanded", "false");
      trigger.innerHTML =
        '<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" ' +
        'stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" ' +
        'aria-hidden="true"><rect x="3" y="5" width="18" height="16" rx="2"/>' +
        '<path d="M7 3v4M17 3v4M3 10h18"/></svg>' +
        '<span class="vf-calendar-label"></span>' +
        '<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" ' +
        'stroke-width="2" aria-hidden="true"><path d="m6 9 6 6 6-6"/></svg>';
      const panel = document.createElement("div");
      panel.className = "vf-calendar-panel";
      panel.id = key + "-calendar";
      panel.hidden = true;
      panel.setAttribute("role", "group");
      panel.setAttribute("aria-label", accessibleName + " calendar");
      trigger.setAttribute("aria-controls", panel.id);
      root.append(trigger, panel);
      input.after(root);
      if (label) label.htmlFor = trigger.id;

      const now = new Date();
      const initial = (kind === "month" ? parseMonth(input.value) : parseDate(input.value)) ||
        { year: now.getFullYear(), month: now.getMonth() };
      let year = initial.year;
      let month = initial.month;

      function syncLabel() {
        const text = dateLabel(input.value, kind);
        trigger.querySelector(".vf-calendar-label").textContent = text;
        trigger.setAttribute("aria-label", accessibleName + ": " + text);
      }

      function choose(value) {
        input.value = value;
        input.dispatchEvent(new Event("input", { bubbles: true }));
        input.dispatchEvent(new Event("change", { bubbles: true }));
        syncLabel();
        close(true);
      }

      function render() {
        if (year < 100 || year > 9999) return;
        const heading = kind === "date" ?
          monthNames[month] + " " + year : String(year);
        let tiles = "";
        const selected = kind === "month" ? parseMonth(input.value) : parseDate(input.value);
        const today = new Date();

        if (kind === "date") {
          const emptyCount = mondayIndex(year, month, 1);
          for (let i = 0; i < emptyCount; i += 1) {
            tiles += '<span class="vf-calendar-empty" aria-hidden="true"></span>';
          }
          for (let day = 1; day <= daysInMonth(year, month); day += 1) {
            const chosen = !!selected && selected.year === year &&
              selected.month === month && selected.day === day;
            const current = today.getFullYear() === year &&
              today.getMonth() === month && today.getDate() === day;
            const value = year + "-" + pad(month + 1) + "-" + pad(day);
            tiles += '<button type="button" class="vf-calendar-day' +
              (chosen ? ' is-selected' : '') + (current ? ' is-today' : '') +
              '" data-vf-date="' + value + '" aria-label="' + day + ' ' +
              monthNames[month] + ' ' + year + '" aria-pressed="' + chosen + '"' +
              (current ? ' aria-current="date"' : '') + '>' + day + '</button>';
          }
        } else {
          for (let index = 0; index < 12; index += 1) {
            const chosen = !!selected && selected.year === year &&
              selected.month === index;
            const current = today.getFullYear() === year &&
              today.getMonth() === index;
            tiles += '<button type="button" class="vf-calendar-month' +
              (chosen ? ' is-selected' : '') + (current ? ' is-today' : '') +
              '" data-vf-month="' + year + '-' + pad(index + 1) +
              '" aria-pressed="' + chosen + '">' + monthNames[index].slice(0, 3) +
              '</button>';
          }
        }

        const weekdayRow = kind === "date" ?
          '<div class="vf-calendar-weekdays" aria-hidden="true">' +
          weekdays.map((day) => '<span>' + day + '</span>').join("") + '</div>' : "";
        panel.innerHTML =
          '<div class="vf-calendar-header">' +
          '<button type="button" class="vf-calendar-arrow" data-vf-step="-1" ' +
          'aria-label="Previous ' + (kind === "date" ? 'month' : 'year') + '">‹</button>' +
          '<strong>' + heading + '</strong>' +
          '<button type="button" class="vf-calendar-arrow" data-vf-step="1" ' +
          'aria-label="Next ' + (kind === "date" ? 'month' : 'year') + '">›</button>' +
          '</div>' + weekdayRow +
          '<div class="' + (kind === "date" ? 'vf-calendar-days' : 'vf-calendar-months') +
          '">' + tiles + '</div>' +
          '<div class="vf-calendar-footer">' +
          '<button type="button" data-vf-today>Today</button>' +
          '<button type="button" data-vf-clear>Clear</button></div>';
      }

      function close(restoreFocus) {
        panel.hidden = true;
        trigger.setAttribute("aria-expanded", "false");
        if (opened?.panel === panel) opened = null;
        if (restoreFocus && trigger.isConnected) trigger.focus({ preventScroll: true });
      }

      function open() {
        closeAll();
        const selected = kind === "month" ? parseMonth(input.value) : parseDate(input.value);
        if (selected) { year = selected.year; month = selected.month; }
        render();
        panel.hidden = false;
        trigger.setAttribute("aria-expanded", "true");
        opened = { root, panel, close };
        // Scrolling stays inside the trip modal on iPhone.
        requestAnimationFrame(() => {
          if (panel.hidden || !panel.isConnected) return;
          const modal = panel.closest(".modal");
          if (!modal) return;
          const bottom = panel.getBoundingClientRect().bottom;
          const available = modal.getBoundingClientRect().bottom - 24;
          if (bottom > available) modal.scrollTop += bottom - available + 12;
        });
      }

      trigger.addEventListener("click", () => {
        if (panel.hidden) open();
        else close(false);
      });

      panel.addEventListener("click", (event) => {
        const button = event.target.closest("button");
        if (!button || !panel.contains(button)) return;
        if (button.hasAttribute("data-vf-step")) {
          const step = Number(button.dataset.vfStep);
          if (kind === "date") {
            const next = shiftMonth(year, month, step);
            year = next.year;
            month = next.month;
          } else {
            year += step;
          }
          render();
          // Keep keyboard focus inside the calendar after changing months.
          panel.querySelector('[data-vf-step="' + step + '"]')?.focus();
        } else if (button.hasAttribute("data-vf-date")) {
          choose(button.dataset.vfDate);
        } else if (button.hasAttribute("data-vf-month")) {
          choose(button.dataset.vfMonth);
        } else if (button.hasAttribute("data-vf-today")) {
          const date = new Date();
          choose(date.getFullYear() + "-" + pad(date.getMonth() + 1) +
            (kind === "date" ? "-" + pad(date.getDate()) : ""));
        } else if (button.hasAttribute("data-vf-clear")) {
          choose("");
        }
      });

      panel.addEventListener("keydown", (event) => {
        const keyMoves = { ArrowLeft: -1, ArrowRight: 1, ArrowUp: -7, ArrowDown: 7 };
        const focused = event.target.closest("button[data-vf-date]");
        if (!focused || !Object.prototype.hasOwnProperty.call(keyMoves, event.key)) return;
        const day = Number(focused.dataset.vfDate.slice(-2));
        const next = Math.max(1, Math.min(daysInMonth(year, month), day + keyMoves[event.key]));
        const nextValue = year + "-" + pad(month + 1) + "-" + pad(next);
        panel.querySelector('[data-vf-date="' + nextValue + '"]')?.focus();
        event.preventDefault();
      });

      syncLabel();
    });
  }

  document.addEventListener("pointerdown", (event) => {
    if (opened && !opened.root.contains(event.target)) closeAll();
  });

  document.addEventListener("keydown", (event) => {
    if (event.key === "Escape" && opened) {
      event.preventDefault();
      event.stopImmediatePropagation();
      const current = opened;
      current.close(true);
    }
  }, true);

  window.voyafundraCalendar = {
    mount,
    closeAll,
    // Small pure helpers used by automated tests.
    utils: { daysInMonth, parseDate, parseMonth, shiftMonth, mondayIndex, dateLabel },
  };
})();
````````

### SOURCE: `trip-features.css`

Source Git blob: `357b50b3a37d47576863ac4bdce6666ca4151f37` · 6088 original UTF-8 bytes.

````````css
/* Voyafundra additions: insights, checklist, and private trip backups.
   Respect existing light/dark theme tokens and iPhone safe areas. */
.trip-countdown {
  display: inline-flex;
  gap: 6px;
  align-items: center;
  color: var(--primary);
  background: var(--surface-alt);
  border: 1px solid var(--border);
  border-radius: 9px;
  font-size: 12px;
  font-weight: 750;
  padding: 6px 10px;
  margin-top: 10px;
  max-width: 100%;
  overflow-wrap: anywhere;
}
.trip-countdown.is-past { color: var(--text-secondary); }
.insights-panel .panel-head { margin-bottom: 14px; }
.insights-grid {
  display: grid;
  grid-template-columns: repeat(3, minmax(0,1fr));
  gap: 12px;
  margin: 16px 0;
}
.insight-metric {
  padding: 14px;
  background: var(--surface-alt);
  border: 1px solid var(--border);
  border-radius: 12px;
  min-width: 0;
}
.insight-metric .insight-label { color: var(--text-secondary); font-size: 12px; font-weight: 700; }
.insight-metric strong {
  display: block;
  margin: 8px 0 4px;
  font-size: clamp(17px, 2vw, 24px);
  overflow-wrap: anywhere;
}
.insight-metric small { color: var(--text-secondary); font-size: 11px; line-height: 1.4; }
.insight-comment {
  padding: 12px 14px;
  background: var(--surface-alt);
  border-left: 3px solid var(--primary);
  border-radius: 10px;
  color: var(--text-secondary);
  font-size: 13px;
  line-height: 1.5;
  margin: 12px 0;
}
.insight-comment.overspent { border-left-color: var(--negative); }
.insight-separator { border: 0; border-top: 1px solid var(--border); margin: 21px 0; }
.insight-subheading { font-size: 14px; font-weight: 800; margin: 0 0 10px; }
.savings-bars { display: grid; gap: 12px; margin: 10px 0; }
.savings-bar-row { min-width: 0; display: grid; grid-template-columns: minmax(70px, .7fr) minmax(0,2fr) minmax(95px,1fr); gap: 10px; align-items: center; }
.savings-bar-row strong { font-size: 12px; }
.savings-bar-row small { font-size: 11px; color: var(--text-secondary); text-align: right; }
.savings-track { background: var(--progress-bg); border-radius: 999px; min-height: 12px; overflow: hidden; }
.savings-fill { height: 12px; border-radius: 999px; background: var(--primary); }
.savings-fill.is-over { background: var(--positive); }
.travel-breakdown { display: grid; grid-template-columns: repeat(4,minmax(0,1fr)); gap: 10px; }
.travel-breakdown > div {
  padding: 11px; background: var(--surface-alt); border: 1px solid var(--border);
  border-radius: 10px; min-width: 0;
}
.travel-breakdown strong { font-size: 13px; display: block; overflow-wrap: anywhere; }
.travel-breakdown small { color: var(--text-secondary); font-size: 11px; display: block; margin-top: 5px; }
.trip-checklist-panel .panel-head { gap: 12px; }
.checklist-summary { font-size: 12px; color: var(--text-secondary); margin: 8px 0 14px; }
.checklist-list { list-style: none; margin: 0; padding: 0; display: grid; gap: 9px; }
.checklist-item { background: var(--surface-alt); border: 1px solid var(--border); border-radius: 12px; padding: 10px 12px; display: flex; align-items: center; gap: 12px; min-width: 0; }
.checklist-toggle {
  min-width: 38px; min-height: 38px; width: 38px; height: 38px; border: 1px solid var(--border-strong);
  border-radius: 11px; background: var(--input-bg); color: var(--text); font-size: 18px;
  display: inline-flex; align-items: center; justify-content: center; flex: none; cursor: pointer;
}
.checklist-toggle[aria-pressed="true"] { background: var(--primary); color: #fff; border-color: var(--primary); }
.checklist-task-copy { flex: 1 1 0; min-width: 0; overflow-wrap: anywhere; }
.checklist-task-copy strong { font-size: 13px; display: block; }
.checklist-task-copy small { font-size: 11px; color: var(--text-secondary); }
.checklist-item.is-done .checklist-task-copy strong { text-decoration: line-through; opacity: .7; }
.checklist-item .inline-actions { flex: none; gap: 5px; }
.checklist-item .inline-actions .btn-link { min-height: 38px; padding: 6px; font-size: 12px; }
.checklist-actions { display: flex; gap: 9px; flex-wrap: wrap; }
.checklist-actions .btn { min-height: 42px; }
.checklist-empty { padding: 13px; background: var(--surface-alt); border-radius: 11px; font-size: 13px; color: var(--text-secondary); margin: 0 0 14px; }
.trip-backup-panel {
  margin: 0 0 16px;
  background: var(--surface);
  color: var(--text);
  border: 1px solid var(--border);
  border-radius: 12px;
  overflow: hidden;
}
.trip-backup-panel > summary {
  padding: 12px 16px;
  cursor: pointer;
  font-size: 13px;
  font-weight: 800;
  color: var(--text);
}
.trip-backup-panel[open] > summary { background: var(--surface-alt); }
.trip-backup-body { display: grid; gap: 13px; padding: 14px 16px 18px; font-size: 13px; }
.trip-backup-body p { line-height: 1.5; margin: 0; }
.trip-backup-body > .btn { justify-self: start; min-height: 43px; }
.trip-backup-body .field input { color: var(--text); background: var(--input-bg); border: 1px solid var(--border-strong); border-radius: 9px; padding: 10px; }
.trip-backup-preview { background: var(--surface-alt); border-radius: 10px; border: 1px solid var(--border); padding: 13px; font-family: inherit; font-size: 12px; white-space: pre-wrap; overflow-wrap: anywhere; max-height: 220px; overflow: auto; }
.trip-backup-body .cloud-recovery-confirm { font-size: 12px; }
#tripBackupMessage { font-weight: 700; color: var(--text-secondary); }
@media (max-width: 700px) {
  .insights-grid { grid-template-columns: repeat(2,minmax(0,1fr)); }
  .travel-breakdown { grid-template-columns: repeat(2,minmax(0,1fr)); }
  .savings-bar-row { grid-template-columns: minmax(65px, .7fr) minmax(0,2fr); }
  .savings-bar-row small { grid-column: 2; text-align: left; }
  .checklist-item { flex-wrap: wrap; }
  .checklist-item .inline-actions { width: 100%; justify-content: flex-end; }
  .checklist-task-copy { flex: 1 1 calc(100% - 54px); }
  .trip-backup-body > .btn { justify-self: stretch; }
}
@media (max-width: 380px) {
  .insights-grid { grid-template-columns: minmax(0,1fr); }
  .checklist-actions { flex-direction: column; }
  .checklist-actions .btn { width: 100%; }
}
````````

### SOURCE: `trip-features.js`

Source Git blob: `50eaf0d22942b186761fa2292c116706bb5f43cf` · 14631 original UTF-8 bytes.

````````javascript
"use strict";

/* Trip detail panels / checklist actions. Records live in the existing
 * per-trip JSON column and go through the same revision-guarded cloud save. */
(() => {
  const insights = () => window.voyafundraInsights;
  const CHECKLIST_TEMPLATES = Object.freeze({
    "General preparation": [
      "Check passport validity","Confirm accommodation",
      "Review travel insurance","Plan airport transfers","Prepare packing list"
    ],
    "International travel": [
      "Check passport validity","Review visa or entry requirements",
      "Confirm flights","Confirm accommodation","Arrange travel insurance",
      "Check destination health requirements","Prepare travel documents",
      "Plan airport transfers","Arrange mobile roaming or eSIM"
    ],
    "Weekend getaway": [
      "Confirm transport","Confirm accommodation","Check weather forecast",
      "Pack essentials","Arrange local transport","Check booking confirmations"
    ],
  });
  const h = (value) => String(value ?? "").replace(/[&<>"']/g, (ch) =>
    ({ "&": "&amp;", "<": "&lt;", ">": "&gt;", '"': "&quot;", "'": "&#39;" }[ch]));
  const mvr = (value) => "MVR " + Number(value || 0).toLocaleString("en-US", {
    minimumFractionDigits: 2, maximumFractionDigits: 2,
  });

  function cardCountdown(trip) {
    if (!trip?.departure || trip.status === "Completed") return "";
    const result = insights().countdown(trip.departure);
    if (result.phase === "unset") return "";
    return '<div class="trip-countdown' +
      (result.phase === "past" ? " is-past" : "") + '">' +
      '◷ ' + h(result.label) + '</div>';
  }

  function renderInsights(trip) {
    const math = insights();
    const forecast = math.savingsForecast(trip);
    const countdown = math.countdown(trip.departure);
    const cheapest = math.cheapestTravelOption(trip);
    const monthsLabel = forecast.remainingMonths === 1 ?
      "1 calendar month remaining" :
      forecast.remainingMonths + " calendar months remaining";
    let suggestion;
    if (forecast.remaining === 0) {
      suggestion = "Your recorded savings have reached the target.";
    } else if (forecast.monthlyNeeded === null) {
      suggestion = "Set a future departure date to calculate your required monthly savings.";
    } else if (forecast.onTrack) {
      suggestion = "Your planned monthly target covers the required monthly amount. " +
        "Actual contributions may still differ.";
    } else {
      suggestion = "Your planned monthly target is below the amount needed. " +
        "Consider adjusting contributions or your budget.";
    }

    const history = forecast.history.slice(-8);
    const historyHTML = history.length
      ? '<div class="savings-bars" aria-label="Planned and saved by month">' +
        history.map((row) => {
          const width = row.planned > 0 ?
            Math.min(100, row.saved / row.planned * 100) :
            (row.saved > 0 ? 100 : 0);
          const over = row.planned > 0 && row.saved >= row.planned;
          return '<div class="savings-bar-row">' +
            '<strong>' + h(row.month) + '</strong>' +
            '<div class="savings-track" role="img" aria-label="' +
            h(row.month + ": " + mvr(row.saved) + " saved against " +
              mvr(row.planned) + " planned") + '">' +
            '<div class="savings-fill' + (over ? ' is-over' : '') +
            '" style="width:' + width.toFixed(2) + '%"></div></div>' +
            '<small>' + h(mvr(row.saved)) + ' / ' + h(mvr(row.planned)) + '</small>' +
            '</div>';
        }).join("") + '</div>'
      : '<p class="insight-comment">Add savings entries to see month-by-month progress.</p>';
    const cheapestHTML = cheapest
      ? '<hr class="insight-separator">' +
        '<h3 class="insight-subheading">Lowest estimated travel option: ' +
        h(cheapest.name) + '</h3>' +
        '<div class="travel-breakdown">' +
        [
          ["Tickets", cheapest.ticket],
          ["Bank USD × exchange rate", cheapest.exchange],
          ["Accommodation", cheapest.stay],
          ["Extras", cheapest.extras],
        ].map(([name,value])=> '<div><strong>' + h(mvr(value)) +
            '</strong><small>' + h(name) + '</small></div>').join("") + '</div>' +
        '<p class="insight-comment' + (cheapest.overBudget ? ' overspent' : '') +
        '">Estimated option total: <strong>' + h(mvr(cheapest.total)) +
        '</strong> · ' + (cheapest.overBudget ? 'Over your trip budget by ' :
          'Trip budget remaining after this option: ') +
        '<strong>' + h(mvr(Math.abs(cheapest.budgetLeft))) +
        '</strong>. These are alternative travel estimates, not recorded spending.</p>'
      : '<p class="insight-comment">Add a flight/travel option to compare ' +
        'ticket, exchange, accommodation, and other estimated costs.</p>';

    return '<section class="panel insights-panel" aria-labelledby="tripInsightsHeading">' +
      '<div class="panel-head"><div>' +
      '<h2 id="tripInsightsHeading">Budget &amp; savings insights</h2>' +
      '<p>Estimated savings needed before departure</p></div></div>' +
      '<div class="trip-countdown' + (countdown.phase === "past" ? ' is-past' : '') +
      '" role="status">' + h(countdown.label) + '</div>' +
      '<div class="insights-grid">' +
      '<div class="insight-metric"><div class="insight-label">Still to save</div>' +
      '<strong>' + h(mvr(forecast.remaining)) + '</strong>' +
      '<small>Target minus recorded savings</small></div>' +
      '<div class="insight-metric"><div class="insight-label">Needed per month</div>' +
      '<strong>' + (forecast.monthlyNeeded === null ? '—' :
        h(mvr(forecast.monthlyNeeded))) + '</strong>' +
      '<small>' + (forecast.monthlyNeeded === null ?
        'Departure date required' : h(monthsLabel)) + '</small></div>' +
      '<div class="insight-metric"><div class="insight-label">Your monthly target</div>' +
      '<strong>' + h(mvr(forecast.monthlyTarget)) + '</strong>' +
      '<small>Combined target across savers</small></div></div>' +
      '<p class="insight-comment">' + h(suggestion) + '</p>' +
      '<hr class="insight-separator">' +
      '<h3 class="insight-subheading">Monthly planned vs. saved</h3>' +
      historyHTML + cheapestHTML + '</section>';
  }

  function renderChecklist(trip) {
    const list = Array.isArray(trip.checklist) ? trip.checklist : [];
    const summary = insights().checklistSummary(trip);
    const today = window.voyafundraV2Core?.localDate?.() || "";
    const prioritized = list.slice().sort((a,b) =>
      Number(!!a.done)-Number(!!b.done) ||
      String(a.dueDate || "9999-12-31").localeCompare(String(b.dueDate || "9999-12-31")) ||
      ({High:0,Normal:1,Low:2}[a.priority] ?? 1) -
      ({High:0,Normal:1,Low:2}[b.priority] ?? 1));
    const actions = '<div class="checklist-actions">' +
      '<button type="button" class="btn btn-primary btn-small" data-action="checklist-add">' +
      '+ Add task</button>' +
      '<button type="button" class="btn btn-outline btn-small" ' +
      'data-action="checklist-template">Use template</button>' +
      (!list.length ? '<button type="button" class="btn btn-outline btn-small" ' +
        'data-action="checklist-starter">Add starter checklist</button>' : '') +
      '</div>';
    const items = !list.length
      ? '<p class="checklist-empty">Keep your bookings and preparations in one place. ' +
        'Start with suggested tasks or add your own.</p>'
      : '<ul class="checklist-list">' +
        prioritized.map((item) => '<li class="checklist-item' +
          (item.done ? ' is-done' : '') +
          (!item.done && item.dueDate && item.dueDate < today ? ' vf2-overdue' : '') + '">' +
          '<button type="button" class="checklist-toggle" data-action="checklist-toggle" ' +
          'data-id="' + h(item.id) + '" aria-label="' +
          h((item.done ? 'Mark incomplete: ' : 'Mark complete: ') + item.title) +
          '" aria-pressed="' + (item.done ? 'true' : 'false') + '">' +
          (item.done ? '✓' : '') + '</button>' +
          '<div class="checklist-task-copy"><strong>' + h(item.title) + '</strong>' +
          '<small>' + h(item.category || 'Preparation') + ' · ' +
          h(item.priority || 'Normal') + ' priority</small>' +
          (item.dueDate ? '<small>' +
            (!item.done && item.dueDate < today ? 'Overdue: ' : 'Due: ') +
            h(item.dueDate) + '</small>' : '') +
          '</div><div class="inline-actions">' +
          '<button type="button" class="btn-link" data-action="checklist-edit" data-id="' +
          h(item.id) + '">Edit</button>' +
          '<button type="button" class="btn-link negative" ' +
          'data-action="checklist-delete" data-id="' + h(item.id) +
          '" aria-label="Delete ' + h(item.title) + '">Delete</button>' +
          '</div></li>').join("") + '</ul>';

    return '<section class="panel trip-checklist-panel" aria-labelledby="checklistHeading">' +
      '<div class="panel-head"><div><h2 id="checklistHeading">Travel checklist</h2>' +
      '<p>' + summary.done + ' of ' + summary.total + ' tasks completed</p></div></div>' +
      '<div class="progress" role="progressbar" aria-label="Checklist progress" ' +
      'aria-valuenow="' + summary.percent +
      '" aria-valuemin="0" aria-valuemax="100"><div style="width:' +
      summary.percent + '%"></div></div>' +
      '<p class="checklist-summary">Each trip keeps its own tasks and optional due dates.</p>' +
      items + '<div style="margin-top:14px">' + actions + '</div></section>';
  }

  function handleChecklistAction(action, trip, itemId, app) {
    if (!trip) return false;
    const tasks = Array.isArray(trip.checklist) ? trip.checklist : [];
    const save = () => {
      app.saveTrips(trip.id);
      app.notify("Checklist change queued — check cloud save status.");
      app.render();
    };

    if (action === "checklist-template") {
      app.showModal("Add tasks from a template",
        app.selectField("taskTemplate","Travel checklist template",
          "General preparation",Object.keys(CHECKLIST_TEMPLATES)),
        (form) => {
          const selected=CHECKLIST_TEMPLATES[form.taskTemplate];
          if (!selected) {
            app.notify("Choose a checklist template.");
            return false;
          }
          const existing=new Set((Array.isArray(trip.checklist)?trip.checklist:[])
            .map(item=>String(item.title||"").trim().toLowerCase()));
          const candidates=selected.filter(title=>!existing.has(title.toLowerCase()));
          if (!candidates.length) {
            app.notify("All tasks from this template already exist.");
            return false;
          }
          const current=Array.isArray(trip.checklist)?trip.checklist:[];
          if (current.length+candidates.length>100) {
            app.notify("Template would exceed 100 checklist tasks.");
            return false;
          }
          trip.checklist=current.concat(candidates.map(title=>({
            id:app.generateId(),title,dueDate:"",done:false,
            category:/passport|visa|document|entry/i.test(title)?"Documents":
              /pack/i.test(title)?"Packing":
              /transport|transfer/i.test(title)?"Transport":"Preparation",
            priority:"Normal"
          })));
          save();
          return true;
        });
      return true;
    }

    if (action === "checklist-starter") {
      if (tasks.length) return true;
      trip.checklist = insights().STARTER_CHECKLIST.map((title) => ({
        id: app.generateId(), title, dueDate: "", done: false,
        category: title.toLowerCase().includes("passport") ||
          title.toLowerCase().includes("visa") ? "Documents" :
          title.toLowerCase().includes("packing") ? "Packing" : "Bookings",
        priority: "Normal",
      }));
      save();
      return true;
    }

    if (action === "checklist-toggle") {
      const item = tasks.find((x) => x.id === itemId);
      if (!item) return true;
      item.done = !item.done;
      save();
      return true;
    }

    if (action === "checklist-delete") {
      const item = tasks.find((x) => x.id === itemId);
      if (!item) return true;
      app.confirmRemove('Delete checklist task "' + item.title + '"?', () => {
        trip.checklist = tasks.filter((x) => x.id !== itemId);
      }, trip.id);
      return true;
    }

    if (action === "checklist-add" || action === "checklist-edit") {
      const existing = action === "checklist-edit"
        ? tasks.find((x) => x.id === itemId) : null;
      if (action === "checklist-edit" && !existing) return true;
      const body = app.field("taskTitle", "Task", existing?.title || "",
        "text", { required: true, placeholder: "e.g. Confirm hotel booking" }) +
        app.field("taskDue", "Due date (optional)", existing?.dueDate || "", "date") +
        app.selectField("taskCategory", "Category", existing?.category || "Preparation",
          ["Preparation","Documents","Bookings","Transport","Packing","Health","Other"]) +
        app.selectField("taskPriority", "Priority", existing?.priority || "Normal",
          ["Low","Normal","High"]);
      app.showModal(existing ? "Edit checklist task" : "New checklist task",
        body, (form) => {
          const title = (form.taskTitle || "").trim();
          if (!title || title.length > 160) {
            app.notify("Enter a task name of up to 160 characters.");
            return false;
          }
          if (form.taskDue && !insights().dateUTC(form.taskDue)) {
            app.notify("Choose a valid due date.");
            return false;
          }
          if (!Array.isArray(trip.checklist)) trip.checklist = [];
          if (existing) {
            existing.title = title;
            existing.dueDate = form.taskDue || "";
            existing.category = form.taskCategory;
            existing.priority = form.taskPriority;
          } else {
            if (trip.checklist.length >= 100) {
              app.notify("Maximum 100 checklist tasks per trip.");
              return false;
            }
            trip.checklist.push({
              id: app.generateId(), title, dueDate: form.taskDue || "", done: false,
              category: form.taskCategory, priority: form.taskPriority,
            });
          }
          app.saveTrips(trip.id);
          app.notify("Checklist saved locally — cloud confirmation pending.");
          return true;
        });
      return true;
    }
    return false;
  }

  window.voyafundraFeatures = {
    cardCountdown, renderInsights, renderChecklist, handleChecklistAction,
  };
})();
````````

### SOURCE: `trip-insights.js`

Source Git blob: `dd118917f4dce9b8239fca636a5a46b8f16ce48c` · 6489 original UTF-8 bytes.

````````javascript
"use strict";

/* Pure financial, countdown, and checklist helpers shared by desktop/iPhone.
 * All date math uses calendar dates in UTC; no timezone-shifted deadlines.
 * No network, authentication, or database calls. */
(() => {
  const round2 = (value) => Math.round((value + Number.EPSILON) * 100) / 100;
  const amount = (value) => {
    const n = Number(value);
    return Number.isFinite(n) ? Math.max(0, n) : 0;
  };
  const dateUTC = (value) => {
    if (typeof value !== "string" || !/^\d{4}-\d{2}-\d{2}$/.test(value)) return null;
    const [y, m, d] = value.split("-").map(Number);
    if (y < 1900 || y > 9999 || m < 1 || m > 12 || d < 1 || d > 31) return null;
    const date = new Date(Date.UTC(y, m - 1, d));
    if (date.getUTCFullYear() !== y || date.getUTCMonth() !== m - 1 ||
        date.getUTCDate() !== d) return null;
    return date;
  };
  const dateISO = (date = new Date()) => {
    if (!(date instanceof Date) || !Number.isFinite(date.getTime())) return null;
    // A UTC ISO slice can show *yesterday* for travellers east of UTC,
    // including the Maldives. Countdown refers to the user's LOCAL day.
    const pad = (n) => String(n).padStart(2, "0");
    return date.getFullYear() + "-" + pad(date.getMonth() + 1) +
      "-" + pad(date.getDate());
  };
  const monthStamp = (date) => date.getUTCFullYear() * 12 + date.getUTCMonth();

  function countdown(departure, currentDate = dateISO()) {
    const target = dateUTC(departure);
    const current = dateUTC(currentDate);
    if (!target || !current) {
      return { days: null, label: "Set a departure date to see the countdown", phase: "unset" };
    }
    const days = Math.round((target.getTime() - current.getTime()) / 86400000);
    return {
      days,
      phase: days > 0 ? "upcoming" : days === 0 ? "today" : "past",
      label: days > 0 ? days + " day" + (days !== 1 ? "s" : "") + " until departure" :
        days === 0 ? "Departure day is today" :
          "Departure was " + -days + " day" + (days !== -1 ? "s" : "") + " ago",
    };
  }

  function contributions(trip, type = "saved") {
    const people = Array.isArray(trip?.people) && trip.people.length
      ? trip.people : [{ id: "legacy-a" }, { id: "legacy-b" }];
    return (Array.isArray(trip?.savings) ? trip.savings : []).reduce((total, row) => {
      return total + people.reduce((sum, person) => {
        const newValue = row?.contributions?.[person.id];
        const oldField = person.id === "legacy-a" ?
          (type === "saved" ? "savedA" : "planA") :
          (type === "saved" ? "savedB" : "planB");
        return sum + amount(newValue ? newValue[type] :
          (person.id === "legacy-a" || person.id === "legacy-b" ? row?.[oldField] : 0));
      }, 0);
    }, 0);
  }

  const savedPerMonth = (row, people, kind) => {
    return people.reduce((total, person) => {
      const item = row?.contributions?.[person.id];
      const old = person.id === "legacy-a" ? (kind === "saved" ? "savedA" : "planA") :
        person.id === "legacy-b" ? (kind === "saved" ? "savedB" : "planB") : null;
      return total + amount(item ? item[kind] : old ? row?.[old] : 0);
    }, 0);
  };

  function savingsHistory(trip) {
    const people = Array.isArray(trip?.people) && trip.people.length
      ? trip.people : [{ id: "legacy-a" }, { id: "legacy-b" }];
    const rows = Array.isArray(trip?.savings) ? trip.savings : [];
    return rows.map((row) => ({
      month: typeof row.month === "string" ? row.month : "Unknown",
      planned: round2(savedPerMonth(row, people, "planned")),
      saved: round2(savedPerMonth(row, people, "saved")),
    }));
  }

  function savingsForecast(trip, currentDate = dateISO()) {
    const budget = amount(trip?.budget);
    const saved = round2(contributions(trip));
    const remaining = round2(Math.max(0, budget - saved));
    const monthlyTarget = round2((Array.isArray(trip?.people) ? trip.people : [])
      .reduce((sum, person) => sum + amount(person.monthlyTarget), 0));
    const departure = dateUTC(trip?.departure);
    const now = dateUTC(currentDate);
    const days = countdown(trip?.departure, currentDate).days;
    const remainingMonths = !departure || !now || days === null || days <= 0
      ? 0 : Math.max(1, monthStamp(departure) - monthStamp(now) + 1);
    const monthlyNeeded = remainingMonths > 0 ? round2(remaining / remainingMonths) : null;
    const onTrack = monthlyNeeded === null ? null : monthlyTarget >= monthlyNeeded;
    const history = savingsHistory(trip);
    return {
      budget, saved, remaining, monthlyTarget, remainingMonths,
      monthlyNeeded, onTrack, progress: budget > 0
        ? Math.min(100, round2(saved / budget * 100)) : 0,
      history,
    };
  }

  function cheapestTravelOption(trip) {
    const rows = Array.isArray(trip?.options) ? trip.options : [];
    const breakdowns = rows.map((option) => {
      const ticket = amount(option.ticket);
      const exchange = amount(option.dollars) * amount(option.rate);
      const stay = amount(option.stay);
      const extras = amount(option.other);
      return {
        id: option.id,
        name: String(option.name || "Unnamed option"),
        ticket: round2(ticket),
        exchange: round2(exchange),
        stay: round2(stay),
        extras: round2(extras),
        total: round2(ticket + exchange + stay + extras),
      };
    });
    if (!breakdowns.length) return null;
    const cheapest = breakdowns.reduce((low, item) => item.total < low.total ? item : low);
    return {
      ...cheapest,
      budgetLeft: round2(amount(trip?.budget) - cheapest.total),
      overBudget: cheapest.total > amount(trip?.budget),
      count: breakdowns.length,
    };
  }

  const STARTER_CHECKLIST = Object.freeze([
    "Check passport validity",
    "Review visa or entry requirements",
    "Book or confirm flights",
    "Confirm accommodation",
    "Arrange travel insurance",
    "Plan airport transfers",
    "Prepare packing list",
  ]);

  function checklistSummary(trip) {
    const items = Array.isArray(trip?.checklist) ? trip.checklist : [];
    const done = items.filter((item) => item?.done === true).length;
    return {
      total: items.length,
      done,
      remaining: items.length - done,
      percent: items.length ? Math.round(done * 100 / items.length) : 0,
    };
  }

  window.voyafundraInsights = {
    dateUTC, dateISO, countdown, savingsForecast, savingsHistory,
    cheapestTravelOption, checklistSummary, STARTER_CHECKLIST,
  };
})();
````````

### SOURCE: `trip-v2-core.js`

Source Git blob: `4b7b8962d37e6d1fa2fd8264261ff0a9f204afc4` · 13460 original UTF-8 bytes.

````````javascript
"use strict";

/* Voyafundra 2: tested, dependency-free finance and itinerary rules.
   Amounts shown in MVR; USD values retain the exact bank rate used. */
(() => {
  const CATEGORIES = Object.freeze(["Flights","Accommodation","Food",
    "Local Transport","Activities","Shopping","Other"]);
  const KINDS = Object.freeze(["flight","hotel","transport","activity","meal","custom"]);
  const STATUSES = Object.freeze(["idea","pending","confirmed","cancelled"]);
  const dateRE = /^\d{4}-\d{2}-\d{2}$/;
  const timeRE = /^([01]\d|2[0-3]):[0-5]\d$/;
  const round = (n) => Math.round((n + Number.EPSILON) * 100) / 100;
  const str = (v,limit = 250) => {
    const x = String(v ?? "").trim();
    if (x.length > limit) throw new Error("A text field is too long.");
    return x;
  };
  const positive = (v,maximum = 1e9) => {
    if (v === null || v === undefined || String(v).trim() === "") {
      throw new Error("Enter a valid amount.");
    }
    const n = Number(v);
    if (!Number.isFinite(n) || n < 0 || n > maximum)
      throw new Error("Amount must be a non-negative number.");
    return round(n);
  };
  const dateValid = (v) => {
    if (!dateRE.test(String(v ?? ""))) return false;
    const [year,month,day] = v.split("-").map(Number);
    const stamp = new Date(Date.UTC(year,month-1,day));
    return year >= 1900 && year <= 9999 && stamp.getUTCFullYear()===year &&
      stamp.getUTCMonth()===month-1 && stamp.getUTCDate()===day;
  };
  function expenseInput(form) {
    const expense_date = str(form.expense_date,10);
    if (!dateValid(expense_date)) throw new Error("Choose a valid expense date.");
    const category = str(form.category,70);
    if (!category) throw new Error("Choose an expense category.");
    const description = str(form.description,250);
    if (!description) throw new Error("Enter an expense description.");
    const currency = str(form.currency,3);
    if (!["MVR","USD"].includes(currency)) throw new Error("Unsupported currency.");
    const original_amount = positive(form.original_amount);
    const submittedRate = currency==="MVR" ? 1 : Number(form.exchange_rate);
    if (!Number.isFinite(submittedRate) || submittedRate<=0 || submittedRate>1e6)
      throw new Error("Enter a positive bank exchange rate for USD.");
    // Supabase stores the rate with six decimal places. Calculate MVR from
    // that same rounded snapshot, so JSON exports can be validated reliably.
    const exchange_rate = Math.round(submittedRate * 1e6) / 1e6;
    if (exchange_rate <= 0) throw new Error("Exchange rate is too small.");
    const amount_mvr = round(original_amount * exchange_rate);
    if (amount_mvr > 1e9) throw new Error("Converted expense is too large.");
    const entry_type = str(form.entry_type,10);
    if (!["expense","refund"].includes(entry_type)) throw new Error("Choose a payment type.");
    const payment_status = str(form.payment_status,10);
    if (!["paid","planned"].includes(payment_status)) throw new Error("Choose payment status.");
    if (entry_type === "refund" && payment_status !== "paid") {
      throw new Error("Refunds must be recorded as completed.");
    }
    const booking_id = str(form.booking_id,150) || null;
    return {
      expense_date, category, description, original_amount, currency,
      exchange_rate: currency==="MVR"?1:exchange_rate, amount_mvr,
      entry_type, payment_status, booking_id, notes:str(form.notes,2000)
    };
  }
  function itineraryInput(form) {
    const kind = str(form.kind,15);
    const booking_status = str(form.booking_status,15);
    const title = str(form.title,250);
    const start_date = str(form.start_date,10);
    const end_date = str(form.end_date,10);
    if (!KINDS.includes(kind)) throw new Error("Unsupported itinerary type.");
    if (!STATUSES.includes(booking_status)) throw new Error("Invalid booking status.");
    if (!title) throw new Error("Enter an itinerary title.");
    if (!dateValid(start_date)) throw new Error("Choose a valid itinerary date.");
    if (end_date && (!dateValid(end_date) || end_date < start_date)) {
      throw new Error("End date cannot be before start date.");
    }
    const start_time = str(form.start_time,5) || null;
    const end_time = str(form.end_time,5) || null;
    if ((start_time && !timeRE.test(start_time)) ||
        (end_time && !timeRE.test(end_time))) {
      throw new Error("Use a valid 24-hour time.");
    }
    if (end_date && end_date === start_date && start_time && end_time &&
        end_time < start_time) {
      throw new Error("End time cannot be before start time.");
    }
    return {
      kind,title,start_date,start_time,end_date:end_date||null,end_time,
      time_zone:str(form.time_zone,80),location:str(form.location,250),
      provider:str(form.provider,160),
      booking_reference:str(form.booking_reference,160),booking_status,
      committed_mvr:positive(form.committed_mvr || 0),
      notes:str(form.notes,2000)
    };
  }
  const savedAmount = (person,row,field) => {
    const entry = row?.contributions?.[person.id];
    const legacy = field==="saved" ?
      (person.id==="legacy-a"?"savedA":"savedB") :
      (person.id==="legacy-a"?"planA":"planB");
    const v = entry ? entry[field] : row?.[legacy];
    const n = Number(v || 0);
    return Number.isFinite(n) && n>0?n:0;
  };
  function saverForecast(trip,currentDate) {
    const people=Array.isArray(trip?.people)&&trip.people.length?
      trip.people:[
        {id:"legacy-a",name:trip?.personA||"Saver A",monthlyTarget:0},
        {id:"legacy-b",name:trip?.personB||"Saver B",monthlyTarget:0}
      ];
    const savedRows=Array.isArray(trip?.savings)?trip.savings:[];
    const target=Number(trip?.budget)||0;
    const allSaved=people.reduce((total,p)=>total+
      savedRows.reduce((sum,r)=>sum+savedAmount(p,r,"saved"),0),0);
    const now=currentDate||localDate();
    const due=trip?.departure;
    const start = dateValid(now)?now.slice(0,7):null;
    const finish=dateValid(due)?due.slice(0,7):null;
    const months=start&&finish&&due>now?
      Math.max(1,(Number(finish.slice(0,4))-Number(start.slice(0,4)))*12+
        Number(finish.slice(5))-Number(start.slice(5))+1):0;
    const remaining=Math.max(0,target-allSaved);
    return {
      totalSaved:round(allSaved),remaining:round(remaining),months,
      requiredMonthly: months ? round(remaining/months) : null,
      people:people.map(p=>{
        const saved=round(savedRows.reduce((sum,r)=>sum+savedAmount(p,r,"saved"),0));
        const planned=round(savedRows.reduce((sum,r)=>sum+savedAmount(p,r,"planned"),0));
        const monthlyTarget=round(Math.max(0,Number(p.monthlyTarget)||0));
        return {id:p.id,name:p.name,saved,planned,monthlyTarget,
          projectedAdditional:round(monthlyTarget*months)};
      })
    };
  }
  function localDate(date = new Date()) {
    const pad = n=>String(n).padStart(2,"0");
    return date.getFullYear()+"-"+pad(date.getMonth()+1)+"-"+pad(date.getDate());
  }
  // USD is purchased *from* already-recorded MVR savings. Every exchange
  // retains its own historical rate. Purchasing USD is neither new saving
  // nor a trip expense, so the goal progress must not count it twice.
  function usdPurchaseInput(form) {
    const purchaseDate = str(form.purchaseDate,10);
    if (!dateValid(purchaseDate)) throw Error("Choose a valid USD purchase date.");
    const personId = str(form.personId,150);
    if (!personId || !/^[a-zA-Z0-9_.-]{1,150}$/.test(personId))
      throw Error("Choose the saver who purchased USD.");
    const note = str(form.note,250);
    const amount = Number(form.usdAmount);
    if (!Number.isFinite(amount) || amount<=0 || amount>1e7 ||
        String(form.usdAmount??"").trim()==="")
      throw Error("Enter a positive USD amount.");
    const usdAmount = round(amount);
    if (usdAmount<=0 || Math.abs(amount-usdAmount)>0.0000001)
      throw Error("USD amount must have no more than two decimal places.");
    const bankRate=Number(form.mvrPerUsd);
    if(!Number.isFinite(bankRate)||bankRate<=0||bankRate>1e6||
       String(form.mvrPerUsd??"").trim()==="")
      throw Error("Enter a positive bank rate in MVR per USD.");
    const mvrPerUsd=Math.round(bankRate*1e6)/1e6;
    if(mvrPerUsd<=0)throw Error("Bank rate is too small.");
    const mvrCost=round(usdAmount*mvrPerUsd);
    if (mvrCost<=0||mvrCost>1e9)
      throw Error("The MVR cost must be positive and within limits.");
    return {purchaseDate,personId,usdAmount,mvrPerUsd,mvrCost,note};
  }

  function usdSavingsWallet(trip) {
    const savings=saverForecast(trip);
    const purchases=Array.isArray(trip?.usdPurchases)?trip.usdPurchases:[];
    const people=new Map(savings.people.map(p=>[p.id,{
      id:p.id,name:p.name,savedMvr:round(p.saved),
      mvrConvertedCents:0,usdCents:0
    }]));
    let convertedCents=0,usdCents=0;
    for (const purchase of purchases) {
      if (!people.has(purchase.personId)) {
        throw Error("A USD purchase refers to a missing saver. Restore that saver before editing.");
      }
      const usd=Math.round(Number(purchase.usdAmount)*100);
      const spent=Math.round(Number(purchase.mvrCost)*100);
      if(!Number.isSafeInteger(usd)||usd<=0||!Number.isSafeInteger(spent)||spent<=0)
        throw Error("A USD purchase has invalid saved amounts.");
      const person=people.get(purchase.personId);
      person.usdCents+=usd;
      person.mvrConvertedCents+=spent;
      convertedCents+=spent;usdCents+=usd;
    }
    return {
      contributedMvr:round(savings.totalSaved),
      mvrConverted:round(convertedCents/100),
      mvrAvailable:round(savings.totalSaved-convertedCents/100),
      usdHeld:round(usdCents/100),
      effectiveRate:usdCents?Math.round(convertedCents/usdCents*10000)/10000:null,
      purchases:purchases.length,
      people:[...people.values()].map(p=>({
        id:p.id,name:p.name,savedMvr:p.savedMvr,
        mvrConverted:round(p.mvrConvertedCents/100),
        mvrAvailable:round(p.savedMvr-p.mvrConvertedCents/100),
        usdHeld:round(p.usdCents/100),
      }))
    };
  }

  function ensureUsdSavingsCovered(trip) {
    const wallet=usdSavingsWallet(trip);
    const overdrawn=wallet.people.find(p=>p.mvrAvailable < -0.001);
    if(overdrawn)throw Error(
      overdrawn.name+" has bought more USD than their recorded MVR savings cover. "+
      "Increase their saved MVR or edit their USD purchases first."
    );
    return wallet;
  }

  function expenseSummary(expenses,budget) {
    const rows=Array.isArray(expenses)?expenses:[];
    let spentCents=0, plannedCents=0, refundsCents=0;
    const categories=new Map();
    for (const row of rows) {
      const cents=Math.round(Number(row.amount_mvr||0)*100);
      if (!Number.isSafeInteger(cents) || cents<0) continue;
      const refund=row.entry_type==="refund";
      if (row.payment_status==="planned") { plannedCents+=cents;continue; }
      const effect=refund?-cents:cents;
      spentCents+=effect;
      if(refund) refundsCents+=cents;
      categories.set(row.category,(categories.get(row.category)||0)+effect);
    }
    const cap = Math.max(0, Number(budget)||0);
    return {
      spent:round(spentCents/100),
      planned:round(plannedCents/100),
      refunds:round(refundsCents/100),
      remaining:round(cap-spentCents/100),
      overspent:spentCents/100>cap,
      categories:[...categories.entries()].map(([category,cents])=>({
        category,actual:round(cents/100)
      })).sort((a,b)=>b.actual-a.actual)
    };
  }
  function categoryBudgets(trip,expenses) {
    const configured=trip?.budgetCategories && typeof trip.budgetCategories==="object" &&
      !Array.isArray(trip.budgetCategories) ? trip.budgetCategories : {};
    const summary=expenseSummary(expenses,trip?.budget);
    const cat=new Map(summary.categories.map(x=>[x.category,x.actual]));
    return Object.entries(configured).filter(([name,value])=>
      name && Number.isFinite(Number(value)) && Number(value)>=0)
      .map(([category,estimate])=>({
        category,estimate:round(Number(estimate)),actual:cat.get(category)||0,
        variance:round(Number(estimate)-(cat.get(category)||0))
      }));
  }
  function groupItinerary(items) {
    const rows=(Array.isArray(items)?items:[]).slice().sort((a,b)=>
      String(a.start_date).localeCompare(String(b.start_date))||
      String(a.start_time||"").localeCompare(String(b.start_time||""))||
      String(a.title).localeCompare(String(b.title)));
    const groups=[];
    for(const row of rows) {
      if(groups.at(-1)?.date!==row.start_date)groups.push({date:row.start_date,items:[]});
      groups.at(-1).items.push(row);
    }
    return groups;
  }
  function checklistUpcoming(trip,currentDate=localDate()){
    return (Array.isArray(trip?.checklist)?trip.checklist:[])
      .filter(t=>!t.done)
      .slice().sort((a,b)=>
        String(a.dueDate||"9999").localeCompare(String(b.dueDate||"9999")))
      .map(t=>({...t,overdue:!!(t.dueDate && dateValid(t.dueDate)&&t.dueDate<currentDate)}));
  }
  function csvSafe(value) {
    let valueText=String(value??"");
    if(/^[\s]*[=+@-]/.test(valueText))valueText="'"+valueText;
    return '"'+valueText.replace(/"/g,'""')+'"';
  }
  window.voyafundraV2Core={
    CATEGORIES,KINDS,STATUSES,expenseInput,itineraryInput,
    saverForecast,usdPurchaseInput,usdSavingsWallet,ensureUsdSavingsCovered,
    expenseSummary,categoryBudgets,groupItinerary,
    checklistUpcoming,dateValid,localDate,csvSafe,round
  };
})();
````````

### SOURCE: `trip-v2-drafts.js`

Source Git blob: `e19b00dc059f7601cbdc11ae9c0cdf3c7622db28` · 3009 original UTF-8 bytes.

````````javascript
"use strict";
/* Emergency journal for newly introduced expense and itinerary records.
   Never stores tokens/passwords; records are readable to scripts in this
   browser, so backup exports and this device must be kept private. */
(() => {
  const PREFIX="voyafundra.v2.draft.";
  const valid = x=>typeof x==="string"&&/^[a-zA-Z0-9_.-]{1,150}$/.test(x);
  const kinds=["trip_expenses","trip_plan_items"];
  const key=(user,table,id)=>{
    if(!valid(user)||!valid(id)||!kinds.includes(table))
      throw new Error("Invalid recovery draft key.");
    return PREFIX+user+"."+table+"."+id;
  };
  const clone = x=>JSON.parse(JSON.stringify(x));
  function read(user,table,id) {
    const raw=localStorage.getItem(key(user,table,id));
    if(raw===null)return null;
    try {
      const data=JSON.parse(raw);
      if(data.schema!=="voyafundra-v2-draft"||data.userId!==user||
        data.table!==table||data.id!==id||!data.tripId||
        !data.record||typeof data.token!=="string")throw Error();
      return data;
    } catch {
      throw new Error("A local expense/itinerary draft is damaged. Do not clear site data.");
    }
  }
  function list(user) {
    if(!valid(user))throw new Error("Invalid recovery account.");
    const prefix=PREFIX+user+".";
    const keys=[];
    for(let i=0;i<localStorage.length;i++){
      const storageKey=localStorage.key(i);
      if(storageKey?.startsWith(prefix))keys.push(storageKey);
    }
    return keys.sort().map(k=>{
      const suffix=k.slice(prefix.length);
      const table=kinds.find(t=>suffix.startsWith(t+"."));
      if(!table)throw Error("Unknown recovery record. Do not clear site data.");
      return read(user,table,suffix.slice(table.length+1));
    });
  }
  function store(user,table,id,tripId,record,baseRevision) {
    const storageKey=key(user,table,id);
    if(!valid(tripId))throw Error("Invalid trip for recovery.");
    const before=read(user,table,id);
    const token=Date.now().toString(36)+"-"+Math.random().toString(36).slice(2);
    const payload={
      schema:"voyafundra-v2-draft",userId:user,table,id,tripId,
      record:clone(record),baseRevision:before?.baseRevision??baseRevision??null,
      writtenAt:new Date().toISOString(),token,
    };
    const raw=JSON.stringify(payload);
    if(raw.length>150000)throw Error("Recovery draft is too large.");
    const current=list(user);
    if(!before&&current.length>=60)throw Error("Too many unconfirmed recovery drafts.");
    localStorage.setItem(storageKey,raw);
    if(read(user,table,id)?.token!==token)throw Error("Recovery draft was not stored.");
    return token;
  }
  function forget(user,table,id,token) {
    const entry=read(user,table,id);
    if(!entry)return false;
    if(entry.token!==token)return false;
    localStorage.removeItem(key(user,table,id));
    if(localStorage.getItem(key(user,table,id))!==null)
      throw Error("Could not clear a confirmed recovery draft.");
    return true;
  }
  window.voyafundraV2Drafts={list,store,read,forget};
})();
````````

### SOURCE: `trip-v2.css`

Source Git blob: `6d63cc1f55901b89eb3c16e23bbd15f15ddd47a6` · 7344 original UTF-8 bytes.

````````css
/* Voyafundra 2 tabs and responsive workspace, using existing theme tokens. */
.vf2-tabs{display:flex;align-items:stretch;gap:6px;overflow-x:auto;scrollbar-width:thin;
  padding:5px 1px 9px;margin:18px 0;scroll-snap-type:x proximity}
.vf2-tabs button{flex:0 0 auto;scroll-snap-align:start;padding:11px 13px;border:1px solid var(--border);
  border-radius:10px;background:var(--surface);color:var(--text-secondary);
  font:inherit;font-size:13px;font-weight:700;cursor:pointer;min-height:45px}
.vf2-tabs button.is-active{border-color:var(--primary);background:var(--surface-alt);
  color:var(--text);box-shadow:inset 0 -3px var(--primary)}
.vf2-tabs button:focus-visible,.vf2-actions button:focus-visible{outline:3px solid var(--primary);outline-offset:2px}
.vf2-area{min-width:0}.vf2-panel[hidden]{display:none!important}
.vf2-panel{min-width:0;display:grid;gap:15px}
.vf2-panel>.panel{margin:0}
.vf2-metrics{display:grid;grid-template-columns:repeat(4,minmax(0,1fr));gap:10px;margin:14px 0}
.vf2-metric{padding:14px;border:1px solid var(--border);background:var(--surface-alt);border-radius:12px;
  display:flex;flex-direction:column;gap:5px;min-width:0}
.vf2-metric small{font-size:12px;color:var(--text-secondary);overflow-wrap:anywhere}
.vf2-metric strong{font-size:19px;overflow-wrap:anywhere;line-height:1.2;color:var(--text)}
.vf2-section{min-width:0}
.vf2-section h2{font-size:18px}
.vf2-toolbar,.vf2-actions{display:flex;gap:7px;align-items:center;flex-wrap:wrap}
.vf2-toolbar{margin:15px 0}.vf2-toolbar .btn,.vf2-actions .btn{min-height:38px}
.vf2-record-list{display:grid;gap:9px;margin-top:15px}
.vf2-record{display:flex;justify-content:space-between;align-items:flex-start;gap:14px;
  padding:14px;border:1px solid var(--border);border-radius:12px;background:var(--surface-alt);min-width:0}
.vf2-record h3,.vf2-record strong{font-size:14px;margin:0;overflow-wrap:anywhere}
.vf2-record p{font-size:12px;color:var(--text-secondary);margin:6px 0}
.vf2-record small{font-size:12px;display:block;margin:5px 0;color:var(--text-secondary);overflow-wrap:anywhere}
.vf2-record-right{display:grid;gap:7px;text-align:right;justify-items:end;min-width:120px}
.vf2-record-right>.vf2-actions{justify-content:flex-end}
.vf2-record .vf2-actions .btn{min-height:40px}
.vf2-category-list{margin-top:18px;display:grid;gap:12px}
.vf2-category-list h3{font-size:15px}
.vf2-category-line{display:grid;grid-template-columns:1fr auto;gap:6px 10px;font-size:13px}
.vf2-category-line>strong{font-size:12px;text-align:right}
.vf2-meter{grid-column:1/-1;overflow:hidden;height:8px;border-radius:40px;background:var(--surface-hover)}
.vf2-meter span{display:block;background:var(--primary);height:100%;max-width:100%;border-radius:40px}
.vf2-saver-list{display:grid;gap:8px;margin:12px 0}
.vf2-saver{display:flex;gap:12px;justify-content:space-between;padding:12px;
  background:var(--surface-alt);border-radius:9px;border:1px solid var(--border)}
.vf2-saver>div{display:grid;gap:6px}
.vf2-saver>div:last-child{text-align:right}
.vf2-saver strong{font-size:14px}.vf2-saver small{font-size:12px;color:var(--text-secondary)}
.vf2-overview-grid{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:10px}
.vf2-summary{padding:16px;border:1px solid var(--border);border-radius:12px;background:var(--surface)}
.vf2-summary h3{font-size:14px;margin:0 0 7px}.vf2-summary p{font-size:13px;min-height:38px;overflow-wrap:anywhere}
.vf2-day{display:grid;gap:9px}
.vf2-day>h3{padding:10px 13px;background:var(--surface-alt);border-radius:9px;margin:8px 0 0;font-size:14px}
.vf2-hint{color:var(--text-secondary);font-size:12px;line-height:1.6;margin:8px 0}
.vf2-empty{padding:22px;text-align:center;border:1px dashed var(--border-strong);
  background:var(--surface-alt);border-radius:12px;font-size:13px;color:var(--text-secondary)}
.vf2-notice{padding:14px;border:1px solid var(--border-strong);border-left:4px solid var(--primary);
  border-radius:10px;background:var(--surface-alt);font-size:13px;line-height:1.5;display:flex;
  gap:9px;align-items:center;flex-wrap:wrap}
.vf2-form-message{font-size:13px;color:var(--negative);font-weight:700;grid-column:1/-1;overflow-wrap:anywhere}
.vf2-draft-list{display:grid;gap:10px;max-height:45vh;overflow:auto}
.vf2-draft-row{padding:12px;border:1px solid var(--border);border-radius:9px;display:grid;gap:8px}
.vf2-draft-row small{color:var(--text-secondary)}
.vf2-compare{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:8px;max-width:100%}
.vf2-compare>div{min-width:0}
.vf2-compare pre{font-size:11px;line-height:1.55;white-space:pre-wrap;overflow-wrap:anywhere;
  max-height:270px;overflow:auto;background:var(--surface-alt);
  padding:10px;border:1px solid var(--border);border-radius:8px}
.vf2-print-target{display:none}
@media(max-width:900px){.vf2-metrics{grid-template-columns:repeat(2,minmax(0,1fr))}}
@media(max-width:700px){
  .vf2-tabs{margin:10px 0 14px;gap:5px}
  .vf2-tabs button{padding:10px 11px;font-size:12px;min-height:44px}
  .vf2-metrics{grid-template-columns:repeat(2,minmax(0,1fr));gap:8px}
  .vf2-metric{padding:12px}.vf2-metric strong{font-size:16px}
  .vf2-record{flex-direction:column;padding:13px;gap:10px}
  .vf2-record-right{width:100%;text-align:left;justify-items:start}
  .vf2-record-right>.vf2-actions{justify-content:flex-start}
  .vf2-overview-grid{grid-template-columns:1fr}
  .vf2-saver{flex-direction:column}
  .vf2-saver>div:last-child{text-align:left}
  .vf2-compare{grid-template-columns:1fr}
  .vf2-record .btn,.vf2-toolbar .btn{min-height:44px}
}
@media print{
  body>*:not(.vf2-print-target){display:none!important}
  .vf2-print-target{display:block!important;padding:12px;color:#000!important;
    background:white!important;font:13px/1.55 Arial,sans-serif}
  .vf2-print-target h1{font-size:22px}.vf2-print-target h2{font-size:16px;margin-top:20px}
}

.mobile-settings-btn{display:none!important}
@media(max-width:700px){
  #appSidebar #mobileSettingsBtn{display:inline-flex!important;font-size:22px;line-height:1}
  .checklist-item.vf2-overdue{border-left:3px solid var(--negative);padding-left:8px}
}
@media(min-width:701px){.checklist-item.vf2-overdue{border-left:3px solid var(--negative);padding-left:8px}}


/* USD savings wallet: separate currency holdings and historical purchases. */
.vf2-usd-wallet .vf2-saver-list { margin: 15px 0 20px; }
.vf2-usd-wallet .vf2-saver {
  background: var(--surface-alt);
  border-left: 3px solid var(--primary);
}
.vf2-usd-wallet h3 { margin-top: 14px; }
.vf2-usd-wallet .vf2-record-right strong { font-variant-numeric: tabular-nums; }
.vf2-usd-preview {
  grid-column: 1 / -1;
  padding: 12px 14px;
  border: 1px solid var(--border-strong);
  background: var(--surface-alt);
  color: var(--text);
  border-radius: 11px;
  font-weight: 650;
  font-variant-numeric: tabular-nums;
  overflow-wrap: anywhere;
}
@media (max-width: 700px) {
  .vf2-usd-wallet .vf2-metrics { gap: 8px; }
  .vf2-usd-wallet .vf2-record { gap: 12px; }
  .vf2-usd-preview { font-size: 13px; }
}


.vf2-trip-currency {
  display: flex;
  flex-wrap: wrap;
  gap: 7px 14px;
  margin: 12px 0;
  padding: 9px 11px;
  border: 1px solid var(--border);
  border-radius: 10px;
  background: var(--surface-alt);
  color: var(--text-secondary);
  font-size: 12px;
}
.vf2-trip-currency strong { color: var(--text); font-variant-numeric: tabular-nums; }
````````

### SOURCE: `trip-v2.js`

Source Git blob: `0760b9c83fd8797c83b61e4e87bf076fec0f5e2d` · 42466 original UTF-8 bytes.

````````javascript
"use strict";

/* Voyafundra 2 trip workspace. All new records belong to the logged-in
   account and parent trip, and every mutation is revision-guarded. */
(() => {
  const root=document.getElementById("appContent");
  if(!root)return;
  const core=()=>window.voyafundraV2Core;
  const journal=()=>window.voyafundraV2Drafts;
  const h=v=>String(v??"").replace(/[&<>"']/g,c=>
    ({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"}[c]));
  const m=n=>"MVR "+Number(n||0).toLocaleString("en-US",{
    minimumFractionDigits:2,maximumFractionDigits:2
  });
  const button=(action,title,kind="btn-outline",id="")=>
    '<button type="button" class="btn btn-small '+kind+
    '" data-vf2-action="'+action+'"'+(id?' data-vf2-id="'+h(id)+'"':'')+
    '>'+h(title)+'</button>';
  const usd=n=>"USD "+Number(n||0).toLocaleString("en-US",{
    minimumFractionDigits:2,maximumFractionDigits:2
  });
  const TABLE={expenses:"trip_expenses",plan:"trip_plan_items"};
  const state={
    account:null,epoch:0,expenses:[],plans:[],drafts:[],
    writes:0,unsafe:false,loadError:null,loading:false,
    tab:"overview",tripId:null,reviewed:null
  };
  const scoped=(table,tripId)=>table==="trip_expenses"
    ?state.expenses.filter(x=>x.trip_id===tripId)
    :state.plans.filter(x=>x.trip_id===tripId);
  const errorText=err=>err?.message||String(err||"Unknown error");

  function status(){
    return {
      unconfirmed:state.writes>0||state.unsafe||state.drafts.length>0,
      protected:!state.unsafe,
      writes:state.writes,
      drafts:state.drafts.length,
      loadError:state.loadError
    };
  }
  function reset(){
    state.epoch++;
    state.account=null;state.expenses=[];state.plans=[];
    state.drafts=[];state.writes=0;state.unsafe=false;
    state.loading=false;state.loadError=null;state.reviewed=null;
    state.tripId=null;state.tab="overview";
  }
  async function load(userId){
    const epoch=++state.epoch;
    state.account=userId;
    state.loading=true;state.loadError=null;state.reviewed=null;
    state.expenses=[];state.plans=[];
    try {
      const [expenses,plans]=await Promise.all([
        supabaseClient.from(TABLE.expenses).select("*")
          .eq("user_id",userId).order("expense_date",{ascending:false}),
        supabaseClient.from(TABLE.plan).select("*")
          .eq("user_id",userId).order("start_date",{ascending:true})
      ]);
      if(state.epoch!==epoch||cloudUserId!==userId)return false;
      if(expenses.error||plans.error)throw expenses.error||plans.error;
      state.expenses=expenses.data||[];
      state.plans=plans.data||[];
      state.drafts=journal()?.list(userId)||[];
      state.loading=false;
      return true;
    }catch(err){
      if(state.epoch!==epoch)return false;
      state.loadError=errorText(err);
      state.loading=false;
      try {state.drafts=journal()?.list(userId)||[];}
      catch(e){state.unsafe=true;state.loadError+="; "+errorText(e);}
      return false;
    }
  }
  function refreshView(){
    if(!state.account||!cloudReady)return;
    render();
  }
  function inlineNotice(){
    if(state.loading)return '<div class="vf2-notice">Loading spending and itinerary records...</div>';
    if(state.loadError)return '<div class="vf2-notice" role="alert">'+
      'Could not load all trip records: '+h(state.loadError)+' '+
      button("retry-load","Try again")+'</div>';
    return "";
  }
  function draftNotice(tripId){
    const drafts=state.drafts.filter(x=>!tripId||x.tripId===tripId);
    if(!drafts.length)return "";
    return '<div class="vf2-notice" role="alert">'+drafts.length+
      ' unconfirmed expense/itinerary draft(s) saved in this browser. '+
      'They are not automatically uploaded. '+button("review-drafts","Review saved drafts")+
      '</div>';
  }
  function card(label,value,subtitle){
    return '<div class="vf2-metric"><small>'+h(label)+'</small><strong>'+
      h(value)+'</strong><small>'+h(subtitle||"")+'</small></div>';
  }
  function overview(trip){
    const expenses=scoped(TABLE.expenses,trip.id);
    const plan=scoped(TABLE.plan,trip.id);
    const money=core().expenseSummary(expenses,trip.budget);
    const wallet=core().usdSavingsWallet(trip);
    const checklist=core().checklistUpcoming(trip);
    const next=core().groupItinerary(plan.filter(x=>x.booking_status!=="cancelled"&&
      x.start_date>=core().localDate()))[0]?.items?.[0];
    return '<div class="vf2-overview">'+
      '<div class="vf2-metrics">'+
      card("Actual spending",m(money.spent),"Paid expenses less refunds")+
      card("Unspent budget",m(money.remaining),"Trip budget minus actual spending")+
      card("Planned expenses",m(money.planned),"Not yet paid")+
      card("Upcoming bookings",plan.filter(x=>x.start_date>=core().localDate()&&
        x.booking_status==="confirmed").length,"Confirmed future itinerary items")+
      (wallet.purchases?
        card("Available MVR savings",m(wallet.mvrAvailable),"After buying USD")+
        card("USD held",usd(wallet.usdHeld),"Purchased with recorded savings"):
        "")+
      '</div><div class="vf2-overview-grid">'+
      '<div class="vf2-summary"><h3>Next itinerary item</h3><p>'+
      (next?h(next.start_date+' · '+(next.start_time||"")+' '+next.title):
        'Nothing scheduled yet.')+'</p>'+
      button("tab-plan","Open itinerary")+'</div>'+
      '<div class="vf2-summary"><h3>Preparation tasks</h3><p>'+
      (checklist.length?h(checklist.length+' remaining · '+checklist[0].title+
        (checklist[0].overdue?' (overdue)':'')):'All current tasks completed')+
      '</p>'+button("tab-checklist","Open checklist")+'</div></div></div>';
  }
  function expenseSection(trip){
    const rows=scoped(TABLE.expenses,trip.id).slice().sort((a,b)=>
      b.expense_date.localeCompare(a.expense_date));
    const sum=core().expenseSummary(rows,trip.budget);
    const categories=core().categoryBudgets(trip,rows);
    return '<section class="panel vf2-section">'+
      '<div class="panel-head"><div><h2>Actual expenses</h2>'+
      '<p>Paid expenses, refunds and planned costs are tracked separately.</p></div>'+
      button("expense-new","+ Add expense","btn-primary")+'</div>'+
      '<div class="vf2-metrics">'+
      card("Net spent",m(sum.spent),"Includes completed refunds")+
      card("Unspent",m(sum.remaining),"Negative means over budget")+
      card("Planned",m(sum.planned),"Not counted as spent")+
      card("Refunds",m(sum.refunds),"Already deducted from spent")+
      '</div>'+
      (categories.length?
      '<div class="vf2-category-list"><h3>Category budgets</h3>'+
      categories.map(item=>
        '<div class="vf2-category-line"><span>'+h(item.category)+'</span>'+
        '<strong>'+h(m(item.actual))+' / '+h(m(item.estimate))+'</strong>'+
        '<div class="vf2-meter"><span style="width:'+Math.max(0,Math.min(100,
          item.estimate?item.actual/item.estimate*100:0)).toFixed(2)+'%"></span></div></div>'
      ).join("")+'</div>':'')+
      '<div class="vf2-toolbar">'+button("category-edit","Edit category budgets")+
      button("expense-csv","Export expenses CSV")+'</div>'+
      (rows.length?'<div class="vf2-record-list">'+rows.map(x=>{
        const linked=x.booking_id?state.plans.find(p=>p.id===x.booking_id):null;
        const detail=x.expense_date+' · '+x.category+' · '+
          (x.entry_type==="refund"?"Refund":x.payment_status==="paid"?"Paid":"Planned");
        return '<article class="vf2-record"><div><h3>'+h(x.description)+'</h3>'+
          '<p>'+h(detail)+'</p>'+
          (linked?'<small>Linked to '+h(linked.title)+'</small>':'')+
          (x.currency==="USD"?'<small>USD '+h(x.original_amount)+
            ' × '+h(x.exchange_rate)+' MVR/USD</small>':'')+
          (x.notes?'<small>'+h(x.notes)+'</small>':'')+
          '</div><div class="vf2-record-right"><strong>'+
          (x.entry_type==="refund"?"−":"")+h(m(x.amount_mvr))+'</strong>'+
          '<div class="vf2-actions">'+button("expense-edit","Edit","btn-outline",x.id)+
          button("expense-delete","Delete","btn-outline",x.id)+'</div></div></article>';
      }).join("")+'</div>':'<p class="vf2-empty">No expenses recorded yet. Estimates in travel options are not actual spending.</p>')+
      '</section>';
  }
  function usdWalletSection(trip) {
    const wallet=core().usdSavingsWallet(trip);
    const people=new Map(wallet.people.map(p=>[p.id,p.name]));
    const purchases=(Array.isArray(trip.usdPurchases)?trip.usdPurchases:[])
      .slice().sort((a,b)=>b.purchaseDate.localeCompare(a.purchaseDate));
    return '<section class="panel vf2-section vf2-usd-wallet">'+
      '<div class="panel-head"><div><h2>USD savings purchases</h2>'+
      '<p>Buy USD using saved MVR at the bank rate actually paid.</p></div>'+
      button("usd-buy","+ Record USD purchase","btn-primary")+'</div>'+
      '<div class="vf2-metrics">'+
      card("MVR available",m(wallet.mvrAvailable),"Cash savings after USD purchases")+
      card("USD held",usd(wallet.usdHeld),"Dollars bought and saved")+
      card("MVR exchanged",m(wallet.mvrConverted),"Total paid across purchases")+
      card("Effective average rate",wallet.effectiveRate===null?"—":
        wallet.effectiveRate.toFixed(4)+" MVR/USD","Historical purchase cost / USD held")+
      '</div><p class="vf2-hint">Buying USD moves money from your MVR savings '+
      'into USD savings. It does not increase total savings, change your savings '+
      'goal progress or count as a trip expense. Every purchase keeps its own rate.</p>'+
      (wallet.people.length?'<div class="vf2-saver-list">'+wallet.people.map(p=>
        '<div class="vf2-saver"><div><strong>'+h(p.name)+'</strong>'+
        '<small>MVR left: '+h(m(p.mvrAvailable))+'</small></div>'+
        '<div><strong>'+h(usd(p.usdHeld))+'</strong>'+
        '<small>Cost: '+h(m(p.mvrConverted))+' from '+h(m(p.savedMvr))+
        ' recorded savings</small></div></div>').join("")+'</div>':"")+
      '<h3>Purchase history</h3>'+
      (purchases.length?'<div class="vf2-record-list">'+purchases.map(p=>
        '<article class="vf2-record"><div><h3>'+
        h(usd(p.usdAmount))+' · '+h(people.get(p.personId)||"Unknown saver")+
        '</h3><p>'+h(p.purchaseDate)+' · '+
        h(Number(p.mvrPerUsd).toLocaleString("en-US",{
          minimumFractionDigits:2,maximumFractionDigits:6
        }))+' MVR per USD</p>'+
        (p.note?'<small>'+h(p.note)+'</small>':"")+
        '</div><div class="vf2-record-right"><small>MVR deducted</small>'+
        '<strong>'+h(m(p.mvrCost))+'</strong>'+
        '<div class="vf2-actions">'+button("usd-edit","Edit","btn-outline",p.id)+
        button("usd-delete","Delete","btn-outline",p.id)+
        '</div></div></article>').join("")+'</div>':
        '<p class="vf2-empty">No USD purchases recorded yet. '+
        'Add money to your monthly MVR savings before buying dollars.</p>')+
      '</section>';
  }

  function savingsSection(trip){
    const info=core().saverForecast(trip);
    return '<section class="panel vf2-section"><div class="panel-head"><div>'+
      '<h2>Savings by person</h2><p>Individual targets and recorded contributions</p>'+
      '</div></div><div class="vf2-metrics">'+
      card("Amount left to save",m(info.remaining),"Across all savers")+
      card("Monthly needed",info.requiredMonthly===null?"—":m(info.requiredMonthly),
        info.months+' calendar month(s) remaining')+'</div>'+
      (info.people.length?'<div class="vf2-saver-list">'+info.people.map(p=>
        '<div class="vf2-saver"><div><strong>'+h(p.name)+'</strong>'+
        '<small>Saved '+h(m(p.saved))+' · Planned '+h(m(p.planned))+'</small></div>'+
        '<div><strong>'+h(m(p.monthlyTarget))+'</strong>'+
        '<small>Monthly target · projected additional '+h(m(p.projectedAdditional))+
        '</small></div></div>').join("")+'</div>':
        '<p class="vf2-empty">Add people saving for this trip to see individual progress.</p>')+
      '<p class="vf2-hint">Forecasts are estimates based on entered monthly targets; they are not actual account balances.</p></section>'+
      usdWalletSection(trip);
  }
  function itinerarySection(trip){
    const rows=scoped(TABLE.plan,trip.id);
    const groups=core().groupItinerary(rows);
    const paid=state.expenses.filter(x=>x.trip_id===trip.id&&
      x.payment_status==="paid"&&x.entry_type==="expense");
    return '<section class="panel vf2-section"><div class="panel-head"><div>'+
      '<h2>Itinerary & bookings</h2><p>Dates and times are entered in the destination’s local time.</p></div>'+
      button("plan-new","+ Add event","btn-primary")+'</div>'+
      '<p class="vf2-hint">Booking references are private to your account. '+
      'Do not store payment passwords or security codes. Confirmed booking costs are not '+
      'automatically counted as spending.</p>'+
      (groups.length?groups.map(group=>
        '<div class="vf2-day"><h3>'+h(group.date)+'</h3>'+
        group.items.map(x=>{
          const linked=paid.filter(e=>e.booking_id===x.id);
          return '<article class="vf2-record">'+
            '<div><strong>'+h(x.title)+'</strong><p>'+h(
              x.kind+' · '+x.booking_status+
              (x.start_time?' · '+x.start_time:'')+
              (x.time_zone?' ('+x.time_zone+')':'')
            )+'</p>'+
            (x.location?'<small>Location: '+h(x.location)+'</small>':'')+
            (x.provider?'<small>Provider: '+h(x.provider)+'</small>':'')+
            (x.booking_reference?'<small>Reference: '+h(x.booking_reference)+'</small>':'')+
            (x.notes?'<small>'+h(x.notes)+'</small>':'')+
            '</div><div class="vf2-record-right"><small>Committed estimate</small>'+
            '<strong>'+h(m(x.committed_mvr))+'</strong>'+
            '<small>'+linked.length+' linked paid expense(s)</small>'+
            '<div class="vf2-actions">'+button("plan-edit","Edit","btn-outline",x.id)+
            button("plan-delete","Delete","btn-outline",x.id)+'</div></div></article>';
        }).join("")+'</div>').join(""):
        '<p class="vf2-empty">No itinerary events yet. Add flights, hotels, transport or activities.</p>')+
      '</section>';
  }
  function reportSection(trip){
    return '<section class="panel vf2-section"><div class="panel-head"><div>'+
      '<h2>Trip report</h2><p>Review planning, savings and spending together.</p></div>'+
      '</div><div class="vf2-toolbar">'+button("report-print","Print trip summary")+
      button("report-json","Download trip report (JSON)")+'</div></section>';
  }
  function enhanceTrip(trip){
    if(state.tripId!==trip.id){state.tripId=trip.id;state.tab="overview";}
    const children=[...root.children];
    const top=children.find(x=>x.classList?.contains("detail-top"));
    if(!top)return;
    const tabs=["overview","budget","savings","plan","checklist"];
    const names=["Overview","Budget & Expenses","Savings","Itinerary & Bookings","Checklist"];
    const nav=document.createElement("div");
    nav.className="vf2-tabs";nav.setAttribute("role","tablist");
    nav.setAttribute("aria-label","Trip workspace");
    tabs.forEach((tab,index)=>{
      const b=document.createElement("button");
      b.type="button";b.dataset.vf2Action="tab-"+tab;b.dataset.vf2Tab=tab;
      b.id="vf2-tab-"+tab;b.setAttribute("role","tab");
      b.textContent=names[index];nav.appendChild(b);
    });
    top.insertAdjacentElement("afterend",nav);
    const area=document.createElement("div");
    area.className="vf2-area";nav.insertAdjacentElement("afterend",area);
    const containers={};
    for(const tab of tabs) {
      const div=document.createElement("div");
      div.className="vf2-panel";
      div.dataset.vf2Panel=tab;
      div.id="vf2-panel-"+tab;div.setAttribute("role","tabpanel");
      div.setAttribute("aria-labelledby","vf2-tab-"+tab);
      area.appendChild(div);containers[tab]=div;
    }
    for(const child of children){
      if(child.classList?.contains("stats"))containers.overview.appendChild(child);
      if(!child.classList?.contains("panel"))continue;
      const title=child.querySelector("h2")?.textContent?.trim()||"";
      const where=title==="Savings progress"?"overview":
        title==="Budget & savings insights"||title==="Monthly savings tracker"?"savings":
        title.includes("Flight & trip cost comparison")?"budget":
        title==="Travel checklist"?"checklist":
        title==="Trip notes"?"overview":null;
      if(where)containers[where].appendChild(child);
    }
    containers.overview.insertAdjacentHTML("beforeend",inlineNotice()+
      draftNotice(trip.id)+overview(trip)+reportSection(trip));
    containers.budget.insertAdjacentHTML("beforeend",inlineNotice()+
      draftNotice(trip.id)+expenseSection(trip));
    containers.savings.insertAdjacentHTML("beforeend",savingsSection(trip));
    containers.plan.insertAdjacentHTML("beforeend",inlineNotice()+
      draftNotice(trip.id)+itinerarySection(trip));
    containers.checklist.insertAdjacentHTML("afterbegin",
      '<p class="vf2-hint">Choose a task priority and category in the task editor. '+
      'Overdue tasks are highlighted.</p>');
    setTab(state.tab);
  }
  function enhanceList(){
    state.tripId=null;
    if(state.drafts.length)root.insertAdjacentHTML("afterbegin",
      draftNotice(null));
    if(state.loadError)root.insertAdjacentHTML("afterbegin",inlineNotice());
  }
  function setTab(tab){
    const area=root.querySelector(".vf2-tabs");
    if(!area)return;
    const allowed=["overview","budget","savings","plan","checklist"];
    state.tab=allowed.includes(tab)?tab:"overview";
    root.querySelectorAll("[data-vf2-tab]").forEach(btn=>{
      const active=btn.dataset.vf2Tab===state.tab;
      btn.classList.toggle("is-active",active);
      btn.setAttribute("aria-selected",String(active));
      btn.tabIndex=active?0:-1;
    });
    root.querySelectorAll("[data-vf2-panel]").forEach(panel=>{
      panel.hidden=panel.dataset.vf2Panel!==state.tab;
    });
  }

  function usdPurchaseForm(trip,existing=null) {
    if(!canStartTripEdit(trip.id))return;
    const wallet=core().usdSavingsWallet(trip);
    if(wallet.people.length===0)return notify("Add a saver before recording USD.");
    if(!existing && !wallet.people.some(p=>p.mvrAvailable>0))
      return notify("Record MVR savings first; there is no available MVR to exchange.");
    const options=wallet.people.map(p=>
      '<option value="'+h(p.id)+'"'+
      ((existing?.personId||wallet.people[0].id)===p.id?' selected':'')+
      '>'+h(p.name)+'</option>').join("");
    const body=field("purchaseDate","Purchase date",
      existing?.purchaseDate||core().localDate(),"date",{required:true})+
      '<div class="field"><label for="vf2-usd-person">Purchased by saver</label>'+
      '<select id="vf2-usd-person" name="personId" required>'+options+
      '</select></div>'+
      field("usdAmount","USD bought",existing?.usdAmount??"","number",
        {required:true,placeholder:"e.g. 200"})+
      field("mvrPerUsd","Bank rate (MVR per 1 USD)",
        existing?.mvrPerUsd??"","number",{required:true,placeholder:"e.g. 15.42"})+
      field("note","Note (optional)",existing?.note||"","text",
        {full:true,placeholder:"e.g. Good bank rate"})+
      '<p class="vf2-usd-preview" id="vf2-usd-preview" role="status" aria-live="polite">'+
      'Enter USD and the bank rate to see the MVR deduction.</p>'+
      '<p class="vf2-hint">Each transaction keeps its original bank rate. '+
      'The MVR paid will be removed from this saver’s available MVR savings; '+
      'your recorded monthly contribution total stays unchanged.</p>';
    showModal(existing?"Edit USD purchase":"Record USD purchase",body,data=>{
      let purchase;
      try {
        purchase=core().usdPurchaseInput(data);
        const current=Array.isArray(trip.usdPurchases)?trip.usdPurchases:[];
        if(current.length>=250&&!existing)
          throw Error("Maximum 250 USD purchases per trip.");
        const replacement={...purchase,id:existing?.id||generateId()};
        const candidate=existing?
          current.map(row=>row.id===existing.id?replacement:row):
          current.concat(replacement);
        core().ensureUsdSavingsCovered({...trip,usdPurchases:candidate});
        trip.usdPurchases=candidate;
        saveTrips(trip.id);
        notify("USD purchase queued. Check cloud save confirmation.");
        return true;
      } catch(err) {
        notify(errorText(err));
        return false;
      }
    });
    const preview=document.getElementById("vf2-usd-preview");
    const update=()=>{
      const form=document.getElementById("activeForm");
      if(!form||!preview)return;
      const row=Object.fromEntries(new FormData(form).entries());
      const previous=existing?.mvrCost||0;
      const saver=wallet.people.find(p=>p.id===row.personId);
      const available=(saver?.mvrAvailable||0)+
        (existing?.personId===row.personId?previous:0);
      const amount=Number(row.usdAmount),rate=Number(row.mvrPerUsd);
      if(!(amount>0&&rate>0)){
        preview.textContent="Enter USD and bank rate to calculate the MVR deduction.";
        return;
      }
      const cost=core().round(amount*rate);
      preview.textContent="MVR to deduct: "+m(cost)+
        " · Saver's available MVR: "+m(available)+
        (cost>available+0.005?" · Insufficient MVR savings":"");
    };
    document.getElementById("activeForm")?.addEventListener("input",update);
    document.getElementById("activeForm")?.addEventListener("change",update);
    update();
  }

  function deleteUsdPurchase(trip,id){
    if(!canStartTripEdit(trip.id))return;
    const purchases=Array.isArray(trip.usdPurchases)?trip.usdPurchases:[];
    const purchase=purchases.find(x=>x.id===id);
    if(!purchase)return;
    if(!window.confirm("Delete this USD purchase? Its MVR cost will return "+
      "to available savings and its USD amount will be removed. Continue?"))return;
    trip.usdPurchases=purchases.filter(x=>x.id!==id);
    saveTrips(trip.id);
    notify("USD purchase deletion queued. Check cloud save confirmation.");
    render();
  }

  function expenseForm(trip,existing=null){
    if(state.loadError||state.loading)return notify("Trip records are not available yet.");
    // A stable ID for this form prevents duplicate records when a network
    // request's outcome is uncertain and the user retries the same save.
    const formRecord = existing || { id: generateId(), revision: null };
    const date=existing?.expense_date||core().localDate();
    const categories=[...new Set([...core().CATEGORIES,
      ...Object.keys(trip.budgetCategories||{}),
      ...state.expenses.filter(x=>x.trip_id===trip.id).map(x=>x.category)])];
    const bookingOptions=scoped(TABLE.plan,trip.id);
    const bookingSelect='<div class="field"><label for="vf2-booking">Related booking (optional)</label>'+
      '<select id="vf2-booking" name="booking_id"><option value="">No linked booking</option>'+
      bookingOptions.map(p=>'<option value="'+h(p.id)+'" '+
        (existing?.booking_id===p.id?'selected':'')+'>'+h(p.title)+'</option>').join("")+
      '</select></div>';
    const body=field("expense_date","Expense date",date,"date",{required:true})+
      field("description","Description",existing?.description||"","text",{required:true})+
      selectField("category","Category",existing?.category||"Other",categories)+
      field("original_amount","Amount in chosen currency",existing?.original_amount??"","number",
        {required:true})+
      selectField("currency","Currency",existing?.currency||"MVR",["MVR","USD"])+
      field("exchange_rate","Bank rate: MVR per USD (only for USD)",
        existing?.currency==="USD"?existing.exchange_rate:15.42,"number")+
      selectField("entry_type","Entry type",existing?.entry_type||"expense",
        ["expense","refund"])+
      selectField("payment_status","Payment status",existing?.payment_status||"paid",
        ["paid","planned"])+
      bookingSelect+
      field("notes","Notes (optional)",existing?.notes||"","text",{full:true})+
      '<p id="vf2-form-message" class="vf2-form-message" role="alert"></p>';
    showModal(existing?"Edit expense":"Add expense",body,(form)=>{
      void submitEntry(TABLE.expenses,trip,form,formRecord);
      return false;
    });
  }
  function itineraryForm(trip,existing=null){
    if(state.loadError||state.loading)return notify("Trip records are not available yet.");
    const formRecord = existing || { id: generateId(), revision: null };
    const body=selectField("kind","Type",existing?.kind||"activity",
        core().KINDS)+
      field("title","Title",existing?.title||"","text",{required:true})+
      field("start_date","Date",existing?.start_date||trip.departure||
        core().localDate(),"date",{required:true})+
      field("start_time","Start time (destination local)",
        existing?.start_time?.slice(0,5)||"","time")+
      field("end_date","End date (optional)",existing?.end_date||"","date")+
      field("end_time","End time (optional)",existing?.end_time?.slice(0,5)||"","time")+
      field("time_zone","Destination time zone (optional)",
        existing?.time_zone||"","text",{placeholder:"Asia/Colombo"})+
      field("location","Location",existing?.location||"","text")+
      field("provider","Provider / airline / hotel",existing?.provider||"","text")+
      field("booking_reference","Booking reference",existing?.booking_reference||"","text")+
      selectField("booking_status","Booking status",
        existing?.booking_status||"idea",core().STATUSES)+
      field("committed_mvr","Committed estimate (MVR)",
        existing?.committed_mvr??0,"number")+
      field("notes","Notes",existing?.notes||"","text",{full:true})+
      '<p id="vf2-form-message" class="vf2-form-message" role="alert"></p>';
    showModal(existing?"Edit itinerary item":"Add itinerary item",body,(form)=>{
      void submitEntry(TABLE.plan,trip,form,formRecord);
      return false;
    });
  }
  function modalBusy(value,msg){
    const form=document.getElementById("activeForm");
    if(!form)return;
    form.querySelectorAll("button").forEach(b=>b.disabled=value);
    const close=document.getElementById("modalClose");
    if(close)close.disabled=value;
    const message=document.getElementById("vf2-form-message");
    if(message)message.textContent=msg||"";
  }
  async function submitEntry(table,trip,form,existing){
    if(state.writes>0)return;
    let body;
    try{
      body=table===TABLE.expenses?core().expenseInput(form):
        core().itineraryInput(form);
      if(body.booking_id &&
        !state.plans.some(x=>x.id===body.booking_id&&x.trip_id===trip.id))
        throw Error("Selected booking is no longer available.");
    }catch(err){modalBusy(false,errorText(err));return;}
    modalBusy(true,"Saving to Supabase...");
    try{
      const confirmed = await saveRecord(table,trip.id,body,existing);
      if (!confirmed) throw Error("Account changed; save confirmation unavailable.");
      closeModal();refreshView();notify("Change confirmed by Supabase.");
    }catch(err){
      modalBusy(false,"Save not confirmed: "+errorText(err)+
        ". Your recovery draft is preserved.");
      notify("Could not save; review this draft before logging out.");
      refreshView();
    }
  }
  async function saveRecord(table,tripId,body,existing=null){
    if(state.writes>0)throw Error("Finish the previous save first.");
    if(!cloudReady||!cloudUserId||state.account!==cloudUserId||
      state.loadError||state.loading)throw Error("Cloud workspace is not ready.");
    const user=cloudUserId,epoch=state.epoch;
    const id=existing?.id||generateId();
    const baseRevision=existing?.revision??null;
    const payload={...body,user_id:user,trip_id:tripId,id};
    let token=null;
    try {
      token=journal().store(user,table,id,tripId,payload,baseRevision);
      state.drafts=journal().list(user);
      state.unsafe=false;
    } catch(err) {
      state.unsafe=true;
      throw Error("Could not protect your local edit: "+errorText(err));
    }
    state.writes++;
    try{
      if(!navigator.onLine)throw Error("Offline: your local draft is preserved; reconnect to retry.");
      const query=supabaseClient.from(table);
      const result=baseRevision===null?
        await query.insert(payload).select("*"):
        await query.update(body).eq("user_id",user).eq("trip_id",tripId)
          .eq("id",id).eq("revision",baseRevision).select("*");
      if(result.error)throw result.error;
      if(!result.data||result.data.length!==1)throw Error(
        "Another device changed this record. Compare versions before replacing it.");
      if(state.epoch!==epoch||state.account!==user)return false;
      const list=table===TABLE.expenses?state.expenses:state.plans;
      const index=list.findIndex(x=>x.id===id);
      if(index>=0)list[index]=result.data[0];else list.push(result.data[0]);
      journal().forget(user,table,id,token);
      state.drafts=journal().list(user);
      state.unsafe=false;
      return true;
    }catch(err){
      try{state.drafts=journal().list(user);}
      catch(e){state.unsafe=true;}
      throw err;
    }finally{if(state.epoch===epoch)state.writes=Math.max(0,state.writes-1);}
  }
  async function deleteRecord(table,trip,id){
    if(state.writes>0||state.loadError||state.loading)
      return notify("Finish loading and saving first.");
    const arr=scoped(table,trip.id),record=arr.find(x=>x.id===id);
    if(!record)return;
    if(!window.confirm("Permanently delete "+(record.description||record.title)+
      "? A booking's linked expenses will remain recorded."))return;
    const user=state.account,epoch=state.epoch;
    state.writes++;
    try{
      const {data,error}=await supabaseClient.from(table).delete()
        .eq("user_id",user).eq("trip_id",trip.id).eq("id",id)
        .eq("revision",record.revision).select("id");
      if(error)throw error;
      if(!data||data.length!==1)throw Error("Deletion blocked: this record changed elsewhere.");
      if(state.epoch!==epoch)return;
      const list=table===TABLE.expenses?state.expenses:state.plans;
      const index=list.findIndex(x=>x.id===id);
      if(index>=0)list.splice(index,1);
      notify("Record deleted and confirmed in Supabase.");
      refreshView();
    }catch(e){notify("Deletion not confirmed: "+errorText(e));}
    finally{if(state.epoch===epoch)state.writes=Math.max(0,state.writes-1);}
  }
  function editCategories(trip){
    const keys=[...new Set([...core().CATEGORIES,...Object.keys(trip.budgetCategories||{})])];
    const body=keys.map((category,i)=>field("cat"+i,category+" budget (MVR)",
      trip.budgetCategories?.[category]??0,"number")).join("")+
      field("extraCategory","New custom category (optional)","","text",{full:true})+
      field("extraAmount","New category amount (MVR)",0,"number");
    showModal("Budget categories",body,form=>{
      const values={};
      try{
        keys.forEach((c,i)=>{const n=Number(form["cat"+i]);if(!Number.isFinite(n)||
          n<0||n>1e9)throw Error("Invalid category budget.");if(n>0)values[c]=core().round(n);});
        const name=String(form.extraCategory||"").trim();
        if(name) {
          if(name.length>70)throw Error("Category name is too long.");
          const amt=Number(form.extraAmount);
          if(!Number.isFinite(amt)||amt<0||amt>1e9)
            throw Error("Invalid new category amount.");
          values[name]=core().round(amt);
        }
      }catch(e){notify(errorText(e));return false;}
      trip.budgetCategories=values;
      saveTrips(trip.id);
      notify("Budget category update queued — check cloud save status.");
      return true;
    });
  }
  function download(text,filename,mime="application/json"){
    const url=URL.createObjectURL(new Blob([text],{type:mime}));
    const anchor=document.createElement("a");
    anchor.download=filename;anchor.href=url;
    document.body.appendChild(anchor);anchor.click();anchor.remove();
    setTimeout(()=>URL.revokeObjectURL(url),15000);
  }
  function exportCSV(trip){
    const cols=["Date","Category","Description","Currency","Original amount",
      "Bank rate","MVR amount","Entry type","Payment status","Booking","Notes"];
    const rows=scoped(TABLE.expenses,trip.id).map(e=>
      [e.expense_date,e.category,e.description,e.currency,e.original_amount,
        e.exchange_rate,e.amount_mvr,e.entry_type,e.payment_status,e.booking_id,e.notes]);
    download([cols,...rows].map(r=>r.map(core().csvSafe).join(",")).join("\r\n"),
      "voyafundra-expenses-"+trip.id+".csv","text/csv;charset=utf-8");
  }
  function report(trip){
    const expenses=scoped(TABLE.expenses,trip.id);
    const itinerary=scoped(TABLE.plan,trip.id);
    const summary=core().expenseSummary(expenses,trip.budget);
    const savings=core().saverForecast(trip);
    const usdWallet=core().usdSavingsWallet(trip);
    const check=core().checklistUpcoming(trip);
    return {
      format:"voyafundra-trip-report-v2",
      created_at:new Date().toISOString(),
      trip:{id:trip.id,name:trip.name,destination:trip.destination,
        departure:trip.departure,returnDate:trip.returnDate,status:trip.status,
        budget:trip.budget},
      finance:summary,savings,usdWallet,
      usdPurchases:Array.isArray(trip.usdPurchases)?trip.usdPurchases:[],
      expense_count:expenses.length,
      expenses:expenses.map(x=>({...x})),
      itinerary:itinerary.map(x=>({...x})),
      checklist:Array.isArray(trip.checklist)?trip.checklist:[],
      checklist_remaining:check.length
    };
  }
  function printReport(trip){
    const target=document.createElement("section");
    target.className="vf2-print-target";
    const info=report(trip);
    target.innerHTML='<h1>'+h(trip.name)+'</h1><p>'+
      h(trip.destination)+' · '+h(trip.departure)+' to '+h(trip.returnDate)+'</p>'+
      '<h2>Financial summary</h2><p>Budget: '+h(m(trip.budget))+
      ' · Saved: '+h(m(info.savings.totalSaved))+
      ' · MVR cash: '+h(m(info.usdWallet.mvrAvailable))+
      ' · USD held: '+h(usd(info.usdWallet.usdHeld))+
      ' · Actual spent: '+h(m(info.finance.spent))+
      ' · Remaining: '+h(m(info.finance.remaining))+'</p>'+
      '<h2>Expenses</h2>'+info.expenses.map(x=>
        '<p>'+h(x.expense_date)+' · '+h(x.description)+' · '+
        h(x.entry_type)+" "+h(m(x.amount_mvr))+'</p>').join("")+
      '<h2>Itinerary</h2>'+info.itinerary.map(x=>
        '<p>'+h(x.start_date)+' · '+h(x.title)+' · '+h(x.booking_status)+'</p>').join("")+
      '<h2>Checklist</h2>'+info.checklist.map(x=>
        '<p>'+(x.done?'✓ ':'□ ')+h(x.title)+'</p>').join("");
    document.body.appendChild(target);
    const cleanup=()=>target.remove();
    window.addEventListener("afterprint",cleanup,{once:true});
    window.print();
    // Fallback for browsers that never fire afterprint.
    setTimeout(cleanup,60000);
  }
  function reviewDrafts(){
    if(!state.drafts.length)return notify("No unconfirmed drafts remain.");
    const rows=state.drafts.map((x,i)=>
      '<article class="vf2-draft-row"><strong>'+h(x.table===TABLE.expenses?
        x.record.description:x.record.title)+'</strong>'+
      '<small>'+h(x.table===TABLE.expenses?"Expense":"Itinerary")+
      ' · '+h(x.writtenAt)+'</small>'+
      '<div class="vf2-actions">'+button("draft-compare","Compare", "btn-outline",String(i))+
      button("draft-discard","Discard", "btn-outline",String(i))+'</div></article>').join("");
    showModal("Unconfirmed local drafts",
      '<p class="vf2-hint">Drafts are stored only on this device. '+
      'Nothing is automatically uploaded. Keep this browser private.</p>'+
      '<div class="vf2-draft-list">'+rows+'</div>'+
      '<p id="vf2-form-message" role="alert"></p>',()=>false);
  }
  async function compareDraft(index){
    const draft=state.drafts[index];
    if(!draft)return;
    if(state.writes>0)return notify("Wait until saving finishes.");
    const {data,error}=await supabaseClient.from(draft.table).select("*")
      .eq("user_id",state.account).eq("trip_id",draft.tripId)
      .eq("id",draft.id).maybeSingle();
    if(error)return notify("Could not compare versions: "+errorText(error));
    state.reviewed={draft,remote:data,revision:data?.revision??null};
    const description=draft.table===TABLE.expenses?"expense":"itinerary";
    const panel='<p class="vf2-hint">This compares the full '+description+
      ' entry. If the cloud copy changed, saving the device copy can replace '+
      'those changes only after an explicit confirmation.</p>'+
      '<div class="vf2-compare"><div><strong>This device</strong><pre>'+
      h(JSON.stringify(draft.record,null,2))+'</pre></div>'+
      '<div><strong>Cloud</strong><pre>'+
      h(JSON.stringify(data||"Record not found",null,2))+
      '</pre></div></div>'+
      '<div class="vf2-actions">'+button("draft-keep-cloud","Use cloud / discard draft")+
      button("draft-retry","Save this device version")+'</div>'+
      '<p id="vf2-form-message" role="alert"></p>';
    showModal("Compare local and cloud "+description,panel,()=>false);
  }
  async function applyDraftChoice(choice){
    const review=state.reviewed;if(!review)return;
    const {draft,remote}=review;
    if(state.writes>0)return;
    if(choice==="cloud") {
      if(!window.confirm("Discard the unsaved local draft? The cloud record will not change."))return;
      try{
        journal().forget(draft.userId,draft.table,draft.id,draft.token);
        state.drafts=journal().list(state.account);
        state.reviewed=null;closeModal();
        await load(state.account);
        refreshView();
      }catch(e){notify(errorText(e));}return;
    }
    if(!window.confirm(
      remote && remote.revision!==draft.baseRevision?
        "The cloud entry changed after your draft. Replace the entire cloud entry with this device's version?":
        "Save this device's draft? It will be checked against the current cloud revision."
    ))return;
    const type=draft.table===TABLE.expenses?core().expenseInput:core().itineraryInput;
    let clean;try{clean=type(draft.record);}catch(e){return notify(errorText(e));}
    // A recovery of a never-saved item must retain its original ID,
    // otherwise linked bookings and idempotent retries would break.
    const original=remote?
      {id:remote.id,revision:remote.revision}:
      {id:draft.id,revision:null};
    try{
      // Compare against the revision shown above, not a newer silent refresh.
      await saveRecord(draft.table,draft.tripId,clean,original);
      state.reviewed=null;closeModal();refreshView();
      notify("Recovered record saved to cloud.");
    }catch(e){
      notify("Cloud version may have changed. Compare again: "+errorText(e));
    }
  }
  root.addEventListener("keydown",(event)=>{
    const current=event.target.closest?.("[data-vf2-tab]");
    if(!current)return;
    const all=[...root.querySelectorAll("[data-vf2-tab]")];
    const index=all.indexOf(current);
    if(index<0)return;
    let next=index;
    if(event.key==="ArrowRight")next=(index+1)%all.length;
    else if(event.key==="ArrowLeft")next=(index+all.length-1)%all.length;
    else if(event.key==="Home")next=0;
    else if(event.key==="End")next=all.length-1;
    else return;
    event.preventDefault();
    setTab(all[next].dataset.vf2Tab);
    all[next].focus({preventScroll:true});
  });
  root.addEventListener("click",async event=>{
    const b=event.target.closest("[data-vf2-action]");
    if(!b)return;
    const action=b.dataset.vf2Action,id=b.dataset.vf2Id;
    if(action.startsWith("tab-"))return setTab(action.slice(4));
    const trip=getSelectedTrip();
    if(action==="retry-load" && state.account) {
      await load(state.account);refreshView();return;
    }
    if(action==="review-drafts")return reviewDrafts();
    if(action==="draft-compare")return void compareDraft(Number(id));
    if(action==="draft-discard")return;
    if(!trip)return;
    if(!canStartTripEdit(trip.id)&&
      /^(expense|plan|category|usd-)/.test(action))return;
    if(action==="usd-buy")return usdPurchaseForm(trip);
    if(action==="usd-edit") {
      const purchase=(trip.usdPurchases||[]).find(x=>x.id===id);
      if(!purchase)return notify("USD purchase no longer exists. Refresh this trip.");
      return usdPurchaseForm(trip,purchase);
    }
    if(action==="usd-delete")return deleteUsdPurchase(trip,id);
    if(action==="expense-new")return expenseForm(trip);
    if(action==="expense-edit")return expenseForm(trip,
      scoped(TABLE.expenses,trip.id).find(x=>x.id===id));
    if(action==="expense-delete")return void deleteRecord(TABLE.expenses,trip,id);
    if(action==="plan-new")return itineraryForm(trip);
    if(action==="plan-edit")return itineraryForm(trip,
      scoped(TABLE.plan,trip.id).find(x=>x.id===id));
    if(action==="plan-delete")return void deleteRecord(TABLE.plan,trip,id);
    if(action==="category-edit")return editCategories(trip);
    if(action==="expense-csv")return exportCSV(trip);
    if(action==="report-print")return printReport(trip);
    if(action==="report-json")return download(
      JSON.stringify(report(trip),null,2),"voyafundra-trip-report-"+trip.id+".json");
  });
  document.getElementById("modalBody")?.addEventListener("click",event=>{
    const button=event.target.closest("[data-vf2-action]");
    if(!button)return;
    event.preventDefault();
    const action=button.dataset.vf2Action;
    if(action==="draft-compare")return void compareDraft(Number(button.dataset.vf2Id));
    if(action==="draft-discard"){
      const x=state.drafts[Number(button.dataset.vf2Id)];
      if(!x)return;
      if(!window.confirm("Discard this one unsaved draft without writing to the cloud?"))return;
      try{journal().forget(x.userId,x.table,x.id,x.token);
        state.drafts=journal().list(state.account);reviewDrafts();}
      catch(e){notify(errorText(e));}
    }
    if(action==="draft-keep-cloud"||action==="draft-retry"){
      void applyDraftChoice(action==="draft-keep-cloud"?"cloud":"local");
    }
  });
  window.voyafundraV2={
    status,reset,load,enhanceTrip,enhanceList,
    showDrafts:()=>{if(state.drafts.length)reviewDrafts();},
    exportRows:()=>({expenses:state.expenses.slice(),plan_items:state.plans.slice()}),
    reload:async()=>{if(state.account){await load(state.account);refreshView();}},
    expenseSummary:tripId=>core().expenseSummary(scoped(TABLE.expenses,tripId),
      trips.find(x=>x.id===tripId)?.budget||0),
    report,
  };
})();
````````

---

**End of exact Voyafundra production source snapshot.** The documentation branch does not modify any production application files. For new development, start from the verified `main` commit, not this docs branch.
