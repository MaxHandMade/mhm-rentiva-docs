---
id: common-issues
title: "Problemi comuni e soluzioni"
sidebar_label: "Problemi comuni"
sidebar_position: 10
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Scopo
Questa pagina tratta i problemi tecnici e operativi più comuni che gli utenti e gli amministratori di MHM Rentiva possono incontrare, insieme a rapidi passaggi per risolverli.
:::

# 🛠️ Problemi comuni e soluzioni

Gli argomenti seguenti sono organizzati in base agli scenari che si presentano più spesso nelle richieste di supporto.

---

## 📅 1. Problemi di prenotazione e calendario

### Una prenotazione viene creata ma non compare nel calendario?
- **Motivo:** il calendario mostra le prenotazioni che sono `pending`, `confirmed`, `in_progress` o `completed`. Una prenotazione annullata, rimborsata o con mancata presentazione, oppure che si trova nel cestino, non viene mostrata.
- **Soluzione:** controlla lo stato nell'elenco delle prenotazioni. Se la prenotazione deve occupare il calendario, riaprila o ripristinala.

### Ricevo l'errore "Le date selezionate non sono disponibili"?
- **Motivo:** in quelle date c'è un'altra prenotazione confermata, oppure il veicolo è in modalità "In manutenzione".
- **Soluzione:** controlla le restrizioni personalizzate in `Vehicle Settings > Availability` o esamina i conflitti di `Util::has_overlap()`.

