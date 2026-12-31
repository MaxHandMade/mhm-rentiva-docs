---
id: messages-rest-endpoints
title: "API di messaggistica e comunicazione (Messages REST)"
sidebar_label: "Messaggistica REST"
sidebar_position: 70
---

![Versione](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Documentazione](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Aggiornato](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Scopo
L'API di messaggistica descrive le route REST alla base della schermata Messaggi dell'amministratore. Clienti e venditori non usano REST: le loro schermate (Il mio account e il pannello del venditore) vengono generate sul server.
:::

# 💬 API di messaggistica e comunicazione

Le route richiedono **MHM Rentiva Pro** con una licenza che includa la messaggistica; senza di essa non vengono registrate. Si trovano nel namespace `mhm-rentiva/v1` e ogni route richiede la capability `manage_options` (un amministratore connesso con un nonce REST).

---

## 🏗️ 1. Conversazioni e ID

Una conversazione è un messaggio radice con le risposte sotto di esso. Ogni route accetta l'ID di una conversazione e agisce sulla sua radice: se passi l'ID di una risposta, la route agisce sulla relativa conversazione, mentre l'ID di qualsiasi altro post (una prenotazione, per esempio) restituisce 404.

Punto di registrazione: `MHMRentiva\Admin\Messages\REST\Messages::register()`

---

## 👨‍💼 2. Route dell'amministratore

| Endpoint | Metodo | Funzione |
|---|---|---|
| `/messages` | `GET` | Elenca le conversazioni, 20 per pagina per impostazione predefinita. |
| `/messages/{id}` | `GET` | Restituisce una conversazione con tutti i suoi messaggi. |
| `/messages/{id}` | `DELETE` | Sposta la conversazione nel cestino. Risponde `200` con `trashed: false` quando non è stato possibile spostarla. |
| `/messages/{id}/reply` | `POST` | Invia la risposta dell'amministratore; `close_thread` chiude contemporaneamente la conversazione. |
| `/messages/{id}/status` | `POST` | Imposta lo stato (`pending`, `answered`, `closed`) oppure, con `reopen: true`, riapre una conversazione chiusa. |
| `/messages/{id}/meta` | `POST` | Imposta `priority` e/o `category`. Un valore sconosciuto restituisce `400`. |
| `/messages/{id}/read` | `POST` | Segna la conversazione come letta per il sito. |
| `/messages/{id}/report/close` | `POST` | Chiude una segnalazione aperta del cliente o del venditore; la conversazione in sé resta invariata. |
| `/messages/bulk` | `POST` | Applica un'azione a un massimo di 100 conversazioni: `status:pending`, `status:answered`, `status:closed` o `trash`. |

### Filtri dell'elenco

`GET /messages` accetta questi parametri:

| Parametro | Valori |
|---|---|
| `status` | vuoto, `pending`, `answered` o `closed` |
| `box` | vuoto (tutti), `own`, `general`, `vendor`, `reported`, `waiting` (24 ore senza risposta) |
| `category`, `priority` | una chiave dalle impostazioni dei Messaggi |
| `search` | testo semplice |
| `page`, `per_page` | `per_page` da 1 a 100 |

La risposta contiene `items`, `total`, `pages`, `page`, `counts` (per stato), `box_counts` (per casella) e `stats` (`pending`, `unread`, `answered`, `total`).

### Risposta delle azioni di gruppo

Ogni ID riceve il proprio risultato: `{ "id": 45, "ok": true }`, oppure `{ "id": 45, "ok": false, "error": "not_found" }` / `"not_allowed"`. Una conversazione raggiunta da due ID viene modificata una sola volta. Le azioni di gruppo non inviano e-mail.

---

## 👤 3. Route del cliente e del venditore — rimosse

Le versioni precedenti elencavano route `/customer/messages*` e `/customer/bookings` per le schermate del cliente. Non esistono più. Una richiesta verso di esse restituisce 404; le schermate leggono i dati sul server. Se un'integrazione le usava, leggi invece le conversazioni tramite le route dell'amministratore descritte sopra, oppure basati sull'azione PHP `mhmrentiva_message_created` e `mhmrentiva_message_reported` (l'ID della conversazione e la parte che ha effettuato la segnalazione).

---

## 🛡️ 4. Permessi e sicurezza

1. **Controllo del ruolo:** ogni route è accessibile solo agli utenti con `manage_options`.
2. **Testo semplice:** un messaggio viene salvato e restituito come testo semplice; il markup viene rimosso in ingresso.
3. **Mascheramento dei contatti:** da ciò che un cliente e un venditore si scrivono vengono rimossi numeri di telefono, indirizzi e-mail e link finché una prenotazione non viene confermata. Le route dell'amministratore restituiscono anche ciò che è stato nascosto, così puoi leggere entrambe le versioni.

---

## 📤 5. Esempio di risposta (una conversazione)

```json
{
  "id": 45,
  "subject": "Regarding Vehicle Booking",
  "status": "pending",
  "kind": "vendor",
  "messages": [
    {
      "id": 46,
      "author_type": "customer",
      "author_name": "Ahmet Y.",
      "content_text": "Is a child seat available in the vehicle?",
      "date_iso": "2026-03-19T14:30:00+00:00"
    }
  ]
}
```

La risposta reale contiene anche la priorità e la categoria, la scheda del cliente, la prenotazione collegata, il veicolo, il venditore (per una conversazione con un venditore, con il numero di avvisi attivi) e lo stato della segnalazione.

## Riepilogo della sezione
- La messaggistica REST serve solo per la schermata Messaggi dell'amministratore.
- Le route del cliente e del venditore sono state rimosse; le loro schermate funzionano sul server.
- Ogni route richiede `manage_options` e Pro.

## Registro delle modifiche
| Data | Versione | Nota |
|---|---|---|
| 01.12.2026 | Pro 6.7.0 | Pagina riscritta in base alle route reali (`/messages…`); `/customer/messages*` e `/customer/bookings` rimosse; aggiunti il filtro `box` e le route delle segnalazioni. |
| 23.04.2026 | 4.27.2 | Aggiunta la traduzione inglese. |
| 19.03.2026 | 4.21.2 | Aggiunti l'architettura dei thread, il controllo della proprietà e la struttura di risposta formattata. |
