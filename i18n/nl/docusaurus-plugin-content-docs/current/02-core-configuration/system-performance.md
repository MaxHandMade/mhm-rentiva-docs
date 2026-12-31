---
id: system-performance
title: "Systeem- & prestatie-instellingen"
sidebar_label: "Systeem & prestaties"
sidebar_position: 11
slug: /core-configuration/system-performance
---

![Versie](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Bijgewerkt](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

De snelheid (caching) en beveiliging (WAF — Web Application Firewall) van de plugin worden vanuit deze centrale plek beheerd. Configureer alle beveiligings- en snelheidsoptimalisaties via het tabblad **MHM Rentiva > Instellingen > Systeem & prestaties**.

---

## ⚡ Systeem & prestaties (caching)

MHM Rentiva gebruikt een geavanceerde objectcachelaag om de belasting van de database te verminderen.

- **Objectcache inschakelen:** Wanneer dit actief is, worden databasequery's in het geheugen opgeslagen, waardoor pagina's aanzienlijk sneller laden.
- **Cache-TTL-duur:**
    - **Standaard:** Opslagduur voor algemene gegevens (uren).
    - **Lijsten:** Cacheduur voor voertuig- en boekingslijsten (minuten).
    - **Rapporten & grafieken:** Hoe vaak statistieken worden vernieuwd (minuten).
- **Limiet meta-query's:** Maximaal aantal meta-query's per verzoek. Door dit laag te houden, blijft het systeem lichter.

---

### 🖼️ AFBEELDING: INSTELLINGEN SYSTEEM & PRESTATIES
*(Tabblad Instellingen > Systeem & prestaties, cache- en TTL-instellingen)*

---

## 🛡️ IP-controle & firewall

Pas beperkingen op basis van IP-adres en land toe om kwaadwillende gebruikers en spambots buiten je systeem te houden.

- **Whitelist:** Voeg hier de IP-adressen van je kantoor of managementteam toe, zodat ze nooit worden geblokkeerd.
- **Blacklist:** Blokkeer bekende kwaadaardige IP-adressen permanent.
- **Landbeperking:** Voeg alleen de landen die je bedient (bijv. TR, DE) toe aan de lijst met toegestane landen en blokkeer de rest van de wereld met één klik.

---

## 🔓 Geavanceerde beveiligingsregels

Ingebouwde beschermingsregels tegen de meest voorkomende soorten aanvallen waarmee het systeem te maken kan krijgen:

- **Bescherming tegen brute-force:** Vergrendelt accounts tijdelijk bij herhaalde pogingen met een onjuist wachtwoord.
- **Bescherming tegen SQL-injectie & XSS:** Schoont gegevens uit formulieren op om de beveiliging van de database te waarborgen.
- **CSRF-bescherming:** Blokkeert vervalste verzoeken en manipulatie van formulieren.

---

### 🖼️ AFBEELDING: PANEEL BEVEILIGING & FIREWALL
*(Tabblad Instellingen — interface voor IP-beperking en beveiligingsregels)*

---

## 🚥 Verkeerslimieten & verzoekcontrole (Snelheidsbeperking)

Stel limieten per IP-adres en per minuut in om misbruik van systeembronnen te voorkomen.

| Type limiet | Beschrijving |
| :--- | :--- |
| **Globale verzoeklimiet** | Totale limiet voor het aantal aanroepen dat een gebruiker naar pluginfuncties kan doen. |
| **Boekingsverzoek** | Hoeveel nieuwe boekingspogingen kunnen er per minuut vanaf één IP-adres worden gedaan? |
| **Betalingsverzoek** | Beperkt pogingen via de betaalgateway om frauduleuze transacties te voorkomen. |

---

## 🩺 Systeemonderhoud & status

Bekijk de belangrijkste gegevens van je server in realtime in de sectie **"Systeemstatus"** onderaan de pagina:
- PHP-/WordPress-versies
- Servertype (Apache, Nginx, enz.)
- **SQL-modus:** Controleert of je in de `High Performance`-modus draait voor optimale prestaties.

### Samenvatting van deze sectie
- **Objectcache** verhoogt de snelheid en vermindert de belasting van de database.
- **Snelheidsbeperking** stopt botaanvallen en brute-forcepogingen.
- **WAF-regels** bieden een beveiligingsschild op softwareniveau.

### Wijzigingslog
| Datum | Versie | Opmerking |
| :--- | :--- | :--- |
| 23.04.2026 | 4.27.2 | Engelse vertaling toegevoegd. |
| 19.03.2026 | 4.21.2 | Handleiding voor systeem, prestaties en beveiliging (WAF) aangemaakt. |
