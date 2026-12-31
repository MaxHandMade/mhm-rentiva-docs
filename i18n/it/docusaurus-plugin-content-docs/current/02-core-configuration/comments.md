---
id: comments
title: "Recensioni e valutazioni (Impostazioni)"
sidebar_label: "Recensioni"
sidebar_position: 7
slug: /core-configuration/comments
---

![Versione](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Documentazione](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Aggiornato](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

La scheda Recensioni è il punto centrale per gestire il feedback dei clienti, le valutazioni e la protezione dallo spam dopo un'esperienza di noleggio di un veicolo. Puoi accedervi da **MHM Rentiva > Impostazioni > Recensioni**.

---

## ⚙️ Configurazione generale

Qui si impostano le regole di funzionamento principali del sistema di recensioni:

- **Approva automaticamente le recensioni:** se selezionata, le recensioni vengono pubblicate immediatamente senza passare dalla moderazione dell'amministratore.
- **Accesso necessario:** limita l'invio delle recensioni ai soli utenti che hanno effettuato l'accesso.
- **Consenti recensioni degli ospiti:** consente agli utenti non registrati di inviare una recensione indicando nome ed email.

---

## 🎨 Impostazioni di visualizzazione

Preferenze di visualizzazione nel frontend:

- **Recensioni per pagina:** quante recensioni vengono elencate in una singola pagina (ad es. 10).
- **Mostra valutazioni:** attiva o disattiva il sistema di valutazione a stelle.
- **Mostra avatar:** mostra le immagini del profilo degli utenti (Gravatar).
- **Modifica ed eliminazione:** consente agli utenti di modificare o eliminare le proprie recensioni entro un periodo di tempo specificato (minuti).

---

## 🛡️ Spam e sicurezza

Protegge il sistema da contenuti dannosi e bot:

- **Protezione dallo spam:** attiva il sistema di filtraggio intelligente.
- **Abilita la limitazione della frequenza:** impedisce a un singolo utente di inviare troppe recensioni in un breve periodo (ad es. un limite di 1 recensione al minuto).
- **Parole bloccate:** una lista nera di parole che bloccano automaticamente il contenuto se presenti in una recensione. Aggiungi le voci separate da virgole (ad es. spam, casino, viagra).

---

### 🖼️ IMMAGINE: PANNELLO IMPOSTAZIONI RECENSIONI
*(Scheda Impostazioni > Recensioni, gruppi di impostazioni strutturati a fisarmonica)*

---

## ⚡ Cache e prestazioni

Serve a ridurre il carico sul database nei siti con traffico elevato:

- **Attiva cache delle recensioni:** memorizza gli elenchi delle recensioni in una memoria temporanea.
- **Durata della cache (minuti):** per quanto tempo gli elenchi restano aggiornati (ad es. 5 min).

---

### Riepilogo della sezione
- Usa il **processo di approvazione** per monitorare la qualità dei contenuti.
- Usa i **filtri antispam** per mantenere pulita l'area del feedback.
- Usa il **sistema di valutazione** per offrire una riprova sociale agli altri clienti.

### Registro delle modifiche
| Data | Versione | Nota |
| :--- | :--- | :--- |
| 23.04.2026 | 4.27.2 | Aggiunta la traduzione in inglese. |
| 19.03.2026 | 4.21.2 | Creata la documentazione Recensioni (Impostazioni) sulla base dello screenshot del pannello e dell'analisi del codice. |
