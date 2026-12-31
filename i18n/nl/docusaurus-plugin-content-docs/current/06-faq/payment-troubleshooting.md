---
id: payment-troubleshooting
title: "Problemen met betalingen en financiën oplossen"
sidebar_label: "Betalingsproblemen"
sidebar_position: 30
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Doel
Een technische gids voor het opsporen en oplossen van verschillen tussen betaalprocessen (WooCommerce, iyzico, Stripe enz.) en het financiële grootboek (Ledger).
:::

# 💳 Problemen met betalingen en financiën oplossen

Betalingsfouten ontstaan meestal door API-verbindingen, statuskoppelingen of databasevergrendelingen.

---

## 🛑 1. Veelvoorkomende foutcodes en oplossingen

### HTTP 400 / 401 (Bad Request / Unauthorized)
- **Reden:** API-sleutels (publieke/privésleutel) verkeerd ingevoerd, of de test-/livemodus komt niet overeen.
- **Oplossing:** Controleer de sleutels en de "Bedrijfsmodus" op het tabblad MHM Rentiva > Betalingsinstellingen.

### HTTP 403 (Toegang geweigerd)
- **Reden:** De IP-adressen van de betaalprovider worden mogelijk geblokkeerd door de firewall van de server (WAF/Cloudflare).
- **Oplossing:** Zet de IP-bereiken van de betaalprovider (bijv. iyzico, Stripe) op de whitelist.

### HTTP 500 (Serverfout)
- **Reden:** Een PHP-fout of databaseconflict tijdens het callbackproces.
- **Oplossing:** Bekijk het bestand `wp-content/debug.log` en debug fouten in de methode `WooCommerceBridge::handle_webhook()`.

---

## 🔄 2. Problemen met statuskoppeling

### Betaling "Afgerond" maar boeking nog "In afwachting"?
- **Controle:** Zorg dat de WooCommerce-bestelstatus `processing` of `completed` is.
- **Technisch detail:** MHM Rentiva luistert naar de statushooks van WooCommerce (`woocommerce_order_status_changed`). Als de automatische activering niet plaatsvindt, is er mogelijk een pluginconflict.
- **Oplossing:** Werk de bestelling handmatig bij en test of de status in MHM Rentiva wordt gesynchroniseerd.

---

## 📖 3. Inconsistenties in het grootboek (Ledger)

### Pogingen tot dubbele uitgave
- **Situatie:** Een uitbetalingsaanvraag lijkt goedgekeurd, maar het saldo is niet verlaagd.
- **Reden:** `AtomicPayoutService` is mogelijk vastgelopen op een transactievergrendeling.
- **Oplossing:** Controleer via SQL of er een record bestaat in de tabel `mhmrentiva_ledger` met de betreffende `UUID`.

### Commissietegoed niet aangemaakt?
- **Reden:** De commissie-engine (`CommissionEngine`) verwerkt alleen boekingen met de status `completed` (rit beëindigd).
- **Oplossing:** Controleer of de boeking echt is afgelopen en de status `completed` is.

---

## 🛠️ 4. API-verbindingstest (idempotentie)

In alle API-aanroepen wordt een `idempotency`-sleutel gebruikt:
- **Diagnose:** Voorkomt dat hetzelfde betaalverzoek meerdere keren wordt verzonden.
- **Oplossing:** Als je een callbackfout krijgt, zoek dan de waarde `transaction_id` van de betaalprovider op in `AdvancedLogger` en controleer of er een dubbele vermelding is.

## 🙋 5. Winkelwagen, betaalpagina en gasten: veelgestelde vragen

### Waarom ziet mijn winkelwagen of betaalpagina er "klassiek" uit terwijl ik het winkelwagen-/afrekenblok gebruik?
Zolang er een huur in de winkelwagen zit, toont MHM Rentiva de klassieke winkelwagen van WooCommerce en de klassieke betaalpagina, zodat de boekingsstappen, de aanbetaling en het restbedrag zichtbaar zijn. Een winkelwagen met alleen winkelproducten behoudt het winkelwagenblok. Wil je het winkelwagenblok behouden, schakel dan **Klassieke winkelwagenpagina** uit in MHM Rentiva > Instellingen > tabblad Betaling; zie [Betalingsinstellingen](../02-core-configuration/payments.md).

