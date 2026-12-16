# SPECS-testing.md — CRM Testing Approach

Testing for this project is split across two stacks: Playwright API tests for the backend and Vitest unit tests for the frontend.

---

## Cross-references

- Endpoint details, route auth, error shapes → `SPECS-backend.md`
- Entity schemas, fixture row counts, SQLite quirks → `SPECS-database.md`
- Component behavior, service contracts, guard logic → `SPECS-frontend.md`
- Starting the app, ports, `start.sh` → `SPECS-infrastructure.md`

---

## Backend Tests — @playwright/test

### Framework and location

- **Runner:** `@playwright/test` 1.52 — the only backend test runner
- **Test directory:** `backend/src/test/` — directory and files exist; the first spec files have been written
- **Config:** `backend/playwright.config.ts` — exists at the repo root of the backend package
- **Base URL:** `http://localhost:7070`
- **Parallelism:** `fullyParallel: false`, `workers: 1` — tests run serially to avoid SQLite write conflicts

### Run commands

```bash
cd backend && npx playwright test          # full suite
cd backend && npm test                     # alias (maps to "playwright test" in package.json)
cd backend && npx playwright test src/test/<file>.spec.ts   # single file
cd backend && npx playwright test -g "<test title>"          # targeted by title
```

### Global setup

The Playwright suite runs against its own database file, `backend/data/crmdb.test.sqlite` — never the shared development database (`backend/data/crmdb.sqlite`), and never a configured Turso database. Selection happens via `NODE_ENV=test`, set at the top of `backend/playwright.config.ts`, above `defineConfig`, so both the spawned backend process and the test-runner process (which also opens the DB directly, e.g. for `resetDatabase()`) agree on the same file. `backend/src/config/db.ts` checks `NODE_ENV=test` *before* `TURSO_DATABASE_URL`, so a stray Turso credential left in a developer's shell can never route the suite's destructive resets (`resetDatabase()`, `ticketService.resetAll()`) at a real cloud database.

`backend/src/test/globalSetup.ts` runs before the suite:
1. Kills any existing process on port 7070.
2. Deletes the test DB file plus its `-journal`, `-wal`, and `-shm` sidecar files, so every run starts from a fresh, empty database. Unconditional — this always runs, since `db.ts` always resolves to the local test file under `NODE_ENV=test`.
3. Spawns the backend child process (`tsx src/index.ts`) with `NODE_ENV=test`, a fixed `AGENT_API_TOKEN` (exported as `TEST_AGENT_TOKEN`), and `AGENT_AUTH_ALLOW_LOOPBACK=1` — this bypasses the agent-token check for requests from localhost during the test run, so tests hitting agent-token-gated routes without a token from a loopback context may see a different status (e.g. 404 instead of 401) than a real deployment would return.
4. Polls `GET /api/health` until the backend responds (30 s deadline).
5. Returns a teardown function that SIGTERM-kills the backend.

Also in `globalSetup`:
- Sets `GH_DISPATCH_TOKEN=''`. No test makes a GitHub call.
- Sets `CONTRACT_COVERAGE_FILE` to `backend/data/contract-coverage.7070.test.jsonl`.

Specs that import `app.ts` must use `import type` for type-only names. A value import starts the app inside the test runner.

### Response check (test mode)

In `NODE_ENV=test` the backend checks every JSON response against the API contract.

- Violation → HTTP 500, message `Antwort verletzt API-Vertrag …`.
- Log line: `[contract] <operationId> <status> <pointer>: <reason>`.
- Example: `[contract] getFirma 200 /telefon: must be string`.
- Read it as: operation, status sent, JSON pointer to the bad field, why it failed.
- Fix the code or the contract. Never mute the check.
- `CONTRACT_RESPONSE_CHECK=off` works only in test mode. See `SPECS-infrastructure.md`.

### Contract tests

