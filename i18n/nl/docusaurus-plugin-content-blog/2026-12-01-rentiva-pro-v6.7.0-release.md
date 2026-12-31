---
slug: rentiva-pro-v6.7.0-release
title: "MHM Rentiva Pro 6.7.0 — Een vernieuwd aanbiederspaneel met berichten, nieuwe schermen voor Rapporten, Export en Locaties, en spreadsheetbestanden die geen formules kunnen uitvoeren"
authors: [maxhandmade]
tags: [release, rentiva, pro, vendor, messages, reports, export, transfer, security]
date: 2026-12-01T12:30
---

6.7.0 vernieuwt de omgeving waarin aanbieders en beheerders werken. Het aanbiederspaneel heeft een nieuwe opzet met een overzicht, advertenties, boekingen, inkomsten, vertrouwensscore, profiel en berichten; klanten en aanbieders schrijven elkaar vanuit Mijn account en het aanbiederspaneel, en beheerders kunnen een aanbieder waarschuwen, schorsen of uitsluiten. Rapporten, Export, Locaties en Uitbetalingsaanvragen zijn nieuwe beheerschermen, en het licentiescherm is opnieuw ontworpen. Elk CSV- en XLS-bestand dat Pro aanmaakt, maakt spreadsheetformules nu onschadelijk, en voor het Export-scherm is de machtiging manage options nodig. Bij een voertuig van een aanbieder wordt het restbedrag online betaald voordat gratis annuleren afloopt, en de commissie van de aanbieder wordt voor elke betaalde bestelling vastgelegd. **Werk eerst MHM Rentiva (Lite) bij naar 6.5.0, daarna Pro:** naast een oudere Lite schakelt Pro 6.7.0 zichzelf uit met een melding. Pro voert bij deze update geen databasestap uit. Gelicentieerde sites zien op het scherm Plugins onder MHM Rentiva Pro een regel "6.7.0 is beschikbaar"; download de ZIP vanuit je wpalemi.com-account en upload deze.

<!--truncate-->

:::caution Klantvragen over het voertuig van een aanbieder gaan nu naar die aanbieder
Na het bijwerken komt een vraag van een klant over het voertuig van een aanbieder bij de aanbieder terecht. Wil je ze zelf blijven ontvangen, stel dan Instellingen > Berichten > Klantvragen in op de site. Zonder de aanbiedersmarktplaats gaat alles nog steeds naar de site.
:::

:::caution Rapportcijfers voor dezelfde periode kunnen afwijken van 6.6.0
Verschillende rapportberekeningen waren onjuist en zijn gecorrigeerd (zie Rapporten hieronder), dus dezelfde periode kan andere cijfers tonen dan voorheen.
:::

:::caution Voor het Export-scherm is de machtiging "manage options" nodig
Een rol die alleen de machtiging "export" heeft, wordt nu geweigerd (403) op het Export-scherm, bij de downloads en bij de REST-routes ervan.
:::

## Beveiliging

- **Elk CSV- en XLS-bestand dat Pro aanmaakt** (exports, rapportbestanden, de uitbetalings-CSV) maakt spreadsheetformules onschadelijk, ook na een scheidingsteken of een regeleinde in landinstellingen met ; als scheidingsteken, zoals Turks en Duits.
- **Voor het Export-scherm, de downloads en de REST-routes ervan is de machtiging "manage options" nodig** (zie het kader hierboven).
- **Het type van de profielfoto van een aanbieder wordt uit het bestand gelezen,** niet uit wat de browser opgeeft, en de stad, locatie en route van een advertentie worden ook op de server beperkt tot de stad van de aanbieder.

## Berichten tussen klanten en aanbieders

- **Klanten (Mijn account) en aanbieders (aanbiederspaneel) hebben berichten:** de lijst en het gesprek naast elkaar, een nieuw bericht, een vraag aan een aanbieder, melden bij de site, en een e-mail bij een nieuw bericht. Onder het boekingsvak op een voertuigpagina staat een regel die zegt wie antwoordt, en "Vraag stellen over dit voertuig" opent het vraagformulier.
- **Limieten:** een klant kan per uur 5 nieuwe gesprekken starten en 30 berichten versturen, elk tot 2.000 tekens. Een tweede vraag over hetzelfde voertuig of dezelfde boeking wordt aan het openstaande gesprek toegevoegd. Vóór een boeking worden telefoonnummers, e-mailadressen en links in berichten verborgen.
- **Het beheerscherm Berichten heeft zes vakken:** Alle, Eigen voertuigen, Algemene vragen, Gesprekken met aanbieders, Gemeld en 24 uur onbeantwoord. Voor gesprekken die 24 uur onbeantwoord zijn, wordt een herinneringsmail verstuurd.
- **Gesprekken worden niet langer opgenomen in het WordPress-exportbestand** (Gereedschap > Exporteren). De gesprekken van een verwijderde klant zijn via een privacyverzoek te vinden aan de hand van diens laatste e-mailadres.

