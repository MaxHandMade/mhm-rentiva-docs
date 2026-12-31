---
title: "Boekingsformulier"
description: "Gebruikshandleiding en technische referentie voor de module Boekingsformulier."
sidebar_position: 8
---
![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Doel
Deze pagina beschrijft de module Boekingsformulier als standaardreferentie en behandelt zowel de technische als de operationele aspecten.
:::

# 🚗 Boekingsformulier

## Inhoud
- Gebruik
- Functies
- Notities voor ontwikkelaars

De module Boekingsformulier is ontworpen om **boekingsprocessen** op het MHM Rentiva-platform te beheren en aan bezoekers te presenteren.

## Gebruik

![Frontendweergave van deze shortcode](/img/docs/screens/sc-booking-form.webp)

Gebruik de onderstaande shortcode om deze module aan een pagina of bericht toe te voegen:

```shortcode
[rentiva_booking_form vehicle_id=""]
```

Je kunt de module ook visueel invoegen vanuit de Gutenberg-blokeditor door **"MHM Rentiva → Booking Form"** te selecteren.

### Parameters

De volgende parameters zijn beschikbaar in de shortcode:

| Parameter | Standaard | Beschrijving |
| :--- | :--- | :--- |
| `vehicle_id` | `(empty)` | Bepaalt het **functie**filtergedrag van de module. |
| `start_date` | `(empty)` | Bepaalt het **algemene** weergavegedrag van de module. |
| `end_date` | `(empty)` | Bepaalt het **workflow**gedrag van de module. |
| `show_vehicle_selector` | `1` | Bepaalt het **algemene** weergavegedrag van de module. |
| `default_days` | `(from settings)` | Bepaalt het **workflow**gedrag van de module. |
| `show_addons` | `1` | Zichtbaarheidsschakelaar. `1` (aan) of `0` (uit). |
| `class` | `(empty)` | Bepaalt het **algemene** lay-outgedrag van de module. |
| `redirect_url` | `(empty)` | Bepaalt het **workflow**gedrag van de module. |
| `enable_deposit` | `1` | Zichtbaarheidsschakelaar. `1` (aan) of `0` (uit). |
| `form_title` | `(empty)` | Bepaalt het **inhouds**gedrag van de module. |
| `show_vehicle_info` | `1` | Zichtbaarheidsschakelaar. `1` (aan) of `0` (uit). |
| `show_time_select` | `1` | Zichtbaarheidsschakelaar. `1` (aan) of `0` (uit). |

### Aanbetaling en resterende betaling

Als **Resterende betaling** is ingesteld op **Online, uiterlijk aan het einde van de gratis annuleringsperiode** (zie [Resterende betaling](../../02-core-configuration/payments.md#remaining-payment)), luidt de aanbetalingsoptie "Betaal nu de aanbetaling en het restbedrag online voordat de gratis annuleringsperiode afloopt". De aanbetalingsoptie wordt niet aangeboden als het ophalen dichterbij ligt dan het aantal uren gratis annulering plus 24 uur; de klant betaalt dan het volledige bedrag. Een boeking die op deze manier wordt gemaakt, wordt afzonderlijk betaald: ze kan geen winkelwagen delen met andere artikelen en er kunnen geen kortingsbonnen worden gebruikt.


## Functies

### 📱 Responsive ontwerp
- **Mobiel:** lay-out met één kolom.
- **Tablet (onder 782px):** geoptimaliseerde weergave.
- **Desktop:** volledige weergave met het ingestelde aantal kolommen of de ingestelde breedte.

### 🚀 Gericht op prestaties
- **Slimme caching:** databasequery's worden door het systeem geoptimaliseerd en gecachet.
- **Voorwaardelijk laden:** statische bestanden worden alleen geladen op pagina's waar de module wordt gebruikt.

## Goed om te weten

### Huurovereenkomst
Als je **Huurovereenkomst vereisen** inschakelt (zie [Boekingsinstellingen](../../02-core-configuration/booking-settings.md)), toont het formulier onder de aanvullende diensten een sectie **Huurovereenkomst**: een scrollbaar tekstvak en een selectievakje **Ik heb de huurovereenkomst gelezen en ga ermee akkoord.** Een klant die het vakje niet aanvinkt, ziet "Accepteer de huurovereenkomst om je boeking af te ronden." en de boeking wordt geweigerd, in de browser en opnieuw op de server. De datum en tijd van acceptatie en de versie van de tekst worden bij de boeking opgeslagen. Het bericht verschijnt één keer, onder het vak, en de toetsenbordfocus gaat ernaartoe.

Als je de tekst bewerkt terwijl een klant de pagina al open heeft (of een gecachete kopie ervan), wordt diens inzending geweigerd met "De huurovereenkomst is gewijzigd. Laad de pagina opnieuw en bekijk de overeenkomst voordat je boekt." en bekijkt de klant de nieuwe tekst. De overeenkomst wordt niet getoond bij transferboekingen.

### Inlever- en ophaaldatums
- Als het inleveren vóór (of op hetzelfde moment als) het ophalen ligt, meldt het formulier "De inleverdatum moet na de ophaaldatum liggen." en blijft **Boeking maken** vergrendeld totdat de datums zijn gecorrigeerd.
- Voor een ophaaltijd die al voorbij is, kan een klant geen prijs opvragen of boeken: "De ophaaltijd is al verstreken. Kies een latere datum of tijd." Een beheerder kan een boeking in het verleden nog steeds handmatig invoeren.

### Tijden en datums die het formulier accepteert
- Ophaal- en inlevertijden worden per half uur weergegeven, zodat een ophaaltijd van 10:30 die op de voertuigpagina is gekozen behouden blijft.
- Als het formulier wordt geopend met een ophaaldatum die niet geboekt kan worden (in het verleden, dezelfde dag terwijl dat is uitgeschakeld, of te ver vooruit), vermeldt het de reden en begint het met lege datums.
- De inleverdatum mag later liggen dan de limiet voor vooruitboeken, met maximaal het maximale aantal huurdagen. Een lange huurperiode die binnen de limiet begint, wordt niet ingekort.
- Bezoekers kunnen geen [voorbeeldvoertuig](../setup-wizard.md#sample-vehicles) kiezen.

### Dagen waarop het voertuig bezet is
Zodra een voertuig is gekozen, tonen de ophaal- en inleverkalenders wat de kalender op de voertuigpagina toont. Dagen die door een andere boeking bezet zijn en dagen die je handmatig hebt gesloten, zijn rood, doorgestreept en niet selecteerbaar.

- **Ophalen:** de dag waarop een andere huurperiode begint, kan niet worden geselecteerd. De dag waarop een huurperiode eindigt ("vrij na \<time>") wel.
- **Inleveren:** zodra het ophalen is gekozen, kan de periode de eerste bezette dag niet overschrijden. Vrije dagen daarna zijn grijs: ze zijn niet geboekt, maar alleen niet bereikbaar met deze ophaaldatum.
- De dag waarop een andere huurperiode begint, kan de laatste inleverdag zijn als de inlevertijd niet later is dan de tijd tot wanneer de kalender die dag als vrij toont: het begin van die huurperiode, of eerder als je een buffer tussen huurperiodes hebt ingesteld.
- Een dag met slechts een korte bezetting (een paar uur, bijvoorbeeld een boeking die door medewerkers is ingevoerd) blijft open voor inleveren vóór die bezetting en ophalen erna.

De conflictcontrole van de server is ongewijzigd.

### Als het voertuig bezet is
Als het gekozen voertuig voor die datums geboekt is, meldt het formulier "Het geselecteerde voertuig is niet beschikbaar, maar we kunnen vergelijkbare voertuigen voorstellen:" en toont het vrije voertuigen voor dezelfde datums, elk met een knop **Dit voertuig selecteren** die de datums behoudt.

:::info Paginacache na het bijwerken naar 6.4.0
Leeg je paginacache één keer na het bijwerken. Zie [Prestaties & cache](../../06-faq/performance-cache.md).
:::

## Notities voor ontwikkelaars

- **HTML-structuur:** alle containers beginnen met de class `.mhm-rentiva-booking-form-wrapper`.
- **Aanpassing:** CSS-variabelen (`--mhm-color-primary`, enz.) worden overgenomen uit het globale bestand `css-variables.css`.

## Samenvatting van de sectie
- De pagina Boekingsformulier is afgestemd op de standaardstructuur van de documentatie met consistente referentiekoppen.

## Wijzigingslogboek
| Datum | Versie | Opmerking |
|---|---|---|
| 27.12.2026 | 6.8.0 | Tijden per half uur; geweigerde ophaaldatum opent een leeg formulier met de reden; inleverdatum na de limiet voor vooruitboeken; voorbeeldvoertuigen. |
| 15.12.2026 | 6.6.2 | De ophaal- en inleverkalenders tonen dagen die door een andere boeking bezet zijn en handmatig gesloten dagen. |
| 02.12.2026 | 6.5.1 | Het bericht over de overeenkomst wordt één keer onder het vak getoond en krijgt de focus. |
| 18.11.2026 | 6.4.0 | Huurovereenkomst, datumcontroles en suggesties voor vergelijkbare voertuigen gedocumenteerd. |
| 01.12.2026 | 6.5.0 | Formulering en regels van de aanbetalingsoptie bij online resterende betaling. |
| 11.10.2026 | 6.2.0 | `min_days`, `max_days`, `show_payment_options` en `default_payment` verwijderd: 6.2.0 leest ze niet meer; de globale instellingen blijven van toepassing. |
| 23.04.2026 | 4.27.2 | Engelse vertaling toegevoegd. |
| 19.03.2026 | 4.21.0-docs | Pagina alfabetisch gerangschikt en tijdelijke afbeelding toegevoegd. |
