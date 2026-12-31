---
title: "Modulo di contatto"
description: "Guida all'uso e riferimento tecnico per il modulo Modulo di contatto."
sidebar_position: 10
---
![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Scopo
Questa pagina descrive il modulo Modulo di contatto come riferimento standard, trattandone sia gli aspetti tecnici sia quelli operativi.
:::

# 🚗 Modulo di contatto

## Indice
- Utilizzo
- Parametri
- Protezione dallo spam
- Leggere i messaggi
- Note per sviluppatori

Il Modulo di contatto permette ai visitatori di scriverti dal tuo sito. Ogni messaggio viene salvato in **MHM Rentiva > Messaggi di contatto** e ti viene inviato via e-mail.

## Utilizzo

![Vista frontend di questo shortcode](/img/docs/screens/sc-contact.webp)

Per aggiungere questo modulo a qualsiasi pagina o articolo, usa lo shortcode seguente:

```shortcode
[rentiva_contact]
```

Puoi anche inserirlo visivamente dall'editor a blocchi di Gutenberg selezionando **"MHM Rentiva → Modulo di contatto"**. La procedura guidata di configurazione crea una pagina Modulo di contatto per te.

### Parametri

| Parametro | Predefinito | Descrizione |
| :--- | :--- | :--- |
| `type` | `general` | Tipo di modulo: `general`, `booking`, `support` o `feedback`. |
| `show_topic_selector` | `1` | Permette al visitatore di scegliere l'argomento. Imposta `0` per mantenere `type` fisso. |
| `title` | vuoto | Titolo personalizzato. |
| `description` | vuoto | Descrizione personalizzata. |
| `show_phone` | `1` | Mostra il campo del telefono. |
| `show_company` | `0` | Mostra il campo dell'azienda. |
| `show_vehicle_selector` | `0` | Mostra un selettore del veicolo (per richieste di prenotazione). |
| `show_priority` | `0` | Mostra il selettore della priorità (per richieste di assistenza). |
| `show_attachment` | `1` | Mostra il campo per allegare file. |
| `show_booking_id_field` | `0` | Mostra il campo del numero di prenotazione. |
| `show_company_info` | `1` | Mostra il riquadro con le informazioni di contatto (compilate in **Impostazioni > Generale > Brand e informazioni di contatto**). |
| `redirect_url` | vuoto | Pagina da aprire dopo un invio riuscito (solo sullo stesso sito). |
| `success_message` | vuoto | Sostituisce il testo di conferma predefinito. |
| `email_to` | vuoto | Invia i messaggi di questo modulo a un altro indirizzo invece che al destinatario predefinito. |
| `auto_reply` | `1` | Invia al visitatore una risposta automatica. |
| `theme` | `default` | `default`, `compact` o `detailed`. |
| `class` | vuoto | Classe CSS aggiuntiva. |

## Protezione dallo spam

Il modulo non richiede alcuna configurazione e non chiede al visitatore di risolvere nulla. Un messaggio che sembra spam viene salvato con lo stato **Spam** e non viene inviata alcuna e-mail né risposta automatica; il visitatore vede la normale risposta di "ricevuto", così un bot non scopre nulla. Un messaggio viene considerato spam quando:

- un campo trappola nascosto è stato compilato;
- viene inviato troppo presto dopo l'apertura della pagina;
- corrisponde all'elenco di WordPress in **Impostazioni > Discussione > Chiavi di commento non consentite**;
- contiene più link di quelli consentiti;
- lo stesso messaggio è arrivato dallo stesso indirizzo negli ultimi 10 minuti;
- Akismet, se è installato e ha una chiave, lo contrassegna come spam.

Due limiti si impostano in **MHM Rentiva > Impostazioni > Generale > Brand e informazioni di contatto**:

- **Secondi minimi prima dell'invio** (predefinito 3, 0 lo disattiva): un modulo o una nuova recensione inviati prima di questo tempo dall'apertura della pagina vengono considerati opera di un bot.
- **Numero massimo di link in un messaggio** (predefinito 3): un messaggio con più link di questo valore finisce in Spam. Con 0, basta un qualsiasi link.

La stessa sezione contiene **Consenso all'informativa sulla privacy**: quando è attivo, i mittenti devono spuntare una casella relativa all'informativa sulla privacy prima dell'invio.

## Leggere i messaggi

Apri **MHM Rentiva > Messaggi di contatto**. I messaggi sono elencati come Nuovo, Letto o Risposto; i messaggi intercettati si trovano nel filtro **Spam**, con il motivo indicato su ciascuno. Se un messaggio non è spam, usa **Non è spam** e diventerà un normale messaggio nuovo (in quel momento non viene inviata alcuna e-mail). Il filtro per tipo offre gli stessi tipi del modulo; Supporto tecnico compare solo quando esiste un messaggio di quel tipo. Un messaggio inviato da un cliente che ha effettuato l'accesso per una delle proprie prenotazioni mostra la prenotazione selezionata.

## Funzionalità

### 📱 Design responsive
- **Mobile:** layout a colonna singola.
- **Tablet (sotto 782px):** vista ottimizzata.
- **Desktop:** vista completa con il numero di colonne o la larghezza configurati.

### 🚀 Orientato alle prestazioni
- **Caricamento condizionale:** le risorse statiche vengono accodate solo nelle pagine in cui il modulo è utilizzato.
- Il modulo contiene un token di sicurezza, quindi non viene memorizzato nella cache HTML della pagina.

## Note per sviluppatori

- **Struttura HTML:** tutti i contenitori iniziano con la classe `.mhm-rentiva-contact-wrapper`.
- **Personalizzazione:** le variabili CSS (`--mhm-color-primary`, ecc.) sono ereditate dal file globale `css-variables.css`.
- **Filtri:** `mhmrentiva_contact_min_seconds`, `mhmrentiva_contact_max_links`, `mhmrentiva_contact_spam_reason` e `mhmrentiva_contact_attachment_max_bytes`.

## Riepilogo della sezione
- Il modulo è protetto dallo spam fin da subito; controlla il filtro **Spam** se un messaggio sembra mancare.

## Registro delle modifiche
| Data | Versione | Nota |
|---|---|---|
| 18.11.2026 | 6.4.0 | Protezione dallo spam, opzione di consenso alla privacy, filtro spam e collegamento alla prenotazione in Messaggi di contatto; tabella dei parametri completata. |
| 23.04.2026 | 4.27.2 | Aggiunta la traduzione inglese. |
| 19.03.2026 | 4.21.0-docs | Pagina ordinata alfabeticamente e aggiunto segnaposto per l'immagine. |