## Een vernieuwd aanbiederspaneel

- **Een nieuwe opzet:** de paginatitel is de naam van de sectie, de naam en beoordeling van de aanbieder staan erboven, het menu is een rij tabs boven de inhoud (zoals Mijn account), "+ Nieuwe advertentie" opent het formulier binnen het paneel, en "Uitloggen" staat ernaast.
- **Overzicht, advertenties en boekingen zijn opnieuw opgebouwd:** saldokaarten, een takenlijst, ophaal- en inlevertijden, een pagina met boekingsdetails en "een probleem melden". Nieuwe schermen tonen de vertrouwensscore, Mijn profiel (foto, openbaar adres, telefoon, stad, over) en een boekingsarchief (Alle, Aankomend, Afgelopen, Geannuleerd).
- **Veilig een nieuwe IBAN voor uitbetalingen:** een aanbieder vraagt vanuit Mijn profiel een andere IBAN aan; er wordt een 6-cijferige code gemaild, de sitebeheerder keurt goed, en tot die tijd gaan uitbetalingen naar de geregistreerde IBAN.
- **De aanbiedersgids, het profiel en de aanmeldpagina's zijn opnieuw opgebouwd** en staan bij blokthema's tussen de header en footer van het thema. Een aanbiedersprofiel toont elk actief voertuig (voertuigen die niemand had beoordeeld, werden weggelaten), en de tab Aanbieder worden in Mijn account is even breed als de andere tabs.
- **Opgelost in het paneel:** het venster voor melding en bezwaar ging nooit open; na een afgewezen opname kon een bezwaar openblijven en toch een boete vastleggen; dezelfde boete kon twee keer worden terugbetaald; een geaccepteerde melding maakte de advertentie permanent vrijgesteld; een aanbieder kon de advertentie, boeking of boete van een andere aanbieder melden, of het oude profieladres van een andere aanbieder overnemen. De boekingstabel snijdt haar knoppen niet meer af, de pagina met boekingsdetails heeft haar opmaak en de bedragnotatie van de winkel, grootboekmutaties tonen leesbare namen, er wordt geen uitbetalingsformulier getoond voor een verzoek dat geweigerd zou worden, de meldingen van het formulier voor een nieuwe advertentie zijn vertaalbaar, een tweede foto verwijdert de eerste niet meer, en een lege motorinhoud wordt niet meer als "0" getoond.

## Uitbetalingen en aanbiedersaccounts

- **Het scherm Uitbetalingsaanvragen.** Verzoeken worden één voor één goedgekeurd met het transactienummer van de bank, dat op het betaalbewijs wordt afgedrukt, of afgewezen met een reden; aanbiedersbeheer heeft "IBAN resetten". De aanbieder ziet de link naar het betaalbewijs en de reden van afwijzing, en een aanbieder kan één openstaande uitbetalingsaanvraag tegelijk hebben.
- **Waarschuw een aanbieder** vanuit een gesprek of de pagina van de aanbieder: de aanbieder krijgt een e-mail en ziet de waarschuwing in het paneel, en waarschuwingen tellen twaalf maanden mee voor een voorstel tot schorsing. Schorsen werkt alleen bij een actieve aanbieder en opheffen alleen bij een geschorste; anders wordt het verzoek geweigerd (409).
- **Een aanbiedersaccount opzeggen en uitsluiten:** advertenties worden offline gehaald, openstaande gesprekken worden gesloten, het resterende saldo gaat in één uitbetalingsaanvraag en de aanbieder krijgt een e-mail. Een tab Uitgesloten toont deze accounts, een uitgesloten aanbieder kan zich niet opnieuw aanmelden, en Gereedschap > Persoonlijke gegevens exporteren bevat de waarschuwingen en de registratie van de uitsluiting.
- **Opgelost:** de instelling "alle uitbetalingen aan aanbieders bevriezen" stopt nu uitbetalingen, een uitbetalingsaanvraag kan worden afgewezen, een openstaand verzoek toont de juiste datum, en een e-mailsjabloon dat nooit werd verstuurd, wordt nu verstuurd.

