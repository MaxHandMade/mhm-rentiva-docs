---
id: audit-crypto-and-export-integrity
title: "Auditcryptografie en exportintegriteit"
sidebar_label: "Auditcrypto & integriteit"
sidebar_position: 2
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Pro-functie
Deze pagina beschrijft een functie van de **MHM Rentiva Pro**-add-on. Deze maakt geen deel uit van de gratis
Lite-editie op WordPress.org en vereist dat Pro naast Lite is geïnstalleerd, plus een geldige licentie.
Zie [Edities — Lite vs Pro](/docs/) voor de volledige verdeling, of haal Pro op [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Doel
Deze pagina beschrijft de modellen voor digitale ondertekening, sleutelbeheer en gegevensintegriteit (hashketen) die in financiële auditprocessen worden gebruikt.
:::

# 🔐 Auditcryptografie en integriteit

MHM Rentiva gebruikt cryptografische standaarden van militair niveau om te garanderen dat er niet met financiële rapporten en geëxporteerde gegevens is geknoeid.

## 🛠️ Technische componenten

De cryptografische beveiligingslaag wordt beheerd door de volgende services:

| Service | Verantwoordelijkheid | Algoritme |
| :--- | :--- | :--- |
| `ExportSignatureService` | Ondertekent geëxporteerde bestanden (CSV/JSON). | **Ed25519** (detached) |
| `KeyPairManager` | Beheert de sleutelparen van het systeem (privé/publiek). | Gebaseerd op **Libsodium** |
| `HashChainService` | Koppelt financiële gebeurtenissen aan elkaar in een geketende reeks. | **SHA-256** |

---

## ⚡ Hashketen-model (integriteitsketen)

Elke financiële transactie wordt vastgelegd met een verwijzing naar de hashwaarde van de vorige transactie. Deze structuur zorgt ervoor dat als er ook maar één rij in de database wordt gewijzigd, de keten breekt en de manipulatie direct wordt gedetecteerd.

```mermaid
graph LR
    subgraph "Hash Chain Workflow"
    A[Transaction 1 <br/> Hash: 0000...] --> B[Transaction 2 <br/> Prev: Hash1 <br/> Hash: ABC...]
    B --> C[Transaction 3 <br/> Prev: Hash2 <br/> Hash: XYZ...]
    C --> D[Action: Chain Verification]
    end
```

---

## 🖋️ Proces voor bestandsondertekening (Ed25519)

Wanneer een auditrapport (audit-export) wordt gegenereerd, wordt het volgende proces uitgevoerd:

1.  **Payload voorbereiden:** De gegevens worden als CSV of JSON aangemaakt.
2.  **Hex-hash genereren:** De bestandsinhoud wordt gehasht met `SHA-256` (bestandshash).
3.  **Digitaal ondertekenen:** Deze digest wordt ondertekend met de actieve `Private Key` van het systeem via het Ed25519-algoritme.
4.  **Verificatiesleutel:** De `Key ID` wordt samen met de handtekening in het exportpakket opgenomen.

:::important Verificatie
Voor het verifiëren van de handtekening is alleen de `Public Key` nodig. Zo kan de auditor die de gegevens ontvangt aantonen dat ze afkomstig zijn uit het MHM Rentiva-systeem en onderweg niet zijn gewijzigd.
:::

---

## 🔑 Sleutelbeheer

- **Stille generatie:** Sleutels worden bij de eerste installatie of handmatig via `KeyPairManager` gegenereerd.
- **Veilige opslag:** De `Private Key` wordt versleuteld in de database opgeslagen of kan uit een omgevingsvariabele (Env) worden gelezen.
- **Rotatie:** Periodieke sleutelrotatie wordt aanbevolen; oude sleutels moeten naar de status "Archief" worden verplaatst.

## Samenvatting van deze sectie
- Het systeem gebruikt **Ed25519** voor snelle, veilige ondertekening.
- De **hashketen**-structuur maakt het onmogelijk om gegevens achteraf te manipuleren.
- Financiële gegevens zijn zowel in de database als tijdens het exporteren beschermd.

## Wijzigingslogboek
| Datum | Versie | Opmerking |
|---|---|---|
| 23.04.2026 | 4.27.2 | Engelse vertaling toegevoegd. |
| 19.03.2026 | 4.21.2 | Pagina bijgewerkt met details over de Ed25519- en hashketenarchitectuur. |
