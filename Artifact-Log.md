# Artifact Log

Volledig inventaris van alle resources, configuratie en artifacts voor het APKwekker project.

## GitHub

| Item | Waarde |
|---|---|
| Repository | [toinevl/apkwekker](https://github.com/toinevl/apkwekker) |
| Zichtbaarheid | Public |
| Default branch | `main` |
| Wiki | [toinevl/apkwekker/wiki](https://github.com/toinevl/apkwekker/wiki) |

### GitHub Secrets

| Secret | Scope | Doel |
|---|---|---|
| `AZURE_CREDENTIALS` | API deployment | Azure service principal JSON (login voor `az functionapp deploy`) |
| `AZURE_STATIC_WEB_APPS_API_TOKEN` | Frontend deployment | SWA deployment token |

### GitHub Variables

| Variable | Waarde | Doel |
|---|---|---|
| `API_BASE_URL` | `https://func-apkwekker.azurewebsites.net` | Function App base URL voor frontend build (`VITE_API_BASE`) |

### GitHub Actions Workflows

| Workflow | Bestand | Trigger |
|---|---|---|
| Deploy frontend (SWA) | `.github/workflows/deploy-frontend.yml` | Push `main` (`frontend/**`), `workflow_dispatch` |
| Deploy API (Functions Flex) | `.github/workflows/deploy-api.yml` | Push `main` (`api/**`), `workflow_dispatch` |

## Azure

| Item | Waarde |
|---|---|
| Resource Group | `rg-apkwekker` |
| Regio | `westeurope` |
| Subscription | (via `apkwekker-ci` service principal) |

### Azure AD App Registration

| Item | Waarde |
|---|---|
| App name | `apkwekker-ci` |
| Type | Service principal |
| Role | Contributor op `rg-apkwekker` |
| Referentie | JSON opgeslagen in GitHub secret `AZURE_CREDENTIALS` |

### Azure Resources

| Resource | Naam | Type | SKU/Tier |
|---|---|---|---|
| Static Web App | `swa-apkwekker` | `Microsoft.Web/staticSites` | Free |
| Function App | `func-apkwekker` | `Microsoft.Web/sites` | Flex Consumption |
| Server Farm | `plan-apkwekker` | `Microsoft.Web/serverfarms` | FC1 (FlexConsumption) |
| Storage Account | `stapkwekkerhg76gbqfrdhiq` | `Microsoft.Storage/storageAccounts` | Standard LRS |
| Communication Services | `acs-apkwekker` | `Microsoft.Communication/communicationServices` | — |
| Email Service | `email-apkwekker` | `Microsoft.Communication/emailServices` | Azure Managed Domain |
| Log Analytics | `log-apkwekker` | `Microsoft.OperationalInsights/workspaces` | PerGB2018 (30d) |
| App Insights | `appi-apkwekker` | `Microsoft.Insights/components` | web |

### Azure Table Storage

| Table | Partition Key | Row Key | Entiteiten |
|---|---|---|---|
| `subscriptions` | `kenteken` (genormaliseerd) | `sha256(email)` hex | Abonnementen (pending/confirmed) |

### Storage Containers

| Container | Doel |
|---|---|
| `function-releases` | Function App deployment storage (Flex Consumption) |

### Function App App Settings

| Setting | Bron |
|---|---|
| `AzureWebJobsStorage` | Storage connection string |
| `DEPLOYMENT_STORAGE_CONNECTION_STRING` | Storage connection string |
| `APPLICATIONINSIGHTS_CONNECTION_STRING` | App Insights connection string |
| `STORAGE_CONNECTION` | Storage connection string |

### Function App Configuratie

| Eigenschap | Waarde |
|---|---|
| Runtime | Node 20 |
| Max instances | 40 |
| Instance memory | 2048 MB |
| HTTPS only | ja |
| Platform CORS | `corsAllowedOrigins` parameter in Bicep |

## E-mail (Azure Communication Services)

| Item | Waarde |
|---|---|
| ACS resource | `acs-apkwekker` |
| Email service | `email-apkwekker` |
| Domain | Azure Managed Domain |
| Sender adres | `DoNotReply@2ef6ab8c-eb17-47d9-ad63-d18c592ae426.azurecomm.net` |
| Data location | Europe |

## RDW Open Data

| Dataset | Resource ID | URL |
|---|---|---|
| Voertuigdata | `m9d7-ebf2` | `https://opendata.rdw.nl/resource/m9d7-ebf2.json` |
| Brandstof | `8ys7-d773` | `https://opendata.rdw.nl/resource/8ys7-d773.json` |
| API key | niet vereist | — |
| Cache | 1 uur (in-memory per instance) | — |
| Timeout | 5 seconden | — |

## Live endpoints

| Endpoint | Methode | URL |
|---|---|---|
| Frontend | — | https://victorious-pebble-0f3357803.7.azurestaticapps.net |
| Health | GET | https://func-apkwekker.azurewebsites.net/api/health |
| Vehicle | GET | https://func-apkwekker.azurewebsites.net/api/vehicle/{kenteken} |
| Subscribe | POST | https://func-apkwekker.azurewebsites.net/api/subscribe |
| Confirm | GET | https://func-apkwekker.azurewebsites.net/api/confirm?token={token} |
| Unsubscribe | GET | https://func-apkwekker.azurewebsites.net/api/unsubscribe?token={token} |
| sendReminders | Timer | `0 0 7 * * *` (dagelijks 07:00 UTC) |

## Tests

| Component | Aantal tests | Status |
|---|---|---|
| API (`api/test/`) | 29 | ✅ Pass |
| Frontend (`frontend/test/`) | 11 | ✅ Pass |

### API test files

| Bestand | Dekking |
|---|---|
| `handlers.test.ts` | Function handlers (health, vehicle, subscribe, confirm, unsubscribe) |
| `rateLimit.test.ts` | Rate limiter logica |
| `rdw.test.ts` | RDW integratie + passport building |
| `kenteken.test.ts` | Kenteken validatie en normalisatie |

### Frontend test files

| Bestand | Dekking |
|---|---|
| `passport.test.ts` | Passport view formatting + weergave |
| `kenteken.test.ts` | Kenteken normalisatie + validatie |

## Code structuur

```
apkwekker/
├── .github/workflows/
│   ├── deploy-frontend.yml      # SWA deployment
│   └── deploy-api.yml           # Functions Flex deployment
├── api/
│   ├── src/
│   │   ├── functions/
│   │   │   ├── health.ts        # GET /api/health
│   │   │   ├── vehicle.ts       # GET /api/vehicle/{kenteken}
│   │   │   ├── subscribe.ts     # POST /api/subscribe
│   │   │   ├── confirm.ts       # GET /api/confirm
│   │   │   ├── unsubscribe.ts   # GET /api/unsubscribe
│   │   │   └── sendReminders.ts # Timer 07:00 UTC
│   │   ├── lib/
│   │   │   ├── config.ts        # Environment config
│   │   │   ├── cors.ts          # CORS handling
│   │   │   ├── emailClient.ts   # ACS email sender
│   │   │   ├── kenteken.ts      # Kenteken logic
│   │   │   ├── rateLimit.ts     # Rate limiter
│   │   │   ├── rdw.ts           # RDW integration
│   │   │   ├── storage.ts       # Table Storage client
│   │   │   └── templates.ts     # Email templates
│   │   └── index.ts             # Function app registration
│   └── test/                    # 29 unit tests
├── frontend/
│   ├── src/
│   │   ├── main.ts              # App entry point
│   │   ├── config.ts            # API base URL
│   │   ├── style.css            # Styles
│   │   └── lib/
│   │       ├── kenteken.ts      # Kenteken logic
│   │       └── passport.ts      # Passport formatting
│   └── test/                    # 11 unit tests
├── infra/
│   └── main.bicep               # Azure infrastructure
├── docs/
│   ├── business-plan.md         # Business plan
│   └── marketing-plan.md        # Marketing plan
├── README.md
└── wishlist.md                  # Build tracker + backlog
```
