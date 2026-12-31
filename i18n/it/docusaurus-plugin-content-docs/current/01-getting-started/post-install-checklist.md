---
id: post-install-checklist
title: "Checklist post-installazione"
sidebar_label: "Checklist"
sidebar_position: 4
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

Dopo aver completato i passaggi di installazione e la procedura guidata di configurazione, segui la checklist qui sotto per assicurarti che il tuo sito sia pienamente funzionante. Questa checklist è l'ultimo controllo di sicurezza prima di iniziare ad accettare prenotazioni reali.

---

### 🛠️ Verifica della configurazione
- [ ] **Impostazioni salvate:** tutte le schede della pagina `MHM Rentiva > Impostazioni` sono state controllate e salvate.
- [ ] **Valuta:** la valuta e il simbolo vengono visualizzati correttamente nella scheda `Impostazioni generali`.
- [ ] **Data e ora:** il fuso orario del tuo sito (`Impostazioni > Generali`) corrisponde alla sede della tua attività.
- [ ] **Licenza:** hai verificato che la tua chiave risulti "Attivo" nella pagina `Licenza`.

### 📄 Pagine e shortcode
- [ ] **Assegnazione delle pagine:** ogni funzione (Ricerca, Elenco, Dettaglio, Checkout, Il mio account) è assegnata alla pagina corretta in `Impostazioni > Pagine shortcode`.
- [ ] **Test di visualizzazione:** le pagine generate si aprono correttamente e senza errori sul frontend.
- [ ] **Integrazione nel menu:** la Dashboard cliente (Il mio account) e le pagine di ricerca sono state aggiunte al menu principale.

### 💰 Pagamenti e finanze
- [ ] **Gateway di pagamento:** i metodi di pagamento di WooCommerce (Stripe, PayPal, bonifico bancario, ecc.) sono stati attivati.
- [ ] **Pagamento di prova:** è stato completato con successo almeno un pagamento di prenotazione in modalità Sandbox/Test.
- [ ] **Calcolo del prezzo:** i prezzi giornalieri dei veicoli e i servizi aggiuntivi vengono riportati correttamente nel carrello.

### 📧 Sistema di notifiche
- [ ] **Email di prova:** è stata inviata un'email di prova tramite `Impostazioni > Template email`.
- [ ] **Verifica SMTP:** le email raggiungono i destinatari senza finire nella cartella Spam (si consiglia SMTP).
- [ ] **Notifiche all'amministratore:** viene attivata una notifica email all'amministratore quando si riceve una nuova prenotazione.

### 🚗 Gestione di veicoli e inventario
- [ ] **Veicolo di esempio:** è stato aggiunto al sistema almeno un veicolo con attributi reali.
- [ ] **Categorie:** i veicoli sono stati raggruppati per classe (Economy, SUV, VIP, ecc.).
- [ ] **Verifica del calendario:** il calendario di disponibilità del veicolo si aggiorna correttamente dopo una prenotazione.

---

## Verifica tecnica (per sviluppatori)

Se riscontri un problema tecnico, controlla quanto segue:

1. **Permalink:** visita `Impostazioni > Permalink` e fai clic su "Salva le modifiche" per svuotare le regole di riscrittura (`flush_rewrite_rules`).
2. **Sincronizzazione WooCommerce:** usa i log di `WooCommerceBridge` per verificare che MHM Rentiva invii i dati al carrello di WooCommerce.
3. **Verifica del database:** puoi verificare i dati delle sessioni attive nella tabella `wp_mhmrentiva_sessions` tramite phpMyAdmin.

---

### Riepilogo della sezione
- La checklist è composta da **5 categorie principali**.
- Completare un pagamento di prova **prima di andare online** è fondamentale.
- **Svuotare i permalink** risolve molti errori relativi alle pagine.

### Registro delle modifiche
| Data | Versione | Nota |
| :--- | :--- | :--- |
| 23.04.2026 | 4.27.2 | Aggiunta la traduzione inglese. |
| 18.03.2026 | 4.21.2 | Struttura della checklist aggiornata con icone e categorie moderne. |
| 26.02.2026 | 4.21.0 | Creata la versione iniziale. |
