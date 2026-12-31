---
id: go-live-checklist
title: "Go-live-checklist (releaseprotocol)"
sidebar_label: "Go-live-checklist"
sidebar_position: 3
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::important Kritieke waarschuwing
Alle items moeten "Groen" (Geslaagd) zijn voordat je live gaat. Vooral de juistheid van de financiële sleutels voorkomt onherstelbare datafouten.
:::

# 🚀 Go-live-checklist

Dit protocol is ontworpen om de continuïteit van het systeem en de gegevensbeveiliging te garanderen bij versie-overgangen van MHM Rentiva.

---

## 🏗️ 1. Infrastructuur- en licentiecontroles

- [ ] **Activering van Pro-modus:** Is de licentiesleutel op de live server gevalideerd voor `Mode::featureEnabled()`-controles?
- [ ] **SQL-migraties:** Zijn de vereiste `up()`-scripts voor de `{$wpdb->prefix}mhmrentiva_*`-tabellen zonder fouten uitgevoerd?
- [ ] **Afdwingen van SSL:** Is bevestigd dat uitbetalings- en webhookverkeer uitsluitend via HTTPS verloopt?
- [ ] **SMTP / mailer:** Is een testmail succesvol afgeleverd via `Mailer::send()`?

---

## 💰 2. Financiële beveiligingsinstellingen

- [ ] **HMAC-secrets:** Zijn de specifieke API-secret- en sleutelsets voor de productieomgeving correct ingevoerd?
- [ ] **Webhook-idempotentie:** Is geverifieerd dat herhaalde callbacks geen dubbele vermeldingen aanmaken in `Ledger` (met testmodus uit)?
- [ ] **Valutacodes:** Is bevestigd dat de huidige valuta-instellingen van WooCommerce compatibel zijn met MHM Rentiva `CurrencyHelper`?
- [ ] **Governance-freeze:** Zijn kritieke financiële rechten (Bulkgoedkeuring) uitsluitend toegewezen aan geautoriseerde `Checker`-rollen?

---

## ⚡ 3. Applicatie en prestaties

- [ ] **Minificatie van assets:** Zijn CSS- en JS-bestanden geminificeerd voor de productieomgeving?
- [ ] **Cache legen:** Zijn transients en objectcaches die van de vorige versie zijn achtergebleven gewist via `CacheManager`?
- [ ] **Shortcode-controle:** Worden de `[rentiva_...]`-shortcodes op kritieke boekingspagina's correct weergegeven?
- [ ] **Cron-status:** Zijn de financiële rapportagetaken die via `wp-cron` worden getriggerd actief?

---

## 🚨 4. Noodgereedheid (rollback)

- [ ] **DB-back-up:** Is geverifieerd dat een actuele databaseback-up toegankelijk is?
- [ ] **Versie-rollback:** Is er een `git`-tag of pakketback-up klaar om bij een fout terug te keren naar de vorige stabiele versie?
- [ ] **Communicatie:** Zijn alle belanghebbenden (aanbieders, operationeel team) geïnformeerd over het releasevenster?

## Samenvatting van de sectie
- Het go-live-protocol is een integraal onderdeel van het releaseproces van een versie.
- Eén enkele leemte in de financiële items zet de release op de status "Geblokkeerd".

## Wijzigingslog
| Datum | Versie | Opmerking |
|---|---|---|
| 23.04.2026 | 4.27.2 | Engelse vertaling toegevoegd. |
| 19.03.2026 | 4.21.2 | Pagina uitgebreid met items voor PRO-activering en financiële beveiliging. |
