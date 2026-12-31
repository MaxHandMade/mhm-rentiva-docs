---
id: emails
title: "Email e notifiche"
sidebar_label: "Configurazione email"
sidebar_position: 5
slug: /core-configuration/emails
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

MHM Rentiva include un sistema di notifiche email che tiene informati sia l'amministratore sia il cliente in ogni fase del processo di prenotazione. I dati del mittente e l'aspetto delle email si impostano in **MHM Rentiva > Impostazioni > Email**; il contenuto di ciascuna email si modifica in **MHM Rentiva > Impostazioni > Template delle notifiche**.

---

## 📧 Configurazione generale delle email

Configura le impostazioni di base in modo che tutte le email abbiano un aspetto professionale (consulta [Configurazione email](./email-configuration.md) per tutti i campi):
- **Nome mittente ed email mittente:** il nome e l'indirizzo che i tuoi clienti vedranno nella loro casella di posta.
- **Immagine dell'header (URL del logo):** il logo aziendale che appare in cima alle email.
- **Colore di base:** un colore in linea con il tuo brand per pulsanti e titoli.

:::important Raccomandazione SMTP
La funzione predefinita `mail()` di WordPress spesso fa finire le email nella cartella "Spam". Per una consegna affidabile, ti consigliamo vivamente di collegare un server SMTP, come SendGrid, Mailgun o il tuo, usando un plugin come **WP Mail SMTP**.
:::

---

## 📝 Variabili dei template (segnaposto)

Usa i seguenti tag dinamici per personalizzare i template. Il sistema sostituisce questi tag con i dati reali al momento dell'invio dell'email. Nel corpo dell'email i valori vengono stampati come testo (un link o del markup digitato in un nome resta testo semplice); i tag che terminano con `url` vengono ripuliti come indirizzi di link:

| Tag | Descrizione |
| :--- | :--- |
| `{salutation_name}` | Il nome del cliente per il saluto ("`Dear {salutation_name},`"). Quando la prenotazione non ha un nome stampa "gentile cliente", così un cliente non legge mai "Gentile ,". |
| `{contact_name}` / `{customer_name}` | Il nome completo del cliente. |
| `{contact_email}` | L'indirizzo email del cliente. |
| `{booking_id}` | Il numero di prenotazione mostrato al cliente (il numero dell'ordine, se presente). |
| `{vehicle_title}` | Il titolo del veicolo noleggiato. |
| `{pickup_date}` | La data di ritiro. |
| `{dropoff_date}` / `{return_date}` | La data di riconsegna. |
| `{pickup_time}` | L'ora di ritiro. |
| `{return_time}` / `{dropoff_time}` | L'ora di riconsegna. |
| `{pickup_datetime}` | La data e l'ora di ritiro insieme, ad esempio "01/07/2099, 10:00". Stampa solo la data quando non è memorizzata alcuna ora. |
| `{return_datetime}` / `{dropoff_datetime}` | La data e l'ora di riconsegna insieme; solo la data quando non è memorizzata alcuna ora. |
| `{total_price}` | Costo totale del noleggio (con simbolo di valuta). |
| `{status}` | Lo stato della prenotazione. |
| `{site_name}` | Il nome del tuo sito web. |
| `{site_url}` | L'indirizzo del tuo sito web. |
| `{my_account_url}` | La pagina Il mio account del cliente. |

Le email di rimborso accettano anche `{amount}`, `{currency}` e `{reason}`.

:::info Date e orari
Le date e gli orari nelle email seguono il formato della data, il formato dell'ora, il fuso orario e la lingua del tuo sito (**Impostazioni > Generale** in WordPress), e le email di prenotazione predefinite stampano la data con l'ora accanto. L'email di promemoria riporta sia il ritiro sia la riconsegna, e anche l'email di cancellazione stampa le date.
:::

---

## 🧪 Test e anteprima

Verifica sempre le modifiche ai template prima di pubblicarle:
1. **Anteprima:** usa la scheda **Anteprima email** nella pagina Template delle notifiche per vedere il design nel browser.
2. **Invia email di prova:** invia un vero messaggio di prova a un indirizzo email specifico per verificare la compatibilità con i dispositivi mobili.

---

![Scheda Impostazioni > Template delle notifiche, editor dei template](/img/docs/screens/settings-email-templates.webp)

*Scheda MHM Rentiva > Impostazioni > Template delle notifiche — schermata dell'editor dei template*

---

## Nota tecnica: log delle email

Quando **Abilita i log delle comunicazioni** è attivo, il plugin registra le email inviate nel custom post type (CPT) `EmailLog`. Se un cliente dice "Non ho ricevuto nessuna email", puoi verificare dall'amministrazione di WordPress se l'email è stata inviata controllando questi log.

```php
// Use the Mailer class for programmatic email sending:
Mailer::send($to, $subject, $template_id, $data);
```

---

### Riepilogo della sezione
- **L'uso di SMTP** è fondamentale per una consegna riuscita.
- I template possono essere personalizzati con i **tag dinamici**.
- Tutti gli invii possono essere tracciati nel log delle email.

### Registro delle modifiche
| Data | Versione | Nota |
| :--- | :--- | :--- |
| 03.12.2026 | 6.5.2 | I valori dei tag vengono stampati come testo nel corpo dell'email. |
| 18.11.2026 | 6.4.0 | L'elenco dei segnaposto ora corrisponde al plugin (aggiunti `{salutation_name}` e i tag di ora e data-ora; rimossi `{vehicle_name}` e `{site_title}`: non sono supportati); data e ora seguono il formato del sito; nomi delle impostazioni corretti. |
| 23.04.2026 | 4.27.2 | Aggiunta la traduzione inglese. |
| 18.03.2026 | 4.21.2 | Contenuto aggiornato al modello ibrido; aggiunte note su SMTP. |
| 26.02.2026 | 4.21.0 | Creata la versione iniziale. |
