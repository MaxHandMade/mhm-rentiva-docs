---
id: post-types
title: "Custom Post Type"
sidebar_label: "Custom Post Type"
sidebar_position: 10
---

![Versione](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Documentazione](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Aggiornato](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Scopo
MHM Rentiva estende le tabelle standard di WordPress con un'architettura basata su Custom Post Type (CPT) per gestire una logica di business complessa.
:::

# 🗄️ Custom Post Type

Il plugin memorizza i dati in due gruppi principali: "Operativi" (Veicoli/Prenotazioni) e "Sistema" (Liquidazioni/Log).

---

## 💰 1. Post type finanziari

### `mhmrentiva_payout` (Richieste di pagamento al venditore)
Gestisce le richieste di pagamento dei venditori all'interno del flusso di lavoro Model B.
- **Utilizzo:** contiene gli stati del flusso di lavoro esterni al registro contabile (In attesa, Approvato, In elaborazione).
- **Sicurezza:** solo gli utenti con la capacità `manage_options` o `rentiva_financial_manager` possono visualizzare questi record.
- **Relazione:** ogni record di pagamento al venditore è collegato alle righe `mhmrentiva_ledger` nel database tramite il Transaction ID.

---

## 💬 2. Post type di comunicazione

### `mhmrentiva_message` (Messaggi)
Gestisce il traffico di messaggi tra clienti, venditori e amministratori.
- **Gestione delle conversazioni:** raggruppa i messaggi tramite la meta key `_mhmrentiva_thread_id`.
- **Supporto UUID:** gli ID delle conversazioni supportano sia il formato intero sia il formato UUID (stringa).
- **Visibilità:** nascosto dal menu di amministrazione standard; gestito tramite un'interfaccia di messaggistica dedicata.

---

## 🪵 3. Post type di sistema e di audit

### `mhmrentiva_app_log` (Log dell'applicazione)
Memorizza gli errori di sistema, le chiamate API critiche e le tracce di audit.
- **Pulizia automatica (conservazione):** la routine `LogRetention::purge()` elimina per impostazione predefinita i record più vecchi di 30 giorni e viene eseguita ogni giorno.
- **Categorie:** registra i log con livelli di gravità Error, Info e Critical.

---

## 4. Post type operativi

Il plugin lavora con i seguenti CPT:
- **`mhmrentiva_vehicle`:** parco veicoli a noleggio.
- **`mhmrentiva_booking`:** record delle prenotazioni e calendario.
- **`mhmrentiva_addon`:** servizi aggiuntivi per i veicoli (seggiolino per bambini, GPS, assicurazione, ecc.).

---

### Meta del record di prenotazione dalla versione 6.6.0

I documenti di prenotazione, il blocco di conservazione e la finestra di pagamento memorizzano queste meta key su un post `mhmrentiva_booking`. Leggi i documenti tramite le classi del plugin anziché dalle righe grezze: un documento è un involucro JSON canonico e sigillato con un hash sha256.

| Meta key | Contenuto |
| :--- | :--- |
| `_mhmrentiva_legal_doc` | Un documento sigillato per riga (contratto di noleggio, addendum, verbale di consegna o di riconsegna): involucro JSON e hash sha256. Una correzione è una nuova riga; quella corretta rimane. Non modificabile. |
| `_mhmrentiva_legal_delivery` | Una riga per ogni invio di un documento al noleggiatore (e-mail, copia stampata, fallito, modalità di test). |
| `_mhmrentiva_handover_pickup_delivered_at` | Quando il noleggiatore ha ricevuto per la prima volta un verbale di consegna. |
| `_mhmrentiva_handover_return_delivered_at` | Quando il noleggiatore ha ricevuto per la prima volta un verbale di riconsegna. |
| `_mhmrentiva_agreement_seal_failed` | Una sigillatura fallita del contratto di noleggio accettato: quando e il codice di errore. Viene cancellato da una sigillatura riuscita. |
| `_mhmrentiva_prepayment_notice` | Una riga per ogni visualizzazione dell'avviso di pagamento anticipato (dove, versione del testo, importo, valuta, modalità, conferma, se la pagina lo ha effettivamente mostrato). |
| `_mhmrentiva_legal_lock_started_at` | Quando è iniziato il blocco di conservazione sulla prenotazione. |
| `_mhmrentiva_legal_retain_until` | La data fino alla quale la prenotazione viene conservata (il periodo di conservazione che hai impostato, calcolato dall'ultimo documento). |
| `_mhmrentiva_legal_unlock` | Una riga per ogni rimozione del blocco: amministratore, ora e motivo. |
| `_mhmrentiva_privacy_retained_at` | Quando una cancellazione dei dati personali ha conservato per l'ultima volta la prenotazione, così un'esecuzione su molte prenotazioni conservate va avanti. |
| `_mhmrentiva_payment_window_minutes` | La finestra di pagamento con cui è stata effettuata la prenotazione, così una successiva modifica dell'impostazione non la cambia. |

Usa `LegalLock::is_locked( $booking_id )` per verificare se una prenotazione è conservata; il filtro `mhmrentiva_legal_lock_allows_delete` può rilasciarne una. Consulta [Hook e filtri](./core/hooks-and-filters.md).

---

## 5. Post type del marketplace dei venditori (Pro)

### `mhmrentiva_vendor_app` (Candidature dei venditori)
Gestisce le candidature dei venditori all'interno del marketplace dei venditori.
- **Slug del CPT:** `mhmrentiva_vendor_app` (14 caratteri — conforme al limite di 20 caratteri di WordPress). **NOTA:** NON `mhmrentiva_vendor_application`.
- **Utilizzo:** il processo di onboarding dei venditori (candidatura, approvazione, rifiuto, sospensione) passa attraverso questo CPT.
- **Gestione:** operazioni CRUD tramite `VendorApplicationManager`; transizioni di stato (approvazione/rifiuto/sospensione) tramite `VendorOnboardingController`.
- **Sicurezza:** i dati IBAN sono crittografati con AES-256-CBC (flag `OPENSSL_RAW_DATA`). Se OpenSSL non è disponibile, viene restituita una stringa vuota — il testo in chiaro non viene MAI memorizzato.
- **File:** `src/Admin/Vendor/PostType/VendorApplication.php`

## Riepilogo della sezione
- I CPT sono ottimizzati con `no_found_rows` e con meta query limitate per ridurre il carico sul database.
- I record finanziari (`mhmrentiva_payout`) non vengono mai eliminati direttamente dal database; vengono archiviati tramite cambio di stato.
- I log (`mhmrentiva_app_log`) vengono eliminati regolarmente per migliorare le prestazioni.
- Le candidature dei venditori sono memorizzate nel CPT `mhmrentiva_vendor_app` (14 caratteri, entro il limite di 20 caratteri di WP).

## Registro delle modifiche
| Data | Versione | Nota |
|---|---|---|
| 14.12.2026 | 6.6.0 | Aggiunti i meta del record di prenotazione per i documenti, il blocco di conservazione e la finestra di pagamento. |
| 23.04.2026 | 4.27.2 | Aggiunta la traduzione in inglese. |
| 27.03.2026 | 4.23.0 | Aggiunti i CPT `mhmrentiva_addon` e `mhmrentiva_vendor_app` e i dettagli del marketplace dei venditori. |
| 19.03.2026 | 4.21.2 | Aggiunti i dettagli di `mhmrentiva_payout`, `mhmrentiva_message` e `LogRetention`. |
