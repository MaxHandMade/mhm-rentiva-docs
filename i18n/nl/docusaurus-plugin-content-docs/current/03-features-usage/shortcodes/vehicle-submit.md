---
title: "Voertuigen indienen door aanbieders"
description: "Gebruikershandleiding en technische referentie voor de module Voertuigen indienen door aanbieders."
sidebar_position: 25
---
![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Doel
Deze pagina beschrijft de module Voertuigen indienen door aanbieders als standaardreferentie en behandelt zowel de technische als de operationele aspecten.
:::

# 🚗 Voertuigen indienen door aanbieders

## Inhoud
- Gebruik
- Functies
- Notities voor ontwikkelaars

De module Voertuigen indienen door aanbieders is ontworpen om het indienen van voertuigen door **aanbieder**s te beheren en aan bezoekers van het MHM Rentiva-platform te presenteren.

## Gebruik

:::tip AFBEELDING VOLGT BINNENKORT
Hier wordt een schermafbeelding toegevoegd van hoe deze module er aan de frontend (voor bezoekers) uitziet.
:::

Gebruik de onderstaande shortcode om deze module aan een pagina of bericht toe te voegen:

```shortcode
[rentiva_vehicle_submit]
```

Je kunt de module ook visueel invoegen vanuit de Gutenberg-blokeditor door **"MHM Rentiva → Vendor Vehicle Submission"** te selecteren.

### Parameters

De volgende parameters zijn beschikbaar in de shortcode:

| Parameter | Standaard | Beschrijving |
| :--- | :--- | :--- |
| - | - | Deze shortcode accepteert geen parameters. |


## Functies

### 📱 Responsief ontwerp
- **Mobiel:** indeling met één kolom.
- **Tablet (onder 782px):** geoptimaliseerde weergave.
- **Desktop:** volledige weergave met het ingestelde aantal kolommen of de ingestelde breedte.

### 🚀 Gericht op prestaties
- **Slimme caching:** databasequery's worden door het systeem geoptimaliseerd en gecachet.
- **Voorwaardelijk laden:** statische bestanden worden alleen ingeladen op pagina's waar de module wordt gebruikt.

### 🚗 Transferlocatie en routekeuze (v4.23.0)

Vanaf v4.23.0 bevat het formulier voor het indienen van voertuigen velden die specifiek zijn voor de transfermodule.

#### Locatiekeuze gefilterd op stad
Transferlocaties worden automatisch gefilterd op basis van de metawaarde `_vendor_city` van de aanbieder. Opgevraagd via `LocationProvider::get_by_city()`. Aanbieders kunnen alleen locaties zien en selecteren die bij hun eigen stad horen.

- **Metasleutel:** `_mhmrentiva_transfer_locations` (array)
- **Metasleutel:** `_mhmrentiva_transfer_routes` (array)

#### Prijs per route invoeren
Voor elke geselecteerde route kan de aanbieder een eigen prijs invoeren binnen het bereik `min_price` / `max_price` dat de beheerder heeft ingesteld. Prijzen buiten dit bereik worden geweigerd.

- **Metasleutel:** `_mhmrentiva_transfer_route_prices` (JSON)
- **Terugvaloptie:** als er geen prijs van de aanbieder is ingesteld, wordt de waarde `base_price` van de route gebruikt.

#### Capaciteit voor passagiers en bagage
- **Passagierscapaciteit:** maximaal aantal passagiers dat het voertuig kan vervoeren.
- **Grote bagage:** maximale capaciteit voor grote koffers.
- **Kleine bagage:** maximale capaciteit voor kleine tassen/handbagage.

#### Voertuigdocument (kentekenbewijs) uploaden
De aanbieder kan het kentekenbewijs van het voertuig via het formulier uploaden. Het document wordt ter verificatie door de beheerder gecontroleerd.

### 🖥️ In het aanbiederspaneel (6.7.0)

**+ Nieuwe advertentie** in het aanbiederspaneel opent dit formulier binnen het paneel ([Aanbiedersbeheer](/docs/vendor/vendor-management#vendor-panel)). Secties: **Voertuiggegevens**, **Korte beschrijving**, **Prijs & technische gegevens**, **Type dienst**, **Voertuigkenmerken en uitrusting** en **Documenten en foto's**.

- **Plaats:** komt uit **Mijn profiel** van de aanbieder en is alleen-lezen (een link leidt naar het profiel). Ook de server beperkt de stad, locatie en route hiertoe.
- **Ophaallocatie:** wordt gevraagd als de aanbieder verhuurlocaties heeft om uit te kiezen; voertuigen die alleen voor transfers zijn, krijgen dit veld niet. Kleur en kilometerstand zijn optioneel. **Motorinhoud (L)** wordt niet gevraagd bij een elektrisch voertuig.
- **Foto's:** stapelen zich op terwijl de aanbieder ze toevoegt; de eerste is de hoofdafbeelding, elke foto kan worden verwijderd en een teller toont hoeveel er zijn toegevoegd (tussen het minimum en maximum dat is ingesteld onder **Instellingen > Marktplaats voor aanbieders**; standaard 4 en 8).
- **Documenten:** het **Kentekenbewijs** en de **Voertuigverzekering** zijn alleen zichtbaar voor de sitebeheerder.
- **Na het versturen:** bij een advertentievergoeding gaat de aanbieder naar de betaalpagina en gaat de advertentie ter beoordeling zodra deze is betaald; anders gaat ze direct ter beoordeling. Na goedkeuring blijft ze gedurende de advertentieperiode online. **Naar mijn advertenties** brengt je terug naar het paneel.

## Notities voor ontwikkelaars

- **HTML-structuur:** alle containers beginnen met de class `.mhm-rentiva-vehicle-submit-wrapper`.
- **Aanpassing:** CSS-variabelen (`--mhm-color-primary`, enz.) worden overgenomen uit het globale bestand `css-variables.css`.
- **Transfervelden:** worden via een JS-toggle getoond/verborgen wanneer het type dienst is ingesteld op "Transfer" of "Beide".

## Samenvatting van de sectie
- Het formulier voor het indienen van voertuigen door aanbieders bevat naast de basisgegevens van het voertuig ook transferlocatie-/routekeuze, prijzen per route en capaciteitsvelden.
- Filtering op stad zorgt ervoor dat aanbieders alleen locaties binnen hun eigen regio kunnen zien.

## Wijzigingslogboek
| Datum | Versie | Opmerking |
|---|---|---|
| 01.12.2026 | Pro 6.7.0 | Het formulier binnen het aanbiederspaneel gedocumenteerd. |
| 23.04.2026 | 4.27.2 | Engelse vertaling toegevoegd. |
| 27.03.2026 | 4.23.0 | Transferlocatie-/routekeuze gefilterd op stad, prijzen per route, capaciteitsvelden en uploaden van kentekenbewijs gedocumenteerd. |
| 19.03.2026 | 4.21.0-docs | Pagina alfabetisch gesorteerd en tijdelijke afbeelding toegevoegd. |
