---
id: transfer-admin-panels
title: "Pannelli di amministrazione transfer (UI e dashboard)"
sidebar_label: "Pannelli admin transfer"
sidebar_position: 7
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Funzionalità Pro
Questa pagina documenta una funzionalità dell'add-on **MHM Rentiva Pro**. Non fa parte dell'edizione gratuita
Lite su WordPress.org e richiede Pro installato insieme a Lite più una licenza valida.
Consulta [Edizioni — Lite vs Pro](/docs/) per la suddivisione completa, oppure acquista Pro su [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Scopo
Questa pagina descrive l'architettura tecnica e le regole di inserimento dati delle interfacce di amministrazione che gestiscono le operazioni di transfer dei veicoli di MHM Rentiva (Airport VIP, Intercity, ecc.).
:::

# 🛣️ Pannelli di amministrazione transfer

Il modulo Transfer opera su una struttura di rete basata sulle località, distinta dal noleggio standard dei veicoli. La classe `TransferAdmin` controlla l'unica schermata in cui viene gestita questa rete: **MHM Rentiva > Località**, con una scheda **Località** e una scheda **Percorsi**. Per la vista del proprietario del sito, consulta [Gestione delle località](../../03-features-usage/locations.md) e [Percorsi transfer](../../03-features-usage/transfer-routes.md).

---

## 🏗️ Componenti dell'architettura

- **Pagina:** `TransferAdmin::PAGE` (`mhm-rentiva-transfer-locations`). La pagina PHP stampa solo il titolo, il marcatore degli avvisi e una root React. La schermata è l'entry React `transfer-places` (`src-react/admin/transfer-places`).
- **Schede:** La scheda (`tab=routes`) e il filtro delle località dei percorsi (`location=<id>`) risiedono nell'URL, quindi un ricaricamento, un segnalibro e Indietro/Avanti riportano dove si era. `TransferAdmin::screen_url( $tab )` costruisce l'indirizzo.
- **Dati:** La schermata legge e scrive tramite il controller REST `Places\PlacesRestController`, vedi [Località REST](../../08-api/v1/locations-rest.md). Le stesse regole e lo stesso archivio supportano le route REST e i vecchi gestori dei moduli: `Places\PlaceRules` (regole di input), `Places\PlaceStore` (salvataggio ed eliminazione), `Places\PlaceUsage` (cosa utilizza un record), `Places\PlaceView` (cosa legge la schermata).
- **Vecchio indirizzo:** La pagina `mhm-rentiva-transfer-routes` non è più nel menu. Resta registrata e `TransferAdmin::redirect_old_routes_page()` la reindirizza alla scheda Percorsi. Viene mantenuta solo la scheda; un vecchio link `action=edit&id=` apre la scheda semplice.

---

## 📊 Schede riepilogative

Ogni scheda mostra tre riquadri sopra il proprio elenco.

- **Scheda Località:** il numero di località (con il conteggio di quelle aperte al noleggio e ai transfer), il numero di percorsi e l'ultima prenotazione di transfer.
- **Scheda Percorsi:** il numero di percorsi (con il conteggio di quelli in vetrina), i percorsi che hanno veicoli (con il conteggio dei veicoli) e i percorsi con prezzo al chilometro (con il conteggio di quelli a prezzo fisso).

---

## Tipi di località

`TransferAdmin::get_location_types()` restituisce i tipi predefiniti più quelli personalizzati da **Impostazioni transfer** e li passa attraverso il filtro `mhmrentiva_location_types`:
- **airport**, **hotel**, **port**, **station**, **city_center**, **hospital**.

### Campi del modulo località

| Campo | Tipo | Descrizione |
|---|---|---|
| `name` | VARCHAR(255) | Nome della località |
| `city` | VARCHAR(100) | Città, scelta dall'elenco delle città; i venditori vedono solo le località della propria città |
| `type` | VARCHAR(50) | Una delle chiavi di tipo sopra indicate |
| `priority` | INT | Ordine negli elenchi, prima i valori più bassi |
| `allow_rental` | TINYINT | Aperta alle ricerche di noleggio auto |
| `allow_transfer` | TINYINT | Aperta alle ricerche di transfer |

---

## Campi del modulo percorso e dei prezzi

| Campo | Tipo | Descrizione |
|---|---|---|
| `origin_id` | BIGINT | Località di partenza (deve consentire i transfer) |
| `destination_id` | BIGINT | Località di arrivo (deve consentire i transfer) |
| `distance_km` | FLOAT | Distanza (km), maggiore di zero |
| `duration_min` | INT | Durata stimata (min), maggiore di zero |
| `pricing_method` | ENUM | `fixed` o `calculated` (al chilometro) |
| `base_price` | DECIMAL(10,2) | Il prezzo, o il prezzo al km. Obbligatorio: un valore vuoto viene rifiutato |
| `min_price` | DECIMAL(10,2) | Prezzo minimo del venditore (il prezzo complessivo più basso su un percorso al km) |
| `max_price` | DECIMAL(10,2) | Prezzo massimo del venditore, 0 per nessuno |
| `is_featured` | TINYINT | Mostrato per primo nella sezione dei percorsi popolari |

Nel marketplace dei venditori, i venditori impostano i propri prezzi entro l'intervallo `min_price`/`max_price`.

### Regole in `PlaceRules`

- Partenza e arrivo devono essere diversi; un secondo percorso con la stessa partenza e lo stesso arrivo viene rifiutato (il ritorno è un percorso separato).
- `max_price` non può essere inferiore a `min_price` né, su un percorso a prezzo fisso, inferiore a `base_price`.
- Un nuovo percorso può includere `with_reverse`: la direzione opposta viene creata con la stessa distanza, durata e gli stessi prezzi. Entrambi vengono prima convalidati; se uno dei due venisse rifiutato, nessuno dei due viene scritto.

### Protezione dall'eliminazione

`PlaceStore::delete_location()` e `delete_route()` rifiutano con un errore 409 `in_use` finché qualcosa utilizza il record. Una località è utilizzata da un'estremità di un percorso, dalla località di noleggio di un veicolo (`_mhmrentiva_location_id`), dalle località di transfer di un veicolo (`_mhmrentiva_transfer_locations`), da una località del venditore (`_mhmrentiva_vendor_location_id`), da una prenotazione di transfer di qualsiasi data (`_mhmrentiva_transfer_origin_id` / `_destination_id`) o dall'impostazione `mhmrentiva_default_rental_location`. Un percorso è utilizzato da ogni veicolo che lo elenca (`_mhmrentiva_transfer_routes`) o ne definisce il prezzo (`_mhmrentiva_transfer_route_prices`). La schermata disattiva **Elimina** in base agli stessi conteggi.

---

## Meta box del veicolo del venditore (`VehicleTransferMetaBox.php`)

Quando modifichi il veicolo di un venditore nel pannello di amministrazione, `VehicleTransferMetaBox` mostra le informazioni sulla città del venditore. Questo consente all'amministratore di vedere a quali percorsi della città il venditore può accedere.

---

## Salvataggio dei dati e sicurezza

Le route REST della schermata richiedono `manage_options` e un nonce REST. I vecchi gestori `admin_post` restano registrati per un'altra release, per i moduli salvati nei segnalibri ed esterni; mantengono i controlli di capability e nonce e richiamano lo stesso `PlaceStore`:

```php
add_action('admin_post_mhmrentiva_save_route', array(self::class, 'handle_save_route'));
add_action('admin_post_mhmrentiva_delete_route', array(self::class, 'handle_delete_route'));
```

Il salvataggio o l'eliminazione di una località svuota la cache `LocationProvider`, e una modifica a un percorso svuota la cache `TransferRouteProvider`.

---

## 📦 Retrocompatibilità del database (DB Fallback)

Le tabelle dei transfer utilizzano il prefisso moderno `rentiva_`. `PlaceTables` rileva anche le tabelle legacy `mhm_rentiva_transfer_*` dei siti più vecchi e usa il nome attuale quando esistono entrambe.

## Riepilogo della sezione
- L'amministrazione dei transfer è un'unica schermata React con una scheda **Località** e una scheda **Percorsi**.
- La schermata comunica con `Places\PlacesRestController`; le regole risiedono in `PlaceRules` e `PlaceStore`.
- Un record in uso non può essere eliminato, né dalla schermata né dal server.
- I campi **min_price/max_price** definiscono l'intervallo di prezzo del venditore.
- `VehicleTransferMetaBox` mostra le informazioni sulla città quando modifichi un veicolo del venditore.

## Registro delle modifiche
| Data | Versione | Nota |
|---|---|---|
| 01.12.2026 | Pro 6.7.0 | Località e Percorsi transfer sono diventati un'unica schermata React con due schede basata su route REST; aggiunte la protezione dall'eliminazione e le regole dei percorsi; la vecchia pagina Percorsi transfer reindirizza alla scheda Percorsi. |
| 23.04.2026 | 4.27.2 | Aggiunta la traduzione in inglese. |
| 27.03.2026 | 4.23.0 | Aggiunto il campo città al modulo località, aggiunto il campo max_price al modulo percorso, aggiunte le informazioni sulla città del venditore in VehicleTransferMetaBox. |
| 19.03.2026 | 4.21.2 | Pagina aggiornata per riflettere le schede statistiche di TransferAdmin e la struttura moderna delle località. |
