---
id: performance-cache
title: "Prestaties & cachebeheer"
sidebar_label: "Prestaties & cache"
sidebar_position: 40
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Doel
Legt de cache-architectuur uit die MHM Rentiva gebruikt om efficiënt te werken op autoverhuursites met veel verkeer, en hoe je veelvoorkomende prestatieproblemen oplost.
:::

# ⚡ Prestaties & cachebeheer

Het systeem biedt optimalisatie op drie hoofdniveaus: Object Cache, Transients en Page Cache.

---

## 🛠️ 1. Cachelagen

### WordPress Transients (databaseniveau)
- **Gebruik:** Prijsberekeningen, complexe queries voor voertuigoverzichten en aanbiederanalyses.
- **TTL (levensduur):** Meestal 15 minuten (`900 seconds`) voor kritieke gegevens.
- **Belangrijk:** Als transients zich in de database opstapelen zonder te worden gewist, kunnen ze de hele site vertragen. Gebruik `mhmrentiva_flush_cache` om handmatig op te schonen.

### Object Cache (geheugenniveau)
- **Gebruik:** Als Redis of Memcached actief is, haalt het systeem alle objectgegevens uit het geheugen.
- **Voordeel:** Vermindert het aantal SQL-queries met tot wel 80%.
- **Let op:** Als je inconsistente gegevens ziet, schakel Redis dan tijdelijk uit en test het probleem.

---

## 🐢 2. Veelvoorkomende prestatieproblemen

### Trage zoekresultaten voor voertuigen
- **Reden:** Er wordt in te veel `WP_Query`-metasleutels gezocht.
- **Oplossing:** Activeer de functie "Meta Optimizer" van MHM Rentiva. Overweeg veelgebruikte metagegevens (merk, model, bouwjaar, enz.) op te slaan in een aparte tabel of een geoptimaliseerde indexstructuur.

### Trage beheerpagina's in het adminpaneel
- **Reden:** Een grote hoeveelheid boekingsgegevens (10k+) wordt tegelijk weergegeven.
- **Oplossing:** Verlaag het aantal items per pagina (standaard: 20). Schakel overbodige kolommen uit via het menu "Scherminstellingen".

---

## 🕒 3. Problemen met verouderde gegevens

### Ik heb een instelling gewijzigd, maar die is niet zichtbaar op de front-end?
- **Mogelijke redenen:**
    1. **Page Cache:** De paginacache van plugins zoals WP Rocket of LiteSpeed is verouderd.
    2. **Fragment Cache:** Onderdelen zoals de prijstabel of de FAQ kunnen een eigen cache hebben.
- **Oplossing:** Klik op de knop Cache resetten bij MHM Rentiva > Snelle acties > Cache resetten.

---

### Na het bijwerken van MHM Rentiva (6.4.0)
Wis na de update één keer je paginacache (de cache van je host, LiteSpeed Cache, WP Rocket enzovoort). Een pagina die onder 6.3.x is gecachet, behoudt de oude markup van het boekingsformulier en de kalender, en de nieuwe scripts kunnen daarop niet werken. De eigen korte cache van MHM Rentiva ververst zichzelf. Hetzelfde geldt nadat je de accentkleur van de front-end wijzigt onder **Instellingen > Front-end & weergave > Kleuren**.

---

## 📈 4. Monitoring & meting

Houd het volgende in de gaten om de prestaties van je site te volgen:
- **TTFB (Time to First Byte):** Serversnelheid en uitvoeringstijd van PHP.
- **Aantal queries (SQL-queries):** Gebruik de plugin "Query Monitor" om het aandeel van MHM Rentiva-queries in het totaal te zien.
- **Cronjobs:** Controleer of financiële updates of opschoontaken volgens schema worden uitgevoerd.

## Checklist
1. Controleer de status van Redis/Memcached.
2. Controleer de uitsluitingen van de paginacache (de afrekenpagina moet worden uitgesloten).
3. Optimaliseer overbodige meta-queries.
4. Voer periodiek "Database opschonen" uit.

## Wijzigingslog
| Datum | Versie | Opmerking |
|---|---|---|
| 18.11.2026 | 6.4.0 | Opmerking over paginacache bij updates en kleurwijzigingen. |
| 23.04.2026 | 4.27.2 | Engelse vertaling toegevoegd. |
| 19.03.2026 | 4.21.2 | Scenario's voor Object Cache, Transients en verouderde gegevens toegevoegd. |
