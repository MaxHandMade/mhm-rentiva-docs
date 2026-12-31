---
id: license-management
title: "Gestione della licenza"
sidebar_label: "Gestione licenza"
sidebar_position: 8
slug: /core-configuration/license
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

MHM Rentiva (Lite) è gratuito e non richiede alcuna chiave di licenza. **MHM Rentiva Pro** è un plugin aggiuntivo separato e le sue funzionalità (VIP Transfer, messaggistica, rapporti avanzati, il marketplace dei venditori e altro) richiedono una chiave di licenza valida. Con Pro installato, gestisci la tua chiave dal menu **MHM Rentiva > Licenza**.

---

## 💻 Ambienti locali e di staging

**È necessaria una chiave di licenza valida in ogni ambiente**, compresi i siti locali e di staging.

Le versioni precedenti sbloccavano Pro automaticamente sugli host che terminavano con `.dev`, `.local`, `.test`, `.staging` o `.localhost` ("Modalità sviluppatore"). Questo comportamento è stato rimosso nella **5.0.0**: `.dev` è un dominio reale e registrabile pubblicamente, quindi un sito di produzione poteva ritrovarsi per errore con funzionalità a pagamento sbloccate. Ora una funzionalità viene concessa solo da un token di licenza firmato che supera la verifica: non esiste alcuna costante, opzione o filtro che la sblocchi senza di esso.

Per lavorare su una copia locale o di staging, attiva lì la tua licenza come faresti su qualsiasi altro sito. Se ti serve la chiave su più di un sito contemporaneamente, disattivala prima sul sito su cui hai finito di lavorare (vedi sotto).

---

## 🔁 Il controllo del sito durante l'attivazione

Quando attivi una chiave, il server delle licenze contatta il tuo sito per confermare che la richiesta provenga davvero da esso. Il sito risponde solo con il proprio hash del sito. La costante `MHM_RENTIVA_LICENSE_PING_SECRET` non viene più letta, quindi puoi rimuoverla da `wp-config.php`; lasciarla non ha alcun effetto.

---

## 🟢 Stato e attivazione della licenza

**MHM Rentiva > Licenza** è un'unica schermata che mostra sempre lo stato della tua licenza, dalla prima attivazione fino a una chiave scaduta. Non mostra mai la chiave completa: la chiave appare mascherata e non viene più visualizzata per intero dopo l'attivazione.

La schermata mostra uno di questi stati:

