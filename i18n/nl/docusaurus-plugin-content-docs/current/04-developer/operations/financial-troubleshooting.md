---
id: financial-troubleshooting
title: "Financiële probleemoplossing & foutenmatrix"
sidebar_label: "Financiële probleemoplossing"
sidebar_position: 2
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Doel
Deze pagina is een handleiding om technische fouten in financiële modules te diagnosticeren en snel op te lossen.
:::

# 🔍 Financiële probleemoplossing

Financiële fouten ontstaan meestal door netwerkonderbrekingen, ontbrekende rechten of inconsistente gegevens.

---

## 🛠️ Matrix van foutcodes en oplossingen

| Foutcode | Betekenis | Eerste actie |
|---|---|---|
| `401 Unauthorized` | HMAC-/handtekeningfout | Controleer of de API Secret-sleutel overeenkomt en controleer de servertijd (NTP). |
| `403 Forbidden` | Governance-blokkade | Controleer via `GovernanceService` of de aanbieder zich in een `Freeze`-status bevindt. |
| `409 Invalid State` | Statusconflict | Controleer of de webhook-callback alleen binnenkomt voor uitbetalingen met de status `Processing` of `Approved`. |
| `429 Too Many Requests` | Rate limit overschreden | Wis de `WebhookRateLimiter`-records of versoepel de limieten. |
| `Atomic Failure` | DB-rollback | De verbinding is mogelijk tijdens de transactie verbroken. Controleer of er geen dubbele invoer in `Ledger` staat. |

---

## 🚩 Veelvoorkomende scenario's en diagnose

### 1. Verwacht saldo klopt niet (saldoverschil)
Als het dashboard van de aanbieder niet overeenkomt met de Ledger-tabellen:
- **Diagnose:** Doorzoek de tabel `mhmrentiva_ledger` met een `source_type`-filter.
- **Oplossing:** Activeer `Ledger::calculate_net_balance()` asynchroon om een herberekening in de database af te dwingen.

### 2. Uitbetaling blijft op "Goedgekeurd" staan (geen callback)
Als een goedgekeurde betaling niet overgaat naar de status "Bevestigd":
- **Diagnose:** Bekijk de `WebhookLog`-records om de meldingsfout van de bank te vinden.
- **Oplossing:** Activeer de webhook handmatig opnieuw (via cURL met gesimuleerde handtekening).

### 3. Dubbele invoer
Als er twee Ledger-records met hetzelfde transactie-ID zijn aangemaakt:
- **Diagnose:** Voer het script `ForensicHardeningTest` uit voor die gebruiker.
- **Oplossing:** Neutraliseer het tweede record met `record_reversal()`. **Verwijder nooit handmatig.**

---

## 📄 Procedure voor het doorzoeken van logs

Houd de volgende logkanalen in de gaten om de bron van een probleem te vinden:
- **WP Debug Log:** Voor PHP-fouten en `Util`-waarschuwingen.
- **Stitch-/API-logs:** Om de inhoud van de webhook-payload te valideren.
- **Auditlogs:** Voor geweigerde rechten die door `GovernanceService` zijn vastgelegd.

## Samenvatting van de sectie
- De meeste fouten ontstaan door problemen met **HMAC** of **NTP** (tijdsynchronisatie).
- Bij inconsistenties in de Ledger zijn de databaserijen (WPDB) altijd de referentie.
- Logs zijn forensisch bewijs van het probleem en mogen niet worden verwijderd.

## Wijzigingslog
| Datum | Versie | Opmerking |
|---|---|---|
| 23.04.2026 | 4.27.2 | Engelse vertaling toegevoegd. |
| 19.03.2026 | 4.21.2 | Foutenmatrix en asynchrone saldoproblemen toegevoegd. |
