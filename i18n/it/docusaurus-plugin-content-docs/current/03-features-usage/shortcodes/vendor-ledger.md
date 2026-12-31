---
title: "Registro del venditore"
description: "Guida all'uso e riferimento tecnico dello shortcode del registro finanziario lato venditore: cronologia paginata delle transazioni con filtri."
sidebar_position: 29
---
![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Funzionalità Pro
Questa pagina documenta una funzionalità dell'add-on **MHM Rentiva Pro**. Non fa parte dell'edizione gratuita
Lite su WordPress.org e richiede Pro installato insieme a Lite, oltre a una licenza valida.
Consulta [Edizioni — Lite e Pro](/docs/) per la suddivisione completa, oppure ottieni Pro su [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Scopo
Questa pagina documenta lo shortcode `[rentiva_vendor_ledger]`: il registro finanziario lato venditore che elenca ogni transazione (accrediti delle commissioni sulle prenotazioni, rimborsi, liquidazioni) sul conto del venditore corrente. Non è pensato per essere inserito in pagine pubbliche; il pannello del venditore ha una propria scheda **Guadagni e liquidazioni**.
:::

# 📊 Registro del venditore (transazioni finanziarie)

## Contenuti
- Cos'è questo shortcode
- Autenticazione e controllo del ruolo
- Tipi di transazione mostrati
- Uso nel frontend (filtri tramite URL)
- Paginazione
- Stati vuoti
- Dove si colloca nel pannello del venditore

## Cos'è questo shortcode

`[rentiva_vendor_ledger]` mostra la cronologia delle transazioni finanziarie del venditore (accrediti guadagnati per ogni prenotazione, rimborsi stornati e liquidazioni erogate), basandosi sul servizio centrale `Ledger`. Ogni riga mostra il tipo di transazione, la prenotazione correlata (se presente), l'importo (formattato secondo le impostazioni della valuta di WooCommerce) e la data e ora. La colonna **Stato** è mostrata nella lingua del sito.

Questo è il **registro trasparente** alla base della cifra dei guadagni del venditore nella bacheca. Quando un cliente prenota e paga uno dei veicoli del venditore, qui viene registrata automaticamente una voce di accredito; l'accredito va sempre al venditore proprietario del veicolo. Quando l'amministratore elabora una liquidazione, qui viene registrato un addebito corrispondente. Quando una prenotazione viene rimborsata, viene scritta una voce di storno a carico del venditore di cui si storna l'accredito, così il registro non va mai fuori bilancio. Il rimborso di un ordine mai pagato non scrive nulla finché l'ordine non viene pagato (a quel punto l'accredito e il rimborso vengono scritti insieme), e i veicoli propri del sito non scrivono alcuna riga.

## Autenticazione e controllo del ruolo

Lo shortcode esegue due controlli:

1. `is_user_logged_in()`: i visitatori anonimi ricevono una stringa vuota.
2. L'utente corrente deve avere il ruolo `rentiva_vendor`: gli utenti che non sono venditori vedono l'avviso "Accesso negato. Solo i venditori possono visualizzare il registro finanziario."

Il controllo Pro è **ereditato dalla pagina**: una collocazione tipica è una pagina per i venditori, che richiede la funzionalità Pro `vendor_marketplace`.

## Tipi di transazione mostrati

| Tipo | Origine | Direzione |
| :--- | :--- | :--- |
| Commissione sulla prenotazione | Scritta per ogni ordine pagato della prenotazione (acconto, saldo, variazione di prezzo) quando l'ordine è In lavorazione (pagamento alla consegna: Completato), a favore del proprietario del veicolo noleggiato. Un accredito il cui ordine smette di risultare pagato è **In sospeso** e non viene conteggiato da nessuna parte finché non lo sblocchi | Accredito (+) |
| Rimborso | Scritto quando l'ordine viene rimborsato, a fronte dell'accredito che storna | Addebito (−) |
| Liquidazione | L'invio della liquidazione da parte dell'amministratore scrive tramite `Ledger::debit()` | Addebito (−) |
| Rettifica manuale | Voci di registro manuali lato amministratore (rare) | Entrambe |

Il saldo corrente mostrato nella bacheca del venditore è `SUM(credits) - SUM(debits)` sul registro del venditore.

## Uso nel frontend

```shortcode
[rentiva_vendor_ledger]
```

Nessun attributo dello shortcode: lo shortcode legge invece i filtri dalla query string dell'URL, così ogni combinazione di filtri resta condivisibile, salvabile nei segnalibri e collegabile da un controllo di paginazione del venditore:

| Parametro della query | Scopo |
| :--- | :--- |
| `paged` | Numero di pagina (lato server, predefinito 1) |
| Altri argomenti di filtro | Tipo, intervallo di date, ID prenotazione: gestiti all'interno di `Ledger::query()` |

Lo shortcode convalida ogni parametro della query tramite helper dedicati `get_query_int()` / `get_query_string()`; il docblock riporta "complex shortcode wrappers limiting inputs securely via GET processing."

## Paginazione

Lato server. La dimensione predefinita della pagina è di **15 voci** per pagina; `?paged=N` fa avanzare. Il controllo di paginazione in fondo alla griglia mostrata mantiene tutti i filtri URL attivi, quindi passando alla pagina 2 restano applicati l'intervallo di date o il filtro per tipo che l'utente aveva impostato nella pagina 1.

## Stati vuoti

| Stato | Visualizzazione |
| :--- | :--- |
| Venditore senza ancora transazioni | Segnaposto "Nessuna transazione ancora" (es. venditore appena registrato) |
| Il filtro esclude tutte le righe | "Nessuna transazione corrisponde a questi filtri" con un link "Cancella filtri" |
| Utente non venditore | Avviso "Accesso negato. Solo i venditori possono visualizzare il registro finanziario." |
| Utente non connesso | Stringa vuota (silenziosa) |

## Dove si colloca nel pannello del venditore

Il pannello del venditore non costruisce più la sua schermata dei soldi a partire da questo shortcode: la sua scheda **Guadagni e liquidazioni** contiene le schede del saldo, un modulo di richiesta di liquidazione, la cronologia delle liquidazioni con le ricevute e i movimenti del conto, descritti in [Gestione dei venditori](/docs/vendor/vendor-management#vendor-panel). `[rentiva_vendor_ledger]` resta disponibile come semplice elenco di transazioni per una pagina del venditore personalizzata.

L'equivalente lato cliente per la cronologia delle transazioni è `[rentiva_payment_history]` ([riferimento](./payment-history)), che mostra i pagamenti del cliente anziché i guadagni del venditore.

## Architettura correlata

- **Servizio `Ledger`** (`MHMRentiva\Core\Financial\Ledger`): l'unica fonte attendibile per le transazioni del venditore. Tutte le scritture nel registro passano da questa classe, così il saldo corrente non si discosta mai.
- **`CommissionBridge`**: rimane in ascolto degli eventi di pagamento, completamento e rimborso di WooCommerce e scrive le voci di accredito e quelle di rimborso in direzione inversa, così la traccia di controllo resta bidirezionale.

## Vedi anche

- [Shortcode delle prenotazioni del venditore](./vendor-bookings): casella delle prenotazioni lato venditore
- [Shortcode della cronologia dei pagamenti del cliente](./payment-history): la controparte lato cliente
- [Onboarding dei venditori](/docs/vendor/onboarding): guida operativa
- [Documentazione del registro delle liquidazioni](/docs/vendor/payouts-ledger): flusso delle liquidazioni lato amministratore + modello contabile


## Registro delle modifiche
| Data | Versione | Nota |
|---|---|---|
| 02.12.2026 | Pro 6.7.1 | La colonna Stato è tradotta. |
| 01.12.2026 | Pro 6.7.0 | Commissione scritta per ogni ordine pagato allo stato In lavorazione; accrediti in sospeso; lo shortcode non fa più parte del pannello del venditore. |
| 18.11.2026 | Pro 6.5.0 | L'accredito va al proprietario del veicolo noleggiato; i rimborsi seguono l'accredito originale; origini corrette. |