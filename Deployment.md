# Deployment

## Overzicht

APKwekker gebruikt twee GitHub Actions workflows voor CI/CD:

1. **`deploy-frontend.yml`** — Build frontend → deploy naar Azure Static Web Apps
2. **`deploy-api.yml`** — Build API → zip → deploy naar Azure Functions (Flex Consumption)

Beide triggeren op pushes naar `main` (path-filtered) en ondersteunen `workflow_dispatch`.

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
- **Frontend:** https://victorious-pebble-0f3357803.7.azurestaticapps.net

## API deployment (`deploy-api.yml`)

### Trigger
- Push naar `main` bij wijzigingen in `api/**` of `.github/workflows/deploy-api.yml`
- `workflow_dispatch` (handmatig)

### Pipeline stappen

| Stap | Actie |
|---|---|
| 1 | Checkout code |
| 2 | Setup Node.js 20 |
| 3 | `npm ci` + `npm test` (29 tests) + `npm run build` (tsc) |
| 4 | `npm prune --omit=dev` (verwijder dev dependencies) |
| 5 | Zip: `dist host.json package.json node_modules` (exclusief test files en .map) |
| 6 | Azure login met service principal (`AZURE_CREDENTIALS`) |
| 7 | `az functionapp deploy` (Flex Consumption, zip deploy) |
| 8 | Smoke test: wacht 60s (cold start), check `/api/health` + error path `/api/vehicle/XX` |

### Deployment methode

**Flex Consumption (NIET publish-profile):**

```bash
az functionapp deploy \
  --resource-group rg-apkwekker \
  --name func-apkwekker \
  --src-path apkwekker-api.zip \
  --type zip \
  --async false
```

### Vereisten
- **GitHub secret:** `AZURE_CREDENTIALS` — Azure service principal JSON (Contributor op `rg-apkwekker`)
- Azure AD app: `apkwekker-ci` (service principal met Contributor role)

### Live URL
- **API:** https://func-apkwekker.azurewebsites.net/api/health

## Azure resources (rg-apkwekker, westeurope)

| Resource | Naam | Tier |
|---|---|---|
| Resource Group | `rg-apkwekker` | — |
| Static Web App | `swa-apkwekker` | Free |
| Function App | `func-apkwekker` | Flex Consumption (FC1) |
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

# Met custom CORS origins
az deployment group create -g rg-apkwekker -f infra/main.bicep \
  --parameters corsAllowedOrigins='["https://victorious-pebble-0f3357803.7.azurestaticapps.net"]'
```

### Bicep parameters

| Parameter | Default | Beschrijving |
|---|---|---|
| `baseName` | `apkwekker` | Basisnaam voor alle resources |
| `location` | `westeurope` | Regio voor compute/storage |
| `corsAllowedOrigins` | `[]` | Toegestane CORS origins voor Function App |

## Development

```bash
# API
cd api
npm install
npm test          # 29 unit tests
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
