---
id: financial-commission-policy
title: "Sistema di commissioni e policy"
sidebar_label: "Commissioni e policy"
sidebar_position: 5
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Funzionalità Pro
Questa pagina documenta una funzionalità dell'add-on **MHM Rentiva Pro**. Non fa parte dell'edizione gratuita
Lite su WordPress.org e richiede Pro installato insieme a Lite e una licenza valida.
Consulta [Edizioni — Lite vs Pro](/docs/) per la suddivisione completa, oppure ottieni Pro su [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Scopo
Questa pagina documenta come vengono determinate le aliquote di commissione, come funzionano le policy con versioni (`PolicyService`) e come operano gli incentivi basati sulle prestazioni (`TierService`).
:::

# 🏷️ Sistema di commissioni e policy

MHM Rentiva utilizza una **gerarchia di risoluzione delle commissioni** deterministica e a più livelli per calcolare le aliquote di commissione. Il sistema supporta sia regole globali sia accordi commerciali personalizzati (override).

## 📉 Gerarchia di risoluzione

`CommissionResolver` determina quale aliquota si applica a una prenotazione attraverso un controllo su 4 livelli, dal più specifico al più generale:

| Priorità | Livello | Meta / Origine | Descrizione |
| :--- | :--- | :--- | :--- |
| **1** | **Override del veicolo** | `_mhmrentiva_vendor_commission_rate` | Se un'aliquota specifica è assegnata al veicolo stesso, questa ha la priorità più alta. |
| **2** | **Override del venditore** | `_mhmrentiva_vendor_commission_rate` | Se un'aliquota specifica è assegnata all'utente venditore (e non esiste un override del veicolo), si applica questa. |
| **3** | **Incentivo di fascia** | `TierService` | Uno sconto aggiuntivo viene applicato sopra l'aliquota globale in base alle prestazioni del venditore negli ultimi 30 giorni. |
| **4** | **Policy globale** | `CommissionPolicy` | Se nessun'altra regola corrisponde, viene applicata l'aliquota della policy predefinita del sistema. |

---

## 🌳 Albero decisionale della risoluzione delle commissioni

```mermaid
graph TD
    Start[Commission Calculation Started] --> V{Vehicle Override exists?}
    V -- Yes --> VR[Rate = Vehicle Rate]
    V -- No --> Vend{Vendor Override exists?}
    
    Vend -- Yes --> VendR[Rate = Vendor Rate]
    Vend -- No --> Tier{Eligible for Tier System?}
    
    Tier -- Yes --> TierR[Rate = Policy - Tier Discount]
    Tier -- No --> GP[Rate = Global Policy Rate]
    
    VR --> Result[CommissionResult]
    VendR --> Result
    TierR --> Result
    GP --> Result
```

---

## 📜 Versioni delle policy e audit

Ogni aliquota di commissione nel sistema è legata a un oggetto **Policy** (`MHMRentiva\Core\Financial\CommissionPolicy`).

- **Hash immutabile:** a ogni modifica della policy viene generato un `version_hash` univoco.
- **Coerenza dell'audit:** quando viene creata una voce nel Ledger, il `policy_id` e il `version_hash` correnti vengono registrati sul record. Questo dimostra perché è stata usata una determinata aliquota anche a distanza di 2 anni.
- **Risoluzione basata sul tempo:** il metodo `PolicyService::resolve_policy_at()` trova la policy che era attiva nel momento in cui è stata creata la prenotazione. Gli aggiornamenti retroattivi non compromettono i vecchi record.

---

## 💎 Sistema di fasce e incentivi

`TierService` è pensato per premiare i venditori con un elevato volume di vendite:
- **Controllo dei ricavi netti:** calcolato sul saldo "Liquidato" degli ultimi 30 giorni.
- **Sconto additivo:** lo sconto di fascia si applica solo sopra la **policy globale**. I venditori con un accordo personalizzato (override) non possono beneficiare anche dello sconto di fascia.

## Riepilogo della sezione
- Ordine di risoluzione: **Veicolo > Venditore > Fascia > Globale**.
- Tutte le decisioni si basano su policy **deterministiche** e **con versioni**.
- A ogni calcolo viene acquisita un'istantanea della policy per l'audit finanziario.

## Registro delle modifiche
| Data | Versione | Nota |
|---|---|---|
| 23.04.2026 | 4.27.2 | Aggiunta la traduzione inglese. |
| 19.03.2026 | 4.21.2 | Pagina aggiornata con la gerarchia a 4 livelli e la logica dello sconto di fascia. |
