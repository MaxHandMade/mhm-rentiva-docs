---
id: export
title: "Exporteren"
sidebar_position: 13
slug: /features-usage/export
---
![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Pro-functie
Deze pagina beschrijft een functie van de **MHM Rentiva Pro**-add-on. Deze maakt geen deel uit van de gratis
Lite-editie op WordPress.org en vereist dat Pro naast Lite is geïnstalleerd, plus een geldige licentie.
Zie [Edities — Lite vs Pro](/docs/) voor de volledige verdeling, of haal Pro op [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

Het scherm Exporteren schrijft je verhuurgegevens naar een bestand voor analyse, boekhouding of back-up. Open het via **MHM Rentiva > Exporteren**, of via de knop **Exporteren** rechtsboven in de boekingslijst.

:::info Wie kan exporteren
Alleen gebruikers met de rechten **manage options** (beheerders) kunnen het scherm openen, een bestand downloaden of de REST-routes ervan gebruiken. Een rol die alleen het WordPress-recht "export" heeft, wordt geweigerd met een 403-fout.
:::

---

## Kies wat je exporteert

Drie tabbladen, elk met het aantal records dat het bevat:

1. **Boekingen:** de boekingsrecords met klant-, voertuig- en betaalgegevens.
2. **Voertuigen:** de voertuigvoorraad, de specificaties en prijzen.
3. **Applicatielogs:** de records van het applicatielog.

Het tabblad dat je kiest, wordt in het paginaadres bewaard.

![Exportscherm](/img/docs/screens/export-screen.webp)

*Exporteren: tabbladen, filters, voorbeeld, het bestandsvak en de exportgeschiedenis*

---

## Filters

Het vak **Welke boekingen / Welke voertuigen / Welke records** beperkt het bestand. Een leeg filter neemt alle records mee.

| Tabblad | Filters |
| :--- | :--- |
| **Boekingen** | **Aangemaakt in** (Altijd, Vandaag, Gisteren, Laatste 7 dagen, Laatste 30 dagen, Deze maand, Vorige maand, Dit jaar, Vorig jaar, of Aangepast bereik met een begin- en einddatum), **Boekingsstatus**, **Betaalstatus**, **Betaalmethode** |
| **Voertuigen** | **Categorie**, **Publicatiestatus** (Gepubliceerd of Elke status), **Eigenaar** (Alle eigenaren, Deze site of Aanbieders) |
| **Applicatielogs** | **Aangemaakt in** |

Het datumfilter werkt op de dag waarop het record is aangemaakt, in de tijdzone van je site. Een begindatum na de einddatum wordt geweigerd voordat er iets wordt verzonden. Op een telefoon kun je het filtervak inklappen.

## Voorbeeld

**Voorbeeld** toont hoeveel records overeenkomen en een steekproef van vijf rijen (een steekproef van boekingen bevat geen contactgegevens). Als je een filter wijzigt, wordt het voorbeeld gewist, zodat een oud aantal nooit naast nieuwe filters staat.

Als er niets overeenkomt, meldt het scherm dat (bij boekingen staat er ook wanneer de eerste bevestigde boeking is gemaakt) en luidt de downloadknop **Niets om te downloaden**. Een leeg bestand wordt nooit gedownload; als je toch een lege selectie verstuurt, keer je terug naar het scherm met een melding.

## Het bestandsvak

- **Formaat:** **CSV** (opent in Excel, Numbers en Google Sheets) of **JSON** (om de gegevens naar een ander systeem over te zetten).
- **Kolommen in het bestand:** de lijst met kolommen die het bestand krijgt.
- **Downloaden:** de knop toont hoeveel records het bestand bevat, zodra je een voorbeeld hebt.

### CSV-bestanden

- UTF-8 met een byte order mark, zodat Excel letters met accenten correct leest.
- **Kopteksten zijn in de taal van de site.** Datums en tijden staan in de **tijd van je site**, geschreven als `2026-11-30 14:30`. Bedragen hebben twee decimalen; ID's en bedragen blijven getallen.
- Boekingsbestanden bevatten: ID, Aangemaakt, Status, Betaalstatus, Gateway, Voertuig, Ophalen, Inleveren, Ophaallocatie, Inleverlocatie, Voertuiglocatie (vandaag), Totaal, Betaald bedrag, Valuta, Naam klant, E-mail klant en Telefoon klant. De ophaal- en inlever**locaties** worden alleen ingevuld bij transferboekingen. **Voertuiglocatie (vandaag)** is de verhuurlocatie van het voertuig vandaag, niet op het moment van de boeking, en is leeg bij transfers.
- **Formule-escape:** een cel die een spreadsheet als formule zou kunnen uitvoeren (hij begint met `=`, `+`, `-` of `@`, met of zonder onzichtbare tekens ervoor) krijgt een `'` ervoor, zodat hij als platte tekst opent. Dezelfde controle wordt uitgevoerd na een `;`, `,`, tab, `|` of regeleinde binnen een cel, omdat spreadsheets in sommige talen (zoals Turks en Duits) een CSV-bestand splitsen bij `;`. Dit geldt voor elk CSV- en XLS-bestand dat Pro schrijft: exports, rapportbestanden en de uitbetalings-CSV.

### JSON-bestanden

- Veldnamen zijn Engels en vast. Datums zijn ISO 8601 met de offset van je site; getallen zijn getallen.
- Een JSON-export wordt niet afgekapt op 50 rijen, en het aantal records is gelijk aan dat van het voorbeeld.

:::caution Verouderde JSON-sleutels, verwijderd in 7.0
JSON-bestanden van boekingen en logs bevatten nog de oude sleutel `date` (en, bij boekingen, het oude blok `contact`) naast de nieuwe sleutels `created` en `customer_name`, `customer_email`, `customer_phone`. De oude sleutels worden verwijderd in 7.0; lees de nieuwe.
:::

---

## Geschiedenis

Elk bestand dat je downloadt, wordt toegevoegd aan de tabel **Geschiedenis**: de datum, het recordtype, het formaat, het aantal rijen en de gebruiker. De tabel bewaart de **laatste 50** exports. **Verwijderen** haalt alleen een item uit de geschiedenis; het bestand zelf wordt niet verwijderd.

---

## Voor ontwikkelaars

Routes onder `/wp-json/mhm-rentiva/v1/admin/export/` (allemaal vereisen ze `manage_options`):

- `GET history` geeft de geschiedenis terug.
- `DELETE {id}` verwijdert één item uit de geschiedenis.
- `POST preview` geeft het aantal records en een steekproef van vijf rijen terug voor het geselecteerde type en de filters.

Het bestand zelf is een gewone formulier-POST naar `admin-post.php` (actie `mhmrentiva_export`) met een nonce.

---

### Samenvatting van de sectie
- Exporteer Boekingen, Voertuigen of Applicatielogs als CSV of JSON, met filters en een voorbeeld.
- Alleen beheerders (manage options) kunnen exporteren; elk spreadsheetbestand escapet formules.
- Lege selecties downloaden niets; de geschiedenis bewaart de laatste 50 exports.

### Wijzigingslog
| Datum | Versie | Opmerking |
| :--- | :--- | :--- |
| 01.12.2026 | Pro 6.7.0 | Exporteren opnieuw opgebouwd: tabbladen Boekingen, Voertuigen en Applicatielogs, filters, voorbeeld, bestandsvak, geschiedenis van de laatste 50 exports. Recht manage options vereist. CSV-datums in de tijd van de site, nieuwe boekingskolommen, kopteksten in de taal van de site, JSON-correcties, formule-escape in elk CSV- en XLS-bestand. Knop Exporteren in de boekingslijst. |
| 12.05.2026 | 4.52.0 | Volledige migratie naar React SPA. Live voorbeeld van records, exportgeschiedenis via REST met verwijderen per item, CSV-download via admin-post.php behouden. ~780 regels verouderde PHP-rendering verwijderd. |
| 23.04.2026 | 4.27.2 | Documentatie gesynchroniseerd met de huidige release van de plugin. |
| 26.03.2026 | 4.23.0 | 4 kritieke exportbugs opgelost (post_type, aantal records, verwijderen uit geschiedenis, PHP 8-typefout). |
| 19.03.2026 | 4.21.2 | Exportmodules, filteropties en exportgeschiedenis uitgelegd aan de hand van de echte interface. |
| 26.02.2026 | 4.21.0 | Eerste versie aangemaakt. |