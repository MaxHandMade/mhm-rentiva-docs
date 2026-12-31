---
id: financial-overview
title: "Overzicht van het financiële systeem"
sidebar_label: "Financieel overzicht"
sidebar_position: 1
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Pro-functie
Deze pagina beschrijft een functie van de **MHM Rentiva Pro**-add-on. Deze maakt geen deel uit van de gratis
Lite-editie op WordPress.org en vereist dat Pro naast Lite is geïnstalleerd, plus een geldige licentie.
Zie [Edities — Lite vs Pro](/docs/) voor de volledige verdeling, of haal Pro op [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Doel
Deze pagina geeft een samenvatting van de Financial Core van MHM Rentiva, de logica voor het berekenen van commissies en de standaarden voor gegevensbeveiliging.
:::

# 💰 Overzicht van het financiële systeem

Het financiële systeem in het hart van MHM Rentiva is gebouwd op uiterst nauwkeurige berekeningen en een controleerbare gegevensstructuur. Het systeem legt elke transactie vast volgens een **Immutable Ledger**-aanpak (onveranderlijk grootboek).

## 🏗️ Kerncomponenten

Financiële bewerkingen worden beheerd via de volgende engines:

| Component | Verantwoordelijkheid |
| :--- | :--- |
| `CommissionResolver` | Beslissingsengine die het meest geschikte commissiebeleid voor een boeking bepaalt. |
| `Ledger` | Service die alle geldbewegingen atomisch wegschrijft naar de tabel `wp_mhmrentiva_ledger`. |
| `PayoutService` | Laag die de verdiensten van aanbieders berekent en uitbetalingsaanvragen beheert. |
| `GovernanceService` | Controleert financiële limieten, risicobeheersing en autorisaties. |
| `PolicyRepository` | Slaat commissiebeleid met versiebeheer en zakelijke overeenkomsten op. |

---

## 🔄 Financiële gegevensstroom

Wanneer een boeking is voltooid, wordt het financiële systeem in de volgende volgorde geactiveerd:

```mermaid
graph TD
    A[Booking Completed] --> B[CommissionResolver]
    B --> C{Policy Found?}
    C -- Yes --> D[Calculate Commission]
    D --> E[Ledger::record]
    E --> F[Financial Ledger Entry]
    F --> G[Update Vendor Balance]
    G --> H[Payout Request Can Be Created]
```

---

## 📉 Hiërarchie voor het bepalen van de commissie (beslisvolgorde)

Het systeem bepaalt welk tarief op een boeking wordt toegepast op basis van de volgende prioriteitsvolgorde:

1.  **Per voertuig (Vehicle Override):** Als er in de voertuiginstellingen een aangepast commissiepercentage is ingesteld, wordt dat gebruikt.
2.  **Per aanbieder (Vendor Override):** Als er een aangepaste overeenkomst met de aanbieder bestaat, wordt die toegepast.
3.  **Niveausysteem (Tier Discount):** Op basis van de prestaties van de aanbieder kan een korting of verhoging worden toegepast.
4.  **Globaal beleid (Global Policy):** Als geen enkele regel van toepassing is, wordt het standaardtarief uit de globale instellingen van het systeem toegepast.

---

## 🛡️ Principes voor financiële beveiliging (invarianten)

- **Onveranderlijkheid:** Een record in de tabel `ledger` wordt nooit verwijderd of met `UPDATE` gewijzigd. Onjuiste transacties worden gecorrigeerd via een tegenboeking ("Offsetting Entry").
- **Atomische bewerkingen:** Het berekenen van de commissie en het wegschrijven naar het grootboek gebeuren als één geheel (atomische transactie).
- **Audittrail:** Elke financiële beweging wordt ondertekend met de uitvoerende gebruiker en een tijdstempel.
- **Idempotentie:** Het aanmaken van dubbele commissieboekingen voor dezelfde boeking wordt op applicatieniveau voorkomen.

## Samenvatting van deze sectie
- Het financiële systeem werkt volgens het **Ledger-first**-principe.
- Beslissingen worden hiërarchisch genomen door de modulaire `CommissionResolver`.
- Alle gegevens worden opgeslagen in overeenstemming met de eisen voor financiële audits.

## Wijzigingslogboek
| Datum | Versie | Opmerking |
|---|---|---|
| 23.04.2026 | 4.27.2 | Engelse vertaling toegevoegd. |
| 19.03.2026 | 4.21.2 | Financieel overzicht bijgewerkt volgens de hiërarchie van v1.9 en de Ledger-architectuur. |
