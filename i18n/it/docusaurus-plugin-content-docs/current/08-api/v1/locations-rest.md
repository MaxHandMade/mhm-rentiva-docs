---
id: locations-rest
title: "Servizi di localizzazione (Locations REST)"
sidebar_label: "Locations REST"
sidebar_position: 60
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Scopo
Questa pagina descrive gli endpoint che elencano le località di noleggio e di transfer definite nel sistema (aeroporti, hotel, centri città, ecc.) e gli endpoint di amministrazione che la schermata Località usa per gestire località e percorsi.
:::

:::note Pro
Entrambi i gruppi di endpoint appartengono a MHM Rentiva Pro. L'endpoint dell'elenco richiede una licenza Pro attiva.
:::

# 📍 Endpoint dei servizi di localizzazione

I dati delle località provengono da una fonte centrale sia per il modulo "Rent-a-Car" (Noleggio) sia per il modulo "Transfer". La classe `LocationProvider` elabora i dati restituiti da questo endpoint per popolare i componenti dell'interfaccia.

---

## 📍 Dettagli dell'endpoint
- **URL:** `/wp-json/mhm-rentiva/v1/locations`
- **Metodo:** `GET`
- **Permesso:** un nonce REST valido (header `X-WP-Nonce`, come lo inviano le pagine del plugin stesso) oppure un amministratore che ha effettuato l'accesso (`manage_options`). Le richieste sono soggette a un limite di frequenza per indirizzo IP.

---

## 🔍 1. Parametri della query

| Parametro | Tipo | Valori | Descrizione |
|---|---|---|---|
| `service_type` | `string` | `rental`, `transfer`, `both` | Quali località restituire: quelle aperte ai noleggi, quelle aperte ai transfer o tutte quelle attive (predefinito: `both`). |

Vengono restituite solo le località attive, ordinate per numero d'ordine e poi per nome.

---

## 📤 2. Esempio di struttura della risposta

La risposta è un semplice array JSON:

```json
[
  {
    "id": "101",
    "name": "Istanbul Airport (IST)",
    "type": "airport",
    "city": "Istanbul",
    "allow_rental": "1",
    "allow_transfer": "1"
  },
  {
    "id": "102",
    "name": "Taksim Office",
    "type": "city_center",
    "city": "Istanbul",
    "allow_rental": "1",
    "allow_transfer": "0"
  }
]
```

I valori provengono direttamente dal database, quindi i numeri arrivano come stringhe. `type` è la chiave del tipo (`airport`, `hotel`, `port`, `station`, `city_center`, `hospital` o una chiave personalizzata).

---

## ⚡ 3. Prestazioni e cache

Poiché i dati dell'elenco delle località cambiano raramente, `LocationProvider` memorizza l'elenco in cache per un'ora, per ogni `service_type`. Il salvataggio o l'eliminazione di una località nella schermata Località svuota la cache.

---

## 🛠️ 4. Endpoint di amministrazione (schermata Località)

La schermata Località legge e scrive tramite queste route. Tutte richiedono la capability `manage_options` e un nonce REST. Sostituiscono i vecchi gestori dei moduli, che restano disponibili per un'altra release.

| Metodo e percorso | Scopo |
|---|---|
| `GET /mhm-rentiva/v1/admin/places/locations` | Tutte le località con ciò che le utilizza, i conteggi delle schede, l'elenco dei tipi e l'elenco delle città. |
| `POST /mhm-rentiva/v1/admin/places/locations` | Aggiunge una località (201). |
| `POST /mhm-rentiva/v1/admin/places/locations/{id}` | Aggiorna una località. |
| `DELETE /mhm-rentiva/v1/admin/places/locations/{id}` | Elimina una località (204). |
| `GET /mhm-rentiva/v1/admin/places/routes` | Tutti i percorsi con i relativi veicoli e i conteggi delle schede. |
| `POST /mhm-rentiva/v1/admin/places/routes` | Aggiunge un percorso (201). Con `with_reverse` impostato, viene aggiunto anche il percorso di ritorno e la risposta contiene `item` e `reverse`. |
| `POST /mhm-rentiva/v1/admin/places/routes/{id}` | Aggiorna un percorso. |
| `DELETE /mhm-rentiva/v1/admin/places/routes/{id}` | Elimina un percorso (204). |

**Corpo della località:** `name`, `city`, `type`, `priority`, `allow_rental`, `allow_transfer`.

**Corpo del percorso:** `origin_id`, `destination_id`, `distance_km`, `duration_min`, `pricing_method` (`fixed` o `calculated`), `base_price`, `min_price`, `max_price`, `is_featured` e `with_reverse` su un nuovo percorso.

### Errori

- **422:** è stata violata una regola. I dati dell'errore contengono il `field` a cui si riferisce, ad esempio un percorso con partenza e arrivo uguali, un secondo percorso per la stessa coppia, un `base_price` vuoto o un `max_price` inferiore al prezzo. Se il percorso di ritorno di un nuovo percorso venisse rifiutato, nessuno dei due percorsi viene salvato.
- **409 `in_use`:** la località o il percorso è ancora in uso (percorsi, veicoli, venditori, prenotazioni di transfer o l'impostazione della località di noleggio predefinita per una località; veicoli per un percorso). Il messaggio indica cosa lo utilizza e i dati dell'errore contengono i conteggi.
- **404:** la località o il percorso non esiste.

---

## 🚀 5. Note operative
- **Integrazione Transfer:** i calcoli di distanza e prezzo dei transfer si basano sugli ID restituiti da questo endpoint.
- **Moduli di ricerca:** i campi `name` e `city` alimentano gli elenchi delle località nei moduli di ricerca.

## Riepilogo della sezione
- L'endpoint Locations è la base di tutti i moduli basati sulle località.
- Filtra per tipo di servizio (`rental`, `transfer`, `both`) ed è memorizzato in cache per un'ora.
- Le route di amministrazione delle località consentono alla schermata Località di aggiungere, modificare ed eliminare località e percorsi, e di rifiutare un'eliminazione finché qualcosa utilizza ancora il record.

## Registro delle modifiche
| Data | Versione | Nota |
|---|---|---|
| 01.12.2026 | Pro 6.7.0 | Parametri, permessi e risposta allineati al codice; aggiunte le route di amministrazione delle località. |
| 23.04.2026 | 4.27.2 | Aggiunta la traduzione inglese. |
| 19.03.2026 | 4.21.2 | Aggiunti il supporto delle coordinate, i filtri per tipo di servizio e i dettagli sulla cache. |
