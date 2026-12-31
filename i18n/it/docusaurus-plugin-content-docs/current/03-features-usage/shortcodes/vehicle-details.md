---
title: "Dettagli del veicolo"
description: "Guida all'uso e riferimento tecnico per il modulo Dettagli del veicolo."
sidebar_position: 20
---
![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Scopo
Questa pagina descrive il modulo Dettagli del veicolo come riferimento standard, coprendo sia gli aspetti tecnici sia quelli operativi.
:::

# 🚗 Dettagli del veicolo

## Indice
- Utilizzo
- Funzionalità
- Note per sviluppatori

Il modulo Dettagli del veicolo è progettato per gestire e presentare ai visitatori le informazioni di dettaglio del **veicolo** sulla piattaforma MHM Rentiva.

## Utilizzo

![Vista frontend di questo shortcode](/img/docs/screens/sc-vehicle-details.webp)

Per aggiungere questo modulo a qualsiasi pagina o articolo, usa lo shortcode seguente:

```shortcode
[rentiva_vehicle_details vehicle_id=""]
```

Puoi anche inserirlo visivamente dall'editor a blocchi di Gutenberg selezionando **"MHM Rentiva → Vehicle Details"**.

### Parametri

All'interno dello shortcode sono disponibili i seguenti parametri:

| Parametro | Predefinito | Descrizione |
| :--- | :--- | :--- |
| `vehicle_id` | `(empty)` | Controlla il comportamento del filtro delle **funzionalità** del modulo. |
| `show_gallery` | `1` | Attiva/disattiva la visibilità. `1` (attivo) o `0` (disattivo). |
| `show_features` | `1` | Controlla il comportamento di visualizzazione **generale** del modulo. |
| `show_pricing` | `1` | Controlla il comportamento di visualizzazione **generale** del modulo. |
| `show_booking` | `1` | Attiva/disattiva la visibilità. `1` (attivo) o `0` (disattivo). |
| `show_calendar` | `1` | Attiva/disattiva la visibilità. `1` (attivo) o `0` (disattivo). |
| `show_price` | `1` | Controlla il comportamento di visualizzazione **generale** del modulo. |
| `show_booking_button` | `1` | Controlla il comportamento di visualizzazione **generale** del modulo. |
| `show_favorite_button` | `1` | Controlla il comportamento di visualizzazione **generale** del modulo. |
| `show_compare_button` | `1` | Controlla il comportamento di visualizzazione **generale** del modulo. |
| `class` | `(empty)` | Controlla il comportamento del layout **generale** del modulo. |


## Funzionalità

### 📱 Design responsive
- **Mobile:** layout a colonna singola.
- **Tablet (sotto i 782px):** visualizzazione ottimizzata.
- **Desktop:** visualizzazione completa con il numero di colonne o la larghezza configurati.

### 🚀 Orientato alle prestazioni
- **Cache intelligente:** le query al database vengono ottimizzate e memorizzate nella cache dal sistema.
- **Caricamento condizionale:** le risorse statiche vengono accodate solo nelle pagine in cui il modulo è utilizzato.

## Buono a sapersi

- **Galleria:** le foto sono disposte in una griglia di due righe. Con cinque o più foto la prima è grande e quattro piccole le stanno accanto; quando ce ne sono più di cinque, l'ultimo quadrato riporta "Tutte le foto (N)". Con da una a quattro foto la griglia mantiene le stesse due righe (una foto occupa tutta la larghezza; con quattro si hanno una foto grande, due quadrati accanto e una foto larga sotto), così il riquadro di prenotazione non viene spinto in basso. Un clic apre il visualizzatore a schermo intero. Su un telefono le foto scorrono lateralmente con un contatore come "1 / 4".
- **Titolo nel browser:** la scheda del browser, un risultato di ricerca e un link condiviso mostrano il nome del veicolo seguito dal nome del sito. Quando l'indirizzo non indica alcun veicolo, la pagina mantiene il proprio titolo, e un plugin SEO che imposta da sé il titolo ne mantiene il controllo.
- **Date occupate:** se la pagina viene aperta con date già prenotate (ad esempio da una ricerca), la scheda di prenotazione mostra il prezzo giornaliero invece di un totale o di un acconto e, sotto "Veicoli alternativi", suggerisce fino a due veicoli simili liberi in quelle date. Ognuno ha un pulsante **Seleziona questo veicolo** che apre la pagina di quel veicolo con le stesse date. Quando il cliente cambia le date, disponibilità e prezzo si aggiornano subito.
- **Giorni bloccati nei calendari:** i calendari di ritiro e riconsegna della scheda contrassegnano i giorni bloccati da un'altra prenotazione e i giorni chiusi manualmente come fa il [modulo di prenotazione](./booking-form.md): in rosso, barrati, non selezionabili; l'intervallo di riconsegna non può attraversare un giorno bloccato; il giorno in cui inizia un altro noleggio è l'ultimo giorno possibile per la riconsegna, fino all'ora di inizio di quel noleggio; un giorno con solo un breve blocco resta disponibile prima e dopo il blocco.
- **Giorni di noleggio:** la scheda di prenotazione segue **Giorni di noleggio predefiniti** delle impostazioni di prenotazione (mai al di sotto del noleggio minimo), come la barra di ricerca.
- **Date passate o non valide:** un orario di ritiro già trascorso o una riconsegna precedente al ritiro non vengono prezzati; la scheda mostra il motivo ("L'orario di ritiro è già passato. Scegli una data o un orario successivi." / "La data di riconsegna deve essere successiva alla data di ritiro.").
- **Su smartphone:** la legenda della disponibilità (Selezionato, Parzialmente disponibile, Prenotato, Chiuso) va a capo su una seconda riga invece di fuoriuscire.
- **Formato dei numeri:** il chilometraggio e la cilindrata seguono la lingua della pagina ("18,500 km" e "1.6 L" in inglese, "18.500 km" e "1,6 L" in turco).
- **Fai una domanda su questo veicolo (Pro):** sotto il riquadro di prenotazione una riga indica chi risponde: il venditore (nome, valutazione e "Di solito risponde entro 2 ore" una volta che il venditore ha risposto almeno tre volte) oppure "Hai una domanda? Risponde la gestione del sito." Il pulsante **Fai una domanda su questo veicolo** apre il modulo della domanda in Il mio account > Messaggi; un visitatore che non ha effettuato l'accesso accede prima e poi torna al modulo. La riga non viene mostrata sui tuoi annunci né per un venditore a cui non è possibile scrivere. Vedi [Sistema di messaggistica](../messages.md).
- **Più lingue:** su un sito con Polylang o WPML il messaggio di disponibilità appare nella lingua di ciascun visitatore.
- **Aperta senza date:** la scheda di prenotazione parte da date in cui il veicolo è libero.
- **Veicolo sconosciuto:** l'indirizzo di un veicolo che non esiste, o non è pubblicato, mostra la pagina "pagina non trovata" (404) del tuo sito.
- **Veicolo di esempio:** i visitatori vedono **Questo è un veicolo di esempio e non può essere noleggiato.** al posto della scheda di prenotazione. Vedi [Veicoli di esempio](../setup-wizard.md#sample-vehicles).

## Note per sviluppatori

- **Struttura HTML:** tutti i contenitori iniziano con la classe `.mhm-rentiva-vehicle-details-wrapper`.
- **Personalizzazione:** le variabili CSS (`--mhm-color-primary`, ecc.) vengono ereditate dal file globale `css-variables.css`.

## Riepilogo della sezione
- La pagina Dettagli del veicolo è stata allineata alla struttura standard della documentazione con intestazioni di riferimento coerenti.

## Registro delle modifiche
| Data | Versione | Nota |
|---|---|---|
| 27.12.2026 | 6.8.0 | Si apre su date libere; un veicolo sconosciuto risponde con 404; avviso per il veicolo di esempio. |
| 15.12.2026 | 6.6.2 | I calendari della scheda contrassegnano i giorni bloccati da un'altra prenotazione e i giorni chiusi manualmente. |
| 02.12.2026 | 6.5.1 | La scheda di prenotazione segue Giorni di noleggio predefiniti. |
| 01.12.2026 | 6.5.0 / Pro 6.7.0 | Galleria con da una a quattro foto, nome del veicolo nel titolo del browser, "Fai una domanda su questo veicolo" sotto il riquadro di prenotazione. |
| 18.11.2026 | 6.4.0 | Suggerimenti per date occupate, messaggi sulle date, formato dei numeri e messaggio di disponibilità multilingue. |
| 23.04.2026 | 4.27.2 | Aggiunta la traduzione inglese. |
| 19.03.2026 | 4.21.0-docs | Pagina ordinata alfabeticamente e aggiunto un segnaposto per l'immagine. |
