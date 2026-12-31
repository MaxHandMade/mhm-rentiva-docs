---
id: maintenance
title: "Manutenzione e pulizia del database"
sidebar_label: "Pulizia del database"
sidebar_position: 14
slug: /core-configuration/maintenance
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

Rimuovere periodicamente i dati non necessari e ottimizzare le tabelle del database è fondamentale per le prestazioni del sistema nel lungo periodo. Queste operazioni si gestiscono dalla scheda **MHM Rentiva > Impostazioni > Pulizia del database**.

---

## 🧹 Strumenti di pulizia del database

Il pannello ha sei pulsanti che puoi eseguire con un solo clic:

1.  **Analizza database:** analizza il database e compila il **Report pulizia database** qui sotto (il pulsante diventa poi *Analizza integrità*).
2.  **Pulisci meta orfani:** rimuove i metadati lasciati da veicoli o prenotazioni eliminati.
3.  **Pulisci transient scaduti:** elimina i dati di sistema temporanei (transient) scaduti.
4.  **Ottimizza autoload:** ottimizza le opzioni `autoload` che WordPress carica a ogni richiesta, migliorando la velocità.
5.  **Ottimizza tabelle:** recupera lo spazio in eccesso (overhead) nelle tabelle MySQL e aggiorna gli indici.
6.  **Svuota log vecchi:** elimina definitivamente i log e le voci della coda più vecchi di 30 giorni.

Le **meta key non valide** si puliscono direttamente dal report: dopo un'analisi, la riga *Meta key non valide* mostra un pulsante **Pulisci** quando c'è qualcosa da rimuovere. Dalla versione 6.1.5 questa pulizia non tocca le chiavi sotto `_mhmcs_`: appartengono a MHM Currency Switcher (i prezzi fissi di ogni prodotto e, dove gli ordini sono memorizzati come post, la valuta e il tasso di cambio registrati su ciascun ordine), non a MHM Rentiva.

:::info Nessun backup, nessuna eliminazione (6.1.5)
Le pulizie di meta non validi, meta orfani e vecchi log copiano prima in una tabella di backup ciò che stanno per rimuovere. Se quella tabella di backup non può essere creata o riempita, la pulizia **non elimina nulla**, ti spiega il motivo e rimuove la tabella di backup che non è riuscita a riempire. I backup creati da ogni esecuzione sono elencati in **Backup incrementali della pulizia**.
:::

---

### 🖼️ IMMAGINE: PANNELLO DI PULIZIA DEL DATABASE
*(Scheda Impostazioni > Pulizia del database e tabella del report di pulizia)*

---

## 💾 Istantanea del sistema (backup)

Prima di eseguire qualsiasi operazione critica, puoi fare un backup completo di tutti i tuoi dati di noleggio (veicoli, definizioni, prenotazioni).

- **Archiviazione sicura:** i backup sono conservati in una directory protetta senza accesso web pubblico.
- **Ripristino (rollback):** se si verifica un errore, puoi tornare a uno stato precedente con un solo clic dall'elenco "Backup incrementali della pulizia".

:::caution Avviso critico
Le operazioni di pulizia non possono essere annullate. Crea sempre una copia del tuo sistema con il pulsante **"Crea istantanea"** prima di procedere.
:::

---

## 📊 Report pulizia database

Dopo un'operazione, il sistema fornisce un report dettagliato che mostra quanti dati (per numero e dimensione) sono stati puliti in ciascuna categoria.

### Monitoraggio delle tabelle personalizzate
Da questa schermata puoi monitorare in tempo reale il numero di righe e la dimensione su disco delle tabelle specifiche del plugin, come `payment_log`, `transfer_routes` e `message_logs`.

---

## Disinstallazione e pulizia delle tabelle

Quando il plugin viene rimosso completamente (eliminato), il programma di disinstallazione elimina i suoi contenuti ed elimina le sue tabelle.

