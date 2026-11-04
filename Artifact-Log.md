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
| `AZURE_CREDENTIALS` | API deployment | Azure service principal JSON (login voor de Flex zip-deploy) |
| `AZURE_STATIC_WEB_APPS_API_TOKEN` | Frontend deployment | SWA deployment token |
| `REMINDER_TRIGGER_SECRET` | Reminders API | High-entropy secret voor `POST /api/reminders/run` en `GET /api/reminders/status` (header `x-trigger-secret`); gesynced met app setting via @secure Bicep-param |

### GitHub Variables

| Variable | Waarde | Doel |
|---|---|---|
| `API_BASE_URL` | `https://func-apkwekker.azurewebsites.net` | Function App base URL voor frontend build (`VITE_API_BASE`) en E2E |
| `VITE_APP_INSIGHTS_CONNECTION_STRING` | (connection string) | Cookieless App Insights-beacon in de frontend (lazy chunk, `disableCookiesUsage`) |

### GitHub Actions Workflows

| Workflow | Bestand | Trigger |
|---|---|---|
| Deploy frontend (SWA) | `.github/workflows/deploy-frontend.yml` | Push `main` (`frontend/**`), `workflow_dispatch` |
| Deploy API (Functions Flex) | `.github/workflows/deploy-api.yml` | Push `main` (`api/**`), `workflow_dispatch` — deploy via scm `/api/publish` met `application/zip` (`az functionapp deploy` geeft HTTP 415 op Flex) |
| Reminders cron | `.github/workflows/reminders-cron.yml` | Dagelijks 06:30 UTC — triggert de herinneringenbatch via het geauthenticeerde endpoint |
| Liveness check | `.github/workflows/liveness-check.yml` | Dagelijks 07:30 UTC — `/api/health` + heartbeat-check, opent alert-issue bij falen |
| E2E | `.github/workflows/e2e.yml` | Push `main` — Playwright E2E tegen productie (9/9) |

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
| `runs` | — | — | Heartbeat-rijen per herinneringsrun (fail-open) |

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
| Domain | `notif.apkwekker.autos` — CustomerManaged domein-resource + MailFrom `no-reply` (gelinkt aan `acs-apkwekker` via linkedDomains) |
| Sender adres | `no-reply@notif.apkwekker.autos` |
| Verificatie | SPF/DKIM/DKIM2: **Verified** (DNS-records in Porkbun; DMARC-state in Azure blijft "NotStarted" — het TXT-record doet het werk) |
| DMARC | `p=none` + `rua=dmarc@apkwekker.autos` (ontvangst via Porkbun-forwarding); strakker naar `p=quarantine` gepland na ~2 weken rapporten |
| Headers | `List-Unsubscribe` / `List-Unsubscribe-Post` (One-Click) aanwezig in bevestigings- én herinneringsmails |
| Ontvangst | Porkbun-forwarding: `privacy@`, `contact@`, `dmarc@apkwekker.autos` |
| Mailtest | mail-tester.com 7/10 "almost perfect" (SPF pass, DKIM pass 2048-bit aligned, niet op blocklists) |
| Data location | Europe |

Let op: het maildomein blijft bewust op `apkwekker.autos` na de domeinmigratie naar apkwekker.com (runbook: `docs/runbooks/domain-and-deliverability.md`).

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
| Frontend | — | https://apkwekker.com (apkwekker.autos en apkwekker.stoncoo.com 301'en erheen) |
| Health | GET | https://func-apkwekker.azurewebsites.net/api/health |
| Vehicle | GET | https://func-apkwekker.azurewebsites.net/api/vehicle/{kenteken} |
| Subscribe | POST | https://func-apkwekker.azurewebsites.net/api/subscribe |
| Confirm | GET | https://func-apkwekker.azurewebsites.net/api/confirm?token={token} |
| Unsubscribe | GET | https://func-apkwekker.azurewebsites.net/api/unsubscribe?token={token} |
| Reminders run | POST | https://func-apkwekker.azurewebsites.net/api/reminders/run (auth: `x-trigger-secret`) |
| Reminders status | GET | https://func-apkwekker.azurewebsites.net/api/reminders/status (auth: `x-trigger-secret`) |
| sendReminders | Timer | `0 0 7 * * *` (dagelijks 07:00 UTC, fallback naast `reminders-cron.yml` 06:30 UTC) |

## Tests

| Component | Aantal tests | Status |
|---|---|---|
| API (`api/test/`) | 53 | ✅ Pass |
| Frontend (`frontend/test/`) | 11 | ✅ Pass |
| E2E (`e2e/`, Playwright tegen productie) | 9 | ✅ Pass |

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
│   ├── deploy-api.yml           # Functions Flex deployment (scm /api/publish, application/zip)
│   ├── reminders-cron.yml       # Dagelijks 06:30 UTC — reminders/run trigger
│   ├── liveness-check.yml       # Dagelijks 07:30 UTC — health + heartbeat, alert-issue
│   └── e2e.yml                  # Playwright E2E tegen productie
├── api/
│   ├── src/
│   │   ├── functions/
│   │   │   ├── health.ts        # GET /api/health
│   │   │   ├── vehicle.ts       # GET /api/vehicle/{kenteken}
│   │   │   ├── subscribe.ts     # POST /api/subscribe
│   │   │   ├── confirm.ts       # GET /api/confirm
│   │   │   ├── unsubscribe.ts   # GET /api/unsubscribe
│   │   │   ├── remindersRun.ts  # POST /api/reminders/run (x-trigger-secret)
│   │   │   ├── remindersStatus.ts # GET /api/reminders/status (x-trigger-secret)
│   │   │   └── sendReminders.ts # Timer 07:00 UTC (fallback)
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
│   └── test/                    # 53 unit tests
├── frontend/
│   ├── src/
│   │   ├── main.ts              # App entry point
│   │   ├── config.ts            # API base URL
│   │   ├── style.css            # Styles
│   │   └── lib/
│   │       ├── kenteken.ts      # Kenteken logic
│   │       └── passport.ts      # Passport formatting
│   └── test/                    # 11 unit tests
├── e2e/                         # Isolated Playwright E2E suite (tegen productie)
├── infra/
│   └── main.bicep               # Azure infrastructure
├── docs/
│   ├── business-plan.md         # Business plan
│   └── marketing-plan.md        # Marketing plan
├── README.md
└── wishlist.md                  # Build tracker + backlog
```
