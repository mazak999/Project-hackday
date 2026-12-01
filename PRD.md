# Holiday Planner — Product Requirements Document
PRD revision 0.9 | Application v0.9 | 1 December 2026

Status: v0.8 user acceptance passed (10/10); v0.9 implemented, acceptance pending. Sections describing the target architecture and full release remain requirements, not claims of implementation.

## 1. Objective
Build a private, responsive personal annual-leave and travel planner for iPhone, iPad and desktop browsers. Deploy a static Progressive Web App (PWA) to GitHub Pages. No App Store distribution required.

## 2. Scope and defaults
- Initial leave year: 2027 (editable; default to current year on subsequent launches).
- Annual allowance: 30 days; previous-year carry-over: 5 days; purchased leave: 5 days; total: 40 days.
- Monday–Friday working week, England and Wales bank holidays, Europe/London home timezone; all configurable.
- Bank holidays are additional non-working days, not deducted from the 40-day entitlement. Allow manual overrides for employer-specific holidays.
- Personal single-user app, not an employer approval system. No real booking information in the repository or sample data.

- International Remote Working (IRW): 20 days per year, independent of annual and parental leave. Parental leave defaults to zero and is configurable.

## 3. Functional requirements
| ID | Requirement | Priority |
|---|---|---|
| FR01 | Create/edit annual allowance, purchased days, carry-over, adjustments and optional carry-over expiry per year | Must |
| FR02 | Dashboard: total, taken, planned, available, expired, bank holidays and next trip | Must |
| FR03 | Annual 12-month, monthly and chronological list calendar; colour-coded legend; previous/next year | Must |
| FR04 | Tap dates or choose inclusive date range to create/edit/delete leave; full or half days; confirmation before deletion | Must |
| FR05 | Trip title, destination, dates, status (draft/planned/confirmed/completed/cancelled), notes, travellers | Must |
| FR06 | Multiple flights, hotels, car rentals, trains, activities and custom itinerary items per trip | Must |
| FR07 | Automatically calculate leave required; exclude non-working days and prevent double counting overlaps | Must |
| FR08 | Save locally, export/import JSON, offline use after first load | Must |
| FR09 | Private authenticated cross-device sync | Must for full release |
| FR10 | Search trips and itinerary; filter by year/status | Should |
| FR11 | Optional cost tracking by currency, booking status and payment deadlines | Should |
| FR12 | Calendar .ics export; optional read-only school holiday overlays | Should |
| FR13 | Booking email parsing, attachment uploads and notifications | Later |
| FR14 | Separate annual, parental and IRW balances; AM/PM allocation including no-leave working slots | Must |
| FR15 | Continuous annual entitlement slider with independent category adjustments, manual input, half-day increments, save/discard | Must |
| FR16 | School holiday date ranges, annual/monthly overlay and duplicate-safe imports | Must |
| FR17 | Dedicated finances tab: trip budgets, expenses, currency conversion, paid/outstanding and optional payment deadline | Must |
| FR18 | Map tab: trip selector, editable stops, schematic coordinates and external map links | Should |
| FR19 | Destination-themed offline illustrations and booking category icons | Should |
| FR20 | Chronological itinerary grouped by booking start date, status and details | Must |
| FR21 | Per-trip preparation tasks with optional due dates, completion and removal; pending booking review list | Must |
| FR22 | Manual .ics export of selected trip and dated non-cancelled bookings | Must |
| FR23 | Non-destructive, repeat-safe plan imports; preserve existing user edits and entitlements | Must |

## 4. Visual specification
Use a clean, modern travel dashboard; light/dark mode, accessible contrast, blue leave, green public holidays, amber tentative plans, grey weekends. Use icons plus text, not colour alone. Target responsive navigation; current tabs: Overview, Calendar, Trips, Itinerary, Map, Finances, Settings. Financial amounts remain in Finances. IRW uses a distinct teal colour; school holidays use an outline. Destination illustrations are embedded, not downloaded photographs. Minimum 44px touch targets. Responsive layouts at 390px, 768px and 1280px; no horizontal overflow.