**Contenuti che elimina.** Veicoli, prenotazioni, servizi aggiuntivi, messaggi di contatto e i due tipi di log sono post di WordPress, non tabelle, e vengono eliminati come post: `mhmrentiva_vehicle`, `mhmrentiva_booking`, `mhmrentiva_addon`, `mhmrentiva_contact`, `mhmrentiva_app_log`, `mhmrentiva_email_log`. Vengono eliminati insieme a questi anche i record che usano ancora i post type precedenti alla 6.0.0 `vehicle` e `vehicle_booking`.

**Tabelle che elimina.**

- Coda e report: `mhmrentiva_queue`, `mhmrentiva_report_queue`, `mhmrentiva_notification_queue`
- Valutazioni: `mhmrentiva_ratings`
- Registri dei pagamenti: `mhmrentiva_payment_log`
- Sessioni: `mhmrentiva_sessions`
- Log dei messaggi: `mhmrentiva_message_logs`
- Gestione multisito: `mhmrentiva_tenants`, `mhmrentiva_usage_metrics`
- Copie di ripristino: `mhmrentiva_backup_records`
- Località di transfer: `rentiva_transfer_locations` (+ legacy `mhm_rentiva_transfer_locations`)
- Percorsi di transfer: `rentiva_transfer_routes` (+ legacy `mhm_rentiva_transfer_routes`)

Vengono eliminate anche le grafie di questi nomi precedenti alla 6.0.0, e tutto ciò che rimane con il prefisso di tabella proprio del plugin `mhmrentiva_` viene rimosso subito dopo.

:::info Le sei tabelle dell'add-on NON vengono eliminate
Il registro delle commissioni, la policy delle commissioni, i report dei venditori, i job in background, la traccia di audit dei pagamenti ai venditori e il registro delle chiavi appartengono all'add-on a pagamento, e la rimozione di Lite li lascia intatti. Contengono uno storico finanziario di sola aggiunta, e un sito che rimuove Lite potrebbe essere in procinto di reinstallarlo. Ogni plugin rimuove i propri dati: disinstalla l'add-on per rimuovere quelli.
:::

:::caution
L'operazione di disinstallazione non può essere annullata. I dati di veicoli, prenotazioni e transfer vengono eliminati definitivamente. L'eccezione è una prenotazione che rientra nel periodo di conservazione che hai impostato (vedi [Documenti di noleggio](../03-features-usage/rental-documents.md)): viene conservata con i suoi registri, e il report di disinstallazione ti indica quante ne sono state conservate.

**Gli account dei clienti restano.** I clienti sono utenti di WordPress, e il programma di disinstallazione non elimina gli utenti né i dati dei loro profili, ma solo le prenotazioni che vi facevano riferimento.
:::

---

## Gestione della cache

La cache di sistema si gestisce dalla sezione a fisarmonica **Cache** nella scheda **In manutenzione**. Questa sezione è generata da `MaintenanceSettings::render_group_cache()` e fornisce un unico punto di controllo (il problema della doppia visualizzazione è stato risolto nella v4.22.1).

---

### Riepilogo della sezione
- Esegui una **pulizia periodica** per evitare che il database si appesantisca.
- Il sistema di **istantanee** fornisce una rete di sicurezza prima di ogni operazione.
- I log possono essere configurati per essere puliti automaticamente dopo 30 giorni.

### Registro delle modifiche
| Data | Versione | Nota |
| :--- | :--- | :--- |
| 17.09.2026 | 6.1.5 | Le etichette degli strumenti corrispondono alla schermata; documentati la pulizia dei meta non validi, le chiavi di Currency Switcher e la regola nessun backup, nessuna eliminazione. |
| 23.04.2026 | 4.27.2 | Aggiunta la traduzione inglese. |
| 27.03.2026 | 4.22.1 | Aggiunte 5 tabelle mancanti al programma di disinstallazione. Sezione Cache documentata come unico punto di visualizzazione. |
| 19.03.2026 | 4.21.2 | Aggiunti dettagli sulla pulizia del database e sui backup. |
