---
id: license-management
title: "Licentiebeheer"
sidebar_label: "Licentiebeheer"
sidebar_position: 8
slug: /core-configuration/license
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

MHM Rentiva (Lite) is gratis en heeft geen licentiesleutel nodig. **MHM Rentiva Pro** is een aparte add-on-plugin, en de functies daarvan (VIP-transfer, berichten, uitgebreide rapporten, de aanbiedersmarktplaats en meer) vereisen een geldige licentiesleutel. Als Pro is geïnstalleerd, beheer je je sleutel via het menu **MHM Rentiva > Licentie**.

---

## 💻 Lokale en staging-omgevingen

**Een geldige licentiesleutel is in elke omgeving vereist**, ook op lokale en staging-sites.

Eerdere versies ontgrendelden Pro automatisch op hosts die eindigden op `.dev`, `.local`, `.test`, `.staging` of `.localhost` ("Developer Mode"). Dat is verwijderd in **5.0.0**: `.dev` is een echt, openbaar registreerbaar domein, waardoor een productiesite per ongeluk betaalde functies ontgrendeld kon krijgen. Een functie wordt nu alleen vrijgegeven door een ondertekend licentietoken dat geverifieerd wordt — er is geen constante, optie of filter die een functie zonder zo'n token opent.

Om aan een lokale of staging-kopie te werken, activeer je je licentie daar net zoals op elke andere site. Als je de sleutel tegelijk op meer dan één site nodig hebt, deactiveer je hem eerst op de site waarmee je klaar bent (zie hieronder).

---

## 🔁 De sitecontrole tijdens activering

Wanneer je een sleutel activeert, controleert de licentieserver bij je site of het verzoek echt van die site kwam. De site antwoordt alleen met zijn site-hash. De constante `MHM_RENTIVA_LICENSE_PING_SECRET` wordt niet meer gelezen, dus je kunt hem uit `wp-config.php` verwijderen; laat je hem staan, dan doet hij niets.

---

## 🟢 Licentiestatus en activering

**MHM Rentiva > Licentie** is één scherm dat altijd de status van je licentie toont, van de eerste activering tot een verlopen sleutel. Het toont nooit de volledige sleutel: de sleutel wordt gemaskeerd weergegeven en wordt na activering niet meer volledig getoond.

Het scherm toont een van deze statussen:

