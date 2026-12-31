---
id: maintenance
title: "Onderhoud en database opschonen"
sidebar_label: "Database opschonen"
sidebar_position: 14
slug: /core-configuration/maintenance
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

Regelmatig overbodige gegevens verwijderen en databasetabellen optimaliseren is essentieel voor de prestaties van het systeem op de lange termijn. Deze handelingen beheer je via het tabblad **MHM Rentiva > Instellingen > Database opschonen**.

---

## 🧹 Hulpmiddelen voor database-opschoning

Het paneel heeft zes knoppen die je met één klik kunt uitvoeren:

1.  **Database analyseren:** Scant de database en vult het **Rapport database-opschoning** hieronder in (de knop heet daarna *Integriteit analyseren*).
2.  **Verweesde metadata opschonen:** Verwijdert metagegevens die zijn achtergebleven van verwijderde voertuigen of boekingen.
3.  **Verlopen transients opschonen:** Verwijdert verlopen tijdelijke (transient) systeemgegevens.
4.  **Autoload optimaliseren:** Optimaliseert de `autoload`-opties die WordPress bij elk verzoek laadt, wat de snelheid verbetert.
5.  **Tabellen optimaliseren:** Maakt overhead in MySQL-tabellen vrij en vernieuwt de indexen.
6.  **Oude logs opschonen:** Verwijdert logs en wachtrij-items die ouder zijn dan 30 dagen definitief.

**Ongeldige metasleutels** schoon je op vanuit het rapport zelf: na een analyse toont de rij *Ongeldige metasleutels* een knop **Opschonen** wanneer er iets te verwijderen valt. Sinds 6.1.5 laat deze opschoning sleutels onder `_mhmcs_` met rust — die horen bij MHM Currency Switcher (de vaste prijzen van elk product en, waar bestellingen als berichten worden opgeslagen, de valuta en wisselkoers die bij elke bestelling zijn vastgelegd), niet bij MHM Rentiva.

:::info Geen back-up, geen verwijdering (6.1.5)
De opschoningen van ongeldige meta, verweesde meta en oude logs kopiëren wat ze gaan verwijderen eerst naar een back-uptabel. Als die back-uptabel niet kan worden aangemaakt of gevuld, **verwijdert de opschoning niets**, vertelt ze je waarom en verwijdert ze de back-uptabel die ze niet kon vullen. De back-ups die elke uitvoering maakt, staan vermeld onder **Incrementele opschoon-back-ups**.
:::

---

### 🖼️ AFBEELDING: PANEEL DATABASE OPSCHONEN
*(Tabblad Instellingen > Database opschonen en tabel met het opschoonrapport)*

---

## 💾 Systeemsnapshot (back-up)

Voordat je een kritieke handeling uitvoert, kun je een volledige back-up maken van al je verhuurgegevens (voertuigen, definities, boekingen).

- **Veilige opslag:** Back-ups worden opgeslagen in een beveiligde map zonder openbare webtoegang.
- **Herstellen (terugdraaien):** Als er een fout optreedt, kun je met één klik vanuit de lijst "Incrementele opschoon-back-ups" terugkeren naar een eerdere staat.

:::caution Kritieke waarschuwing
Opschoonhandelingen kunnen niet ongedaan worden gemaakt. Maak altijd een kopie van je systeem met de knop **"Snapshot maken"** voordat je verdergaat.
:::

---

## 📊 Rapport database-opschoning

Na een handeling geeft het systeem een gedetailleerd rapport dat per categorie laat zien hoeveel gegevens (in aantal en grootte) zijn opgeschoond.

### Aangepaste tabellen volgen
Vanuit dit scherm kun je het aantal rijen en de schijfgrootte van plugin-specifieke tabellen zoals `payment_log`, `transfer_routes` en `message_logs` realtime volgen.

---

## Verwijderen en tabellen opschonen

Wanneer de plugin volledig wordt verwijderd, verwijdert het verwijderprogramma de inhoud ervan en verwijdert het de eigen tabellen.

