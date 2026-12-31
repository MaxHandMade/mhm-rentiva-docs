---
id: vendor-reports
title: "Segnalazioni e ricorsi dei venditori"
sidebar_label: "Segnalazioni venditori"
sidebar_position: 12
slug: /features-usage/vendor-reports
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Funzionalità Pro
Questa pagina documenta una funzionalità dell'add-on **MHM Rentiva Pro**. Non fa parte dell'edizione gratuita
Lite su WordPress.org e richiede Pro installato insieme a Lite, oltre a una licenza valida.
Consulta [Edizioni — Lite vs Pro](/docs/) per la suddivisione completa, oppure acquista Pro su [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info React SPA (dalla v4.40.0)
La pagina di amministrazione Segnalazioni dei venditori è stata migrata a una **React SPA** nella v4.40.0 (Faz 6). I dati vengono recuperati tramite gli endpoint REST `/wp-json/mhm-rentiva/v1/vendor-reports/*`. Componenti: `VendorReportsPage`, `FilterBar`, `ReportTable`, `DetailView`, `ActionForm`, `StatusBadge`. I messaggi flash usano il pattern `window.mhmRentivaVendorReports.flash` (PHP `enqueue_assets()` legge `$_GET['updated']`/`$_GET['error']` prima che `history.replaceState` rimuova i parametri).
:::

Il sistema di segnalazioni dei venditori offre ai venditori un canale strutturato per sottoporre problemi all'amministratore della piattaforma e per contestare le azioni automatiche (come le penali per il ritiro). Una tabella personalizzata, una finestra modale condivisa, una pagina di amministrazione: cinque contesti diversi la attivano. **Richiede una licenza Pro.**

Introdotto nella [v4.35.0](/blog/rentiva-v4.35.0-release).

---

## Che cos'è una segnalazione del venditore?

Una segnalazione del venditore è un messaggio strutturato che un venditore invia a te, l'amministratore. **Non** è un messaggio rivolto ai clienti e **non** è una recensione pubblica. Il sistema supporta cinque contesti:

| Contesto | Utilizzato per | Dove il venditore la avvia (pannello del venditore) |
| :--- | :--- | :--- |
| `booking` | Problemi con i clienti (mancata presentazione, danni, controversie) o una prenotazione che il venditore non può onorare | **Segnala un problema** su una riga della prenotazione e nella pagina **Dettagli** della prenotazione |
| `mhmrentiva_vehicle` | Una modifica a un annuncio che il pannello non consente di effettuare (categoria, prezzo, foto) o un problema con un annuncio in pausa | **Segnala un problema** su una riga dell'annuncio e su una riga in pausa nella cronologia del **Punteggio di fiducia** |
| `vehicle_action` | Motivo indicato durante il ritiro o la messa in pausa: sospende la penale | La finestra che si apre quando il venditore fa clic su **Ritira** o **Pausa** |
| `penalty` | Contestare una penale già addebitata | **Contesta la penale** nella cronologia del **Punteggio di fiducia** |
| `general` | Un messaggio libero indirizzato a te | **Scrivi all'amministratore** in **Punteggio di fiducia** e **Il mio profilo** |

Tutti e cinque condividono un'unica struttura dati (una riga in `wp_mhmrentiva_vendor_reports`) e la stessa schermata di amministrazione. Un venditore può segnalare solo i propri annunci, una prenotazione su un proprio veicolo o una penale registrata a suo carico.

---

## Flusso del venditore — invio di una segnalazione

### Da una prenotazione
1. Il venditore apre **Prenotazioni** nel pannello del venditore.
2. Ogni riga ha **Segnala un problema** (presente anche nella pagina **Dettagli** della prenotazione).
3. Si apre una finestra con un titolo e una descrizione (almeno 20 caratteri).
4. L'invio salva la segnalazione come `open` e ti invia un'email.

### Ritiro o messa in pausa di un annuncio
Per impostazione predefinita, il ritiro di un annuncio costa punti di fiducia e registra una penale nel registro contabile: una quota del fatturato mensile medio del venditore che cresce con il numero di ritiri negli ultimi 12 mesi (valori predefiniti 10%, 25% e 50%, in **Impostazioni > Marketplace dei venditori > Impostazioni penali per il ritiro**). Il venditore può spiegarne il motivo:

1. In **I miei annunci** il venditore fa clic su **Ritira** (o **Pausa**).
2. La finestra mostra il costo: i ritiri effettuati finora, la penale, il punteggio di fiducia prima e dopo e il periodo di attesa prima di poter ripubblicare l'annuncio.
3. Il motivo è facoltativo. **Vuoto:** il venditore accetta la penale. **Almeno 20 caratteri:** si tratta di un ricorso, salvato come segnalazione `vehicle_action`, e la penale resta in attesa della tua decisione.
4. In entrambi i casi l'annuncio viene ritirato (o messo in pausa) immediatamente.
5. Finché il ricorso è aperto o in revisione, la penale è sospesa. Se lo rifiuti, la penale viene addebitata; se lo accetti, la penale viene annullata e il ritiro non viene conteggiato.

Se un venditore effettua un nuovo ritiro mentre un ricorso è aperto, il nuovo motivo viene aggiunto alla stessa segnalazione; gli importi si sommano e la tua decisione li copre tutti. La decisione si prende una sola volta: una segnalazione chiusa non può essere riaperta. Un annuncio che il venditore non può ritirare non prevede alcun ricorso. **Pausa** costa punti di fiducia ma nessun importo in denaro, quindi non c'è alcuna penale da contestare.

### Contestare una penale addebitata
In **Punteggio di fiducia > Cronologia di punteggio e penali** una penale addebitata presenta **Contesta la penale**. Il venditore scrive il motivo e la segnalazione viene salvata come `penalty`. La riga mostra quindi lo stato del ricorso (**Apri**, **In revisione**, **Risolta**, **Rifiutato**). Un ricorso accolto restituisce la penale e la cronologia mostra *Ricorso accolto*.

### Contattare l'amministratore
**Scrivi all'amministratore** (in **Punteggio di fiducia** e **Il mio profilo**) apre la finestra con il contesto `general` per un messaggio libero: suggerimenti, domande sull'account o qualsiasi cosa che non rientri negli altri quattro contesti. Per le conversazioni con il sito, il venditore può anche usare **Messaggi > Scrivi alla gestione del sito**.

---

## Flusso dell'amministratore — risoluzione di una segnalazione

### Pagina dell'elenco

**MHM Rentiva > Segnalazioni dei venditori** apre un elenco paginato filtrato per stato (predefinito: `open`) e contesto. Colonne:

- ID della segnalazione
- Nome + ID del venditore
- Etichetta del contesto (Prenotazione / Veicolo / Azione sul veicolo / Ricorso contro la penale / Generale)
- Titolo (link al dettaglio)
- Badge di stato
- Data di creazione
- Pulsante di azione (apre il dettaglio)

### Pagina di dettaglio

Facendo clic su una segnalazione si apre la vista di dettaglio con:

- Titolo della segnalazione (intestazione)
- Stato, venditore, contesto (con link al context_id, se applicabile)
- Data e ora di invio
- Descrizione completa in un blocco formattato
- Nota dell'amministratore esistente (se presente)
- Modulo di azione (solo per segnalazioni non in stato finale):
  - Area di testo facoltativa per la nota dell'amministratore
  - Tre pulsanti di invio: **Segna come risolta**, **Rifiuta**, **Segna come in revisione**

### Effetti della risoluzione

| Contesto | "Segna come risolta" | "Rifiuta" |
| :--- | :--- | :--- |
| `booking` | Aggiornamento dello stato + email al venditore | Uguale |
| `mhmrentiva_vehicle` | Uguale | Uguale |
| `vehicle_action` | Il ritiro non viene conteggiato e la penale sospesa viene annullata | La penale sospesa viene addebitata: il punteggio scende e viene registrato l'addebito nel registro contabile |
| `penalty` | La penale viene annullata (con una registrazione compensativa nel registro contabile) e la cronologia mostra *Ricorso accolto* | La penale resta; il ricorso viene chiuso |
| `general` | Aggiornamento dello stato + email | Uguale |

Entrambe le risoluzioni inviano al venditore un'email (template `vendor_report_resolved`) con la nota dell'amministratore e il nuovo stato.

### Segna come in revisione

Imposta `status=in_review`. La sospensione della penale resta attiva (in_review conta come "aperta" per la callback del filtro). Nessuna email al venditore: si tratta di un contrassegno interno per lo smistamento.

---

## Il filtro della penale — `mhmrentiva_before_apply_penalty`

Due punti di aggancio del filtro racchiudono la detrazione del punteggio e la registrazione nel registro contabile. Plugin o temi possono agganciarsi a questo filtro per introdurre ulteriori motivi di sospensione oltre alle segnalazioni dei venditori:

```php
/**
 * @param bool   $apply      Whether to apply the penalty. Default true.
 * @param int    $vehicle_id Vehicle post ID.
 * @param int    $vendor_id  Vendor user ID.
 * @param string $reason     Penalty reason ('withdrawal').
 * @param float  $penalty    Pre-calculated penalty amount.
 */
add_filter('mhmrentiva_before_apply_penalty', function ($apply, $vehicle_id, $vendor_id, $reason, $penalty) {
    if ($reason === 'withdrawal' && my_holiday_freeze_active()) {
        return false; // suspend penalties during a platform-wide freeze
    }
    return $apply;
}, 20, 5);
```

Il `PenaltySuspensionHook` del plugin stesso si registra con priorità 10. Qualsiasi callback del filtro che restituisce `false` blocca la penale per quell'esecuzione dell'hook; una segnalazione vendor_action aperta è solo uno dei molteplici motivi possibili.

---

## Database

Nuova tabella personalizzata `{prefix}mhmrentiva_vendor_reports`:

| Colonna | Tipo | Note |
| :--- | :--- | :--- |
| `id` | BIGINT UNSIGNED AUTO_INCREMENT | Chiave primaria |
| `vendor_id` | BIGINT UNSIGNED | Indicizzata |
| `context_type` | VARCHAR(20) | `booking` / `mhmrentiva_vehicle` / `vehicle_action` / `penalty` / `general` |
| `context_id` | VARCHAR(64) | ID intero, UUID del registro contabile o NULL |
| `title` | VARCHAR(255) | |
| `description` | LONGTEXT | Minimo 20 caratteri imposto a livello di servizio |
| `status` | VARCHAR(20) | `open` / `in_review` / `resolved` / `rejected` |
| `admin_note` | LONGTEXT | NULL fino alla prima azione dell'amministratore |
| `admin_user_id` | BIGINT UNSIGNED | NULL fino alla prima azione dell'amministratore |
| `created_at` | DATETIME | |
| `updated_at` | DATETIME | |
| `resolved_at` | DATETIME | Impostato quando lo stato passa a uno stato finale (resolved/rejected) |

Indici: `vendor_id`, `context_type`, `context_id`, `status`, composito `(vendor_id, status)`, composito `(context_type, context_id, status)` (il percorso critico per la ricerca delle segnalazioni aperte), `created_at`.

Classe di migrazione: `src/Core/Database/Migrations/VendorReportsMigration.php`. Registrata in `DatabaseMigrator::run_migrations()`. `DatabaseMigrator::CURRENT_VERSION` incrementata da 3.5.0 a 3.6.0 per attivare la migrazione nelle installazioni esistenti.

---

## Lite vs Pro

L'intero sistema di segnalazioni dei venditori è subordinato a `Mode::canUseVendorMarketplace()`. Nei piani Lite:

- Il sottomenu di amministrazione **Segnalazioni dei venditori** non viene registrato.
- Il gestore AJAX restituisce 403.
- La finestra modale condivisa non viene caricata.
- La callback del filtro della penale viene comunque registrata, ma restituisce sempre `apply` invariato (non ci sono segnalazioni aperte perché i venditori non possono inviarne).

In pratica, i venditori Lite ritirano i veicoli alla vecchia maniera: penale diretta, nessuna raccolta del motivo, nessuna possibilità di ricorso. L'upgrade a Pro sblocca il sistema completo.

Per provarlo in locale, attiva una licenza reale sul sito locale: dalla 5.0.0 non esiste alcuna costante o impostazione che sblocchi Pro senza un token di licenza verificato.

---

## Punti di estensione per sviluppatori

| Hook / Classe | Scopo |
| :--- | :--- |
| `mhmrentiva_before_apply_penalty` | Filtro — controlla la detrazione del punteggio e la registrazione nel registro contabile. Firma con 5 argomenti. |
| `mhmrentiva_vendor_report_created` | Azione — viene eseguita dopo il salvataggio di una segnalazione. Il sottosistema email è in ascolto. 3 argomenti. |
| `mhmrentiva_vendor_report_resolved` | Azione — viene eseguita dopo il passaggio dello stato a uno stato finale. 3 argomenti (report_id, vendor_id, new_status). |
| `VendorReportRepository` | API pubblica: `create()`, `find()`, `update_status()`, `find_by_vendor()`, `has_open_report_for()`, `reset_has_open_cache()` |
| `VendorReportService` | API pubblica: `create_report()`, `resolve_report()`, `reject_report()` |

---

## Componenti React (v4.40.0+)

| Componente | Scopo |
| :--- | :--- |
| `VendorReportsPage` | Radice — orchestrazione della vista elenco + vista dettaglio |
| `FilterBar` | Controlli di filtro per stato e contesto |
| `ReportTable` | Elenco delle segnalazioni paginato e filtrabile |
| `DetailView` | Dettaglio completo della segnalazione con informazioni sul venditore e descrizione |
| `ActionForm` | Modulo Risolvi / Rifiuta / Segna come in revisione con nota dell'amministratore |
| `StatusBadge` | Badge di stato con codice colore (open / in_review / resolved / rejected) |

**Endpoint REST:**
- `GET /wp-json/mhm-rentiva/v1/vendor-reports` — elenco paginato, filtrabile per stato e contesto
- `GET /wp-json/mhm-rentiva/v1/vendor-reports/{id}` — dettaglio della singola segnalazione

Tutti gli endpoint richiedono la capability `manage_options`.

---

### Registro delle modifiche

| Data | Versione | Nota |
| :--- | :--- | :--- |
| 15.12.2026 | Pro 6.8.1 | I conteggi prima di un sostantivo (giorni, prenotazioni, veicoli) e il messaggio sulla lunghezza minima usano le forme singolare e plurale in ogni lingua inclusa. |
| 01.12.2026 | Pro 6.7.0 | Lato venditore riscritto per il nuovo pannello del venditore: dove inizia ogni segnalazione, la finestra di ritiro e pausa, i ricorsi, le decisioni di accoglimento e di rifiuto. |
| 06.05.2026 | 4.40.0 | Migrazione completa a React SPA. VendorReportsPage, FilterBar, ReportTable, DetailView, ActionForm, StatusBadge. Pattern dei flag flash tramite `window.mhmRentivaVendorReports.flash`. |
| 23.04.2026 | 4.27.2 | Documentazione sincronizzata con la versione attuale del plugin. |
| 05.04.2026 | 4.35.0 | Versione iniziale — introdotto il sistema di segnalazioni dei venditori. 5 contesti (booking, vehicle, vehicle_action, penalty, general), filtro di sospensione della penale, tabella DB personalizzata. |

---

## Vedi anche

- [Note di rilascio della v4.35.0](/blog/rentiva-v4.35.0-release) — introduzione della funzionalità
- [Ciclo di vita del veicolo](./vehicle-lifecycle) — flusso di pausa/ritiro/scadenza con cui si integra il contesto `vehicle_action`
- [Candidatura venditore](./shortcodes/vendor-apply) — come i venditori entrano a far parte del marketplace
