---
id: transfer-module-architecture
title: "Architettura dei transfer di MHM Rentiva"
sidebar_label: "Architettura transfer"
sidebar_position: 5
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Funzionalità Pro
Questa pagina documenta una funzionalità dell'add-on **MHM Rentiva Pro**. Non fa parte dell'edizione gratuita
Lite su WordPress.org e richiede Pro installato insieme a Lite, oltre a una licenza valida.
Consulta [Edizioni — Lite vs Pro](/docs/) per la suddivisione completa, oppure ottieni Pro su [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Scopo
Questa pagina illustra le classi principali del modulo Transfer, il motore di prezzi basato sui percorsi e il flusso dei dati.
:::

# 🚕 Architettura dei transfer di MHM Rentiva

Il modulo Transfer è un sottosistema basato su un motore di ricerca e di prezzi "Tempo + Luogo", distinto dal modulo di noleggio veicoli.

## 🛠️ Componenti principali (mappa delle classi)

Le operazioni di transfer sono gestite dalle seguenti classi principali:

| Classe | Ruolo |
| :--- | :--- |
| `TransferSearchEngine` | Il motore principale che applica il filtraggio dei veicoli in base al percorso, i prezzi dei venditori e i filtri sul punteggio bagagli. |
| `LocationProvider` | Servizio di interrogazione delle località; supporta il filtraggio per città tramite il metodo `get_by_city()`. |
| `TransferShortcodes` | Gestisce i moduli di ricerca e gli elenchi dei risultati nel frontend (`[rentiva_transfer_search]`). |
| `TransferCartIntegration` | Integra il servizio di transfer selezionato nel carrello di WooCommerce. |
| `TransferBookingHandler` | Salva i dettagli del transfer (ID percorso, km, durata) nella prenotazione dopo il checkout. |

---

## 🔄 Flusso dei dati e processo di ricerca

Quando viene eseguita una ricerca di transfer, il sistema segue questi passaggi:

```mermaid
sequenceDiagram
    participant U as User
    participant S as TransferSearchEngine
    participant R as DB: Transfer Routes
    participant V as DB: Vehicle Meta
    
    U->>S: Search (Origin, Dest, Pax, Luggage)
    S->>R: Fetch Route Info (KM, Duration, Price type)
    R-->>S: Route Data
    S->>V: Filter Eligible Vehicles (Pax >= N, Luggage Score)
    V-->>S: Vehicle List
    S->>S: Conflict Check (Overlap Check)
    S-->>U: Priced Results
```

---

## 🔍 Logica di prezzo e capacità

### 1. Prezzi basati sul percorso
I prezzi dei transfer vengono calcolati in base alle regole della tabella `wp_rentiva_transfer_routes`:
- **Fisso:** il valore `base_price` definito viene applicato direttamente.
- **Distanza:** viene utilizzata la formula `base_price * distance_km`. Facoltativamente, è possibile aggiungere un minimo `min_price`.
- **Moltiplicatore:** un moltiplicatore per veicolo (`_mhmrentiva_transfer_price_multiplier`) consente aumenti di prezzo automatici per i veicoli VIP.

### 1a. Prezzi dei venditori (v4.23.0)
Nell'integrazione con il marketplace dei venditori, i prezzi funzionano come segue:
- L'amministratore imposta un intervallo `min_price` e `max_price` per ogni percorso.
- Il venditore assegna un prezzo basato sul percorso al proprio veicolo (meta JSON `_mhmrentiva_transfer_route_prices`).
- `TransferSearchEngine` verifica prima il prezzo del venditore; se assente, ricorre al valore `base_price` del percorso.
- Se il prezzo del venditore è al di fuori dell'intervallo dell'amministratore, viene considerato non valido.

### 2. Calcolo del punteggio bagagli
Il sistema calcola la capacità bagagli di un veicolo utilizzando il seguente modello matematico:
`Luggage Score = (Small Bags * 1) + (Large Bags * 2.5)`
Durante la ricerca, se il carico di bagagli richiesto supera il valore `_mhmrentiva_transfer_max_luggage_score` del veicolo, il veicolo viene escluso.

---

## 🛡️ Hook e azioni critici

- **Ricerca AJAX:** `mhmrentiva_transfer_search_results` — Restituisce i risultati della ricerca.
- **Aggiunta al carrello:** `rentiva_transfer_add_to_cart` — Invia i dati del transfer con i campi meta al carrello.
- **Creazione dell'ordine:** `woocommerce_checkout_create_order_line_item` — Converte i dettagli del percorso in un record d'ordine permanente.

## Filtraggio per città (v4.23.0)

Il metodo `LocationProvider::get_by_city()` interroga le località nella città in cui è registrato il venditore. Questa struttura viene utilizzata come segue:

1. Nel modulo di invio dei veicoli del venditore (`VehicleSubmit.php`) vengono mostrate solo le località e i percorsi della città del venditore.
2. Nel pannello di amministrazione, `VehicleTransferMetaBox` mostra le informazioni sulla città del venditore.

---

## Struttura dei meta del veicolo

Il modulo Transfer utilizza le seguenti chiavi meta:

| Chiave meta | Tipo | Descrizione |
|---|---|---|
| `_mhmrentiva_transfer_locations` | array | ID delle località servite dal veicolo |
| `_mhmrentiva_transfer_routes` | array | ID dei percorsi serviti dal veicolo |
| `_mhmrentiva_transfer_route_prices` | JSON | Prezzi dei venditori basati sul percorso (`{route_id: price}`) |

---

## Riepilogo della sezione
- Il modulo Transfer è un motore di prezzi indipendente basato sui percorsi.
- **Prezzi dei venditori:** l'amministratore imposta l'intervallo `min_price`/`max_price`; i venditori impostano il proprio prezzo.
- **Filtraggio per città:** con `LocationProvider::get_by_city()`, i venditori vedono solo i percorsi della propria città.
- **Punteggio bagagli** e **Capacità passeggeri** sono i filtri di dati più critici.
- I conflitti di prenotazione vengono verificati tramite `Util::has_overlap()`, condiviso con il sistema principale.

## Registro delle modifiche
| Data | Versione | Nota |
|---|---|---|
| 23.04.2026 | 4.27.2 | Aggiunta la traduzione inglese. |
| 27.03.2026 | 4.23.0 | Aggiunti prezzi dei venditori, `LocationProvider::get_by_city()`, filtraggio per città e chiavi meta del veicolo. |
| 19.03.2026 | 4.21.2 | Architettura dei transfer aggiornata con i dettagli sui prezzi basati sui percorsi e sulla gestione dei bagagli. |