### Waarom is er geen "Rembours" voor een huur?
Deze optie wordt nooit aangeboden voor een boeking: een aanbetaling die aan de deur wordt betaald, is geen aanbetaling, en het restbedrag wordt hoe dan ook bij het ophalen betaald. Bestellingen met alleen winkelproducten behouden deze optie. Als rembours je enige ingeschakelde methode is, schakel dan kaart of bankoverschrijving in via WooCommerce > Instellingen > Betalingen. Als de optie toch wordt gekozen (bijvoorbeeld in het afrekenblok met de klassieke winkelwageninstelling uit), wordt ze wel getoond maar bij selectie geweigerd met "Rembours is niet beschikbaar voor een boeking. Kies een andere betaalmethode."

### Waarom staan er twee regels voor hetzelfde voertuig in de winkelwagen, of waarom is een regel veranderd?
Als hetzelfde voertuig opnieuw wordt gekozen voor overlappende data (bijvoorbeeld na de Terug-knop van de browser), vervangt dit de eerdere regel en krijgt de klant de melding "Je winkelwagen bevatte al ... Nu bevat hij je laatste keuze". Het bedrag wordt niet verdubbeld. Een ander voertuig of aansluitende data blijven aparte regels. Als een winkelwagen toch hetzelfde voertuig twee keer bevat voor overlappende data, meldt de betaalpagina "Je winkelwagen bevat ... meer dan eens voor overlappende data. Verwijder de extra regel om verder te gaan." en verwijdert de klant de extra regel.

### Een klant zegt dat het voertuig bij het betalen niet meer beschikbaar was.
Een andere klant heeft die data eerder geboekt. De klant ziet één melding dat het voertuig niet meer beschikbaar is voor die data, en op de winkelwagenpagina wordt de regel met die reden verwijderd. De klant kan andere data of een ander voertuig kiezen.

### Er staat een knop "Begrepen, niet meer tonen". Wat doet die?
Deze verbergt de melding over blokgebaseerde winkelwagen- of betaalpagina's alleen voor jou; andere beheerders zien de melding nog steeds. De melding verschijnt alleen op schermen van MHM Rentiva en op de pagina Plugins.

### De klant is een gast. Hoe ziet hij zijn reservering?
Op de betaalpagina ziet een gast het vak **Een account aanmaken?** van WooCommerce zolang er een huur in de winkelwagen zit. Als de gast een account aanmaakt, verschijnt de boeking in **Mijn account**. Zonder account is er voor hem geen pagina Mijn account; de bedankpagina en de e-mails bevatten de boekingsgegevens.

## 🙋 6. Resterende betaling online: veelgestelde vragen {#remaining-payment-faq}

