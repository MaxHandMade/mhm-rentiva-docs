---
id: transfer-routes
title: "Transferroutes en routebeheer"
sidebar_label: "Transferroutes"
sidebar_position: 8
slug: /features-usage/transfer-routes
---

![Versie](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Bijgewerkt](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Pro-functie
Deze pagina beschrijft een functie van de add-on **MHM Rentiva Pro**. Deze maakt geen deel uit van de gratis
Lite-editie op WordPress.org en vereist dat Pro naast Lite is geïnstalleerd, plus een geldige licentie.
Zie [Edities — Lite vs Pro](/docs/) voor de volledige verdeling, of haal Pro op [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

Routes zijn de verbindingen tussen twee plaatsen, met de prijs om die afstand af te leggen. Je beheert ze op het tabblad **Routes** van het scherm Locaties: **MHM Rentiva > Locaties**, daarna **Routes**.

Er is geen apart menu-item Transferroutes meer. Een oude bladwijzer ernaartoe opent het tabblad Routes. De plaatsen die een route verbindt, worden op het andere tabblad vastgelegd, zie [Locatiebeheer](./locations.md).

---

## Het tabblad Routes

Boven de lijst staan drie kaarten: het aantal routes (en hoeveel daarvan in de etalage staan), hoeveel routes voertuigen hebben (en hoeveel voertuigen) en hoeveel routes per kilometer geprijsd zijn (en hoeveel een vaste prijs hebben).

Je kunt in de lijst zoeken en deze filteren op locatie of etalage. Een locatiefilter dat je op het tabblad Locaties kiest, wordt getoond als "Locatie: …" met een link om het te verwijderen. Elke rij toont de route, de afstand en tijd, de prijs, het maximum voor aanbieders en het aantal voertuigen. Selecteer het aantal voertuigen om de voertuigen te tonen die de route aanbieden.

Een route waarvan de vertrek- of aankomstlocatie later gesloten is voor transfers, blijft in de lijst staan, gemarkeerd als "Locatie gesloten voor transfers", en verschijnt niet in zoekresultaten.

---

## Een route toevoegen of bewerken

Gebruik het formulier naast de lijst. Een route heeft deze velden:

- **Vertrek** en **Aankomst:** Alleen locaties die open zijn voor transfers worden getoond.
- **Afstand (km)** en **Duur (min):** Beide moeten groter zijn dan nul.
- **Prijsbepaling:** **Vaste prijs** of **Per kilometer**.
- **Prijs:** De vaste prijs, of de prijs per km.
- **Minimum aanbieder** (vaste prijs) of **Minimumprijs** (per kilometer): De laagste prijs die een aanbieder mag vragen. Laat dit leeg voor geen minimum. Bij een route per kilometer is dit ook het minste wat een klant betaalt.
- **Maximum aanbieder:** De hoogste prijs die een aanbieder op deze route mag vragen. Laat dit leeg voor geen maximum. Het mag niet lager zijn dan de prijs of het minimum.
- **Etalage:** Toont de route als eerste in de sectie [populaire routes](./shortcodes/popular-routes.md).
- **Ook de terugweg toevoegen** (alleen nieuwe routes): Maakt ook de route van aankomst naar vertrek aan, met dezelfde afstand, duur en prijzen. Niet beschikbaar wanneer er al een terugroute bestaat. Als de terugweg niet kan worden toegevoegd, wordt geen van beide routes opgeslagen.

Bij een route per kilometer toont het formulier een voorbeeld, zoals "12 km × 1.50 = 18.00. De klant ziet 18.00.", en laat het je weten wanneer in plaats daarvan de minimumprijs geldt.

Een route moet een prijs hebben. Een lege prijs wordt geweigerd, zodat een route niet langer per ongeluk gratis kan worden. Een prijs van 0 die je zelf invoert, blijft behouden.

### Regels die het formulier afdwingt

- Vertrek en aankomst moeten verschillende plaatsen zijn.
- Een tweede route tussen dezelfde twee plaatsen in dezelfde richting wordt geweigerd. De terugweg is een aparte route.
- Het maximum voor aanbieders mag niet lager zijn dan de prijs of de minimumprijs.

---

![Tabblad Routes](/img/docs/screens/routes-tab.webp)

*Tabblad Routes: het routeformulier met prijs per kilometer, met het voorbeeld en "Ook de terugweg toevoegen"*

![Tabblad Routes met een geopende voertuiglijst](/img/docs/screens/routes-vehicle-list.webp)

*Tabblad Routes: de voertuiglijst van een route, geopend vanuit de kolom Voertuig*

---

## Een route verwijderen

Een route die voertuigen nog aanbieden of waarvoor ze een prijs hebben, kan niet worden verwijderd. **Verwijderen** is uitgeschakeld en de server weigert het verzoek. Verwijder de route eerst uit de transferroutes van het voertuig; het aantal voertuigen op de rij toont de voertuigen.

---

## Prijzen van aanbieders

In een opzet met meerdere aanbieders stelt elke aanbieder een eigen prijs in voor de routes die hij bedient, binnen het bereik dat jij hebt vastgelegd:

- Jij stelt de prijs, het **Minimum aanbieder** en het **Maximum aanbieder** in wanneer je de route aanmaakt.
- De aanbieder voert in het formulier voor het indienen van voertuigen een prijs binnen dat bereik in.
- De transferzoekfunctie gebruikt de prijs van de aanbieder. Als de aanbieder geen prijs heeft ingesteld, wordt de routeprijs gebruikt.

---

## Transfers zoeken

Wanneer een klant zoekt, worden de routes gevonden die overeenkomen met het gekozen vertrek en de gekozen aankomst, en worden de voertuigen die aan die routes zijn toegewezen gefilterd op passagiers- en bagagecapaciteit. Prijzen van verschillende aanbieders voor dezelfde route kunnen worden vergeleken. Het zoeken zelf wordt beschreven in [VIP-transfer](./vip-transfer.md).

---

### Samenvatting van deze sectie
- Leg **routes** vast tussen plaatsen die open zijn voor transfers.
- Kies een **vaste prijs** of een **prijs per kilometer**, en een bereik voor aanbieders.
- Gebruik **Ook de terugweg toevoegen** om beide richtingen in één keer aan te maken.
- Een route die een voertuig aanbiedt, kan niet worden verwijderd.

### Wijzigingslogboek
| Datum | Versie | Opmerking |
| :--- | :--- | :--- |
| 01.12.2026 | Pro 6.7.0 | Routes verplaatst naar het tabblad Routes van het scherm Locaties; terugweg, voorbeeld per kilometer en voertuiglijst toegevoegd; een route die in gebruik is kan niet worden verwijderd; routes met dezelfde plaats en dubbele routes worden geweigerd; een lege prijs wordt geweigerd. |
| 23.04.2026 | 4.27.2 | Documentatie gesynchroniseerd met de huidige pluginversie. |
| 26.03.2026 | 4.23.0 | Prijsmodel voor aanbieders, max_price, op routes gebaseerde zoekmachine en City-to-Point-hiërarchie toegevoegd. |
| 19.03.2026 | 4.21.2 | Gebruikershandleiding voor Transferroutes (routebeheer) aangemaakt. |
