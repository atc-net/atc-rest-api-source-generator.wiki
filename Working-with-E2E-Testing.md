# Working with E2E Testing

The Showcase sample includes a Playwright end-to-end test suite that tests both the Blazor WASM and React frontends using the same test specs.

## Architecture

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

### Selector Strategy

Both MudBlazor and MUI render semantic HTML, so role-based selectors work across both apps:

```typescript
page.getByRole('heading', { name: 'Accounts' })   // both apps
page.getByRole('button', { name: 'Create' })       // both apps
page.getByLabel(/name/i)                            // both apps
page.getByRole('table')                             // both apps
```

Only the navigation sidebar needs app-specific selectors (Blazor renders `<a>` links, React renders `<div role="button">`). The `navigation.page.ts` page object handles this via the `appType` fixture.

## Prerequisites

```bash
cd test/Showcase.E2ETests
npm install
npx playwright install chromium
```

## Running Tests

The `webServer` config in `playwright.config.ts` starts the API and the frontends from the current source. If something already holds one of the ports (an Aspire or IDE run, an older build), the run fails rather than testing it. Stop it, or set `PW_REUSE=1` to test the running apps on purpose (never in CI). A cold start may take a few minutes. Tests are not retried: a test that fails once is reported as failing.

```bash
npm test                  # run all tests (both apps)
npm run test:blazor       # Blazor only
npm run test:react        # React only
npm run test:ui           # interactive UI mode
npm run report            # view HTML report from last run
```

### Useful Flags

```bash
npx playwright test accounts.spec.ts          # single spec file
npx playwright test --headed                  # visible browser
npx playwright test --headed --project=react  # visible browser, React only
npx playwright test --debug                   # step-by-step debugger
```

## Ports

| App | Port | Source |
|-----|------|--------|
| Showcase.Api | 15046 | `Properties/launchSettings.json` |
| Showcase.BlazorApp | 5048 | `Properties/launchSettings.json` |
| Showcase.ReactApp.Fetch | 5173 | `vite.config.ts` |
| Showcase.ReactApp.Axios | 5174 | `vite.config.ts` |

The tests read the ports from `test/Showcase.E2ETests/ports.ts`; a spec that calls the API directly imports `apiBaseUrl` from there.

## Page Object Pattern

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

### Handling App Differences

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

## Test Coverage

15 spec files covering all Showcase pages:

| Spec | Route | What It Tests |
|------|-------|---------------|
| home | `/` | Dashboard heading, feature cards |
| accounts | `/accounts` | CRUD: create form, load, table |
| accounts-paginated | `/accounts/paginated` | Page size, load, pagination |
| accounts-streaming | `/accounts/async-enumerable` | Start/cancel/clear streaming |
| tasks | `/tasks` | CRUD: create form, load, table |
| users | `/users` | Search, filters, user list |
| user-form | `/users/create` | Form fields, submit, cancel |
| user-details | `/users/:id` | Profile display, buttons |
| files | `/files` | File cards, preview |
| files-upload | `/files/upload` | Upload tabs |
| notifications | `/notifications` | Connect/disconnect controls |
| notification-subscriptions | `/notifications/subscriptions` | Create form |
| webhook-demo | `/webhooks/demo` | Page content |
| exception-testing | `/testing/exceptions` | Run all tests, results |
| navigation | sidebar | Nav items, click navigation |

## Writing New Tests

1. Create a page object in `page-objects/` with role-based selectors
2. Create a spec in `specs/` importing `{ test, expect }` from `'../fixtures/test'`
3. Use `getByRole`, `getByLabel`, and `getByText` — avoid CSS selectors
4. Use regex when Blazor and React render different text
5. Only use `appType` when the DOM structure differs (not just text)

> Never import from `@playwright/test` directly in spec files — always use `../fixtures/test` so the `appType` fixture is available.
