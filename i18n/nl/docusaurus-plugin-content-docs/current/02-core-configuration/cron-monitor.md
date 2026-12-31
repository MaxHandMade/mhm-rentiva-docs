---
id: cron-monitor
title: "Cronjob-monitor"
sidebar_label: "Cronjob-monitor"
sidebar_position: 15
slug: /core-configuration/cron-monitor
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

Het tabblad Cronjob-monitor is het beheergedeelte waar je in realtime de status volgt van de geautomatiseerde taken (geplande bewerkingen) die MHM Rentiva op de achtergrond uitvoert. Je opent het via **MHM Rentiva > Instellingen > Cronjob-monitor**.

De plugin gebruikt het WP-Cron-systeem voor bewerkingen zoals het verzenden van e-mails, het annuleren van boekingen en het opschonen van gegevens.

---

## 🕒 Belangrijkste gevolgde taken

In dit paneel kun je alle pluginspecifieke wachtrijen en geplande taken bekijken:

- **Automatische annulering van boekingen:** verwijdert automatisch alle boekingen die op betaling wachten en waarvan de tijd is verstreken uit het systeem.
- **E-mailwachtrij:** plaatst bevestigings-, herinnerings- of bedankberichten die naar klanten moeten worden verzonden in de wachtrij en verstuurt ze.
- **Beleid voor gegevensbewaring:** schoont oude logs en tijdelijke gegevens op volgens de bewaartermijnen die in Instellingen zijn ingesteld.
- **Licentie- en updatecontrole:** voert periodiek een licentievalidatie uit en controleert op nieuwe pluginversies.

---

### 🖼️ AFBEELDING: CRONJOB-MONITORPANEEL
*(Instellingen > tabblad Cronjob-monitor — lijst met actieve taken en knoppen "Nu uitvoeren")*

---

:::tip Handmatig ingrijpen
Als een taak als "Ingepland" wordt weergegeven maar vast lijkt te zitten, of als je wilt dat deze direct wordt uitgevoerd, klik je op de knop **"Nu uitvoeren"** naast de betreffende taak om deze handmatig te starten.
:::

---

### Samenvatting van deze sectie
- Gebruik **Transparantie op de achtergrond** om te zien welke taken het systeem uitvoert en wanneer.
- **Vereenvoudig foutopsporing** — een cronjob die niet draait, kan het verzenden van e-mails stilleggen.
- Behoud **Operationele controle** door kritieke taken (bijv. annulering) handmatig te starten wanneer dat nodig is.

### Wijzigingslog
| Datum | Versie | Opmerking |
| :--- | :--- | :--- |
| 23.04.2026 | 4.27.2 | Engelse vertaling toegevoegd. |
| 19.03.2026 | 4.21.2 | Documentatie over de Cronjob-monitor als zelfstandige pagina aangemaakt. |
