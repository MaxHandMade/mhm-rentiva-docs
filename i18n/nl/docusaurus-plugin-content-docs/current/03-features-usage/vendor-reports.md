---
id: vendor-reports
title: "Meldingen van aanbieders & bezwaren"
sidebar_label: "Meldingen van aanbieders"
sidebar_position: 12
slug: /features-usage/vendor-reports
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Pro-functie
Deze pagina beschrijft een functionaliteit van de add-on **MHM Rentiva Pro**. Deze maakt geen deel uit van de gratis
Lite-editie op WordPress.org en vereist dat Pro naast Lite is geïnstalleerd, plus een geldige licentie.
Zie [Edities — Lite vs Pro](/docs/) voor de volledige verdeling, of haal Pro op [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info React SPA (sinds v4.40.0)
De beheerpagina Meldingen van aanbieders is in v4.40.0 (Faz 6) gemigreerd naar een **React SPA**. Gegevens worden opgehaald via `/wp-json/mhm-rentiva/v1/vendor-reports/*` REST-endpoints. Componenten: `VendorReportsPage`, `FilterBar`, `ReportTable`, `DetailView`, `ActionForm`, `StatusBadge`. Flashmeldingen gebruiken het `window.mhmRentivaVendorReports.flash`-patroon (PHP `enqueue_assets()` leest `$_GET['updated']`/`$_GET['error']` voordat `history.replaceState` de parameters verwijdert).
:::

Het meldingssysteem voor aanbieders geeft aanbieders een gestructureerd kanaal om problemen voor te leggen aan de platformbeheerder en om bezwaar te maken tegen geautomatiseerde acties (zoals boetes bij intrekking). Eén aangepaste tabel, één gedeeld modaal venster, één beheerpagina — vijf verschillende contexten activeren het. **Vereist een Pro-licentie.**

Geïntroduceerd in [v4.35.0](/blog/rentiva-v4.35.0-release).

---

## Wat is een melding van een aanbieder?

Een melding van een aanbieder is een gestructureerd bericht van een aanbieder aan jou, de beheerder. Het is **geen** bericht voor klanten en **geen** openbare beoordeling. Het systeem ondersteunt vijf contexten:

| Context | Gebruikt voor | Waar de aanbieder het start (aanbiederspaneel) |
| :--- | :--- | :--- |
| `booking` | Problemen met klanten (niet komen opdagen, schade, geschil), of een boeking die de aanbieder niet kan nakomen | **Een probleem melden** in een boekingsrij en op de pagina **Details** van de boeking |
| `mhmrentiva_vehicle` | Een wijziging aan een advertentie die het paneel niet kan bewerken (categorie, prijs, foto's), of een probleem met een gepauzeerde advertentie | **Een probleem melden** in een advertentierij, en in een gepauzeerde rij in de geschiedenis van **Vertrouwensscore** |
| `vehicle_action` | Reden opgegeven bij het intrekken of pauzeren: dit schort de boete op | Het venster dat opent wanneer de aanbieder op **Intrekken** of **Pauzeren** klikt |
| `penalty` | Bezwaar maken tegen een al in rekening gebrachte boete | **Bezwaar maken tegen de sanctie** in de geschiedenis van **Vertrouwensscore** |
| `general` | Een vrij bericht aan jou | **Schrijf de beheerder** op **Vertrouwensscore** en **Mijn profiel** |

Alle vijf delen één gegevensstructuur (één rij in `wp_mhmrentiva_vendor_reports`) en hetzelfde beheerscherm. Een aanbieder kan alleen een melding maken over een eigen advertentie, een boeking van een eigen voertuig of een boete die aan hem is opgelegd.

---

## Flow voor aanbieders — een melding indienen

### Vanuit een boeking
1. De aanbieder opent **Boekingen** in het aanbiederspaneel.
2. Elke rij heeft **Een probleem melden** (de pagina **Details** van de boeking heeft dit ook).
3. Er opent een venster met een titel en een beschrijving (minimaal 20 tekens).
4. Bij het indienen wordt de melding opgeslagen als `open` en ontvang je een e-mail.

### Een advertentie intrekken of pauzeren
Standaard kost het intrekken van een advertentie vertrouwenspunten en wordt er een boete in het grootboek geschreven: een deel van de gemiddelde maandelijkse omzet van de aanbieder dat groeit met het aantal intrekkingen in de afgelopen 12 maanden (standaard 10%, 25% en 50%, onder **Instellingen > Marktplaats voor aanbieders > Instellingen boete bij intrekking**). De aanbieder kan uitleggen waarom:

1. In **Mijn advertenties** klikt de aanbieder op **Intrekken** (of **Pauzeren**).
2. Het venster toont de kosten: het aantal intrekkingen tot nu toe, de boete, de vertrouwensscore ervoor en erna, en de wachttijd voordat opnieuw adverteren mogelijk is.
3. De reden is optioneel. **Leeg:** de aanbieder accepteert de boete. **Minimaal 20 tekens:** het is een bezwaar, opgeslagen als een `vehicle_action`-melding, en de boete wacht op jouw beslissing.
4. De advertentie wordt in beide gevallen direct ingetrokken (of gepauzeerd).
5. Zolang het bezwaar open of in behandeling is, wordt de boete aangehouden. Als je het afwijst, wordt de boete in rekening gebracht; als je het accepteert, wordt de boete teruggedraaid en telt de intrekking niet mee.

Een aanbieder die opnieuw intrekt terwijl een bezwaar open is, voegt de nieuwe reden toe aan dezelfde melding; de bedragen worden opgeteld en jouw beslissing geldt voor allemaal. Een beslissing wordt één keer genomen: een gesloten melding kan niet worden heropend. Een advertentie die de aanbieder niet kan intrekken, krijgt geen bezwaar. **Pauzeren** kost vertrouwenspunten maar geen geld, dus er is geen boete om bezwaar tegen te maken.

### Bezwaar maken tegen een in rekening gebrachte boete
In **Vertrouwensscore > Geschiedenis van score en boetes** heeft een in rekening gebrachte boete **Bezwaar maken tegen de sanctie**. De aanbieder schrijft de reden en de melding wordt opgeslagen als `penalty`. De rij toont daarna de status van het bezwaar (**Openen**, **In behandeling**, **Opgelost**, **Afgewezen**). Een geaccepteerd bezwaar draait de boete terug en de geschiedenis toont *Bezwaar gegrond*.

### Contact opnemen met de beheerder
**Schrijf de beheerder** (op **Vertrouwensscore** en **Mijn profiel**) opent het venster met de context `general` voor een vrij bericht: suggesties, vragen over het account of alles wat niet in de andere vier past. Voor gesprekken met de site kan de aanbieder ook **Berichten > Schrijf naar het sitebeheer** gebruiken.

---

## Flow voor beheerders — een melding afhandelen

### Lijstpagina

**MHM Rentiva > Meldingen van aanbieders** opent een gepagineerde lijst, gefilterd op status (standaard: `open`) en context. Kolommen:

- Meldings-ID
- Naam + ID van de aanbieder
- Contextlabel (Boeking / Voertuig / Voertuigactie / Bezwaar tegen boete / Algemeen)
- Titel (link naar details)
- Statuslabel
- Aanmaakdatum
- Actieknop (details openen)

### Detailpagina

Als je op een melding klikt, opent de detailweergave met:

- Titel van de melding (kop)
- Status, aanbieder, context (met context_id-link indien van toepassing)
- Tijdstip van indienen
- Volledige beschrijving in een opgemaakt blok
- Bestaande beheerdersnotitie (indien aanwezig)
- Actieformulier (alleen voor niet-afgesloten meldingen):
  - Optioneel tekstveld voor een beheerdersnotitie
  - Drie verzendknoppen: **Markeren als opgelost**, **Afwijzen**, **Markeren als in behandeling**

### Neveneffecten van de afhandeling

| Context | "Markeren als opgelost" | "Afwijzen" |
| :--- | :--- | :--- |
| `booking` | Statusupdate + e-mail aan aanbieder | Hetzelfde |
| `mhmrentiva_vehicle` | Hetzelfde | Hetzelfde |
| `vehicle_action` | De intrekking telt niet mee en de aangehouden boete wordt teruggedraaid | De aangehouden boete wordt in rekening gebracht: de score daalt en de debetboeking wordt in het grootboek geschreven |
| `penalty` | De boete wordt teruggedraaid (een compenserende grootboekpost) en de geschiedenis toont *Bezwaar gegrond* | De boete blijft staan; het bezwaar wordt gesloten |
| `general` | Statusupdate + e-mail | Hetzelfde |

Beide afhandelingen sturen de aanbieder een e-mail (template `vendor_report_resolved`) met de beheerdersnotitie en de nieuwe status.

### Markeren als in behandeling

Stelt `status=in_review` in. De opschorting van de boete blijft actief (in_review telt als "open" voor de filtercallback). Geen e-mail aan de aanbieder — dit is een interne markering voor triage.

---

## Het boetefilter — `mhmrentiva_before_apply_penalty`

Twee filterhookpunten omsluiten de scoreaftrek en de grootboekpost. Plugins of thema's kunnen op dit filter inhaken om naast meldingen van aanbieders extra redenen voor opschorting toe te voegen:

```php
/**
 * @param bool   $apply      Whether to apply the penalty. Default true.
 * @param int    $vehicle_id Vehicle post ID.
 * @param int    $vendor_id  Vendor user ID.
 * @param string $reason     Penalty reason ('withdrawal').
 * @param float  $penalty    Pre-calculated penalty amount.
 */
add_filter('mhmrentiva_before_apply_penalty', function ($apply, $vehicle_id, $vendor_id, $reason, $penalty) {
    if ($reason === 'withdrawal' && my_holiday_freeze_active()) {
        return false; // suspend penalties during a platform-wide freeze
    }
    return $apply;
}, 20, 5);
```

De eigen `PenaltySuspensionHook` van de plugin registreert op prioriteit 10. Elke filtercallback die `false` retourneert, blokkeert de boete voor die uitvoering van de hook; een open vendor_action-melding is slechts een van meerdere mogelijke redenen.

---

## Database

Nieuwe aangepaste tabel `{prefix}mhmrentiva_vendor_reports`:

| Kolom | Type | Opmerkingen |
| :--- | :--- | :--- |
| `id` | BIGINT UNSIGNED AUTO_INCREMENT | Primaire sleutel |
| `vendor_id` | BIGINT UNSIGNED | Geïndexeerd |
| `context_type` | VARCHAR(20) | `booking` / `mhmrentiva_vehicle` / `vehicle_action` / `penalty` / `general` |
| `context_id` | VARCHAR(64) | Integer-ID, grootboek-UUID of NULL |
| `title` | VARCHAR(255) | |
| `description` | LONGTEXT | Minimaal 20 tekens, afgedwongen in de servicelaag |
| `status` | VARCHAR(20) | `open` / `in_review` / `resolved` / `rejected` |
| `admin_note` | LONGTEXT | NULL tot de eerste beheerdersactie |
| `admin_user_id` | BIGINT UNSIGNED | NULL tot de eerste beheerdersactie |
| `created_at` | DATETIME | |
| `updated_at` | DATETIME | |
| `resolved_at` | DATETIME | Ingesteld wanneer de status overgaat naar een eindstatus (resolved/rejected) |

Indexen: `vendor_id`, `context_type`, `context_id`, `status`, samengesteld `(vendor_id, status)`, samengesteld `(context_type, context_id, status)` (het veelgebruikte pad voor het opzoeken van open meldingen), `created_at`.

Migratieklasse: `src/Core/Database/Migrations/VendorReportsMigration.php`. Geregistreerd in `DatabaseMigrator::run_migrations()`. `DatabaseMigrator::CURRENT_VERSION` verhoogd van 3.5.0 → 3.6.0 om de migratie op bestaande installaties te starten.

---

## Lite vs Pro

Het volledige meldingssysteem voor aanbieders wordt afgeschermd door `Mode::canUseVendorMarketplace()`. Bij Lite-abonnementen:

- Het submenu **Meldingen van aanbieders** in het beheer wordt niet geregistreerd.
- De AJAX-handler retourneert 403.
- Het gedeelde modale venster wordt niet ingeladen.
- De filtercallback voor boetes wordt nog steeds geregistreerd, maar retourneert altijd `apply` ongewijzigd (geen open meldingen, omdat aanbieders er geen kunnen indienen).

In de praktijk trekken Lite-aanbieders voertuigen op de oude manier in — directe boete, geen reden vastgelegd, geen mogelijkheid tot bezwaar. Een upgrade naar Pro ontgrendelt het volledige systeem.

Om dit lokaal te testen, activeer je een echte licentie op de lokale site — vanaf 5.0.0 is er geen constante of instelling die Pro ontgrendelt zonder een geverifieerd licentietoken.

---

## Uitbreidingspunten voor ontwikkelaars

| Hook / klasse | Doel |
| :--- | :--- |
| `mhmrentiva_before_apply_penalty` | Filter — schermt de scoreaftrek en grootboekpost af. Signatuur met 5 argumenten. |
| `mhmrentiva_vendor_report_created` | Action — wordt uitgevoerd nadat een melding is opgeslagen. Het e-mailsubsysteem luistert hiernaar. 3 argumenten. |
| `mhmrentiva_vendor_report_resolved` | Action — wordt uitgevoerd nadat de status naar een eindstatus is gewijzigd. 3 argumenten (report_id, vendor_id, new_status). |
| `VendorReportRepository` | Publieke API: `create()`, `find()`, `update_status()`, `find_by_vendor()`, `has_open_report_for()`, `reset_has_open_cache()` |
| `VendorReportService` | Publieke API: `create_report()`, `resolve_report()`, `reject_report()` |

---

## React-componenten (v4.40.0+)

| Component | Doel |
| :--- | :--- |
| `VendorReportsPage` | Root — aansturing van lijstweergave + detailweergave |
| `FilterBar` | Filterbediening voor status en context |
| `ReportTable` | Gepagineerde, filterbare lijst met meldingen |
| `DetailView` | Volledige details van de melding met aanbiedersinformatie en beschrijving |
| `ActionForm` | Formulier voor oplossen / afwijzen / markeren als in behandeling met beheerdersnotitie |
| `StatusBadge` | Statuslabel met kleurcodering (open / in_review / resolved / rejected) |

**REST-endpoints:**
- `GET /wp-json/mhm-rentiva/v1/vendor-reports` — gepagineerde lijst, filterbaar op status en context
- `GET /wp-json/mhm-rentiva/v1/vendor-reports/{id}` — details van één melding

Alle endpoints vereisen de capability `manage_options`.

---

### Wijzigingslog

| Datum | Versie | Opmerking |
| :--- | :--- | :--- |
| 15.12.2026 | Pro 6.8.1 | Aantallen voor een zelfstandig naamwoord (dagen, boekingen, voertuigen) en de melding over de minimale lengte gebruiken enkelvouds- en meervoudsvormen in elke meegeleverde taal. |
| 01.12.2026 | Pro 6.7.0 | Aanbiederskant herschreven voor het vernieuwde aanbiederspaneel: waar elke melding start, het venster voor intrekken en pauzeren, bezwaren, geaccepteerde en afgewezen beslissingen. |
| 06.05.2026 | 4.40.0 | Volledige migratie naar React SPA. VendorReportsPage, FilterBar, ReportTable, DetailView, ActionForm, StatusBadge. Flash-flagpatroon via `window.mhmRentivaVendorReports.flash`. |
| 23.04.2026 | 4.27.2 | Documentatie gesynchroniseerd met de huidige pluginrelease. |
| 05.04.2026 | 4.35.0 | Eerste versie — meldingssysteem voor aanbieders geïntroduceerd. 5 contexten (booking, vehicle, vehicle_action, penalty, general), filter voor opschorting van boetes, aangepaste databasetabel. |

---

## Zie ook

- [Release notes v4.35.0](/blog/rentiva-v4.35.0-release) — introductie van de functie
- [Levenscyclus van voertuigen](./vehicle-lifecycle) — flow voor pauzeren/intrekken/verlopen waarmee de context `vehicle_action` integreert
- [Aanmelden als aanbieder](./shortcodes/vendor-apply) — hoe aanbieders zich in de eerste plaats bij de marktplaats aansluiten
