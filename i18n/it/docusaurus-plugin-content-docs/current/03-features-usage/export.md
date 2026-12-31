---
id: export
title: "Esporta"
sidebar_position: 13
slug: /features-usage/export
---
![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Funzionalità Pro
Questa pagina documenta una funzionalità dell'add-on **MHM Rentiva Pro**. Non fa parte dell'edizione gratuita
Lite su WordPress.org e richiede Pro installato insieme a Lite, oltre a una licenza valida.
Consulta [Edizioni — Lite vs Pro](/docs/) per la suddivisione completa, oppure ottieni Pro su [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

La schermata Esporta scrive i dati del tuo noleggio in un file per analisi, contabilità o backup. Aprila da **MHM Rentiva > Esporta**, oppure dal pulsante **Esporta** in alto a destra nell'elenco delle prenotazioni.

:::info Chi può esportare
Solo gli utenti con il permesso **manage options** (amministratori) possono aprire la schermata, scaricare un file o usarne le route REST. Un ruolo che ha solo il permesso "export" di WordPress viene rifiutato con un errore 403.
:::

---

## Scegli cosa esportare

Tre schede, ognuna con il numero di record che contiene:

1. **Prenotazioni:** i record delle prenotazioni con i dettagli di cliente, veicolo e pagamento.
2. **Veicoli:** l'inventario dei veicoli, le loro specifiche e i prezzi.
3. **Log dell’applicazione:** i record del log dell'applicazione.

La scheda scelta viene mantenuta nell'indirizzo della pagina.

![Schermata Esporta](/img/docs/screens/export-screen.webp)

*Esporta: schede, filtri, anteprima, il riquadro del file e la cronologia delle esportazioni*

---

## Filtri

Il riquadro **Quali prenotazioni / Quali veicoli / Quali record** restringe il contenuto del file. Un filtro vuoto include tutti i record.

| Scheda | Filtri |
| :--- | :--- |
| **Prenotazioni** | **Creato nel periodo** (Sempre, Oggi, Ieri, Ultimi 7 giorni, Ultimi 30 giorni, Questo mese, Mese scorso, Quest'anno, Anno scorso, oppure Intervallo personalizzato con una data di inizio e una di fine), **Stato della prenotazione**, **Stato del pagamento**, **Metodo di pagamento** |
| **Veicoli** | **Categoria**, **Stato di pubblicazione** (Pubblicato o Qualsiasi stato), **Proprietario** (Tutti i proprietari, Questo sito o Venditori) |
| **Log dell’applicazione** | **Creato nel periodo** |

Il filtro per data si basa sul giorno in cui il record è stato creato, nel fuso orario del tuo sito. Una data di inizio successiva alla data di fine viene rifiutata prima che venga inviato qualsiasi dato. Su un telefono il riquadro dei filtri può essere compresso.

## Anteprima

**Anteprima** mostra quanti record corrispondono e un campione di cinque righe (il campione delle prenotazioni non contiene dati di contatto). Modificando un qualsiasi filtro l'anteprima viene azzerata, così un conteggio vecchio non compare mai accanto a filtri nuovi.

Se nulla corrisponde, la schermata lo segnala (per le prenotazioni indica anche quando è stata effettuata la prima prenotazione confermata) e il pulsante di download riporta **Niente da scaricare**. Un file vuoto non viene mai scaricato; se invii comunque una selezione vuota, torni alla schermata con un avviso.

## Il riquadro del file

- **Formato:** **CSV** (si apre in Excel, Numbers e Google Sheets) o **JSON** (per trasferire i dati in un altro sistema).
- **Colonne nel file:** l'elenco delle colonne che avrà il file.
- **Download:** il pulsante mostra quanti record contiene il file, una volta generata un'anteprima.

### File CSV

- UTF-8 con byte order mark, così Excel legge correttamente le lettere accentate.
- **Le intestazioni sono nella lingua del sito.** Date e orari sono nell'**ora del sito**, scritti come `2026-11-30 14:30`. Gli importi hanno due decimali; ID e importi restano numeri.
- I file delle prenotazioni contengono: ID, Creato, Stato, Stato del pagamento, Gateway, Veicolo, Ritiro, Riconsegna, Luogo di ritiro, Luogo di riconsegna, Posizione del veicolo (oggi), Totale, Importo pagato, Valuta, Nome del cliente, Email del cliente e Telefono del cliente. I **luoghi** di ritiro e riconsegna sono compilati solo per le prenotazioni di transfer. **Posizione del veicolo (oggi)** è la sede di noleggio del veicolo oggi, non al momento della prenotazione, ed è vuota per i transfer.
- **Escape delle formule:** una cella che un foglio di calcolo potrebbe eseguire come formula (inizia con `=`, `+`, `-` o `@`, con o senza caratteri invisibili prima) riceve un `'` davanti, così si apre come testo semplice. Lo stesso controllo viene eseguito dopo un `;`, `,`, una tabulazione, un `|` o un a capo all'interno di una cella, perché i fogli di calcolo in alcune lingue (come il turco e il tedesco) suddividono un file CSV in corrispondenza di `;`. Questo vale per ogni file CSV e XLS generato da Pro: esportazioni, file dei report e il CSV dei pagamenti ai venditori.

### File JSON

- I nomi dei campi sono in inglese e fissi. Le date sono in formato ISO 8601 con l'offset del tuo sito; i numeri sono numeri.
- Un'esportazione JSON non viene troncata a 50 righe e il suo numero di record è uguale a quello dell'anteprima.

:::caution Chiavi JSON deprecate, rimosse nella 7.0
I file JSON delle prenotazioni e dei log contengono ancora la vecchia chiave `date` (e, per le prenotazioni, il vecchio blocco `contact`) accanto alle nuove chiavi `created` e `customer_name`, `customer_email`, `customer_phone`. Le vecchie chiavi vengono rimosse nella 7.0; leggi quelle nuove.
:::

---

## Cronologia

Ogni file che scarichi viene aggiunto alla tabella **Cronologia**: data, tipo di record, formato, numero di righe e utente. La tabella conserva le **ultime 50** esportazioni. **Elimina** rimuove una voce solo dalla cronologia; il file in sé non viene eliminato.

---

## Per gli sviluppatori

Route sotto `/wp-json/mhm-rentiva/v1/admin/export/` (tutte richiedono `manage_options`):

- `GET history` restituisce la cronologia.
- `DELETE {id}` rimuove una voce della cronologia.
- `POST preview` restituisce il numero di record e un campione di cinque righe per il tipo e i filtri selezionati.

Il file in sé è un semplice POST di un modulo verso `admin-post.php` (azione `mhmrentiva_export`) con un nonce.

---

### Riepilogo della sezione
- Esporta Prenotazioni, Veicoli o Log dell’applicazione in CSV o JSON, con filtri e anteprima.
- Solo gli amministratori (manage options) possono esportare; ogni file per fogli di calcolo applica l'escape alle formule.
- Le selezioni vuote non scaricano nulla; la cronologia conserva le ultime 50 esportazioni.

### Registro delle modifiche
| Data | Versione | Nota |
| :--- | :--- | :--- |
| 01.12.2026 | Pro 6.7.0 | Esportazione ricostruita: schede Prenotazioni, Veicoli e Log dell’applicazione, filtri, anteprima, riquadro del file, cronologia delle ultime 50 esportazioni. Richiesto il permesso manage options. Date CSV nell'ora del sito, nuove colonne delle prenotazioni, intestazioni nella lingua del sito, correzioni JSON, escape delle formule in ogni file CSV e XLS. Pulsante Esporta nell'elenco delle prenotazioni. |
| 12.05.2026 | 4.52.0 | Migrazione completa a SPA React. Anteprima dei record in tempo reale, cronologia delle esportazioni basata su REST con eliminazione per singola voce, download CSV tramite admin-post.php mantenuto. Rimosse circa 780 righe di rendering PHP legacy. |
| 23.04.2026 | 4.27.2 | Documentazione sincronizzata con la versione attuale del plugin. |
| 26.03.2026 | 4.23.0 | Corretti 4 bug critici dell'esportazione (post_type, conteggio dei record, eliminazione della cronologia, errore di tipo PHP 8). |
| 19.03.2026 | 4.21.2 | Moduli di esportazione, opzioni dei filtri e cronologia delle esportazioni spiegati in base all'interfaccia reale. |
| 26.02.2026 | 4.21.0 | Versione iniziale creata. |