| File | Checks |
|------|--------|
| `contract-routes.spec.ts` | Every contract operation has a matching route, and the reverse |
| `contract-route-chain.spec.ts` | Middleware order per route: guards, then `specValidate` |
| `contract-access.spec.ts` | Pinned sets: public, admin-only, agent-token bypass. Fallthrough. Bypass blockers |
| `contract-lists.spec.ts` | Enum lists, sort fields, default sorts, roles, permissions match code and DB |
| `contract-coverage` (project) | Every operation answers 2xx at least once |
| `contract-runtime.spec.ts` | Validation runtime behavior |
| `runtime-modes.spec.ts` | `NODE_ENV` modes: test-login, response check, `/api/docs` |
| `behavior-changes.spec.ts` | Approved behavior changes versus the old Zod code |
| `golden-errors.spec.ts` | Error answers against recorded Zod answers |
| `format-parity.spec.ts` | `email` and `uri` verdicts against recorded Zod verdicts |
| `input-validation.spec.ts` | Bad input → 400 with `fieldErrors` |
| `input-completeness.spec.ts` | Every input field of every write operation gets checked |
| `contract-smoke.spec.ts` | One minimal 2xx call per operation no other spec calls. Feeds the coverage project. Creates one Firma tree and deletes it again |
| `docs-page.spec.ts` | `/api/docs`, its assets and `/api/openapi.json` per runtime mode. Runs in-process on ephemeral ports, never 7070 |

Coverage project `contract-coverage`:
- Runs after the other projects.
- Reads `backend/data/contract-coverage.7070.test.jsonl`.
- Fails when any operation never answered 2xx.
- Filtered runs (`-g`, single file) fail by design. They skip operations. Run the full suite.
- Exemptions: `contract-coverage-exemptions.ts`. Goal: empty list. Each entry needs a real reason.
- Shared helpers for the contract specs: `contract-helpers.ts` (bundle loader).

Golden errors:
- Fixtures: `golden-errors.json` and `golden-corpus.ts`. They hold recorded Zod answers.
- Approved German replacements go through `expectGerman`. Add new ones only with approval.

Because the suite never opens `crmdb.sqlite`, running `npm test` no longer wipes tickets or other data a human or agent left in the shared development database.

### Authentication

#### Standard login (password-based)

POST `/api/auth/login` with `{ benutzername, passwort }`. On success, the server sets a `JSESSIONID` session cookie. Playwright's `APIRequestContext` stores the cookie automatically.

```ts
// helpers.ts — loginCtx()
const ctx = await playwrightRequest.newContext({ baseURL: 'http://localhost:7070' });
await ctx.post('/api/auth/login', { data: { benutzername: 'admin', passwort: 'admin123' } });
// ctx now carries the JSESSIONID cookie; reuse it across all tests in a describe block
```

#### Passwordless test-login helper

`POST /api/auth/test-login` accepts `{ benutzername }` with no password. It creates a valid session for the named user. Available only when `NODE_ENV` is `development` or `test`; returns 404 otherwise (including unset).

This endpoint is intended for test speed when the test cares about session state but not about the login flow itself. The standard login endpoint is used when the login flow is under test.

**Note:** `test-login` exists only in development and test mode. Most tests log in with `loginCtx()`. A few call `test-login` directly: `input-validation.spec.ts`, `contract-smoke.spec.ts`, `behavior-changes.spec.ts`, `runtime-modes.spec.ts`. The `contract-coverage` project needs one 2xx answer from it (`contract-smoke.spec.ts`).

#### Session reuse pattern

Create one `APIRequestContext` per user role in `test.beforeAll`, log in once, and reuse the context across all tests in the suite. Dispose in `test.afterAll`.

```ts
let adminCtx: APIRequestContext;
let anonCtx: APIRequestContext;

test.beforeAll(async () => {
  adminCtx = await loginCtx('admin', 'admin123');  // helper from helpers.ts
  anonCtx = await playwrightRequest.newContext({ baseURL: BASE_URL });
});

test.afterAll(async () => {
  await adminCtx.dispose();
  await anonCtx.dispose();
});
```

### Authorization fixtures

Three hardcoded users (defined in `backend/src/config/users.ts`):

| Username | Password  | Roles   |
|----------|-----------|---------|
| admin    | admin123  | ADMIN   |
| user     | test123   | USER    |
| demo     | demo1234  | ADMIN   |

Roles are stored bare in `users.ts` (`ADMIN` / `USER`); the auth wire format prefixes them (`ROLE_ADMIN`). Only `user` lacks the ADMIN role — use it to test `requireRole('ADMIN')` 403 paths.

