---
id: vip-transfer
title: "Modulo VIP Transfer"
sidebar_label: "VIP Transfer"
sidebar_position: 10
slug: /features-usage/vip-transfer
---

![Versione](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Aggiornato](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Funzionalità Pro
Questa pagina documenta una funzionalità dell'add-on **MHM Rentiva Pro**. Non fa parte dell'edizione gratuita
Lite su WordPress.org e richiede Pro installato insieme a Lite, oltre a una licenza valida.
Consulta [Edizioni — Lite vs Pro](/docs/) per la suddivisione completa, oppure ottieni Pro su [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

Il modulo VIP Transfer è pensato per gestire i servizi di trasporto con autista (transfer aeroportuali, viaggi intercity, ecc.) separatamente dai normali noleggi di veicoli. Questo modulo si basa su prezzi per percorso e sul controllo della capienza.

---

## Località e percorsi

Usa **MHM Rentiva > Località** per definire i punti che servi e i prezzi tra di essi. La schermata ha due schede:

1. **Località:** I luoghi in cui i transfer iniziano o terminano (aeroporto, hotel, centro città, ecc.), vedi [Gestione delle località](./locations.md).
2. **Percorsi:** Il collegamento tra due luoghi con un prezzo fisso o un prezzo per chilometro, una fascia di prezzo per i venditori e la possibilità di aggiungere il viaggio di ritorno in un unico passaggio, vedi [Percorsi di transfer](./transfer-routes.md).

Una località in uso e un percorso offerto da un veicolo non possono essere eliminati.

---

## Capienza e compatibilità dei veicoli

Il fattore più importante nelle prenotazioni di transfer è il numero di passeggeri e di bagagli.
- **Numero di passeggeri:** Il filtro si basa sui posti a sedere indicati nella scheda del veicolo.
- **Capacità bagagli:** Il numero di bagagli indicato nel modulo di prenotazione viene confrontato con il volume bagagli del veicolo.

:::warning Importante
Se un veicolo è un "Minibus VIP" con capienza di 8 persone, non apparirà nei risultati quando cerca un gruppo di 10 persone.
:::

---

## Ricerca per percorso

- I veicoli vengono filtrati in base ai percorsi che corrispondono ai punti di ritiro e di riconsegna selezionati.
- Se esiste un prezzo del venditore, viene usato quello; altrimenti si applica il prezzo del percorso.
- La capienza di passeggeri e bagagli viene verificata automaticamente.

---

## Cosa vede il cliente

1. **Ricerca:** La [barra di ricerca](./shortcodes/transfer-search.md) ha **Da** e **Punto di arrivo** (con un pulsante per scambiarli), **Data**, **Ora** e un unico pulsante **Passeggeri e bagagli** che apre i contatori per adulti, bambini, bagagli grandi e bagagli piccoli.
2. **Risultati:** La [pagina dei risultati](./shortcodes/transfer-results.md) mostra il percorso e la ricerca, con **Modifica ricerca**, un filtro per tipo di veicolo, l'ordinamento per prezzo o capienza e una vista a elenco o a griglia. Ogni veicolo ha una propria scheda con il prezzo totale e, per più passeggeri, il prezzo a persona. Un veicolo di un venditore riporta un'etichetta **Concessionario** con il nome del venditore (un link al profilo del venditore) e la valutazione.
3. **Servizi aggiuntivi e volo:** **Seleziona** apre la finestra **Completa il tuo viaggio**. Per un ritiro in aeroporto chiede prima il numero di volo; sotto, sono elencati i servizi aggiuntivi per i transfer con i relativi prezzi e un totale aggiornato. **Continua senza servizi aggiuntivi** salta quelli facoltativi; i servizi aggiuntivi obbligatori vengono comunque aggiunti.
4. **Pagamento:** Il veicolo e i suoi servizi aggiuntivi vanno nel carrello di WooCommerce. L'acconto viene mostrato nel carrello e al checkout.
5. **Conferma:** Nel pannello di amministrazione compare una prenotazione di tipo "Transfer".

Le schede dei [percorsi popolari](./shortcodes/popular-routes.md) nella tua home page portano a questa ricerca con il percorso già scelto.

### Servizi aggiuntivi per i transfer

Un servizio aggiuntivo per i transfer è un normale servizio aggiuntivo il cui tipo è **Solo transfer** o **Entrambi**.

- **Quantità massima:** Quando la **Quantità massima** di un servizio aggiuntivo è superiore a 1, la finestra mostra un selettore di quantità e il prezzo viene moltiplicato per essa. La riga del carrello e dell'ordine riporta, ad esempio, "Seggiolino × 2".
- **Seggiolino:** Nella schermata di modifica del servizio aggiuntivo, spunta **Seggiolino: in un transfer con bambini è già selezionato**. Quando la ricerca include bambini, quel servizio aggiuntivo è già spuntato, con un seggiolino per bambino fino alla sua quantità massima, anche quando è obbligatorio. Il cliente può togliere la spunta. La **Nota per il cliente** sottostante viene mostrata con il servizio aggiuntivo; se la lasci vuota, viene mostrata una nota sulla norma di legge (i bambini sotto i 150 cm e i 36 kg necessitano di un seggiolino, mentre sopra i 135 cm possono usare la cintura di sicurezza sui sedili posteriori).

---

## ✈️ Ritiro in aeroporto {#airport-pickup}

Quando un transfer parte da una località di tipo **Aeroporto**, la prenotazione può includere un numero di volo e un intervallo di attesa gratuita, e un ritardo del volo segnalato sposta il ritiro.

### Impostazioni

In **MHM Rentiva > Impostazioni > Impostazioni transfer**, la sezione **Ritiro in aeroporto** contiene:

- **Attesa gratuita (minuti):** Quanto tempo l'autista attende senza costi dopo l'orario di atterraggio. 0 significa nessuna attesa gratuita. Il valore massimo impostabile è 240.
- **Tariffa di attesa dopo il tempo gratuito:** Un importo ogni 15 minuti, nella valuta del sito. Viene mostrato solo a titolo informativo ed è pagato all'autista; il sito non lo incassa. Lascialo vuoto per nascondere la riga della tariffa.
- **Chiedi il numero di volo:** Mostra un campo facoltativo per il numero di volo.

Le modifiche si applicano solo alle nuove prenotazioni. Una prenotazione mantiene le condizioni di attesa mostrate al cliente.

### Cosa vede il cliente

Nella finestra **Completa il tuo viaggio**, un ritiro in aeroporto mostra **Il tuo volo** con il campo facoltativo **Numero di volo** (codice della compagnia aerea e numero, ad esempio TK 1984). Sotto, il cliente legge che un volo in ritardo sposta il ritiro senza costi, quanti minuti gratuiti sono inclusi e la tariffa per l'attesa ulteriore. Il numero di volo viene salvato nella prenotazione. Se disattivi **Chiedi il numero di volo**, non viene né chiesto né conservato.

Il tempo di attesa viene riservato nel calendario del veicolo, ma al cliente viene mostrato l'orario di fine della prenotazione senza di esso.

### Segnalare un ritardo

Un amministratore segnala un ritardo dal riquadro **Segnala ritardo** nella schermata della prenotazione. Il riquadro compare sui ritiri in aeroporto in attesa o confermati, finché non sono trascorsi l'orario di ritiro previsto più l'attesa gratuita. Il venditore del veicolo può fare lo stesso con **Segnala ritardo** nella pagina della prenotazione nel pannello del venditore; un venditore il cui account non è attivo non può farlo.

1. Inserisci il **Nuovo atterraggio stimato** (data e ora). La data parte dal giorno previsto; modificala per un atterraggio dopo la mezzanotte. Non può essere anteriore a quella prevista.
2. Facoltativamente, aggiungi una nota.
3. Il riquadro mostra in anteprima il nuovo orario di ritiro e se si **sovrappone** alla prenotazione successiva del veicolo, margine incluso.
4. **Salva ritardo.** La prenotazione viene salvata anche quando si sovrappone. **Rimuovi ritardo** ripristina la prenotazione.

Ritiro e riconsegna si spostano insieme all'interno della prenotazione. Al cliente non viene inviata alcuna e-mail; **Il mio account** mostra l'orario di ritiro previsto e quello nuovo. Modificare a mano le date della prenotazione, o assegnarle un altro veicolo, rimuove la registrazione del ritardo.

### Sovrapposizioni con la prenotazione successiva

Quando un ritardo invade la prenotazione successiva sullo stesso veicolo:

- l'amministratore e il venditore ricevono un'e-mail ("Un ritardo del volo invade la prenotazione #…"),
- l'elenco delle prenotazioni mostra un riquadro e la voce di menu **Prenotazioni** un contatore,
- il riquadro **Operazioni transfer** nella bacheca di WordPress elenca le sovrapposizioni e i ritiri in aeroporto delle prossime 24 ore.

Una nuova sovrapposizione viene segnalata anche quando è causata da una modifica del margine.

:::tip Usa un cron di sistema
I controlli delle sovrapposizioni e i promemoria descritti sotto vengono eseguiti tramite WP-Cron, che funziona solo quando il sito riceve visitatori. Su un sito poco frequentato, configura un vero cron di sistema (ad esempio `wp cron event run --due-now` ogni minuto).
:::

### Assegnare un altro veicolo alla prenotazione successiva

Una sovrapposizione può essere risolta spostando la prenotazione successiva su un altro veicolo. Apri la prenotazione che si sovrappone (dalla schermata della prenotazione, dall'elenco o dal riquadro della bacheca) e scegli **Assegna un veicolo**. Può farlo l'amministratore, o il venditore attivo proprietario del veicolo, per una prenotazione in attesa o confermata che non è ancora iniziata.

- La finestra elenca i veicoli idonei, contrassegnati come **Stessa classe** o **Classe superiore**. I veicoli non idonei sono elencati sotto **Non elencati** con il motivo. Un veicolo è idoneo quando appartiene alla stessa flotta (lo stesso venditore, o quella del sito), si trova nella stessa città, ha lo stesso cambio e almeno lo stesso numero di posti, è della stessa classe o di una classe superiore (nessun veicolo con un prezzo giornaliero inferiore) ed è libero per le date della prenotazione, margine incluso.
- Il pagamento del cliente e i guadagni del venditore non cambiano.
- Il cliente riceve un'e-mail con **Approvo** e **Non approvo**. I pulsanti aprono una pagina di approvazione (non serve accedere) in cui il cliente dà la sua risposta; la stessa risposta può essere data in Il mio account. Il link funziona fino all'orario di ritiro.
- La prenotazione resta nello stato **Confermato**, con un badge accanto: **Cambio di veicolo in attesa di approvazione**, **Cliente ha approvato**, **Cliente non ha approvato** o **Nessuna risposta, il nuovo veicolo resta**.
- Se il cliente rifiuta, la sovrapposizione resta aperta: assegna un altro veicolo, oppure annulla con un rimborso completo effettuato a mano. Nulla viene annullato o rimborsato automaticamente. Se il cliente non risponde entro l'orario di ritiro, il nuovo veicolo resta.
- Due ore prima del ritiro, quando il cliente ha rifiutato o non è stato possibile inviare l'e-mail, il team riceve un'e-mail "Chiama il cliente".
- Se il cliente non ha un indirizzo e-mail, conferma di avergli parlato per telefono e spunta quella casella; la prenotazione viene contrassegnata come "Confermato per telefono (dichiarato)".

Le tre e-mail (cliente, venditore e amministratore, e il promemoria di chiamata) possono essere modificate nella schermata dei modelli e-mail.

Se l'add-on che gestisce un link di approvazione non è attivo (Pro disattivato o licenza scaduta), il link apre una semplice pagina "Questo link non è più valido.".

---

<div style={{ border: '1px solid #e5e7eb', padding: '20px', borderRadius: '8px', background: '#f9fafb', marginBottom: '20px' }}>
  <strong>IMMAGINE IN ARRIVO: Modulo di ricerca transfer</strong><br/>
  <em>Vista frontend del motore di ricerca dei transfer.</em>
</div>

---

### Riepilogo della sezione
- **Transfer** è un modulo incentrato su percorsi e capienza.
- **I prezzi** possono essere fissi o basati sulla distanza.
- **I limiti di capienza** (passeggeri/bagagli) vengono applicati automaticamente dal sistema.
- **I ritiri in aeroporto** prevedono un numero di volo, un intervallo di attesa gratuita e la segnalazione di un ritardo del volo; una sovrapposizione può essere risolta assegnando un altro veicolo alla prenotazione successiva.

### Registro delle modifiche
| Data | Versione | Nota |
| :--- | :--- | :--- |
| 01.12.2026 | Pro 6.7.0 | Ricerca, risultati e finestra dei servizi aggiuntivi ridisegnati; quantità dei servizi aggiuntivi e impostazione del seggiolino; ritiro in aeroporto con numero di volo, intervallo di attesa, segnalazione dei ritardi, avvisi di sovrapposizione e cambio di veicolo; Località e Percorsi in un'unica schermata. |
| 23.04.2026 | 4.27.2 | Documentazione sincronizzata con la versione attuale del plugin. |
| 26.03.2026 | 4.23.0 | Aggiunti motore di ricerca per percorso, prezzi dei venditori, max_price e gerarchia Città-Punto. |
| 18.03.2026 | 4.21.2 | Contenuto aggiornato al modello ibrido. |
| 26.02.2026 | 4.21.0 | Prima versione creata. |
