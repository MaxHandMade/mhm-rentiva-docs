---
id: vehicles
title: "Voertuigbeheer"
sidebar_label: "Voertuiglijst"
sidebar_position: 3
slug: /features-usage/vehicles
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

Voertuigen zijn de basisbouwstenen van het MHM Rentiva-systeem. **MHM Rentiva > Voertuigen** is het hoofdbeheerscherm waar alle voertuigen in je vloot worden weergegeven, hun status wordt bijgehouden en nieuwe voertuigen worden toegevoegd.

---

## Voertuiglijst en snelle acties

De voertuiglijst geeft een algemeen overzicht van je vloot. Erboven staan vier kaarten: **Totaal aantal voertuigen** (met hoeveel er deze maand gereserveerd zijn), **Vandaag actief** (voertuigen die nu bij klanten zijn), **Bezetting deze maand** en **Boekingswaarde deze maand** (vergeleken met vorige maand). Met de schakelaar **Lijst / Kaarten / Kalender** wijzig je hoe de vloot wordt weergegeven.

- **Lijstkolommen:** Voertuig (foto, titel, met daaronder kenteken, categorie en de naam van de auteur), Locatie (alleen als de functie Locaties actief is), Kenmerken (zitplaatsen, transmissie en brandstof), Prijs/dag, Deze week (een beschikbaarheidsbalk van 7 dagen), Beschikbaar, Levenscyclus en Uitgelicht. In **Deze week** worden lege dagen en geboekte dagen even groot weergegeven. Op brede schermen (1700 px en meer) wordt de kolom **Beschikbaar** zo smal als de inhoud, waardoor er ruimte overblijft voor **Levenscyclus**.
- **Snel bewerken:** Gebruik de rij-actie **"Snel bewerken"** om kenteken, prijs, beschikbaarheid en de andere snelle velden bij te werken zonder de pagina opnieuw te laden.
- **Filteren:** Filter voertuigen op categorie, beschikbaarheidsstatus, locatie (indien actief) of levenscyclusstatus (Actief, Gepauzeerd, Verlopen, Ingetrokken of Archief).
- **Kalenderweergave:** voertuigen worden weergegeven op basis van hun eerstvolgende ophaalmoment (boekingen in afwachting of bevestigd, transfers inbegrepen), de vroegste eerst, over alle pagina's heen; voertuigen zonder komende boekingen volgen daarna, op naam.
- **Boekingswaarde:** De kaart "Boekingswaarde deze maand" telt de prijs op van de bevestigde, lopende en voltooide boekingen van deze maand. Het is het geboekte bedrag, niet het ontvangen geld, en geannuleerde of terugbetaalde boekingen worden niet meegeteld.

![Voertuiglijst met overzichtskaarten en categorielabels](/img/docs/screens/vehicles-list.webp)

## Status- en voorbeeldlabels

