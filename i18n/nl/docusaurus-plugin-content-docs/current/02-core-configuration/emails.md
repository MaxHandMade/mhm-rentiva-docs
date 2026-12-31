---
id: emails
title: "E-mails en meldingen"
sidebar_label: "E-mailconfiguratie"
sidebar_position: 5
slug: /core-configuration/emails
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

MHM Rentiva bevat een systeem voor e-mailmeldingen dat zowel de beheerder als de klant bij elke stap van het boekingsproces op de hoogte houdt. De afzendergegevens en het uiterlijk van de e-mails stel je in via **MHM Rentiva > Instellingen > E-mail**; de inhoud van elke e-mail bewerk je via **MHM Rentiva > Instellingen > Meldingstemplates**.

---

## 📧 Algemene e-mailconfiguratie

Configureer de basis zodat alle e-mails er professioneel uitzien (zie [E-mailconfiguratie](./email-configuration.md) voor elk veld):
- **Afzendernaam en afzender-e-mail:** de naam en het adres die je klanten in hun inbox zien.
- **Kopafbeelding (logo-URL):** het bedrijfslogo dat bovenaan de e-mails verschijnt.
- **Basiskleur:** een kleur die past bij je merk, voor knoppen en koppen.

:::important SMTP-aanbeveling
De standaardfunctie `mail()` van WordPress zorgt er vaak voor dat e-mails in de map "Spam" terechtkomen. Voor een betrouwbare aflevering raden we je sterk aan een SMTP-server te koppelen — zoals SendGrid, Mailgun of je eigen server — met een plugin zoals **WP Mail SMTP**.
:::

---

## 📝 Templatevariabelen (placeholders)

Gebruik de volgende dynamische tags om templates te personaliseren. Het systeem vervangt deze tags door echte gegevens bij het verzenden van de e-mail. In de hoofdtekst van de e-mail worden de waarden als tekst weergegeven (een link of opmaak die in een naam is getypt, blijft platte tekst); tags die eindigen op `url` worden opgeschoond als linkadressen:

| Tag | Beschrijving |
| :--- | :--- |
| `{salutation_name}` | De naam van de klant voor een aanhef ("`Dear {salutation_name},`"). Als de boeking geen naam heeft, wordt "gewaardeerde klant" weergegeven, zodat een klant nooit "Beste ," leest. |
| `{contact_name}` / `{customer_name}` | De volledige naam van de klant. |
| `{contact_email}` | Het e-mailadres van de klant. |
| `{booking_id}` | Het boekingsnummer dat aan de klant wordt getoond (het bestelnummer als dat er is). |
| `{vehicle_title}` | De titel van het gehuurde voertuig. |
| `{pickup_date}` | De ophaaldatum. |
| `{dropoff_date}` / `{return_date}` | De inleverdatum. |
| `{pickup_time}` | De ophaaltijd. |
| `{return_time}` / `{dropoff_time}` | De inlevertijd. |
| `{pickup_datetime}` | De ophaaldatum en -tijd samen, bijvoorbeeld "01/07/2099, 10:00". Geeft alleen de datum weer als er geen tijd is opgeslagen. |
| `{return_datetime}` / `{dropoff_datetime}` | De inleverdatum en -tijd samen; alleen de datum als er geen tijd is opgeslagen. |
| `{total_price}` | Totale huurkosten (met valutasymbool). |
| `{status}` | De boekingsstatus. |
| `{site_name}` | De naam van je website. |
| `{site_url}` | Het adres van je website. |
| `{my_account_url}` | De pagina Mijn account van de klant. |

E-mails over terugbetalingen accepteren ook `{amount}`, `{currency}` en `{reason}`.

:::info Datums en tijden
Datums en tijden in e-mails volgen de datumnotatie, tijdnotatie, tijdzone en taal van je site (**Instellingen > Algemeen** in WordPress), en de standaard reserveringsmails tonen de datum samen met de tijd ernaast. De herinneringsmail vermeldt zowel het ophalen als het inleveren, en de annuleringsmail toont ook de datums.
:::

---

## 🧪 Testen en voorbeeld

Controleer je templatewijzigingen altijd voordat je ze live publiceert:
1. **Voorbeeld:** gebruik het tabblad **E-mailvoorbeeld** op de pagina Meldingstemplates om het ontwerp in je browser te bekijken.
2. **Test-e-mail verzenden:** verstuur een echt testbericht naar een opgegeven e-mailadres om de compatibiliteit met mobiele apparaten te controleren.

---

![Instellingen > tabblad Meldingstemplates, templateditor](/img/docs/screens/settings-email-templates.webp)

*MHM Rentiva > Instellingen > tabblad Meldingstemplates — scherm van de templateditor*

---

## Technische opmerking: e-maillogs

Als **Communicatielogs inschakelen** aan staat, registreert de plugin verzonden e-mails onder het aangepaste berichttype (CPT) `EmailLog`. Als een klant zegt "Ik heb geen e-mail ontvangen", kun je in het WordPress-beheer aan de hand van deze logs controleren of de e-mail is verzonden.

```php
// Use the Mailer class for programmatic email sending:
Mailer::send($to, $subject, $template_id, $data);
```

---

### Samenvatting van deze sectie
- **Gebruik van SMTP** is cruciaal voor een succesvolle aflevering.
- Templates kun je personaliseren met **dynamische tags**.
- Alle verzendingen zijn te volgen in het e-maillog.

### Wijzigingslog
| Datum | Versie | Opmerking |
| :--- | :--- | :--- |
| 03.12.2026 | 6.5.2 | Tagwaarden worden als tekst weergegeven in de hoofdtekst van de e-mail. |
| 18.11.2026 | 6.4.0 | Lijst met placeholders komt nu overeen met de plugin (`{salutation_name}`, tags voor tijd en datum-tijd toegevoegd; `{vehicle_name}` en `{site_title}` verwijderd: deze worden niet ondersteund); datum en tijd volgen de notatie van de site; namen van instellingen gecorrigeerd. |
| 23.04.2026 | 4.27.2 | Engelse vertaling toegevoegd. |
| 18.03.2026 | 4.21.2 | Inhoud bijgewerkt naar hybride model; SMTP-opmerkingen toegevoegd. |
| 26.02.2026 | 4.21.0 | Eerste versie aangemaakt. |
