---
title: "Elenco prenotazioni del venditore"
description: "Guida all'uso e riferimento tecnico per lo shortcode della casella prenotazioni lato venditore — elenca ogni prenotazione effettuata sui veicoli del venditore corrente."
sidebar_position: 28
---
![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Funzionalità Pro
Questa pagina documenta una funzionalità dell'add-on **MHM Rentiva Pro**. Non fa parte dell'edizione gratuita
Lite su WordPress.org e richiede Pro installato insieme a Lite, oltre a una licenza valida.
Consulta [Edizioni — Lite vs Pro](/docs/) per la suddivisione completa, oppure ottieni Pro su [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Scopo
Questa pagina documenta lo shortcode `[rentiva_vendor_bookings]` — la casella lato venditore che elenca ogni prenotazione effettuata dai clienti sui veicoli del venditore corrente. Non è destinato a un posizionamento pubblico; il pannello del venditore ha una propria scheda delle prenotazioni.
:::

# 📥 Prenotazioni del venditore (casella del pannello del venditore)

## Contenuti
- Che cos'è questo shortcode
- Autenticazione e controllo del ruolo
- Uso nel frontend
- Riferimento degli attributi
- Stati vuoti
- Dove si colloca nel pannello del venditore

## Che cos'è questo shortcode

`[rentiva_vendor_bookings]` è un **widget del pannello riservato ai venditori**. L'utente attualmente connesso deve avere il ruolo `rentiva_vendor`; in caso contrario lo shortcode restituisce una stringa vuota. L'output è un elenco di post `mhmrentiva_booking` il cui veicolo associato ha un `post_author` corrispondente all'utente corrente — in altre parole, ogni prenotazione che un cliente ha effettuato su un'auto di proprietà di questo venditore.

Questo **non** è l'elenco "le mie prenotazioni" lato cliente (per quello c'è `[rentiva_my_bookings]`). "Le mie prenotazioni" del cliente legge le prenotazioni **effettuate dall'utente corrente**; le prenotazioni del venditore leggono le prenotazioni relative all'inventario **di proprietà dell'utente corrente**. I due shortcode sono volutamente separati perché le query lato venditore devono anche mostrare l'identità del cliente, mentre le query lato cliente mostrano il veicolo e il venditore.

Il pannello del venditore non lo usa più (vedi sotto). Chi crea una pagina del venditore personalizzata può inserire questo shortcode in una pagina riservata a Pro secondo necessità.

## Autenticazione e controllo del ruolo

Due livelli proteggono l'output:

1. **Autenticazione obbligatoria.** `requires_auth = true` nel registro — i visitatori non connessi vedono un avviso "Auth error" tramite il filtro `mhmrentiva_shortcode_auth_error` (predefinito: "Accedi per visualizzare questo contenuto.").
2. **Ruolo obbligatorio.** L'handler si interrompe con `error => 'not_vendor'` quando l'utente corrente non ha il ruolo `rentiva_vendor`. Il template non mostra nulla in quel caso.

Il controllo Pro è **ereditato dalla pagina** — un posizionamento tipico è una pagina per i venditori, che richiede la funzionalità Pro `vendor_marketplace`. I venditori Lite non hanno comunque accesso alla pagina del pannello.

## Uso nel frontend

```shortcode
[rentiva_vendor_bookings]
```

Lo shortcode legge un solo attributo, `limit`:

```shortcode
[rentiva_vendor_bookings limit="10"]
```

Il percorso della query:

1. Recupera tutti gli ID `mhmrentiva_vehicle` di proprietà del venditore corrente (`post_author = $user_id`, `post_status` in `[publish, pending]`).
2. Esegue una query `mhmrentiva_booking` collegata a quegli ID dei veicoli tramite il meta `_mhmrentiva_vehicle_id`.
3. Mostra l'elenco risultante con identità del cliente, veicolo, date e stato.

La paginazione è lato server e legge `?paged=N` dalla richiesta.

## Riferimento degli attributi

| Attributo | Predefinito | Tipo | Scopo |
| :--- | :--- | :--- | :--- |
| `limit` | `10` | int | Numero di prenotazioni da mostrare per pagina. |

## Stati vuoti

| Stato | Output |
| :--- | :--- |
| Venditore senza veicoli di proprietà | Elenco vuoto con suggerimento "nessun inventario ancora" |
| Venditore con veicoli ma senza prenotazioni | Elenco vuoto con suggerimento "nessuna prenotazione ancora" |
| Utente non venditore | Stringa vuota (silenziosa) |
| Utente non connesso | Avviso di errore di autenticazione (filtrato tramite `mhmrentiva_shortcode_auth_error`) |

## Dove si colloca nel pannello del venditore

Il pannello del venditore non costruisce più la sua scheda **Prenotazioni** a partire da questo shortcode: il pannello ha una propria scheda delle prenotazioni (Tutte, Imminenti, Passate, Annullate, una pagina **Dettagli** per ogni prenotazione), descritta in [Gestione venditori](/docs/vendor/vendor-management#vendor-panel). `[rentiva_vendor_bookings]` resta disponibile come semplice elenco per una pagina personalizzata destinata ai venditori connessi.

L'equivalente lato cliente è `[rentiva_my_bookings]` ([riferimento](./my-bookings)) — quello opera sul meta `_mhmrentiva_customer_user_id`, questo opera sull'autore del veicolo.

## Vedi anche

- [Shortcode del registro contabile del venditore](./vendor-ledger) — elenco delle transazioni finanziarie del venditore
- [Modulo di candidatura del venditore](./vendor-apply) — onboarding
- [Profilo pubblico del venditore](./vendor-profile) — la pagina pubblica di affidabilità
- [Shortcode "le mie prenotazioni" del cliente](./my-bookings) — la controparte lato cliente (percorso di query diverso)
- [Onboarding dei venditori](/docs/vendor/onboarding) — guida operativa
