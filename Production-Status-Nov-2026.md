# Production Status (Nov 2026)

*Status per 2026-11-04, na de productie-hardening van okt/nov 2026. Tracker: `wishlist.md` in de repo.*

## Hosting

- **Frontend:** Azure Static Web Apps `swa-apkwekker` (Free) — Vite + TypeScript statische site
- **API:** Azure Functions v4 `func-apkwekker` (Flex Consumption FC1, Node 20, **8 functies**)
- **Data:** Table Storage `stapkwekkerhg76gbqfrdhiq` — tabellen `subscriptions` + `runs` (heartbeat)
- **Resource group:** `rg-apkwekker` (westeurope); infra als Bicep in `infra/`, infra-check via `scripts/verify-infra.sh`

## Domeinen

- **Canonieke host:** [https://apkwekker.com](https://apkwekker.com) — SWA custom hostname (apex via ALIAS + TXT `_dnsauth`-validatie)
- `apkwekker.autos` en `apkwekker.stoncoo.com` **301**'en erheen via Porkbun URL-forward (met pad + query; HTTPS-edge bewezen, HTTP-edge bij volgende check bevestigen)
- Config-propagatie: `FRONTEND_URL`, `ALLOWED_ORIGINS`, platform-CORS (`corsAllowedOrigins = allowedOrigins`) allemaal uit Bicep — één bron van waarheid

## Mail

- **Afzender:** `no-reply@notif.apkwekker.autos` (ACS CustomerManaged domein-resource + MailFrom, gelinkt aan `acs-apkwekker`)
- SPF / DKIM / DKIM2: **Verified** (DNS in Porkbun)
- **DMARC:** `p=none` + `rua=dmarc@apkwekker.autos` (rapporten binnen via Porkbun-forwarding)
- `List-Unsubscribe` / One-Click headers aanwezig in bevestigings- én herinneringsmails; ontvangst via Porkbun-forwarding (`privacy@`, `contact@`, `dmarc@`)
- Mailtest: mail-tester.com 7/10 "almost perfect"

## Monitoring

- **`liveness-check.yml`:** dagelijks 07:30 UTC — checkt `/api/health` + reminder-heartbeat (`/api/reminders/status`), opent automatisch een alert-issue bij falen
- **App Insights:** cookieless beacon in de frontend (lazy chunk, `disableCookiesUsage`) + server-telemetry op `log-apkwekker`/`appi-apkwekker`

## CI/CD (5 workflows)

| Workflow | Functie |
|---|---|
| `deploy-frontend.yml` | SWA-deploy op push naar `main` (`frontend/**`) |
| `deploy-api.yml` | Flex-deploy via scm `/api/publish` met `application/zip` (`az functionapp deploy` = HTTP 415 op Flex) |
| `reminders-cron.yml` | Dagelijks 06:30 UTC — herinneringenbatch via `POST /api/reminders/run` (`x-trigger-secret`); native timer 07:00 UTC blijft als fallback |
| `liveness-check.yml` | Dagelijks 07:30 UTC — health + heartbeat, alert-issue bij falen |
| `e2e.yml` | Playwright E2E tegen productie op push naar `main` |

**Secrets:** `AZURE_STATIC_WEB_APPS_API_TOKEN`, `AZURE_CREDENTIALS`, `REMINDER_TRIGGER_SECRET`
**Vars:** `API_BASE_URL`, `VITE_APP_INSIGHTS_CONNECTION_STRING`

## Kwaliteit (getest tegen productie)

- **API unit tests:** 53/53 ✅
- **Frontend unit tests:** 11/11 ✅
- **E2E (Playwright, productie):** 9/9 ✅
- Real-browser QA (desktop + mobiel 375×812) afgerond; browser-POST → rij in `subscriptions` → confirm → unsubscribe geverifieerd

## Open kalenderitems

| Item | Wanneer | Door |
|---|---|---|
| DMARC strakker: `p=none` → `p=quarantine` (na ~2 weken rapporten) | ~13 nov 2026 | eigenaar (DNS-record in Porkbun) |
| Search Console-registratie apkwekker.com | vóór lancering | eigenaar |
| Lancering (Reddit/Tweakers/FB launchposts uit `docs/marketing/`) | gepland | eigenaar |

Later optioneel: API onder `api.apkwekker.com` binden; `MAIL_FROM` naar `notif.apkwekker.com` voor link-consistentie in e-mails.

---

[Terug naar Home](./Home) · [[Architecture]] · [[Deployment]] · [[Artifact-Log]]
