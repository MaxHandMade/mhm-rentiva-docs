---
id: system-diagnostics-usage
title: "Systeemstatus en instellingentest"
sidebar_label: "Systeemstatus"
sidebar_position: 18
slug: /features-usage/system-diagnostics
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-usage_guide-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

Met Systeemstatus en instellingentest kun je controleren of alle onderdelen van de plugin (betaalgateways, e-mail, cronjobs, voertuigvoorraad) correct werken. Je opent deze via het tabblad **MHM Rentiva > Instellingen > Settings Test**.

Het wordt aanbevolen deze tests regelmatig uit te voeren, zodat je bedrijf soepel blijft draaien.

---

## Tests per categorie

Het diagnosesysteem controleert je bedrijf op de volgende onderdelen:

- **E-mailbezorging:** test of meldingen bij klanten aankomen.
- **Schrijfrechten voor mappen:** controleert de maprechten voor voertuigafbeeldingen en rapportuitvoer.
- **Links naar kritieke pagina's:** controleert of de zoek-, boekings- en betaalpagina's live zijn.
- **WP Cron-status:** bewaakt of geplande taken (herinneringen, berekeningen van uitbetalingen) correct in de wachtrij staan.

---

### 🖼️ AFBEELDING: SYSTEEMDIAGNOSERAPPORT
*(Pagina van de instellingentest en succes-/foutmeldingen)*

---

## Fouten oplossen en acties

Als een test mislukt, biedt het systeem de volgende oplossingen:
- **Herstel met één klik:** als het probleem eenvoudig is — zoals een ontbrekende pagina — wordt de pagina automatisch aangemaakt.
- **Gedetailleerd logboek:** toont de technische details van de fout (bijv. serverfout 500), zodat je makkelijker ondersteuning kunt krijgen.
- **Opnieuw scannen:** voer de test na het oplossen van het probleem opnieuw uit om de status te controleren.

---

### Samenvatting van dit gedeelte
- **Operationele zekerheid:** voorkom klantverlies door verkeerde configuraties.
- **Snelle diagnose:** bepaal binnen enkele seconden of een probleem aan de serverkant of in de configuratie ligt.

### Wijzigingslogboek
| Datum | Versie | Opmerking |
| :--- | :--- | :--- |
| 23.04.2026 | 4.27.2 | Documentatie gesynchroniseerd met de huidige pluginversie. |
| 19.03.2026 | 4.21.2 | Gebruikershandleiding voor Systeemstatus en instellingentest aangemaakt. |
