---
id: email-delivery
title: "Problemi di invio e consegna delle email"
sidebar_label: "Consegna email"
sidebar_position: 20
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Scopo
MHM Rentiva si affida in larga misura al sistema email per le conferme di prenotazione e le notifiche ai venditori. Questa pagina spiega come diagnosticare e risolvere i problemi di invio delle email.
:::

# 📧 Problemi di invio e consegna delle email

Le email di sistema (`Mailer::send`) usano la funzione predefinita di WordPress `wp_mail()`. I problemi di consegna dipendono generalmente dalla configurazione del server o dal provider del servizio email.

---

## ❌ 1. Le email non vengono inviate affatto (errori di sistema)

### Controllo dei log
- **Diagnosi:** controlla gli errori delle email nella scheda MHM Rentiva > Log di sistema (AdvancedLogger). Il post type `EmailLog` registra ogni tentativo di invio.
- **Soluzione:** aggiorna le impostazioni SMTP in base al messaggio di errore restituito dalla classe `Mailer`.

### Configurazione SMTP
- **Motivo:** la funzione PHP `mail()` è bloccata su molti server moderni.
- **Soluzione:** configura un provider SMTP (SendGrid, Mailgun, ecc.) usando un plugin come "WP Mail SMTP" oppure direttamente dalle impostazioni di MHM Rentiva.

---

## 📂 2. Le email finiscono nello spam

### Record SPF, DKIM e DMARC
- **Motivo:** l'autorizzazione all'invio di email per il tuo dominio potrebbe non essere definita correttamente.
- **Soluzione:** verifica i seguenti record nelle impostazioni DNS:
    - **SPF:** deve includere l'indirizzo IP del server che invia le email.
    - **DKIM:** consente la firma digitale delle email.
    - **DMARC:** stabilisce una policy contro le email contraffatte.

### Indirizzo mittente non corrispondente
- **Motivo:** l'"Email mittente" nelle impostazioni potrebbe non corrispondere all'email dell'account SMTP.
- **Soluzione:** fai in modo che l'indirizzo mittente (`From:`) corrisponda all'indirizzo SMTP autorizzato.

---

## 🕒 3. Consegna ritardata e problemi di coda

### Stato del Cron di WordPress (WP-Cron)
- **Motivo:** il sistema elabora le email in blocco o le notifiche ritardate tramite WP-Cron. Se il tuo sito non riceve traffico, il Cron potrebbe non essere eseguito.
- **Soluzione:** imposta un vero cron job lato server che attivi `wp-cron.php` ogni minuto.

### Limiti del provider di servizi
- **Motivo:** i piani di hosting condiviso possono imporre limiti orari all'invio di email.
- **Soluzione:** controlla i tuoi limiti o passa a un servizio professionale di consegna email.

---

## 🛠️ 4. Modalità test e debug

### Modalità test delle email
- **Controllo:** se l'impostazione `mhmrentiva_email_test_mode` è attiva, le email vengono solo registrate in `AdvancedLogger` invece di essere inviate ai destinatari reali.
- **Soluzione:** assicurati che la modalità test sia disattivata prima di andare online.

### Errori nei template
- **Motivo:** se viene usato un template HTML personalizzato (`EmailTemplates`), codice PHP difettoso può bloccare la consegna.
- **Soluzione:** prova l'invio usando il template predefinito.

## Checklist
1. Controlla il post type `EmailLog`.
2. Testa la connessione SMTP.
3. Verifica i record DNS del dominio (SPF/DKIM).
4. Conferma che la modalità test sia disattivata.

## Registro delle modifiche
| Data | Versione | Nota |
|---|---|---|
| 23.04.2026 | 4.27.2 | Aggiunta la traduzione inglese. |
| 19.03.2026 | 4.21.2 | Aggiunti dettagli su SMTP, DNS (SPF/DKIM) e modalità test. |
