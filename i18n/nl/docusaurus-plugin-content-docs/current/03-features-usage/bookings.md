---
id: bookings
title: "Boekingsbeheer"
sidebar_label: "Boekingen"
sidebar_position: 6
slug: /features-usage/bookings
---

![Versie](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Documentatie](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Bijgewerkt](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

Boekingen vormen de operationele en financiële kern van het MHM Rentiva-systeem. Gebruik **MHM Rentiva > Boekingen** om al het boekingsverkeer te volgen, nieuwe records aan te maken en financiële stromen te beheren.

Voor de winkelwagen- en afrekenpagina's die de klant ziet (de labels "Nu betalen" en aanbetaling, gastaccounts, waarom een onbetaalde bestelling niet kan worden betaald), zie [Betalingen](../02-core-configuration/payments.md).

---

## 📊 Boekingslijst en filters

Bovenaan de pagina tonen vier kaarten de huidige stand van je vloot:
- **Totaal aantal boekingen:** Elke boeking die niet in de prullenbak staat, met hoeveel er deze maand zijn aangemaakt.
- **In afwachting:** Boekingen die nog wachten op goedkeuring of betaling, met hoeveel er deze week zijn aangemaakt.
- **Afgerond:** Huurperiodes die zijn afgelopen, met hoeveel deze maand.
- **Boekingswaarde deze maand:** De geboekte prijs (niet het geïnde geld) van bevestigde, lopende en afgeronde boekingen die deze maand zijn aangemaakt, en de verandering ten opzichte van vorige maand.

Onder de kaarten filtert een rij statuschips de lijst: **Alles**, **In afwachting**, **Bevestigd**, **Lopend**, **Afgerond** en **Geannuleerd** worden altijd getoond, elk met hun aantal. Andere statussen (bijvoorbeeld Terugbetaald) verschijnen alleen als ten minste één boeking die status heeft.

Naast de chips verfijnen de vervolgkeuzelijsten **Alle betalingen** en **Alle betaalmethoden**, plus de vakken **Boekings-ID** en **Kenteken**, de lijst verder.
- Het betalingsfilter biedt dezelfde statussen als de kolom **Betaling**: Onbetaald, In afwachting, Betaald, Gedeeltelijk betaald, Gedeeltelijk terugbetaald, Terugbetaald, Geannuleerd enzovoort. Alleen statussen die ten minste één boeking heeft, worden vermeld.
- **Betaald** toont geen aanbetalingsboekingen waarop nog een saldo openstaat; die staan onder **Gedeeltelijk betaald**.
- Het betalingsfilter werkt samen met de statuschip en werkt ook in de prullenbakweergave.

**Lijstkolommen:** Klant, Boekings-ID, Voertuig, Datums, Totaal, Aanbetalingsbedrag, Restbedrag, Betaling, Status en Boekingstype. Een kleine **M** naast het type markeert een handmatig ingevoerde boeking. De kolom **Betaling** noemt ook de werkelijke betaalmethode van de bestelling, zoals je gateway voor bankoverschrijving (sinds 6.6.0). In de kolom Betaling toont de badge Onbetaald of In afwachting (geel), Betaald (groen), Gedeeltelijk betaald (blauw) of Terugbetaald / Mislukt / Geannuleerd (rood). De kolommen **Boekings-ID**, **Boekingstype** en **Aanbetalingsbedrag** zijn standaard verborgen; toon ze via **Schermopties** bovenaan de pagina. Het **Restbedrag** van een geannuleerde of terugbetaalde boeking wordt doorgestreept weergegeven.

Bij een boeking **In afwachting** heeft de rij een link **Goedkeuren** die de boeking bevestigt zonder deze te openen.

Zolang er een bewaartermijn is ingesteld, slaan de bulkacties **Naar prullenbak verplaatsen**, **Permanent verwijderen** en **Prullenbak legen** bewaarde boekingen over, en de lijst vermeldt hoeveel er zijn bewaard en de vroegste datum waarop ze weg mogen (zie [Huurdocumenten](../03-features-usage/rental-documents.md)).

(Pro) Als je licentie export omvat, zien beheerders ook een knop **Exporteren** in de werkbalk van de lijst. Deze opent het exportscherm. Redacteuren, en sites zonder de exportfunctie, zien hem niet.

### Kalenderweergave

De schakelaar **Lijst** / **Kalender** boven de tabel toont dezelfde boekingen als een vlootkalender: één rij per voertuig, één kolom per dag van de geselecteerde maand. Gebruik de maandpijlen om tussen maanden te wisselen; de statuschips en filters gelden ook voor de kalender. Voertuigen worden gesorteerd op hun eerstvolgende ophaalmoment (boekingen in afwachting of bevestigd, inclusief transfers), de vroegste eerst, over alle pagina's; voertuigen zonder komende boekingen volgen daarna, op naam.

**Celkleuren (legenda):**
- <span style={{color: '#f0c33c'}}>●</span> **In afwachting**
- <span style={{color: '#2f80c4'}}>●</span> **Bevestigd**
- <span style={{color: '#37a24a'}}>●</span> **Lopend**
- <span style={{color: '#b8bbc0'}}>●</span> **Afgerond** (lichtgrijs)
- Rode diagonale strepen: **Geblokkeerde dag** (een dag die is gesloten in het bewerkscherm van het voertuig)
- Wit: **Beschikbaar**

Geannuleerde en terugbetaalde boekingen bezetten geen voertuig en worden dus niet ingekleurd. Als je in de kalender de chip **Geannuleerd** kiest, vraagt de pagina je om naar de lijstweergave over te schakelen.

Klik op een ingekleurde cel om een samenvatting te openen met de klant, het voertuig, het kenteken, de ophaal- en inlevertijden, de totaalprijs en een knop **Boeking bewerken**. Als er meerdere boekingen op dezelfde dag vallen, worden ze allemaal vermeld.

![Boekingen > Kalenderweergave, maandelijkse bezettingskalender](/img/docs/screens/bookings-calendar.webp)

![Boekingssamenvatting geopend vanaf een geboekte dag: klant, voertuig, ophalen en inleveren met tijden, totaal en aanmaakdatum](/img/docs/screens/bookings-calendar-popup.webp)

---

## ➕ Nieuwe boeking

Gebruik **Nieuwe boeking toevoegen** om aanvragen in te voeren die je telefonisch of persoonlijk hebt ontvangen. De paginakop luidt "← Boekingen · Nieuw record · toegevoegd door een beheerder". Het formulier heeft deze secties:

1.  **Voertuig & klant:** Selecteer het voertuig en daarna een bestaande klant, of kies **+ Nieuwe klant aanmaken** en vul voornaam, achternaam, e-mailadres en telefoonnummer in.
2.  **Datums & duur:** Ophaal- en inleverdatum en -tijd. Het inleveren moet na het ophalen liggen.
3.  **Extra diensten:** Vink de extra diensten aan waar de klant om heeft gevraagd en stel de aantallen in. Een dienst met een prijs per dag wordt getoond vermenigvuldigd met het aantal huurdagen.
4.  **Betaling & notities:** Kies het **Betalingstype** (**Volledige betaling** of **Aanbetaling**; Aanbetaling is vooraf geselecteerd), de **Betaalmethode** (**Offline** is vooraf geselecteerd, of **Online**), de **Status** (**In afwachting** of **Bevestigd**; Bevestigd is vooraf geselecteerd) en eventuele notities. Onder **Online** staat een opmerking dat de betaallink apart wordt verzonden.

Klik op **Prijs berekenen**. Het prijspaneel toont het voertuigtotaal, de extra diensten en het eindtotaal; bij een aanbetaling toont het ook de regels **Aanbetaling** en **Resterend**. Klik daarna op **Boeking aanmaken**. Er is geen veld voor het aantal gasten.

**Land en provincie van een nieuwe klant.** De kaart voor een nieuwe klant heeft optionele velden **Land** en provincie. De landenlijst komt uit WooCommerce (de landen waaraan je winkel verkoopt, met het eigen land van de winkel vooraf geselecteerd). Voor een land met een lijst van provincies kies je daaruit; voor een land zonder zo'n lijst typ je de regio; voor een land dat geen provincies gebruikt, of waarvan de afrekenpagina het provincieveld verbergt (bijvoorbeeld Cyprus, Bosnië en Herzegovina, Botswana), wordt het veld niet getoond. De waarden worden opgeslagen als het factuurland en de factuurprovincie van de klant in WooCommerce.

**Klantaccount.** Wanneer hier een nieuwe klant wordt aangemaakt, ontvangt de klant een e-mail om een eigen wachtwoord in te stellen, en de succesmelding vermeldt dat.

### Boekingen die buiten de site worden betaald

Een boeking die je handmatig invoert met de betaalmethode **Offline** (contant of per kaart bij het ophalen, een bankoverschrijving die je zelf controleert) heeft geen betalingstermijn. Ze wordt niet automatisch geannuleerd wanneer de betalingsperiode verstrijkt of de ophaaldag voorbij is, en de klant krijgt geen e-mail "betalingsperiode verlopen". Een handmatig ingevoerde boeking met de methode **Online**, en elke boeking die via de website is gemaakt, behoudt haar betalingstermijn (**Betalingstermijn (minuten)** onder **Instellingen › Boeking**, gebruikt met **Automatisch annuleren inschakelen**).

:::info Gewijzigd in 6.4.0
Handmatig ingevoerde offline boekingen werden vroeger geannuleerd door de automatische opschoning. Bij de upgrade houden oudere boekingen die op die manier waren geannuleerd hun voertuig weer vast. Als een andere klant die datums intussen heeft genomen, blijft de boeking zoals ze is en verschijnt er in **Logs** een waarschuwing met een link naar die boeking.
:::

### Limieten voor huurdagen en het prijspaneel {#rental-day-limits}

Sinds 6.7.0 gelden de minimale en maximale huurdagen (**Instellingen › Voertuigbeheer**, en met MHM Rentiva Pro het **Minimum aantal dagen** van een periode in de [prijskalender](./pricing-calendar.md)) ook voor boekingen die door medewerkers worden ingevoerd:

- **Prijs berekenen** toont een waarschuwing als de datums buiten de limieten vallen, en **Boeking aanmaken** wordt geweigerd.
- Als je het met de klant hebt afgesproken, vink dan **Opslaan buiten de huurregels** onder de datums aan en sla opnieuw op. De boekingsgeschiedenis vermeldt wie de boeking heeft opgeslagen en aan welke regel niet is voldaan.
- Bij een bestaande boeking wordt dezelfde controle uitgevoerd wanneer je het voertuig, de datums of de tijden wijzigt. Een update die alleen een notitie of de status wijzigt, wordt niet beïnvloed.

Het prijspaneel toont een regel **Verschil in dagen** wanneer een seizoen, een speciale periode of een weekdagvermenigvuldiger de dagprijs wijzigt. Deze vervangt de vroegere weekendregel.

---

## 📝 Boeking bewerken (schermindeling)

Open een boeking vanuit de lijst om deze te bewerken. De kop luidt "← Boekingen · Gegevens van klant, voertuig en betaling". De standaardindeling is:

**Rechterkolom**
- **Boekingsstatus:** een korte samenvatting (voertuig, dagen, totaal), de knop **Boeking annuleren** met de opmerking "Annuleren start de terugbetaling van het betaalde bedrag en stuurt de klant een melding.", en de gebruikelijke knoppen **Update** en **Naar prullenbak verplaatsen**. Bij een bestelling die ook andere boekingen of producten bevat, wordt alleen het deel van deze boeking terugbetaald (zie [hieronder](#shared-orders)).
- **Klantaccount:** de naam en het e-mailadres van de klant, een link **Klantprofiel bekijken** en een regel **Land / provincie** (het factuurland en de factuurprovincie van de klant in WooCommerce). Als er geen account is gekoppeld en de boeking een e-mailadres heeft, maakt **Klantaccount aanmaken** er een aan en ontvangt de klant een e-mail om een wachtwoord in te stellen. Het vak toont ook de regel **Huurovereenkomst**: **Geaccepteerd** met de datum en versie van de tekst, of "Geen acceptatie (boeking door beheerder)" voor een boeking die je handmatig hebt ingevoerd.
- **Betaalbewijs:** alleen getoond als de klant een betaalbewijs van een bankoverschrijving heeft geüpload. Zie [Betaalbewijs van de klant](#customer-receipt).
- **Terugbetaling:** de terugbetalingsstatus en terugbetalingsacties. Zie [Annulering en terugbetaling](#cancellation-and-refund).
- **E-mail naar klant verzenden:** zie [E-mail naar klant verzenden](#send-email-to-customer).

**Linkerkolom**
- **Boekingsgegevens bewerken:** boekingsreferentie en -type, voertuig, ophaal- en inleverdatum en -tijd, status, extra diensten met aantallen, en speciale notities. Er is geen veld voor het aantal gasten (een al opgeslagen waarde blijft behouden).
- **Betalingsbeheer:** bedragen, betalingsstatus, termijnen, betalingsgeschiedenis, boekingsgeschiedenis en het invoeren van notities (hieronder).
- **Documenten** en **Overdracht en inleveren** (sinds 6.6.0): de huurovereenkomst van de boeking, registraties van vooruitbetalingsmeldingen, registraties van overdracht en inleveren, en de bewaarvergrendeling. Zie [Huurdocumenten](../03-features-usage/rental-documents.md). Ze zijn niet beschikbaar bij een boeking die nog niet is opgeslagen.

De vakken kunnen worden versleept en de indeling wordt per gebruiker onthouden; de bovenstaande volgorde geldt totdat je ze anders rangschikt.

**Badges voor betalingsstatus** in het vak Betalingsbeheer: Betaald is groen; Gedeeltelijk betaald, In afwachting en Wacht op verificatie zijn geel; Onbetaald, Mislukt en Geannuleerd zijn rood; Terugbetaald en Gedeeltelijk terugbetaald zijn blauw.

### Het voertuig staat in de prullenbak

Als het voertuig van de boeking naar de prullenbak is verplaatst of niet meer gepubliceerd is, toont de voertuiglijst het nog steeds als geselecteerd met "— In prullenbak" naast de naam, en een opmerking eronder zegt dat klanten de pagina ervan niet meer kunnen openen en dat je het kunt herstellen via de lijst Voertuigen of een ander voertuig kunt kiezen. Als je een ander voertuig kiest, verdwijnt de opmerking.

### Het voertuig wijzigen

Je kunt een boeking met **Update** naar een ander voertuig verplaatsen. Wat er gebeurt, hangt af van het geld:

- **Nog niets betaald:** de boeking wordt behandeld alsof ze op het nieuwe voertuig is gemaakt en krijgt de voorwaarden voor de restbetaling van dat voertuig. Bij een voertuig waarvan het restbedrag online wordt betaald, wordt het een boeking met volledige betaling die via een betaallink wordt betaald.
- **Een betaling geïnd of in behandeling** (bijvoorbeeld een bankoverschrijving in de wacht, een afrekening die nog niet is afgerond of een kaartbetaling die opnieuw kan worden geprobeerd): de boeking behoudt de voorwaarden waaronder ze is betaald en het restbedrag gaat niet verloren. Je kunt haar verplaatsen naar een ander voertuig van dezelfde soort: je eigen voertuigen onderling, of voertuigen van aanbieders onderling. Met MHM Rentiva Pro 6.7.2 gaat de boeking van een aanbieder alleen naar voertuigen van dezelfde aanbieder; een verplaatsing naar een voertuig van een andere aanbieder wordt geweigerd met "Een betaalde boeking kan niet naar een voertuig van een andere aanbieder worden verplaatst. Annuleer haar en maak een nieuwe boeking aan." (of, terwijl een betaling in behandeling is, een melding om op de betaling te wachten of de bestelling ervan te annuleren).
- **Tussen je eigen voertuigen en voertuigen van aanbieders** wordt een boeking met geïnd of onderweg zijnd geld niet verplaatst. Het voertuig blijft zoals het was, de rest van het formulier wordt opgeslagen en een melding zegt dat je op de betaling moet wachten of de bestelling moet annuleren, of, bij een betaalde boeking, dat je haar moet annuleren en een nieuwe moet aanmaken.

### Datums en gesloten dagen

De inleverdatum en -tijd moeten na het ophalen liggen. Als dat niet zo is, stopt de browser het opslaan, en als een ongeldig bereik toch de server bereikt, wordt het niet opgeslagen en blijven de datums ongewijzigd. Als het voertuig gesloten dagen in de periode heeft, wordt de boeking opgeslagen en noemt een melding die dagen.

### Betaalbewijs van de klant {#customer-receipt}

Wanneer de klant een betaalbewijs van een bankoverschrijving heeft geüpload, toont het vak **Betaalbewijs** het bestand (**Bekijken / downloaden**), de status ervan (Ingediend, Goedgekeurd of Afgewezen), een **Beheerdersnotitie** en de knoppen **Betaalbewijs goedkeuren** en **Betaalbewijs afwijzen**.

---

## 🔄 Wanneer de prijs opnieuw wordt berekend

**Update** berekent de prijs alleen opnieuw als er iets is gewijzigd dat erop van invloed is: het voertuig, de ophaal- of inleverdatum of -tijd, of de extra diensten en hun aantallen. Als je bij een betaalde boeking alleen de status of een notitie wijzigt, blijven het totaal en de regels voor extra diensten zoals ze zijn.

Als de prijs wel verandert:
- **Het al geïnde bedrag blijft behouden.** Als je een betaalde boeking verlengt of duurder maakt, wordt het een aanbetalingsboeking: wat is betaald, is de aanbetaling, het verschil is het **Restbedrag**, en dat int je met **Restbedrag verwerken** of door een betaallink te verzenden.
- **Een nieuw totaal lager dan wat is geïnd, wordt niet opgeslagen.** Het voertuig, de datums en de extra diensten blijven zoals opgeslagen (notities en andere velden worden wel opgeslagen) en een bericht vraagt je de boeking te annuleren, de betaling terug te betalen en een nieuwe boeking aan te maken.
- **Het totaal kan niet worden gewijzigd** zolang er een restbetalingslink voor de boeking bestaat, wanneer een terugbetaalde boeking een hoger totaal zou krijgen, wanneer de boeking in meer dan één valuta of in een andere valuta dan die van de winkel is betaald, of wanneer ze is betaald in een bestelling die ook andere boekingen of producten bevat. Het bericht zegt welk geval van toepassing is; om de prijs in deze gevallen te wijzigen, annuleer je de boeking en maak je een nieuwe aan.

Voor een aanbetalingsboeking die helemaal niet is betaald (geen betaling geïnd, geen WooCommerce-bestelling) volgt een procentuele aanbetaling het nieuwe totaal tegen het percentage waarmee de boeking is gemaakt: een aanbetaling van 10% blijft 10% van het nieuwe totaal en het restbedrag wordt dienovereenkomstig vastgelegd. Het huidige aanbetalingspercentage in de instellingen wordt niet toegepast op een bestaande boeking.

**Winkels die prijzen exclusief btw invoeren.** Wanneer zo'n boeking opnieuw wordt geprijsd nadat de aanbetaling is betaald, houdt het restbedrag rekening met de btw van de aanbetaling, en accepteert het bewerkscherm elk geldig nieuw totaal. Wanneer MHM Rentiva berekent hoeveel geld het na een terugbetaling heeft behouden, telt het de terugbetaling zonder btw. Een aanbetaling met een vast bedrag, een boeking die aan een bestelling is gekoppeld of een boeking met een betaling behoudt haar aanbetaling zoals die is; alleen het restbedrag volgt het nieuwe totaal.

---

## 💰 Aanbetaling en restbetaling

Het vak **Betalingsbeheer** toont het **Betalingstype** (Aanbetaling of Volledige betaling), de **Betaalmethode** (Online of Offline), het **Totaalbedrag**, het **Aanbetalingsbedrag**, het **Restbedrag**, de **Huurdagen** en het **Type aanbetaling**, gevolgd door de betalingsstatus, het **Annuleringsbeleid** (de termijn en of de boeking nog kan worden geannuleerd) en de **Betalingstermijn**.

Een aanbetalingsboeking waarvan de aanbetaling is betaald maar waarop nog een saldo openstaat, toont **Gedeeltelijk betaald** in het vak en in de lijst. Een boeking die is gemaakt voordat het aanbetalingssysteem bestond, toont een opmerking dat er geen aanbetalingsinformatie beschikbaar is.

**Knoppen:**
- **Betaling als ontvangen markeren:** voor een boeking die In afwachting of Bevestigd is en nog niet is betaald (bijvoorbeeld een bankoverschrijving die je hebt gecontroleerd). Hiermee wordt de betaling als ontvangen gemarkeerd en de boeking bevestigd.
- **Restbedrag verwerken:** voor een aanbetalingsboeking waarvan de aanbetaling is betaald en waarop nog een saldo openstaat. Hiermee wordt het saldo als geïnd geregistreerd; de boeking wordt Bevestigd, of Afgerond als de huurperiode al is afgelopen.
- **Betaallink verzenden:** stuurt de klant per e-mail een betaallink voor het restbedrag. Deze optie wordt niet aangeboden als de aanbetaling buiten WooCommerce is betaald; gebruik daar **Restbedrag verwerken**.
- **Annuleren zonder terugbetaling:** alleen bij een boeking waarvan het restbedrag online wordt betaald (zie [Restbetaling](../02-core-configuration/payments.md#remaining-payment)), zodra de betaaltermijn van de klant is verstreken. Je moet een reden voor de boekingsgeschiedenis invoeren; een verzoek zonder reden wordt geweigerd ("Voer eerst de reden voor de boekingsgeschiedenis in."). Wat de klant heeft betaald, wordt behouden en de klant ontvangt de annuleringsmail.

Bij een boeking waarvan het restbedrag online wordt betaald, worden **Betaling als ontvangen markeren** en **Restbedrag verwerken** niet getoond en kan de klant geen betaalbewijs uploaden: elke betaling verloopt via een WooCommerce-bestelling. Als er na de overdracht van het voertuig nog geld verschuldigd is, toont het vak een regel **Openstaande schuld**; stuur de klant een betaallink.

**Geannuleerde en afgesloten boekingen** (sinds 6.6.1)

- **Restbedrag verwerken** en **Betaling als ontvangen markeren** zijn verborgen bij een geannuleerde, terugbetaalde, no-show- of naar de prullenbak verplaatste boeking, en een verzoek dat toch wordt verzonden, wordt geweigerd. Heropen eerst de boeking.
- Wanneer **Restbedrag verwerken** het restant registreert, behoudt een overgedragen (lopende) of afgeronde boeking haar status; een boeking in afwachting of een bevestigde boeking wordt Bevestigd, of Afgerond als de huurperiode al is afgelopen. Een boeking in afwachting wordt alleen bevestigd zolang het voertuig nog vrij is voor de datums ervan.
- **Betaling als ontvangen markeren** wordt ook getoond terwijl een boeking op betaling wacht en terwijl een betaalbewijs op verificatie wacht. De knop wordt verborgen zodra de boeking is overgedragen of afgesloten.

### Huuraanvragen: betalen bij ophalen {#rental-requests}

Met [Betalen bij ophalen](../02-core-configuration/payments.md#pay-at-pickup) komt een boeking vanaf de site binnen als aanvraag en wordt er online niets betaald.

| In de lijst | Betekenis |
| :--- | :--- |
| **In afwachting**, met "tot …" eronder | De aanvraag wacht op je antwoord. De rij heeft **Goedkeuren** en **Afwijzen**. |
| **Te betalen bij ophalen** | Er is nog niets betaald. Het volledige bedrag staat onder **Restbedrag**. |
| **Betaling niet gemarkeerd** | Het ophaalmoment is verstreken en niemand heeft de betaling gemarkeerd. |
| **Betaald** | Je hebt de betaling als ontvangen gemarkeerd. |

Het vak **Betalingsbeheer** toont alleen wat de boeking als volgende nodig heeft: **Aanvraag goedkeuren** en **Aanvraag afwijzen**, daarna **Betaling als ontvangen markeren**, daarna **Betaalmarkering intrekken**.

- **Boekingen die je handmatig invoert** voor je eigen voertuigen volgen dezelfde regels zolang dit betalingstype is gekozen: het volledige bedrag is te betalen bij ophalen, en er wordt geen aanbetaling of betaallink aangeboden. Ze hebben geen tijdslimiet; een boeking In afwachting houdt het voertuig vast totdat je haar wijzigt.
- **Een betaalde aanvraag die niet kon worden goedgekeurd.** Als je de bestelling in WooCommerce als betaald markeert terwijl de datums al bezet zijn, blijft de boeking In afwachting en zegt het vak waarom. Wijzig de datums of het voertuig voor dezelfde prijs en keur de boeking goed, of wijs haar af en geef het geld handmatig terug.
- **Eén voertuig van meerdere:** het afwijzen of annuleren van één boeking van een aanvraag heeft geen invloed op de andere.

### De klant betaalt het restbedrag

Voor een aanbetalingsboeking kan de klant in **Mijn account**, bij de details van de boeking, op **Restbedrag betalen** klikken. Er wordt een kleine WooCommerce-bestelling aangemaakt voor het openstaande bedrag en de klant betaalt die met een van de betaalmethoden die op je site actief zijn. Als de aanbetaling buiten de website is betaald, zegt de pagina in plaats daarvan dat je contact met de klant opneemt om het saldo te innen. Als het restbedrag bij het ophalen wordt betaald en de aanbetaling nog niet is ontvangen (geen betaling geregistreerd en geen betaalde WooCommerce-bestelling), wordt de knop niet getoond en leest de klant "Je aanbetaling is nog niet ontvangen. We nemen contact met je op over de betaling."; je kunt nog steeds een betaallink verzenden vanuit het aanbetalingsvak.

- Alleen de huidige betaallink van de boeking accepteert een betaling. Een oudere link zegt dat het bedrag niet meer actueel is en dat de klant om een nieuwe moet vragen. Een geweigerde kaart kan via dezelfde link opnieuw worden geprobeerd.
- Als de bestelling voor de restbetaling mislukt of wordt geannuleerd, wordt de boeking niet geannuleerd. Als een betaalde restbestelling later wordt geannuleerd, blijft het geld op die bestelling staan; terugbetalen of herstellen is aan jou.
- Een betaling via de huidige link sluit het saldo alleen af als die het volledige verschuldigde bedrag dekt. Een bestelling die eerder is betaald en daarna terug naar betaald gaat (bijvoorbeeld vanuit In de wacht of Geannuleerd), wist nooit een later toegevoegde schuld; een waarschuwing zegt dat de betaling ervan vóór de statuswijziging is ontvangen. Een link die met 6.3 of eerder is aangemaakt, volgt dezelfde regel; in een winkel met btw kan zo'n oude link deze waarschuwing geven.
- Als er een betaling binnenkomt voor een bedrag dat niet meer actueel is, wordt het restbedrag niet op nul gezet. Er blijft een waarschuwing staan in het bewerkscherm van de boeking met het bestelnummer, het geïnde bedrag en het restbedrag, totdat je op **Ik heb het gecontroleerd** klikt; corrigeer het saldo handmatig.

:::info Gewijzigd in 6.4.0
Een restbetalingslink die vóór de upgrade is aangemaakt, kan bij het afrekenen worden geweigerd vanwege verschillen in btw of valuta. De klant vraagt dan om een nieuwe link.
:::

**Geld via een vervangen betaallink** (sinds 6.6.1)

- Wanneer een boeking waarvan het restant bij het ophalen wordt betaald opnieuw wordt geprijsd, wordt er een nieuwe betaallink aangemaakt en wordt de oude niet geannuleerd. Een betaling via de oude link wordt nog steeds geweigerd, maar als een betaling al was gestart en later wordt voltooid, telt dat geld mee voor het betaalde en terug te betalen bedrag van de boeking.
- Medewerkers zien een waarschuwing die de bestelling noemt ("er is een betaling binnengekomen via bestelling #N, die geen betaallink meer heeft; controleer deze"). Een betaalde bestelling als deze vervangt een betaling die je handmatig hebt geregistreerd, dus controleer haar wanneer je de waarschuwing ziet.
- Zolang die bestelling betaald blijft, wordt geld dat je handmatig op de boeking hebt geregistreerd niet meer meegeteld, en vervangt een terugbetaling op de bestelling een handmatig geregistreerde terugbetaling. De waarschuwing vermeldt dit.
- Als je beide bestellingen in WooCommerce terugbetaalt, wordt het totaal vastgelegd in het terugbetalingsrecord van de boeking.
- Een onbetaalde, verlaten oude link blokkeert het wijzigen van het voertuig of de aanbieder niet meer. Een oude bestelling die op een bankoverschrijving wacht, doet dat nog wel: annuleer die bestelling als de overschrijving niet komt.
- In **Mijn account** toont de tijdlijn van de boeking restbetalingsbestellingen als **Saldo betaald**, ook als de eerste bestelling degene was die is betaald.

---

## 🧾 Boekingsgeschiedenis

Het vak **Betalingsbeheer** eindigt met de **Boekingsgeschiedenis**.

- **Notitie toevoegen:** schrijf een notitie, kies het **Type** (**Notitie** of **Contact met klant**) en klik op **Notitie toevoegen**. Een lege notitie wordt geweigerd zonder **Update** te blokkeren, en het resultaat wordt in het vak getoond. MHM Rentiva schrijft de status-, betalings- en systeemregels zelf.
- **Geschiedenis:** nieuwste eerst, elke regel met het type (Notitie, Statuswijziging, Betalingsupdate, Contact met klant, Systeem), de datum en de naam bij "Door". Regels die door de automatische taken zijn geschreven, tonen **Systeem**. Alleen de laatste vijf zijn uitgeklapt; de rest zit achter "+ N meer items".
- Elke betalingswijziging is één regel, bijvoorbeeld "Betaling: In afwachting → Gedeeltelijk betaald". Goedkeuring van de aanbetaling, restbetaling, een WooCommerce-bestelling, een terugbetaling, een automatische annulering, een herprijzing bij **Update** en een wijziging van het betalingstype schrijven allemaal zo'n regel.
- Andere regels: het afsluiten van de persoonlijke overhandiging van een terugbetaling, de reden wanneer er geen terugbetaling verschuldigd is, een e-mail die naar de klant is verzonden, en het aanmaken of mailen van de restbetalingslink.
- De notities worden opgenomen in de export van persoonsgegevens van de klant. De tijdlijn in Mijn account van de klant toont geen betalingsregels.

---

## ❌ Annulering en terugbetaling {#cancellation-and-refund}

**Boeking annuleren** in het vak **Boekingsstatus** annuleert een boeking die In afwachting of Bevestigd is. Hiermee start de terugbetaling van wat is betaald (behalve bij een [gedeelde bestelling](#shared-orders)) en wordt een melding naar de klant en de beheerder gestuurd. Een huurperiode die al is begonnen, kan hier niet worden geannuleerd.

Als je **Geannuleerd** kiest in de lijst **Status** en op **Update** drukt, gebeurt precies hetzelfde. Andere wijzigingen die je tegelijk in het formulier hebt gemaakt, worden niet opgeslagen en het scherm meldt dat ("bewerk eerst de boeking en annuleer daarna"). Een gebruiker zonder rechten voor geldzaken ziet **Geannuleerd** niet in de statuslijst.

**Annuleringstermijn.** De termijn telt terug vanaf het ophalen (**Instellingen › Boeking › Annuleringstermijn (uren)**). Een klant kan daarna niet meer annuleren. Een annulering door de beheerder negeert de termijn en betaalt het volledige terug te betalen saldo terug, behalve bij een [gedeelde bestelling](#shared-orders). In het vak Betalingsbeheer verschijnen de zinnen "Deze boeking kan worden geannuleerd." en "Annuleringstermijn verlopen." alleen bij open boekingen; geannuleerde, afgeronde en terugbetaalde boekingen tonen alleen de regels met de termijn.

**Vak Terugbetaling.** De eerste regel is **Terugbetalingsstatus:** (bijvoorbeeld Terugbetaling bezig, Wacht op persoonlijke overhandiging, Persoonlijke overhandiging bevestigd, Terugbetaald via de betalingsgateway, Er was geen terugbetaling verschuldigd).
- **Terugbetaling verwerken** verschijnt bij een geannuleerde boeking met een terug te betalen saldo; hiermee wordt de terugbetaling voltooid of opnieuw geprobeerd. Als een deel van het geld al is teruggegaan, wordt de rest aangeboden.
- Een betaalde WooCommerce-boeking die niet is geannuleerd, toont "Deze kan worden terugbetaald via het WooCommerce-bestelscherm."
- Voor offline geld toont het vak **Kanaal**, **Betaald**, **Al terugbetaald** en **Nog terug te betalen**.

**Persoonlijke overhandiging (contant, bankoverschrijving).** Wanneer de terugbetaling handmatig wordt teruggegeven, luidt de status **Wacht op persoonlijke overhandiging**. Zodra je het geld hebt overhandigd, typ je een optionele **Betalingsreferentie (optioneel)** en klik je op **Persoonlijke overhandiging bevestigen**. De boekingsgeschiedenis legt dit vast en, als er een referentie is ingevoerd, ontvangt de klant een e-mail dat de terugbetaling met die referentie is overgemaakt. Voor een handmatig teruggegeven terugbetaling ontvangt de klant de e-mail van MHM Rentiva "terugbetaling wordt handmatig aan je overgemaakt" en niet de e-mail "bestelling terugbetaald" van WooCommerce; als de e-mail van MHM Rentiva is uitgeschakeld of er geen adres is, blijft die van WooCommerce behouden. Bij een terugbetaling via de betalingsgateway blijft de e-mail van WooCommerce behouden.

**Controle nodig.** Wanneer een automatische annulering een betaalde bestelling vindt en er geen geld is verplaatst, luidt de status **Controle nodig**. **Annuleren en terugbetaling starten** annuleert de boeking en start de terugbetaling. **Geen terugbetaling verschuldigd** sluit de controle af; je moet de reden invullen bij **Waarom is er geen terugbetaling verschuldigd?**, en die wordt in de geschiedenis vastgelegd. Als de boeking al is geannuleerd, betaal dan eerst de betaalde bestelling terug via het WooCommerce-bestelscherm. Bij een [gedeelde bestelling](#shared-orders) betaal je alleen de regel van deze boeking terug.

Sinds 6.6.0 komt een boeking ook in **Controle nodig** terecht wanneer je de betaalde bestelling ervan in WooCommerce annuleert (zie [Geannuleerde betaalde bestellingen en controle van terugbetalingen](../02-core-configuration/payments.md#-cancelled-paid-orders-and-refund-review)). Zolang er boekingen wachten, toont de boekingslijst een blijvende melding met het aantal wachtende boekingen, bijvoorbeeld "1 boeking wacht op een controle van de terugbetaling: er staat betaald geld op dat jouw beslissing vereist", en een link naar de lijst gefilterd op die boekingen.

### Eén bestelling met meerdere boekingen of producten {#shared-orders}

Een klant kan twee huurboekingen, of een huurboeking en een winkelproduct, in één bestelling betalen. Sinds 6.10.0 **wordt bij het annuleren van een van die boekingen alleen haar eigen deel terugbetaald**, via de betaalmethode van de bestelling, en blijven de andere boekingen ongemoeid. Het vak **Terugbetaling** toont het bedrag voordat je annuleert. Een betaalmethode die zelf geen geld kan terugsturen, zoals een bankoverschrijving, laat het deel op **Wacht op persoonlijke overhandiging** staan.

**Wanneer een mens beslist.** Kan het deel niet met zekerheid worden berekend, dan wordt er niets vanzelf terugbetaald. Met Pro is dat ook zo wanneer de bestelling de boeking van een andere aanbieder bevat. De geannuleerde boeking wacht dan voor jou in **Controle nodig**:

1. Open de boeking. Het vak **Terugbetaling** noemt elke bestelling en het bedrag dat bij deze boeking hoort, bijvoorbeeld "Bestelling #123, alleen de regel van deze boeking: …".
2. Volg die link naar het WooCommerce-bestelscherm en betaal **de regel van deze boeking** terug, met dat bedrag. Betaal niet de hele bestelling terug.
3. Ga terug naar de boeking. Wat het vak nu toont, hangt af van wie het geld heeft verzonden:
   - De betaalmethode heeft het teruggestuurd: **Controle nodig — de betaling van deze boeking is terugbetaald**. Er hoeft niets meer te worden betaald.
   - WooCommerce heeft het alleen geregistreerd (de knop voor handmatige terugbetaling, een bankoverschrijving): **Controle nodig — de terugbetaling is geregistreerd; controleer of het geld is verzonden**. Controleer of het bedrag bij de klant is aangekomen; zo niet, maak het dan handmatig over. Registreer de terugbetaling niet nogmaals.
4. Schrijf een korte notitie en druk op **Controle afsluiten**. De boekingsgeschiedenis legt dit vast.

**Betaal altijd een regel terug.** Een bedrag dat wordt ingevoerd zonder een regel te kiezen, wordt aan geen enkele boeking toegewezen, en de boekingen van die bestelling worden ter controle van de terugbetaling voorgelegd. De bestelling krijgt een notitie. Als het geld voor één boeking bedoeld was, verwijder dan die terugbetaling en voer haar opnieuw in op de regel van die boeking met de knop voor handmatige terugbetaling: die verstuurt niet nogmaals geld.

Mijn account, de e-mails en de boekingsschermen tonen wat er voor die boeking is betaald en terugbetaald, niet voor de hele bestelling.

**De terugbetaling is verstuurd, maar staat niet geregistreerd bij de bestelling.** Je ziet dit wanneer de betaalmethode het geld heeft verstuurd en WooCommerce de terugbetaling niet kon opslaan. Betaal het niet nog een keer terug: controleer het bij de betaalmethode en leg het daarna handmatig vast bij de bestelling. Tot die tijd start MHM Rentiva geen nieuwe terugbetaling op die bestelling.

**Terugbetaling via het WooCommerce-bestelscherm.** Als een bestelling daar volledig wordt terugbetaald:
- Een boeking die nog niet is begonnen (In afwachting, Wacht op betaling, Bevestigd) wordt geannuleerd en de datums ervan worden vrijgegeven; de betalingsstatus wordt Terugbetaald.
- Een afgeronde huur blijft **Terugbetaald**.
- Een lopende huur behoudt haar datums, omdat het voertuig bij de klant is; die sluit je zelf af.
- De klant ontvangt één e-mail over de terugbetaling, en geen aparte e-mail "boeking geannuleerd".

**Een terugbetaling die maar gedeeltelijk slaagt** (sinds 6.6.1). Wanneer een terugbetaling over meerdere bestellingen maar gedeeltelijk slaagt, toont het scherm een gele waarschuwing met het bedrag dat is teruggegeven in plaats van een rode foutmelding, en wordt de pagina niet vanzelf opnieuw geladen. Kijk in het vak Terugbetaling wat er nog verschuldigd is.

**Een bestelling die nog niet is betaald.** Sinds 6.9.0 haalt het annuleren van één boeking van zo'n bestelling alleen de regel ervan weg; de klant betaalt de rest. De bestelling krijgt een notitie. Als de klant op dat moment al een betaling had gestart, kan die nog binnenkomen voor het vorige bedrag: vergelijk het totaal van de bestelling met je betalingsprovider. WooCommerce betaalt niet meer terug dan het totaal van de bestelling, dus geef het verschil terug in het paneel van de betalingsprovider.

---

## ✉️ E-mail naar klant verzenden {#send-email-to-customer}

Het vak **E-mail naar klant verzenden** toont de naam en het e-mailadres van de klant, en daarna:
1.  **E-mailtype:** **Boekingsbevestiging**, **Boekingsherinnering**, **Annulering van boeking** of **Aangepast bericht**.
2.  **Onderwerp** en **Bericht:** als je een type kiest, worden beide ingevuld vanuit de bijbehorende template in **Instellingen → E-mailtemplates**; je kunt ze vóór het verzenden bewerken (als je het type opnieuw wijzigt, wordt eerst gevraagd of je bewerkingen mogen worden vervangen). **Aangepast bericht** begint leeg en vereist zowel een onderwerp als een bericht.
3.  **E-mail verzenden.**

Het type **Annulering van boeking** vult het onderwerp en het bericht in en verzendt. Als de klant automatische meldingen heeft uitgeschakeld, meldt het vak dat; een e-mail die je hier verstuurt, wordt toch verzonden. Een verzonden e-mail wordt in de boekingsgeschiedenis vastgelegd.

---

## 🆔 Weergave-ID

Boekingslijsten en widgets tonen het WooCommerce-bestelnummer als de WooCommerce-integratie actief is; anders tonen ze het eigen nummer van de boeking. Zo is het nummer dat de klant ziet gelijk aan het nummer in het beheerpaneel.

---

### Samenvatting van de sectie
- Filter de **lijst** op status, betaling, methode, boekings-ID of kenteken, of schakel over naar de **Kalender**.
- Met **Nieuwe boeking** voer je telefonische aanvragen en aanvragen van inlopers in; offline boekingen die je invoert, worden nooit automatisch geannuleerd.
- **Update** herprijst alleen wanneer een prijsbepalend gegeven verandert en verlaagt nooit het geïnde bedrag.
- Volg aanbetalingen en saldi in **Betalingsbeheer**; gebruik **Restbedrag verwerken** of **Betaallink verzenden**.
- **Boeking annuleren** en **Geannuleerd + Update** doen hetzelfde en starten de terugbetaling, behalve bij een bestelling die wordt gedeeld met andere boekingen of producten.
- De **Boekingsgeschiedenis** legt elke wijziging van betaling, status en e-mail vast.

### Wijzigingslogboek
| Datum | Versie | Opmerking |
| :--- | :--- | :--- |
| 02.01.2027 | 6.10.0 | Een geannuleerde boeking betaalt haar eigen deel van een gedeelde bestelling terug; een verstuurde terugbetaling die bij de bestelling ontbreekt, wordt gemeld en niet opnieuw verstuurd. |
| 29.12.2026 | 6.9.0 | Huuraanvragen: goedkeuren of afwijzen, de betaling markeren en de markering intrekken. |
| 27.12.2026 | 6.8.0 | Het annuleren van één boeking van een gedeelde bestelling betaalt de bestelling niet meer terug: betaal de regel ervan terug en sluit daarna de controle af. |
| 23.12.2026 | 6.7.0 | Limieten voor huurdagen bij boekingen die door medewerkers worden ingevoerd of gewijzigd, **Opslaan buiten de huurregels** en de regel Verschil in dagen. |
| 15.12.2026 | 6.6.2 | De waarschuwing voor een betaling via een vervangen restbetalingslink vermeldt ook dat handmatig geregistreerd geld en terugbetalingen worden vervangen door de betaalde bestelling. |
| 15.12.2026 | 6.6.1 | Betaalknoppen verborgen bij geannuleerde, terugbetaalde, no-show- en naar de prullenbak verplaatste boekingen; het registreren van het restant behoudt de status van een overgedragen of afgeronde boeking; **Betaling als ontvangen markeren** ook bij boekingen die op betaling wachten; gedeeltelijke terugbetaling getoond als waarschuwing; geld via een vervangen restbetalingslink meegeteld en terugbetaald; **Saldo betaald** in de tijdlijn van Mijn account. |
| 14.12.2026 | 6.6.0 | Melding voor controle van terugbetalingen en gefilterde lijst, werkelijke betaalmethode in de lijst, vakken Documenten en Overdracht en inleveren, bewaarde boekingen overgeslagen bij bulkacties voor prullenbak en verwijderen. |
| 03.12.2026 | 6.5.2 / Pro 6.7.2 | Annuleren zonder terugbetaling vereist ook op de server een reden; geen Restbedrag betalen voordat de aanbetaling is ontvangen; een betaalde boeking blijft bij haar aanbieder (Pro). |
| 02.12.2026 | 6.5.1 | Volgorde in de kalenderweergave op eerstvolgend ophaalmoment; kolommen ID, Type en Aanbetaling standaard verborgen; doorgestreept restbedrag. |
| 01.12.2026 | 6.5.0 | Online restbetaling in het bewerkscherm (Annuleren zonder terugbetaling, verborgen knoppen), het voertuig wijzigen terwijl een betaling in behandeling is, herprijzing exclusief btw, regel voor restbetalingsbestellingen en de knop Exporteren (Pro). |
| 18.11.2026 | 6.4.0 | Kaarten, filters en vlootkalender in de boekingslijst; indeling van het scherm voor nieuwe boekingen en van het bewerkscherm; vak Betalingsbeheer met geschiedenis; herprijzingsregels; annulering en terugbetaling vanuit het bewerkscherm; bevestiging van persoonlijke overhandiging; handmatige offline boekingen niet meer automatisch geannuleerd. |
| 23.04.2026 | 4.27.2 | Documentatie gesynchroniseerd met de huidige pluginversie. |
| 27.03.2026 | 4.23.0 | Tijdinformatie in de kalenderpop-up, Weergave-ID en statushooks gedocumenteerd. |
| 19.03.2026 | 4.21.2 | Boekingslijst, kalender, handmatige invoer en betalingsbeheer herschreven op basis van de echte interface. |
| 18.03.2026 | 4.21.0 | Eerste versie aangemaakt. |
