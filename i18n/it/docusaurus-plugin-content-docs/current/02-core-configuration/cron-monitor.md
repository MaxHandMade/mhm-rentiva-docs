---
id: cron-monitor
title: "Monitoraggio cron job"
sidebar_label: "Monitoraggio cron job"
sidebar_position: 15
slug: /core-configuration/cron-monitor
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

La scheda Monitoraggio cron job è l'area di amministrazione in cui puoi monitorare in tempo reale lo stato delle attività automatiche (operazioni pianificate) che MHM Rentiva esegue in background. Puoi accedervi da **MHM Rentiva > Impostazioni > Monitoraggio cron job**.

Il plugin usa il sistema WP-Cron per operazioni come l'invio delle email, l'annullamento delle prenotazioni e la pulizia dei dati.

---

## 🕒 Attività principali monitorate

Da questo pannello puoi visualizzare tutte le code e i job pianificati specifici del plugin:

- **Annullamento automatico delle prenotazioni:** rimuove automaticamente dal sistema le prenotazioni in attesa di pagamento il cui tempo limite è scaduto.
- **Coda email:** mette in coda e invia ai clienti i messaggi di conferma, promemoria o ringraziamento previsti.
- **Criteri di conservazione dei dati:** elimina i vecchi log e i dati temporanei in base ai periodi di conservazione definiti nelle Impostazioni.
- **Verifica licenza e aggiornamenti:** esegue periodicamente la convalida della licenza e controlla la disponibilità di nuove versioni del plugin.

---

### 🖼️ IMMAGINE: PANNELLO MONITORAGGIO CRON JOB
*(Impostazioni > scheda Monitoraggio cron job — elenco delle attività attive e pulsanti "Esegui ora")*

---

:::tip Intervento manuale
Se un'attività risulta "Pianificato" ma sembra bloccata, oppure se hai bisogno di eseguirla subito, premi il pulsante **"Esegui ora"** accanto al job corrispondente per avviarlo manualmente.
:::

---

### Riepilogo della sezione
- Sfrutta la **trasparenza sui processi in background** per vedere quali attività eseguirà il sistema e quando.
- **Semplifica il rilevamento degli errori**: un cron job non in esecuzione può bloccare l'invio delle email.
- Mantieni il **controllo operativo** avviando manualmente le attività critiche (ad es. l'annullamento) quando necessario.

### Registro delle modifiche
| Data | Versione | Nota |
| :--- | :--- | :--- |
| 23.04.2026 | 4.27.2 | Aggiunta la traduzione inglese. |
| 19.03.2026 | 4.21.2 | Creata la documentazione del Monitoraggio cron job come pagina autonoma. |
