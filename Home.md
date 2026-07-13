# APKwekker Wiki

**Nooit meer je APK vergeten.** Gratis APK-herinnering per e-mail + voertuigpaspoort uit RDW open data.

**Live:** https://victorious-pebble-0f3357803.7.azurestaticapps.net

---

## Inhoud

| Pagina | Onderwerp |
|---|---|
| [[Architecture]] | Systeemarchitectuur, componenten, datastroom |
| [[Deployment]] | CI/CD pipelines, Azure resources, configuratie |
| [[Business-Plan]] | Business plan, marktonderzoek, financiële projectie |
| [[Marketing]] | Marketingplan, kanalen, KPI's, verdienmodel |
| [[Artifact-Log]] | Volledig resource-inventaris (Azure, GitHub, secrets) |

## Snelle feiten

- **GitHub repo:** [toinevl/apkwekker](https://github.com/toinevl/apkwekker)
- **Frontend:** Azure Static Web Apps (Free) — Vite + TypeScript
- **API:** Azure Functions v4 (Node 20, Flex Consumption)
- **Data:** Azure Table Storage (abonnementen) + RDW Open Data API (voertuiginformatie)
- **E-mail:** Azure Communication Services (double opt-in + T-60/T-30/T-7 herinneringen)
- **Tests:** API 29/29 ✅ · Frontend 11/11 ✅
- **Resource group:** `rg-apkwekker` (westeurope)

## Endpoints

| Endpoint | Methode | Doel |
|---|---|---|
| `/api/health` | GET | Health check |
| `/api/vehicle/{kenteken}` | GET | Voertuigpaspoort uit RDW |
| `/api/subscribe` | POST | Aanmelden (double opt-in) |
| `/api/confirm?token=` | GET | Bevestig aanmelding |
| `/api/unsubscribe?token=` | GET | Eén-klik uitschrijven |
| Timer `sendReminders` | — | Dagelijks 07:00 UTC, stuurt T-60/T-30/T-7 herinneringen |