All three currently hold the full 7-permission set (`FIRMEN`, `PERSONEN`, `ABTEILUNGEN`, `ADRESSEN`, `AKTIVITAETEN`, `CHANCEN`, `BENUTZERVERWALTUNG`). When a new permission is added that not all users hold, test the 403 path with the user who lacks it. If no such user exists yet, document the gap in the test file rather than fabricating credentials.

### Shared helpers (`backend/src/test/helpers.ts`)

| Helper | Purpose |
|--------|---------|
| `loginCtx(benutzername, passwort)` | Creates a new `APIRequestContext` and logs in; returns the context with cookie. |
| `login(request, benutzername, passwort)` | Logs in on an existing context. |
| `resetDatabase()` | Deletes all rows in reverse FK order (including `szenario`), then re-seeds CRM data via `runDataMigration()`, agent tasks via `seedAgentTasks()` (fixed IDs 1–23), and the Standard-Szenario via `seedSzenario()` (id=1). |

### SQLite quirks in tests

- **Dates:** stored and returned as ISO-8601 text strings. Assert with string equality, not `Date` equality.
- **Monetary values:** stored as REAL. Use `toBeCloseTo` for computed amounts where floating-point drift is possible.
- **`@libsql/client` is async:** every raw DB call `await`s `client.execute(...)` / `client.batch(...)` inside helpers — no synchronous better-sqlite3 calls.
- **Foreign keys:** `PRAGMA foreign_keys = ON` is set once at startup in `config/migrate.ts` (standalone `execute`, never inside a batch). The `resetDatabase()` helper temporarily disables it with `OFF` for the bulk delete, then re-enables it.

### Fixture row counts

Seeded by `backend/src/seed/fixture.json` when the database is empty. These are the counts in the fixture file (verified against the actual file):

| Entity      | Rows |
|-------------|------|
| Firma       | 25   |
| Abteilung   | 50   |
| Person      | 100  |
| Adresse     | 100  |
| Aktivitaet  | 75   |
| Chance      | 40   |

No Gehalt or Vertrag seed rows exist in the fixture.

### What to test (backend)

For every route added or changed in `backend/src/routes/*.ts`:

1. **Happy path** — valid input, expected status code, expected response shape
2. **Authorization** — unauthenticated request returns 401; wrong role/permission returns 403
3. **Validation** — missing required fields, invalid types, and boundary values return 400 with a `fieldErrors` object
4. **Not found** — unknown id returns 404 with the standard error body
5. **Side effects** — for write routes, verify the mutation actually persisted (re-fetch the record)

For services, test through the HTTP route boundary unless the service logic is too complex or isolated to reach that way.

### Test file conventions

- One file per route file: `backend/src/test/<entity>.spec.ts`
- Group with `test.describe`; set up contexts in `test.beforeAll`/`test.beforeEach`
- Use `test.step(...)` for multi-phase tests to make failure output readable
- One assertion per behavior; do not bundle unrelated `expect` calls in one `test` block
- Clean up created rows in `afterAll` — or call `resetDatabase()` in `beforeAll` and accept that the suite is mutation-safe only when run in isolation

### Error response shape

All error responses follow:
```json
{ "status": 404, "message": "...", "timestamp": "...", "fieldErrors": { } }
```
`fieldErrors` is present on 400 validation errors (keyed by field name). See `middleware/errorHandler.ts`.

### Pagination response shape

```json
{ "content": [...], "totalElements": 25, "totalPages": 3, "size": 10, "number": 0, "first": true, "last": false }
```
`number` is 0-indexed. See `SPECS-backend.md` for sort and pagination parameter details.

### Existing test files

