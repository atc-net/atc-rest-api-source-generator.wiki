# 🧪 Working with E2E Testing

The Showcase sample includes a Playwright end-to-end test suite that tests both the Blazor WASM and React frontends using the same test specs.

## 🏗️ Architecture

```
test/Showcase.E2ETests/
├── fixtures/test.ts           # Custom base test exposing appType fixture
├── page-objects/*.page.ts     # Thin page wrappers with role-based selectors
├── specs/*.spec.ts            # Test specs (each runs once per app)
├── playwright.config.ts       # Two projects: blazor + react
├── package.json
└── tsconfig.json
```

**Key design**: Playwright's multi-project feature runs every spec file against both apps automatically. `page.goto('/accounts')` resolves to `http://localhost:5048/accounts` for Blazor and `http://localhost:5173/accounts` for React.

### 🎯 Selector Strategy

Both MudBlazor and MUI render semantic HTML, so role-based selectors work across both apps:

```typescript
page.getByRole('heading', { name: 'Accounts' })   // both apps
page.getByRole('button', { name: 'Create' })       // both apps
page.getByLabel(/name/i)                            // both apps
page.getByRole('table')                             // both apps
```

Only the navigation sidebar needs app-specific selectors (Blazor renders `<a>` links, React renders `<div role="button">`). The `navigation.page.ts` page object handles this via the `appType` fixture.

## 📋 Prerequisites

```bash
cd test/Showcase.E2ETests
npm install
npx playwright install chromium
```

## ▶️ Running Tests

The `webServer` config in `playwright.config.ts` starts the API and the frontends from the current source. If something already holds one of the ports (an Aspire or IDE run, an older build), the run fails rather than testing it. Stop it, or set `PW_REUSE=1` to test the running apps on purpose (never in CI). A cold start may take a few minutes. Tests are not retried: a test that fails once is reported as failing.

```bash
npm test                  # run all tests (both apps)
npm run test:blazor       # Blazor only
npm run test:react        # React only
npm run test:ui           # interactive UI mode
npm run report            # view HTML report from last run
```

### 🚩 Useful Flags

```bash
npx playwright test accounts.spec.ts          # single spec file
npx playwright test --headed                  # visible browser
npx playwright test --headed --project=react  # visible browser, React only
npx playwright test --debug                   # step-by-step debugger
```

## 🔌 Ports

| App | Port | Source |
|-----|------|--------|
| Showcase.Api | 15046 | `Properties/launchSettings.json` |
| Showcase.BlazorApp | 5048 | `Properties/launchSettings.json` |
| Showcase.ReactApp.Fetch | 5173 | `vite.config.ts` |
| Showcase.ReactApp.Axios | 5174 | `vite.config.ts` |

The tests read the ports from `test/Showcase.E2ETests/ports.ts`; a spec that calls the API directly imports `apiBaseUrl` from there.

## 📄 Page Object Pattern

Each page has a thin page object wrapping its key elements. Page objects use Locator properties and action methods — no abstract base classes or inheritance hierarchies.

```typescript
// page-objects/accounts.page.ts
export class AccountsPage {
  readonly heading: Locator;
  readonly nameInput: Locator;
  readonly createButton: Locator;

  constructor(page: Page) {
    this.heading = page.getByRole('heading', { name: 'Accounts', exact: true });
    this.nameInput = page.getByLabel(/^name$/i);
    this.createButton = page.getByRole('button', { name: /^create$/i });
  }

  async goto() { await this.page.goto('/accounts'); }
  async createAccount(name: string) { /* ... */ }
}
```

### 🔀 Handling App Differences

When Blazor and React render different text for the same element, use regex:

```typescript
// Blazor: "Paginated Accounts", React: "Accounts (Paginated)"
this.heading = page.getByRole('heading', { name: /paginated|accounts.*paginated/i });
```

When only navigation differs, use the `appType` fixture:

```typescript
import type { AppType } from '../fixtures/test';

export class NavigationPage {
  constructor(private page: Page, private appType: AppType) {}

  async clickNavItem(label: string) {
    if (this.appType === 'blazor') {
      await this.page.getByRole('link', { name: label }).click();
    } else {
      await this.page.getByRole('button', { name: label }).click();
    }
  }
}
```

## 📊 Test Coverage

