---
id: transfer-settings
title: "Impostazioni transfer"
sidebar_label: "Impostazioni transfer"
sidebar_position: 4
slug: /core-configuration/transfer-settings
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Funzionalità Pro
Questa pagina documenta una funzionalità dell'add-on **MHM Rentiva Pro**. Non fa parte dell'edizione gratuita
Lite su WordPress.org e richiede Pro installato insieme a Lite, oltre a una licenza valida.
Consulta [Edizioni — Lite e Pro](/docs/) per la suddivisione completa, oppure ottieni Pro su [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

La scheda Impostazioni transfer è il punto in cui configuri pagamento, percentuali di acconto, tipi di località personalizzati e regole di ritiro in aeroporto per i servizi di transfer VIP. Puoi accedervi dalla scheda **MHM Rentiva > Impostazioni > Impostazioni transfer**.

---

## 🛠️ Strumenti di accesso rapido

Nell'angolo in alto a destra della pagina compaiono due pulsanti di scelta rapida:

- **Gestisci località:** apre la scheda **Località** della schermata Località, dove definisci aeroporti, hotel o zone personalizzate.
- **Gestisci percorsi:** apre la scheda **Percorsi** della stessa schermata, dove definisci prezzi e linee di transfer tra le località.

---

## 💳 Configurazione transfer

Regole che determinano come i clienti pagano le prenotazioni di transfer:

- **Tipo di pagamento:**
    - **Pagamento completo richiesto:** l'importo completo viene riscosso al momento della prenotazione.
    - **Acconto (percentuale):** online viene riscossa solo una percentuale definita; il resto viene pagato in seguito. Un veicolo con una propria percentuale di acconto usa quella percentuale al posto di questa impostazione.
    - **Pagamento a bordo** (da Pro 6.10.0): sul sito non si paga nulla. Il visitatore invia una richiesta, tu la approvi e il passeggero paga a bordo. Si applica ai tuoi veicoli; i transfer con il veicolo di un venditore si pagano come prima. Richiede MHM Rentiva 6.10.0.
- **Percentuale di acconto (%):** se il tipo di pagamento è un acconto, è la percentuale riscossa online quando il veicolo non ha una propria percentuale di acconto (da 1 a 100, valore predefinito 20).
- **Tipi di località personalizzati:** inserisci i nomi di categorie personalizzate oltre ai tipi standard (Aeroporto, Hotel, Porto / Crociera, Stazione ferroviaria / degli autobus, Centro città, Ospedale / Clinica), ad esempio Stadio o Centro espositivo. Inseriscine uno per riga. Vengono aggiunti all'elenco **Tipo** quando crei una località in **MHM Rentiva > Località**.
- **Chiedi l’indirizzo** (da Pro 6.10.0): mostra un campo indirizzo facoltativo per ogni estremità del transfer che non è un aeroporto, ad esempio l'hotel o l'abitazione in cui il passeggero viene preso o lasciato. Attivo per impostazione predefinita. L'indirizzo è mostrato nella schermata della prenotazione e nell'elenco dei transfer.
- **Suggerimenti di indirizzi (chiave API Geoapify)** (da Pro 6.10.0): suggerisce indirizzi mentre il passeggero scrive. Inserisci la tua chiave di Geoapify, un servizio di mappe con un piano gratuito. Il testo digitato arriva a Geoapify tramite il tuo sito: il browser del visitatore non riceve mai la chiave e Geoapify non riceve mai l'indirizzo IP del visitatore. Lascia vuoto per non avere suggerimenti.

---

## ✈️ Ritiro in aeroporto

Queste impostazioni si applicano ai transfer che partono da una località di tipo **Aeroporto**. Consulta [Transfer VIP](../03-features-usage/vip-transfer.md#airport-pickup) per sapere come funzionano.

- **Attesa gratuita (minuti):** quanto tempo l'autista attende senza costi dopo l'orario di atterraggio. 0 significa nessuna attesa gratuita (valore predefinito 60, massimo 240).
- **Tariffa di attesa dopo il tempo gratuito:** un importo ogni 15 minuti nella valuta del sito, mostrato solo a titolo informativo e pagato all'autista; il sito non lo riscuote. Lascialo vuoto per nascondere la riga della tariffa. La virgola funziona come separatore decimale ("12,5").
- **Chiedi il numero di volo:** mostra al cliente un campo facoltativo per il numero di volo (attivo per impostazione predefinita).

Le modifiche si applicano solo alle nuove prenotazioni.

---

### 🖼️ IMMAGINE: PANNELLO IMPOSTAZIONI TRANSFER
*(Scheda Impostazioni > Impostazioni transfer: campi di pagamento, tipo di località personalizzato e ritiro in aeroporto)*

---

## 💡 Link correlati
Per un utilizzo completo del sistema di transfer, consulta la seguente documentazione:
- [Gestione delle località](../03-features-usage/locations.md)
- [Percorsi e prezzi dei transfer](../03-features-usage/transfer-routes.md)
- [Transfer VIP](../03-features-usage/vip-transfer.md)

---

### Riepilogo della sezione
- Usa **Tipo di pagamento** per definire la tua strategia di riscossione (completa/parziale).
- Usa **Tipi di località personalizzati** per estendere l'elenco dei tipi di località.
- Usa la sezione **Ritiro in aeroporto** per impostare la finestra di attesa gratuita e la domanda sul numero di volo.
- Usa i pulsanti di **accesso rapido** per passare alle schede Località e Percorsi.

### Registro delle modifiche
| Data | Versione | Nota |
| :--- | :--- | :--- |
| 02.01.2027 | Pro 6.10.0 | Aggiunti Pagamento a bordo, Chiedi l’indirizzo e Suggerimenti di indirizzi. |
| 01.12.2026 | Pro 6.7.0 | Aggiunta la sezione Ritiro in aeroporto; i pulsanti di accesso rapido aprono le schede della schermata Località; i tipi di pagamento corrispondono al plugin. |
| 23.04.2026 | 4.27.2 | Aggiunta la traduzione inglese. |
| 19.03.2026 | 4.21.2 | Documentazione delle Impostazioni transfer aggiornata in base allo screenshot del pannello e all'analisi del codice. |
