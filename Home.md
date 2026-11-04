# APKwekker Wiki

**Nooit meer je APK vergeten.** Gratis APK-herinnering per e-mail + voertuigpaspoort uit RDW open data.

**Live:** https://apkwekker.com — apkwekker.autos en apkwekker.stoncoo.com 301'en erheen (Porkbun URL-forward).

---

## Inhoud

| Pagina | Onderwerp |
|---|---|
| [[Architecture]] | Systeemarchitectuur, componenten, datastroom |
| [[Deployment]] | CI/CD pipelines, Azure resources, configuratie |
| [[Production-Status-Nov-2026]] | Actuele productiestaat na productie-hardening (nov 2026) |
| [[Business-Plan]] | Business plan, marktonderzoek, financiële projectie |
| [[Marketing]] | Marketingplan, kanalen, KPI's, verdienmodel |
| [[Artifact-Log]] | Volledig resource-inventaris (Azure, GitHub, secrets) |

## Snelle feiten

- **GitHub repo:** [toinevl/apkwekker](https://github.com/toinevl/apkwekker)
- **Canoniek domein:** [apkwekker.com](https://apkwekker.com)
- **Frontend:** Azure Static Web Apps (Free) — Vite + TypeScript
- **API:** Azure Functions v4 (Node 20, Flex Consumption, 8 functies)
- **Data:** Azure Table Storage (`subscriptions` + `runs`) + RDW Open Data API (voertuiginformatie)
- **E-mail:** Azure Communication Services — afzender `no-reply@notif.apkwekker.autos` (SPF/DKIM verified, DMARC + List-Unsubscribe), double opt-in + T-60/T-30/T-7 herinneringen
- **Monitoring:** `liveness-check.yml` dagelijks 07:30 UTC + cookieless App Insights-beacon
- **Tests:** API 53/53 ✅ · Frontend 11/11 ✅ · E2E 9/9 (tegen productie) ✅
- **Resource group:** `rg-apkwekker` (westeurope)

## Endpoints

| Endpoint | Methode | Doel |
|---|---|---|
| `/api/health` | GET | Health check |
| `/api/vehicle/{kenteken}` | GET | Voertuigpaspoort uit RDW |
| `/api/subscribe` | POST | Aanmelden (double opt-in) |
| `/api/confirm?token=` | GET | Bevestig aanmelding |
| `/api/unsubscribe?token=` | GET | Eén-klik uitschrijven |
| `/api/reminders/run` | POST | Herinneringenbatch handmatig triggeren (auth: `x-trigger-secret`) |
| `/api/reminders/status` | GET | Laatste 7 heartbeat-rijen (auth: `x-trigger-secret`) |
| Timer `sendReminders` | — | Dagelijks 07:00 UTC (fallback), stuurt T-60/T-30/T-7 herinneringen |