### I visitatori vedono "Al momento non è possibile calcolare i prezzi. Riprova."?
- **Motivo:** non è stato possibile leggere il calendario dei prezzi. Invece di un prezzo errato, non viene mostrato alcun prezzo e non viene prenotato nulla.
- **Soluzione:** di solito si tratta di un breve problema del database che si risolve da solo. Se persiste, apri **MHM Rentiva > Calendario dei prezzi**, controlla i valori e fai clic su **Salva le modifiche**; il salvataggio ripara il calendario. Vedi [Se i prezzi non possono essere calcolati](../03-features-usage/pricing-calendar.md#if-prices-cannot-be-calculated).

### Una prenotazione viene rifiutata a causa del numero di giorni?
- **Motivo:** il noleggio è più breve o più lungo dei limiti impostati in **Impostazioni > Gestione veicoli**, oppure più breve dei giorni minimi di un periodo nel calendario dei prezzi (Pro).
- **Soluzione:** modifica i limiti, oppure inserisci tu stesso la prenotazione e spunta **Salva al di fuori delle regole di noleggio**. Vedi [Limiti di giorni di noleggio](../03-features-usage/bookings.md#rental-day-limits).

---

## 💳 2. Pagamento e integrazione con WooCommerce

### Il pagamento è riuscito ma lo stato della prenotazione non è cambiato?
- **Motivo:** il segnale del Webhook di WooCommerce o dell'IPN (Instant Payment Notification) non raggiunge MHM Rentiva.
- **Soluzione:**
    1. Controlla i log degli errori in WooCommerce > Stato > Log.
    2. Usa `Order > Actions > Re-send Payment Notification` per l'attivazione manuale.
    3. Verifica le corrispondenze degli stati nella classe `WooCommerceBridge`.

### Errore "Nessun metodo di pagamento disponibile" nella pagina di pagamento?
- **Motivo:** la valuta definita per il veicolo non corrisponde alla valuta accettata dal metodo di pagamento.
- **Soluzione:** controlla le impostazioni di `CurrencyHelper` e le restrizioni dei metodi di pagamento di WooCommerce.

### L'opzione di acconto non compare, un coupon viene rifiutato o una prenotazione è stata annullata per un importo residuo non pagato?
- **Motivo:** **Pagamento residuo** è impostato su **Online** in **Impostazioni > Gestione prenotazioni**. L'acconto viene offerto solo quando c'è tempo per pagare il resto, una prenotazione pagata online viene pagata separatamente, senza coupon e un importo residuo non pagato annulla la prenotazione alla scadenza.
- **Soluzione:** vedi [Pagamento residuo: domande frequenti](./payment-troubleshooting.md#remaining-payment-faq).

---

## 👤 3. Problemi dei venditori

### Impossibile accedere alla dashboard del venditore (errore 403)?
- **Motivo:** all'utente non è stato assegnato il ruolo `rentiva_vendor`, oppure l'account è in stato "Sospeso".
- **Soluzione:** attiva l'account dal profilo utente e verifica il ruolo.

### Il saldo del venditore mostra 0?
- **Motivo:** la prenotazione non è ancora passata allo stato `completed`, oppure la voce del Ledger non è ancora stata `cleared`.
- **Soluzione:** consulta la sezione "Ciclo dei guadagni" nella documentazione di `Payouts & Ledger`.

---

## ⚡ 4. Problemi di prestazioni e interfaccia

### Le modifiche non si riflettono sul frontend?
- **Motivo:** caching aggressivo delle pagine (WP Rocket, LiteSpeed, ecc.) o cache del browser.
- **Soluzione:**
    1. Esegui uno "Svuotamento della cache" dalle impostazioni di MHM Rentiva.
    2. Prova a usare il parametro `cache="false"` negli shortcode.

### Su un sito con Polylang o WPML, i visitatori vedono i nomi in un'altra lingua?
- **Dalla versione 6.4.0:** il messaggio di disponibilità della pagina del veicolo e i nomi di carburante, cambio e categoria nella barra laterale di ricerca compaiono nella lingua di ciascun visitatore. Le cache condivise di MHM Rentiva non contengono testo; i nomi delle categorie vengono letti dai termini del tuo plugin di traduzione.
- **Soluzione se una lingua mostra ancora nomi errati:** traduci le categorie dei veicoli nel tuo plugin di traduzione e svuota la cache delle pagine.

### Come si configura un sito in più lingue? {#multilingual-site}
Dalla 6.10.0, i link, gli indirizzi dei veicoli, il menu delle lingue e l'hreflang portano alla pagina nella lingua del visitatore. È stato verificato con Polylang.
1. **Pagine:** crea ogni pagina di MHM Rentiva una volta per lingua e collega le pagine come traduzioni l'una dell'altra nel tuo plugin di traduzione.
2. **Veicoli:** non tradurli. Tieni una sola copia di ogni veicolo; viene mostrata in tutte le lingue. Se il tuo plugin di traduzione tiene una copia per ogni lingua, ogni copia ha il proprio calendario e lo stesso veicolo può essere noleggiato due volte. MHM Rentiva ti avvisa.
3. **Carrello, checkout e Il mio account:** queste pagine appartengono a WooCommerce, quindi le collega il componente aggiuntivo per WooCommerce del tuo plugin di traduzione. Con il solo Polylang gratuito, il checkout appare nella lingua principale.
4. **Pagine dei venditori (Pro):** l'elenco venditori e ogni pagina di venditore hanno un indirizzo in ogni lingua. La parola nell'indirizzo è la stessa in tutte le lingue.

### I servizi di mappa o di localizzazione non funzionano?
- **Motivo:** chiave API di Google Maps non valida o HTTP referer limitato.
- **Soluzione:** verifica la chiave da MHM Rentiva > Impostazioni > scheda API.

---

## 📝 Checklist per la risoluzione dei problemi
Se il problema persiste, segui questi passaggi:
1. Attiva la modalità `WP_DEBUG`.
2. Esamina i record di `AdvancedLogger` (log di sistema).
3. Disattiva temporaneamente gli altri plugin per verificare la presenza di conflitti tra plugin.

## Registro delle modifiche
| Data | Versione | Nota |
|---|---|---|
| 02.01.2027 | 6.10.0 | Configurazione di un sito multilingue. |
| 23.12.2026 | 6.7.0 | Prezzi che non possono essere calcolati e prenotazioni rifiutate per il numero di giorni. |
| 01.12.2026 | 6.5.0 | Aggiunta la domanda sul pagamento residuo. |
| 18.11.2026 | 6.4.0 | Aggiunta la nota sul multilingua (Polylang/WPML). |
| 23.04.2026 | 4.27.2 | Aggiunta la traduzione inglese. |
| 19.03.2026 | 4.21.2 | Aggiunti elementi dettagliati di risoluzione dei problemi per prenotazioni, pagamenti e venditori. |