1. **Activeer je licentie** (nog geen sleutel): plak de sleutel uit je aankoopmail in **Licentiesleutel** en klik op **Licentie activeren**. De sleutel wordt op deze site opgeslagen.
2. **Licentie actief:** het label toont **Updates aan**, en de kaart vermeldt wat er voor deze site is ingeschakeld, de gemaskeerde **Sleutel**, de **Laatste controle** en, onder **Abonnement**, een knop **Abonnement beheren**.
3. **Licentie verloopt binnenkort:** wordt getoond wanneer er 30 dagen of minder over zijn. Het noemt de einddatum en het aantal resterende dagen (het label wordt rood bij 7 dagen of minder) en biedt **Abonnement beheren** en een uitleg over hoe verlengen werkt. Pro blijft aan tot het einde.
4. **Offline respijtperiode:** de licentieserver is niet bereikbaar, maar de laatste controle was minder dan zeven dagen geleden. Pro-functies blijven aan voor de resterende dagen, en er verandert niets als de verbinding op tijd terugkomt.
5. **Licentieserver 7 dagen niet bereikt:** na de respijtperiode meldt de kaart dat de server 7 dagen niet is bereikt, dus de Pro-functies worden gepauzeerd terwijl de verhuur gewoon blijft werken. Controleer de verbinding van de site en klik op **Nu controleren**. De activering blijft behouden; de functies komen terug bij de volgende geslaagde controle.
6. **Kon niet verifiëren:** de sleutel is opgeslagen maar kan op deze site niet worden geverifieerd. Pro-functies en updates staan voorlopig uit. De kaart noemt de stappen: klik op **Nu controleren**; als je het siteadres hebt gewijzigd of de site hebt gekopieerd, deactiveer dan de licentie op deze site en activeer hem opnieuw; blijft het gebeuren, kies dan **Contact opnemen met ondersteuning**.
7. **Licentie verlopen** of **Licentie niet actief:** de einddatum is verstreken (of de sleutel is geweigerd). **Licentie verlengen** en een veld **Nieuwe licentiesleutel** worden aangeboden. De verhuur blijft werken; alleen de Pro-functies, updates en ondersteuning stoppen. Commissies van aanbieders worden nog steeds vastgelegd zolang Pro actief is, zodat de inkomsten van een aanbieder compleet zijn wanneer je verlengt; uitbetalingen wachten op de licentie (zie [Aanbiedersbeheer](/docs/vendor/vendor-management#commission-and-the-remainder)).

Als twee statussen van toepassing kunnen zijn, kiest het scherm de eerste die past in deze volgorde: offline respijt, offline na de respijtperiode, kon niet worden geverifieerd, verlopen, niet actief, loopt binnenkort af, actief. **Nu controleren** vraagt de licentieserver direct opnieuw.

**Licentie naar een andere site verplaatsen:** een licentie werkt op één site. **Deactiveren op deze site** (nadat je bevestigt met **Ja, deactiveren**) geeft hem vrij, zodat je de sleutel op een andere site kunt activeren. Anders kan de nieuwe site antwoorden dat de licentie te veel activeringen heeft. De bevestiging opent onder de tekst van de kaart.

---
## 💎 Wat Lite bevat en wat Pro toevoegt

Lite heeft **geen limieten voor voertuigen, boekingen, klanten of extra diensten, geen functietimers en geen vergrendelde schermen**. Pro verhoogt geen enkele limiet in Lite; het voegt zijn eigen modules toe. Elke Pro-module wordt alleen geopend als je licentie die bevat.

| Onderdeel | Inbegrepen in Lite | Toegevoegd met Pro |
| :--- | :--- | :--- |
| **Voertuigen, boekingen, klanten, extra diensten** | Zoveel als je nodig hebt, geen limieten | Niets extra (er is geen limiet om op te heffen) |
| **Voertuiggalerij** | Tot het aantal afbeeldingen dat in de instellingen is ingesteld (standaard 50 per voertuig) | Niets extra |
| **Dashboard** | Statistiekkaarten, omzetgrafiek, recente boekingen, aankomende handelingen, status- en betalingsoverzichten | Niets extra |
| **Rapporten** | Alleen dashboardstatistieken | Het scherm **Rapporten**: omzet-, boekings- en klantrapporten |
| **Exporteren** | Klantenlijst als CSV | **Uitgebreide export**: boekingen, voertuigen en logs als CSV of JSON, met filters |
| **E-mail** | 14 bewerkbare sjablonen (boeking, status, annulering, herinnering, terugbetaling, welkom, offline betaalbewijs, restbetaling) | Extra sjablonen voor de eigen modules van Pro (aanbieders, advertenties, uitbetalingen, berichten) |
| **Berichten** | Contactformulier en het scherm Contactberichten | **Berichten**: gesprekken tussen klant en beheerder, ook in Mijn account van de klant |
| **Aanbiedersmarktplaats en uitbetalingen** | — | Aanmeldingen van aanbieders, aanbiederspaneel, commissies, uitbetalingen en aanbiedersrapporten |
| **VIP-transfer** | — | Locaties, routes, transfers zoeken en boeken (opent met elke actieve Pro-licentie) |
| **Privacy / AVG** | Export en verwijdering van persoonsgegevens in de privacytools van WordPress (boekingen, contactberichten, e-maillog, accountgegevens, applicatielog) en de tekst voor de privacybeleidhandleiding | De toestemmingskaart en gegevensverzoeken in Mijn account, export en verwijdering van berichten, aanbiedersgegevens en toestemmingsregistraties van Pro, opschoning volgens bewaartermijnen (zie [Privacy en persoonsgegevens](../03-features-usage/privacy-personal-data.md)) |

---

## ⏰ Verlengingsherinnering en verbindingsproblemen (Pro)

- **Verlengingsherinnering:** In de laatste 14 dagen voordat de licentie verloopt, noemt een melding de **vervaldatum** en heeft deze een knop **Licentie beheren** die de pagina Licentie opent. De melding verschijnt alleen op de schermen van MHM Rentiva, op **Plugins** en op het WordPress-dashboard, niet op elke beheerpagina. **Herinner me over 3 dagen** verbergt de melding voor jou gedurende drie dagen; de knop wordt alleen aangeboden zolang er nog minstens vier dagen over zijn, en op de laatste dag wordt de herinnering altijd getoond.
- **Problemen met de licentieserver:** Als de licentieserver niet bereikbaar is, antwoordt met een tijdelijke fout (HTTP 5xx) of een snelheidslimiet (HTTP 429), of als het antwoord niet van de server zelf komt (bijvoorbeeld een captive-portalpagina), schakelt Pro niet uit: het blijft tot **zeven dagen** na de laatste geslaagde licentiecontrole werken en toont een melding **Verbindingswaarschuwing**.
- **Langer dan zeven dagen:** Als de licentie na zeven dagen nog steeds niet kan worden geverifieerd, **pauzeert** Pro zijn functies en toont het een melding met een knop **Nu controleren**; het scherm Licentie meldt dat de server 7 dagen niet is bereikt. De activering blijft behouden: de functies komen vanzelf terug bij de volgende geslaagde controle (de geplande controle draait elke zes uur; **Nu controleren** controleert direct), dus je hoeft niet opnieuw te activeren.
- **Een echte weigering:** Elke weigering door de licentieserver (bijvoorbeeld een ongeldige, ingetrokken of onbekende licentie) deactiveert Pro nog steeds.

:::info Gewijzigd in Pro 6.5.0
De verlengingsherinnering noemt de vervaldatum, linkt naar de pagina Licentie en verschijnt niet meer op elke beheerpagina.
:::

:::info Gewijzigd in Pro 6.5.1
Als de licentie langer dan zeven dagen niet kan worden geverifieerd, pauzeert Pro in plaats van de activering van de site te verwijderen, en komt het vanzelf terug bij de volgende geslaagde controle.
:::

---

### Samenvatting van dit onderdeel
- Lite werkt zonder licentie en heeft geen limieten; een licentiesleutel ontgrendelt alleen de modules van MHM Rentiva Pro.
- Je licentie wordt in één stap geactiveerd of gedeactiveerd via het menu **MHM Rentiva > Licentie**.
- Een geldige licentie is overal vereist, ook op lokale en staging-sites — sinds 5.0.0 is er geen omgeving die Pro zonder licentie ontgrendelt.
- Geef vóór het verhuizen van een domein altijd eerst de oude licentie vrij met de knop **Deactiveren**.

### Wijzigingslog
| Datum | Versie | Opmerking |
| :--- | :--- | :--- |
| 03.12.2026 | Pro 6.7.2 | Commissies van aanbieders worden vastgelegd terwijl de licentie is verlopen; deactiveringsbevestiging onder de tekst van de verhuiskaart. |
| 02.12.2026 | Pro 6.7.1 | De sitecontrole bij activering antwoordt alleen met de site-hash; constante PING_SECRET wordt niet meer gelezen. |
| 01.12.2026 | Pro 6.7.0 | Het scherm Licentie opnieuw ontworpen: gemaskeerde sleutel, één kaart per status in een vaste volgorde, een duidelijke melding na de offline respijtperiode en een indeling die op een telefoon past. |
| 19.11.2026 | Pro 6.5.1 | Pauzeren na zeven dagen zonder geverifieerde licentie, en herstel zonder opnieuw te activeren, gedocumenteerd. |
| 18.11.2026 | 6.4.0 / Pro 6.5.0 | Verlengingsherinnering, termijn van zeven dagen bij problemen met de licentieserver en de verdeling van Privacy / AVG tussen Lite en Pro gedocumenteerd. |
| 09.11.2026 | 6.3.1 | Correctie: Lite heeft sinds 5.2.0 geen limieten voor voertuigen, boekingen, klanten of extra diensten. De oude tabel "Lite (Limiet) / Pro (Onbeperkt)" is vervangen door wat Lite bevat en wat Pro toevoegt, gecontroleerd aan de hand van de plugincode. "Volledige REST API" en "E-mailmeldingen" zijn verwijderd als Pro-onderdelen. |
| 23.04.2026 | 4.27.2 | Engelse vertaling toegevoegd. |
| 27.03.2026 | 4.23.0 | Lite-limieten bijgewerkt (voertuigen: 3→5, klanten: 3→10, galerij: 3→5). Functies die alleen in Pro zitten gescheiden: Aanbieders en uitbetalingen, AVG, E-mailmeldingen. |
| 19.03.2026 | 4.21.2 | Handleiding voor licentiebeheer gemoderniseerd met afbeeldingen en technische opmerkingen. |
| 26.02.2026 | 4.21.0 | Eerste versie aangemaakt. |
