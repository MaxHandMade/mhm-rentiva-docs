---
id: financial-data-dictionary
title: "Dizionario dei dati finanziari"
sidebar_label: "Dizionario dati finanziari"
sidebar_position: 6
---

![Versione](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Aggiornato](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Funzionalità Pro
Questa pagina documenta una funzionalità dell'add-on **MHM Rentiva Pro**. Non fa parte dell'edizione gratuita
Lite su WordPress.org e richiede Pro installato insieme a Lite, oltre a una licenza valida.
Consulta [Edizioni — Lite vs Pro](/docs/) per la suddivisione completa, oppure ottieni Pro su [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Scopo
Questa pagina è la documentazione di riferimento standard per tutte le parole chiave, i campi del database e le definizioni tecniche utilizzate nel modulo finanziario di MHM Rentiva.
:::

# 📖 Dizionario dei dati finanziari

Nell'ecosistema MHM Rentiva i dati finanziari sono memorizzati su tre livelli principali: **Impostazioni globali (Options)**, **Informazioni utente (User Meta)** e **Dettagli delle transazioni (Payout/Booking Meta)**.

## ⚙️ Impostazioni globali (Options)
Configurazioni finanziarie valide per l'intero sistema, memorizzate nella tabella `wp_options`:

| Chiave | Tipo | Descrizione |
| :--- | :--- | :--- |
| `mhmrentiva_min_payout_amount` | `float` | Saldo minimo che un venditore deve avere per richiedere un pagamento al venditore. |
| `mhmrentiva_global_payout_freeze` | `bool` | Interruttore di emergenza che blocca tutti i pagamenti ai venditori nell'intero sistema. |
| `mhmrentiva_payout_webhook_secret`| `string` | Chiave segreta con firma HMAC utilizzata per le notifiche dei pagamenti ai venditori. |
| `mhmrentiva_commission_tiers` | `json` | Valori soglia che determinano le percentuali di sconto in base al volume di vendite. |

---

## 👤 Dati finanziari del venditore (User Meta)
Dati memorizzati per ciascun venditore nella tabella `wp_usermeta`:

| Chiave | Tipo | Descrizione |
| :--- | :--- | :--- |
| `_mhmrentiva_vendor_commission_rate` | `float` | Percentuale di commissione fissa definita specificamente per questo venditore (Override). |
| `_mhmrentiva_vendor_payout_freeze` | `bool` | Stato di blocco che impedisce solo a questo venditore di ricevere pagamenti. |
| `_mhmrentiva_vendor_tier_id` | `string` | Il livello di performance a cui appartiene attualmente il venditore. |

---

## 💰 Dati dei pagamenti ai venditori (Post Meta)
Metadati memorizzati nel post type `mhmrentiva_payout`:

| Chiave | Tipo | Descrizione |
| :--- | :--- | :--- |
| `_mhmrentiva_payout_amount` | `float` | Importo netto richiesto o pagato. |
| `_mhmrentiva_payout_status` | `string` | Stato: `pending`, `processing`, `completed`, `rejected`. |
| `_mhmrentiva_payout_external_ref` | `string` | Numero di riferimento della banca o del gateway di pagamento (Stripe, ecc.). |
| `_mhmrentiva_payout_rejection_reason` | `string` | Testo esplicativo inserito per le richieste rifiutate. |

---

## 🔑 Capacità (Capabilities)
Capacità di WordPress necessarie per gestire le operazioni finanziarie:

- **`mhmrentiva_approve_payout`**: permesso di approvare le richieste di pagamento al venditore.
- **`mhmrentiva_freeze_payout`**: permesso di congelare/bloccare i pagamenti ai venditori.
- **`mhmrentiva_view_financial_audit`**: permesso di visualizzare i log di audit e i dettagli del Ledger.

---

## 🔄 Mappa delle relazioni tra i dati

```mermaid
graph LR
    U[User Meta] -- overrides --> P[Policy]
    O[Options] -- defines --> P
    P -- resolves --> C[Commission]
    C -- records --> L[Ledger]
    L -- sums to --> PM[Payout Meta]
```

## Riepilogo della sezione
- Tutte le chiavi finanziarie sono memorizzate con il prefisso `_mhmrentiva_` (meta privati).
- Le operazioni critiche (ad es. `payout_status`) possono essere modificate solo da utenti autorizzati (Capabilities).
- Per i campi della tabella Ledger, consulta la pagina [Modello Ledger](./financial-ledger-model).

## Registro delle modifiche
| Data | Versione | Nota |
|---|---|---|
| 23.04.2026 | 4.27.2 | Aggiunta la traduzione in inglese. |
| 19.03.2026 | 4.21.2 | Pagina aggiornata per riflettere le chiavi Meta e Option attuali del plugin. |
