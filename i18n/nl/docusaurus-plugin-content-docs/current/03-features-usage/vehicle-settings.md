---
id: vehicle-settings-usage
title: "Globale voertuiginstellingen"
sidebar_label: "Voertuiginstellingen"
sidebar_position: 5
slug: /features-usage/vehicle-settings
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

Met de globale voertuiginstellingen beheer je het gemeenschappelijke gedrag van alle voertuigen in het systeem, de weergegeven gegevensvelden en de uitrustingslijsten. Je opent ze via **MHM Rentiva > Voertuiginstellingen**.

---

## Velddefinities

Dit tabblad is het centrale beheerpunt voor alle gegevensvelden die samen de technische identiteit van een voertuig vormen.

### 1. Voertuiggegevens
Gebruik de knop "Namen bewerken" om de vooraf gedefinieerde velden, zoals **Dagprijs, Bouwjaar, Kenteken, Merk, Model, Aanbetaling**, te lokaliseren of te hernoemen.
- **Aangepast gegeven toevoegen:** Voeg naast de standaardvelden nieuwe gegevensvelden toe in tekst- of getalformaat (bijv. "Schaderegistratie", "Verzekeringstype").

### 2. Voertuigkenmerken
Comfort- en veiligheidsuitrusting zoals airconditioning, ABS en Bluetooth. Voeg nieuwe uitrusting aan je lijst toe via het veld "Naam aangepast kenmerk".

### 3. Voertuiguitrusting
Hier definieer je fysieke uitrusting, zoals een reservewiel en een verbanddoos.

---

## Weergave opties

Via dit tabblad bepaal je waar en hoe de velden die je hebt gedefinieerd op de frontend verschijnen.

### Zichtbare kaartitems (slepen en neerzetten)
Bepaal met slepen en neerzetten welke technische gegevens op de voertuigkaarten (raster/lijst) in de zoekresultaten worden getoond.
- **Volgorde:** Sleep items omhoog of omlaag om de prioriteitsvolgorde te wijzigen (bijv. eerst brandstoftype, daarna transmissie).
- **Verbergen:** Zet een item neer in de rechterkolom (Beschikbare items) om het inactief te maken en van de kaart te verbergen.

### Uitgelichte specificaties in voertuiggegevens
Selecteer bovenaan de voertuigpagina de 4–5 belangrijkste specificaties (bijv. aantal zitplaatsen, transmissie, airconditioning) die de klant in één oogopslag moet zien.

### Instellingen voertuigvergelijkingstabel
Kies met de checklist welke gegevens, kenmerken en uitrusting in de vergelijkingstabel verschijnen wanneer klanten meerdere voertuigen vergelijken.
- **Bulkacties:** Gebruik "Alles selecteren" om alle uitrusting in de vergelijkingstabel op te nemen.

<div style={{ border: '1px solid #e5e7eb', padding: '20px', borderRadius: '8px', background: '#f9fafb', marginBottom: '20px' }}>
  <strong>AFBEELDING: WEERGAVE OPTIES EN KAARTINSTELLINGEN</strong><br/>
  <em>mhm-rentiva-display-options-drag-drop</em>
</div>

---

### Samenvatting van deze sectie
- Structureer je database met **Velddefinities**.
- Optimaliseer het ontwerp en de gebruikerservaring met **Weergave opties**.
- Pas lijstweergaven aan zonder code te schrijven met de interface voor **slepen en neerzetten**.

### Wijzigingslogboek
| Datum | Versie | Opmerking |
| :--- | :--- | :--- |
| 23.04.2026 | 4.27.2 | Documentatie gesynchroniseerd met de huidige pluginversie. |
| 19.03.2026 | 4.21.2 | Weergave opties en instellingen voor slepen en neerzetten gedetailleerd beschreven aan de hand van de echte interface. |
| 26.02.2026 | 4.21.0 | Eerste versie aangemaakt. |