## Geld bij boekingen van aanbieders

- **Bij een voertuig van een aanbieder wordt het restbedrag altijd online betaald voordat gratis annuleren afloopt;** de Lite-instelling voor de restbetaling geldt voor de eigen voertuigen van de site. Een transfer van een aanbieder die te laat voor een aanbetaling is geboekt, wordt volledig betaald. De boekingspagina in het aanbiederspaneel toont de stand van het restbedrag (te betalen vóór een datum, bankoverschrijving in afwachting, in de wacht, onbetaald, betaald) in plaats van "Te betalen bij ophalen".
- **De commissie van de aanbieder wordt vastgelegd voor elke betaalde bestelling** van een boeking (aanbetaling, restbedrag, prijswijziging) zodra de bestelling In behandeling is, in plaats van pas bij Afgerond; rembours wordt nog steeds bij Afgerond vastgelegd.
- **Bij een betaalde bestelling die haar betaalde status verlaat zonder volledige terugbetaling** wordt de commissie buiten het saldo, de openstaande bedragen en de uitbetalingen van de aanbieder gehouden, en een beheermelding biedt aan om haar vrij te geven of de bestelling in WooCommerce terug te betalen.
- **Een boeking met een gedane of lopende betaling kan niet worden omgewisseld** tussen de eigen voertuigen van de site en voertuigen van aanbieders; aan dezelfde kant behoudt ze haar voorwaarden.
- **Aanbieders krijgen een e-mail** wanneer er een boeking op hun voertuig wordt gemaakt of de status ervan verandert, ook wanneer de wijziging plaatsvindt tijdens het eigen paginabezoek van de aanbieder op sites met `ALTERNATE_WP_CRON`. De e-mail bevat alleen de naam van de klant, het zichtbare boekingsnummer en de winkelvaluta, toont niet meer "Betaalstatus: Onbekend", en een tekst die in de sjablooneditor is opgeslagen, legt het bedrag, de betaalstatus of "Autoverhuur" niet meer vast als vaste tekst.

## Rapporten

- **Het scherm Rapporten is opnieuw opgebouwd:** één periodekeuze voor alle tabs, een vergelijking met de vorige periode, en grafieken met een samenvatting voor schermlezers en een tabelweergave.
- **Gecorrigeerde berekeningen:** de gemiddelde dagomzet werd alleen gedeeld door dagen met omzet; de gemiddelde bezetting negeerde voertuigen die nooit verhuurd waren; de laatste dag van de periode werd niet als verhuurd geteld; het omzettotaal per voertuig stopte bij 20 voertuigen; "nieuwe klant" telde terugkerende klanten mee; een niet-geregistreerde betaalmethode toonde een onvertaald "Unknown".

## Export

- **Het Export-scherm is opnieuw opgebouwd** met de tabs Boekingen, Voertuigen en App-logs, filters, een voorbeeld, een bestandsvak en een geschiedenis. Datums in CSV staan in de tijd van de site in plaats van GMT; boekingsbestanden bevatten nu ook het voertuig, de ophaal- en inlevertijden en de transferlocaties; CSV-kopteksten volgen de taal van de site. De geschiedenis bewaart de laatste 50 exports in plaats van één week. Een gelicentieerde beheerder krijgt een Export-snelkoppeling in de boekingslijst.
- **Opgelost:** JSON-bestanden van voertuigen bevatten geen app-logvelden meer, JSON-exports worden niet meer na 50 rijen afgekapt, het aantal in het voorbeeld komt overeen met het bestand, en een export zonder records downloadt niets en meldt dat.
- **Verouderd:** in JSON-exports blijven de oude datum- en contactsleutels naast de nieuwe sleutels `created` en `customer_*` staan, en worden in 7.0 verwijderd. Het lege rapportcijfer "regionale verdeling" wordt eveneens in 7.0 verwijderd.

## Locaties, routes en VIP-transfers

