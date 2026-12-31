---
title: "Contactformulier"
description: "Gebruikershandleiding en technische referentie voor de module Contactformulier."
sidebar_position: 10
---
![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Doel
Deze pagina beschrijft de module Contactformulier als standaardreferentie en behandelt zowel de technische als de operationele aspecten.
:::

# 🚗 Contactformulier

## Inhoud
- Gebruik
- Parameters
- Spambescherming
- De berichten lezen
- Notities voor ontwikkelaars

Met het contactformulier kunnen bezoekers je vanaf je site een bericht sturen. Elk bericht wordt opgeslagen onder **MHM Rentiva > Contactberichten** en naar je gemaild.

## Gebruik

![Frontend-weergave van deze shortcode](/img/docs/screens/sc-contact.webp)

Gebruik de onderstaande shortcode om deze module aan een pagina of bericht toe te voegen:

```shortcode
[rentiva_contact]
```

Je kunt hem ook visueel invoegen vanuit de Gutenberg-blokeditor door **"MHM Rentiva → Contactformulier"** te selecteren. De installatiewizard maakt een pagina met een contactformulier voor je aan.

### Parameters

| Parameter | Standaard | Beschrijving |
| :--- | :--- | :--- |
| `type` | `general` | Formuliertype: `general`, `booking`, `support` of `feedback`. |
| `show_topic_selector` | `1` | Laat de bezoeker het onderwerp kiezen. Stel in op `0` om `type` vast te houden. |
| `title` | leeg | Aangepaste titel. |
| `description` | leeg | Aangepaste beschrijving. |
| `show_phone` | `1` | Toon het telefoonveld. |
| `show_company` | `0` | Toon het bedrijfsveld. |
| `show_vehicle_selector` | `0` | Toon een voertuigkeuze (voor vragen over boekingen). |
| `show_priority` | `0` | Toon de prioriteitskeuze (voor ondersteuningsverzoeken). |
| `show_attachment` | `1` | Toon het veld voor bijlagen. |
| `show_booking_id_field` | `0` | Toon het veld voor het boekingsnummer. |
| `show_company_info` | `1` | Toon het vak met contactgegevens (ingevuld onder **Instellingen > Algemeen > Merk- en contactgegevens**). |
| `redirect_url` | leeg | Pagina die na succesvol verzenden wordt geopend (alleen dezelfde site). |
| `success_message` | leeg | Vervangt de standaard succestekst. |
| `email_to` | leeg | Stuurt de berichten van dit formulier naar een ander adres in plaats van naar de standaardontvanger. |
| `auto_reply` | `1` | Stuur de bezoeker een automatisch antwoord. |
| `theme` | `default` | `default`, `compact` of `detailed`. |
| `class` | leeg | Extra CSS-klasse. |

## Spambescherming

Het formulier hoeft niet te worden ingesteld en legt de bezoeker niets voor om op te lossen. Een bericht dat op spam lijkt, wordt opgeslagen met de status **Spam** en er wordt geen e-mail of automatisch antwoord verstuurd; de bezoeker ziet het normale antwoord "ontvangen", zodat een bot niets te weten komt. Een bericht wordt als spam behandeld wanneer:

- een verborgen valveld is ingevuld;
- het te snel na het openen van de pagina is verzonden;
- het overeenkomt met je WordPress-lijst **Instellingen > Reacties > Niet toegestane reactiesleutels**;
- het meer links bevat dan toegestaan;
- hetzelfde bericht in de afgelopen 10 minuten vanaf hetzelfde adres is gekomen;
- Akismet, als het is geïnstalleerd en een sleutel heeft, het als spam markeert.

Twee limieten stel je in onder **MHM Rentiva > Instellingen > Algemeen > Merk- en contactgegevens**:

- **Minimaal aantal seconden vóór verzenden** (standaard 3, 0 schakelt het uit): een formulier of nieuwe beoordeling die eerder dan dit na het openen van de pagina wordt verzonden, geldt als bot.
- **Maximaal aantal links in een bericht** (standaard 3): een bericht met meer links dan dit gaat naar Spam. Bij 0 geldt dat voor elke link.

In dezelfde sectie staat **Toestemming privacyverklaring**: als deze is ingeschakeld, moeten afzenders vóór het verzenden een vakje voor de privacyverklaring aanvinken.

## De berichten lezen

Open **MHM Rentiva > Contactberichten**. Berichten worden weergegeven als Nieuw, Gelezen of Beantwoord; tegengehouden berichten staan onder het filter **Spam**, met bij elk bericht de reden. Als een bericht geen spam is, gebruik je **Geen spam** en wordt het een normaal nieuw bericht (op dat moment wordt er niets gemaild). Het typefilter biedt dezelfde typen als het formulier; Technische ondersteuning verschijnt pas zodra er een bericht van dat type bestaat. Bij een bericht dat een ingelogde klant over een van zijn eigen boekingen heeft verzonden, wordt de geselecteerde boeking getoond.

## Functies

### 📱 Responsief ontwerp
- **Mobiel:** Indeling met één kolom.
- **Tablet (onder 782px):** Geoptimaliseerde weergave.
- **Desktop:** Volledige weergave met het ingestelde aantal kolommen of de ingestelde breedte.

### 🚀 Gericht op prestaties
- **Voorwaardelijk laden:** Statische bestanden worden alleen ingeladen op pagina's waar de module wordt gebruikt.
- Het formulier bevat een beveiligingstoken, dus het wordt niet opgeslagen in de HTML-paginacache.

## Notities voor ontwikkelaars

- **HTML-structuur:** Alle containers beginnen met de klasse `.mhm-rentiva-contact-wrapper`.
- **Aanpassing:** CSS-variabelen (`--mhm-color-primary`, enz.) worden overgenomen uit het globale bestand `css-variables.css`.
- **Filters:** `mhmrentiva_contact_min_seconds`, `mhmrentiva_contact_max_links`, `mhmrentiva_contact_spam_reason` en `mhmrentiva_contact_attachment_max_bytes`.

## Samenvatting van de sectie
- Het formulier is standaard beschermd tegen spam; controleer het filter **Spam** als een bericht lijkt te ontbreken.

## Wijzigingslogboek
| Datum | Versie | Opmerking |
|---|---|---|
| 18.11.2026 | 6.4.0 | Spambescherming, optie voor privacytoestemming, spamfilter en boekingskoppeling in Contactberichten; parametertabel aangevuld. |
| 23.04.2026 | 4.27.2 | Engelse vertaling toegevoegd. |
| 19.03.2026 | 4.21.0-docs | Pagina alfabetisch geordend en tijdelijke afbeelding toegevoegd. |
