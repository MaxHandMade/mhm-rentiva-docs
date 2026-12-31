---
id: payout-csv-exporter
title: "Esportatore CSV dei pagamenti ai venditori (reportistica)"
sidebar_label: "Esportatore CSV pagamenti"
sidebar_position: 13
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Funzionalità Pro
Questa pagina documenta una funzionalità dell'add-on **MHM Rentiva Pro**. Non fa parte dell'edizione gratuita
Lite su WordPress.org e richiede Pro installato insieme a Lite, oltre a una licenza valida.
Consulta [Edizioni — Lite vs Pro](/docs/) per la suddivisione completa, oppure ottieni Pro su [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Scopo
Questa pagina descrive il funzionamento tecnico e le regole di sicurezza dei dati del componente `PayoutCsvExporter`, che consente l'esportazione in blocco dei record finanziari dei pagamenti ai venditori.
:::

# 📊 Esportatore CSV dei pagamenti ai venditori

`PayoutCsvExporter` è una classe di utilità usata dagli amministratori per verificare lo storico dei pagamenti ai venditori o per recuperare dati in blocco per le integrazioni bancarie. Invia i dati in streaming direttamente al browser senza caricarli in memoria, garantendo prestazioni elevate.

---

## 🛠️ Funzionamento tecnico

### 1. Accesso e sicurezza
L'operazione di esportazione viene eseguita tramite un hook standard di WordPress `admin_post`:
- **Endpoint:** `/wp-admin/admin-post.php?action=mhmrentiva_export_payouts`
- **Controllo dei permessi:** solo gli utenti con il permesso `manage_options` (Amministratore) possono accedervi.
- **Verifica del nonce:** la validità della richiesta viene verificata tramite un **WP Nonce** con chiave `mhmrentiva_export_payouts`.

### 2. Formato dei dati (compatibilità con Excel)
Il sistema usa **UTF-8 con BOM (Byte Order Mark)** per garantire che i file CSV si aprano correttamente in Excel:
- **BOM:** la sequenza di caratteri `\xEF\xBB\xBF` viene anteposta al file.
- **Delimitatore:** come delimitatore viene usata la virgola standard (`,`).
- **Escape delle formule:** ogni cella passa per la stessa regola delle altre esportazioni Pro (`CsvCell`). Una cella che inizia con `=`, `+`, `-` o `@` (anche dopo caratteri invisibili, oppure dopo un `;`, `,`, una tabulazione, `|` o un a capo all'interno della cella) riceve un `'` davanti, così un foglio di calcolo la apre come testo. I nomi dei venditori sono il tipo di valore che questa regola protegge.

---

## 📋 Struttura delle colonne CSV (mappatura)

Le colonne del file esportato e le loro origini sono le seguenti:

| Nome colonna | Origine dei dati | Descrizione |
| :--- | :--- | :--- |
| `Payout ID` | `Post ID` | Identificatore univoco assegnato dal sistema. |
| `Vendor Name` | Nome visualizzato `WP_User` | Nome completo del venditore che riceve il pagamento. |
| `Amount` | `_mhmrentiva_payout_amount` | Importo del pagamento al venditore (formato decimale). |
| `Currency` | Valuta WC | Valuta base di WooCommerce. |
| `CPT Status` | `post_status` | Stato lato WordPress (In attesa, Approvato, ecc.). |
| `Processor Status`| `_mhmrentiva_payout_status` | Codice di stato restituito dal processore di pagamento (n/d se in attesa). |
| `Requested At` | `post_date_gmt` | Timestamp UTC della richiesta. |

---

## 🔒 Protocolli di sicurezza

### Mascheramento dei dati personali (PII)
Poiché gli output CSV sono pensati per la revisione finanziaria, le informazioni sensibili dei venditori (IBAN, codice fiscale) non sono incluse in questa esportazione per impostazione predefinita. Questi dati sono accessibili solo tramite il livello di meta crittografato all'interno del record del pagamento al venditore.

### Registrazione
Ogni operazione di esportazione viene registrata nella tabella `mhmrentiva_payout_audit` con l'azione "export_triggered". Chi ha scaricato i dati, e quando, è tracciabile nel sistema forense.

---

## 💡 Note per gli sviluppatori

Usa il seguente metodo lato PHP per generare dinamicamente il link di esportazione:

```php
// Get a secure (Nonce-protected) Export URL
$export_url = \MHMRentiva\Admin\PostTypes\Payouts\PayoutCsvExporter::get_export_url();
```

## Riepilogo della sezione
- `PayoutCsvExporter` usa il metodo **Streaming** per grandi volumi di dati.
- L'intera operazione è protetta da controlli di **Nonce** e **permessi**.
- Gli output sono in formato **pronto per Excel (UTF-8 BOM)**.

## Registro delle modifiche
| Data | Versione | Nota |
|---|---|---|
| 01.12.2026 | Pro 6.7.0 | Documentato l'escape delle formule in ogni cella. |
| 23.04.2026 | 4.27.2 | Aggiunta la traduzione inglese. |
| 19.03.2026 | 4.21.2 | Pagina aggiornata per riflettere la logica di streaming e la struttura BOM per Excel in PayoutCsvExporter. |
