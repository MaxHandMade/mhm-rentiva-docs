---
title: "Accountberichten"
description: "Gebruikershandleiding en technische referentie voor de module Accountberichten."
sidebar_position: 4
---
![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Pro-functie
Deze pagina beschrijft een functie van de add-on **MHM Rentiva Pro**. Deze maakt geen deel uit van de gratis
Lite-editie op WordPress.org en vereist dat Pro naast Lite is geïnstalleerd, plus een geldige licentie.
Bekijk [Edities — Lite vs Pro](/docs/) voor de volledige verdeling, of koop Pro op [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Doel
Deze pagina beschrijft de module Accountberichten: het scherm waar een ingelogde klant gesprekken leest en schrijft. Het is het tabblad **Berichten** van Mijn account en kan ook op elke andere pagina worden geplaatst.
:::

# 🚗 Accountberichten

## Inhoud
- Gebruik
- Wat de klant ziet
- Functies
- Opmerkingen voor ontwikkelaars

De module Accountberichten toont een klant zijn gesprekken met de aanbieders aan wie hij een vraag heeft gesteld en met het sitebeheer. Beheerders lezen dezelfde gesprekken onder **MHM Rentiva > Berichten**; zie [Berichtensysteem](../messages.md).

## Gebruik

:::tip AFBEELDING VOLGT BINNENKORT
Hier wordt een schermafbeelding toegevoegd die de weergave van deze module aan de voorkant (voor de klant) laat zien.
:::

Gebruik de onderstaande shortcode om deze module aan een pagina of bericht toe te voegen:

```shortcode
[rentiva_messages]
```

Je kunt de module ook visueel invoegen vanuit de Gutenberg-blokeditor door **"MHM Rentiva → Accountberichten"** te selecteren, of met de Elementor-widget **Mijn berichten**. Een bezoeker die niet is ingelogd, wordt eerst gevraagd in te loggen.

### Parameters

De volgende parameters zijn beschikbaar in de shortcode:

| Parameter | Standaard | Beschrijving |
| :--- | :--- | :--- |
| `hide_nav` | `0` | `1` verbergt de navigatie van Mijn account boven de berichten. |
| `show_thread_preview` | `0` | `1` toont de eerste woorden van het laatste bericht onder elk onderwerp. |
| `class` | `(empty)` | Voegt je eigen CSS-klasse aan de module toe. |

De optie **Navigatie verbergen** wordt niet meer aangeboden in de editors. Met WooCommerce actief (MHM Rentiva vereist dit) had deze nooit effect, dus pagina's die de optie nog bevatten, worden hetzelfde weergegeven.

## Wat de klant ziet

- **De lijst en het gesprek** staan naast elkaar; op een telefoon ziet de klant ze één voor één. Elke rij toont met wie het gesprek is, het onderwerp, hoe lang geleden er iets is gebeurd en een label (bijvoorbeeld **Nieuw antwoord**, **Wacht op antwoord**, **Beantwoord** of **Gesloten**). De filters **Alles**, **Aanbieders** en **Sitebeheer** beperken de lijst.
- **Nieuw bericht:** de klant kiest bij **Aan** uit zijn boekingen (een boeking van een voertuig van een aanbieder gaat naar de aanbieder, een boeking van een eigen voertuig van de site naar het sitebeheer) of een algemeen onderwerp. Een **Categorie** wordt alleen gevraagd bij een algemeen onderwerp. Een vraag vanaf het profiel van een aanbieder of vanaf een voertuigpagina opent een korter formulier, **Vraag aan** de aanbieder of het sitebeheer, met een optionele lijst **Welk voertuig?**.
- **Binnen een gesprek** kan de klant antwoorden, **Melden bij het sitebeheer** (een korte notitie die alleen het sitebeheer leest) en het gesprek sluiten. In een gesloten gesprek kan niet meer worden geschreven.
- **Telefoonnummers, e-mailadressen en links** die de andere partij schrijft, zijn verborgen totdat de klant een bevestigde boeking bij die aanbieder heeft; een klein label zoals "telefoonnummer verborgen" laat zien waar iets is weggehaald.
- **Limieten:** een bericht is maximaal 2.000 tekens lang, en een klant kan per uur 5 nieuwe gesprekken starten en 30 berichten versturen. Een tweede vraag over hetzelfde voertuig of dezelfde boeking wordt aan het openstaande gesprek toegevoegd. Elk tekstvak toont zijn limiet ("Maximaal 2.000 tekens.").

## Functies

### 📱 Responsief ontwerp
- **Mobiel:** Indeling met één kolom.
- **Tablet (onder 782px):** Geoptimaliseerde weergave.
- **Desktop:** Lijst en gesprek naast elkaar.

### 🚀 Gericht op prestaties
- **Niet in cache:** het scherm toont de gesprekken van één persoon, dus het wordt bij elk bezoek op de server opgebouwd en nooit als gecachte HTML bewaard.
- **Voorwaardelijk laden:** Statische bestanden worden alleen geladen op pagina's waar de module wordt gebruikt.

## Opmerkingen voor ontwikkelaars

- **HTML-structuur:** Het hoofdelement van de module heeft de klasse `.rvs-msgs`.
- **Aanpassing:** CSS-variabelen (`--mhm-color-primary`, enz.) worden overgenomen uit het globale bestand `css-variables.css`.
- **REST:** het klantenscherm gebruikt geen REST-routes meer; de oude `/customer/messages*`-routes zijn verwijderd. Zie [Berichten-REST](../../08-api/v1/messages-rest-endpoints.md).
- **Hook:** `mhmrentiva_message_reported` wordt uitgevoerd wanneer een klant of een aanbieder een gesprek meldt. De argumenten zijn het gespreks-ID en de partij die de melding heeft gedaan.

## Samenvatting van de sectie
- Accountberichten is het eigen berichtenscherm van de klant: lijst, gesprek, nieuw bericht en melden.
- Contactgegevens blijven verborgen totdat een boeking is bevestigd, en limieten beschermen aanbieders tegen een stortvloed aan berichten.

## Wijzigingslog
| Datum | Versie | Opmerking |
|---|---|---|
| 02.12.2026 | Pro 6.7.1 | Navigatie verbergen verwijderd uit de editors (geen effect). |
| 01.12.2026 | Pro 6.7.0 | Scherm opnieuw opgebouwd: lijst en gesprek naast elkaar, formulieren voor nieuw bericht en vraag aan aanbieder, melden, limieten. Parameters `hide_nav` en `show_thread_preview` gedocumenteerd. |
| 23.04.2026 | 4.27.2 | Engelse vertaling toegevoegd. |
| 19.03.2026 | 4.21.0-docs | Pagina alfabetisch geordend en tijdelijke afbeelding toegevoegd. |
