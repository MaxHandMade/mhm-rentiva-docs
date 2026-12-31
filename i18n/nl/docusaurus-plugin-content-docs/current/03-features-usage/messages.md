---
id: messages
title: "Berichtensysteem"
sidebar_position: 12
slug: /features-usage/messages
---
![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Pro-functie
Deze pagina beschrijft een functie van de add-on **MHM Rentiva Pro**. Deze maakt geen deel uit van de gratis
Lite-editie op WordPress.org en vereist dat Pro naast Lite is geïnstalleerd, plus een geldige licentie.
Zie [Edities — Lite vs Pro](/docs/) voor de volledige verdeling, of koop Pro op [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

Berichten zijn de gesprekken tussen je klanten, je aanbieders en jou. Een klant schrijft vanuit **Mijn account > Berichten**, een aanbieder vanuit het tabblad **Berichten** van het aanbiederspaneel, en jij leest en beantwoordt alles onder **MHM Rentiva > Berichten**. Een getal bij het menu-item laat zien hoeveel gesprekken ongelezen zijn.

:::note Berichten via het contactformulier
Berichten die bezoekers via het [contactformulier](./shortcodes/contact.md) van de website sturen, staan in een andere lijst: **MHM Rentiva > Contactberichten**. Daar wordt de gekozen boeking bij het bericht getoond, komt het typefilter overeen met de typen op het formulier, en vind je de spambeveiliging van het formulier en het filter **Spam**. Deze pagina gaat over de gesprekken van ingelogde klanten en aanbieders.
:::

---

## Wie krijgt de vraag van een klant {#who-gets-a-customers-question}

Een klant kiest nooit zelf naar wie hij schrijft. De site beslist:

- Een vraag over **het voertuig van een aanbieder** of **het profiel van een aanbieder** gaat naar die aanbieder. Jij ziet het gesprek nog steeds en kunt erin schrijven.
- Een vraag over **een eigen voertuig van de site** en een **algemene vraag** komen bij jou terecht.
- Een vraag over een **boeking** gaat naar de aanbieder van het geboekte voertuig, of naar jou als het voertuig van de site zelf is.

Je kunt in plaats daarvan elke vraag naar jezelf laten sturen: open **MHM Rentiva > Berichten**, kies **Berichtinstellingen** en kies op het tabblad **Vragen van klanten** de optie **Naar het sitebeheer**. Zie [Berichtinstellingen](../02-core-configuration/message-settings.md#customer-questions). Zonder de aanbiedersmarktplaats komen alle vragen bij jou terecht.

Als een site die al berichten gebruikte wordt bijgewerkt, meldt een melding je eenmalig dat vragen van klanten nu naar de aanbieder gaan; **Configureren** opent de instelling en **Negeren** sluit de melding.

---

## Het scherm Berichten

Bovenaan tonen drie cijfers **Wacht op antwoord**, **Ongelezen** en **Totaal aantal gesprekken**. Daaronder wordt de lijst op twee manieren verfijnd.

**Vakken** (zichtbaar zolang de aanbiedersmarktplaats aanstaat) sorteren gesprekken op met wie ze gevoerd worden:

| Vak | Wat erin staat |
| :--- | :--- |
| **Alles** | Elk gesprek. |
| **Eigen voertuigen** | Vragen over je eigen voertuigen en boekingen. |
| **Algemene vragen** | Vragen die niet over een voertuig gaan. |
| **Gesprekken met aanbieders** | Gesprekken tussen een klant en een aanbieder. |
| **Gemeld** | Gesprekken die een klant of aanbieder bij jou heeft gemeld. |
| **24 uur onbeantwoord** | Gesprekken met aanbieders die al 24 uur door niemand zijn beantwoord. |

Een regel boven de lijst vertelt je waar vragen van klanten nu naartoe gaan, met een link **Wijzigen** naar de instelling.

**Statustabbladen** (**Alles**, **In afwachting**, **Beantwoord**, **Gesloten**) verfijnen de lijst verder, en het zoekvak en de filters voor categorie en prioriteit werken bovenop beide. De kolommen zijn **Onderwerp**, **Klant**, een kolom die afhangt van het vak (naar wie het ging, het voertuig, de boeking, de categorie of de aanbieder), **Status**, **Prioriteit** en **Laatste activiteit**. Vink meerdere rijen aan om met **Bulkacties** hun status in één keer te wijzigen of ze naar de prullenbak te verplaatsen.

Op een scherm van 782 px breed of smaller wordt elke rij een kaart.

---

## Een gesprek lezen en beantwoorden

Open een gesprek om de hele thread, de gegevens van de klant en de bijbehorende boeking te zien. Onderaan schrijf je je antwoord; **Antwoorden en sluiten** beantwoordt en sluit in één stap. In de zijkolom kun je de **Status**, de **Prioriteit** en de **Categorie** wijzigen; wijzigingen worden direct opgeslagen. Een gesloten gesprek kun je weer openen met **Gesprek heropenen**.

Wat je in een gesprek met een aanbieder schrijft, is voor beide partijen zichtbaar.

### Over een gesprek met een aanbieder

Een gesprek tussen een klant en een aanbieder heeft een vak **Over dit gesprek** waarin de klant, de aanbieder, het voertuig en de boeking worden genoemd.

- **Contactgegevens worden verborgen.** Zolang een klant geen bevestigde, lopende of afgeronde boeking bij die aanbieder heeft, worden telefoonnummers, e-mailadressen en links voor de andere partij uit hun berichten gehaald. Jij ziet altijd het origineel: **Verborgen tonen** markeert wat eruit is gehaald, en het onderwerp wordt getoond zoals het is geschreven.
- **Meldingen.** Beide partijen kunnen een gesprek bij jou melden. Het vak toont wat elke partij heeft gemeld; met **Melding sluiten** geef je aan dat je ernaar hebt gekeken. Het gesprek zelf blijft zoals het is.

### Een aanbieder waarschuwen

Als een aanbieder in een gesprek de regels overtreedt, kies je in hetzelfde vak **Aanbieder waarschuwen**. Een dialoogvenster vraagt om een **Reden** (de klant buiten de site om leiden, contactgegevens delen, grof of respectloos taalgebruik, misleidende informatie of iets anders) en een **Notitie aan de aanbieder** van maximaal 500 tekens, en vertelt je hoeveel waarschuwingen de aanbieder al heeft en bij welk aantal schorsing van de aanbieder wordt voorgesteld. Je kunt in dezelfde stap de melding van de klant sluiten. Alleen de aanbieder ziet de waarschuwing, in het aanbiederspaneel en per e-mail; de klant niet. De knop is uitgeschakeld voor een aanbieder die niet actief is.

Waarschuwingen, de vertrouwensscore en het schorsen van een aanbieder worden behandeld in [Aanbiedersbeheer](../05-vendor/vendor-management.md).

---

## De herinnering na 24 uur

Als het bericht van een klant aan een aanbieder 24 uur onbeantwoord is gebleven, stuurt de site over dat gesprek één e-mail naar de aanbieder (als die nog kan worden aangeschreven) en één naar jou. Het wachten eindigt bij elk antwoord, ook dat van jou, of wanneer het gesprek wordt gesloten. Dezelfde gesprekken vullen het vak **24 uur onbeantwoord**.

---

## Gesprekken over een boeking en de bewaartermijn die je instelt {#retention}

Sinds MHM Rentiva Pro 6.8.0 (vereist MHM Rentiva 6.6.0 of nieuwer). Als je een bewaartermijn voor boekingsdocumenten instelt (zie [Boekingsinstellingen](../02-core-configuration/booking-settings.md) en [Huurdocumenten](./rental-documents.md)), behoudt een boeking die gedurende die termijn wordt bewaard ook haar gesprekken. Een gesprek geldt als gekoppeld aan de boeking wanneer het eerste bericht of een van de antwoorden over die boeking gaat.

- **Wissen van persoonsgegevens.** Het gesprek wordt niet verwijderd. Het resultaat van het wissen meldt: "N berichtthreads worden bewaard tot de bewaartermijn van hun boeking afloopt." Dit is geen fout, dus er hoeft over een kwartier niets opnieuw te worden uitgevoerd. Als de termijn afloopt, of een beheerder de vergrendeling van de boeking opheft, verwijdert een nieuw verzoek tot wissen het gesprek.
- **Als de boeking niet kan worden gecontroleerd** (bijvoorbeeld omdat de boeking op dat moment niet kon worden gelezen), wordt het gesprek evenmin verwijderd, en noemt het resultaat de reden "de bijbehorende boeking kon niet worden gecontroleerd". Voer het wissen later opnieuw uit.
- **Automatisch legen van de prullenbak door WordPress.** Een gesprek (of een van de antwoorden daarop) in de prullenbak blijft daar zolang de boeking wordt bewaard, in plaats van na 30 dagen te worden verwijderd. Het wordt verwijderd wanneer de termijn afloopt of de vergrendeling wordt opgeheven.
- **Permanent verwijderen.** Een gesprek handmatig verwijderen met **Permanent verwijderen** is een bewuste handeling en wordt niet geblokkeerd.
- **Met een oudere MHM Rentiva** (vóór 6.6.0) is er geen bewaarvergrendeling, dus worden gesprekken net als voorheen verwijderd.

---

## Wat klanten en aanbieders zien

- **Klanten:** **Mijn account > Berichten** toont de gesprekkenlijst en het geopende gesprek naast elkaar (één tegelijk op een telefoon), een knop **Nieuw bericht** en de filters **Alles**, **Aanbieders** en **Sitebeheer**. Binnen een gesprek kan een klant antwoorden, **Melden bij het sitebeheer** en het gesprek sluiten. Zie [Accountberichten](./shortcodes/messages.md).
- **Aanbieders:** het aanbiederspaneel heeft een tabblad **Berichten** met de filters **Wacht op antwoord**, **Alles** en **Sitebeheer**, en een knop **Schrijf naar het sitebeheer**. Na minstens drie antwoorden toont het hoe snel de aanbieder gewoonlijk antwoordt.
- **Vraag stellen over dit voertuig:** onder het boekingsvak van een voertuigpagina vermeldt een regel wie antwoordt (de naam, beoordeling en gebruikelijke antwoordtijd van de aanbieder, of "Het sitebeheer antwoordt") en **Vraag stellen over dit voertuig** opent het vraagformulier in Mijn account. Een bezoeker die niet is ingelogd, wordt gevraagd in te loggen en keert daarna terug naar het formulier. Als de klant al een open gesprek over dat voertuig heeft, wordt dat geopend in plaats van een nieuw formulier.

### Limieten

| Regel | Waarde |
| :--- | :--- |
| Nieuwe gesprekken per klant | 5 per uur |
| Berichten per klant (inclusief antwoorden) | 30 per uur |
| Lengte van een bericht | 2.000 tekens |
| Lengte van een melding | 500 tekens |

Een tweede vraag over hetzelfde voertuig of dezelfde boeking wordt aan het open gesprek toegevoegd. De antwoorden van een aanbieder tellen niet mee voor de limiet.

---

## E-mails

- Een nieuw bericht in een gesprek wordt per e-mail naar de andere partij gestuurd, de aanbieder of de klant. Er wordt één e-mail verstuurd totdat die partij het gesprek leest of er een dag verstrijkt. De e-mail bevat de tekst maar geen adres, en een antwoord schrijf je op de site, niet door op de e-mail te reageren.
- Een melding gaat elke keer naar jou.
- De herinnering na 24 uur gaat naar de aanbieder en naar jou.

Je kunt de tekst van deze e-mails bewerken onder **MHM Rentiva > Instellingen > Meldingstemplates**; zie [Meldingstemplates](../02-core-configuration/notification-templates.md).

---

### Samenvatting van de sectie
- Klanten en aanbieders schrijven vanuit Mijn account en het aanbiederspaneel; jij leest alles onder **MHM Rentiva > Berichten**.
- Kies waar vragen van klanten naartoe gaan in **Berichtinstellingen > Vragen van klanten**.
- Contactgegevens blijven verborgen totdat een boeking is bevestigd; je kunt een aanbieder vanuit het gesprek waarschuwen.
- Een klant kan per uur 5 nieuwe gesprekken openen en 30 berichten sturen.
- Een gesprek over een boeking die gedurende de door jou ingestelde bewaartermijn wordt bewaard, wordt samen met die boeking bewaard, ook bij het wissen van persoonsgegevens en in de prullenbak (Pro 6.8.0).

### Wijzigingslog
| Datum | Versie | Opmerking |
| :--- | :--- | :--- |
| 14.12.2026 | Pro 6.8.0 | Gesprekken over een boeking die gedurende de door jou ingestelde bewaartermijn wordt bewaard, blijven bewaard bij het wissen van persoonsgegevens en bij het automatisch legen van de prullenbak. |
| 01.12.2026 | Pro 6.7.0 | Berichtenschermen voor klanten en aanbieders, zes beheervakken, routering van vragen, meldingen, waarschuwingen, limieten en herinnering na 24 uur. |
| 11.05.2026 | 4.48.0 | Gestapelde mobiele weergave voor de berichtentabel (≤782px). |
| 11.05.2026 | 4.40.0 | Volledige migratie van het scherm Berichten naar een React-SPA. |
| 23.04.2026 | 4.27.2 | Documentatie gesynchroniseerd met de huidige pluginversie. |
| 19.03.2026 | 4.21.2 | Berichtdocumentatie bijgewerkt met de antwoordflow en de koppeling aan boekingen, gecontroleerd aan de hand van de echte interface. |
| 26.02.2026 | 4.21.0 | Eerste versie aangemaakt. |
