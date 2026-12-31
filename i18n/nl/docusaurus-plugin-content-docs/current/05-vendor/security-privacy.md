---
id: security-privacy
title: "Beveiligings- en privacyarchitectuur voor aanbieders"
sidebar_label: "Beveiliging & privacy"
sidebar_position: 30
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Pro-functie
Deze pagina beschrijft een mogelijkheid van de **MHM Rentiva Pro**-add-on. Deze maakt geen deel uit van de gratis
Lite-editie op WordPress.org en vereist dat Pro naast Lite is geïnstalleerd, plus een geldige licentie.
Zie [Edities — Lite vs Pro](/docs/) voor de volledige verdeling, of haal Pro op [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Doel
MHM Rentiva gebruikt een beveiligingsarchitectuur met meerdere lagen (Defense-in-Depth) om de financiële gegevens en persoonsgegevens van aanbieders te beschermen. Deze pagina legt de versleutelingsmethoden, de gegevensisolatie en de mechanismen voor de audittrail uit.
:::

# 🛡️ Beveiligings- en privacylagen

Gegevens van aanbieders worden beschermd door vier hoofdlagen, van het databaseniveau tot de applicatie-interface.

---

## 🔒 1. Versleuteling van financiële gegevens (IBAN en documenten)

De IBAN's en identiteitsdocumenten van aanbieders worden nooit als platte tekst opgeslagen.

- **Versleuteling:** moderne geauthenticeerde versleuteling (XChaCha20-Poly1305). Een waarde is gekoppeld aan de eigenaar en het veld, zodat deze niet naar een ander record gekopieerd kan worden en daar nog te openen is. IBAN's die vóór 6.3.0 door MHM Rentiva zijn opgeslagen, zijn bij de update omgezet; een IBAN die niet kon worden omgezet, wordt in een melding vermeld, en de aanbieder voert deze opnieuw in onder **Mijn profiel** (jij keurt deze goed).
- **Sleutel:** standaard afgeleid van de WordPress-sleutels (salts). Je kunt een eigen sleutel toevoegen: definieer `MHM_RENTIVA_SENSITIVE_KEY` in `wp-config.php` (een base64-gecodeerde waarde van 32 bytes). Zolang er geen is ingesteld, toont de pagina Aanbiedersbeheer een melding met een kant-en-klare regel. Voeg deze één keer toe, boven "That's all, stop editing!", en wijzig de WordPress-sleutels niet in dezelfde bewerking. **Begrepen, niet meer tonen** verbergt de melding voor jou wanneer je salts in `wp-config.php` staan; het advies blijft beschikbaar onder **Gereedschap > Sitediagnose**.
- **Bewaar de regel.** Gegevens die met de sleutel zijn opgeslagen, kunnen zonder die sleutel niet worden gelezen. Als de sleutel ontbreekt of afwijkt, zie je een foutmelding en kunnen IBAN's en documenten niet worden gelezen; de vorige waarde terugzetten lost dit op, een nieuwe sleutel definiëren herstelt niets. Verplaats de regel samen met de WordPress-sleutels wanneer je de site verhuist.
- **Inzien wordt vastgelegd.** De IBAN is overal gemaskeerd; **Tonen** op de pagina van de aanbieder of in het goedkeuringsvenster maakt deze zichtbaar, en elke keer dat deze wordt getoond, elk geopend document, elk IBAN-besluit, elk uitbetalingsbesluit en elke commissiewijziging wordt met de beheerder en het tijdstip in een auditlog vastgelegd.
- **Documenten** worden in privéopslag bewaard, niet in de openbare mediabibliotheek.

:::warning Sleutels
Als je alleen op de WordPress-sleutels vertrouwt, maakt het wijzigen ervan in `wp-config.php` bestaande IBAN's en documenten onleesbaar. Maak een back-up van de sleutels of definieer `MHM_RENTIVA_SENSITIVE_KEY`.
:::

---

## 🚦 2. Goedkeuring van wijzigingen in zeer kritieke velden

Een aanbieder kan de IBAN niet zelf wijzigen; er geldt een **goedkeuringsproces door de beheerder**.

### Workflow voor IBAN-wijziging
1. **Aanvraag:** in het aanbiederspaneel (**Mijn profiel > Uitbetalingsrekening**) voert de aanbieder de nieuwe IBAN in en vraagt een code aan.
2. **Code:** er wordt een 6-cijferige code naar het e-mailadres van het account gestuurd (15 minuten geldig, eenmalig te gebruiken). De aanbieder voert deze in om de aanvraag te versturen. Als het e-mailadres van het account in de afgelopen 72 uur is gewijzigd, wordt er geen aanvraag geaccepteerd.
3. **Wachten:** de nieuwe IBAN wordt versleuteld opgeslagen als openstaande aanvraag; uitbetalingen gaan nog steeds naar de geregistreerde IBAN. Jij en de aanbieder krijgen een e-mail.
4. **Besluit:** onder **Aanbiedersbeheer > IBAN-aanvragen** keur je de aanvraag goed of wijs je deze af. De aanbieder krijgt de uitkomst per e-mail.

**IBAN resetten** op de pagina van de aanbieder verwijdert de IBAN (de aanbieder krijgt een e-mail) en de aanbieder voert op dezelfde manier een nieuwe in. Voor een opgeheven account voer je de bankgegevens zelf in.

## 📁 3. Isolatie van gegevens en media

Aanbieders hebben geen toegang tot gegevens of mediabestanden van andere gebruikers.

- **Media-isolatie:** het filter `ajax_query_attachments_args` beperkt aanbieders tot het zien van alleen de afbeeldingen die ze zelf hebben geüpload.
- **Dashboard-isolatie:** de klasse `VendorOwnershipEnforcer` voegt automatisch een `post_author`-filter toe aan alle databasequery's en voorkomt zo ongeautoriseerde toegang.

---

## 📝 4. Audittrail

Alle kritieke beveiligingsgebeurtenissen worden gelogd via `AdvancedLogger`.

| Gebeurtenis | Inhoud | Niveau |
|---|---|---|
| IBAN-wijziging | "Aanbieder #X heeft een IBAN-wijziging aangevraagd." | `INFO` |
| Inlogpoging | Mislukte inlogpogingen op het aanbiedersdashboard. | `WARNING` |
| Goedkeuring uitbetaling | "Beheerder #Y heeft een uitbetaling voor aanbieder #X goedgekeurd." | `CRITICAL` |

Logs kun je volgen in de sectie **Systeemlogs** van het beheerpaneel en worden automatisch opgeschoond op basis van de instelling `mhmrentiva_log_retention_days`.

---

## 🧾 5a. Gegevens van de aanbieder op boekingsdocumenten

Sinds MHM Rentiva Pro 6.8.0. Een boekingsdocument dat aan een huurder wordt overhandigd (huurovereenkomst, overdrachts- en inleverrapporten) voor een voertuig van een aanbieder, toont een regel **Voertuigeigenaar**. Alleen deze onderdelen van het profiel van de aanbieder komen erop, en alleen als platte tekst, elk op één regel, met maximaal 120 tekens:

- de naam van de rekeninghouder (de weergavenaam als die er niet is) en de plaats;
- het belastingkantoor en een belastingnummer van **10 cijfers**. Een nummer van 11 cijfers is een persoonlijk identificatienummer en wordt nooit afgedrukt.

De IBAN, het e-mailadres, het telefoonnummer en geüploade documenten worden nooit afgedrukt. De gegevens zijn een eigen verklaring van de aanbieder en worden niet geverifieerd. Ze worden in het document gekopieerd wanneer het wordt verzegeld, zodat het exemplaar van de huurder, de afdruk en de export van persoonsgegevens ze bevatten zoals ze op dat moment waren, en het document wordt net als elk ander document bewaard gedurende de bewaartermijn die je instelt. De regel wordt ook toegevoegd als de licentie is verlopen. Zie [Huurdocumenten](../03-features-usage/rental-documents.md).

---

## ⚙️ 5. Technisch beveiligingsoverzicht

| Mechanisme | Type bescherming | Details |
|---|---|---|
| **Nonce (CSRF)** | Formulierbeveiliging | Unieke token voor elke AJAX- en formulierbewerking. |
| **Capability** | Autorisatie | Toegang buiten de rol `rentiva_vendor` wordt geblokkeerd. |
| **Maskering** | Privacy | Alleen de laatste 4 cijfers van IBAN's worden in de interface getoond. |

## Samenvatting van deze sectie
- IBAN's en identiteitsdocumenten worden versleuteld opgeslagen, optioneel met een eigen sleutel in `wp-config.php`.
- Kritieke wijzigingen vereisen goedkeuring van de beheerder.
- Isolatie in meerdere lagen houdt de gegevens van aanbieders van elkaar gescheiden.

## Wijzigingslog
| Datum | Versie | Opmerking |
|---|---|---|
| 14.12.2026 | Pro 6.8.0 | Gegevens van de aanbieder die op de boekingsdocumenten van een voertuig van een aanbieder worden afgedrukt, gedocumenteerd. |
| 01.12.2026 | Pro 6.7.0 | Versleuteling, de optionele `MHM_RENTIVA_SENSITIVE_KEY`, de IBAN-wijziging door de aanbieder met een per e-mail verstuurde code en het auditlog gedocumenteerd. |
| 23.04.2026 | 4.27.2 | Engelse vertaling toegevoegd. |
| 19.03.2026 | 4.21.2 | Details over gegevensversleuteling, de IBAN-goedkeuringsworkflow en media-isolatie toegevoegd. |