| File | Routes / concerns covered |
|------|--------------------------|
| `auth.spec.ts` | POST `/api/auth/login`, GET `/api/auth/me`, POST `/api/auth/logout` |
| `firmen-crud.spec.ts` | GET/POST/PUT/DELETE `/api/firmen` and `/api/firmen/:id` |
| `adressen-coords.spec.ts` | GET/POST/PUT `/api/adressen` — latitude/longitude fields |
| `adressen-typ.spec.ts` | GET/POST/PUT `/api/adressen` — `typ` field (WORK, HOME, null) |
| `adressen-search.spec.ts` | GET `/api/adressen?search=<term>` — city substring match, case-insensitive, empty-result handling, anon 401 |
| `aktivitaeten-crud.spec.ts` | GET `/api/aktivitaeten` (paginated) and `/all`, POST/PUT/DELETE `/api/aktivitaeten/:id` — full CRUD, `datum` DESC sort, 404 on unknown id, anon 401 |
| `agentTasks.spec.ts` | GET `/api/agent-tasks/next`, POST `/:id/reject`, POST `/:id/done`, GET `/api/agent-tasks`, GET `/api/agent-tasks/summary`, POST `/api/agent-tasks/reset` — plus the derived `ticketId` field on the single read, the paginated list, and `/next`: newest-linked-ticket-wins, `null` when unlinked, `null` after the linked ticket is deleted |
| `agentTaskSeed.spec.ts` | `seedAgentTasks()` idempotency — 23 fixed-ID rows survive repeated seeding; per-source counts (7 EMAIL / 4 GITHUB_ISSUE / 6 APP_LOG / 6 ERROR_REPORT); `AGENT_TASK_SEED` row 23 reworded title/subject/body (Chancen-Notiz), asserted against the exported constant, not the live DB |
| `chancen-phase-filter.spec.ts` | GET `/api/chancen?phase=<value>` — per-phase filtering and invalid-phase 400 |
| `chancen-search.spec.ts` | GET `/api/chancen?search=<term>` — case-insensitive title search, combined search+phase filter |
| `cron.spec.ts` | GET `/api/cron/agent-tasks`, POST `/api/cron/runs/:id/complete`, GET `/api/cron/runs`, GET `/api/cron/jobs` |
| `health.spec.ts` | GET `/api/health` — status, timestamp, version fields |
| `personen-filter.spec.ts` | GET `/api/personen?abteilungId=<id>` — department filter, combined abteilungId+search |
| `sessions-persistence.spec.ts` | Session row creation on login, cross-request persistence, DB row deletion on logout |
| `szenario.spec.ts` | GET/POST/PUT/DELETE `/api/szenarien` and `/:id` — CRUD, works/waits JSON round-trip, array-length and duration-bound validation, duplicate-name 409, seeded Standard-Szenario (id=1) |
| `tickets.spec.ts` | Kanban lifecycle across `/api/tickets` — `/next`, `/:id/start`, `/:id/done`, `/:id/ask`, `/:id/comments`, `/:id/wont-do`, PATCH `/:id/status` and `/:id/owner`, POST `/api/tickets`, `/:id/hand-to-ai`, `/board`, `/summary`, `/reset` — auth matrix: agent-token-or-admin-session on start/done/ask/board/status/owner/comments/create/GET :id; `/next` stays agent-token-only (GET-based CSRF surface) — plus `fullyReady` (create default/on/off, comment-reset, unrelated updates leave it untouched) and `agentTaskId` (create with/without a link, unknown-id 400 naming `fieldErrors.agentTaskId`, non-integer 400, value unchanged across all read/update endpoints) |
| `ticketFullyReadyMigration.spec.ts` | `ensureTicketFullyReadyColumn()` — safe to call twice; re-adds the column after a simulated pre-existing DB (`DROP COLUMN`), existing rows read back the default `0` |
| `ticketAgentTaskIdMigration.spec.ts` | `ensureTicketAgentTaskIdColumn()` — safe to call twice, with both the column and `idx_ticket_agentTaskId` present after each call; restores both the column and the index, in that order, after a simulated pre-existing DB (`DROP INDEX` then `DROP COLUMN`) |

---

## Frontend Tests — Vitest

### Framework and location

- **Runner:** Vitest 4 with jsdom via the `@angular/build:unit-test` builder (no browser needed; Karma/Jasmine were replaced in December 2026)
- **Config:** `test` target in `frontend/angular.json` (builder, `buildTarget`, `setupFiles`) and `frontend/tsconfig.spec.json` (types `vitest/globals`). There is no `karma.conf.js` and no `vitest.config.ts`. `frontend/src/test-setup.ts` restores jsdom's `localStorage`/`sessionStorage` (Node 25+ ships a broken global `localStorage`).
- **Globals:** `describe`, `it`, `expect`, `vi`, `beforeEach` etc. are global (no imports needed). Mocks use `vi.fn()` / `vi.spyOn()`; the helper `mockObject<T>({...})` in `frontend/src/testing/mock-object.ts` types a partial mock object as `MockedObject<T>`.
- **Async:** specs run without a ProxyZone, so `fakeAsync`/`tick` are not available. Use `async` tests with `await flushMicrotasks()` (`frontend/src/testing/flush-microtasks.ts`) or `await fixture.whenStable()`.
- **Class fields:** the Vite SSR transform freezes imported bindings used directly as class-field initializers at class definition time. If such a field comes from a module that is shared between several specs, it can be `undefined` in tests. Copy the value (`[...CONST]`, `{ ...CONST }`) instead of assigning it directly (see `rechner.component.ts`).
- **Test files:** colocated with source — `foo.component.spec.ts` lives next to `foo.component.ts`

