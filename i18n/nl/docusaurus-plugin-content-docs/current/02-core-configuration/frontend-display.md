---
id: frontend-display
title: "Instellingen voor front-end & weergave"
sidebar_label: "Front-end & weergave"
sidebar_position: 12
slug: /core-configuration/frontend-display
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

Het tabblad Front-end & weergave is een uitgebreid beheergedeelte waar je het uiterlijk van de plugin voor gebruikers, knoplabels, meldingen en pagina-URL's aanpast. Je opent het via **MHM Rentiva > Instellingen > Front-end & weergave**.

---

## 🎨 Kleuren

De sectie **Kleuren** staat als eerste op het tabblad. Hier stel je de ene accentkleur (hoofdkleur) in die de plugin op je site gebruikt: primaire knoppen, links, geselecteerde kalenderdagen en de zacht getinte pagina-achtergrond van de boekingsschermen. De front-end van MHM Rentiva gebruikt ook het lettertype Plus Jakarta Sans, geleverd vanuit de eigen bestanden van de plugin (geen verzoek aan Google), en hoeken van 4 px op kaarten, knoppen en boekingsvakken.

Onder **Accentkleur** kies je een modus:

- **Automatisch — kleur van de site gebruiken:** MHM Rentiva leest de kleur uit je site. Het controleert deze bronnen in volgorde en gebruikt de eerste echte kleur die het vindt:
  1. **Thema-instelling:** de hoofdkleur van een ondersteund thema (Thembay-thema's, Avanam, listeo, politic, upstudy en Astra). Als je deze nooit hebt gewijzigd, wordt de eigen standaardkleur van het thema gebruikt en staat er in de bronregel "standaard van thema".
  2. **Globale kleur van Elementor:** de globale kleur **Accent**, daarna **Primair**. De fabriekskleuren van Elementor worden genegeerd, dus alleen een kleur die jij hebt ingesteld telt mee.
  3. **Kleurenpalet van het thema (theme.json):** de knopkleur van een blokthema, daarna de paletkleuren `primary` en `accent`.
  4. **Standaard van MHM Rentiva:** een blauwe kleur (`#2271b1`) als geen van de bovenstaande bronnen een kleur oplevert.
- **Aangepaste kleur:** kies je eigen kleur met de kleurkiezer. Deze overschrijft het automatische resultaat.

Onder de kleurkiezer zie je:

- **Bron:** uit welke bron de huidige kleur komt, met een kleurstaal en de hexcode, bijvoorbeeld "Bron: thema-instelling (Astra)".
- **Voorbeeld:** een klein voorbeeld (knop, link, drie kalenderdagen, label "Bevestigd") dat opnieuw wordt ingekleurd terwijl je de kleur wijzigt.
- **Twee leesbaarheidsmeldingen**, alleen getoond wanneer nodig:
  - "Deze kleur is te licht voor tekst op de pagina..." De accentkleur blijft de vulkleur van knoppen, maar links en tekst gebruiken een donkerdere tint zodat ze leesbaar blijven. De hovertint wordt automatisch afgeleid; bij een zeer donkere accentkleur wordt deze juist lichter in plaats van donkerder.
  - "Deze lichte kleur is moeilijk te onderscheiden van een witte achtergrond."

:::tip Leeg je paginacache
Kleuren worden in de pagina zelf geschreven. Als je een plugin voor paginacache gebruikt of je host pagina's cachet, leeg die cache dan na het wijzigen van de kleur, zoals de sectie zelf je ook herinnert.
:::

:::info Gewijzigd in 6.4.0
Kleuren volgen nu automatisch je site. In eerdere versies gebruikte de front-end altijd een vaste blauwe kleur.
:::

### Voor ontwikkelaars
Met drie filters kan een thema of eigen plugin meedoen. `mhmrentiva_accent_color` ontvangt de hexkleur en de bron-id en geeft de uiteindelijke kleur terug (dit filter heeft het laatste woord, zelfs in de modus Aangepast, en de bronregel toont dan "ontwikkelaarsfilter"). `mhmrentiva_accent_sources` wijzigt de geordende lijst met automatische bronnen en `mhmrentiva_theme_adapters` voegt ondersteuning voor een ander thema toe. Op een betaalpagina waarvan de winkelwagen een huur en andere producten bevat, worden de accenttokens van `--rvs-*` gedeclareerd op `#payment`; een thema leest ze op `#payment` of lager.

---

## 🖼️ Basisinstellingen voor voertuigweergave

Bepaal de visuele hiërarchie op pagina's met voertuigoverzichten:

- **Voertuigen per pagina:** het maximale aantal voertuigen dat op één pagina wordt getoond (bijv. 12).
- **Standaard sorteervolgorde:** het criterium waarop de overzichtspagina bij het eerste laden wordt gesorteerd (oplopend op prijs, aflopend op bouwjaar, enz.).

:::note Verwijderde instellingen (v4.22.1)
De instellingen **Voertuigafbeeldingen weergeven** (`mhmrentiva_vehicle_show_images`), **Kenmerken weergeven** (`mhmrentiva_vehicle_show_features`) en **Beschikbaarheid weergeven** (`mhmrentiva_vehicle_show_availability`) uit eerdere versies zijn in v4.22.1 verwijderd omdat ze in de codebase niet werden gebruikt. Deze weergave-opties worden nu rechtstreeks via shortcode-parameters beheerd (`show_features`, `show_badges`, enz.).
:::

---

## ✍️ Aangepaste labels & tekst

Wijzig binnen enkele seconden elke knop- of formuliertekst in de plugin zodat deze past bij je taal of merkstem. Deze sectie is opgebouwd als accordeon:

- **Algemene knoppen:** knoplabels zoals "Nu huren", "Details bekijken", "Boeking maken".
- **Meldingen:** directe meldingen zoals "Toegevoegd aan favorieten", "Je moet ingelogd zijn", "Verwerken…".
- **Formulierlabels:** veldnamen op het boekingsformulier zoals "Voornaam", "Achternaam", "Telefoon".
- **Betaling & validatie:** belangrijke systeemmeldingen zoals "Berekenen...", "Betaling geslaagd", "Ongeldige datumselectie".

---

![Instellingen > tabblad Front-end & weergave](/img/docs/screens/settings-frontend.webp)

*Instellingen > tabblad Front-end & weergave, labelgroepen en weergave-instellingen*

---

## 🔗 Permalinks & URL-structuur van pagina's

Stel handmatig de paginapaden in die essentieel zijn om de plugin correct te laten werken:

- **URL boekingsformulier:** het volledige adres van de pagina met de shortcode `[rentiva_booking_form]`.
- **Inlog- & registratiepagina:** de aangepaste inlog- en aanmeldpagina's waarnaar klanten worden doorgestuurd.

:::tip Automatische detectie
Als je deze velden leeg laat, doorzoekt het systeem automatisch de database om de pagina's met de betreffende shortcodes te vinden. Heb je echter een aangepaste paginastructuur, dan wordt aanbevolen om hier de volledige URL in te vullen.
:::

---

### Samenvatting van de sectie
- **Pas alle knoppen aan** aan de taal van je doelgroep voor een betere gebruikerservaring.
- **Stem de visuele indeling** van overzichtspagina's af op het ontwerp van je site.
- **Stel pagina-URL's in** zodat de boekingsflow zonder onderbreking werkt.

### Wijzigingslog
| Datum | Versie | Opmerking |
| :--- | :--- | :--- |
| 02.12.2026 | 6.5.1 | Accenttokens op #payment voor een gemengde winkelwagen. |
| 18.11.2026 | 6.4.0 | Sectie Kleuren toegevoegd (automatische sitekleur, aangepaste kleur, meldingen, filters). |
| 23.04.2026 | 4.27.2 | Engelse vertaling toegevoegd. |
| 27.03.2026 | 4.22.1 | Opmerking toegevoegd over het verwijderen van ongebruikte instellingen voor weergave-opties (`show_images`, `show_features`, `show_availability`). |
| 19.03.2026 | 4.21.2 | Documentatie voor Front-end & weergave aangemaakt met alle labelgroepen en URL-configuratie. |
