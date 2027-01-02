---
id: common-issues
title: "Veelvoorkomende problemen en oplossingen"
sidebar_label: "Veelvoorkomende problemen"
sidebar_position: 10
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Doel
Deze pagina behandelt de meest voorkomende technische en operationele problemen waar gebruikers en beheerders van MHM Rentiva tegenaan kunnen lopen, samen met snelle stappen om ze op te lossen.
:::

# 🛠️ Veelvoorkomende problemen en oplossingen

De onderwerpen hieronder zijn ingedeeld rond de scenario's die het vaakst in supportverzoeken voorkomen.

---

## 📅 1. Problemen met boekingen en de kalender

### Er is een boeking aangemaakt, maar die verschijnt niet in de kalender?
- **Reden:** De kalender toont boekingen met de status `pending`, `confirmed`, `in_progress` of `completed`. Een boeking die geannuleerd of terugbetaald is, een no-show is of in de prullenbak staat, wordt niet getoond.
- **Oplossing:** Controleer de status in de boekingslijst. Als de boeking de kalender moet bezetten, open je hem opnieuw of zet je hem terug.

### Krijg je de foutmelding "Selected dates are not available"?
- **Reden:** Er is op die data al een andere bevestigde boeking, of het voertuig staat in de modus "Onderhoud".
- **Oplossing:** Controleer de aangepaste beperkingen onder `Vehicle Settings > Availability` of bekijk conflicten in `Util::has_overlap()`.

