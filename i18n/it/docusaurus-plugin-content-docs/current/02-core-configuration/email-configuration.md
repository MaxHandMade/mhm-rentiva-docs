---
id: email-configuration
title: "Configurazione email"
sidebar_label: "Configurazione email"
sidebar_position: 8
slug: /core-configuration/email-configuration
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

La scheda Configurazione email è il punto in cui definisci l'identità del mittente, i dettagli grafici e le modalità di invio delle notifiche automatiche inviate dal sistema. Puoi accedervi da **MHM Rentiva > Impostazioni > Configurazione email**.

:::info Integrazione con WooCommerce
Quando WooCommerce è installato, le principali email transazionali (conferme d'ordine, ecc.) sono gestite tramite WooCommerce. Le impostazioni qui riportate si applicano alle notifiche interne specifiche del plugin (avvisi per l'amministratore, messaggi personalizzati ai clienti, ecc.).
:::

---

## 📧 Impostazioni mittente e design

Definisci come le email appaiono ai clienti:

- **Nome mittente:** il nome mostrato nel campo "Da" delle email (ad es. City Car Rental).
- **Email mittente:** l'indirizzo da cui vengono inviate le email (ad es. info@site.com).
- **Indirizzo di risposta (Reply-To):** l'indirizzo a cui arrivano le risposte quando un cliente risponde a un'email.
- **Colore di base:** imposta i colori di pulsanti, titoli ed elementi in evidenza nei template delle email.
- **Immagine dell'header (URL del logo):** il logo mostrato nella parte superiore delle email.
- **Testo del footer:** la nota di copyright e contatto che compare in fondo a tutte le email.

---

## 🛠️ Strumenti di invio e test

- **Invia email di test della connessione:** ti invia immediatamente un messaggio di prova per verificare che la configurazione funzioni correttamente.
- **Abilita email in uscita:** attiva o disattiva l'autorizzazione del sistema a inviare email automatiche.
- **Sandbox di produzione (modalità test):** quando è attiva, nessuna email viene recapitata ai clienti: tutti i messaggi vengono reindirizzati all'"Indirizzo email di test" indicato.

---

## ⚙️ Impostazioni tecniche avanzate

- **Percorso di sovrascrittura dei template:** il percorso della cartella usato quando vuoi personalizzare il design delle email tramite il tuo tema (predefinito: `mhm-rentiva/emails/`).
- **Invio automatico in background:** invia le email automatiche in background per non incidere sulla velocità di caricamento delle pagine.
- **Abilita i log delle comunicazioni:** salva nel database una copia di tutte le email inviate.
- **Conservazione dei log (giorni):** definisce dopo quanti giorni i record vengono eliminati automaticamente (ad es. 30 giorni).
  - La pulizia giornaliera non elimina le voci email di una prenotazione che viene conservata fino al termine del periodo di conservazione da te impostato (vedi [Impostazioni prenotazione](./booking-settings.md)). Le ricontrolla ogni 30 giorni e le elimina quando la prenotazione non viene più conservata. Dalla versione 6.6.0.

---

![Impostazioni > scheda Configurazione email](/img/docs/screens/settings-email.webp)

*Impostazioni > scheda Configurazione email, area delle impostazioni del mittente e dei log*

---

### Riepilogo della sezione
- Imposta il nome del mittente e i colori in linea con la tua **identità di marca**.
- Usa la **Modalità test** per verificare in sicurezza le notifiche prima di andare online.
- Usa l'**invio in background** per mantenere le prestazioni del tuo sito.

### Registro delle modifiche
| Data | Versione | Nota |
| :--- | :--- | :--- |
| 14.12.2026 | 6.6.0 | La pulizia dei log conserva le voci di una prenotazione mantenuta entro il periodo di conservazione da te impostato. |
| 23.04.2026 | 4.27.2 | Aggiunta la traduzione in inglese. |
| 19.03.2026 | 4.21.2 | Creata la documentazione di Configurazione email sulla base dello screenshot del pannello e dell'analisi del codice. |
