---
id: pricing-calendar
title: "Prijskalender"
sidebar_label: "Prijskalender"
sidebar_position: 5.5
slug: /features-usage/pricing-calendar
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

De prijskalender bepaalt wat een voertuig op elke dag kost. Seizoenen, eenmalige datums en toeslagen per weekdag stel je hier in, op één pagina, en een voorbeeld toont het resultaat voordat je opslaat. Open de kalender via **MHM Rentiva > Prijskalender**.

De kalender maakt deel uit van MHM Rentiva vanaf versie 6.7.0. Twee van de opties, minimum aantal dagen per periode en periodeprijzen per voertuig, vereisen [MHM Rentiva Pro](#pro).

Het scherm met vier seizoenen en twee speciale periodes. Het voorbeeld laat zien welke regel de prijs van elke dag bepaalt (klik op de afbeelding om te vergroten):

[![Scherm van de prijskalender: voorbeeld van twaalf maanden, dag opzoeken, seizoenen, speciale periodes en vermenigvuldigers per weekdag](/img/docs/screens/pricing-calendar-en.webp)](/img/docs/screens/pricing-calendar-en.webp)

---

## Hoe de prijs van een dag wordt berekend

Elke dag van een huur krijgt een eigen prijs en de dagen worden bij elkaar opgeteld:

1. De dagprijs van het voertuig × de **Vermenigvuldiger basisprijs**.
2. × de vermenigvuldiger van de **speciale periode** waarin de dag valt; anders die van het **seizoen**; zonder een van beide 1,00.
3. × de vermenigvuldiger van de **weekdag**.

**Voorbeeld.** Een voertuig kost 1.000 per dag, Zomer is 1,30 en zaterdag is 1,20. Een zaterdag in juli kost 1.000 × 1,30 × 1,20 = **1.560**. Als die zaterdag ook in een speciale periode met 1,50 valt, vervangt de speciale periode het seizoen: 1.000 × 1,50 × 1,20 = 1.800.

Bij een huur die van het ene seizoen in het andere overgaat, wordt elke dag volgens zijn eigen regel betaald. De aanbetaling en het restbedrag worden op basis van dat totaal berekend.

---

## Seizoenen

Seizoenen herhalen zich elk jaar en beginnen en eindigen op elke dag die je kiest. Klik op **Seizoen toevoegen**, geef het een naam, een begin, een einde (de einddag telt mee) en een vermenigvuldiger, en klik daarna op **Wijzigingen toepassen**.

- Een seizoen mag over de jaarwisseling lopen, bijvoorbeeld van 1 december tot 28 februari.
- Seizoenen mogen elkaar niet overlappen.
- Op dagen zonder seizoen worden voertuigen tegen hun dagprijs verhuurd.

De lijst met seizoenen:

![Tabel met seizoenen: Lente, Zomer, Herfst en Winter met datums, vermenigvuldiger, effect en minimum aantal dagen](/img/docs/screens/pricing-calendar-seasons-en.webp)

Het formulier voor een seizoen. **Minimum aantal dagen** vereist Pro:

![Seizoensformulier voor Zomer: naam, begin, einde, vermenigvuldiger en minimum aantal dagen](/img/docs/screens/pricing-calendar-season-form-en.webp)

## Speciale periodes

Een speciale periode heeft eenmalige datums: een feestdag, een beurs, oud en nieuw. Op die dagen vervangt de periode het seizoen; de vermenigvuldiger van de weekdag komt er nog steeds bovenop. Speciale periodes mogen elkaar niet overlappen. Een afgelopen periode blijft in de lijst staan als **Verstreken** en heeft geen invloed meer op prijzen.

## Weekdagen en vermenigvuldiger basisprijs

- **Weekdagen:** één vermenigvuldiger voor elke dag van de week. 1,00 betekent geen wijziging. De oude weekendvermenigvuldiger staat nu op zaterdag en zondag.
- **Vermenigvuldiger basisprijs:** wordt als eerste toegepast, op elk voertuig. 1,00 laat de prijzen zoals ze zijn, 1,10 verhoogt ze allemaal met 10%.

## Seizoensprijzen in- of uitschakelen

**Prijzen voor seizoenen en speciale periodes toepassen** schakelt seizoenen en speciale periodes in of uit zonder ze te verwijderen. De basisvermenigvuldiger en de vermenigvuldigers per weekdag gelden altijd.

---

## Controleer voordat je opslaat

- Het **Voorbeeld** toont twaalf maanden en welke regel de prijs van elke dag bepaalt, inclusief wijzigingen die je nog niet hebt opgeslagen.
- **Een dag opzoeken** toont de berekening voor één datum en een voorbeeld van een dagprijs.
- Je klanten merken niets totdat je op **Wijzigingen opslaan** klikt. Als er nog een periodeformulier openstaat, pas het dan eerst toe of annuleer het.
- Als iemand anders de kalender heeft opgeslagen terwijl jij bezig was, wordt jouw opslag geweigerd, zodat jullie elkaars werk niet overschrijven. **Verwerpen en opnieuw laden** laadt hun versie.

Hier wordt zaterdag 17 juli 2027 opgezocht: 1.000 × Zomer 1,30 × zaterdag 1,20 = 1.560.

![Voorbeeld van twaalf maanden met een kleur per seizoen, en Een dag opzoeken: 17 juli 2027 kost 1.560](/img/docs/screens/pricing-calendar-preview-en.webp)

---

## Wat klanten zien

- Voertuigkaarten zonder datums tonen de basisprijs. Een zoekopdracht met datums, het boekingsformulier en de winkelwagen tonen de werkelijke prijs van die dagen.
- Een voertuig dat al in een winkelwagen ligt, volgt de huidige kalender. Als het totaal is gewijzigd, toont de betaalpagina het nieuwe totaal en vraagt de klant dit nog een keer te bevestigen.
- Pagina's kunnen tot vijf minuten na het opslaan nog een oude prijs tonen, vanwege de cache van de plugin. Een eigen paginacache kan die langer bewaren; leeg deze na een prijswijziging.
- **Bestaande boekingen behouden hun prijs.** Een boeking wordt alleen opnieuw geprijsd als je het voertuig, de datums of de diensten wijzigt.

Voorbeeld: een voertuig dat 1.950 per dag kost, gehuurd van donderdag 15 tot maandag 19 juli. Vier dagen tegen de zomerprijs (× 1,30) maken 10.140; zaterdag en zondag (× 1,20) voegen het **Verschil in dagen** van 1.014 toe:

![Overzicht van het boekingsformulier: huur voor 4 dagen, verschil in dagen, totaal en aanbetaling](/img/docs/screens/pricing-calendar-customer-price-en.webp)

---

## Pro: minimum aantal dagen en periodeprijzen per voertuig {#pro}

Deze twee vereisen MHM Rentiva Pro 6.9.0 met MHM Rentiva 6.7.0.

**Minimum aantal dagen van een periode.** De formulieren voor seizoenen en speciale periodes hebben een veld **Minimum aantal dagen**. Dit geldt zodra ook maar één berekende dag van de huur in de periode valt. Raakt een huur meer dan één periode, dan geldt het hoogste minimum. Laat het veld leeg om het algemene minimum uit de instellingen te gebruiken. Voorbeeld: met 3 dagen voor Zomer wordt een huur van twee dagen in juli geweigerd.

Wat de klant ziet bij een minimum van 3 dagen in Zomer en een huur van twee dagen:

![Boekingsformulier dat een huur van twee dagen in juli weigert: minimale huurperiode is 3 dagen](/img/docs/screens/pricing-calendar-min-days-en.webp)

**Periodeprijzen van één voertuig.** Bewerk een voertuig en zoek het vak **Periodeprijzen**. Kies voor elke periode:

| Keuze | Wat het doet |
| --- | --- |
| **Algemene regel gebruiken** | De vermenigvuldiger uit de prijskalender. |
| **Andere vermenigvuldiger** | Een vermenigvuldiger alleen voor dit voertuig, van 0,1 tot 100. |
| **Vaste dagprijs** | Deze prijs per dag. De vermenigvuldiger van de weekdag wordt niet toegepast. Het voertuig heeft een eigen dagprijs nodig. |

Voorbeeld: een voertuig kost 1.950 per dag en heeft een vaste zomerprijs van 2.800. Vijf dagen in juli kosten 14.000.

Het vak met een vaste prijs voor Zomer en een andere vermenigvuldiger voor Kerstmis. **Eén dag** toont het resultaat terwijl je typt:

![Vak Periodeprijzen van een voertuig: vaste dagprijs in Zomer en een eigen vermenigvuldiger met Kerstmis](/img/docs/screens/pricing-calendar-vehicle-periods-en.webp)

Als je een periode verwijdert, worden de bijbehorende regels bij de voertuigen ook verwijderd. Zolang seizoensprijzen zijn uitgeschakeld, geldt geen van beide opties.

---

## Na een update vanaf 6.6

Je oude seizoens- en weekendinstellingen worden automatisch naar de kalender overgezet en de prijzen blijven gelijk. Twee gevallen zijn goed om te weten:

- Als je server en je site verschillende tijdzones gebruiken, konden dagen helemaal aan het begin of einde van een maand eerder volgens de verkeerde maand worden geprijsd. De kalender gebruikt de boekingsdatum zelf, dus die dagen kunnen nu een andere, juiste prijs hebben. Een melding laat je weten wanneer dit voor jouw site geldt.
- Als een ontwikkelaar een basisvermenigvuldiger buiten 0,1 tot 100 had opgeslagen, wordt die naar de dichtstbijzijnde grens gebracht.

Als je teruggaat naar 6.6, daar de seizoensinstellingen wijzigt en daarna opnieuw updatet, blijft de kalender van je eerste update behouden.

---

## Als prijzen niet kunnen worden berekend {#if-prices-cannot-be-calculated}

| Melding | Wat te doen |
| --- | --- |
| "De prijskalender kan niet worden gelezen, dus prijzen kunnen niet worden berekend en boekingen zijn stopgezet." | Open de prijskalender, controleer de waarden, voer je seizoenen opnieuw in en sla op. Opslaan herstelt de kalender. |
| "De prijskalender is niet gevonden, dus de standaardprijzen gelden." | Open de prijskalender en sla deze één keer op. |
| "Prijzen kunnen op dit moment niet worden berekend. Probeer het opnieuw." (getoond aan klanten) | Meestal een kortstondig databaseprobleem. Als het aanhoudt, kijk dan in je beheeromgeving naar de twee meldingen hierboven. |

---

## Voor ontwikkelaars

- Filter `mhmrentiva_pricing_rule_for_date` ( $rule, $vehicle_id, $date, $context ): wijzig de regel van één dag voor één voertuig.
- Filter `mhmrentiva_min_rental_days` ( $min, $vehicle_id, $start_ts, $end_ts, $context ): wijzig het minimum aantal dagen.
- REST, alleen voor beheerders: `GET` en `PUT mhm-rentiva/v1/pricing-calendar`, en `POST mhm-rentiva/v1/pricing-calendar/preview`.

### Wijzigingslog
| Datum | Versie | Opmerking |
| :--- | :--- | :--- |
| 23.12.2026 | 6.7.0 / Pro 6.9.0 | Pagina aangemaakt. |
