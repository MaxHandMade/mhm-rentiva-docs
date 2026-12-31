---
id: technical-architecture
title: "Architettura dei moduli di MHM Rentiva"
sidebar_label: "Architettura dei moduli"
sidebar_position: 4
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Scopo
Questo documento riunisce, come riferimento tecnico, i confini di responsabilità, il flusso dei dati e la gerarchia delle dipendenze tra i servizi dei moduli di MHM Rentiva.
:::

# 🧱 Architettura dei moduli di MHM Rentiva

MHM Rentiva è costruito secondo un approccio **"Modular Monolith"**. Ogni modulo è progettato come un "Service" o "Manager" autonomo, ma l'intero sistema è coordinato tramite la classe radice `MHMRentiva\Plugin` (Service Graph).

## 🚀 Service Graph e bootstrap

Per garantire prestazioni e prevedibilità, il plugin segue un ordine rigoroso di inizializzazione dei servizi. Il metodo `Plugin::initialize_services()` gestisce questa gerarchia.

### 📊 Gerarchia tra i moduli

```mermaid
graph TD
    A[Plugin::bootstrap] --> B[Core Services]
    B --> C[Post Types & Taxonomy]
    C --> D[Admin Services]
    C --> E[Frontend Services]
    D --> F[Financial Services]
    E --> G[Booking & Layout]
    F --> H[Vendor & Payout]
```

---

## 📂 Categorie di moduli e responsabilità

| Categoria | Namespace | Responsabilità |
| :--- | :--- | :--- |
| **Core** | `MHMRentiva\Core` | Database (migrazioni), sicurezza (governance), controlli della licenza (licensing). |
| **Admin** | `MHMRentiva\Admin` | Interfacce di amministrazione, tabelle elenco (ListTables), pagine delle impostazioni. |
| **Financial** | `MHMRentiva\Core\Financial` | Voci del registro contabile (Ledger), politiche di commissione, gestione dei pagamenti ai venditori. |
| **Layout** | `MHMRentiva\Layout` | Validazione del manifest, importazione atomica, gestione dei design token. |
| **API** | `MHMRentiva\Api` | Endpoint REST API, gestori webhook e output JSON. |

---

## 🛠️ Principi architetturali fondamentali

### 1. Singleton e accesso statico
Le classi core (ad es. `Plugin.php`) utilizzano il pattern Singleton. Questo impedisce che i servizi vengano inizializzati più di una volta per richiesta, ottimizzando l'uso della memoria.

### 2. Dependency Injection (accoppiamento debole)
I moduli non sono strettamente accoppiati tra loro. L'esecuzione o meno di un modulo viene determinata dinamicamente tramite i controlli `is_class_available()` e il controllo della licenza.

### 3. Architettura event-driven (hook)
Il sistema è estensibile tramite l'ecosistema di `add_action` e `add_filter` di WordPress. Ad esempio, quando una prenotazione viene completata (`mhmrentiva_booking_completed`), i record finanziari (Ledger) vengono attivati automaticamente.

---

## 🛡️ Sicurezza e conformità

Ogni modulo deve rispettare questi protocolli di sicurezza:
- **Sanitizzazione:** tutti gli input vengono ripuliti tramite classi helper come `Sanitizer::text_field_safe()`.
- **Nonce e capability:** i controlli `current_user_can()` e `check_admin_referer()` sono standard per ogni richiesta lato amministrazione.
- **Log di audit:** ogni operazione finanziaria o architetturale critica viene registrata tramite `AdvancedLogger`.

## Riepilogo della sezione
- Il sistema è costruito su un grafo basato sui servizi (Service Graph).
- Il modulo **Core** è la base, al livello più basso, che sostiene l'intero sistema.
- La comunicazione tra i moduli avviene tramite hook (event-driven) o chiamate a servizi centrali.

## Registro delle modifiche
| Data | Versione | Nota |
|---|---|---|
| 23.04.2026 | 4.27.2 | Documentazione tradotta in inglese. |
| 19.03.2026 | 4.21.2 | Pagina aggiornata con i dettagli su Service Graph e Modular Monolith. |