### Run commands

```bash
cd frontend && npx ng test                 # watch mode (development)
cd frontend && npx ng test --watch=false --include src/app/foo/foo.component.spec.ts   # single spec file
cd frontend && npm test                    # alias (maps to "ng test")
cd frontend && npm run test:ci             # single CI run — watch=false (preferred)
```

The `test:ci` script maps to `ng test --configuration=ci`. The `ci` configuration in `angular.json` sets `watch: false`.

### What to test (frontend)

For every new **component**:
1. Component instantiates without errors (`expect(component).toBeTruthy()`)
2. Template renders the correct data for given inputs (`fixture.detectChanges()` + DOM query)
3. User interactions (click, form submit) trigger the expected service method or emit the expected output
4. `@if`/`@for` branches render correct content for each state (loading, data, empty, error)
5. Edit-mode forms populate via `patchValue()` when the route provides an `id` param

For every new **service**:
1. HTTP methods call the right URL with the right body/params — use `HttpTestingController`
2. Pagination index conversion is correct (NgbPagination is 1-indexed, backend is 0-indexed: component passes `this.currentPage - 1` to the service)
3. Error responses are surfaced/handled as documented

For every new **guard**:
1. Returns `true` when the user has the required permission or role
2. Redirects (and returns `false`) when permission is missing
3. Redirects when `currentUser` is null (unauthenticated)

### TestBed setup for standalone components

Angular 21 components are standalone by default. Tests import the component under test directly, not a module wrapper:

```ts
await TestBed.configureTestingModule({
  imports: [SidebarComponent],            // standalone component imports itself
  providers: [
    provideRouter([]),
    provideHttpClient(),
    provideHttpClientTesting(),
    { provide: AuthService, useValue: mockAuthService },
  ],
}).compileComponents();
```

Provide `HttpClientTestingModule` (or `provideHttpClient()` + `provideHttpClientTesting()`) for any component or service that makes HTTP calls. Never let real HTTP requests escape in unit tests.

### Dependency injection in tests

Angular 21 uses `inject()` inside components. Override dependencies via TestBed providers:

```ts
const userSignal = signal<BenutzerInfo | null>(null);
mockAuthService = { currentUser: userSignal };
{ provide: AuthService, useValue: mockAuthService }
```

For components using `inject()` that cannot be overridden by a provider, use `TestBed.overrideComponent`.

### Angular 21 template patterns

- Only `@if`, `@for`, `@switch` in templates — never `*ngIf`/`*ngFor`
- Every `@for` block requires a `track` expression
- No `fakeAsync`/`tick()` (no ProxyZone under Vitest): use `async` tests with `await flushMicrotasks()`, `await fixture.whenStable()` or `vi.useFakeTimers()`; avoid real delays

### Typed model factories and ApiClient specs

- `core/testing/model-factories.ts` builds typed models for specs. Factories return the contract aliases from `core/models/`.
- Specs use factories, never hand-written object literals with casts.
- `ApiClient` has its own specs. Services still verify URLs with `HttpTestingController`.
- `core/api/api-client.spec.ts` covers URL building, query params, request body, 204 answers and HTTP method.
- `core/api/api-client.type-check.ts` and `core/api/page.type-check.ts` are compile-time checks (`@ts-expect-error`, type assertions). `ng build` compiles them. The test runner never runs them.

### Key test locations

| Concern | Path |
|---------|------|
| Feature components | `frontend/src/app/features/<entity>/` |
| Models | `frontend/src/app/core/models/` |
| Model factories | `frontend/src/app/core/testing/model-factories.ts` |
| ApiClient | `frontend/src/app/core/api/` |
| Services | `frontend/src/app/core/services/` |
| Guards | `frontend/src/app/core/guards/` |

