# playwright_project

Proyecto de automatización de pruebas con **Playwright + TypeScript**, usando el patrón **Page Object Model (POM)** y fixtures personalizados. Cubre pruebas de UI (E2E), API y mocking de red.

## Aplicaciones bajo prueba

| Tipo | Sitio |
|------|-------|
| UI / E2E | [Sauce Demo](https://www.saucedemo.com) |
| API | [ReqRes](https://reqres.in) |
| Mocking | [Playwright API Mocking demo](https://demo.playwright.dev/api-mocking/) |

## Stack

- [Playwright Test](https://playwright.dev) `^1.65`
- TypeScript
- dotenv (variables de entorno)
- GitHub Actions (CI con sharding)

## Estructura

```
.
├── .github/workflows/playwright.yml   # Pipeline de CI
├── fixtures/
│   └── baseTest.ts                    # Fixtures: loginPage, inventoryPage
├── pages/
│   ├── LoginPage.ts                   # Page Object del login
│   └── InventoryPage.ts               # Page Object del inventario
├── tests/
│   ├── setup/auth.setup.ts            # Login único; guarda storageState
│   ├── api.spec.ts                    # Tests de API (GET/POST/PUT/PATCH/DELETE)
│   ├── login.spec.ts                  # Login usando POM
│   ├── loginFixture.spec.ts           # Login usando fixtures
│   ├── inventory.spec.ts              # Acceso al inventario con sesión guardada
│   ├── purchase.spec.ts               # Login + agregar producto al carrito
│   ├── mocking.spec.ts                # Mocking de red (respuestas, errores, delays)
│   └── flaky.spec.ts                  # Ejemplo de test flaky con reintentos
├── playwright.config.ts
├── tsconfig.json
└── .env.example
```

## Requisitos

- Node.js LTS
- npm

## Instalación

```bash
npm ci
npx playwright install --with-deps
```

## Configuración

Copia `.env.example` a `.env` y completa los valores (`.env` está en `.gitignore`):

```env
URL_BASIC=https://www.saucedemo.com/
REQRES_API_KEY=       # API key de https://reqres.in
SAUCE_USERNAME=       # Usuario de Sauce Demo
SAUCE_PASSWORD=       # Contraseña de Sauce Demo
```

> `URL_BASIC` es la `baseURL` de los tests de UI; el CI la define explícitamente.

## Ejecución

| Comando | Descripción |
|---------|-------------|
| `npm test` | Ejecuta todos los proyectos |
| `npm run test:api` | Solo tests de API |
| `npm run test:chromium` | Solo Chromium |
| `npm run test:firefox` | Solo Firefox |
| `npm run test:headed` | Con navegador visible |
| `npm run test:headed:chromium` | Chromium con navegador visible |
| `npm run test:trace` | Firefox con trace siempre activo |
| `npm run typecheck` | Verificación de tipos (`tsc --noEmit`) |
| `npm run report` | Abre el reporte HTML en el puerto 9400 |

## Configuración de Playwright (resumen)

- **Proyectos:** `setup`, `api`, `chromium`, `firefox`, `webkit`.
- **Autenticación reutilizada:** el proyecto `setup` inicia sesión una vez y guarda el estado en `playwright/.auth/user.json`; los proyectos de navegador lo cargan vía `storageState` (Chromium y WebKit dependen de `setup`).
- **API:** el proyecto `api` usa `baseURL` de ReqRes y envía el header `x-api-key`.
- **Test id:** `data-test` como atributo de `getByTestId`.
- **Ejecución:** en local 4 workers, 1 reintento y `slowMo` de 1000 ms; en CI 1 worker, 2 reintentos y sin `slowMo`.
- **Trace:** `retain-on-failure`. **Reporter:** HTML.

## Cobertura de tests

- **API (7):** GET usuario, POST crear, DELETE, PUT, PATCH, registro exitoso y registro sin contraseña.
- **UI:** login con POM y con fixtures, acceso al inventario con sesión guardada, agregar mochila al carrito.
- **Mocking (8 + parametrizados):** respuesta personalizada, errores 500/400/401/403, interceptar y modificar respuesta real, delay de 3 s y caída total de red.
- **Flaky:** test que pasa tras reintento, para demostrar `retries`.

## CI/CD

El workflow [playwright.yml](.github/workflows/playwright.yml) corre en `push` y `pull_request` hacia `main`:

1. Instala dependencias y navegadores.
2. Ejecuta los tests con **sharding** (2 shards en paralelo).
3. Sube el reporte HTML como artefacto (`playwright-report-<shard>`, retención de 30 días).

Secrets requeridos en GitHub: `REQRES_API_KEY`, `SAUCE_USERNAME`, `SAUCE_PASSWORD`.
