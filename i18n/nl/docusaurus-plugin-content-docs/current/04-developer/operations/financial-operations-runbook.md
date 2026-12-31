---
id: financial-operations-runbook
title: "Runbook financiële operaties (L1/L2)"
sidebar_label: "Operationeel runbook"
sidebar_position: 1
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Doel
Deze handleiding beschrijft de dagelijkse routines en de kritieke interventiestappen voor het team financiële operaties en de systeembeheerders van MHM Rentiva.
:::

# 📖 Runbook financiële operaties

Financiële operaties bestaan uit opeenvolgende stappen die zijn ontworpen om de cashflow en de gegevensintegriteit van het systeem te waarborgen.

---

## 🕒 Dagelijkse afstemming

De volgende controles moeten aan het begin van elke werkdag worden uitgevoerd:
1. **Openstaande uitbetalingen:** Controleer via de `Payout List Table` hoe lang openstaande verzoeken al wachten. Markeer verzoeken die ouder zijn dan 48 uur voor beoordeling.
2. **Grootboeksaldo:** Controleer of het totale debet-/creditsaldo in de Ledger-tabellen overeenkomt met de `Net Balance` die het systeem rapporteert.
3. **Mislukte webhooks:** Doorzoek de tabel `WebhookLog` om mislukte betalingsmeldingen op te sporen.

---

## ⚖️ Governance-operaties

Interventieprocedures via `GovernanceService` voor kritieke situaties:

### ❄️ Aanbieder bevriezen
Wanneer verdachte activiteit wordt gedetecteerd:
- Voer de aanbieder-ID in het paneel `Governance` in.
- Activeer de vlag **Freeze**.
- Deze actie schort alle openstaande uitbetalingen van de aanbieder op en voorkomt dat de aanbieder nieuwe verzoeken aanmaakt.

### 🔓 Goedkeuringscyclus voor uitbetalingen (vier-ogenprincipe)
- **Maker:** De operationeel medewerker beoordeelt het verzoek en zet het op de lijst.
- **Checker:** De financieel manager voert de actie `Bulk Approve` uit nadat is bevestigd dat de operationeel medewerker geen uitbetaling naar de eigen rekening heeft goedgekeurd.

---

## 📝 Verificatie van het auditlogboek

Bij een financieel geschil:
1. Zoek de transactie-ID op in de tabel `mhmrentiva_ledger`.
2. Controleer of deze overeenkomt met het auditrecord dat door `GovernanceService::log_decision()` is aangemaakt.
3. Bevestig de forensische integriteit door te controleren of tijdstempel en IP-adres consistent zijn.

---

## 🔄 Beheer van tegenboekingen

Voor foutieve of dubbele betalingen:
- Gebruik de methode `Ledger::record_reversal()` om een nieuwe "Reversal"-boeking toe te voegen.
- Verwijder of wijzig **nooit** een bestaand Ledger-record.

## Samenvatting van deze sectie
- De machtiging "Verwijderen" bestaat op geen enkel niveau in de operationele stappen.
- Elke interventie moet een auditrecord achterlaten.
- Dagelijkse afstemming is verplicht voor de financiële gezondheid van het systeem.

## Wijzigingslog
| Datum | Versie | Opmerking |
|---|---|---|
| 23.04.2026 | 4.27.2 | Engelse vertaling toegevoegd. |
| 19.03.2026 | 4.21.2 | Pagina bijgewerkt met operationele stappen voor afstemming en governance. |