**Inhoud die wordt verwijderd.** Voertuigen, boekingen, extra diensten, contactberichten en de twee logtypen zijn WordPress-berichten, geen tabellen, en worden als berichten verwijderd: `mhmrentiva_vehicle`, `mhmrentiva_booking`, `mhmrentiva_addon`, `mhmrentiva_contact`, `mhmrentiva_app_log`, `mhmrentiva_email_log`. Records die nog de berichttypen van vóór 6.0.0, `vehicle` en `vehicle_booking`, hebben, worden mee verwijderd.

**Tabellen die worden verwijderd.**

- Wachtrij en rapporten: `mhmrentiva_queue`, `mhmrentiva_report_queue`, `mhmrentiva_notification_queue`
- Beoordelingen: `mhmrentiva_ratings`
- Betalingsrecords: `mhmrentiva_payment_log`
- Sessies: `mhmrentiva_sessions`
- Berichtlogs: `mhmrentiva_message_logs`
- Multisite-administratie: `mhmrentiva_tenants`, `mhmrentiva_usage_metrics`
- Herstelkopieën: `mhmrentiva_backup_records`
- Transferlocaties: `rentiva_transfer_locations` (+ verouderd `mhm_rentiva_transfer_locations`)
- Transferroutes: `rentiva_transfer_routes` (+ verouderd `mhm_rentiva_transfer_routes`)

Schrijfwijzen van deze namen van vóór 6.0.0 worden ook verwijderd, en alles wat verder nog onder het eigen tabelvoorvoegsel `mhmrentiva_` van de plugin is achtergebleven, wordt daarna opgeruimd.

:::info De zes tabellen van de add-on worden NIET verwijderd
De commissieadministratie, het commissiebeleid, de aanbiederrapporten, de achtergrondtaken, de audittrail van uitbetalingen en het sleutelregister horen bij de betaalde add-on, en het verwijderen van Lite laat ze ongemoeid. Ze bevatten financiële geschiedenis waaraan alleen wordt toegevoegd, en een site die Lite verwijdert, staat misschien op het punt die opnieuw te installeren. Elke plugin verwijdert zijn eigen gegevens; verwijder de add-on om die te verwijderen.
:::

:::caution
Het verwijderen kan niet ongedaan worden gemaakt. Gegevens van voertuigen, boekingen en transfers worden definitief verwijderd. De uitzondering is een boeking die binnen de door jou ingestelde bewaartermijn valt (zie [Huurdocumenten](../03-features-usage/rental-documents.md)): die blijft met de bijbehorende records bewaard, en het verwijderrapport vertelt je hoeveel er zijn bewaard.

**Klantaccounts blijven bestaan.** Klanten zijn WordPress-gebruikers, en het verwijderprogramma verwijdert geen gebruikers of hun profielgegevens — alleen de boekingen die naar hen verwezen.
:::

---

## Cachebeheer

De systeemcache beheer je via de accordeon **Cache** onder het tabblad **Onderhoud**. Deze sectie wordt weergegeven door `MaintenanceSettings::render_group_cache()` en biedt één centraal controlepunt (het probleem van dubbele weergave is opgelost in v4.22.1).

---

### Samenvatting van de sectie
- Voer **periodieke opschoning** uit om te voorkomen dat de database opzwelt.
- Het **snapshot**-systeem biedt een vangnet vóór elke handeling.
- Logs kunnen zo worden ingesteld dat ze na 30 dagen automatisch worden opgeschoond.

### Wijzigingslog
| Datum | Versie | Opmerking |
| :--- | :--- | :--- |
| 17.09.2026 | 6.1.5 | Labels van hulpmiddelen komen overeen met het scherm; opschoning van ongeldige meta, Currency Switcher-sleutels en de regel geen-back-up-geen-verwijdering gedocumenteerd. |
| 23.04.2026 | 4.27.2 | Engelse vertaling toegevoegd. |
| 27.03.2026 | 4.22.1 | 5 ontbrekende tabellen toegevoegd aan het verwijderprogramma. Cachesectie gedocumenteerd als het enige weergavepunt. |
| 19.03.2026 | 4.21.2 | Details over database-opschoning en back-ups toegevoegd. |
