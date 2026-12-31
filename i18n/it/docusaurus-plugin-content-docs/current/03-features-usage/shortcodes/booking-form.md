---
title: "Modulo di prenotazione"
description: "Guida all'uso e riferimento tecnico per il modulo Booking Form."
sidebar_position: 8
---
![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Scopo
Questa pagina descrive il modulo Booking Form come riferimento standard, trattandone sia gli aspetti tecnici sia quelli operativi.
:::

# 🚗 Modulo di prenotazione

## Indice
- Utilizzo
- Funzionalità
- Note per sviluppatori

Il modulo Booking Form è pensato per gestire e presentare ai visitatori i processi di **prenotazione** sulla piattaforma MHM Rentiva.

## Utilizzo

![Vista frontend di questo shortcode](/img/docs/screens/sc-booking-form.webp)

Per aggiungere questo modulo a una pagina o a un articolo, usa lo shortcode seguente:

```shortcode
[rentiva_booking_form vehicle_id=""]
```

Puoi anche inserirlo visivamente dall'editor a blocchi di Gutenberg selezionando **"MHM Rentiva → Booking Form"**.

### Parametri

All'interno dello shortcode sono disponibili i seguenti parametri:

| Parametro | Predefinito | Descrizione |
| :--- | :--- | :--- |
| `vehicle_id` | `(empty)` | Controlla il comportamento del filtro delle **funzionalità** del modulo. |
| `start_date` | `(empty)` | Controlla il comportamento di visualizzazione **generale** del modulo. |
| `end_date` | `(empty)` | Controlla il comportamento del **flusso di lavoro** del modulo. |
| `show_vehicle_selector` | `1` | Controlla il comportamento di visualizzazione **generale** del modulo. |
| `default_days` | `(from settings)` | Controlla il comportamento del **flusso di lavoro** del modulo. |
| `show_addons` | `1` | Interruttore di visibilità. `1` (attivo) o `0` (disattivo). |
| `class` | `(empty)` | Controlla il comportamento del layout **generale** del modulo. |
| `redirect_url` | `(empty)` | Controlla il comportamento del **flusso di lavoro** del modulo. |
| `enable_deposit` | `1` | Interruttore di visibilità. `1` (attivo) o `0` (disattivo). |
| `form_title` | `(empty)` | Controlla il comportamento dei **contenuti** del modulo. |
| `show_vehicle_info` | `1` | Interruttore di visibilità. `1` (attivo) o `0` (disattivo). |
| `show_time_select` | `1` | Interruttore di visibilità. `1` (attivo) o `0` (disattivo). |

### Acconto e pagamento residuo

Quando **Pagamento residuo** è impostato su **Online, entro la fine del periodo di cancellazione gratuita** (vedi [Pagamento residuo](../../02-core-configuration/payments.md#remaining-payment)), l'opzione di acconto riporta "Paga subito l'acconto e l'importo residuo online prima della fine del periodo di cancellazione gratuita". L'opzione di acconto non viene offerta quando il ritiro è più vicino delle ore di cancellazione gratuita più 24 ore; il cliente paga l'intero importo. Una prenotazione effettuata in questo modo viene pagata separatamente: non può condividere il carrello con altri articoli e non è possibile usare coupon.


## Funzionalità

### 📱 Design responsive
- **Mobile:** layout a colonna singola.
- **Tablet (sotto 782px):** visualizzazione ottimizzata.
- **Desktop:** visualizzazione completa con il numero di colonne o la larghezza configurati.

### 🚀 Orientato alle prestazioni
- **Cache intelligente:** le query al database sono ottimizzate e memorizzate nella cache dal sistema.
- **Caricamento condizionale:** le risorse statiche vengono accodate solo nelle pagine in cui il modulo è utilizzato.

## Da sapere

### Contratto di noleggio
Se attivi **Richiedi il contratto di noleggio** (vedi [Impostazioni prenotazione](../../02-core-configuration/booking-settings.md)), il modulo mostra una sezione **Contratto di noleggio** sotto i servizi aggiuntivi: un riquadro di testo scorrevole e una casella di controllo **Ho letto e accetto il contratto di noleggio.**. Un cliente che non la spunta vede "Per completare la prenotazione, accetta il contratto di noleggio." e la prenotazione viene rifiutata, nel browser e di nuovo sul server. La data e l'ora dell'accettazione e la versione del testo vengono salvate con la prenotazione. Il messaggio compare una sola volta, sotto il riquadro, e il focus della tastiera si sposta su di esso.

Se modifichi il testo mentre un cliente ha già la pagina aperta (o una sua copia in cache), il suo invio viene rifiutato con "Il contratto di noleggio è cambiato. Ricarica la pagina e rivedilo prima di prenotare." e il cliente rilegge il nuovo testo. Il contratto non viene mostrato per le prenotazioni di transfer.

### Date di riconsegna e di ritiro
- Se la riconsegna è precedente (o uguale) al ritiro, il modulo indica "La data di riconsegna deve essere successiva alla data di ritiro." e mantiene bloccato **Effettua prenotazione** finché le date non vengono corrette.
- Un orario di ritiro già trascorso non può essere calcolato né prenotato da un cliente: "L'orario di ritiro è già passato. Scegli una data o un orario successivi." Un amministratore può comunque inserire manualmente una prenotazione passata.

### Orari e date accettati dal modulo
- Gli orari di ritiro e riconsegna sono elencati a intervalli di mezz'ora, quindi un ritiro alle 10:30 scelto nella pagina del veicolo viene mantenuto.
- Se il modulo viene aperto con una data di ritiro non prenotabile (passata, in giornata quando questa opzione è disattivata, o troppo in là nel tempo), ne indica il motivo e parte con le date vuote.
- La data di riconsegna può essere successiva al limite di prenotazione anticipata, fino al numero massimo di giorni di noleggio. Un noleggio lungo che inizia entro il limite non viene accorciato.
- I visitatori non possono scegliere un [veicolo di esempio](../setup-wizard.md#sample-vehicles).

### Giorni occupati dal veicolo
Una volta scelto un veicolo, i calendari di ritiro e riconsegna mostrano ciò che mostra il calendario della pagina del veicolo. I giorni occupati da un'altra prenotazione e i giorni che hai chiuso manualmente sono rossi, barrati e non selezionabili.

- **Ritiro:** il giorno in cui inizia un altro noleggio non può essere selezionato. Il giorno in cui un noleggio termina ("libero dopo \<time>") sì.
- **Riconsegna:** una volta scelto il ritiro, l'intervallo non può superare il primo giorno occupato. I giorni liberi oltre quel punto sono grigi: non sono prenotati, sono solo irraggiungibili con questo ritiro.
- Il giorno in cui inizia un altro noleggio può essere l'ultimo giorno di riconsegna se l'orario di riconsegna non è successivo all'orario fino al quale il calendario mostra quel giorno come libero: l'inizio di quel noleggio, o prima se hai impostato un intervallo di margine tra i noleggi.
- Un giorno con solo un breve blocco al suo interno (qualche ora, ad esempio una prenotazione inserita dallo staff) resta disponibile per una riconsegna prima di quel blocco e per un ritiro dopo di esso.

Il controllo dei conflitti sul server non cambia.

### Quando il veicolo è occupato
Se il veicolo scelto è prenotato per quelle date, il modulo indica "Il veicolo selezionato non è disponibile, ma possiamo suggerirti veicoli simili:" ed elenca i veicoli liberi per le stesse date, ciascuno con un pulsante **Seleziona questo veicolo** che mantiene le date.

:::info Cache delle pagine dopo l'aggiornamento alla 6.4.0
Svuota una volta la cache delle pagine dopo l'aggiornamento. Vedi [Prestazioni e cache](../../06-faq/performance-cache.md).
:::

## Note per sviluppatori

- **Struttura HTML:** tutti i contenitori iniziano con la classe `.mhm-rentiva-booking-form-wrapper`.
- **Personalizzazione:** le variabili CSS (`--mhm-color-primary`, ecc.) vengono ereditate dal file globale `css-variables.css`.

## Riepilogo della sezione
- La pagina Booking Form è stata allineata alla struttura standard della documentazione con intestazioni di riferimento coerenti.

## Registro delle modifiche
| Data | Versione | Nota |
|---|---|---|
| 27.12.2026 | 6.8.0 | Orari a intervalli di mezz'ora; una data di ritiro rifiutata apre un modulo vuoto con il motivo; data di riconsegna oltre il limite di prenotazione anticipata; veicoli di esempio. |
| 15.12.2026 | 6.6.2 | I calendari di ritiro e riconsegna mostrano i giorni occupati da un'altra prenotazione e i giorni chiusi manualmente. |
| 02.12.2026 | 6.5.1 | Il messaggio sul contratto viene mostrato una sola volta sotto il riquadro e riceve il focus. |
| 18.11.2026 | 6.4.0 | Documentati contratto di noleggio, controlli sulle date e suggerimenti di veicoli simili. |
| 01.12.2026 | 6.5.0 | Testo e regole dell'opzione di acconto con pagamento residuo online. |
| 11.10.2026 | 6.2.0 | `min_days`, `max_days`, `show_payment_options` e `default_payment` rimossi: la 6.2.0 non li legge più; le impostazioni globali restano valide. |
| 23.04.2026 | 4.27.2 | Aggiunta la traduzione inglese. |
| 19.03.2026 | 4.21.0-docs | Pagina ordinata alfabeticamente e aggiunto un segnaposto per l'immagine. |
