---
title: "Aanmeldformulier voor aanbieders"
description: "Gebruikershandleiding en technische referentie voor de module Aanmeldformulier voor aanbieders."
sidebar_position: 24
---
![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Pro-functie
Deze pagina beschrijft een functionaliteit van de add-on **MHM Rentiva Pro**. Deze maakt geen deel uit van de gratis
Lite-editie op WordPress.org en vereist dat Pro naast Lite is geïnstalleerd, plus een geldige licentie.
Zie [Edities — Lite vs Pro](/docs/) voor de volledige verdeling, of koop Pro via [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Doel
Deze pagina beschrijft de module Aanmeldformulier voor aanbieders als standaardreferentie, zowel technisch als operationeel.
:::

# 🚗 Aanmeldformulier voor aanbieders

## Inhoud
- Gebruik
- Functies
- Opmerkingen voor ontwikkelaars

De module Aanmeldformulier voor aanbieders is ontworpen om het aanmeldproces voor **aanbieders** te beheren en aan bezoekers te tonen op het MHM Rentiva-platform.

## Gebruik

:::tip AFBEELDING VOLGT BINNENKORT
Hier wordt een schermafbeelding toegevoegd van hoe deze module er aan de voorkant (voor bezoekers) uitziet.
:::

Gebruik de onderstaande shortcode om deze module aan een pagina of bericht toe te voegen:

```shortcode
[rentiva_vendor_apply]
```

Je kunt de module ook visueel invoegen vanuit de Gutenberg-blokeditor door **"MHM Rentiva → Vendor Application Form"** te selecteren.

### Parameters

De volgende parameters zijn beschikbaar in de shortcode:

| Parameter | Standaard | Beschrijving |
| :--- | :--- | :--- |
| - | - | Deze shortcode accepteert geen parameters. |


## Functies

### 📱 Responsief ontwerp
- **Mobiel:** Lay-out met één kolom.
- **Tablet (onder 782px):** Geoptimaliseerde weergave.
- **Desktop:** Volledige weergave met het ingestelde aantal kolommen of de ingestelde breedte.

### 🚀 Gericht op prestaties
- **Slimme caching:** Databasequery's worden door het systeem geoptimaliseerd en gecachet.
- **Voorwaardelijk laden:** Statische bestanden worden alleen geladen op pagina's waar de module wordt gebruikt.

### 📜 Aanbiedersovereenkomst

Als **Aanbiedersovereenkomst vereisen** is ingeschakeld (**Instellingen → Marktplaats voor aanbieders → Aanbiedersovereenkomst**), toont het formulier de tekst van de overeenkomst en een verplicht selectievakje voor toestemming; zonder dat vakje kan de aanmelding niet worden verzonden. Als de tekst leeg is, wordt in plaats daarvan een ingebouwd sjabloon getoond. Dit is een startpunt, geen juridisch advies: controleer het en pas het aan je bedrijf en de lokale wetgeving aan. De tekst accepteert `# Heading`, `**bold**`, `- list item` en `---`. Zie [Onboarding van aanbieders](/docs/vendor/onboarding).

### 📝 Formuliersecties en statussen

Het formulier heeft de secties **Persoonlijke gegevens** (naam en e-mailadres komen uit het account; telefoonnummer en plaats worden gevraagd), **Financiële gegevens** (**Naam rekeninghouder**, **IBAN**, optioneel **Belastingkantoor** en **Belastingnummer**), **Over jou** (**Korte bio**), **Vereiste documenten** en, als de overeenkomst is ingeschakeld, **Aanbiedersovereenkomst**. De IBAN wordt gecontroleerd wanneer het formulier wordt verzonden. Hetzelfde formulier wordt geopend in het tabblad **Word aanbieder** van Mijn account.

Wat een bezoeker ziet in plaats van het formulier: een verzoek om in te loggen (niet ingelogd); *Your application is under review.* na het verzenden; *You are already a vendor on this site.* met **Naar het aanbiederspaneel**; *Your vendor account is suspended.*; een melding dat nieuwe aanmeldingen gesloten zijn; en, voor een account dat je hebt opgezegd en geblokkeerd, *This account cannot apply to become a vendor.* met **Voertuigen bekijken** en **Schrijf naar het sitebeheer**. Zie [Onboarding van aanbieders](/docs/vendor/onboarding).

## Opmerkingen voor ontwikkelaars

- **HTML-structuur:** Alle containers beginnen met de class `.mhm-rentiva-vendor-apply-wrapper`.
- **Aanpassing:** CSS-variabelen (`--mhm-color-primary`, enz.) worden overgenomen uit het globale bestand `css-variables.css`.

## Samenvatting van de sectie
- De pagina Aanmeldformulier voor aanbieders is afgestemd op de standaard documentatiestructuur met consistente referentiekoppen.

## Wijzigingslog
| Datum | Versie | Opmerking |
|---|---|---|
| 01.12.2026 | Pro 6.7.0 | Formuliersecties en de statussen die een bezoeker ziet gedocumenteerd. |
| 18.11.2026 | Pro 6.5.0 | Aanbiedersovereenkomst op het formulier, met het ingebouwde sjabloon bij een lege tekst, gedocumenteerd. |
| 23.04.2026 | 4.27.2 | Engelse vertaling toegevoegd. |
| 19.03.2026 | 4.21.0-docs | Pagina alfabetisch geordend en tijdelijke afbeelding toegevoegd. |
