---
id: license-server-protocols
title: "Licentieserver en beveiligingsprotocollen"
sidebar_label: "Licentieprotocollen"
sidebar_position: 105
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-security_hardened-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Doel
MHM Rentiva verwerkt licentievalidatie en -activering met de externe licentieserver (`https://api.maxhandmade.com/v1`) via een asynchroon protocol met een hoog beveiligingsniveau.
:::

# 🛡️ Licentieserver en beveiligingsprotocollen

Het systeem vereist **HMAC-SHA256**-ondertekening en gegevensversleuteling om manipulatie van licentiesleutels en man-in-the-middle-aanvallen te voorkomen.

---

## 🏗️ 1. Communicatiearchitectuur

De plugin beheert alle licentiebewerkingen via de service `LicenseManager`.

| Criterium | Technisch detail |
| :--- | :--- |
| **Ondertekeningsmethode** | HMAC-SHA256 (Hash-based Message Authentication Code) |
| **Versleuteling** | De gegevensstroom wordt versleuteld via `TLS 1.2/1.3` (HTTPS). |
| **Verificatie** | Tweezijdige handtekeningcontrole met een gedeeld HMAC-geheim (Shared HMAC Secret). |
| **API-sleutel** | `MHMRENTIVA_LICENSE_API_KEY` wordt gebruikt voor identificatie bij de server. |

---

## ✍️ 2. Handtekening genereren

Voor elk verzoek wordt dynamisch een handtekening gegenereerd en via de header `X-MHM-SIGNATURE` meegestuurd.

### A. Canonieke berichtstructuur
Vóór het ondertekenen worden de volgende gegevens aan elkaar gekoppeld om het ruwe bericht te vormen:
1. **HTTP-methode:** (bijv. `POST`)
2. **Canoniek pad:** (bijv. `/v1/licenses/validate`)
3. **Tijdstempel:** (bijv. `1709825400`)
4. **Ruwe body:** De dataset die in JSON-formaat wordt verzonden.

### B. Voorbeeld van PHP-handtekeningcode
```php
$message   = "POST" . "/v1/licenses/validate" . "1709825400" . $raw_body;
$signature = hash_hmac('sha256', $message, $hmac_secret);
```

---

## 📡 3. HTTP-beveiligingsheaders

Aangepaste headers die worden gebruikt om de beveiliging van verzoeken te waarborgen:

- **`X-MHM-API-KEY`:** Identificerende licentie-API-sleutel.
- **`X-MHM-TIMESTAMP`:** Tijdstempel van het verzoek (tolerantie van +/- 300 seconden).
- **`X-MHM-SIGNATURE`:** Digitale handtekening gegenereerd met `HMAC-SHA256`.
- **`X-MHM-SITE-HASH`:** De unieke, eenrichtingsversleutelde identiteit van de site.
- **`X-Environment`:** Modus (`production`, `staging`, `development`).

---

## ⏳ 4. Foutafhandeling en respijtperiode

Als de verbinding met de server wegvalt, wordt de plugin niet direct gedeactiveerd:

1. **Respijtperiode van 7 dagen:** Als de site eerder actief was en er minder dan 7 dagen zijn verstreken sinds de laatste geslaagde controle, behoudt de plugin de status "Actief", ook als er een verbindingsfout optreedt.
2. **Controle in offlinemodus:** Kritieke functies (bijv. het accepteren van betalingen) worden in deze periode niet beperkt, maar als er aan het einde van dag 7 geen geldige verificatie kan worden uitgevoerd, worden de Pro-functies gedeactiveerd.
3. **SSL-verificatie:** Verificatie van het SSL-certificaat is verplicht in productieomgevingen.

## Samenvatting van deze sectie
- Het licentieprotocol beschermt het intellectuele eigendom van de plugin en de integriteit van gebruikersgegevens.
- HMAC-SHA256 garandeert dat er niet met verzoeken is geknoeid (integriteit).
- Het respijtperiodemechanisme zorgt ervoor dat serverstoringen de gebruikerservaring niet beïnvloeden.

## Wijzigingslog
| Datum | Versie | Opmerking |
|---|---|---|
| 23.04.2026 | 4.27.2 | Engelse vertaling toegevoegd. |
| 19.03.2026 | 4.21.2 | HMAC-handtekeningarchitectuur, respijtperiode en regels voor offlinemodus uitgewerkt. |
