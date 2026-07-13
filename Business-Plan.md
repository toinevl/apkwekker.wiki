# Business Plan

*Datum: 2026-07-11 · Status: geselecteerd concept*

## Doel

Een webapp die een **bescheiden maandelijks inkomen** genereert (doel: €100–€500/maand binnen 12 maanden) met nagenoeg geen operationele kosten, gehost op Azure, bouwbaar en onderhoudbaar door één persoon.

## Marktonderzoek — 3 alternatieven

Onderzoek uitgevoerd via SearXNG web search (micro-SaaS trend artikelen, Indie Hackers / HN side-project income threads, Nederlandse markt-gap analyse) plus directe validatie van de onderliggende databron (RDW open data API).

### Alternatief 1 — APKwekker (Nederlandse APK-herinnering + voertuiginzicht) ✅ Geselecteerd

**Wat:** Gratis service: vul je kenteken + e-mail in, krijg een herinnering voordat je APK verloopt. Direct ook een voertuigpaspoort (merk, model, bouwjaar, APK-datum, catalogusprijs, brandstof, trekgewicht) uit RDW open data.

**Doelgroep:** ~8,9M Nederlandse personenauto-eigenaren; specifiek particuliere eigenaren van auto's 4+ jaar oud (APK-plichtig) zonder garage-abonnement herinnering. RDW stuurt brieven, maar laat en papier; garages herinneren alleen eigen klanten.

**Verdienmodel (gelaagd):**
1. **Affiliate:** autoverzekering vergelijken (Independer/Zorgwijzer programma's betalen €15–€40 per lead), occasion-check services, trekhaak/onderhoud shops. Contextueel in voertuigpaspoort en herinneringsmails.
2. **Display ads** (bij >5k bezoeken/maand): EU-consent gebaseerde ads.
3. **Premium tier (later):** multi-vehicle fleet herinneringen voor ZZP'ers/kleine bedrijven (€1/voertuig/maand).

**Kosten:** RDW data is gratis en open (geen API-key). Azure SWA Free + Functions Flex Consumption + Table Storage + ACS Email ≈ €5–€15/maand. Geen LLM-kosten in de core loop.

**Waarom het kan winnen:** terugkerende betrokkenheid by design (een herinnering brengt de gebruiker elk jaar terug, en e-mailadressen groeien naar een owned marketingkanaal), evergreen search demand ("apk verlopen", "apk check kenteken"), en bestaande kenteken-domeinexpertise plus de exacte Azure stack.

**Risico's:** concurrenten bestaan (kentekencheck.nl toont APK-data; sommige garages bieden herinneringen). Differentiator: de *herinnering* als product, niet de lookup; niemand bezit "APK-wekker" mindshare. E-mail deliverability moet beheerd worden (SPF/DKIM via ACS).

### Alternatief 2 — TrekCheck (trekgewicht-check op kenteken)

**Wat:** Vul kenteken (auto) + caravan/aanhanggewicht → direct juridische check (geremd/ongeremd max, rijbewijs BE vereiste, combinatiegewicht). RDW levert alle trekvelden.

**Doelgroep:** Nederlandse caravan-eigenaren (~450k caravans), aanhanger-huurs, boot-eigenaren.

**Risico's:** zeer seizoensgebonden, kleiner zoekvolume, single-feature site is makkelijk te klonen, ANWB biedt al een caravan-gewicht check. Lager plafond — maar een natuurlijke **feature** binnen alternatief 1's voertuigpaspoort.

### Alternatief 3 — SollicitatieMaatje AI (Nederlandse AI sollicitatiebrief-generator)

**Wat:** Plak een vacature-URL + je CV-hoogtepunten → op maat gemaakte Nederlandse sollicitatiebrief. Freemium: 1 gratis brief, credits voor meer (€4,95 voor 5).

**Risico's:** drukbeconcurreerde markt, per-use LLM kosten betekenen verlies op gratis gebruikers, payment integratie (Mollie/Stripe), content moderatie. Hoogste omzetplafond maar hoogste kosten, hoogste concurrentie, geen terugkerende betrokkenheid.

## Scoring & selectie

| Criterium (gewicht) | APKwekker | TrekCheck | SollicitatieMaatje |
|---|---|---|---|
| Marktgomvang / zoekvraag (25%) | 5 | 3 | 4 |
| Concurrentiegat (20%) | 4 | 3 | 2 |
| Terugkerende betrokkenheid / owned channel (20%) | 5 | 2 | 1 |
| Operationele kosten & eenvoud (20%) | 5 | 5 | 2 |
| Fit met bestaande expertise & stack (15%) | 5 | 5 | 3 |
| **Gewogen totaal** | **4.8** | **3.5** | **2.4** |

**Geselecteerd: APKwekker** — met TrekCheck's trekgewicht-check geabsorbeerd als voertuigpaspoort-feature (nagenoeg gratis toe te voegen aangezien de RDW-velden al worden opgehaald).

## Financiële projectie (conservatief)

| Maand | Bezoeeken/maand | Abonnees | Omzet/maand | Kosten/maand |
|---|---|---|---|---|
| 3 | 500 | 150 | €0–€20 | €10 |
| 6 | 2.500 | 900 | €50–€120 (affiliate) | €12 |
| 12 | 8.000 | 3.500 | €150–€450 (affiliate + ads) | €15 |

Break-even verwacht rond maand 4–5. De e-maillijst is het compounding asset: elk jaarlijkse APK-herinneringsmail is een high-intent moment (auto is 1 jaar ouder → verzekering switchen, onderhoud, vervanging).

## Juridisch / compliance

- **GDPR:** sla enkel e-mail + kenteken + consent timestamp op; double opt-in; één-klik uitschrijven; privacy policy pagina. Kenteken alleen is niet direct identifying, maar behandel het paar als persoonsgegeven.
- **RDW open data licentie:** gratis te hergebruiken, attributie gewaardeerd.
- **Affiliate disclosure** op site en in e-mails (Nederlands: "wij ontvangen mogelijk een vergoeding").