1. **Attiva la tua licenza** (nessuna chiave ancora): incolla la chiave dall'email di acquisto in **Chiave di licenza** e premi **Attiva licenza**. La chiave viene salvata su questo sito.
2. **Licenza attiva:** l'etichetta riporta **Aggiornamenti attivi** e la scheda elenca cosa è attivo per questo sito, la **Chiave** mascherata, l'**Ultimo controllo** e, sotto **Abbonamento**, un pulsante **Gestisci abbonamento**.
3. **La licenza sta per scadere:** viene mostrato quando mancano 30 giorni o meno. Indica la data di scadenza e i giorni rimanenti (l'etichetta diventa rossa a 7 giorni o meno) e offre **Gestisci abbonamento** e una spiegazione di come funziona il rinnovo. Pro resta attivo fino alla scadenza.
4. **Periodo di tolleranza offline:** il server delle licenze non è raggiungibile, ma l'ultimo controllo risale a meno di sette giorni fa. Le funzionalità Pro restano attive per i giorni rimanenti e non cambia nulla se la connessione torna in tempo.
5. **Server delle licenze non raggiunto da 7 giorni:** dopo il periodo di tolleranza, la scheda indica che il server non è stato raggiunto da 7 giorni, quindi le funzionalità Pro vengono sospese mentre i noleggi continuano a funzionare. Verifica la connessione del sito e premi **Controlla ora**. L'attivazione viene mantenuta; le funzionalità tornano al successivo controllo riuscito.
6. **Impossibile verificare:** la chiave è salvata ma non può essere verificata su questo sito. Le funzionalità Pro e gli aggiornamenti sono disattivati per ora. La scheda elenca i passaggi: premi **Controlla ora**; se hai cambiato l'indirizzo del sito o hai copiato il sito, disattiva la licenza su questo sito e attivala di nuovo; se il problema persiste, **Contatta il supporto**.
7. **Licenza scaduta** o **Licenza non attiva:** la data di scadenza è passata (oppure la chiave è stata rifiutata). Vengono offerti **Rinnova licenza** e un campo **Nuova chiave di licenza**. I noleggi continuano a funzionare; si interrompono solo le funzionalità Pro, gli aggiornamenti e il supporto. Le commissioni dei venditori vengono comunque registrate finché Pro è attivo, quindi i guadagni di un venditore sono completi quando rinnovi; i pagamenti ai venditori attendono la licenza (vedi [Gestione dei venditori](/docs/vendor/vendor-management#commission-and-the-remainder)).

Quando potrebbero applicarsi due stati, la schermata sceglie il primo valido in questo ordine: tolleranza offline, offline oltre il periodo di tolleranza, impossibile verificare, scaduta, non attiva, in scadenza, attiva. **Controlla ora** interroga subito di nuovo il server delle licenze.

**Sposta la licenza su un altro sito:** una licenza funziona su un solo sito. **Disattiva su questo sito** (dopo la conferma con **Sì, disattiva**) la libera, così puoi attivare la chiave su un altro sito. Altrimenti il nuovo sito può rispondere che la licenza ha troppe attivazioni. La conferma si apre sotto il testo della scheda.

---
## 💎 Cosa include Lite e cosa aggiunge Pro

Lite **non ha limiti su veicoli, prenotazioni, clienti o servizi aggiuntivi, né timer sulle funzionalità né schermate bloccate**. Pro non aumenta alcun limite di Lite; aggiunge i propri moduli. Ogni modulo Pro si sblocca solo se la tua licenza lo include.

| Area | Incluso in Lite | Aggiunto con Pro |
| :--- | :--- | :--- |
| **Veicoli, prenotazioni, clienti, servizi aggiuntivi** | Quanti ne servono, senza limiti | Niente in più (non c'è alcun limite da rimuovere) |
| **Galleria del veicolo** | Fino al numero di immagini impostato nelle impostazioni (predefinito 50 per veicolo) | Niente in più |
| **Bacheca** | Schede statistiche, grafico dei ricavi, prenotazioni recenti, operazioni imminenti, riepiloghi di stato e pagamenti | Niente in più |
| **Rapporti** | Solo le metriche della bacheca | La schermata **Rapporti**: rapporti su ricavi, prenotazioni e clienti |
| **Esporta** | Elenco clienti in CSV | **Esportazione estesa**: prenotazioni, veicoli e log in CSV o JSON, con filtri |
| **Email** | 14 modelli modificabili (prenotazione, stato, cancellazione, promemoria, rimborso, benvenuto, ricevuta offline, pagamento residuo) | Modelli aggiuntivi per i moduli propri di Pro (venditori, annunci, pagamenti ai venditori, messaggi) |
| **Messaggistica** | Modulo di contatto e la schermata Messaggi di contatto | **Messaggi**: conversazioni tra cliente e amministratore, anche nell'area Il mio account del cliente |
| **Marketplace dei venditori e pagamenti ai venditori** | — | Candidature dei venditori, pannello del venditore, commissioni, pagamenti ai venditori e rapporti dei venditori |
| **VIP Transfer** | — | Località, percorsi, ricerca e prenotazione dei transfer (si sblocca con qualsiasi licenza Pro attiva) |
| **Privacy / GDPR** | Esportazione e cancellazione dei dati personali negli strumenti per la privacy di WordPress (prenotazioni, messaggi di contatto, log delle email, dati dell'account, log delle candidature) e il testo della guida per l'informativa | La scheda dei consensi in Il mio account e le richieste sui dati, esportazione e cancellazione dei messaggi di Pro, dei dati dei venditori e dei registri dei consensi, pulizia per la conservazione dei dati (vedi [Privacy e dati personali](../03-features-usage/privacy-personal-data.md)) |

---

## ⏰ Promemoria di rinnovo e problemi di connessione (Pro)

- **Promemoria di rinnovo:** negli ultimi 14 giorni prima della scadenza della licenza, un avviso indica la **data di scadenza** e mostra un pulsante **Gestisci licenza** che apre la pagina Licenza. Appare solo nelle schermate di MHM Rentiva, in **Plugin** e nella bacheca di WordPress, non in ogni pagina di amministrazione. **Ricordamelo tra 3 giorni** lo nasconde per te per tre giorni; il pulsante è disponibile solo finché mancano almeno quattro giorni e l'ultimo giorno il promemoria appare sempre.
- **Problemi con il server delle licenze:** se il server delle licenze non è raggiungibile, risponde con un errore temporaneo (HTTP 5xx) o un limite di frequenza (HTTP 429), oppure la risposta non proviene dal server stesso (ad esempio una pagina di captive portal), Pro non si disattiva: continua a funzionare per un massimo di **sette giorni** dopo l'ultimo controllo della licenza riuscito e mostra un avviso **Avviso di connessione**.
- **Oltre sette giorni:** se dopo sette giorni la licenza non può ancora essere verificata, Pro **sospende** le sue funzionalità e mostra un avviso con un pulsante **Controlla ora**; la schermata Licenza indica che il server non è stato raggiunto da 7 giorni. L'attivazione viene mantenuta: le funzionalità tornano da sole al successivo controllo riuscito (il controllo pianificato viene eseguito ogni sei ore; **Controlla ora** controlla subito), quindi non devi attivare di nuovo la licenza.
- **Un rifiuto effettivo:** qualsiasi rifiuto da parte del server delle licenze (ad esempio una licenza non valida, revocata o sconosciuta) disattiva comunque Pro.

:::info Modificato in Pro 6.5.0
Il promemoria di rinnovo indica la data di scadenza, rimanda alla pagina Licenza e non appare più in ogni pagina di amministrazione.
:::

:::info Modificato in Pro 6.5.1
Quando la licenza non può essere verificata per più di sette giorni, Pro si sospende invece di rimuovere l'attivazione del sito e si riattiva da solo al successivo controllo riuscito.
:::

---

### Riepilogo della sezione
- Lite funziona senza licenza e non ha limiti; una chiave di licenza sblocca solo i moduli di MHM Rentiva Pro.
- La licenza si attiva o disattiva in un solo passaggio dal menu **MHM Rentiva > Licenza**.
- È necessaria una licenza valida ovunque, compresi i siti locali e di staging: dalla 5.0.0 non esiste alcun ambiente che sblocchi Pro senza licenza.
- Prima di spostare un dominio, libera sempre la vecchia licenza con il pulsante **Disattiva**.

### Registro delle modifiche
| Data | Versione | Nota |
| :--- | :--- | :--- |
| 03.12.2026 | Pro 6.7.2 | Commissioni dei venditori registrate mentre la licenza è scaduta; conferma di disattivazione sotto il testo della scheda di spostamento. |
| 02.12.2026 | Pro 6.7.1 | Il controllo del sito durante l'attivazione risponde solo con l'hash del sito; la costante PING_SECRET non viene più letta. |
| 01.12.2026 | Pro 6.7.0 | Schermata Licenza riprogettata: chiave mascherata, una scheda per stato in un ordine fisso, un messaggio chiaro dopo il periodo di tolleranza offline e un layout adatto allo smartphone. |
| 19.11.2026 | Pro 6.5.1 | Documentati la sospensione dopo sette giorni senza una licenza verificata e il ripristino senza nuova attivazione. |
| 18.11.2026 | 6.4.0 / Pro 6.5.0 | Documentati il promemoria di rinnovo, la tolleranza di sette giorni durante i problemi del server delle licenze e la suddivisione Privacy / GDPR tra Lite e Pro. |
| 09.11.2026 | 6.3.1 | Correzione: dalla 5.2.0 Lite non ha limiti su veicoli, prenotazioni, clienti o servizi aggiuntivi. La vecchia tabella "Lite (Limite) / Pro (Illimitato)" è stata sostituita con cosa include Lite e cosa aggiunge Pro, verificato sul codice del plugin. "API REST completa" e "Notifiche email" sono state rimosse come voci esclusive di Pro. |
| 23.04.2026 | 4.27.2 | Aggiunta la traduzione inglese. |
| 27.03.2026 | 4.23.0 | Limiti di Lite aggiornati (veicoli: 3→5, clienti: 3→10, galleria: 3→5). Separate le funzionalità esclusive di Pro: venditori e pagamenti ai venditori, GDPR, notifiche email. |
| 19.03.2026 | 4.21.2 | Guida alla gestione della licenza aggiornata con immagini e note tecniche. |
| 26.02.2026 | 4.21.0 | Creata la versione iniziale. |
