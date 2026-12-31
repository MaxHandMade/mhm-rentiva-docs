---
slug: rentiva-pro-v6.2.0-release
title: "MHM Rentiva Pro 6.2.0 — Een eigen paneel voor aanbieders, één grootboekvaluta en terugbetalingen die de commissie exact terugdraaien"
authors: [maxhandmade]
tags: [release, rentiva, pro, vendor, payouts, money, security]
date: 2026-09-17T06:30
---

Aanbieders krijgen een eigen paneel, en het geld daarachter komt op één basis te staan: één valuta in het grootboek, en terugbetalingen die precies de commissie terugnemen die werd bijgeschreven. **Werk eerst MHM Rentiva bij naar 6.1.5, daarna Pro.** Als Pro een oudere MHM Rentiva aantreft, schakelt het zichzelf uit met een melding en maakt het niets aan.

<!--truncate-->

## Een paneel waar aanbieders mee kunnen werken

Pro maakt automatisch een pagina **Aanbiederspaneel** aan, op het adres `satici-panel`, met vijf onderdelen: Paneel, Mijn advertenties, Boekingen, Inkomsten & uitbetalingen en Beoordelingen. Het oude aanbiedersgedeelte onder Mijn account stuurt nu permanent daarheen door.

- Vanuit **Mijn advertenties** kan een aanbieder een advertentie pauzeren, hervatten, intrekken, verlengen en opnieuw plaatsen. Alleen de acties die de huidige status van de advertentie toestaat worden getoond; een advertentie die nooit is goedgekeurd toont er geen, en een advertentie die op haar advertentiekosten wacht toont *Betaling voltooien*. Een afgewezen advertentie toont de afwijzingsnotitie, en een ingetrokken advertentie behoudt haar boekingsgeschiedenis.
- Vanuit **Inkomsten & uitbetalingen** vraagt een aanbieder een uitbetaling aan. Zolang een aanvraag in behandeling is, toont het paneel die aanvraag in plaats van het formulier.
- Een beheerder kan het paneel openen om te zien wat aanbieders zien. Een geschorste aanbieder ziet waarom de toegang is stopgezet, en een aanvrager van wie de aanvraag nog in behandeling is ziet de status ervan in plaats van teruggestuurd te worden naar het aanvraagformulier.

## Eén valuta in het grootboek

Het aanbiedersgrootboek registreert nu elk bedrag in **de basisvaluta van de winkel**, met de eigen decimale precisie van de winkel — ook wanneer een bezoeker via Currency Switcher in een andere valuta heeft betaald. Commissie uit zo'n bestelling wordt omgerekend met **de wisselkoers die bij die bestelling is vastgelegd**. Daarom heeft deze versie MHM Rentiva 6.1.5 nodig: 6.1.5 zorgt ervoor dat de database-opschoning van MHM Rentiva precies die vastgelegde koers niet meer verwijdert.

Saldi en totalen tellen alleen bedragen in de basisvaluta mee. Een saldo dat een aanbieder nog in een andere valuta heeft, wordt apart vermeld op de kaart Beschikbaar saldo in plaats van ongemerkt te worden opgeteld. De geldkolommen van het grootboek worden met een eenmalige database-update verbreed naar vier decimalen; de audithash van elke bestaande grootboekregel blijft ongewijzigd.

## Terugbetalingen nemen precies terug wat werd bijgeschreven

Een terugbetaling draait de commissie nu **cumulatief** terug, gekoppeld aan de commissie waar ze bij hoort. Elke reeks gedeeltelijke terugbetalingen — ook een die vóór de commissie zelf is geregistreerd — neemt precies terug wat werd bijgeschreven, in de valuta van die commissie. Terugbetalingen voor dezelfde bestelling worden één voor één afgehandeld, zodat twee die tegelijk binnenkomen niet meer allebei de volledige commissie kunnen terugdraaien.

## "Totaal uitbetaald" toonde 0 na een echte uitbetaling

Uitbetalingen die vanuit het scherm Uitbetalingen werden goedgekeurd, werden geregistreerd onder een type dat de totalen niet herkenden, en als *gereserveerd* in plaats van betaald — een status waar niets ze ooit uit haalde. Het "Totaal uitbetaald" van de aanbieder stond op 0 en de inkomsten telden de uitbetaling als negatief. Uitbetalingen worden nu als betaald geregistreerd, en uitbetalingen die vóór deze versie op die manier zijn goedgekeurd, worden gecorrigeerd bij het volgende laden van een beheerpagina.

## Lees dit voordat je bijwerkt

- **Beveiliging.** Met ingeschakelde advertentiekosten plaatste een verzoek om te verlengen of opnieuw te plaatsen de advertentie in de winkelwagen van de aanvragende aanbieder **voordat werd gecontroleerd of de advertentie van hen was** — een actieve aanbieder kon de advertentie van een andere aanbieder verlengen of opnieuw plaatsen. Het eigendom wordt nu eerst gecontroleerd.
- Met ingeschakelde advertentiekosten werden bij een betaalde verlenging of herplaatsing ook de kosten **geïnd voordat** werd nagegaan of de advertentie verlengd of opnieuw geplaatst kon worden: een verlenging na de respijtperiode werd betaald en bleef verlopen, en een herplaatsing sloeg de wachtperiode over. De regels worden nu vóór het afrekenen gecontroleerd en opnieuw wanneer de betaling is voltooid.
- Op een site waar MHM Rentiva vóór Pro was geactiveerd — de enige volgorde die Pro toestaat — werden de eigen tabellen van Pro (aanbiedersgrootboek, uitbetalingsaudit, sleutelregister, commissiebeleid, aanbiedersrapporten en de transfertabellen) nooit aangemaakt, waardoor **commissie niet werd geregistreerd en nergens werd gemeld waarom**. Pro maakt nu elke ontbrekende tabel aan bij het volgende laden van een beheerpagina en blijft het opnieuw proberen tot ze allemaal bestaan.
- De integriteitscontrole van het grootboek schreef haar oordeel binnen haar eigen alleen-lezen-transactie, waardoor een gevonden afwijking nooit werd opgeslagen. Die wordt nu wel opgeslagen.

## Ook in deze release

Grootboekdatums worden in de tijdzone van je site getoond in plaats van in UTC. Het aanbiederspaneel faalt niet meer wanneer WooCommerce buiten het pluginscherm is uitgeschakeld, en twee bezoeken die bij het eerste laden tegelijk binnenkomen kunnen niet langer twee Aanbiederspaneel-pagina's aanmaken. Op Aanbiedersbeheer en Aanbiedersrapporten staan beheermeldingen al op hun plaats wanneer het scherm voor het eerst verschijnt. Het aanbiederspaneel en de meldingen over advertentiekosten zijn vertaald naar het Turks.

---

**Waar je het krijgt.** Pro 6.2.0 is op GitHub gepubliceerd als `v6.2.0` en wordt aangeboden via de MHM Rentiva Pro-download op wpalemi.com. Werk eerst [MHM Rentiva bij naar 6.1.5](/blog/rentiva-v6.1.5-release). De volledige changelog wordt in beide talen met de plugin meegeleverd.
