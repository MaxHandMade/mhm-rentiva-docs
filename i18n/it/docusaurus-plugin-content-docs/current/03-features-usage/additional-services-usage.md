---
id: additional-services-usage
title: "Gestione dei servizi aggiuntivi"
sidebar_label: "Servizi aggiuntivi"
sidebar_position: 9
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-usage_guide-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

I servizi aggiuntivi sono l'area di gestione in cui definisci i prodotti che aggiungono valore extra alle prenotazioni di noleggio dei veicoli (seggiolino per bambini, GPS, assicurazione completa, bagagli al porto, ecc.). Accedi a questa sezione da **MHM Rentiva > Servizi aggiuntivi**.

Questi servizi vengono aggiunti al totale della prenotazione e migliorano l'efficienza operativa.

---

## 🧺 Creare un nuovo servizio aggiuntivo

Quando aggiungi un prodotto o un servizio, vengono configurati i seguenti parametri:

- **Nome del servizio:** il nome che il cliente vede nel carrello (ad es. Seggiolino per bambini).
- **Descrizione:** informazioni dettagliate sul prodotto e sulle sue condizioni d'uso.
- **Prezzi:**
    - **Prezzo giornaliero:** addebitato per ogni giorno di noleggio (ad es. $50 / giorno).
    - **Prezzo fisso:** addebitato una sola volta per prenotazione (ad es. Pacchetto assicurativo $500).
- **Servizio obbligatorio:** se selezionato, il cliente non può completare una prenotazione senza questo servizio (ad es. Assicurazione standard).
- **Quantità massima:** quante unità possono essere selezionate per un singolo veicolo (ad es. massimo 2 seggiolini per bambini). Vale anche per i servizi aggiuntivi del transfer: il selettore del transfer consente al cliente di sceglierne fino a questo numero.

---

### 🖼️ IMMAGINE: GESTIONE DEI SERVIZI AGGIUNTIVI
*(Elenco dei servizi aggiuntivi e impostazioni dei prezzi)*

---

## 🚘 Compatibilità con i veicoli (assegnazione)

Non tutti i servizi possono essere adatti a ogni veicolo.
- **Specifico per veicolo:** puoi definire un servizio bagagli per 8–9 persone esclusivamente per il gruppo "Minibus".
- **Assegnazione globale:** alcuni servizi (ad es. Permesso di espatrio internazionale) vengono applicati automaticamente all'intera flotta.

---

## 🛒 Selezione del cliente e gestione del carrello

Il cliente vede questi servizi come elenco nella pagina di dettaglio del veicolo o nel passaggio del checkout.
- **Calcolo in tempo reale:** quando viene selezionato un servizio aggiuntivo, l'importo totale si aggiorna istantaneamente tramite Ajax.
- **Riepilogo:** i servizi aggiuntivi selezionati vengono elencati voce per voce sia nell'email del cliente sia nel record della prenotazione nel pannello di amministrazione.

---

---

## 🆕 v4.36.0 — Contesto e tipo di prezzo

A partire dalla v4.36.0, ogni servizio aggiuntivo ha due nuovi campi nella schermata di modifica:

### Contesto (tassonomia `mhmrentiva_addon_context`)

Un metabox con pulsanti di opzione nel pannello laterale, con tre opzioni:

| Contesto | Significato |
| :--- | :--- |
| **Solo noleggio** | Mostrato solo nel flusso di prenotazione del noleggio |
| **Solo transfer** | Mostrato solo nel flusso di prenotazione del transfer (selettore modale) |
| **Entrambi** | Mostrato in entrambi i flussi |

(Pro) Sotto il riquadro **Contesti**, la schermata di modifica del servizio aggiuntivo ha anche l'opzione **Seggiolino: in un transfer con bambini è già selezionato**. Quando è attiva, il servizio aggiuntivo risulta già selezionato in un transfer con bambini e il cliente può deselezionarlo. **Nota per il cliente** è il testo mostrato insieme all'opzione; lascialo vuoto per mostrare la nota predefinita sui seggiolini per bambini.

