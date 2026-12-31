---
id: audit-crypto-and-export-integrity
title: "Crittografia di audit e integrità delle esportazioni"
sidebar_label: "Crittografia e integrità"
sidebar_position: 2
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Funzionalità Pro
Questa pagina documenta una funzionalità dell'add-on **MHM Rentiva Pro**. Non fa parte dell'edizione gratuita
Lite su WordPress.org e richiede Pro installato insieme a Lite, oltre a una licenza valida.
Consulta [Edizioni — Lite vs Pro](/docs/) per la suddivisione completa, oppure ottieni Pro su [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Scopo
Questa pagina descrive i modelli di firma digitale, gestione delle chiavi e integrità dei dati (Hash-Chain) utilizzati nei processi di audit finanziario.
:::

# 🔐 Crittografia di audit e integrità

MHM Rentiva utilizza standard crittografici di livello militare per garantire che i report finanziari e i dati esportati non siano stati manomessi.

## 🛠️ Componenti tecnici

Il livello di sicurezza crittografica è gestito dai seguenti servizi:

| Servizio | Responsabilità | Algoritmo |
| :--- | :--- | :--- |
| `ExportSignatureService` | Firma i file esportati (CSV/JSON). | **Ed25519** (Detached) |
| `KeyPairManager` | Gestisce le coppie di chiavi di sistema (privata/pubblica). | Basato su **Libsodium** |
| `HashChainService` | Collega gli eventi finanziari in una sequenza concatenata. | **SHA-256** |

---

## ⚡ Modello Hash-Chain (catena di integrità)

Ogni transazione finanziaria viene registrata facendo riferimento al valore hash della transazione precedente. Questa struttura garantisce che, se anche una sola riga del database viene alterata, la catena si spezza e la manipolazione viene rilevata immediatamente.

```mermaid
graph LR
    subgraph "Hash Chain Workflow"
    A[Transaction 1 <br/> Hash: 0000...] --> B[Transaction 2 <br/> Prev: Hash1 <br/> Hash: ABC...]
    B --> C[Transaction 3 <br/> Prev: Hash2 <br/> Hash: XYZ...]
    C --> D[Action: Chain Verification]
    end
```

---

## 🖋️ Flusso di firma dei file (Ed25519)

Quando viene generato un report di audit (Audit Export), viene eseguito il seguente processo:

1.  **Preparazione del payload:** i dati vengono prodotti in formato CSV o JSON.
2.  **Generazione dell'hash esadecimale:** il contenuto del file viene sottoposto ad hash tramite `SHA-256` (File Hash).
3.  **Firma digitale:** questo digest viene firmato con la `Private Key` attiva del sistema utilizzando l'algoritmo Ed25519.
4.  **Chiave di verifica:** la `Key ID` viene inclusa nel pacchetto di esportazione insieme alla firma.

:::important Verifica
Per verificare la firma è necessaria solo la `Public Key`. Ciò consente al revisore che riceve i dati di dimostrare che provengono dal sistema MHM Rentiva e che non sono stati alterati durante il trasferimento.
:::

---

## 🔑 Gestione delle chiavi

- **Generazione silenziosa:** le chiavi vengono generate alla prima installazione oppure manualmente tramite `KeyPairManager`.
- **Archiviazione sicura:** la `Private Key` viene salvata crittografata nel database oppure può essere letta da una variabile d'ambiente (Env).
- **Rotazione:** si consiglia una rotazione periodica delle chiavi; le chiavi vecchie devono essere spostate nello stato "Archivio".

## Riepilogo della sezione
- Il sistema utilizza **Ed25519** per una firma sicura e ad alte prestazioni.
- La struttura **Hash-Chain** rende impossibile la manipolazione retroattiva dei dati.
- I dati finanziari sono protetti sia nel database sia durante l'esportazione.

## Registro delle modifiche
| Data | Versione | Nota |
|---|---|---|
| 23.04.2026 | 4.27.2 | Aggiunta la traduzione inglese. |
| 19.03.2026 | 4.21.2 | Pagina aggiornata con i dettagli dell'architettura Ed25519 e Hash-Chain. |
