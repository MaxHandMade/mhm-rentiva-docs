---
id: list-table-overview
title: "Standard delle tabelle elenco (AbstractListTable)"
sidebar_label: "Note sulle tabelle elenco"
sidebar_position: 4
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Scopo
Questa pagina descrive la classe `AbstractListTable`, la base di tutte le tabelle nel pannello di amministrazione di MHM Rentiva, e gli standard di elencazione dei dati che impone.
:::

# 📋 Standard delle tabelle elenco

MHM Rentiva utilizza un livello **Abstract** che modernizza la classe integrata `WP_List_Table` di WordPress ed elimina la duplicazione del codice.

---

## 🏗️ Architettura di AbstractListTable

`AbstractListTable` gestisce in modo centralizzato le esigenze comuni di tutte le sotto-tabelle (Pagamenti, Clienti, Messaggi, ecc.):
- **Paginazione automatica:** gestione di limit e offset tramite `set_pagination_args`.
- **Ordinamento:** applicazione automatica della logica ASC/DESC basata sulle colonne.
- **Ricerca:** integrazione della ricerca globale tramite il parametro `s`.
- **Sicurezza (nonce):** verifica automatica del nonce per le azioni di gruppo.

---

## 🛠️ Creare una tabella elenco

Per aggiungere una nuova tabella al sistema, estendi la classe `AbstractListTable` e implementa i seguenti metodi:

| Metodo | Responsabilità |
| :--- | :--- |
| `get_singular_name()` | Nome singolare (ad es. `payout`). |
| `get_plural_name()` | Nome plurale (ad es. `payouts`). |
| `get_data_query_args()` | Argomenti per il recupero dei dati (compatibili con `WP_Query`). |
| `get_total_count()` | Numero totale di record (per la paginazione). |
| `process_bulk_action()` | Logica delle azioni di gruppo (Approva, Elimina, ecc.). |

---

## 🔄 Flusso di preparazione dei dati

```mermaid
graph TD
    A[prepare_items] --> B[handle_bulk_actions]
    B --> C[get_pagenum & per_page]
    C --> D[get_paginated_data]
    D --> E[apply_sorting & apply_custom_filters]
    E --> F[WP_Query]
    F --> G[populate items array]
```

---

## 🧩 Metodi helper integrati

Le sottoclassi possono usare i metodi integrati invece di strutture HTML complesse:
- **`render_status_badge()`:** converte i codici di stato in badge colorati.
- **`format_price()`:** formatta la valuta e i separatori delle migliaia.
- **`render_row_actions()`:** genera link di azione rapida come Modifica/Elimina.
- **`create_view_link()`:** fornisce un link sicuro alla pagina di dettaglio di un elemento.

## 🛡️ Protocollo di sicurezza

- **Applicazione del nonce:** tutte le azioni di gruppo vengono verificate tramite `mhmrentiva_listtable_nonce`.
- **Reindirizzamenti:** dopo le azioni di gruppo viene usato `wp_safe_redirect` per evitare errori di "reinvio del modulo".
- **Sanificazione:** tutti i parametri di filtro in ingresso nella tabella passano attraverso `sanitize_text_field_safe`.

## Riepilogo della sezione
- Le nuove tabelle devono sempre usare la classe `AbstractListTable`.
- La logica di recupero dei dati deve essere incapsulata in `get_data_query_args`.
- `safe_output` o le funzioni di escaping di WordPress sono obbligatori in tutti i livelli di output.

## Registro delle modifiche
| Data | Versione | Nota |
|---|---|---|
| 23.04.2026 | 4.27.2 | Aggiunta la traduzione inglese. |
| 19.03.2026 | 4.21.2 | Pagina riscritta da zero per riflettere l'architettura centrale di AbstractListTable. |
