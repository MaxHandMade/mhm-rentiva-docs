---
id: api-key-manager
title: "API-sleutelbeheer (API Key Manager)"
sidebar_label: "API Key Manager"
sidebar_position: 30
---

![Versie](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Documentatie](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Bijgewerkt](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Doel
`APIKeyManager` is de centrale hub voor sleutelbeheer waarmee MHM Rentiva veilig met de buitenwereld kan communiceren. Op deze pagina lees je meer over de levenscyclus van sleutels en de beveiligingsstandaarden die daarop van toepassing zijn.
:::

# 🔑 API-sleutelbeheer

API-sleutels zijn digitale identiteiten waarmee software van derden (mobiele apps, ERP-systemen, boekhoudsoftware, enz.) toegang krijgt tot de gegevens van MHM Rentiva.

---

## 🏗️ 1. Rol en architectuur van het onderdeel

De klasse `APIKeyManager` werkt samen met `AuthHelper` om de volgende taken uit te voeren:
- **Uniciteit:** garandeert dat elke sleutel uniek is binnen het hele systeem.
- **Toewijzing van rechten:** wijst `read_only`- of `read_write`-rechten toe aan sleutels.
- **Monitoring:** legt via `AdvancedLogger` vast welke sleutel is gebruikt, wanneer en vanaf welk IP-adres.

---

## 🔄 2. Levenscyclus van sleutels

### Genereren
- Sleutels worden gegenereerd uit cryptografisch veilige willekeurige tekenreeksen (`wp_generate_password`).
- De gehashte versie van de gegenereerde sleutel wordt in de database opgeslagen.

### Activering en gebruik
- Een sleutel is actief zodra hij is gegenereerd.
- Hij wordt bij verzoeken meegestuurd via de header `X-Rentiva-API-Key`.

### Rotatie
- **Beveiligingsbeleid:** het wordt aanbevolen sleutels elke 90 dagen te roteren.
- **Overgangsperiode:** wanneer een nieuwe sleutel wordt gegenereerd, kan de oude nog 24 uur blijven werken "totdat deze ongeldig wordt gemaakt" (afhankelijk van de configuratie).

---

## 🛡️ 3. Regels voor beveiliging en privacy

- **Loggen verboden:** de leesbare waarde van API-sleutels mag nooit naar logbestanden worden geschreven (`debug.log`).
- **Databasebeveiliging:** sleutels worden in de database opgeslagen, gehasht met `MD5` of `SHA-256` (volgens de WP-standaarden).
- **IP-beperking:** specifieke API-sleutels kun je zo beperken dat ze alleen verzoeken van opgegeven IP-adressen accepteren.

---

## 🛠️ 4. Operationele aanbevelingen

1. **Scheiding van omgevingen:** gebruik altijd verschillende sleutels voor staging- en productieomgevingen.
2. **Minimale rechten:** als een integratie alleen gegevens leest, wijs er dan nooit `read_write`-rechten aan toe.
3. **Direct intrekken:** bij een vermoedelijk lek moet je de betreffende sleutel met één klik intrekken in het beheerpaneel.

## Samenvatting van deze sectie
- `APIKeyManager` is het hart van alle REST-beveiliging.
- Sleutels worden nooit als leesbare tekst opgeslagen of gedeeld.
- Periodieke rotatie en IP-beperking gelden als best practices.

## Wijzigingslog
| Datum | Versie | Opmerking |
|---|---|---|
| 23.04.2026 | 4.27.2 | Engelse vertaling toegevoegd. |
| 19.03.2026 | 4.21.2 | Details over de levenscyclus van sleutels, de overgangsperiode en IP-beperking toegevoegd. |