### Dashboard wireframe
```text
 Holiday Planner                         [2027 v]
 [Allowance 30] [Carry-over 5] [Purchased 5]
 [Total 40]     [Taken 0]      [Planned 4]
 [Available 36] [Expired 0]
 [====== leave usage / remaining chart ======]
 Next trip: Lapland | 24–31 March | 4 leave days
 [Open calendar]                     [+ New trip]
```
### Calendar wireframe — March 2027
```text
 <       March 2027        >     [Month | Year | List]
 Mon Tue Wed Thu Fri Sat Sun
  1   2   3   4   5   6   7
  8   9  10  11  12  13  14
 15  16  17  18  19  20  21
 22  23  24L 25L 26B 27W 28W
 29B 30L 31L
 L = leave; B = bank holiday; W = weekend
 [Lapland trip: 24–31 March] [Edit]
```
### Trip details wireframe
```text
 < Trips        Lapland 2027           [Edit]
 24–31 March | 8 calendar days | 4 leave days
 [Overview] [Itinerary] [Bookings] [Notes]
 24 Mar  Flight / car pickup
 24 Mar  Levi accommodation (5 nights)
 29 Mar  Rovaniemi accommodation (2 nights)
 31 Mar  Return flight / car return
 [+ Add booking or activity]
```
Use fictional or placeholder booking references. Trip dates are illustrative; do not seed real private details.

## 5. Leave calculation rules
Store dates as YYYY-MM-DD strings, not UTC timestamps. Iterate local calendar dates inclusively. Working days are configured weekdays minus bank holidays and employer non-working dates, unless explicitly overridden. Trip dates and leave dates are separate: default leave selection is all working dates in trip, editable independently. Allow standalone leave without a trip. Draft and cancelled leave do not reserve balance; planned and confirmed leave reserve it. Past reserved dates count as taken; future dates including today count as planned, unless manually marked taken. Completed status must not turn future dates into taken leave. Each date has at most 1 day total, with AM/PM slots to support half days. Reject overlapping slots; show conflict before saving. Split cross-year leave into the corresponding leave years. Default consumption order carry-over, annual allowance, purchased leave; configurable. Allocate chronologically, with expiry applied after the configured expiry date. No expiry unless explicitly set. Recompute deterministically when dates or allowances change. Available = entitlement + adjustments - taken - planned - expired. Show negative balances with a warning; permit explicit confirmation rather than silently clipping. Do not double count bank holidays or weekends. Distinguish future expiry risk from already expired leave.

### 5.1 IRW and parental leave
IRW has its own 20-day annual entitlement and used/planned/remaining counters. Parental leave has an independent configurable allowance. Neither consumes the 40-day annual entitlement. AM/PM slots may be annual, parental, IRW or no leave; no slot may count twice. School holidays are informational and do not change working-day rules. Overseas work dates must be explicitly allocated to IRW, not inferred from a destination. Planned example: 27 annual days and 10 IRW days leave 13 annual and 10 IRW days, assuming no other allocations. These are illustrative totals, not seeded personal records.

## 6. Data model
Target model: use TypeScript types and runtime validation (Zod). The current pilot uses plain JavaScript objects; see section 14. UUID primary keys, createdAt, updatedAt and schemaVersion. Store all user records under authenticated owner ID for sync.
- Settings: homeTimezone, bankHolidayRegion, workingWeek, leaveYearStart, theme, consumptionOrder.
- LeaveYear: year, annualAllowance, carryOver, purchased, adjustments[], carryOverExpiry (nullable).
- LeaveEntry: id, tripId (nullable), date, slot (AM/PM/full), status, notes.
- Trip: id, title, destination, startDate, endDate, status, travellers, notes.
- Booking: id, tripId, type, title, provider, reference, status, startLocal, endLocal, startTimezone, endTimezone, location, URL, notes, costAmount, currency, typeSpecificDetails.
- Flight details: airline, flight number, origin/destination airport, departure/arrival local dates/times and timezones, terminal, seat, baggage.
- Hotel details: property, address, check-in/out, room type, guests, contact.
- Car rental: provider, pickup/drop-off location and time, vehicle class, insurance notes.
- Activity: location, start/end, operator, reservation reference.
- HolidayOverride: date, label, working/non-working.
- LeaveYear extension: parental and IRW allowances; LeaveEntry extension: allocation type.
- SchoolHoliday: start/end inclusive, label; future optional child/school association.
- Expense: category, description, original amount, currency, manual GBP-per-unit rate, paid amount, optional payment deadline; trip budget in GBP.
- MapStop: name/address, optional latitude/longitude, notes, trip association.
- Task: title, optional due date, completion flag, trip association.
- Booking extension: website URL, train category, chronological start/end and status; destination-local time notes.
Do not store payment card numbers, passport scans or passwords. Validate imported JSON and display preview before replacing data. Preserve relationships and offer export before destructive import.

## 7. Technical architecture
Target full-release architecture (not yet implemented): React + TypeScript + Vite; React Router using hash routing for GitHub Pages; date-fns for date arithmetic; IndexedDB via Dexie; Vitest and React Testing Library; Playwright for end-to-end tests; vite-plugin-pwa for manifest/service worker. Use npm and a supported Node LTS version. Keep dependencies minimal. Fetch UK bank holidays from https://www.gov.uk/bank-holidays.json with a cached fallback and visible last-refresh date; allow manual corrections. Never cache private API responses in the service worker.