- **Predefinito:** `Rental only` (i servizi aggiuntivi esistenti vengono migrati automaticamente a questo valore durante l'aggiornamento)
- **Dove lo vede il cliente:**
    - Noleggio: le caselle di controllo esistenti nel modulo di prenotazione. Su un telefono, un servizio aggiuntivo con una quantità (un seggiolino per bambini, ad esempio) mantiene il nome su una sola riga e il selettore della quantità passa a una seconda riga quando la riga è stretta.
    - Transfer: un suggerimento "+ N servizi aggiuntivi disponibili" sopra il pulsante "Aggiungi al carrello" in ogni scheda dei risultati di ricerca; facendo clic sul pulsante si apre un selettore modale

La **Nota per il cliente** del seggiolino conserva le barre rovesciate al salvataggio, ad esempio `Isofix\Group 1` rimane come digitato (da Pro 6.8.1).

### Tipo di prezzo (post meta `_mhmrentiva_addon_pricing_type`)

Un campo di selezione nel metabox principale con tre opzioni:

| Tipo | Calcolo | Valido in |
| :--- | :--- | :--- |
| **Per prenotazione (fisso)** | `mhmrentiva_addon_price` (forfettario) | Entrambi i contesti |
| **Al giorno** | `addon_price × rental_days` | Noleggio |
| **Per passeggero** | `addon_price × (adults + children)` | Transfer |

- **Predefinito:** `Per booking (fixed)` (i servizi aggiuntivi esistenti vengono migrati automaticamente)
- **Interfaccia di amministrazione dinamica:** quando cambi l'opzione Contesto, il campo di selezione Tipo di prezzo disattiva le opzioni incompatibili con il suffisso `(incompatible with context)`. Gestito via JS, non serve salvare per vedere l'anteprima.
- **Controllo lato server:** se un aggiramento del JS riesce comunque a salvare una combinazione non valida (ad es. `Rental only` + `Per passenger`), il server riporta il tipo di prezzo a `Per booking` e mostra un avviso di amministrazione.

### Anteprima della finestra modale del transfer

Quando un cliente fa clic su "Aggiungi al carrello" in un risultato di ricerca del transfer ed esiste almeno un servizio aggiuntivo con contesto transfer:

```
┌─ Modal ──────────────────────────────────┐
│ Add-ons for your VIP transfer            │
│ İstanbul Havalimanı ➝ Taksim Ofis        │
├──────────────────────────────────────────┤
│ ☑ Welcome Banner (required)  +30 ₺       │
│ ☐ Child Seat                  +25 ₺      │
│ ☐ VIP Assistant   +15 ₺ × 3 yolcu = 45 ₺ │
├──────────────────────────────────────────┤
│ Vehicle 280 ₺ + add-ons 95 ₺ = 375 ₺     │
│           [ Cancel ]   [ Add to cart ]   │
└──────────────────────────────────────────┘
```

- I servizi aggiuntivi obbligatori compaiono in alto, già selezionati e bloccati.
- Il totale si aggiorna in tempo reale mentre il cliente seleziona o deseleziona le caselle.
- "Annulla" chiude senza inviare nulla; "Aggiungi al carrello" invia la selezione insieme ai dati esistenti del transfer.
- Se non è configurato alcun servizio aggiuntivo con contesto transfer, la finestra modale non viene mostrata e il comportamento esistente di aggiunta diretta rimane invariato.

### Migrazione

Al primo `init` dopo l'aggiornamento alla v4.36.0, a ogni record `vehicle_addon` preesistente viene assegnato automaticamente:
- `addon_context = rental`
- `_mhmrentiva_addon_pricing_type = per_booking`

L'operazione è **idempotente**: una modifica manuale dell'operatore (cambiare il contesto in `transfer` o il tipo di prezzo in `per_day`) non viene mai sovrascritta negli avvii successivi. La migrazione è controllata da un flag di opzione interno.

### Nessun limite ai servizi aggiuntivi

Lite **non ha alcun limite al numero di servizi aggiuntivi**. Pubblicane quanti ne hai bisogno; Pro non cambia questo aspetto.

---

### Riepilogo della sezione
- Offri ricche opzioni di servizio per creare **canali di ricavo aggiuntivi**.
- Copri i tuoi costi con **strategie di prezzo** (giornaliero / fisso / per prenotazione / per passeggero).
- Usa la **presentazione specifica per veicolo** e il **targeting per contesto** per mostrare i servizi aggiuntivi giusti nel flusso giusto.
- I clienti del transfer vedono un **selettore modale** mirato, con totali in tempo reale che tengono conto dei moltiplicatori.

### Registro delle modifiche
| Data | Versione | Nota |
| :--- | :--- | :--- |
| 15.12.2026 | Pro 6.8.1 | La nota del seggiolino conserva le barre rovesciate al salvataggio. |
| 01.12.2026 | 6.5.0 | Layout su telefono di un servizio aggiuntivo con una quantità. |
| 09.11.2026 | 6.3.1 | Correzione: è stata rimossa la nota "Lite è limitato a 4 servizi aggiuntivi pubblicati". Lite non ha alcun limite ai servizi aggiuntivi. |
| 29.04.2026 | 4.36.0 | Aggiunti la tassonomia `mhmrentiva_addon_context` (noleggio / transfer / entrambi) e `_mhmrentiva_addon_pricing_type` (per_booking / per_day / per_passenger). Selettore modale del transfer con totale in tempo reale. Migrazione dei dati idempotente. |
| 19.03.2026 | 4.21.2 | Creata la guida all'uso dei servizi aggiuntivi. |
