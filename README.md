# playwright_project

Test automation project built with **Playwright + TypeScript**, using the **Page Object Model (POM)** pattern and custom fixtures. It covers UI (E2E) tests, API tests, and network mocking.

## Applications Under Test

| Type | Site |
|------|------|
| UI / E2E | [Sauce Demo](https://www.saucedemo.com) |
| API | [ReqRes](https://reqres.in) |
| Mocking | [Playwright API Mocking demo](https://demo.playwright.dev/api-mocking/) |

## Tech Stack

- [Playwright Test](https://playwright.dev) `^1.65`
- TypeScript
- dotenv (environment variables)
- GitHub Actions (CI with sharding)

## Project Structure

```
.
├── .github/workflows/playwright.yml   # CI pipeline
├── fixtures/
│   └── baseTest.ts                    # Fixtures: loginPage, inventoryPage
├── pages/
│   ├── LoginPage.ts                   # Login page object
│   └── InventoryPage.ts               # Inventory page object
├── tests/
│   ├── setup/auth.setup.ts            # One-time login; saves storageState
│   ├── api.spec.ts                    # API tests (GET/POST/PUT/PATCH/DELETE)
│   ├── login.spec.ts                  # Login using POM
│   ├── loginFixture.spec.ts           # Login using fixtures
│   ├── inventory.spec.ts              # Inventory access with saved session
│   ├── purchase.spec.ts               # Login + add product to cart
│   ├── mocking.spec.ts                # Network mocking (responses, errors, delays)
│   └── flaky.spec.ts                  # Flaky test example with retries
├── playwright.config.ts
├── tsconfig.json
└── .env.example
```

## Prerequisites

- Node.js LTS
- npm

## Installation

```bash
npm ci
npx playwright install --with-deps
```

## Configuration

Copy `.env.example` to `.env` and fill in the values (`.env` is listed in `.gitignore`):

```env
URL_BASIC=https://www.saucedemo.com/
REQRES_API_KEY=       # API key from https://reqres.in
SAUCE_USERNAME=       # Sauce Demo username
SAUCE_PASSWORD=       # Sauce Demo password
```

> `URL_BASIC` is the `baseURL` for the UI tests; the CI workflow sets it explicitly.

## Running Tests

| Command | Description |
|---------|-------------|
| `npm test` | Run all projects |
| `npm run test:api` | API tests only |
| `npm run test:chromium` | Chromium only |
| `npm run test:firefox` | Firefox only |
| `npm run test:headed` | Run with a visible browser |
| `npm run test:headed:chromium` | Chromium with a visible browser |
| `npm run test:trace` | Firefox with trace always on |
| `npm run typecheck` | Type check (`tsc --noEmit`) |
| `npm run report` | Open the HTML report on port 9400 |

## Playwright Configuration (Summary)

- **Projects:** `setup`, `api`, `chromium`, `firefox`, `webkit`.
- **Reused authentication:** the `setup` project logs in once and saves the state to `playwright/.auth/user.json`; browser projects load it via `storageState` (Chromium and WebKit depend on `setup`).
- **API:** the `api` project uses the ReqRes `baseURL` and sends the `x-api-key` header.
- **Test id:** `data-test` is used as the attribute for `getByTestId`.
- **Execution:** locally 4 workers, 1 retry and 1000 ms `slowMo`; on CI 1 worker, 2 retries and no `slowMo`.
- **Trace:** `retain-on-failure`. **Reporter:** HTML.

## Test Coverage

| Spec | Type | What it checks |
|------|------|----------------|
| `tests/login.spec.ts` | UI | A user logs in with valid credentials (POM) and reaches the inventory |
| `tests/loginFixture.spec.ts` | UI | Same login flow, using custom fixtures |
| `tests/inventory.spec.ts` | UI | The inventory loads with the saved `storageState`, no manual login |
| `tests/purchase.spec.ts` | UI | A user adds a backpack to the cart and the badge shows `1` |
| `tests/mocking.spec.ts` | UI, network mocking | Mocked responses, delay, network drop, and 500/400/401/403 errors |
| `tests/api.spec.ts` | API | User CRUD (GET, POST, PUT, PATCH, DELETE) and registration (success and missing password) |
| `tests/flaky.spec.ts` | Demo | A test that passes only on retry, to demonstrate `retries` |

## CI/CD

The [playwright.yml](.github/workflows/playwright.yml) workflow runs on `push` and `pull_request` to `main`:

1. Installs dependencies and browsers.
2. Runs the tests with **sharding** (2 parallel shards).
3. Uploads the HTML report as an artifact (`playwright-report-<shard>`, 30-day retention).

Required GitHub secrets: `REQRES_API_KEY`, `SAUCE_USERNAME`, `SAUCE_PASSWORD`.
