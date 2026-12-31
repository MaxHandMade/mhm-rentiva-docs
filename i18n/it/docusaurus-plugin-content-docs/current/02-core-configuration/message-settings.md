---
id: message-settings
title: "Impostazioni dei messaggi"
sidebar_label: "Impostazioni dei messaggi"
sidebar_position: 10
slug: /core-configuration/message-settings
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Funzionalità Pro
Questa pagina documenta una funzionalità dell'add-on **MHM Rentiva Pro**. Non fa parte dell'edizione gratuita
Lite su WordPress.org e richiede Pro installato insieme a Lite, oltre a una licenza valida.
Consulta [Edizioni — Lite vs Pro](/docs/) per la suddivisione completa, oppure ottieni Pro su [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

La scheda Impostazioni dei messaggi è il punto in cui configuri il sistema di chat interno tra clienti e personale, le preferenze di notifica e le categorie del flusso di lavoro. Vi accedi da **MHM Rentiva > Impostazioni > Impostazioni dei messaggi**. Anche la schermata **MHM Rentiva > Messaggi** contiene un link **Impostazioni dei messaggi**; la sua pagina ha le schede **Email**, **Categorie**, **Stati** e **Domande dei clienti** e salva nelle stesse impostazioni.

:::important Funzionalità Pro
Il sistema di messaggistica è disponibile come parte del pacchetto Premium. La tua licenza deve supportare questa funzionalità affinché le impostazioni siano attive.
:::

---

## 🛠️ Strumenti di gestione

- **Reimposta conversazioni:** cancella definitivamente tutta la cronologia dei messaggi dal database (usato per la pulizia operativa).
- **Reimposta questa scheda:** ripristina le impostazioni dei messaggi ai valori predefiniti di fabbrica.

---

## 📂 Schede delle impostazioni

Il sistema di messaggistica si configura in quattro sezioni principali:

### 1. Notifiche
- **Email di gestione:** l'indirizzo di destinazione per gli avvisi al personale (se lasciato vuoto, viene usata l'email generale dell'amministratore).
- **Nome mittente:** il nome del mittente mostrato nelle email di notifica dei messaggi (se lasciato vuoto, viene usato il nome del sito).
- **Avvisa lo staff dei nuovi messaggi dei clienti:** invia al personale un avviso via email quando arriva un nuovo messaggio da un cliente.
- **Notifica i clienti delle risposte dello staff:** invia al cliente un'email quando il personale risponde a un messaggio.

### 2. Regole di sistema
- **Visibilità nella bacheca:** attiva il widget dei messaggi nella Bacheca di WordPress.
- **Capacità del widget:** definisce quanti messaggi recenti vengono elencati nella Bacheca (predefinito: 5, da 1 a 20).
- **Risposta automatica:** invia al cliente un'email automatica di conferma di ricezione quando invia un messaggio (disattivata per impostazione predefinita).

### 3. Categorie
Permette di classificare i messaggi per argomento. Le categorie predefinite sono:
- Generale, Prenotazione, Pagamento, Supporto tecnico, Reclamo, Suggerimento.
- *Puoi rinominare o eliminare le categorie e aggiungerne di nuove con **Aggiungi categoria**.*

### 4. Stati del flusso di lavoro
Usati per tracciare il ciclo di vita dei messaggi:
- In attesa, Risposto, Chiuso.
- *I tre stati sono fissi; puoi rinominare il modo in cui ciascuno viene mostrato. L'urgenza si imposta con la priorità del messaggio (Normale, Alta, Urgente), non con uno stato.*

:::note Messaggi del modulo di contatto
I messaggi inviati tramite il modulo di contatto del sito web sono un elenco separato (**MHM Rentiva > Messaggi di contatto**) con una propria protezione antispam; consulta [Modulo di contatto](../03-features-usage/shortcodes/contact.md).
:::

---

## Domande dei clienti {#customer-questions}

Questa impostazione stabilisce chi riceve la domanda di un cliente sul veicolo o sul profilo di un venditore. Si trova nella scheda **Domande dei clienti** di **MHM Rentiva > Messaggi > Impostazioni dei messaggi**.

- **Al venditore del veicolo** (predefinito): la domanda va a quel venditore; tu vedi ogni conversazione e puoi scriverci. Le domande sui veicoli del sito stesso e le domande generali arrivano comunque a te.
- **Alla gestione del sito:** ogni domanda arriva a te. Le conversazioni già aperte con un venditore proseguono.

Senza il marketplace dei venditori ogni domanda va alla gestione del sito, e la scheda lo indica. Quando si aggiorna un sito che usava già i messaggi, un avviso ti comunica una sola volta che ora le domande vanno al venditore. Salvando questa scheda o scegliendo **Ignora** l'avviso viene rimosso. Il link **Cambia** sopra l'elenco nella schermata Messaggi apre questa scheda.

Consulta [Sistema di messaggistica](../03-features-usage/messages.md#who-gets-a-customers-question) per sapere cosa succede dopo.

---

### 🖼️ IMMAGINE: PANNELLO IMPOSTAZIONI DEI MESSAGGI
*(Scheda Impostazioni > Impostazioni dei messaggi, area di gestione delle categorie e delle notifiche)*

---

### Riepilogo della sezione
- Usa **Notifiche** per massimizzare la possibilità di rispondere immediatamente alle richieste dei clienti.
- Usa **Categorie** per indirizzare le richieste in arrivo ai reparti competenti (Vendite, Supporto, ecc.).
- Usa **Flusso di lavoro** per assicurarti che nessuna richiesta dei clienti resti senza risposta.

### Registro delle modifiche
| Data | Versione | Nota |
| :--- | :--- | :--- |
| 01.12.2026 | Pro 6.7.0 | Nuova impostazione **Domande dei clienti**: le domande sul veicolo di un venditore vanno al venditore per impostazione predefinita. |
| 18.11.2026 | 6.5.0 | Nomi dei campi, categorie e stati fissi del flusso di lavoro corretti per corrispondere alla schermata; aggiunto il rimando a Messaggi di contatto e alla protezione antispam. |
| 23.04.2026 | 4.27.2 | Aggiunta la traduzione inglese. |
| 19.03.2026 | 4.21.2 | Creata la documentazione delle Impostazioni dei messaggi con 4 sottoschede e dettagli sulla gestione delle categorie. |