- **Status:** bij een voertuig dat niet gepubliceerd is, staat de status naast de naam in de lijst, bijvoorbeeld **Concept** of **In afwachting**.
- **Voorbeeld:** een voertuig dat door een themapakket als voorbeeld is toegevoegd, heeft het label **Voorbeeld**. Zolang er voorbeelden op de site staan, meldt een melding boven de lijst hoeveel het er zijn en dat bezoekers ze niet kunnen huren. De link daarin, **Voorbeelden verwijderen**, opent het verwijderscherm: zie [Voorbeeldvoertuigen](./setup-wizard.md#sample-vehicles).

---

## Voertuigen toevoegen en bewerken

Het bewerkscherm van een voertuig heeft een link **"← Voertuigen"** en de voertuignaam onder de paginatitel. De hoofdkolom bevat van boven naar beneden de vakken **Voertuiggalerij**, **Voertuiggegevens** en **Geblokkeerde datums**. De zijkolom bevat **Publiceren**, **Uitgelicht**, **Voertuigcategorieën** en **Voertuigafbeelding**, gevolgd door de (Pro-)vakken **Levenscyclusstatus**, **Voertuigdocumenten** en **Transferinstellingen (VIP-module)**. Als je de vakken in je eigen volgorde sleept, blijft die volgorde bewaard.

Bij het toevoegen van een nieuw voertuig of het bewerken van een bestaand voertuig wordt aanbevolen om alle velden in het vak **"Voertuiggegevens"** in te vullen. Welke velden daar verschijnen, stel je in onder **Voertuiginstellingen** (zie [Voertuiginstellingen](./vehicle-settings.md)).

Je kunt gegevens, kenmerken en uitrusting in de gewenste volgorde slepen; de volgorde wordt met **Update** opgeslagen, apart voor elk voertuig.

### 1. Technische basisgegevens
- **Beschikbaarheid:** Of het voertuig actief of passief is in het systeem.
- **Locatie:** Bij welk kantoor of welke aanbiedersregio het voertuig hoort.
- **Prijs en financiën:** Dagelijkse huurprijs en aanbetalingsbedrag.
- **Identiteitsgegevens:** Kenteken, merk, model en bouwjaar.
- **Capaciteit:** Aantal zitplaatsen en aantal deuren.
- **Mechanisch:** Transmissietype (automaat/handgeschakeld), brandstoftype (benzine, diesel, hybride, elektrisch, LPG, CNG of waterstof) en cilinderinhoud.

---

## Kenmerken en uitrusting

Voor elk voertuig zijn twee hoofdchecklists beschikbaar die klanten kunnen gebruiken om te filteren:

### Voertuigkenmerken
Airconditioning, stuurbekrachtiging, ABS, airbags, centrale vergrendeling, elektrische ramen/spiegels, mistlampen, cruisecontrol, Bluetooth, navigatie, schuifdak en stoelverwarming.

### Voertuiguitrusting
Reservewiel, EHBO-kit, brandblusser, gevarendriehoek, autohoes, kinderzitje, GPS-tracker, dashcam en schoonmaakset.

---

## Transferinstellingen (VIP-module) (Pro)

> Het vak Transferinstellingen maakt deel uit van **MHM Rentiva Pro**.

MHM Rentiva Pro ondersteunt naast standaardverhuur ook VIP-transfers. Configureer de volgende instellingen in het vak **Transferinstellingen (VIP-module)** in de zijkolom van het voertuig:

- **Type dienst:** Alleen verhuur, Alleen transfer of Beide.
- **Passagierscapaciteit:** Maximaal aantal passagiers.
- **Bagagelimieten:** Maximale capaciteit voor grote en kleine bagage (voor berekening op basis van punten).
- **Prijsvermenigvuldiger:** Wijs een prijsvermenigvuldiger toe die specifiek is voor bepaalde voertuigen (bijv. 1,2x voor VIP-voertuigen).

---

## Galerij- en afbeeldingsbeheer

- **Voertuigafbeelding:** De hoofdfoto die in de zoekresultaten wordt getoond.
- **Voertuiggalerij:** Standaard maximaal 50 foto's die de interieur- en exterieurdetails van het voertuig tonen. Het galerijvak vermeldt de werkelijke limiet (sinds 6.6.0; voorheen stond er 10).

---

## Voertuigdocumenten (v4.23.1)

Het formulier voor het indienen van voertuigen (`[rentiva_vehicle_submit]`) bevat twee velden voor het uploaden van documenten:

### Kentekenbewijs
De aanbieder uploadt het kentekenbewijs via het formulier. Het wordt door de beheerder gecontroleerd ter verificatie.

### Verzekeringsdocument van het voertuig
Toegevoegd in v4.23.1. In deze sectie, die direct na het kentekenbewijs verschijnt, kun je het verzekeringsdocument van het voertuig uploaden.

- **Meta-sleutel:** `_mhmrentiva_vehicle_insurance_doc`
- **Verwerking:** Afgehandeld door de AJAX-handler `VehicleSubmit.php` en opgeslagen in de WordPress-mediabibliotheek.
- **Geschiedenis:** Dit veld stond eerder in het aanmeldformulier voor aanbieders. In v4.23.1 is het verplaatst naar het formulier voor het indienen van voertuigen, zodat per voertuig een verzekeringsdocument kan worden geüpload.

---

## Geblokkeerde datums

Gebruik het vak **Geblokkeerde datums** om een voertuig op specifieke datums te sluiten. Klik op dagen in de kalender om ze te sluiten (op een desktop toont de kalender deze maand en de volgende naast elkaar; op een smal scherm één maand); gesloten dagen worden in rood weergegeven en een badge toont **"N dagen geblokkeerd"**. Elke gesloten dag wordt weergegeven onder **Geblokkeerde dagen** met een optionele notitie (**"Notitie toevoegen... (optioneel)"**), en **Alles wissen** opent alle dagen van dit voertuig weer. De wijzigingen worden opgeslagen met **Update**.

- **Toepassen op alle voertuigen:** vervangt de gesloten dagen van elk ander gepubliceerd voertuig door de gesloten dagen van dit voertuig.
- **Verwijderen van alle voertuigen:** verwijdert alleen de gesloten dagen van dit voertuig bij elk ander gepubliceerd voertuig; hun andere gesloten dagen blijven staan.

(Pro) Dagen die door de annuleringsboete van een aanbieder zijn gesloten, worden door deze knoppen niet gekopieerd en niet verwijderd; ze vervallen vanzelf na 30 dagen. Datums die je handmatig hebt gesloten, blijven behouden.

Beide knoppen werken op de hele vloot en zijn daarom alleen beschikbaar voor gebruikers die inhoud van anderen mogen bewerken (beheerders).

Notities kunnen alle tekens bevatten, inclusief Turkse letters en aanhalingstekens.

### Snel blokkeren vanuit de maandelijkse reserveringskalender (v4.61.0)

Je kunt een enkele dag ook rechtstreeks vanuit de **maandelijkse reserveringskalender** blokkeren of openen, zonder het voertuig te bewerken:

- **Klik op een lege dag** om deze te sluiten voor nieuwe reserveringen.
- **Klik op een geblokkeerde dag** om deze weer te openen.

Dagen waarop al een boeking staat, blijven ongewijzigd — ze behouden hun reserveringspop-up en kunnen niet op deze manier worden geblokkeerd.

---

## Periodeprijzen (Pro) {#period-prices}

Met MHM Rentiva Pro 6.9.0 heeft het bewerkscherm van een voertuig een vak **Periodeprijzen**. Het toont de seizoenen en speciale periodes van de [prijskalender](./pricing-calendar.md). Kies voor elke periode **Algemene regel gebruiken**, een **Andere vermenigvuldiger** of een **Vaste dagprijs** voor dit voertuig en sla op met **Update**. Een vaste prijs wordt gebruikt zonder de weekdagvermenigvuldiger, en het voertuig heeft een eigen dagprijs nodig.

Voorbeeld: een voertuig kost 1.950 per dag en heeft een vaste zomerprijs van 2.800. Vijf dagen in juli kosten 14.000. Zie [Pro: minimumaantal dagen en periodeprijzen per voertuig](./pricing-calendar.md#pro).

---

## Een voertuig naar de prullenbak verplaatsen en terugzetten

Je kunt een voertuig naar de prullenbak verplaatsen via de rij-actie, de bulkactie of het bewerkscherm. Een voertuig dat nog komende boekingen heeft, wordt niet geweigerd: de boekingen behouden het voertuig, maar klanten kunnen de pagina van het voertuig niet meer openen. Wanneer je zo'n voertuig naar de prullenbak verplaatst, toont de lijst Voertuigen daarom een waarschuwing met het aantal komende boekingen, een link naar elke boeking (de eerste vijf, daarna "en N meer") en een knop **Voertuig terugzetten**.

**Voertuig terugzetten** (en **Terugzetten** in de prullenbak) zet het voertuig terug in de status die het had voordat het naar de prullenbak ging, zodat een gepubliceerd voertuig weer gepubliceerd is en de pagina weer opent.

---

## Beheerbereik van AssetManager

Vanaf v4.22.0 draait `AssetManager::enqueue_admin_assets()` alleen op beheerpagina's van MHM Rentiva (beveiligd door `is_rentiva_admin_page()`). In v4.22.1 zijn ook de berichttypen `mhmrentiva_vehicle`, `mhmrentiva_booking` en `mhmrentiva_addon` aan deze beveiliging toegevoegd. Zo worden CSS-variabelen (`css-variables.css`) correct geladen en worden KPI-kaarten niet verstoord.

---

### Samenvatting van de sectie
- Voertuigen worden opgeslagen als **CPT** (Custom Post Type) en elk voertuig heeft een eigen set metavelden.
- Werk sneller met **Snel bewerken**.
- Beheer transfercapaciteiten en prijsvermenigvuldigers met de **VIP-module**.
- **Geblokkeerde datums** gebruikt nu een JSON-payload voor de functie "Toepassen op alle".

### Wijzigingslog
| Datum | Versie | Opmerking |
| :--- | :--- | :--- |
| 27.12.2026 | 6.8.0 | Status naast de voertuignaam getoond; label en melding Voorbeeld. |
| 23.12.2026 | 6.7.0 / Pro 6.9.0 | Vak **Periodeprijzen** (Pro). |
| 02.12.2026 | 6.5.1 | Kalenderweergave toont voertuigen op basis van hun eerstvolgende ophaalmoment. |
| 14.12.2026 | 6.6.0 | Galerijvak vermeldt de werkelijke limiet van 50 afbeeldingen. |
| 01.12.2026 | 6.5.0 | Kalender Geblokkeerde datums toont twee maanden op een desktop; opmerkingen over kolommen in de voertuiglijst. |
| 18.11.2026 | 6.4.0 | Kaarten en kolommen van de voertuiglijst, de nieuwe indeling van het bewerkscherm, het vak Geblokkeerde datums en de prullenbakwaarschuwing met Voertuig terugzetten gedocumenteerd. |
| 29.06.2026 | 4.61.0 | Kolom "Toegevoegd door" (aanbieder/beheerder) in de voertuiglijst en snel blokkeren van dagen vanuit de maandelijkse reserveringskalender gedocumenteerd. |
| 23.04.2026 | 4.27.2 | Documentatie gesynchroniseerd met de huidige pluginversie. |
| 28.03.2026 | 4.23.1 | Sectie voor het uploaden van het verzekeringsdocument van het voertuig toegevoegd. Stadselectie omgezet naar SelectWoo. |
| 27.03.2026 | 4.23.0 | Oplossing voor "Toepassen op alle" bij Geblokkeerde datums en beheerbeveiliging van AssetManager gedocumenteerd. |
| 19.03.2026 | 4.21.2 | Voertuiggegevens, kenmerken, uitrusting en VIP-module bijgewerkt volgens de echte interface. |
| 26.02.2026 | 4.21.0 | Eerste versie aangemaakt. |
