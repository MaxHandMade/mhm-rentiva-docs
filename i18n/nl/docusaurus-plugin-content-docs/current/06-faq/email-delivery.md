---
id: email-delivery
title: "Problemen met het verzenden en afleveren van e-mails"
sidebar_label: "E-mailaflevering"
sidebar_position: 20
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Doel
MHM Rentiva leunt sterk op het e-mailsysteem voor boekingsbevestigingen en meldingen aan aanbieders. Op deze pagina lees je hoe je fouten bij het verzenden van e-mails opspoort en oplost.
:::

# 📧 Problemen met het verzenden en afleveren van e-mails

Systeem-e-mails (`Mailer::send`) gebruiken de standaard WordPress-functie `wp_mail()`. Afleverproblemen hebben meestal te maken met de serverconfiguratie of de e-mailprovider.

---

## ❌ 1. E-mails worden helemaal niet verzonden (systeemfouten)

### Logs controleren
- **Diagnose:** Controleer e-mailfouten via het tabblad MHM Rentiva > Systeemlogs (AdvancedLogger). Het berichttype `EmailLog` registreert elke verzendpoging.
- **Oplossing:** Werk je SMTP-instellingen bij op basis van de foutmelding die de klasse `Mailer` teruggeeft.

### SMTP-configuratie
- **Reden:** De PHP-functie `mail()` wordt op veel moderne servers geblokkeerd.
- **Oplossing:** Stel een SMTP-provider in (SendGrid, Mailgun enz.) met een plugin zoals "WP Mail SMTP" of rechtstreeks via de instellingen van MHM Rentiva.

---

## 📂 2. E-mails komen in de spam terecht

### SPF-, DKIM- en DMARC-records
- **Reden:** De autorisatie van je domein om e-mails te verzenden is mogelijk niet correct ingesteld.
- **Oplossing:** Controleer de volgende records in je DNS-instellingen:
    - **SPF:** Moet het IP-adres van de server bevatten die de e-mails verstuurt.
    - **DKIM:** Maakt het digitaal ondertekenen van e-mails mogelijk.
    - **DMARC:** Legt een beleid vast tegen vervalste e-mails.

### Afzenderadres komt niet overeen
- **Reden:** Het veld "E-mail afzender" in de instellingen komt mogelijk niet overeen met het e-mailadres van het SMTP-account.
- **Oplossing:** Zorg dat het afzenderadres (`From:`) overeenkomt met het geautoriseerde SMTP-adres.

---

## 🕒 3. Vertraagde aflevering en wachtrijproblemen

### Status van WordPress Cron (WP-Cron)
- **Reden:** Het systeem verwerkt bulk-e-mails of uitgestelde meldingen via WP-Cron. Als je site geen bezoekers krijgt, wordt Cron mogelijk niet uitgevoerd.
- **Oplossing:** Stel een echte cronjob op de server in die `wp-cron.php` elke minuut aanroept.

### Limieten van de provider
- **Reden:** Bij gedeelde hostingpakketten kunnen limieten per uur gelden voor het aantal e-mails.
- **Oplossing:** Controleer je limieten of stap over op een professionele dienst voor e-mailaflevering.

---

## 🛠️ 4. Testmodus en debuggen

### E-mailtestmodus
- **Controle:** Als de instelling `mhmrentiva_email_test_mode` is ingeschakeld, worden e-mails alleen gelogd in `AdvancedLogger` in plaats van naar echte ontvangers verzonden.
- **Oplossing:** Zorg ervoor dat de testmodus is uitgeschakeld voordat je live gaat.

### Fouten in templates
- **Reden:** Als er een aangepaste HTML-template (`EmailTemplates`) wordt gebruikt, kan foutieve PHP-code de aflevering tegenhouden.
- **Oplossing:** Test het verzenden met de standaardtemplate.

## Checklist
1. Controleer het berichttype `EmailLog`.
2. Test de SMTP-verbinding.
3. Controleer de DNS-records van je domein (SPF/DKIM).
4. Bevestig dat de testmodus is uitgeschakeld.

## Wijzigingslog
| Datum | Versie | Opmerking |
|---|---|---|
| 23.04.2026 | 4.27.2 | Engelse vertaling toegevoegd. |
| 19.03.2026 | 4.21.2 | Details over SMTP, DNS (SPF/DKIM) en testmodus toegevoegd. |
