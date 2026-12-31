---
id: email-configuration
title: "E-mailconfiguratie"
sidebar_label: "E-mailconfiguratie"
sidebar_position: 8
slug: /core-configuration/email-configuration
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

Op het tabblad E-mailconfiguratie bepaal je de afzenderidentiteit, de ontwerpdetails en de verzendmodi van automatische meldingen die het systeem verstuurt. Je opent het via **MHM Rentiva > Instellingen > E-mailconfiguratie**.

:::info WooCommerce-integratie
Als WooCommerce is geïnstalleerd, worden de belangrijkste transactionele e-mails (orderbevestigingen enz.) via WooCommerce beheerd. De instellingen hier gelden voor plugin-specifieke interne meldingen (beheerderswaarschuwingen, aangepaste berichten aan klanten enz.).
:::

---

## 📧 Afzender- en ontwerpinstellingen

Bepaal hoe e-mails er voor klanten uitzien:

- **Naam afzender:** De naam die in het veld 'Van' van e-mails wordt getoond (bijv. City Car Rental).
- **E-mail afzender:** Het adres waarvandaan e-mails worden verzonden (bijv. info@site.com).
- **Antwoordadres (Reply-To):** Het adres waar antwoorden naartoe gaan wanneer een klant op een e-mail reageert.
- **Basiskleur:** Stelt de kleuren van knoppen, koppen en accenten in de e-mailtemplates in.
- **Kopafbeelding (logo-URL):** Het logo dat bovenaan e-mails wordt getoond.
- **Footertekst:** De copyright- en contactvermelding die onderaan alle e-mails verschijnt.

---

## 🛠️ Verzend- en testtools

- **Test-e-mail voor verbinding verzenden:** Stuurt je direct een testbericht om te controleren of je configuratie correct werkt.
- **Uitgaande e-mails inschakelen:** Schakelt de toestemming van het systeem om automatische e-mails te verzenden in of uit.
- **Productiesandbox (testmodus):** Wanneer dit actief is, worden er geen e-mails aan klanten bezorgd — alle berichten worden omgeleid naar het opgegeven 'Test-e-mailadres'.

---

## ⚙️ Geavanceerde technische instellingen

- **Pad voor template-overschrijving:** Het mappad dat wordt gebruikt wanneer je e-mailontwerpen via je thema wilt aanpassen (standaard: `mhm-rentiva/emails/`).
- **Automatisch verzenden op de achtergrond:** Verstuurt automatische e-mails op de achtergrond, zodat de laadsnelheid van pagina's niet wordt beïnvloed.
- **Communicatielogs inschakelen:** Slaat een kopie van alle verzonden e-mails op in de database.
- **Bewaartermijn logs (dagen):** Bepaalt na hoeveel dagen records automatisch worden verwijderd (bijv. 30 dagen).
  - De dagelijkse opschoning verwijdert de e-mailregistraties niet van een boeking die wordt bewaard tot de door jou ingestelde bewaartermijn afloopt (zie [Boekingsinstellingen](./booking-settings.md)). Ze worden elke 30 dagen opnieuw bekeken en verwijderd zodra de boeking niet langer wordt bewaard. Sinds 6.6.0.

---

![Instellingen > tabblad E-mailconfiguratie](/img/docs/screens/settings-email.webp)

*Instellingen > tabblad E-mailconfiguratie, gedeelte met afzender- en loginstellingen*

---

### Samenvatting van deze sectie
- Stem de afzendernaam en kleuren af op je **huisstijl**.
- Gebruik de **Testmodus** om meldingen veilig te controleren voordat je live gaat.
- Gebruik **verzenden op de achtergrond** om de prestaties van je site op peil te houden.

### Wijzigingslogboek
| Datum | Versie | Opmerking |
| :--- | :--- | :--- |
| 14.12.2026 | 6.6.0 | De logopschoning bewaart de registraties van een boeking die onder de door jou ingestelde bewaartermijn wordt bewaard. |
| 23.04.2026 | 4.27.2 | Engelse vertaling toegevoegd. |
| 19.03.2026 | 4.21.2 | Documentatie voor E-mailconfiguratie aangemaakt op basis van een schermafbeelding van het paneel en code-analyse. |
