---
id: payout-requests
title: "Uitbetalingsaanvragen"
sidebar_label: "Uitbetalingsaanvragen"
sidebar_position: 1
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Pro-functie
Deze pagina beschrijft een functie van de **MHM Rentiva Pro**-add-on. Deze maakt geen deel uit van de gratis
Lite-editie op WordPress.org en vereist dat Pro naast Lite is geïnstalleerd, plus een geldige licentie.
Zie [Edities — Lite vs Pro](/docs/) voor de volledige verdeling, of haal Pro op [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

Als de marktplaats voor aanbieders actief is, beheer je het uitbetalen van wat aanbieders hebben verdiend in het scherm **MHM Rentiva > Uitbetalingsaanvragen**.

:::info MHM Rentiva verplaatst geen geld
Je verstuurt de betaling vanaf je eigen bank, naar het IBAN dat op de aanvraag staat. Een aanvraag goedkeuren in MHM Rentiva legt alleen vast dat je hebt betaald: de aanbieder ontvangt het betaalbewijs per e-mail en het bedrag wordt van zijn saldo afgeschreven.
:::

---

## 📅 Verloop van een uitbetalingsaanvraag

1. **Aanvraag:** de aanbieder vraagt een uitbetaling aan in het aanbiederspaneel (**Inkomsten & uitbetalingen > Een uitbetaling aanvragen**). Het bedrag moet het minimale uitbetalingsbedrag halen en er moet een IBAN van de aanbieder bekend zijn. Een aanbieder kan één openstaande aanvraag tegelijk hebben. Ook een beheerder kan er een openen: als een aanbieder wordt opgezegd en uitgesloten, gaat het volledige resterende saldo in één aanvraag, zonder minimum (deze wordt gemarkeerd als **Afsluitende aanvraag**).
2. **Controle:** je ziet de wachtende aanvragen in het scherm.
3. **Betaling:** je verstuurt het bedrag vanaf je bank.
4. **Goedkeuring:** je keurt de aanvraag goed en voert het transactienummer van de bank in. Het betaalbewijs wordt uitgegeven en de aanvraag krijgt de status **Betaald**.

### Het scherm
- **Kaarten:** **Wachtende aanvragen**, **Totaal wachtend**, **Betaald deze maand** en **Langst wachtend**.
- **Tabbladen:** **In afwachting**, **Betaald**, **Afgewezen**, **Mislukt** en **Alles**, met een zoekfunctie voor aanbieders en **Downloaden als CSV**.
- **Tabel:** aanvraag, aanbieder, bedrag, beschikbaar saldo, IBAN, datum, status en de knoppen **Goedkeuren** en **Afwijzen**. Bij een aanvraag zonder IBAN staat *Geen IBAN* met een link naar de pagina van de aanbieder, waar je de bankgegevens kunt opvragen.
- **Goedkeuren:** het venster toont de aanbieder, het bedrag en het IBAN (het bekijken van het IBAN wordt vastgelegd). Je vinkt *Ik heb het bedrag vanaf mijn eigen bank naar dit IBAN gestuurd* aan en kunt de **Bankreferentie** toevoegen, die op het betaalbewijs wordt afgedrukt. Met **Goedkeuren en betaalbewijs versturen** rond je het af. Selecteer meerdere rijen en gebruik **Geselecteerde goedkeuren** om ze samen goed te keuren.
- **Afwijzen:** een **Reden van afwijzing** is verplicht. Het bedrag blijft in het saldo van de aanbieder; de aanbieder ontvangt de reden per e-mail en ziet deze in het paneel.
- **Bevroren uitbetalingen:** zolang **Instellingen > Marktplaats voor aanbieders > Uitbetalingen aan aanbieders > Alle uitbetalingen aan aanbieders bevriezen** aan staat, kan niets worden goedgekeurd en meldt het scherm dit. **Minimaal uitbetalingsbedrag** staat in dezelfde sectie.

## 🏧 Parameters voor de berekening van inkomsten

Het systeem houdt rekening met de volgende posten:
- **Totale huurprijs:** het netto huurbedrag voor het voertuig.
- **Platformcommissie:** het deel dat de beheerder inhoudt.
- **Extra inkomsten:** aanvullende inkomsten uit diensten zoals verzekering, kinderzitje, enz.

<div style={{ border: '1px solid #e5e7eb', padding: '20px', borderRadius: '8px', background: '#f9fafb', marginBottom: '20px' }}>
  <strong>📸 Afbeelding volgt binnenkort: lijst met uitbetalingsaanvragen</strong><br/>
  <em>Het scherm voor uitbetalingsbeheer van MHM Rentiva verschijnt hier.</em>
</div>

---

## 📄 Uitbetalingsoverzichten (v4.61.0)

Als je een uitbetaling goedkeurt, genereert het systeem automatisch een **betalingsoverzicht** (_hakediş makbuzu_) voor de periode waarop die uitbetaling betrekking heeft. Het overzicht is **doorlopend genummerd** (bijv. `MKB-2026-0001`) en wordt op het moment van goedkeuring vastgelegd als **onveranderlijk record** — het wordt daarna nooit herschreven, zodat het altijd de bedragen weergeeft zoals ze waren toen de aanbieder werd betaald.

Het overzicht vermeldt elke boeking in het grootboek binnen de periode — inkomsten en eventuele boetes — met de periodetotalen en het betaalde bedrag. De aanbieder ontvangt automatisch een **e-mail** met een link om het overzicht vanuit zijn paneel te bekijken en af te drukken.

### Waar je het vindt

- **Beheerder:** het overzichtsnummer en een link **Bekijken** verschijnen in het scherm **Uitbetalingsaanvragen**, naast de goedgekeurde uitbetaling.
- **Aanbieder:** het overzicht verschijnt bij de uitbetalingsaanvragen van de aanbieder (**Kwitantie**), en de e-mail linkt er rechtstreeks naartoe (geopend binnen de eigen sessie van de aanbieder in het paneel).

### Uitsplitsing van de commissie

Elke inkomstenregel op het overzicht toont de volledige verdeling, zodat de aanbieder precies ziet hoe zijn nettobedrag is berekend:

| Kolom | Betekenis |
| :--- | :--- |
| **Bruto** | Het totale boekingsbedrag vóór commissie. |
| **Commissie** | Het tarief van het platform en het ingehouden bedrag (bijv. `%20 · 400.00`). |
| **Netto** | Wat de aanbieder daadwerkelijk heeft verdiend (Bruto − Commissie). |

Een regel **"Totaal ingehouden commissie"** voor de periode telt de commissie over alle inkomsten in het overzicht op. Boete- en terugbetalingsregels tonen "—" bij Bruto/Commissie (hierover wordt geen commissie berekend). Overzichten die **vóór v4.61.0** zijn uitgegeven, zijn niet met deze details vastgelegd en tonen alleen het nettobedrag.

**Terugbetalingen in periode.** Terugbetalingen aan klanten staan op een aparte regel, **Terugbetalingen in periode**, en worden niet als boetes geteld. Een eerder overzicht toont elke terugbetaling één keer. De totalen blijven ongewijzigd.

### Huisstijl van het overzicht

Het overzicht draagt de identiteit van je bedrijf. Onder **Instellingen → Marktplaats voor aanbieders → Uitbetalingsoverzicht** kun je het volgende instellen:

- Bedrijfsnaam, adres, belastingkantoor en btw-nummer, telefoon en e-mail
- Een bedrijfs**logo**
- Een aangepaste **voettekst** (bijv. een juridische disclaimer)

De huisstijl wordt toegepast **wanneer het overzicht wordt bekeken**, dus wijzigingen in deze instellingen zijn direct zichtbaar op elk overzicht — ook op overzichten die al zijn uitgegeven.

---

## 🛠️ Technische infrastructuur

Alle inkomstenlogs worden atomair opgeslagen in de tabel `mhmrentiva_ledger`. Een terugbetaling wordt vastgelegd als debitering bij de aanbieder wiens creditering erdoor wordt teruggedraaid. Overzichten worden opgeslagen als onveranderlijke momentopname bij het goedgekeurde uitbetalingsrecord en op aanvraag weergegeven.

---

### Samenvatting van de sectie
- **Uitbetaling** is het systeem dat de inkomsten van aanbieders beheert.
- **Saldobeheer** wordt na elke boeking automatisch bijgewerkt.
- **Aanvragen** worden afgerond met goedkeuring van de beheerder.

### Wijzigingslog
| Datum | Versie | Opmerking |
| :--- | :--- | :--- |
| 02.12.2026 | Pro 6.7.1 | Terugbetalingen aan klanten staan als aparte regel Terugbetalingen in periode op het uitbetalingsoverzicht. |
| 01.12.2026 | Pro 6.7.0 | Scherm Uitbetalingsaanvragen gedocumenteerd: je verstuurt de betaling zelf, keurt goed met de bankreferentie of wijst af met een reden, bulkgoedkeuring, CSV, afsluitende aanvragen, één openstaande aanvraag per aanbieder. |
| 29.06.2026 | 4.61.0 | Uitbetalingsoverzichten (genummerd, afdrukbaar), uitsplitsing van de commissie en huisstijl van het overzicht gedocumenteerd. |
| 23.04.2026 | 4.27.2 | Engelse vertaling toegevoegd. |
| 18.03.2026 | 4.21.2 | Nieuw document aangemaakt. |
