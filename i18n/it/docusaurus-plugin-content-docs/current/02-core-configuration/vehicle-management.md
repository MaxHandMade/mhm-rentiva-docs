---
id: vehicle-management
title: "Gestione veicoli (Impostazioni)"
sidebar_label: "Gestione veicoli"
sidebar_position: 2
slug: /core-configuration/vehicle-management
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

La scheda Gestione veicoli contiene le regole di prenotazione della tua flotta: per quanto tempo, con quanto anticipo e dove un veicolo può essere noleggiato. Puoi accedervi da **MHM Rentiva > Impostazioni > Gestione veicoli**.

---

## 💰 I prezzi si trovano nel calendario dei prezzi

Dalla versione 6.7.0 questa scheda non contiene più campi di prezzo. Il moltiplicatore del prezzo base, i moltiplicatori per giorno della settimana (l'ex moltiplicatore del fine settimana), le stagioni e i periodi speciali si trovano in un'unica pagina: [Calendario dei prezzi](../03-features-usage/pricing-calendar.md). L'aggiornamento ha spostato lì i tuoi valori precedenti; i prezzi non sono cambiati.

Le imposte provengono da WooCommerce (**WooCommerce > Impostazioni > Imposte**).

---

## 📅 Impostazioni di disponibilità dei veicoli

Qui si definiscono le regole che stabiliscono per quanto tempo e a quali condizioni i clienti possono noleggiare i veicoli.

- **Durata minima / massima del noleggio:** Il numero minimo e massimo di giorni per cui i veicoli possono essere noleggiati (predefinito: 1 – 30 giorni). La regola viene verificata nel modulo di prenotazione, nel carrello e al checkout, per le prenotazioni manuali e quando modifichi una prenotazione. Lo staff può fare un'eccezione, vedi [Prenotazioni](../03-features-usage/bookings.md).
- **Giorni di prenotazione anticipata:** Con quanto anticipo rispetto a oggi i clienti possono effettuare una prenotazione (es. 365 giorni).
- **Consenti prenotazioni in giornata:** Se selezionata, i clienti possono creare una richiesta di prenotazione per il giorno corrente (noleggio urgente).
- **Località di noleggio predefinita (Fallback):** Se per un veicolo o per il suo proprietario (venditore) non è definita una località specifica, il sistema usa questa località di "Fallback".

Dalla versione 6.8.0 **Giorni di prenotazione anticipata** e **Consenti prenotazioni in giornata** vengono verificati dal server, non solo dal calendario: nel modulo di prenotazione, nel prezzo, nelle risposte sulla disponibilità (REST incluso), nella ricerca, nel carrello e al checkout. Un noleggio rimasto nel carrello fino a quando la sua data non è più consentita viene rimosso con un messaggio. Una prenotazione già effettuata in tempo, che mantiene ancora le sue date, può comunque essere pagata. I transfer non sono interessati.

Una prenotazione inserita dal tuo staff nella schermata delle prenotazioni **non** è soggetta a limiti. Un amministratore del sito che usa il modulo di prenotazione pubblico è soggetto agli stessi limiti di qualsiasi visitatore.

---

### Riepilogo della sezione
- Imposta i prezzi nel [Calendario dei prezzi](../03-features-usage/pricing-calendar.md).
- Usa i **Limiti di disponibilità** per definire i tuoi limiti operativi (giorni min/max).

### Registro delle modifiche
| Data | Versione | Nota |
| :--- | :--- | :--- |
| 27.12.2026 | 6.8.0 | Le regole per le prenotazioni in giornata e anticipate vengono verificate dal server su ogni percorso del cliente. |
| 23.12.2026 | 6.7.0 | I campi di prezzo sono stati spostati nel calendario dei prezzi; i limiti dei giorni di noleggio vengono verificati su ogni percorso. |
| 23.04.2026 | 4.27.2 | Aggiunta la traduzione inglese. |
| 19.03.2026 | 4.21.2 | Creata la documentazione di Gestione veicoli (Impostazioni) sulla base di uno screenshot del pannello e dell'analisi del codice. |
