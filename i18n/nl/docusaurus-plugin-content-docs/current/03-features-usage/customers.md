---
id: customers
title: "Klantbeheer"
sidebar_label: "Klanten"
sidebar_position: 10
slug: /features-usage/customers
---
![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info React SPA (sinds v4.39.0)
De pagina Klanten is in v4.39.0 volledig gemigreerd naar een **React SPA** die werkt op basis van de REST API. De verouderde `CustomersListTable.php`, `CustomersListPage.php`, `customers.js` en bijbehorende CSS-bestanden zijn verwijderd. De pagina laadt nu direct, met live zoeken, sorteerbare kolommen, een inschuivend detailpaneel en bulkverwijdering — allemaal zonder de pagina opnieuw te laden.
:::

Klantbeheer is het centrale onderdeel om een trouwe klantenkring op te bouwen en de boekingsgeschiedenis bij te houden. Je opent de volledige klantendatabase via **MHM Rentiva > Klanten**.

---

## 📊 Klantanalyse (belangrijkste statistieken)

Bovenaan de pagina tonen vier kaarten de groei en activiteit van je klantenkring:

:::info Geen klantenlimiet
Lite heeft geen limiet op het aantal klanten, dus op dit scherm verschijnt geen limietmelding.
:::

- **Totaal aantal klanten:** Het aantal klanten in het systeem.
- **Nieuw deze maand:** Het aantal klanten dat zich in de afgelopen 30 dagen heeft geregistreerd.
- **Actieve klanten:** Klanten met een boeking in de afgelopen 90 dagen.
- **Gem. besteding:** Het gemiddelde bedrag dat per klant is besteed.

---

![Klantenlijst met overzichtskaarten](/img/docs/screens/customers.webp)

---

## 👥 Klantenlijst en financieel overzicht

Met de klantentabel meet je de waarde (LTV - Lifetime Value) die elke gebruiker voor je bedrijf oplevert:

De kolommen zijn **Klant** (naam en e-mailadres), **Telefoon**, **Boekingen**, **Totaal besteed** en **Status** (VIP, Nieuw of Actief). Gebruik het filter **Alle / Actief / Nieuw / VIP** boven de tabel om de lijst te verfijnen.

Op een telefoon past de pagina zich aan het scherm aan en scrollt de tabel zijwaarts binnen een eigen vak, zodat je elke kolom kunt bereiken.

- **Boekingen:** Het totale aantal huur-/transfertransacties dat de klant heeft afgerond.
- **Totaal besteed:** De totale omzet uit alle transacties van de klant (met valutasymbool).

---

## ➕ Een nieuwe klant toevoegen

Het scherm voor handmatige klantregistratie is gestroomlijnd voor snelheid in de dagelijkse praktijk. Klik op **"Klant toevoegen"** om het scherm **Nieuwe klant toevoegen** te openen (met de link **Alle klanten** bovenaan ga je terug naar de lijst) en vul de volgende gegevens in:

- **Naam klant:** (Verplicht)
- **E-mail:** (Verplicht) — de unieke identificatie in het systeem.
- **Telefoon:** Voor communicatie.
- **Adres:** Basisadresgegevens voor facturering of het bepalen van het afleverpunt.

---

## 🖱️ Inschuivend klantdetailpaneel (v4.39.0+)

Klik op een rij in de klantentabel om een **inschuivend detailpaneel** te openen zonder de pagina opnieuw te laden:

- **Naam, E-mail, Telefoon, Adres**
- **Registratiedatum**
- **Totaal aantal boekingen** en **Totaal besteed**
- Datums van **eerste / laatste boeking**
- Snelkoppelingen: **Klant bewerken**, **Boekingen bekijken**

De volledige klantschermen (**Klantgegevens**, **Klant bewerken** en **Nieuwe klant toevoegen**) beginnen met een terug-link: **Alle klanten** op het detail- en toevoegscherm, **Terug naar klantgegevens** op het bewerkscherm.

Druk op **Escape** of klik buiten het paneel om het te sluiten.

Met de klantnaam in een rij open je hetzelfde paneel via het toetsenbord: geef de naam focus met **Tab** en druk op **Enter** (sinds 6.6.1).

---

## 🔍 Live zoeken en kolommen sorteren (v4.39.0+)

- **Live zoeken:** 300 ms debounce — zonder de pagina opnieuw te laden.
- **Sorteerbare kolommen:** **Klant**, **Boekingen** en **Totaal besteed**. Gebruik de knop in de kolomkop: de eerste klik sorteert van groot naar klein (aflopend), een tweede klik op dezelfde kolom draait de volgorde om. De gesorteerde kolom wordt aan schermlezers gemeld.
- **Alles selecteren:** Het selectievakje voor alles selecteren toont een streepje (gemengde markering) als slechts een deel van de rijen is geselecteerd, en geselecteerde rijen krijgen een lichtblauwe tint. Als je de sortering wijzigt, wordt de selectie gewist.
- **Bulkverwijdering:** Selecteer rijen via het selectievakje en klik op "Geselecteerde verwijderen". Een bevestigingsvenster van de browser voorkomt onbedoeld verwijderen.
- **CSV-export:** Downloadt alle klanten (per pagina) of alleen geselecteerde ID's. De actie wordt aan de serverkant verwerkt via admin-post.php. **Boekingen** en **Totaal besteed** worden als getallen weggeschreven, zodat een spreadsheet ze kan optellen. Tekst die een spreadsheet als formule zou kunnen uitvoeren (die begint met =, +, - of @, ook na onzichtbare tekens, tekens met volledige breedte, of na een ;, ,, tab, | of regeleinde binnen de cel) krijgt een ' ervoor, zodat deze als platte tekst wordt geopend. Daardoor kan er een aanhalingsteken in een cel staan, bijvoorbeeld in een lijst met telefoonnummers.


---

## React-componenten (v4.39.0+)

| Component | Doel |
| :--- | :--- |
| `StatsCards` | Vier KPI-kaarten met kleurverloop bovenaan de pagina |
| `SearchBar` | Live zoekveld met debounce |
| `FilterBar` | Filters voor status / segment |
| `CustomerTable` | Sorteerbare tabel met paginering |
| `CustomerPanel` | Inschuivend detailpaneel |
| `Pagination` | Paginanavigatie |

**REST-endpoints:**
- `GET /wp-json/mhm-rentiva/v1/customers` — paginering, zoeken, sorteren
- `GET /wp-json/mhm-rentiva/v1/customers/{id}` — details
- `DELETE /wp-json/mhm-rentiva/v1/customers/bulk` — bulkverwijdering

Voor alle endpoints is de capability `manage_options` vereist.

---

### Samenvatting van dit onderdeel
- Volg de groei van je klanten met de **analysekaarten**.
- Herken je VIP-klanten aan de kolom **Totaal besteed**.
- Bekijk klantgegevens direct in het **inschuivende paneel** (zonder de pagina opnieuw te laden).
- Koppel alle boekingen aan klanten via de **centrale database**.

### Wijzigingslogboek
| Datum | Versie | Opmerking |
| :--- | :--- | :--- |
| 15.12.2026 | 6.6.1 | Klantrijen openen het detailpaneel via het toetsenbord. |
| 01.12.2026 | 6.5.0 | Klanten-CSV schermt formules af na scheidingstekens en regeleinden, met onzichtbare voorloopkarakters en tekens met volledige breedte; Boekingen en Totaal besteed blijven getallen. Het detail-, bewerk- en toevoegscherm hebben een terug-link. Op een telefoon scrollt de tabel Klanten binnen een eigen vak. |
| 18.11.2026 | 6.4.0 | Sorteren van de klantentabel via de kolomkop met melding aan schermlezers, gemengde markering bij alles selecteren en getinte geselecteerde rijen gedocumenteerd; kaarten, kolommen en filter afgestemd op het huidige scherm. |
| 09.11.2026 | 6.3.1 | Correctie: het vak "Lite-limietmelding" is verwijderd. Lite heeft geen klantenlimiet en toont geen limietmelding. |
| 11.05.2026 | 4.39.0 | Volledige migratie naar React SPA. Live zoeken, sorteerbare kolommen, inschuivend paneel, bulkverwijdering, CSV-export. Verouderde PHP-lijsttabel + jQuery verwijderd. |
| 23.04.2026 | 4.27.2 | Documentatie gesynchroniseerd met de huidige pluginrelease. |
| 27.03.2026 | 4.23.0 | Positie van de Lite-melding (onder de KPI-kaarten) gedocumenteerd. |
| 19.03.2026 | 4.21.2 | Klantenlijst, analysekaarten en registratieformulier bijgewerkt op basis van de echte interface. |
| 26.02.2026 | 4.21.0 | Eerste versie aangemaakt. |