21 spec files cover the Showcase pages. Each spec creates its own data and checks the outcome both in the UI and against the API:

| Spec | Route | What It Tests |
|------|-------|---------------|
| home | `/` | Dashboard heading, feature cards |
| accounts | `/accounts` | Create, rename, delete - each step read back with `GET /{id}` and the list; the delete answers 204, then 404 |
| accounts-paginated | `/accounts/paginated` | Page size, load, pagination |
| accounts-infinite | `/accounts` (React) | The infinite hooks page through the continuation token and stop at the last page |
| accounts-streaming | `/accounts/async-enumerable` | Start/cancel/clear streaming |
| tasks | `/tasks` | Create, rename, delete, checked like accounts |
| swr-tasks | `/tasks` (React) | The SWR hooks: list without a manual load, revalidation after a create, one request for an unknown id |
| users | `/users` | Search, filters, user list |
| users-crud | `/users/create`, `/users/:id` | Create through the form, details page, edit, delete, cancel - checked against the API |
| users-query | `/users` | "Query users by ids" sends an HTTP `QUERY` with the ids in the body, not the URL |
| users-import | `/users/import` | A list of users sent as XML; the server validates every user (400) |
| user-xml | `/users/:id` | The user as XML, read back into the model |
| files | `/files` | File cards, preview |
| files-upload | `/files/upload` | All four uploads: media type, 200, the app's message, the stored file read back by id |
| documents | `/documents` | Upload and download with media type and bytes, summary as JSON and PDF, 303 for a copy, 304 for an ETag |
| notifications | `/notifications` | SignalR: subscribe, receive its own message, nothing after unsubscribe; the HTTP stream's first event |
| notification-subscriptions | `/notifications/subscriptions` | Create, details (`getSubscriptionById`), delete - checked against the API |
| webhook-demo | `/webhooks/demo` | Each of the three webhooks reaches the page over SignalR |
| live-price-feed | API only | The live price feed: two subscribers read one feed, a resume after `Last-Event-ID` (and `X-Events-Missed` from the start), `ping` events in a quiet market |
| auth | API only | No token: 401; a token without the scopes: 403; with both scopes: 201 and delete |
| exception-testing | `/testing/exceptions` | Run all tests, results |
| navigation | sidebar | Nav items, click navigation |

## 🚨 Browser errors fail a test

Every test watches its page through the automatic `browserErrors` fixture (`fixtures/test.ts`). An uncaught exception, a console error or a failed request fails the test. A test that causes an error on purpose names it, with a reason:

```ts
test('unknown id', async ({ page, browserErrors }) => {
  browserErrors.expectStatus(404, '/api/v1/tasks/987654321', 'the lookup asks for an unknown id on purpose');
});
```

- `expectStatus(status, urlFragment, reason)` - Chromium's console error for an error response.
- `expectAborted(urlFragment, reason)` - a request the test cancels, such as a stream it stops.
- `expect(pattern, reason)` - anything else.

Two kinds of noise are tolerated. On every app: a GET cancelled before its answer, then sent again and answered - React StrictMode on the dev server mounts a component twice, and React Query cancels the first mount's query and sends it again. A cancelled request that is never answered still fails the test. On Blazor: a response without a body (204, 304, or a 200 with no content), which the WebAssembly `HttpClient` releases by aborting its fetch.

**Shared data.** One run of all three projects shares the in-memory API. A test names what it creates uniquely (`unique()` in `fixtures/api.ts`), asserts only on its own rows, and checks outcomes against the API, never against global counts. The run starts the API with `Showcase__DisableRateLimiter=true`, because three apps on one IP and one identity would otherwise exceed the demo's rate limits. When you reuse servers (`PW_REUSE=1`), start the API with that variable.

The Blazor tests load fonts from fonts.gstatic.com, and a seeded user's details page loads map tiles from openstreetmap.org, so an offline runner fails them.

## ✍️ Writing New Tests

1. Create a page object in `page-objects/` with role-based selectors
2. Create a spec in `specs/` importing `{ test, expect }` from `'../fixtures/test'`
3. Use `getByRole`, `getByLabel`, and `getByText` — avoid CSS selectors
4. Use regex when Blazor and React render different text
5. Only use `appType` when the DOM structure differs (not just text)

> Never import from `@playwright/test` directly in spec files — always use `../fixtures/test` so the `appType` fixture is available.
