# Architecture

## Overzicht

APKwekker is een serverless webapplicie op Azure met drie hoofdcomponenten:

1. **Frontend** — Statische site (Vite + TypeScript), gehost op Azure Static Web Apps (Free tier)
2. **API** — Azure Functions v4 (Node 20, TypeScript) op Flex Consumption, cross-origin aangeroepen (platform-CORS via `corsAllowedOrigins` + app-level CORS, beide uit Bicep — één bron van waarheid)
3. **Data & Integraties** — Azure Table Storage (abonnementen), RDW Open Data API (voertuigdata, geen API-key nodig), Azure Communication Services (e-mail)

```
┌──────────────────────────────────────────────────────────────────┐
│                        Gebruiker (browser)                        │
│                  Vite static site (NL UI, kenteken-check)         │
└──────────────┬───────────────────────────────────┬───────────────┘
               │ GET /api/vehicle/{kenteken}       │ POST /api/subscribe
               ▼                                    ▼
┌──────────────────────────────────────────────────────────────────┐
│              Azure Functions v4 (Flex Consumption FC1)            │
│                      func-apkwekker (Node 20)                     │
│                                                                   │
│  health.ts    → GET /api/health                                   │
│  vehicle.ts   → GET /api/vehicle/{kenteken} → RDW Open Data       │
│  subscribe.ts → POST /api/subscribe → double opt-in e-mail        │
│  confirm.ts   → GET /api/confirm?token=                           │
│  unsubscribe  → GET /api/unsubscribe?token=                       │
│  remindersRun → POST /api/reminders/run (x-trigger-secret)        │
│  remindersStatus → GET /api/reminders/status (x-trigger-secret)   │
│  sendReminders → Timer 07:00 UTC (fallback) → T-60/T-30/T-7       │
└──────┬──────────────────┬──────────────────────┬─────────────────┘
       │                  │                       │
       ▼                  ▼                       ▼
┌────────────┐   ┌─────────────────┐   ┌──────────────────────┐
│ RDW API    │   │ Table Storage   │   │ ACS Email            │
│ (m9d7-ebf2)│   │ subscriptions   │   │ (Azure Managed       │
│ (8ys7-d773)│   │ table            │   │  Domain)             │
└────────────┘   └─────────────────┘   └──────────────────────┘
```

## Frontend (`frontend/`)

| Bestand | Functie |
|---|---|
| `src/main.ts` | Hoofdapplicatie: kenteken-formulier, fetch vehicle data, render passport card, subscribe flow |
| `src/config.ts` | API base URL via `VITE_API_BASE` env var (CI injected) |
| `src/lib/kenteken.ts` | Kenteken normalisatie + validatie |
| `src/lib/passport.ts` | Voertuigpaspoort formatting + weergave-logica |
| `src/style.css` | Stijlen (NL kentekenplaat-look, responsive) |

**Flow:** Gebruiker typt kenteken → `GET /api/vehicle/{kenteken}` → passport card met APK-status, badge (geldig/binnenkort/verlopen), voertuigdetails → subscribe-sectie wordt zichtbaar → `POST /api/subscribe`.

## API (`api/`)

### Functions (`api/src/functions/`)

| Function | Route/Trigger | Beschrijving |
|---|---|---|
| `health` | `GET /api/health` | Health check endpoint |
| `vehicle` | `GET /api/vehicle/{kenteken}` | Haalt voertuigpaspoort op uit RDW (met 1u in-memory cache) |
| `subscribe` | `POST /api/subscribe` | Aanmelden met kenteken + e-mail → double opt-in bevestigingsmail via ACS |
| `confirm` | `GET /api/confirm?token=` | Bevestigt abonnement (status: pending → confirmed) |
| `unsubscribe` | `GET /api/unsubscribe?token=` | Eén-klik uitschrijven (verwijdert entity) |
| `remindersRun` | `POST /api/reminders/run` | Herinneringenbatch handmatig triggeren (auth: `x-trigger-secret`, timing-safe, 503 fail-closed) |
| `remindersStatus` | `GET /api/reminders/status` | Laatste 7 heartbeat-rijen uit `runs`-tabel (auth: `x-trigger-secret`) |
| `sendReminders` | Timer `0 0 7 * * *` (07:00 UTC, fallback) | Stuurt herinneringen op T-60, T-30, T-7 vóór APK-vervaldatum |

8 functies geregistreerd op `func-apkwekker`.

### Libraries (`api/src/lib/`)

