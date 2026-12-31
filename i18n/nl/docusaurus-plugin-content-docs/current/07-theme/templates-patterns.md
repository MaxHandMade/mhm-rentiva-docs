---
id: templates-patterns
title: "Aangepaste templates & blokpatronen"
sidebar_label: "Templates & patronen"
slug: /theme/templates-patterns
---
![Version](https://img.shields.io/badge/version-v0.3.0-blue?style=flat-square) ![FSE](https://img.shields.io/badge/FSE-Full_Site_Editing-success?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Doel
Deze pagina beschrijft de bloktemplates en -patronen die de visuele weergave van verhuuraanbiedingen, zoekresultaten en beheerinterfaces voor aanbieders bepalen.
:::

## Kerntemplates (`/templates`) — 10 in totaal

Deze HTML-templates bepalen de basisstructuur van de lay-out voor specifieke berichttypen en weergaven:

| Template | Bestand | Beschrijving |
|--------|-------|----------|
| **Homepage** | `front-page.html` | Lay-out van de homepage van de site. |
| **Algemene pagina** | `page.html` | `content-wide`-lay-out voor standaard WordPress-pagina's. |
| **Enkel voertuig** | `single-vehicle.html` | Lay-out van de pagina voor één voertuigaanbieding. |
| **Voertuigarchief** | `archive-vehicle.html` | Zoekresultaten en algemeen voertuigarchief. |
| **Accountpagina** | `page-account.html` | Uniforme shell voor het aanbiedersdashboard. |
| **404-pagina** | `404.html` | Aangepaste foutpagina voor niet-gevonden content. |
| **Algemeen archief** | `archive.html` | Standaard archieftemplate. |
| **Hoofdindex** | `index.html` | Standaard fallback-template van WordPress. |
| **Zoeken** | `search.html` | Pagina met zoekresultaten van WordPress. |
| **Enkel bericht** | `single.html` | Standaard template voor blogberichten. |

### Lay-out voertuigarchief (`archive-vehicle.html`)
```text
┌──────────────────────────────────────────┐
│              [Header Part]               │
├──────────────────────────────────────────┤
│           [Search Hero Pattern]          │
├───────────────────┬──────────────────────┤
│                   │                      │
│   [Filter Block]  │    [Results Grid]    │
│   (Collapsible on │    (3-column card)   │
│    Mobile)        │                      │
│                   │                      │
├───────────────────┴──────────────────────┤
│              [Footer Part]               │
└──────────────────────────────────────────┘
```

---

## Blokpatronen (`/patterns`) — 31 in totaal

Blokpatronen zijn vooraf geconfigureerde samenstellingen van Gutenberg-blokken, geregistreerd onder de categorie `rentiva`. v0.3.0 komt uit op 31 patronen:

### Homepagepatronen

| Patroon | Bestand | Beschrijving |
|-------|-------|----------|
| **Hero** | `homepage-hero.php` | Hero-sectie van de homepage. |
| **Zoek-hero** | `rentiva-search-hero.php` | Opvallende zoekfunctie met invoervelden voor locatie/datum. |
| **Vertrouwensbalk** | `homepage-trust-strip.php` | Logo's van vertrouwde merken. |
| **Hoe het werkt** | `homepage-how-it-works.php` | Stapsgewijze gebruikshandleiding. |
| **Diensten** | `homepage-services.php` | Sectie met introductie van de diensten. |
| **Informatieraster** | `homepage-info-grid.php` | Raster met informatiekaarten. |
| **Uitgelichte voertuigen** | `homepage-featured-vehicles.php` | Sectie op de homepage waarin voertuigen worden getoond. |
| **Boekings-CTA** | `homepage-booking-cta.php` | Call-to-action voor boekingen. |
| **Aanbevelingen** | `homepage-testimonials.php` | Sectie met klantbeoordelingen. |

### Paginapatronen

| Patroon | Bestand | Beschrijving |
|-------|-------|----------|
| **Over ons** | `rentiva-about-page.php` | Content van de pagina Over ons. |
| **Contact** | `rentiva-contact-page.php` | Formulier voor de contactpagina. |
| **FAQ** | `rentiva-faq-page.php` | Veelgestelde vragen. |
| **Privacy** | `rentiva-privacy-page.php` | Privacybeleid. |
| **Voorwaarden** | `rentiva-terms-page.php` | Gebruiksvoorwaarden. |
| **Aanmelden als aanbieder** | `rentiva-vendor-apply-page.php` | Aanmeldpagina voor aanbieders. |

### Componentpatronen

| Patroon | Bestand | Beschrijving |
|-------|-------|----------|
| **Account-shell** | `rentiva-account-shell.php` | Hoofdcontainer van het aanbiedersdashboard. |
| **Voertuiggegevens** | `rentiva-vehicle-details.php` | Informatieraster voor één voertuig. |
| **Voertuigenraster** | `rentiva-vehicles-grid-section.php` | Raster met voertuigkaarten. |
| **Uitgelichte voertuigen** | `rentiva-featured-vehicles-section.php` | Sectie met uitgelichte voertuigen. |
| **Voertuigvergelijking** | `rentiva-vehicle-comparison-page.php` | Pagina voor het vergelijken van voertuigen. |
| **Voertuigbeoordelingen** | `rentiva-vehicle-reviews.php` | Beoordelingen met waarderingen van voertuigen. |
| **Zoekresultaten** | `rentiva-search-results.php` | Lay-out van de zoekresultaten. |
| **Transfers zoeken** | `rentiva-transfer-search.php` / `rentiva-transfer-search-page.php` | Zoekformulier en pagina voor transfers. |
| **Transferresultaten** | `rentiva-transfer-results.php` / `rentiva-transfer-results-page.php` | Lay-out van de transferresultaten. |
| **Merken** | `rentiva-brands.php` | Sectie met voertuigmerken. |
| **Primaire CTA** | `rentiva-primary-cta.php` | Algemene call-to-action. |
| **Boekings-CTA** | `rentiva-booking-cta.php` | Call-to-action voor boekingen. |
| **Vertrouwde teams** | `rentiva-trusted-teams.php` | Vertrouwde zakenpartners. |
| **404-content** | `404-content.php` | Content van de 404-pagina. |

---

## Implementatie van responsive design

Het thema gebruikt een aanpak met "vloeiende typografie en spatiëring":

```json
/* theme.json - Fluid Header font size example */
"fontSizes": [
  {
    "slug": "xx-large",
    "size": "clamp(2rem, 4vw, 3rem)",
    "name": "XX Large"
  }
]
```

**Mobile-first rastersysteem**:
- Alle patronen zijn ontworpen met **CSS Grid** of **Flexbox**.
- Het patroon Resultatenraster gebruikt `repeat(auto-fill, minmax(300px, 1fr))` voor automatische aanpassing van het aantal kolommen.

---

## Templates aanpassen

Omdat dit een FSE-thema is, kun je templates overschrijven in de site-editor van WordPress:
1. Ga naar **Weergave → Editor → Templates**.
2. Selecteer de template (bijv. `Single Vehicle`).
3. Voeg blokken toe, verwijder ze of wijzig de volgorde naar wens.
4. **Publiceren**: je wijzigingen worden opgeslagen in de database, zodat de themabestanden ongewijzigd blijven.

### Overschrijven via een childthema (optioneel)
Als je liever aanpassingen via bestanden doet, kun je een childthema maken en je HTML-templates in dezelfde mapstructuur plaatsen.

---

## Wijzigingslog
| Datum | Versie | Opmerking |
|-------|-------|-----|
| 23.04.2026 | v0.3.0 | Engelse vertaling toegepast op Turkse secties. |
| 27.03.2026 | v0.3.0 | Volledige lijst met templates (10) en patronen (31) bijgewerkt. |
| 09.03.2026 | 1.0.0-docs | Documentatie over templates en patronen aangemaakt. |
