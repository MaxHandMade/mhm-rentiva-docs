---
id: settings
title: "Impostazioni generali"
sidebar_label: "Impostazioni generali"
sidebar_position: 1
slug: /core-configuration/settings
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

La pagina Impostazioni generali è il punto di partenza in cui configuri i principi di funzionamento di base del plugin, la valuta e l'identità aziendale. Puoi accedervi dalla scheda **MHM Rentiva > Impostazioni > Impostazioni generali**.

---

## ⚙️ Configurazione generale

Questa sezione definisce le preferenze di base del sistema per la visualizzazione e la valuta.

- **Valuta:** MHM Rentiva funziona in piena integrazione con WooCommerce. Se WooCommerce è attivo sul tuo sito, la valuta viene presa da WooCommerce e l'impostazione qui sotto si limita a seguirla. Senza WooCommerce, il plugin usa la propria impostazione della valuta, che per impostazione predefinita è **USD**.
- **Posizione della valuta:** anche le impostazioni di posizionamento, come il simbolo a sinistra/destra, sono gestite centralmente tramite WooCommerce.
- **Modalità scura:** definisce lo schema di colori del pannello di amministrazione.
    - **Automatico (sistema):** passa automaticamente in base alla modalità del tuo sistema operativo (notte/giorno).
    - **Chiara / Scura:** puoi scegliere un aspetto fisso.

---

### 🖼️ IMMAGINE: SCHERMATA CONFIGURAZIONE GENERALE
*(Impostazioni > scheda Impostazioni generali, area delle preferenze di valuta e aspetto)*

---

## 🏢 Informazioni sul marchio e di contatto

Le informazioni che inserisci qui vengono usate automaticamente come segnaposto nelle email destinate ai clienti, nelle fatture PDF e nei moduli di contatto.

- **Nome del brand:** il nome completo della tua azienda o del tuo marchio.
- **Email di supporto:** l'indirizzo email usato per il servizio clienti.
- **Telefono di contatto:** il numero di contatto ufficiale della tua azienda (si consiglia il formato +90 555...).
- **Orari di supporto:** l'orario di lavoro durante il quale fornisci assistenza ai clienti (ad es. 09:00 – 18:00).

---

## 💡 Note tecniche

:::info
Se vuoi cambiare la valuta e WooCommerce è installato, effettua la modifica in **WooCommerce > Impostazioni > Generale**. MHM Rentiva rileverà la modifica all'istante.
:::

---

### Riepilogo della sezione
- La **valuta** di base del sistema funziona in sincronia con WooCommerce.
- L'aspetto del pannello di amministrazione (Modalità scura) si configura tramite **Configurazione generale**.
- Le **Informazioni sul marchio** costituiscono l'identità aziendale dei documenti e dei modelli email.

### Registro delle modifiche
| Data | Versione | Nota |
| :--- | :--- | :--- |
| 23.04.2026 | 4.27.2 | Aggiunta la traduzione inglese. |
| 19.03.2026 | 4.21.2 | Documentazione delle Impostazioni generali aggiornata in base allo screenshot del pannello. |
