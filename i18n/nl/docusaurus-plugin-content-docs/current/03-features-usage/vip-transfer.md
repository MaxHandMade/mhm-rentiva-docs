---
id: vip-transfer
title: "VIP-transfermodule"
sidebar_label: "VIP-transfer"
sidebar_position: 10
slug: /features-usage/vip-transfer
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Pro-functie
Deze pagina beschrijft een functie van de add-on **MHM Rentiva Pro**. Deze maakt geen deel uit van de gratis
Lite-editie op WordPress.org en vereist dat Pro naast Lite is geïnstalleerd, plus een geldige licentie.
Zie [Edities — Lite vs Pro](/docs/) voor de volledige verdeling, of haal Pro op [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

De VIP-transfermodule is ontworpen om vervoer met chauffeur (luchthaventransfers, reizen tussen steden, enz.) los van de standaard voertuigverhuur te beheren. Deze module is gebaseerd op routegebonden prijzen en capaciteitscontrole.

---

## Plaatsen en routes

Gebruik **MHM Rentiva > Locaties** om de punten te definiëren die je bedient en de prijzen daartussen. Het scherm heeft twee tabbladen:

1. **Locaties:** De plaatsen waar transfers beginnen of eindigen (luchthaven, hotel, stadscentrum, enz.), zie [Locatiebeheer](./locations.md).
2. **Routes:** De verbinding tussen twee plaatsen met een vaste prijs of een prijs per kilometer, een prijsbereik voor aanbieders en de mogelijkheid om de terugweg in één stap toe te voegen, zie [Transferroutes](./transfer-routes.md).

Een locatie die in gebruik is, en een route die een voertuig aanbiedt, kan niet worden verwijderd.

---

## Capaciteit en voertuigcompatibiliteit

De belangrijkste factor bij transferboekingen is het aantal passagiers en de hoeveelheid bagage.
- **Aantal passagiers:** Er wordt gefilterd op basis van het aantal zitplaatsen dat in de voertuigregistratie is vermeld.
- **Bagagecapaciteit:** Het aantal bagagestukken dat in het boekingsformulier is opgegeven, wordt vergeleken met het bagagevolume van het voertuig.

:::warning Belangrijk
Als een voertuig een "VIP-minibus" is met een capaciteit van 8 personen, verschijnt het niet in de resultaten wanneer een groep van 10 personen zoekt.
:::

---

## Zoeken op route

- Voertuigen worden gefilterd op routes die overeenkomen met het geselecteerde ophaal- en afzetpunt.
- Als er een aanbiedersprijs bestaat, wordt die gebruikt; anders geldt de routeprijs.
- De passagiers- en bagagecapaciteit wordt automatisch gecontroleerd.

---

## Wat de klant ziet

1. **Zoeken:** De [zoekbalk](./shortcodes/transfer-search.md) heeft **Van** en **Afzetpunt** (met een knop om ze om te wisselen), **Datum**, **Tijd** en één knop **Passagiers en bagage** die tellers opent voor volwassenen, kinderen, grote tassen en kleine tassen.
2. **Resultaten:** De [resultatenpagina](./shortcodes/transfer-results.md) toont de route en de zoekopdracht, met **Zoekopdracht wijzigen**, een filter op voertuigtype, sorteren op prijs of capaciteit en een lijst- of rasterweergave. Elk voertuig heeft een eigen kaart met de totaalprijs en, bij meerdere passagiers, de prijs per persoon. Een voertuig van een aanbieder heeft een label **Dealer** met de naam van de aanbieder (een link naar het profiel van de aanbieder) en de beoordeling.
3. **Extra diensten en vlucht:** **Selecteren** opent het dialoogvenster **Maak je reis compleet**. Bij ophalen op een luchthaven wordt eerst naar het vluchtnummer gevraagd; daaronder worden de extra diensten voor transfers vermeld met hun prijzen en een lopend totaal. **Doorgaan zonder extra diensten** slaat de optionele over; verplichte extra diensten worden toch toegevoegd.
4. **Betaling:** Het voertuig en de extra diensten gaan naar de WooCommerce-winkelwagen. De aanbetaling wordt getoond in de winkelwagen en bij het afrekenen.
5. **Bevestiging:** Er verschijnt een boeking van het type "Transfer" in het beheerpaneel.

De kaarten met [populaire routes](./shortcodes/popular-routes.md) op je startpagina leiden naar deze zoekopdracht met de route al gekozen.

### Extra diensten voor transfers

Een extra dienst voor transfers is een normale extra dienst waarvan het type **Alleen transfer** of **Beide** is.

- **Maximaal aantal:** Wanneer het **Maximaal aantal** van een extra dienst groter is dan 1, toont het dialoogvenster een aantalkiezer en wordt de prijs daarmee vermenigvuldigd. In de winkelwagen en op de bestelregel staat bijvoorbeeld "Kinderzitje × 2".
- **Kinderzitje:** Vink op het bewerkscherm van de extra dienst **Kinderzitje: bij een transfer met kinderen standaard aangevinkt** aan. Wanneer de zoekopdracht kinderen bevat, is die extra dienst al aangevinkt, met één zitje per kind tot het maximale aantal, ook als hij verplicht is. De klant kan het vinkje weghalen. De **Opmerking voor de klant** eronder wordt bij de extra dienst getoond; als je deze leeg laat, wordt een opmerking over de wettelijke regel getoond (kinderen onder 150 cm en 36 kg hebben een kinderzitje nodig, en kinderen boven 135 cm mogen achterin de veiligheidsgordel gebruiken).

---

## ✈️ Ophalen op luchthaven {#airport-pickup}

Wanneer een transfer begint op een locatie van het type **Luchthaven**, kan de boeking een vluchtnummer en een gratis wachttijd bevatten, en verschuift een gemelde vluchtvertraging het ophalen.

### Instellingen

Onder **MHM Rentiva > Instellingen > Transferinstellingen** bevat de sectie **Ophalen op luchthaven**:

- **Gratis wachttijd (minuten):** Hoe lang de chauffeur kosteloos wacht na de landingstijd. 0 betekent geen gratis wachttijd. Het maximum dat je kunt instellen is 240.
- **Wachtkosten na de gratis tijd:** Een bedrag per 15 minuten, in de valuta van de site. Dit wordt alleen ter informatie getoond en aan de chauffeur betaald; de site int het niet. Laat het leeg om de regel met de kosten te verbergen.
- **Vraag naar het vluchtnummer:** Toont een optioneel veld voor het vluchtnummer.

Wijzigingen gelden alleen voor nieuwe boekingen. Een boeking behoudt de wachtvoorwaarden die de klant te zien kreeg.

### Wat de klant ziet

In het dialoogvenster **Maak je reis compleet** toont ophalen op een luchthaven **Je vlucht** met het optionele veld **Vluchtnummer** (luchtvaartmaatschappijcode en nummer, bijvoorbeeld TK 1984). Daaronder leest de klant dat een vertraagde vlucht het ophalen kosteloos verschuift, hoeveel gratis minuten inbegrepen zijn en wat verder wachten kost. Het vluchtnummer wordt bij de boeking opgeslagen. Als je **Vraag naar het vluchtnummer** uitschakelt, wordt er geen gevraagd of bewaard.

De wachttijd wordt in de agenda van het voertuig vastgehouden, maar de klant ziet de eindtijd van de boeking zonder die wachttijd.

### Een vertraging melden

Een beheerder meldt een vertraging via het vak **Vertraging melden** op het boekingsscherm. Het vak verschijnt bij ophaalritten op een luchthaven die in behandeling of bevestigd zijn, totdat de geplande ophaaltijd plus de gratis wachttijd is verstreken. De aanbieder van het voertuig kan hetzelfde doen met **Vertraging melden** op de pagina van de boeking in het aanbiederspaneel; een aanbieder van wie het account niet actief is, kan dat niet.

1. Vul de **Nieuwe verwachte landing** in (datum en tijd). De datum begint op de geplande dag; wijzig deze voor een landing na middernacht. Deze kan niet eerder zijn dan gepland.
2. Voeg eventueel een opmerking toe.
3. Het vak toont vooraf de nieuwe ophaaltijd en of deze **overlapt** met de volgende boeking van het voertuig, inclusief de buffer.
4. **Vertraging opslaan.** De boeking wordt opgeslagen, ook als deze overlapt. **Vertraging verwijderen** zet de boeking terug.

Het ophalen en inleveren verschuiven samen binnen de boeking. Er gaat geen e-mail naar de klant; **Mijn account** toont de geplande en de nieuwe ophaaltijd. Als je de datums van de boeking handmatig bewerkt of er een ander voertuig aan geeft, wordt het vertragingsrecord verwijderd.

### Overlappingen met de volgende boeking

Wanneer een vertraging doorloopt in de volgende boeking op hetzelfde voertuig:

- krijgen de beheerder en de aanbieder een e-mail ("Een vluchtvertraging loopt door in boeking #…"),
- toont de boekingslijst een vak en het menu-item **Boekingen** een aantal,
- vermeldt het vak **Transferactiviteiten** op het WordPress-dashboard de overlappingen en de ophaalritten op luchthavens van de komende 24 uur.

Een nieuwe overlapping wordt ook gemeld wanneer een wijziging van de buffer die veroorzaakt.

:::tip Gebruik een systeemcron
Overlappingscontroles en de herinneringen hieronder draaien op WP-Cron, dat alleen draait wanneer de site bezoekers krijgt. Stel op een rustige site een echte systeemcron in (bijvoorbeeld `wp cron event run --due-now` elke minuut).
:::

### De volgende boeking een ander voertuig geven

Een overlapping kan worden opgelost door de volgende boeking naar een ander voertuig te verplaatsen. Open de overlappende boeking (vanuit het boekingsscherm, de lijst of het dashboardvak) en kies **Een voertuig toewijzen**. De beheerder, of de actieve aanbieder die eigenaar van het voertuig is, kan dit doen voor een boeking in behandeling of een bevestigde boeking die nog niet is begonnen.

- Het dialoogvenster toont de voertuigen die passen, gemarkeerd als **Zelfde klasse** of **Hogere klasse**. Voertuigen die niet passen, staan onder **Niet vermeld** met de reden. Een voertuig past wanneer het tot dezelfde vloot behoort (dezelfde aanbieder, of die van de site zelf), in dezelfde stad staat, dezelfde transmissie en minstens evenveel zitplaatsen heeft, van dezelfde of een hogere klasse is (geen voertuig met een lagere dagprijs) en vrij is voor de datums van de boeking, inclusief buffer.
- De betaling van de klant en de inkomsten van de aanbieder veranderen niet.
- De klant krijgt een e-mail met **Ik ga akkoord** en **Ik ga niet akkoord**. De knoppen openen een goedkeuringspagina (inloggen niet nodig) waar de klant antwoord geeft; hetzelfde antwoord kan ook in Mijn account worden gegeven. De link werkt tot de ophaaltijd.
- De boeking blijft **Bevestigd**, met een badge ernaast: **Voertuigwissel wacht op goedkeuring**, **Goedgekeurd door klant**, **Niet goedgekeurd door klant** of **Geen antwoord, nieuw voertuig blijft**.
- Als de klant weigert, blijft de overlapping open: wijs een ander voertuig toe, of annuleer handmatig met een volledige terugbetaling. Er wordt niets automatisch geannuleerd of terugbetaald. Als de klant niet vóór de ophaaltijd antwoordt, blijft het nieuwe voertuig staan.
- Twee uur vóór het ophalen krijgt het team een e-mail "Bel de klant" wanneer de klant heeft geweigerd of de e-mail niet kon worden verzonden.
- Als de klant geen e-mailadres heeft, bevestig dan dat je telefonisch met de klant hebt gesproken en vink dat vakje aan; de boeking wordt gemarkeerd als "Telefonisch bevestigd (verklaard)".

De drie e-mails (klant, aanbieder en beheerder, en de belherinnering) kunnen worden bewerkt op het scherm met e-mailsjablonen.

Als de add-on die een goedkeuringslink afhandelt niet actief is (Pro uitgeschakeld of de licentie verlopen), opent de link een eenvoudige pagina "Deze link is niet meer geldig.".

---

<div style={{ border: '1px solid #e5e7eb', padding: '20px', borderRadius: '8px', background: '#f9fafb', marginBottom: '20px' }}>
  <strong>AFBEELDING VOLGT BINNENKORT: Transferzoekformulier</strong><br/>
  <em>Frontendweergave van de transferzoekmachine.</em>
</div>

---

### Samenvatting van de sectie
- **Transfer** is een module gericht op routes en capaciteit.
- **Prijzen** kunnen vast of op afstand gebaseerd zijn.
- **Capaciteitslimieten** (passagiers/bagage) worden automatisch door het systeem afgedwongen.
- **Ophalen op luchthaven** ondersteunt een vluchtnummer, een gratis wachttijd en een gemelde vluchtvertraging; een overlapping kan worden opgelost door de volgende boeking een ander voertuig toe te wijzen.

### Wijzigingslogboek
| Datum | Versie | Opmerking |
| :--- | :--- | :--- |
| 01.12.2026 | Pro 6.7.0 | Zoekfunctie, resultaten en dialoogvenster voor extra diensten opnieuw ontworpen; aantal voor extra diensten en kinderzitje-instelling; ophalen op luchthaven met vluchtnummer, wachttijd, vertragingsmeldingen, overlappingswaarschuwingen en voertuigwissel; Locaties en Routes op één scherm. |
| 23.04.2026 | 4.27.2 | Documentatie gesynchroniseerd met de huidige pluginrelease. |
| 26.03.2026 | 4.23.0 | Zoekmachine op route, aanbiedersprijzen, max_price en hiërarchie stad-naar-punt toegevoegd. |
| 18.03.2026 | 4.21.2 | Inhoud bijgewerkt naar het hybride model. |
| 26.02.2026 | 4.21.0 | Eerste versie aangemaakt. |