GitHub Pages is static hosting, not a database or authentication service. MVP is local-only, with JSON transfer between devices. For full cross-device release use Supabase Auth (email magic link or OTP), Postgres with row-level security for every private table, and a local IndexedDB cache. Public anon/publishable key only in client; never expose service-role keys. Restrict signups to the intended user or invite-only configuration. Configure allowed redirect URLs for deployed site. Use authenticated owner-scoped queries and test access denial with a second account. Sync using server revisions and optimistic concurrency; queue offline edits, preserve deletions with tombstones, show sync status and surface conflicts rather than silently overwriting. Clear local private data on logout after warning about unsynced changes. No private data in Git, public assets, logs or analytics. Device storage is not a substitute for backups. GitHub Pages site may be publicly accessible even when repository is private; protect data at backend, not by hiding the URL.

## 8. Target repository layout
```text
holiday-planner/
  PRD.md
  README.md
  package.json
  vite.config.ts
  src/
    components/
    features/dashboard/
    features/calendar/
    features/trips/
    features/settings/
    domain/leave/
    data/
    sync/
    tests/
  public/icons/
  supabase/migrations/
  .github/workflows/deploy.yml
  .env.example
  .gitignore
```

## 9. Acceptance tests
- 30 + 5 + 5 = 40 initial entitlement.
- March 24–31 2027 consumes 4 days with England/Wales Good Friday and Easter Monday excluded; remaining 36 if no other leave.
- A weekend-only trip consumes zero. Half-day consumes 0.5. AM + PM consumes 1; overlapping full day is rejected.
- Editing/deleting/cancelling leave updates counters immediately; draft does not reserve leave.
- Cross-year trip correctly splits leave; leap day handled; daylight saving does not change day counts.
- Carry-over expiry and allocation tested before, on and after expiry; no expiry by default.
- Multiple bookings can be added, edited and deleted without changing leave dates.
- Refresh/restart preserves data; offline edits survive; JSON round trip preserves records.
- iPhone Safari, iPad Safari and desktop browser layouts usable; PWA install instructions available.
- Full release: authenticated sync across devices, offline conflict resolution and owner isolation verified; no secrets in built bundle.

## 10. Original full-release delivery plan (revised status in section 15)
1. Scaffold repository, domain types and tested leave calculation engine.
2. Build dashboard, calendar, trip CRUD, settings and responsive navigation.
3. Implement itinerary CRUD, IndexedDB persistence, JSON backup and PWA offline support.
4. Deploy MVP to GitHub Pages via Actions and test on Apple devices.
5. Add Supabase authentication, private sync and conflict handling; test security before storing real bookings across devices.
6. Add optional costs, calendar export and school holiday overlays.

## 11. Target deployment instructions (not yet executed)
On Mac Mini install Node LTS and Git. Create a GitHub repository named holiday-planner, clone it, copy this file as PRD.md, then open the repository in Codex. For project Pages set Vite base to /holiday-planner/ (or derive from repository name); configure PWA scope and start URL to match. Use GitHub Actions workflow with npm ci, npm test, npm run build, upload-pages-artifact for dist and deploy-pages. Set repository Settings > Pages > Source to GitHub Actions. Use least-privilege workflow permissions (contents read, pages write, id-token write for deployment). Verify deployment URL shown by GitHub. On iPhone/iPad open site in Safari, Share > Add to Home Screen. For local testing use npm run dev -- --host 0.0.0.0 and Mac LAN IP on same trusted Wi-Fi; production HTTPS is required for normal service-worker operation.

## 12. Original Codex prompt (for future architecture migration)
Read PRD.md completely. Implement milestones 1–4 as a working responsive PWA, not merely a mockup. Start with a concise implementation plan and identify ambiguities. Use the specified stack, build and test the leave calculation engine first, then implement dashboard, calendar, trip and booking editing, settings, local persistence and backup. Add realistic fictional demo data only as an opt-in. Create README with local run and GitHub Pages deployment steps, and a deployment workflow. Run tests and production build; fix failures. Do not claim cross-device sync is implemented until milestone 5 is completed and verified. Do not commit credentials or real personal booking information. Summarise changes, test results, limitations and next steps. Do not push or publish without my approval.