- **Locaties en Transferroutes zijn één scherm met twee tabs;** het oude menu-item Transferroutes is verdwenen en het adres ervan opent de tab Routes. Een route kan haar terugweg toevoegen, toont een voorbeeld van de prijs per km en geeft haar voertuigen weer.
- **Opgelost:** een locatie of route die nog door advertenties, voertuigen, aanbieders of eerdere boekingen werd gebruikt, kon worden verwijderd, waarna die hun plaatsnaam kwijtraakten; nu is Verwijderen uitgeschakeld en weigert de server het. Een tweede route tussen dezelfde twee plaatsen, en een route die begint waar ze eindigt, worden geweigerd. Een route die met een lege prijs is opgeslagen, wordt niet meer als gratis getoond.
- **De zoekbalk, resultaten, het dialoogvenster voor extra diensten en de populaire routes van VIP-transfers zijn opnieuw opgebouwd,** met een instelling voor kinderzitjes en een regel over de aanbieder. Een extra dienst bij een transfer kan meer dan eens worden gekozen, tot het eigen maximum.
- **Luchthaventransfers hebben een vluchtnummer en een gratis wachttijd.** Een gemelde vluchtvertraging verschuift het ophalen binnen de boeking, informeert de beheerder en de aanbieder, waarschuwt voor overlappingen en verschijnt in een dashboardvak. Als een vertraging doorloopt in de volgende boeking op hetzelfde voertuig, kan een beheerder of de aanbieder die boeking een ander voertuig van dezelfde of een hogere klasse geven, en de klant keurt dit goed of wijst het af via een gemailde link.

## Licentiescherm, vertalingen en de beheeropmaak

- **Het licentiescherm is opnieuw ontworpen,** met de sleutel gemaskeerd weergegeven, tien duidelijke statussen (geen, actief, verloopt binnenkort, respijt, verlopen en meer) en een indeling die op een telefoon past. Een verlopen sleutel wordt niet meer als "Lite-editie actief" getoond, en na de respijtperiode staat er dat de site te lang offline is geweest in plaats van "nog 0 dagen".
- **Duitse, Spaanse, Franse, Italiaanse en Braziliaans-Portugese vertalingen worden met Pro meegeleverd,** naast Turks.
- **De beheerschermen van Pro delen de beheeropmaak van MHM Rentiva:** kaarten van 4 px, ronde statuslabels, één blokafstand en meldingen onder de paginatitel. Op een telefoon scrollen brede tabellen binnen hun vak en lopen bedragen in Rapporten niet meer over. Bij thema's met een smalle inhoudskolom toont het scherm Berichten van het aanbiederspaneel de lijst of het gesprek, in plaats van het gesprek samen te persen tot één woord per regel.
- **Verder:** het advies om IBAN's en identiteitsdocumenten een eigen versleutelingssleutel te geven, kan worden weggeklikt ("Begrepen, niet meer tonen") en blijft beschikbaar in Gereedschap > Sitediagnose. Tekst die iemand schrijft (merk van de advertentie, notities, berichten, meldingen, redenen van afwijzing, betaalbewijzen, de Over-tekst) behoudt "%10" en backslashes; eerder opgeslagen tekst wordt niet hersteld. Na een WordPress-import toont het beheer geen melding meer die verwijst naar een pagina "Transfer Import" die nooit heeft bestaan, en het Duitse licentiescherm zegt niet meer twee keer "noch".

## Voor ontwikkelaars en sitebeheerders

- **Verwijderd:** de REST-routes `/customer/messages*` en `/customer/bookings`. De locaties en routes in het beheer gebruiken nieuwe `admin/places`-REST-routes; de oude formulierhandlers blijven in deze release behouden.
- **Nieuwe filter** `mhmrentiva_pro_unpaid_processing_methods` geeft de betaalmethoden waarvan de commissie op Afgerond wacht (standaard rembours). Grootboekregels kunnen de nieuwe status `held` hebben, die door geen enkel saldo of geen enkele uitbetaling wordt meegeteld.
- **Bij de update:** de exportgeschiedenis verhuist bij de eerste keer lezen van haar cache van één week naar een opgeslagen optie, rapportcaches worden bij de eerste weergave opnieuw opgebouwd, en bij het volgende laden van een pagina wordt een uurlijkse herinneringstaak voor onbeantwoorde gesprekken ingepland.
