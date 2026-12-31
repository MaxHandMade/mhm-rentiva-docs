---
id: payout-requests
title: "Richieste di pagamento al venditore"
sidebar_label: "Richieste di pagamento"
sidebar_position: 1
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Funzionalità Pro
Questa pagina documenta una funzionalità dell'add-on **MHM Rentiva Pro**. Non fa parte dell'edizione gratuita
Lite su WordPress.org e richiede Pro installato insieme a Lite, oltre a una licenza valida.
Consulta [Edizioni — Lite vs Pro](/docs/) per la suddivisione completa, oppure ottieni Pro su [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

Quando il marketplace dei venditori è attivo, il pagamento ai venditori di quanto hanno guadagnato si gestisce nella schermata **MHM Rentiva > Richieste di pagamento al venditore**.

:::info MHM Rentiva non sposta denaro
Sei tu a inviare il pagamento dalla tua banca, all'IBAN indicato nella richiesta. Approvare una richiesta in MHM Rentiva registra soltanto che hai pagato: il venditore riceve la ricevuta via e-mail e l'importo viene detratto dal suo saldo.
:::

---

## 📅 Flusso delle richieste di pagamento al venditore

1. **Richiesta:** il venditore richiede un pagamento nel pannello del venditore (**Guadagni e liquidazioni > Richiedi un pagamento**). L'importo deve raggiungere l'importo minimo del pagamento e il venditore deve avere un IBAN registrato. Un venditore può avere una sola richiesta aperta alla volta. Anche un amministratore può aprirne una: quando un venditore viene annullato e bloccato, l'intero saldo residuo confluisce in un'unica richiesta, senza minimo (viene contrassegnata come **Richiesta di chiusura**).
2. **Verifica:** vedi le richieste in attesa nella schermata.
3. **Pagamento:** invii l'importo dalla tua banca.
4. **Approvazione:** approvi la richiesta e inserisci il numero del bonifico fornito dalla banca. La ricevuta viene emessa e la richiesta passa a **Pagato**.

### La schermata
- **Schede:** **Richieste in attesa**, **Totale in attesa**, **Pagato questo mese** e **In attesa da più tempo**.
- **Tab:** **In attesa**, **Pagato**, **Rifiutato**, **Non riuscito** e **Tutto**, con una ricerca per venditore e **Scarica come CSV**.
- **Tabella:** richiesta, venditore, importo, saldo disponibile, IBAN, data, stato e i pulsanti **Approva** e **Rifiuta**. Una richiesta senza IBAN riporta *Nessun IBAN* e rimanda alla pagina del venditore, dove puoi ottenere le coordinate bancarie.
- **Approva:** la finestra mostra venditore, importo e IBAN (la visualizzazione dell'IBAN viene registrata). Spunti *Ho inviato l'importo a questo IBAN dalla mia banca* e puoi aggiungere il **Riferimento bancario**, che viene stampato sulla ricevuta. **Approva e invia la ricevuta** completa l'operazione. Seleziona più righe e usa **Approva selezionate** per approvarle insieme.
- **Rifiuta:** è obbligatorio un **Motivo del rifiuto**. L'importo resta nel saldo del venditore; il venditore riceve il motivo via e-mail e lo vede nel pannello.
- **Pagamenti bloccati:** finché **Impostazioni > Marketplace dei venditori > Pagamenti ai venditori > Blocca tutti i pagamenti ai venditori** è attivo, non è possibile approvare nulla e la schermata lo segnala. L'**Importo minimo del pagamento** si trova nella stessa sezione.

## 🏧 Parametri di calcolo dei guadagni

Il sistema tiene conto delle seguenti voci:
- **Tariffa totale del noleggio:** l'importo netto del noleggio del veicolo.
- **Commissione della piattaforma:** la quota trattenuta dall'amministratore.
- **Ricavi extra:** entrate aggiuntive da servizi come assicurazione, seggiolino per bambini, ecc.

<div style={{ border: '1px solid #e5e7eb', padding: '20px', borderRadius: '8px', background: '#f9fafb', marginBottom: '20px' }}>
  <strong>📸 Immagine in arrivo: elenco delle richieste di pagamento al venditore</strong><br/>
  <em>Qui comparirà la schermata di gestione dei pagamenti ai venditori di MHM Rentiva.</em>
</div>

---

## 📄 Rendiconti di liquidazione (v4.61.0)

Quando approvi un pagamento al venditore, il sistema genera automaticamente un **rendiconto di liquidazione** (_hakediş makbuzu_) per il periodo coperto da quel pagamento. Il rendiconto ha una **numerazione progressiva** (ad es. `MKB-2026-0001`) e viene congelato come **registrazione immutabile** al momento dell'approvazione: non viene mai riscritto in seguito, quindi riflette sempre gli importi così come erano quando il venditore è stato pagato.

Il rendiconto elenca ogni movimento contabile del periodo (guadagni ed eventuali penali) con i totali del periodo e l'importo pagato. Il venditore riceve automaticamente un'**e-mail** con un link per visualizzarlo e stamparlo dal proprio pannello.

### Dove trovarlo

- **Amministratore:** il numero del rendiconto e un link **Visualizza** compaiono nella schermata **Richieste di pagamento al venditore**, accanto al pagamento approvato.
- **Venditore:** il rendiconto compare tra le richieste di pagamento del venditore (**Ricevuta**) e l'e-mail rimanda direttamente a esso (aperto all'interno della sessione del venditore nel pannello).

### Dettaglio della commissione

Ogni riga di guadagno del rendiconto mostra la ripartizione completa, così il venditore vede esattamente come è stato calcolato il suo netto:

| Colonna | Significato |
| :--- | :--- |
| **Lordo** | L'importo totale della prenotazione prima della commissione. |
| **Commissione** | La percentuale della piattaforma e l'importo detratto (ad es. `%20 · 400.00`). |
| **Netto** | Quanto il venditore ha effettivamente guadagnato (Lordo − Commissione). |

Una riga di periodo **"Commissione totale detratta"** somma la commissione di tutti i guadagni del rendiconto. Le righe di penali e rimborsi mostrano "—" in Lordo/Commissione (non prevedono commissione). I rendiconti emessi **prima della v4.61.0** non sono stati registrati con questo dettaglio e mostrano solo il netto.

**Rimborsi del periodo.** I rimborsi ai clienti sono una riga separata, **Rimborsi del periodo**, e non vengono conteggiati come penali. Un rendiconto precedente mostra ogni rimborso una sola volta. I totali restano invariati.

### Personalizzazione del rendiconto

Il rendiconto riporta l'identità della tua azienda. In **Impostazioni → Marketplace dei venditori → Rendiconto di liquidazione** puoi impostare:

- Ragione sociale, indirizzo, ufficio delle imposte e partita IVA, telefono ed e-mail
- Un **logo** aziendale
- Una **nota a piè di pagina** personalizzata (ad es. un'avvertenza legale)

La personalizzazione viene applicata **quando il rendiconto viene visualizzato**, quindi l'aggiornamento di queste impostazioni si riflette subito su ogni rendiconto, compresi quelli già emessi.

---

## 🛠️ Infrastruttura tecnica

Tutti i registri dei guadagni sono memorizzati in modo atomico nella tabella `mhmrentiva_ledger`. Un rimborso viene registrato come addebito a carico del venditore di cui storna l'accredito. I rendiconti sono memorizzati come snapshot immutabile nel record del pagamento approvato e generati su richiesta.

---

### Riepilogo della sezione
- Il **pagamento al venditore** è il sistema che gestisce i guadagni dei venditori.
- Il **monitoraggio del saldo** viene aggiornato automaticamente dopo ogni prenotazione.
- Le **richieste** vengono finalizzate con l'approvazione dell'amministratore.

### Registro delle modifiche
| Data | Versione | Nota |
| :--- | :--- | :--- |
| 02.12.2026 | Pro 6.7.1 | I rimborsi ai clienti sono una riga separata Rimborsi del periodo nel rendiconto di liquidazione. |
| 01.12.2026 | Pro 6.7.0 | Documentata la schermata Richieste di pagamento al venditore: invii tu il pagamento, approvi con il riferimento bancario o rifiuti con un motivo, approvazione multipla, CSV, richieste di chiusura, una sola richiesta aperta per venditore. |
| 29.06.2026 | 4.61.0 | Documentati i rendiconti di liquidazione (numerati, stampabili), il dettaglio della commissione e la personalizzazione del rendiconto. |
| 23.04.2026 | 4.27.2 | Aggiunta la traduzione inglese. |
| 18.03.2026 | 4.21.2 | Nuovo documento creato. |
