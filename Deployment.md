# Deployment

## Overzicht

APKwekker gebruikt vijf GitHub Actions workflows voor CI/CD, monitoring en E2E:

1. **`deploy-frontend.yml`** — Build frontend → deploy naar Azure Static Web Apps
2. **`deploy-api.yml`** — Build API → zip → deploy naar Azure Functions (Flex Consumption) via scm `/api/publish`
3. **`reminders-cron.yml`** — Dagelijks 06:30 UTC, triggert de herinneringenbatch via het geauthenticeerde endpoint
4. **`liveness-check.yml`** — Dagelijks 07:30 UTC, checkt `/api/health` + reminder-heartbeat; opent alert-issue bij falen
5. **`e2e.yml`** — Playwright E2E-suite tegen productie, op push naar `main`

Beide deploy-workflows triggeren op pushes naar `main` (path-filtered); alle vijf ondersteunen `workflow_dispatch`.

## Frontend deployment (`deploy-frontend.yml`)

### Trigger
- Push naar `main` bij wijzigingen in `frontend/**` of `.github/workflows/deploy-frontend.yml`
- `workflow_dispatch` (handmatig)

### Pipeline stappen

| Stap | Actie |
|---|---|
| 1 | Checkout code |
| 2 | Setup Node.js 20 |
| 3 | `npm ci` + `npm test` (11 tests) |
| 4 | `npm run build` met `VITE_API_BASE=${{ vars.API_BASE_URL }}` |
| 5 | Deploy naar SWA via `Azure/static-web-apps-deploy@v1` |

### Vereisten
- **GitHub secret:** `AZURE_STATIC_WEB_APPS_API_TOKEN` — SWA deployment token
- **GitHub var:** `API_BASE_URL` — Function App base URL (bijv. `https://func-apkwekker.azurewebsites.net`)

### Live URL
- **Frontend:** https://apkwekker.com (canonieke host; apkwekker.autos en apkwekker.stoncoo.com 301'en erheen via Porkbun URL-forward)

## API deployment (`deploy-api.yml`)

### Trigger
- Push naar `main` bij wijzigingen in `api/**` of `.github/workflows/deploy-api.yml`
- `workflow_dispatch` (handmatig)

### Pipeline stappen

| Stap | Actie |
|---|---|
| 1 | Checkout code |
| 2 | Setup Node.js 20 |
| 3 | `npm ci` + `npm test` (53 tests) + `npm run build` (tsc) |
| 4 | `npm prune --omit=dev` (verwijder dev dependencies) |
| 5 | Zip: `dist host.json package.json node_modules` (exclusief test files en .map) |
| 6 | Azure login met service principal (`AZURE_CREDENTIALS`) |
| 7 | Zip upload via scm publishing credentials: `POST /api/publish` met `Content-Type: application/zip` |
| 8 | Smoke test: wacht 60s (cold start), check `/api/health` + error path `/api/vehicle/XX` |

### Deployment methode

**Flex Consumption via scm `/api/publish` (NIET `az functionapp deploy`, NIET publish-profile):**
`az functionapp deploy` is gebroken voor Flex Consumption (HTTP 415 — de CLI post `/api/publish` met `octet-stream`). De werkende route is een directe zip-upload met expliciete content-type:

```bash
az rest --method post \
  --url "https://func-apkwekker.scm.azurewebsites.net/api/publish" \
  --resource <aad-resource-scm> \
  --headers "Content-Type=application/zip" \
  --body @apkwekker-api.zip
```

Let op: geen `|| true` in de workflow — een eerdere run was "groen" mét een gefaalde deploy.

### Vereisten
- **GitHub secret:** `AZURE_CREDENTIALS` — Azure service principal JSON (Contributor op `rg-apkwekker`)
- **GitHub secret:** `REMINDER_TRIGGER_SECRET` — high-entropy secret voor `/api/reminders/run` en `/api/reminders/status` (gesynced met app setting `REMINDER_TRIGGER_SECRET` via @secure Bicep-param)
- Azure AD app: `apkwekker-ci` (service principal met Contributor role)

### Live URL
- **API:** https://func-apkwekker.azurewebsites.net/api/health

## Monitoring & E2E workflows

| Workflow | Schema/trigger | Wat het doet |
|---|---|---|
| `reminders-cron.yml` | Dagelijks 06:30 UTC | Triggert `POST /api/reminders/run` met `x-trigger-secret` (native timer blijft als fallback op 07:00 UTC) |
| `liveness-check.yml` | Dagelijks 07:30 UTC | Checkt `GET /api/health` + reminder-heartbeat (`/api/reminders/status`); opent automatisch een alert-issue bij falen |
| `e2e.yml` | Push naar `main` | Playwright E2E-suite tegen productie (apkwekker.com); `workflow_dispatch` beschikbaar |

## Azure resources (rg-apkwekker, westeurope)

| Resource | Naam | Tier |
|---|---|---|
| Resource Group | `rg-apkwekker` | — |
| Static Web App | `swa-apkwekker` | Free (custom hostname: apkwekker.com) |
| Function App | `func-apkwekker` | Flex Consumption (FC1, 8 functies) |
| Server Farm | `plan-apkwekker` | FC1 (FlexConsumption) |
| Storage Account | `stapkwekkerhg76gbqfrdhiq` | Standard LRS |
| Communication Services | `acs-apkwekker` | — |
| Email Service | `email-apkwekker` | Azure Managed Domain |
| Log Analytics | `log-apkwekker` | PerGB2018 (30d retention) |
| App Insights | `appi-apkwekker` | web |

## Infrastructuur deployment

Bicep templates in `infra/`:

```bash
# Deploy alle resources
az deployment group create -g rg-apkwekker -f infra/main.bicep

# CORS-origins volgen automatisch allowedOrigins (één bron van waarheid — geen handmatige az-wijzigingen)
az deployment group create -g rg-apkwekker -f infra/main.bicep \
  --parameters allowedOrigins='["https://apkwekker.com","https://victorious-pebble-0f3357803.7.azurestaticapps.net"]'
```

### Bicep parameters

| Parameter | Default | Beschrijving |
|---|---|---|
| `baseName` | `apkwekker` | Basisnaam voor alle resources |
| `location` | `westeurope` | Regio voor compute/storage |
| `allowedOrigins` | (2 origins) | Toegestane CORS origins; `corsAllowedOrigins` (platform) volgt automatisch = `allowedOrigins` (voorkomt config-drift) |
| `reminderTriggerSecret` | `@secure()` | Secret voor `/api/reminders/*` (app setting `REMINDER_TRIGGER_SECRET`) |

## Development

```bash
# API
cd api
npm install
npm test          # 53 unit tests
npm run build     # TypeScript compile (tsc)

# Frontend
cd frontend
npm install
npm run dev       # Vite dev server (localhost:5173)
npm test          # 11 tests
npm run build     # Vite production build → dist/
```

### Lokale configuratie
- API base URL: `process.env.BASE_URL` (default: `http://localhost:7071`)
- Frontend URL: `process.env.FRONTEND_URL` (default: `http://localhost:5173`)
- Storage: `process.env.STORAGE_CONNECTION`
- Frontend API base: `VITE_API_BASE` env var (build-time)
