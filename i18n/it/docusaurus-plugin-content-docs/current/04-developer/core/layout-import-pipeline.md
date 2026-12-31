---
id: layout-import-pipeline
title: "Pipeline di importazione dei layout"
sidebar_label: "Pipeline layout"
sidebar_position: 3
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Scopo
Questa pagina spiega come vengono importati nel sistema i manifest di design (JSON), le fasi di validazione e il processo di importazione atomica.
:::

# 🏗️ Pipeline di importazione dei layout

MHM Rentiva utilizza un sistema di design indipendente dal tema. Questo sistema funziona elaborando file JSON chiamati **Layout Manifest**. Il processo attraversa una pipeline di validazione a più livelli per evitare che un design difettoso comprometta il sistema.

## 🛠️ Componenti principali

Il sistema è coordinato tramite le seguenti classi:

| Componente | Ruolo |
| :--- | :--- |
| `BlueprintValidator` | Verifica la correttezza strutturale e logica del file JSON del manifest. |
| `AtomicImporter` | Applica le modifiche all'interno di un'unica transazione del database. |
| `ContractRules` | Definisce le regole rigorose che il design deve rispettare (ad es. il divieto delle classi Tailwind). |
| `LayoutRollbackService` | Riporta il sistema al design stabile precedente in caso di errore. |

---

## 🔄 Flusso di lavoro (sequenza della pipeline)

Quando viene caricato un file di design, questo attraversa le seguenti fasi:

```mermaid
graph TD
    A[Load JSON Manifest] --> B{BlueprintValidator}
    B -- Invalid --> C[Report Error & Stop]
    B -- Valid --> D{ContractRules Check}
    D -- Forbidden Pattern Found --> E[Security Rejection]
    D -- Clean --> F[Start AtomicImporter]
    F --> G[Update Site Settings & Tokens]
    G --> H[Build Page Compositions]
    H --> I[Success: New Design Live]
```

---

## 🛡️ Regole di sicurezza e validazione

### 1. Validazione strutturale (`BlueprintValidator`)
Nel file manifest devono essere presenti le seguenti chiavi radice:
- `version`: versione del manifest (supportata la v1.x).
- `pages`: design delle pagine e definizioni degli slug.
- `tokens`: variabili di colore, tipografia e spaziatura.
- `components`: elenco dei componenti utilizzati.

### 2. Scansione dei pattern vietati (`ContractRules`)
L'architettura attuale vieta l'uso di classi **Tailwind CSS** o di definizioni di stile inline pesanti all'interno dei manifest, per prevenire fuoriuscite di CSS e problemi di prestazioni. Quando `BlueprintValidator` rileva questi pattern, interrompe automaticamente l'operazione.

---

## 💾 Operazioni atomiche e rollback

L'operazione di importazione funziona secondo il principio **atomico** (tutto o niente).
- Se si verifica un errore alla pagina 9 di un manifest di 10 pagine, anche le 8 pagine già aggiornate vengono riportate al loro stato precedente.
- Questo è gestito da `LayoutRollbackService` e preserva l'integrità del database.

---

## 🛠️ Note per gli sviluppatori

- **Versione del manifest:** attualmente sono supportati solo i design basati su `1.0.0`.
- **Cache:** dopo un'importazione riuscita, l'Object Cache della piattaforma (Redis/Memcached) viene svuotata automaticamente.
- **Log:** tutte le operazioni di importazione possono essere monitorate tramite `AdvancedLogger` attraverso il canale `layout_ingestion`.

## Riepilogo della sezione
- La pipeline opera secondo il principio **"Prima valida, poi scrivi"**.
- Gli errori di design vengono rilevati al momento dell'importazione, non in fase di esecuzione.
- In caso di errore, il sistema torna automaticamente alla versione stabile precedente.

## Registro delle modifiche
| Data | Versione | Nota |
|---|---|---|
| 23.04.2026 | 4.27.2 | Aggiunta la traduzione inglese. |
| 19.03.2026 | 4.21.2 | Pagina normalizzata secondo l'architettura v1.9 e le regole attuali del validatore. |