Deze vragen gelden wanneer **Resterende betaling** is ingesteld op **Online, uiterlijk aan het einde van de gratis annuleringsperiode**. Zie [Resterende betaling](../02-core-configuration/payments.md#remaining-payment).

### Waarom is een boeking geannuleerd zonder terugbetaling?
De klant heeft het restbedrag niet vóór de deadline betaald (ophaalmoment min **Annuleringstermijn (uren)**). Wat al betaald is, wordt behouden en de klant heeft de annuleringsmail ontvangen. De boekingsgeschiedenis vermeldt de reden. Als je zo'n boeking zelf wilt annuleren nadat de tijd van de klant is verstreken, gebruik dan **Annuleren zonder terugbetaling** in het vak **Betalingsbeheer**.

### De deadline is verstreken en de boeking is niet geannuleerd.
MHM Rentiva annuleert niet automatisch wanneer een bankoverschrijving voor het restbedrag **In de wacht** staat in WooCommerce (bevestig deze of gebruik **Annuleren zonder terugbetaling**), wanneer de boeking is gewijzigd zonder dat de klant erom vroeg (de klant heeft na de e-mail minstens 24 uur), of wanneer de betalingen niet van elkaar te onderscheiden zijn (een bestelling gedeeld met andere artikelen, meer dan één valuta, of records die niet overeenkomen). Een melding in de boekingslijst en op het dashboard telt deze boekingen en linkt ernaar.

### De klant heeft betaald nadat de boeking was geannuleerd.
De betaling wordt niet verwerkt en de boeking wordt niet heropend. Een waarschuwing bij de boeking biedt **Deze betaling terugbetalen** of **Boeking heropenen** (als de data nog vrij zijn). De klant krijgt te horen dat de betaling wordt beoordeeld.

### De aanbetalingsoptie wordt niet aangeboden voor een boeking.
Bij online resterende betaling wordt een aanbetaling alleen aangeboden wanneer het ophalen verder weg ligt dan het aantal uren voor gratis annulering plus 24 uur. Ligt het dichterbij, dan betaalt de klant het volledige bedrag.

### Een klant kan geen ander artikel toevoegen of geen kortingsbon gebruiken bij een boeking.
Een boeking waarvan het restbedrag online wordt betaald, wordt afzonderlijk betaald, en kortingsbonnen kunnen er voorlopig niet bij worden gebruikt. De klant rondt eerst de boeking af en winkelt daarna verder.

### Betaling ontvangen markeren, Restbedrag verwerken of het uploaden van het bewijs ontbreekt.
Deze worden niet aangeboden bij een boeking waarvan het restbedrag online wordt betaald, omdat elke betaling via een WooCommerce-bestelling loopt. Gebruik **Betaallink verzenden** om de rest te innen.

### Een kaart is geweigerd. Is de boeking geannuleerd?
Nee. De boeking wacht op betaling en de klant kan opnieuw betalen via de link **Betalen** van WooCommerce. De boeking wordt alleen automatisch geannuleerd als er binnen de **Betalingstermijn (minuten)** geen betaling binnenkomt.

### Bezoekers kunnen geen huuraanvraag versturen (betalen bij ophalen).
Open MHM Rentiva > Instellingen > tabblad Betaling. De afrekenpagina moet bestaan en gepubliceerd zijn; het scherm waarschuwt je als dat niet zo is. Als de bezoeker "Wacht tot je openstaande aanvragen zijn beantwoord voordat je een nieuwe verstuurt." leest, beantwoord dan eerst de wachtende aanvragen. "Een eerdere aanvraag van je kon niet op tijd worden bevestigd. Neem contact met ons op om te boeken." betekent dat meerdere aanvragen van deze bezoeker in de afgelopen 7 dagen onbeantwoord zijn verlopen. Zie [Betalen bij ophalen](../02-core-configuration/payments.md#pay-at-pickup).

### WooCommerce Analytics toont meer omzet dan MHM Rentiva.
Bij betalen bij ophalen telt WooCommerce Analytics ook aanvragen mee die nog niet betaald zijn. Gebruik de rapporten van MHM Rentiva: die tellen een boeking zodra je de betaling ervan als ontvangen markeert.

## Checklist
1. Geldigheid van de API-sleutels (test versus live).
2. Blokkades door de firewall (WAF).
3. Juistheid van de webhook-/callback-URL.
4. Synchronisatie van de WooCommerce-status.
5. Er is een andere betaalmethode dan rembours ingeschakeld voor huur.

## Wijzigingslog
| Datum | Versie | Opmerking |
|---|---|---|
| 29.12.2026 | 6.9.0 | Vragen over betalen bij ophalen. |
| 01.12.2026 | 6.5.0 | Vragen over resterende betaling toegevoegd. |
| 01.12.2026 | 6.5.0 | Vragen over resterende betaling toegevoegd. |
| 18.11.2026 | 6.4.0 | Vragen over winkelwagen, betaalpagina en gasten toegevoegd. |
| 23.04.2026 | 4.27.2 | Engelse vertaling toegevoegd. |
| 19.03.2026 | 4.21.2 | Details over API-foutcodes, statuskoppeling en consistentie van het grootboek toegevoegd. |