## 13. Open decisions
Confirm actual leave year start, carry-over expiry, employer-specific non-working days and consumption order. Confirm whether shared family access is wanted later. Supabase is a proposed backend, not an existing configured service. Hosting costs and quotas should be checked before enabling sync. A standalone pilot exists through v0.9; no verified GitHub Pages deployment or authenticated sync exists.


## 14. Current implementation baseline (v0.9)
The working pilot is a single HTML file with embedded CSS and JavaScript, developed privately in Textastic/iCloud and opened in a browser. It does not require a build tool or backend. Browser localStorage uses key `holiday-pilot-v1`; backups are JSON. The default year is 2027. Browser storage is origin-specific; export before upgrading or moving devices. Do not commit personal-data import fixtures, booking references or actual financial records to a public repository.

| Release | Delivered scope | Evidence/status |
|---|---|---|
| 0.2 | Basic trip planning, working-day calculations, standalone HTML | User reported 6/7 tests passed |
| 0.3 | Annual/month calendar, graphical counters, navigation | Implemented; full acceptance not recorded |
| 0.4 | Parental leave, mixed half-day allocation, multiple structured bookings | User reported 10/10 passed |
| 0.5 | Finances, budgets, manual FX, school overlays | Implemented; separate acceptance not recorded |
| 0.6 | Continuous entitlement slider, booking URLs, finance isolation | Implemented; separate acceptance not recorded |
| 0.7 | Schematic map, editable stops, external map links, school/holiday imports | User confirmed school holidays working; not all map tests reported |
| 0.8 | 20-day IRW, half-day IRW, offline illustrations, booking icons | User reported 10/10 passed |
| 0.9 | Itinerary, tasks, payment deadlines, train category, .ics export | Source inspected; prior syntax validation reported; user acceptance pending |

### 14.1 Current storage and behaviour
The pilot stores allowances by year and trips with nested day overrides, bookings, expenses, map stops and tasks. The existing storage key and records must remain compatible across upgrades. It uses planned/taken trip status for counters; the richer lifecycle, expiry and configurable working rules in the original requirements remain to be fully verified or implemented. Do not assume every original acceptance test has passed. Map stops use optional coordinates and Google Maps links, not an embedded routable street map. The illustrations are embedded graphics. Exchange rates are manual, not live. No automated booking, payment, notification or calendar synchronisation is provided.

### 14.2 Itinerary and calendar export
Select a non-cancelled trip overlapping the selected year. Sort non-cancelled bookings by start date/time, grouping undated bookings separately. Show category icon, title, time, end, status and details. Pending bookings appear as review items; personal tasks can be added, checked and removed with optional due dates. Export selected trip and dated non-cancelled bookings as all-day iCalendar events with exclusive end dates and local times in descriptions. Explicit booking-reference fields are excluded, but free-text details may still contain sensitive information; review before sharing. Repeated imports may duplicate events. Actual timed timezone-aware events and two-way sync are future work.

### 14.3 v0.8 user acceptance evidence
All ten reported passed: existing trips/bookings retained; annual entitlement 40; IRW default 20; existing overseas work converted; IRW balance; calendar display; half-day IRW; destination illustrations; booking icons; persistence after refresh.

### 14.4 v0.9 acceptance checklist (pending)
- [ ] Existing v0.8 data retained; annual and IRW balances unchanged.
- [ ] Itinerary tab and trip selector work; bookings chronological.
- [ ] Pending bookings appear in preparation list.
- [ ] Personal tasks and due dates save; completion survives refresh; removal works.
- [ ] Payment deadlines save and remain visible in Finances.
- [ ] Train category works.
- [ ] Calendar export downloads and imports into Apple Calendar with correct dates; cancelled/undated bookings excluded.
- [ ] Verify Outlook/Google Calendar compatibility, backup round trip, and iPhone/iPad/desktop layouts.

## 15. Revised roadmap and release gates
- v0.9: complete acceptance and fix regressions before advancing.
- v0.10 (proposed): integrated interactive geographical maps and mobile usability; assess map provider, privacy, offline fallback and routing limitations.
- v0.11 (proposed): secure cross-device sync, authentication, conflict handling and migration from local storage; verify owner isolation before using real data.
- v1.0 (proposed): installable PWA, offline support, production deployment, accessibility, backup/recovery and documentation. Decide whether to migrate to the original React stack before release. No public deployment without approval.

## 16. Development handover
Use the tested v0.8 and current v0.9 HTML as implementation references. Preserve user data and the 40-day annual / 20-day IRW defaults. Run regression tests and record actual results, not assumed passes. Keep PRD.md, README.md and CHANGELOG.md alongside the app. Repository access and deployment remain unverified; do not claim a commit or push until confirmed. Personal trip imports must be separated from publishable source before release.
