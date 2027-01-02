---
id: locations
title: "Locatiebeheer"
sidebar_label: "Locatiebeheer"
sidebar_position: 7
slug: /features-usage/locations
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Pro-functie
Deze pagina beschrijft een functie van de **MHM Rentiva Pro**-add-on. Deze maakt geen deel uit van de gratis
Lite-editie op WordPress.org en vereist dat Pro naast Lite is geïnstalleerd, plus een geldige licentie.
Zie [Edities — Lite vs Pro](/docs/) voor de volledige verdeling, of haal Pro op [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

Op het scherm Locaties leg je de plaatsen vast (luchthaven, hotel, stadscentrum enzovoort) van waaruit je voertuigverhuur en transferservice werken, en de transferroutes daartussen. Open het via **MHM Rentiva > Locaties**.

Het scherm heeft twee tabbladen: **Locaties** en **Routes**. Deze pagina behandelt het tabblad Locaties. Het tabblad Routes wordt beschreven in [Transferroutes](./transfer-routes.md).

:::note Upgraden
Het aparte menu-item **Transferroutes** bestaat niet meer. Een oude bladwijzer of link ernaartoe opent het tabblad **Routes** van dit scherm.
:::

---

## 📍 Het tabblad Locaties

Boven de lijst staan drie kaarten: het aantal locaties (met hoeveel er open zijn voor verhuur en hoeveel voor transfers), het aantal routes en de datum van de laatste transferboeking.

Je kunt de lijst doorzoeken op naam en filteren op type, stad en dienst (Verhuur of Transfer). Elke rij toont de stad van de locatie, het type, de diensten waarvoor de locatie open is, het aantal routes dat er begint of eindigt, en de volgorde. Selecteer het aantal routes om het tabblad Routes te openen, gefilterd op die locatie.

---

## ➕ Een locatie toevoegen of bewerken

Gebruik het formulier naast de lijst (op een telefoon klapt het boven de lijst). Het heeft de volgende velden:

- **Naam:** Wat de klant ziet, bijvoorbeeld "Luchthaven Dalaman".
- **Plaats:** Kies de stad uit de lijst. Aanbieders zien alleen de locaties en routes van hun eigen stad.
- **Type:** Luchthaven, Hotel, Haven / Cruise, Trein- / Busstation, Stadscentrum, Ziekenhuis / Kliniek, of een van je eigen types (zie [Transferinstellingen](../02-core-configuration/transfer-settings.md)). Een transfer die begint op een locatie van het type **Luchthaven** krijgt de functies voor [ophalen op de luchthaven](./vip-transfer.md#airport-pickup).
- **Volgorde:** Lagere nummers komen als eerste in lijsten.
- **Waar het wordt getoond:** Vink **Zoekopdrachten autoverhuur** aan als de plaats een ophaal- en inleverpunt voor verhuur kan zijn, en **Zoekopdrachten transfer** als het het vertrek- of aankomstpunt van een transferroute kan zijn. Een locatie waarvoor transfer is uitgeschakeld, kan niet worden gebruikt op een nieuwe route. Een route die de locatie al gebruikt blijft bestaan, wordt gemarkeerd met "Locatie gesloten voor transfers" en wordt niet meer getoond in zoekopdrachten.
- **Informatie voor bezoekers (optioneel)** (sinds Pro 6.10.0): **Straatadres**, **Telefoon**, **Openingstijden** en **Positie op de kaart**. Voor de positie klik je met de rechtermuisknop op de plek op een kaart, kopieer je de twee getallen en plak je ze. Een thema dat dit ondersteunt, toont deze informatie aan bezoekers.

Een nieuwe locatie verschijnt pas in zoekopdrachten voor transfers als je haar aan een route koppelt.

---

![Tabblad Locaties](/img/docs/screens/locations-tab.webp)

*Locaties > tabblad Locaties: kaarten, filters, de locatielijst en het formulier*

---

## 🗑️ Een locatie verwijderen

Een locatie die nog in gebruik is, kan niet worden verwijderd: de knop **Verwijderen** is uitgeschakeld en de server weigert het verzoek ook. Een locatie is in gebruik wanneer een van de volgende ernaar verwijst:

- een route (als vertrek- of aankomstpunt),
- de verhuurlocatie van een voertuig,
- de transferlocaties van een voertuig,
- de locatie van een aanbieder,
- een transferboeking, ook eerdere boekingen,
- de instelling voor de standaard verhuurlocatie.

Als het verwijderen wordt geweigerd, noemt de melding wat de locatie gebruikt. Heb je de plaats niet meer nodig, schakel dan in plaats daarvan **Zoekopdrachten autoverhuur** en **Zoekopdrachten transfer** ervoor uit.

---

## 🚘 Voertuigtoewijzing

Een voertuig is aan een locatie gekoppeld via zijn verhuurlocatie. Wanneer een klant een locatie kiest, worden alleen de voertuigen getoond die die locatie bedienen.

---

## 🗺️ Koppeling met transfers

Locaties zijn de vertrek- en aankomstpunten van VIP-transferroutes. Een route kan pas worden aangemaakt als de plaatsen ervan hier bestaan en open zijn voor transfers.

### Hiërarchie stad → punt

Elke locatie heeft een **stad**. Zo blijven aanbieders binnen hun eigen gebied:
- **Beheerder:** Ziet en bewerkt alle locaties en routes.
- **Aanbieder:** Ziet alleen de locaties in de eigen stad. Het formulier voor het indienen van voertuigen toont alleen locaties en routes van die stad.
- **Zoeken:** Zoeken op route toont de klant alleen actieve voertuigen van de betreffende stad.

---

### Samenvatting van de sectie
- **Leg je punten vast** op het tabblad Locaties en koppel ze daarna met routes op het tabblad Routes.
- **Waar het wordt getoond** bepaalt of een plaats wordt gebruikt voor verhuur, transfers of beide.
- **Een locatie die in gebruik is, kan niet worden verwijderd;** schakel haar in plaats daarvan uit.

### Wijzigingslogboek
| Datum | Versie | Opmerking |
| :--- | :--- | :--- |
| 02.01.2027 | Pro 6.10.0 | Adres, telefoon, openingstijden en positie op de kaart voor bezoekers. |
| 01.12.2026 | Pro 6.7.0 | Locaties en Routes vormen één scherm met twee tabbladen; een locatie die in gebruik is kan niet worden verwijderd; velden die het formulier niet heeft, zijn van deze pagina verwijderd. |
| 23.04.2026 | 4.27.2 | Documentatie gesynchroniseerd met de huidige pluginversie. |
| 26.03.2026 | 4.23.0 | Documentatie voor het veld Stad en de hiërarchie Stad→Punt toegevoegd. |
| 19.03.2026 | 4.21.2 | Gebruikshandleiding voor locatiebeheer aangemaakt. |
