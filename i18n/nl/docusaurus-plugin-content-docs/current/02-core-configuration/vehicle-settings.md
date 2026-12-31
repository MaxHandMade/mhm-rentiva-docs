---
id: vehicle-settings
title: "Voertuiginstellingen"
sidebar_label: "Voertuiginstellingen"
sidebar_position: 6
slug: /core-configuration/vehicle-settings
---

![Versie](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Bijgewerkt](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

De pagina Voertuiginstellingen is het controlecentrum waar je zowel de gegevensstructuur (transmissie, brandstoftype, kenteken, enz.) als de weergave van de voertuigen in je wagenpark bepaalt. Je beheert deze via twee hoofdtabbladen in het menu **MHM Rentiva > Voertuiginstellingen**.

---

## 1. Velddefinities

Op dit tabblad bepaal je welke gegevensvelden actief zijn voor elke voertuigkaart en detailpagina, en welke verplicht zijn.

### 🏠 Voertuiggegevens
Beheer de technische gegevens die op voertuigkaarten en detailpagina's worden getoond:
- **Basisgegevens:** Dagprijs, Kenteken, Model, Bouwjaar, Merk, Aanbetaling en Beschikbaarheidsstatus.
- **Kenmerken & aangepaste details:** Kilometerstand, Aantal zitplaatsen, Type transmissie, Cilinderinhoud, Kleur, Aantal deuren en Brandstoftype.

### ⚙️ Voertuigkenmerken
Selecteer de comfortuitrusting waarmee voertuigen zijn uitgerust (airconditioning, ABS, stuurbekrachtiging, Bluetooth, enz.) en voeg aangepaste kenmerken toe.

### 🎒 Voertuiguitrusting
Beheer de fysieke accessoires die in het voertuig aanwezig zijn (reservewiel, EHBO-kit, GPS-volgsysteem, enz.).

### ➕ Aangepaste velden toevoegen
Wil je een veld toevoegen dat niet vooraf in het systeem is gedefinieerd? Typ het gewenste label in het vak "Naam aangepast detail", selecteer het gegevenstype (Tekst, Getal, enz.) en maak je eigen technische velden aan.

---

### 🖼️ AFBEELDING: VELDDEFINITIES VOERTUIG
*(Schermafbeelding van MHM Rentiva > Voertuiginstellingen > tabblad Velddefinities)*

---

## 2. Weergaveopties

Dit tabblad bepaalt de indeling en zichtbaarheid van de velden die je hebt gedefinieerd in de frontend-interface (voor gebruikers).

### 🔄 Zichtbare kaartitems & volgorde
- **Slepen & neerzetten:** Bepaal welke informatie als eerste op de voertuigkaarten (overzichtspagina) verschijnt door items te slepen en neer te zetten.
- **Verbergen:** Verwijder items die je niet wilt uit de lijst "Zichtbare items" door op de knop `x` ernaast te klikken.

### 🌟 Uitgelichte kenmerken
Beheer op de detailpagina's van voertuigen, los van de tabel met technische specificaties, de volgorde en aanwezigheid van de kenmerken die bovenaan worden uitgelicht (velden met uitgelichte pictogrammen).

### 📊 Instellingen vergelijkingstabel
Wanneer een gebruiker de functie voor het vergelijken van voertuigen gebruikt, selecteer je afzonderlijk welke details, kenmerken of uitrusting in de tabel worden vergeleken.

---

### 🖼️ AFBEELDING: INSTELLINGEN WEERGAVE & VOLGORDE
*(Schermafbeelding van MHM Rentiva > Voertuiginstellingen > tabblad Weergaveopties)*

---

## 💡 Technische opmerkingen & aanbevelingen

:::important Gegevensveiligheid
Als je een veld uitschakelt in "Velddefinities", worden de gegevens die je eerder voor dat veld hebt ingevoerd **niet verwijderd** — ze worden alleen voor gebruikers verborgen. De gegevens verschijnen weer wanneer je het veld opnieuw inschakelt.
:::

- **Volgorde:** De volgorde via slepen en neerzetten geldt voor voertuigtabellen, lijstweergaven en lijsten op de pagina "Mijn account".
- **Pictogrammen:** Het systeem wijst automatisch passende pictogrammen toe aan standaardkenmerken en -uitrusting.

### Samenvatting van deze sectie
- **Velddefinities:** Bepaalt welke gegevens worden verzameld.
- **Weergaveopties:** Bepaalt hoe en in welke volgorde gegevens worden getoond.
- **Aangepaste velden:** Hiermee kun je een onbeperkt aantal technische details toevoegen.

### Wijzigingslogboek
| Datum | Versie | Opmerking |
| :--- | :--- | :--- |
| 23.04.2026 | 4.27.2 | Engelse vertaling toegevoegd. |
| 19.03.2026 | 4.21.2 | Velddefinities en weergaveopties uitgebreid toegevoegd. |
| 26.02.2026 | 4.21.0 | Eerste versie aangemaakt. |
