---
id: dashboard
title: "Dashboard"
sidebar_label: "Dashboard"
sidebar_position: 2
slug: /features-usage/dashboard
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-usage_guide-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

Het Dashboard toont je bedrijf in één oogopslag: boekingscijfers, wat nog openstaat, de komende zeven dagen en snelkoppelingen. Je opent het via **MHM Rentiva > Dashboard**. De paginatitel is "Dashboard" met de ondertitel "MHM Rentiva · Overzicht".

![MHM Rentiva Dashboard](/img/docs/screens/dashboard.webp)

Beheermeldingen verschijnen onder de paginatitel, net als op elk MHM Rentiva-scherm. De eigen update-, onderhouds- en PHP-versiemeldingen van WordPress worden hier ook getoond (vóór 6.6.0 waren ze verborgen). Wanneer over een online betaling van het restbedrag een beslissing nodig is (een onbetaalde schuld na het ophalen, een reservering die is verlopen, een betaling die na een annulering binnenkwam enzovoort), telt een melding hier de boekingen en linkt ernaar; zie [Betaling van het restbedrag](../02-core-configuration/payments.md#remaining-payment). Op een telefoon scrollen brede tabellen zoals **Recente boekingen** binnen hun eigen vak in plaats van de pagina breder te maken.

---

## 📊 Overzichtskaarten

Bovenaan staan vier kaarten. Ze tonen cijfers over de hele periode, met het cijfer van deze maand en de verandering ten opzichte van vorige maand:

- **Totaal aantal boekingen:** alle boekingen behalve geannuleerde en terugbetaalde, met het aantal van deze maand.
- **Boekingswaarde:** de prijs van bevestigde, lopende en voltooide boekingen. Dit is het geboekte bedrag, niet het geïnde geld; wat nog openstaat, staat in het vak **Betalingen**.
- **Actieve voertuigen:** voertuigen die momenteel actief zijn, van je totale aantal.
- **Deze maand in verhuur:** het aantal verschillende klanten dat deze maand een boeking heeft gemaakt (geannuleerde en terugbetaalde boekingen worden niet meegeteld).

:::info Gewijzigd in 6.4.0
Geannuleerde en terugbetaalde boekingen worden niet langer meegeteld in **Totaal aantal boekingen**, het aantal van deze maand of **Deze maand in verhuur**; ze verschijnen in het vak **Boekingsstatussen**. De kaart "Totale omzet" heet nu **Boekingswaarde**, en de niet-werkende keuzelijst "Afgelopen 30 dagen" rechtsboven is verwijderd.
:::

---

## 📈 Grafieken en lijsten

- **Waarde nieuwe boekingen (laatste 7 dagen):** een staafdiagram van het geboekte bedrag per dag over de afgelopen zeven dagen, met het totaal onder **Deze week**. Dagen worden geteld op de datum waarop de boeking is aangemaakt, niet op de huurdatum. De getallen op de as van de grafiek volgen de beheertaal.
- **Recente boekingen:** de nieuwste boekingen, laatst aangemaakte eerst, met de kolommen Voertuig, Klant, Datum, Bedrag en Status, en paginering met **← Vorige / Volgende →**.
- **Aankomende activiteiten:** verhuringen (voertuig, kenteken, ophaal- → inleverdatum, klant en status) en transfers (Pro) die in de komende 7 dagen beginnen ("Geen aankomende activiteiten in de komende 7 dagen." als die er niet zijn).
- **Boekingsstatussen:** het aantal boekingen per status, inclusief geannuleerde en terugbetaalde.
- **Betalingen:** twee cijfers.
  - **Betaling in afwachting:** wat boekingen nog verschuldigd zijn, geteld zoals de kolom **Betaling** van de boekingslijst het toont: het resterende saldo na een aanbetaling, boekingen die helemaal niet zijn betaald (inclusief offline boekingen) en boekingen die op betaling wachten. Geannuleerde, terugbetaalde en volledig betaalde boekingen zijn niets verschuldigd.
  - **Aanbetaling (vastgehouden):** aanbetalingen van bevestigde en lopende boekingen die als aanbetaling zijn geïnd.

---

## ⚡ Snelle acties

Snelkoppelingen naar **Nieuwe boeking toevoegen**, **Alle boekingen**, **Nieuw voertuig toevoegen**, **Alle voertuigen**, **Instellingen**, **Klanten** en **Extra diensten** (sinds 6.6.0 opent die laatste het scherm voor extra diensten). MHM Rentiva Pro voegt snelkoppelingen naar zijn eigen schermen toe (Rapporten, Aanbieders, Berichten, Exporteren); elke snelkoppeling verschijnt alleen als je licentie die functie bevat.

---

## Lite en Pro

Elk vak op het dashboard werkt in Lite. Geen enkel vak is voorbehouden aan Pro.

---

### Samenvatting van deze sectie
- De kaarten en vakken tellen wat er is **geboekt**; **Betaling in afwachting** toont wat nog openstaat.
- Geannuleerde en terugbetaalde boekingen worden buiten de totalen gelaten en getoond onder **Boekingsstatussen**.
- Het dashboard is het eerste scherm dat je ziet na het installeren van de plugin.

### Wijzigingslog
| Datum | Versie | Opmerking |
| :--- | :--- | :--- |
| 14.12.2026 | 6.6.0 | WordPress-update-, onderhouds- en PHP-meldingen worden op pluginschermen getoond; de snelkoppeling Extra diensten opent het scherm voor extra diensten. |
| 02.12.2026 | 6.5.1 | De getallenas van de grafiek volgt de beheertaal. |
| 01.12.2026 | 6.5.0 | Meldingen onder de titel, meldingen over betaling van het restbedrag, telefoonweergave. |
| 18.11.2026 | 6.4.0 | Dashboard herschreven voor het huidige scherm: kaart Boekingswaarde, geannuleerde boekingen worden niet langer meegeteld, Betaling in afwachting omvat saldi na aanbetaling en onbetaalde offline boekingen, laatst aangemaakte boekingen eerst, keuzelijst "Afgelopen 30 dagen" verwijderd. |
| 09.11.2026 | 6.3.1 | Correctie: de omzetgrafiek en Aankomende activiteiten zijn niet alleen voor Pro; elke dashboardwidget werkt in Lite. De snelkoppelingen voor snelle acties van Pro worden vermeld. |
| 10.05.2026 | 4.36.0 | Volledige migratie naar React SPA. Verouderde PHP-widgets verwijderd. |
| 19.03.2026 | 4.6.3 | Dashboardhandleiding bijgewerkt met echte interfacecijfers. |