| Bestand | Functie |
|---|---|
| `config.ts` | `baseUrl()` en `frontendUrl()` uit environment variables |
| `cors.ts` | Platform CORS handling (`withCors`, `handlePreflight`); origins uit `ALLOWED_ORIGINS`, gelijk gehouden met platform-CORS via Bicep |
| `emailClient.ts` | Azure Communication Services e-mail sender |
| `kenteken.ts` | Kenteken normalisatie (`XX-99-XX` formaat), validatie, formatting |
| `rateLimit.ts` | In-memory rate limiter (5 aanvragen/uur per IP, per-instance) |
| `rdw.ts` | RDW Open Data integratie (voertuigdata + brandstof), 1u cache, 5s timeout |
| `storage.ts` | Azure Table Storage client (subscriptions table, CRUD + queries) |
| `templates.ts` | E-mail templates (bevestigingsmail, herinneringsmail) |

### Data model — `subscriptions` table

| Eigenschap | Partition Key | Row Key | Waarde |
|---|---|---|---|
| Sleutel | `kenteken` (genormaliseerd) | `sha256(email)` hex | — |
| Velden | | | `email`, `kenteken`, `apkDate`, `status` (pending/confirmed), `confirmToken`, `unsubscribeToken`, `createdAt`, `confirmedAt`, `remindersSent` |

### Data model — `runs` table (heartbeat)

| Eigenschap | Waarde |
|---|---|
| Doel | Heartbeat per herinneringsrun (door `remindersRun`/`remindersStatus` geschreven/gelezen; fail-open) |
| Gebruik | `/api/reminders/status` toont de laatste 7 rijen; `liveness-check.yml` controleert de heartbeat dagelijks |

### Herinneringslogica (`sendReminders`)

- **Thresholds:** T-60, T-30, T-7 (dagen vóór APK-vervaldatum)
- **Re-keuring detectie:** Als de APK-datum verder in de toekomst ligt dan opgeslagen, wordt `remindersSent` gereset (nieuwe cyclus)
- **RDW refresh:** Bij elke run wordt de APK-datum ververst vanuit RDW (voorkomt overbodige herinneringen)
- **Foutafhandeling:** RDW-storing of gederegistreerd voertuig → val terug op opgeslagen datum

### Rate limiting

- **In-memory, per-instance** — op Flex Consumption met meerdere instances is de effectieve limiet N × max
- **Limiet:** 5 subscribes per uur per IP
- Acceptabel op deze schaal

## Infrastructuur (`infra/main.bicep`)

Alle resources in dedicated resource group `rg-apkwekker` (westeurope), geen shared resources.

| Resource | Type | Naam | SKU |
|---|---|---|---|
| Storage Account | `Microsoft.Storage/storageAccounts` | `st${baseName}${uniqueString}` | Standard LRS |
| Table | `.../tableServices/tables` | `subscriptions` | — |
| Blob container | `.../blobServices/containers` | `function-releases` | Deploy storage |
| Log Analytics | `Microsoft.OperationalInsights/workspaces` | `log-${baseName}` | PerGB2018 (30d) |
| App Insights | `Microsoft.Insights/components` | `appi-${baseName}` | web |
| Server Farm | `Microsoft.Web/serverfarms` | `plan-${baseName}` | FC1 (FlexConsumption) |
| Function App | `Microsoft.Web/sites` | `func-${baseName}` | Linux, Node 20 |
| Static Web App | `Microsoft.Web/staticSites` | `swa-${baseName}` | Free |
| Email Service | `Microsoft.Communication/emailServices` | `email-${baseName}` | global, Europe |
| Managed Domain | `.../domains` | `AzureManagedDomain` | — |
| Communication | `Microsoft.Communication/communicationServices` | `acs-${baseName}` | global, Europe |

### Function App configuratie

- **Runtime:** Node 20
- **Scale:** max 40 instances, 2048 MB geheugen per instance
- **HTTPS only:** ja
- **Deployment storage:** blob container `function-releases`
- **App settings:** `AzureWebJobsStorage`, `DEPLOYMENT_STORAGE_CONNECTION_STRING`, `APPLICATIONINSIGHTS_CONNECTION_STRING`, `STORAGE_CONNECTION`, `REMINDER_TRIGGER_SECRET` (@secure), `FRONTEND_URL`, `ALLOWED_ORIGINS`

## Privacy & GDPR

- Double opt-in (bevestigingslink per e-mail)
- Eén-klik uitschrijven (token-based)
- Enkel e-mail + kenteken + consent timestamp opgeslagen
- Kenteken alleen is niet direct identifying, maar de combinatie wordt behandeld als persoonsgegeven
- Privacy policy beschikbaar op `/privacy.html`
