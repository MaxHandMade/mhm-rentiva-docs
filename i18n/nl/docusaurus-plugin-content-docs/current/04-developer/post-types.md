---
id: post-types
title: "Custom Post Types"
sidebar_label: "Custom Post Types"
sidebar_position: 10
---

![Versie](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Bijgewerkt](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Doel
MHM Rentiva breidt de standaard WordPress-tabellen uit met een Custom Post Type (CPT)-architectuur om complexe bedrijfslogica te beheren.
:::

# 🗄️ Custom Post Types

De plugin slaat gegevens op in twee hoofdgroepen: "Operationeel" (voertuigen/boekingen) en "Systeem" (uitbetalingen/logs).

---

## 💰 1. Financiële post types

### `mhmrentiva_payout` (uitbetalingsaanvragen)
Beheert betalingsverzoeken van aanbieders binnen de Model B-workflow.
- **Gebruik:** Bevat workflowstatussen buiten het grootboek (In afwachting, Goedgekeurd, In behandeling).
- **Beveiliging:** Alleen gebruikers met de capability `manage_options` of `rentiva_financial_manager` kunnen deze records bekijken.
- **Relatie:** Elk uitbetalingsrecord is via de transactie-ID gekoppeld aan `mhmrentiva_ledger`-rijen in de database.

---

## 💬 2. Communicatie-post types

### `mhmrentiva_message` (berichten)
Beheert het berichtenverkeer tussen klanten, aanbieders en beheerders.
- **Threadbeheer:** Groepeert berichten via de metasleutel `_mhmrentiva_thread_id`.
- **UUID-ondersteuning:** Thread-ID's ondersteunen zowel integer- als UUID-formaten (string).
- **Zichtbaarheid:** Verborgen in het standaard beheermenu; beheerd via een speciale berichteninterface.

---

## 🪵 3. Systeem- en audit-post types

### `mhmrentiva_app_log` (applicatielogs)
Slaat systeemfouten, kritieke API-aanroepen en audittrails op.
- **Automatisch opschonen (bewaartermijn):** De routine `LogRetention::purge()` draait dagelijks en verwijdert standaard records die ouder zijn dan 30 dagen.
- **Categorieën:** Logt op de ernstniveaus Error, Info en Critical.

---

## 4. Operationele post types

De plugin werkt met de volgende CPT's:
- **`mhmrentiva_vehicle`:** Portfolio van huurvoertuigen.
- **`mhmrentiva_booking`:** Boekingsrecords en kalender.
- **`mhmrentiva_addon`:** Extra diensten voor voertuigen (kinderzitje, gps, verzekering, enz.).

---

### Metagegevens van boekingsrecords sinds 6.6.0

Boekingsdocumenten, de bewaarvergrendeling en de betaaltermijn slaan deze metasleutels op bij een `mhmrentiva_booking`-post. Lees documenten via de eigen klassen van de plugin in plaats van via de ruwe rijen: een document is een verzegelde, canonieke JSON-envelop met een sha256-hash.

| Metasleutel | Bevat |
| :--- | :--- |
| `_mhmrentiva_legal_doc` | Eén verzegeld document per rij (huurovereenkomst, addendum, overdrachts- of inleverrapport): JSON-envelop en sha256-hash. Een correctie is een nieuwe rij; de gecorrigeerde rij blijft bestaan. Niet bewerkbaar. |
| `_mhmrentiva_legal_delivery` | Eén rij per aflevering van een document aan de huurder (e-mail, afgedrukt exemplaar, mislukt, testmodus). |
| `_mhmrentiva_handover_pickup_delivered_at` | Wanneer de huurder voor het eerst een overdrachtsrapport ontving. |
| `_mhmrentiva_handover_return_delivered_at` | Wanneer de huurder voor het eerst een inleverrapport ontving. |
| `_mhmrentiva_agreement_seal_failed` | Een mislukte verzegeling van de geaccepteerde huurovereenkomst: wanneer en de foutcode. Wordt gewist door een geslaagde verzegeling. |
| `_mhmrentiva_prepayment_notice` | Eén rij per weergave van de melding over vooruitbetaling (waar, tekstversie, bedrag, valuta, modus, bevestiging, of de pagina de melding echt toonde). |
| `_mhmrentiva_legal_lock_started_at` | Wanneer de bewaarvergrendeling op de boeking begon. |
| `_mhmrentiva_legal_retain_until` | De datum tot wanneer de boeking bewaard blijft (de bewaartermijn die je hebt ingesteld, gerekend vanaf het laatste document). |
| `_mhmrentiva_legal_unlock` | Eén rij per opheffing van de vergrendeling: beheerder, tijdstip en reden. |
| `_mhmrentiva_privacy_retained_at` | Wanneer een verwijdering van persoonsgegevens de boeking voor het laatst heeft behouden, zodat een run over veel behouden boekingen doorgaat. |
| `_mhmrentiva_payment_window_minutes` | De betaaltermijn waaronder de boeking is gemaakt, zodat een latere wijziging van de instelling deze niet verandert. |

Gebruik `LegalLock::is_locked( $booking_id )` om na te gaan of een boeking bewaard blijft; met het filter `mhmrentiva_legal_lock_allows_delete` kun je er een vrijgeven. Zie [Hooks en filters](./core/hooks-and-filters.md).

---

## 5. Post types voor de aanbiedersmarktplaats (Pro)

### `mhmrentiva_vendor_app` (aanbiedersaanvragen)
Beheert aanvragen van aanbieders binnen de aanbiedersmarktplaats.
- **CPT-slug:** `mhmrentiva_vendor_app` (14 tekens — voldoet aan de limiet van 20 tekens van WordPress). **LET OP:** NIET `mhmrentiva_vendor_application`.
- **Gebruik:** Het onboardingproces voor aanbieders (aanvraag, goedkeuring, afwijzing, opschorting) verloopt via deze CPT.
- **Beheer:** CRUD-bewerkingen via `VendorApplicationManager`; statusovergangen (goedkeuren/afwijzen/opschorten) via `VendorOnboardingController`.
- **Beveiliging:** IBAN-gegevens worden versleuteld met AES-256-CBC (vlag `OPENSSL_RAW_DATA`). Als OpenSSL niet beschikbaar is, wordt een lege string teruggegeven — platte tekst wordt NOOIT opgeslagen.
- **Bestand:** `src/Admin/Vendor/PostType/VendorApplication.php`

## Samenvatting van de sectie
- CPT's zijn geoptimaliseerd met `no_found_rows` en beperkte metaquery's om de databasebelasting te verminderen.
- Financiële records (`mhmrentiva_payout`) worden nooit rechtstreeks uit de database verwijderd; ze worden gearchiveerd via een statuswijziging.
- Logs (`mhmrentiva_app_log`) worden regelmatig opgeschoond voor betere prestaties.
- Aanbiedersaanvragen worden opgeslagen in de CPT `mhmrentiva_vendor_app` (14 tekens, binnen de WP-limiet van 20 tekens).

## Wijzigingslog
| Datum | Versie | Opmerking |
|---|---|---|
| 14.12.2026 | 6.6.0 | Metagegevens van boekingsrecords voor de documenten, de bewaarvergrendeling en de betaaltermijn toegevoegd. |
| 23.04.2026 | 4.27.2 | Engelse vertaling toegevoegd. |
| 27.03.2026 | 4.23.0 | CPT's `mhmrentiva_addon` en `mhmrentiva_vendor_app` en details over de aanbiedersmarktplaats toegevoegd. |
| 19.03.2026 | 4.21.2 | Details over `mhmrentiva_payout`, `mhmrentiva_message` en `LogRetention` toegevoegd. |
