---
id: reports
title: "Rapporten"
sidebar_position: 11
slug: /features-usage/reports
---
![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Pro-functie
Deze pagina beschrijft een mogelijkheid van de add-on **MHM Rentiva Pro**. Deze maakt geen deel uit van de gratis
Lite-editie op WordPress.org en vereist dat Pro naast Lite is geïnstalleerd, plus een geldige licentie.
Zie [Edities — Lite vs Pro](/docs/) voor de volledige verdeling, of haal Pro op [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

Rapporten zet je boekingen om in cijfers en grafieken. Open het via **MHM Rentiva > Rapporten**. Het heeft vijf tabbladen (Overzicht, Omzet, Boekingen, Voertuigen, Klanten) en één **Periode**-instelling die voor allemaal geldt.

:::caution Verschil Lite / Pro
Het scherm **Rapporten** hoort bij MHM Rentiva Pro en wordt geopend als je licentie de functie voor geavanceerde rapporten bevat. Lite heeft geen scherm Rapporten; het Lite-dashboard heeft eigen statistiekkaarten, een omzetgrafiek en aankomende activiteiten.
:::

:::info Cijfers kunnen afwijken van 6.6.0
Verschillende cijfers worden nu anders berekend (zie [Hoe elk cijfer wordt berekend](#how-figures-are-computed)). Voor dezelfde periode kunnen het dagelijks gemiddelde, de gemiddelde bezetting, de verhuurde dagen, de voertuigomzet en de nieuwe klanten afwijken van wat 6.6.0 toonde. De nieuwe cijfers zijn de juiste.
:::

---

## De periode

De **Periode**-instelling staat naast de tabbladen. Kies **Afgelopen 7 dagen**, **Afgelopen 30 dagen**, **Afgelopen 90 dagen**, **Dit jaar** of **Aangepaste periode…** (kies **Van** en **Tot** en daarna **Toepassen**). Het scherm opent met de afgelopen 90 dagen.

- Een periode is een reeks kalenderdagen van je site, **waarbij zowel de eerste als de laatste dag meetelt**.
- Het gekozen tabblad en de gekozen periode worden in het paginaadres bewaard, zodat je een weergave als bladwijzer kunt opslaan of de link ervan kunt delen.
- De eerste kaart van de meeste tabbladen toont de verandering ten opzichte van de **vorige periode**: de periode van dezelfde lengte direct ervoor. Als in die eerdere periode niets als omzet telde, meldt de kaart dat er niets te vergelijken valt in plaats van een percentage te tonen.
- Als er in de periode geen boeking is gemaakt, meldt het Overzicht dat, vertelt het wanneer de eerste boeking is gemaakt en biedt het **Terug naar de afgelopen 90 dagen** aan.

## De tabbladen

- **Overzicht:** kaarten voor Omzet, Boekingen (met het aantal afgeronde en geannuleerde), Gemiddelde bezetting en Klanten; maandelijkse omzet, boekingsstatus, de vijf voertuigen met de meeste inkomsten en omzet per betaalmethode. Links leiden naar het volledige rapport van elk onderdeel.
- **Omzet:** kaarten voor Totale omzet, Dagelijks gemiddelde, Per boeking en Geannuleerd. Een omzetgrafiek die je kunt groeperen per **Dag**, **Week** of **Maand**, omzet per betaalmethode (met het aandeel van elke methode) en een tabel met geannuleerde omzet per dag.
- **Boekingen:** kaarten voor Boekingen, Annuleringspercentage, Gemiddelde huurperiode en Wacht op goedkeuring; boekingen per status (elk aantal opent de boekingen met die status), per dag van de week en per uur van de dag.
- **Voertuigen:** kaarten voor Voertuigen, Gemiddelde bezetting, Omzet per voertuig met inkomsten en Topverdiener; een sorteerbare, doorzoekbare voertuigtabel (filter op categorie; boekingen, verhuurde dagen, bezetting, omzet) en een tabel per categorie.
- **Klanten:** kaarten voor Klanten, Opnieuw gehuurd, Gemiddelde besteding en Nieuwe klanten; de grootste besteders, twee groepen op besteding en een samenvatting Nieuw / Opnieuw gehuurd. Het scherm toont alleen klantnamen: e-mailadressen worden niet meer naar de browser gestuurd en de REST-route van Rapporten geeft ze niet terug.

![Rapporten, tabblad Overzicht](/img/docs/screens/reports-overview.webp)

*Rapporten > Overzicht: periode-instelling, samenvattingskaarten en grafieken*

![Rapporten, tabblad Omzet](/img/docs/screens/reports-revenue.webp)

*Rapporten > Omzet: dagelijks gemiddelde, omzet per boeking, geannuleerde omzet en de tabel met betaalmethoden*

### Grafieken en tabellen

Elke grafiek heeft een tekstsamenvatting voor schermlezers, en **Als tabel tonen** eronder opent dezelfde cijfers als tabel.

![Rapporten, tabblad Voertuigen](/img/docs/screens/reports-vehicles-table.webp)

*Rapporten > Voertuigen: de voertuigtabel met boekingen, verhuurde dagen, bezetting en omzet*

---

## Hoe elk cijfer wordt berekend {#how-figures-are-computed}

Korte definities, zoals de plugin ze nu berekent.

**Wat als omzet telt:** de totale prijs van boekingen met de status **Bevestigd** of **Afgerond**. Geannuleerde, terugbetaalde, openstaande en onbetaalde boekingen zijn geen omzet. Omzet wordt geboekt op de dag waarop de **boeking is gemaakt**, niet op de ophaaldag.

| Cijfer | Definitie |
| :--- | :--- |
| **Totale omzet** | De som van de omzetboekingen die in de periode zijn gemaakt. |
| **Dagelijks gemiddelde** | Totale omzet gedeeld door **alle dagen van de periode**, inclusief dagen zonder omzet. (6.6.0 deelde alleen door de dagen met inkomsten.) |
| **Per boeking** | Totale omzet gedeeld door het aantal omzetboekingen. |
| **Geannuleerd** | De prijs van geannuleerde boekingen die in de periode zijn gemaakt. Dit telt niet als omzet. |
| **Betaalmethode** | De methode die op de boeking is vastgelegd. Een boeking die is bevestigd zonder vastgelegde betaalwijze wordt getoond als **Niet vastgelegd**. |
| **Boekingen** | Boekingen die in de periode zijn **gemaakt**, ongeacht hun status. |
| **Annuleringspercentage** | Geannuleerde boekingen gedeeld door alle boekingen die in de periode zijn gemaakt. |
| **Gemiddelde huurperiode** | De gemiddelde duur, in dagen, van ophalen tot inleveren. |
| **Wacht op goedkeuring** | Boekingen die openstaan: ze wachten op jouw bevestiging. |
| **Verhuurde dagen** (per voertuig) | De dagen van de periode waarin een openstaande, bevestigde, lopende of afgeronde boeking het voertuig bezet houdt. Een verblijf wordt afgekapt op de periode en elke begonnen dag telt, dus de **laatste dag van de periode wordt meegeteld**. Geannuleerde en terugbetaalde boekingen houden geen voertuig bezet. |
| **Bezetting** (per voertuig) | Verhuurde dagen gedeeld door de dagen van de periode. |
| **Gemiddelde bezetting** | De gemiddelde bezetting van **alle gepubliceerde voertuigen**, inclusief voertuigen die in de periode nooit zijn verhuurd. (6.6.0 liet die weg.) |
| **Voertuigomzet** | Omzet van de boekingen die in de periode voor dat voertuig zijn gemaakt. Het totaal omvat elk voertuig; het stopt niet meer bij 20. |
| **Omzet per voertuig met inkomsten** | Voertuigomzet gedeeld door het aantal voertuigen dat in de periode iets heeft opgebracht. |
| **Topverdiener** | Het voertuig met de meeste omzet in de periode. |
| **Klanten** | Klanten, geteld op e-mailadres, met een omzetboeking die in de periode is gemaakt. |
| **Opnieuw gehuurd** | Het aandeel van die klanten dat in de periode **meer dan één** omzetboeking heeft gemaakt. |
| **Gemiddelde besteding** | Totale besteding gedeeld door het aantal klanten. Geannuleerde boekingen tellen niet als besteding. |
| **Nieuwe klanten** | Klanten van wie de **allereerste** omzetboeking in de periode valt. (6.6.0 telde ook terugkerende klanten mee.) Eén klant kan zowel nieuw als opnieuw gehuurd zijn. |
| **Groepen op besteding** | **Grote besteders** hebben in de periode 5.000 of meer besteed; **Regulier** heeft van 1.000 tot 5.000 besteed. De bedragen zijn in je valuta en liggen voorlopig vast. |

:::note Tabblad Klanten
De totalen, groepen en aantallen nieuw / opnieuw gehuurd omvatten elke klant van de periode (vóór Pro 6.7.2 alleen de 100 die het meest besteedden). De lijst toont de eerste 50.
:::

:::info Verwijderd
Het cijfer "regionale verdeling" was altijd leeg. Het wordt niet meer getoond en wordt in 7.0 uit de rapportgegevens verwijderd.
:::

---

<div style={{ border: '1px solid #e5e7eb', padding: '20px', borderRadius: '8px', background: '#f9fafb', marginBottom: '20px' }}>
  <strong>AFBEELDING: RAPPORTAGE- EN ANALYSEPANELEN</strong><br/>
  <em>mhm-rentiva-reports-all-tabs</em>
</div>

---

### Samenvatting van deze sectie
- Eén **Periode**-instelling stuurt elk tabblad aan; de eerste kaart van de meeste tabbladen vergelijkt met de vorige periode.
- Omzet betekent bevestigde en afgeronde boekingen, geboekt op de dag waarop ze zijn gemaakt.
- Grafieken hebben een samenvatting voor schermlezers en een tabelvorm.

## Voor ontwikkelaars

Het scherm is een React-pagina. De gegevens komen van `GET /wp-json/mhm-rentiva/v1/reports` (parameters `tab`, `start_date`, `end_date`; `manage_options` verplicht). Het `kpis`-blok van elk tabblad bevat de waarde van elke kaart en hetzelfde cijfer voor de `previous`-periode (`null` als er niets te vergelijken valt). De route geeft geen e-mailadressen van klanten terug.

---

### Wijzigingslog
| Datum | Versie | Opmerking |
| :--- | :--- | :--- |
| 15.12.2026 | Pro 6.8.1 | Aantallen vóór een zelfstandig naamwoord (dagen, boekingen, voertuigen) en de melding over de minimale duur gebruiken enkelvouds- en meervoudsvormen in elke meegeleverde taal. |
| 03.12.2026 | Pro 6.7.2 | Cijfers op het tabblad Klanten omvatten elke klant van de periode. |
| 01.12.2026 | Pro 6.7.0 | Rapporten opnieuw opgebouwd: één periode-instelling, vergelijking met de vorige periode, grafieken met een tabelvorm. De definitie van elk cijfer gedocumenteerd; het dagelijks gemiddelde, de gemiddelde bezetting, de laatste dag, het totaal van de voertuigomzet en de nieuwe klanten gecorrigeerd. |
| 09.11.2026 | 6.3.1 | Correctie: de Lite / Pro-opmerking zegt nu wat klopt: het scherm Rapporten is een Pro-module; de omzetgrafiek en aankomende activiteiten van het dashboard zitten in Lite. |
| 12.05.2026 | 4.49.0 | Mobiele fix voor verticale stapeling van het datumfilter (breekpunt 782px). |
| 11.05.2026 | 4.48.0 | Mobiele lay-out met 2 kolommen voor het statistiekenraster. |
| 06.05.2026 | 4.37.x | Volledige migratie naar React SPA met Chart.js. 9 verouderde PHP/JS-bestanden verwijderd. ReportsRestController + 5 tabbladcomponenten. |
| 23.04.2026 | 4.27.2 | Documentatie gesynchroniseerd met de huidige pluginrelease. |
| 27.03.2026 | 4.23.0 | Lite/Pro-afscherming (omzetgrafiek + aankomende activiteiten), 2x2-rasterontwerp van de statistiekenwidget, tijdzonecorrecties (`wp_date`), annuleringsdataset en correctie van het cachesleutelprefix gedocumenteerd. |
| 19.03.2026 | 4.21.2 | Rapportenpagina bijgewerkt volgens de echte interface met 5 tabbladen en alle grafiekdetails. |
| 26.02.2026 | 4.21.0 | Eerste versie aangemaakt. |