### Zien bezoekers "Prijzen kunnen op dit moment niet worden berekend. Probeer het opnieuw."?
- **Reden:** De prijskalender kon niet worden gelezen. In plaats van een verkeerde prijs wordt er geen prijs getoond en wordt er niets geboekt.
- **Oplossing:** Meestal gaat het om een kort databaseprobleem dat vanzelf overgaat. Blijft het bestaan, open dan **MHM Rentiva > Prijskalender**, controleer de waarden en klik op **Wijzigingen opslaan**; door op te slaan wordt de kalender hersteld. Zie [Als prijzen niet kunnen worden berekend](../03-features-usage/pricing-calendar.md#if-prices-cannot-be-calculated).

### Wordt een boeking geweigerd vanwege het aantal dagen?
- **Reden:** De huurperiode is korter of langer dan de limieten onder **Instellingen > Voertuigbeheer**, of korter dan het minimumaantal dagen van een periode in de prijskalender (Pro).
- **Oplossing:** Wijzig de limieten, of voer de boeking zelf in en vink **Opslaan buiten de huurregels** aan. Zie [Limieten voor huurdagen](../03-features-usage/bookings.md#rental-day-limits).

---

## 💳 2. Betaling en WooCommerce-integratie

### De betaling is gelukt, maar de boekingsstatus is niet veranderd?
- **Reden:** Het WooCommerce-webhook- of IPN-signaal (Instant Payment Notification) bereikt MHM Rentiva niet.
- **Oplossing:**
    1. Controleer de foutlogs onder WooCommerce > Status > Logs.
    2. Gebruik `Order > Actions > Re-send Payment Notification` om het handmatig te activeren.
    3. Controleer de statuskoppelingen in de klasse `WooCommerceBridge`.

### Foutmelding "No payment methods available" op de betaalpagina?
- **Reden:** De valuta die voor het voertuig is ingesteld, komt niet overeen met de valuta die de betaalmethode accepteert.
- **Oplossing:** Controleer de instellingen van `CurrencyHelper` en de beperkingen van de WooCommerce-betaalmethoden.

### Ontbreekt de aanbetalingsoptie, wordt een coupon geweigerd of is een boeking geannuleerd vanwege een onbetaald restbedrag?
- **Reden:** **Resterende betaling** staat op **Online** onder **Instellingen > Boekingsbeheer**. De aanbetaling wordt alleen aangeboden als er tijd is om de rest te betalen, een online betaalde boeking wordt los betaald zonder coupons, en een onbetaald restbedrag annuleert de boeking op de deadline.
- **Oplossing:** Zie [Resterende betaling: veelgestelde vragen](./payment-troubleshooting.md#remaining-payment-faq).

---

## 👤 3. Problemen met aanbieders

### Geen toegang tot het aanbiedersdashboard (403-fout)?
- **Reden:** De gebruiker heeft de rol `rentiva_vendor` niet gekregen, of het account heeft de status "Geschorst".
- **Oplossing:** Activeer het account vanuit het gebruikersprofiel en controleer de rol.

### Het saldo van de aanbieder staat op 0?
- **Reden:** De boeking is nog niet naar de status `completed` gegaan, of de grootboekregel is nog niet `cleared`.
- **Oplossing:** Bekijk de sectie "Verdiencyclus" in de documentatie van `Payouts & Ledger`.

---

## ⚡ 4. Problemen met prestaties en interface

### Wijzigingen worden niet zichtbaar op de frontend?
- **Reden:** Agressieve paginacaching (WP Rocket, LiteSpeed enz.) of de browsercache.
- **Oplossing:**
    1. Voer een "cache leegmaken" uit vanuit de instellingen van MHM Rentiva.
    2. Probeer de parameter `cache="false"` in shortcodes te gebruiken.

### Zien bezoekers op een Polylang- of WPML-site namen in een andere taal?
- **Sinds 6.4.0:** de beschikbaarheidsmelding op de voertuigpagina en de namen van brandstof, transmissie en categorie in de zoekzijbalk verschijnen in de eigen taal van elke bezoeker. De gedeelde caches van MHM Rentiva bevatten geen tekst; categorienamen worden gelezen uit de termen van je vertaalplugin.
- **Oplossing als één taal nog steeds verkeerde namen toont:** vertaal de voertuigcategorieën in je vertaalplugin en leeg je paginacache.

### Hoe stel ik een site in meer dan één taal in? {#multilingual-site}
Sinds 6.10.0 leiden links, voertuigadressen, het taalmenu en hreflang naar de pagina in de taal van de bezoeker. Dit is getest met Polylang.
1. **Pagina's:** maak elke MHM Rentiva-pagina één keer per taal aan en koppel de pagina's in je taalplugin als vertalingen van elkaar.
2. **Voertuigen:** vertaal ze niet. Houd van elk voertuig één exemplaar; het wordt in elke taal getoond. Houdt je taalplugin voor elke taal een kopie bij, dan heeft elke kopie haar eigen agenda en kan hetzelfde voertuig twee keer worden verhuurd. MHM Rentiva waarschuwt je hiervoor.
3. **Winkelwagen, checkout en Mijn account:** deze pagina's horen bij WooCommerce, dus de WooCommerce-add-on van je taalplugin koppelt ze. Met alleen het gratis Polylang verschijnt de checkout in de hoofdtaal.
4. **Aanbiederspagina's (Pro):** het aanbiedersoverzicht en elke aanbiederspagina hebben in elke taal een adres. Het woord in het adres is in elke taal hetzelfde.

### Werken de kaart- of locatiediensten niet?
- **Reden:** Ongeldige Google Maps API-sleutel of beperkte HTTP-referer.
- **Oplossing:** Test de sleutel via MHM Rentiva > Instellingen > tabblad API.

---

## 📝 Checklist voor probleemoplossing
Als het probleem blijft bestaan, volg dan deze stappen:
1. Schakel de modus `WP_DEBUG` in.
2. Bekijk de records in `AdvancedLogger` (systeemlogs).
3. Schakel andere plugins tijdelijk uit om te testen op pluginconflicten.

## Wijzigingslog
| Datum | Versie | Opmerking |
|---|---|---|
| 02.01.2027 | 6.10.0 | Een meertalige site instellen. |
| 23.12.2026 | 6.7.0 | Prijzen die niet kunnen worden berekend en boekingen die worden geweigerd vanwege het aantal dagen. |
| 01.12.2026 | 6.5.0 | Vraag over resterende betaling toegevoegd. |
| 18.11.2026 | 6.4.0 | Opmerking over meertaligheid (Polylang/WPML) toegevoegd. |
| 23.04.2026 | 4.27.2 | Engelse vertaling toegevoegd. |
| 19.03.2026 | 4.21.2 | Gedetailleerde punten voor probleemoplossing bij boekingen, betalingen en aanbieders toegevoegd. |