### Existing spec files

| File (path relative to `frontend/src/app/`) | Covers |
|---------------------------------------------|--------|
| `core/api/api-client.spec.ts` | `ApiClient` — URL building with path params, query params, request body, 204 answers, HTTP method |
| `core/services/layout.service.spec.ts` | `LayoutService` (collapsed signal, localStorage persistence, toggle) |
| `core/services/agent-task.service.spec.ts` | `AgentTaskService` HTTP methods and URL shapes |
| `core/services/cron.service.spec.ts` | `CronService` HTTP methods and URL shapes |
| `core/services/person.service.spec.ts` | `PersonService` — pagination index conversion, HTTP calls |
| `core/services/szenario.service.spec.ts` | `SzenarioService` — CRUD HTTP methods and URL shapes |
| `core/services/ticket.service.spec.ts` | `TicketService` — board/summary/CRUD HTTP methods, query params, status/owner transitions |
| `core/models/prozess-defaults.spec.ts` | `prozess-defaults` constants — canonical duration arrays, process metadata (titles, step counts, labels), role/minute splits |
| `core/pipes/markdown.pipe.spec.ts` | `MarkdownPipe` — markdown-to-HTML rendering (headings, lists, inline code, bold, plain text) |
| `shared/pipes/dauer.pipe.spec.ts` | `DauerPipe` / `minutenZuDauer` — minutes-to-duration formatting (d/h/m breakdown), null handling |
| `core/guards/role.guard.spec.ts` | `roleGuard` (allow with matching role, deny with wrong role, deny when null) |
| `layout/sidebar/sidebar.component.spec.ts` | `SidebarComponent` (render, permission filtering, collapse toggle) |
| `features/firma/firma-list/firma-list.component.spec.ts` | `FirmaListComponent` — render, data binding, interactions |
| `features/person/person-list/person-list.component.spec.ts` | `PersonListComponent` — render, data binding, interactions |
| `features/aktivitaet/aktivitaet-list/aktivitaet-list.component.spec.ts` | `AktivitaetListComponent` — render, data binding, interactions |
| `features/chance/chance-list/chance-list.component.spec.ts` | `ChanceListComponent` — render, data binding, interactions |
| `features/admin/agent-tasks/agent-task-detail.component.spec.ts` | `AgentTaskDetailComponent` — detail view, `statusBadgeClass()` |
| `features/admin/agent-tasks/agent-task-list.component.spec.ts` | `AgentTaskListComponent` — list view, source param, `statusBadgeClass()` |
| `features/admin/agent-tasks/agent-tasks-dashboard.component.spec.ts` | `AgentTasksDashboardComponent` — summary and per-source views |
| `features/admin/cron/cron-dashboard.component.spec.ts` | `CronDashboardComponent` — ngOnInit, pagination, runNow() |
| `features/admin/tickets/ticket-board.component.spec.ts` | `TicketBoardComponent` — board loading, drag-and-drop status transitions with rollback, badge helpers, recentOnly ("Kürzlich geändert") filter toggle with sessionStorage persistence |
| `features/admin/tickets/ticket-detail.component.spec.ts` | `TicketDetailComponent` — detail view, comment/hand-back-to-AI flow, "Won't Do" and owner-toggle actions |
| `features/produktivitaet/einheit.spec.ts` | Zeiteinheit helpers — `einheitZuFaktor`, `feldWertZuMinuten`, `maxWertFuerEinheit`, `durationValidatorsFor`, round-trip conversion |
| `features/produktivitaet/rechner.component.spec.ts` | `RechnerComponent` — productivity calculator: unit conversion, scenario load/save, role/pie/flowchart derivations |
| `features/produktivitaet/svg-util.spec.ts` | SVG utility functions — `computeSegments`, `computeComparisonBars`, `computePieSlices` |

### Code standards (both stacks)

- Strict TypeScript — no `any`
- One behavior per `it(...)` / `test(...)` block
- Descriptive describe/it text that reads as documentation
- Spies and mocks reset between tests (`afterEach`)
- For backend: clean up created rows in `afterAll` or mark the suite as relying on `resetDatabase()`
- For frontend: `afterEach(() => httpMock.verify())` to confirm no outstanding HTTP requests
