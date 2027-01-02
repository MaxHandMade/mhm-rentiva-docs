---
id: payments
title: "Betalingsconfiguratie"
sidebar_label: "Betalingsinstellingen"
sidebar_position: 4
slug: /core-configuration/payments
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

MHM Rentiva baseert zijn financiële processen op **WooCommerce**, het populairste e-commerceplatform ter wereld. Daardoor kun je honderden betaalgateways (Stripe, PayPal, iyzico, enz.) gebruiken zonder extra ontwikkelwerk.

---

## 💳 Scenario's voor de betaalstroom

Het systeem verwerkt betalingen via twee hoofdkanalen:

### 1. Betalingen aan de voorkant (klant)
Alle huurtransacties die klanten op je website doen, lopen via de winkelwagen van **WooCommerce**.
- **Proces:** De klant kiest een voertuig > stelt de data in > klikt op "Nu huren" > het product wordt aan de winkelwagen toegevoegd > de kaartgegevens worden op de betaalpagina ingevoerd.
- **Belangrijke opmerking:** Wanneer de klant de betaling afrondt, krijgt de WooCommerce-bestelling de status "In behandeling" of "Afgerond"; daarmee wordt de MHM Rentiva-boeking automatisch op "Bevestigd" gezet.
- **Gasten:** Een bezoeker die niet is ingelogd, kan zonder account boeken. Het boekingsformulier vraagt niets extra's; de naam, het e-mailadres en het telefoonnummer uit de factuurgegevens op de betaalpagina worden bij de boeking opgeslagen.

### 2. Uiterlijk van winkelwagen en betaalpagina

De winkelwagen- en betaalpagina tonen boven het WooCommerce-formulier de boekingsstappen en een overzicht van de huur (voertuig, data, prijsopbouw). De bedragen zijn gelabeld naar wat de klant betaalt:

| Waar | Label | Betekenis |
| :--- | :--- | :--- |
| Winkelwagen en betaalpagina | **Nu te betalen** | Het bedrag dat nu in rekening wordt gebracht (de aanbetaling of de volledige prijs; 0 bij een [huuraanvraag](#pay-at-pickup)). |
| Boekingsoverzicht | **Te betalen bij ophalen** | Het restbedrag dat wordt betaald wanneer het voertuig wordt overgedragen. Wanneer het restbedrag online wordt betaald, staat in deze rij in plaats daarvan bijvoorbeeld **Online vóór 24 december 2026 10:00**. |
| Bedankpagina | **Aanbetaling betaald** / **Aanbetaling over te maken** | De aanbetalingsrij volgt de stand van het geld: betaling ontvangen, of bankoverschrijving nog te versturen. |

Wanneer de winkelwagen een huur samen met andere producten bevat, gebruiken de betaalopties op de betaalpagina de accentkleur van de aanbetalingskaart. Themaontwikkelaars: in dat geval worden de `--rvs-*`-accenttokens gedeclareerd op `#payment`, zodat een thema ze leest op `#payment` of op een element daaronder.

### 3. Klassieke winkelwagenpagina

Wanneer de winkelwagen een huur bevat, toont MHM Rentiva de **klassieke** winkelwagen- en betaalpagina's van WooCommerce, ook als je pagina's het blok Winkelwagen of Afrekenen gebruiken, zodat de boekingsstappen, de aanbetaling en het restbedrag worden getoond. Een winkelwagen met alleen winkelproducten behoudt het blok Winkelwagen, en een bestelling zonder boeking gebruikt nog steeds het blok Afrekenen.

- **Instelling:** MHM Rentiva > Instellingen > tabblad Betaling > **Klassieke winkelwagenpagina** (standaard aan). Zet deze alleen uit als je het blok Winkelwagen zelf hebt aangepast.
- De klassieke winkelwagen blijft actief totdat die winkelwagen is geleegd.
- Als je winkelwagen- of afrekenpagina een blok gebruikt, ziet een beheerder op de schermen van MHM Rentiva en op de pagina Plugins een melding die dit uitlegt. Klik op **Begrepen, niet meer tonen** om deze te verbergen; de keuze wordt per beheerder opgeslagen.
- Met de instelling uit kan het blok Afrekenen nog steeds alle betaalmethoden voor een huur tonen, maar een methode die niet is toegestaan voor huur (zie hieronder) wordt geweigerd wanneer die wordt gekozen.

### 4. Rembours wordt niet aangeboden voor huur

De methode **Rembours** van WooCommerce wordt nooit aangeboden voor een huur: een aanbetaling die aan de deur wordt betaald, is geen aanbetaling, en het restant wordt sowieso bij het ophalen betaald. Dit geldt voor elke winkelwagen met een boeking, ook een gemengde winkelwagen (één bestelling heeft één betaalmethode). De eigen rembours-instelling van je winkel wordt niet gewijzigd, dus bestellingen met alleen winkelproducten behouden die.

- Als rembours de enige ingeschakelde methode is, ziet de klant: "Rembours wordt niet aangeboden voor huur en er is nog geen andere betaalmethode ingesteld. Neem contact met ons op om je boeking af te ronden." Schakel een andere methode (kaart, bankoverschrijving) in via WooCommerce > Instellingen > Betalingen.
- Als er toch een methode wordt gekozen (bijvoorbeeld in het blok Afrekenen met de instelling voor de klassieke winkelwagen uit), wordt die geweigerd met "Rembours is niet beschikbaar voor een boeking. Kies een andere betaalmethode." en wordt er geen boeking aangemaakt.

### 5. Accountaanbod voor gasten

Zolang er een huur in de winkelwagen zit, ziet een gast op de betaalpagina het vak "Een account aanmaken?" van WooCommerce, ook als de instelling van je winkel voor het aanmaken van een account bij het afrekenen uit staat. Die winkelinstelling zelf wordt niet gewijzigd en andere winkelwagens volgen haar. Een gast die een account aanmaakt, ziet de boeking in **Mijn account**; een gast die dat niet doet, heeft geen pagina Mijn account, dus ziet die de boeking op de bedankpagina en in de e-mails.

### 6. Hetzelfde voertuig opnieuw kiezen

Als hetzelfde voertuig opnieuw naar de winkelwagen wordt gestuurd met overlappende data (bijvoorbeeld als de klant op de knop Terug van de browser drukt en opnieuw op "Nu huren" klikt), **vervangt** de nieuwe keuze de eerdere regel in plaats van ernaast te worden toegevoegd. De klant ziet: "Je winkelwagen bevatte al "Voertuig" voor overlappende data. Hij bevat nu je laatste keuze (datum - datum)." Het bedrag wordt niet verdubbeld. Een ander voertuig, of aansluitende data (de ene huur wordt ingeleverd wanneer de volgende wordt opgehaald), blijven aparte regels.

Als een winkelwagen toch hetzelfde voertuig twee keer voor overlappende data bevat, geeft de betaalpagina niet een andere klant de schuld; er staat: "Je winkelwagen bevat "Voertuig" meer dan eens voor overlappende data. Verwijder de extra regel om verder te gaan."

Wanneer twee klanten tegelijk dezelfde data proberen te boeken, ziet degene die verliest één melding dat het voertuig niet meer beschikbaar is voor die data. Op de winkelwagenpagina wordt de regel verwijderd, met die reden erbij.

### 7. Betalingen in de backend (beheer) en offline betalingen
Gebruikt voor boekingen die handmatig vanuit het beheerpaneel worden aangemaakt.
- **Contante inning:** Als je bij de overdracht van het voertuig contant geld ontvangt, kun je dat in de boekingsgegevens markeren als "Offline betaling".
- **Bankoverschrijving:** Werkt geïntegreerd met de methode "BACS" (bankoverschrijving) in WooCommerce. Na een bestelling per overschrijving toont de bedankpagina een kaart **Je overschrijving** met het bestelnummer als referentie, het over te maken bedrag (het besteltotaal zoals WooCommerce het in rekening brengt, inclusief btw, kortingsbonnen en toeslagen) en het bedrag dat bij het ophalen moet worden betaald. Een ingelogde klant uploadt het betaalbewijs van de overschrijving bij de boeking in Mijn account (**Betaalbewijs uploaden**); een gast wordt gevraagd het betaalbewijs, met het bestelnummer, te e-mailen naar het e-mailadres van de winkel. De boeking wordt bevestigd zodra je de betaling goedkeurt.
  - **Uiterste betaaltijd:** zolang **Automatisch annuleren inschakelen** aan staat (Instellingen > Boeking), toont de kaart ook **Verzenden vóór** met het tijdstip (het boekingstijdstip plus **Betalingstermijn (minuten)**) en de zin "Als de betaling dan niet is goedgekeurd, wordt de boeking automatisch geannuleerd." De boekingse-mail van de klant eindigt met dezelfde melding, met datum en tijd ("Verstuur je overschrijving vóór: …"); deze wordt ook toegevoegd als je de tekst van de e-mail hebt bewerkt, en ook als je de e-mail opnieuw verstuurt vanuit het boekingsscherm. Ze wordt niet getoond voor een overschrijving van het restbedrag, zolang automatisch annuleren uit staat, of voor een boeking die niet automatisch wordt geannuleerd (bijvoorbeeld een die je handmatig als offline hebt ingevoerd, of een die wacht op een controle van de terugbetaling).
  - **Je bankgegevens (sinds 6.10.0):** ook de bevestigingsmail en de boeking in Mijn account tonen je bankrekeningen, de referentie en het over te maken bedrag, voor de eerste betaling en voor het restbedrag.
  - **Bestand betaalbewijs:** JPG, PNG of PDF, tot 5 MB (of de uploadlimiet van de server, als die lager is). Een groter bestand wordt geweigerd met "Het betaalbewijs is te groot. De maximale grootte is 5 MB."
- **Onbetaalde bestellingen:** Een bestelling zonder onderliggende boeking (bijvoorbeeld een betaalpagina die werd onderbroken) kan niet worden betaald, zodat er geen geld zonder boeking kan binnenkomen.

![Kaart voor bankoverschrijving op de bedankpagina](/img/docs/screens/thankyou-transfer-send-by.webp)

*Bedankpagina: bankgegevens en de overschrijvingskaart met "Verzenden vóór"*

### 8. Boeken op één pagina {#one-page-booking}

Sinds 6.10.0. Met **Boeken op één pagina** onder **MHM Rentiva > Instellingen > tabblad Betaling** leidt **Nu boeken** bij een auto met datums rechtstreeks naar de checkout. Daar kiest de klant de datums en de aanvullende diensten, accepteert de huurovereenkomst, vult zijn gegevens in en betaalt. Er is geen aparte boekingsstap.

- Het staat **aan bij een eerste installatie en uit op een site die MHM Rentiva al gebruikt**, totdat je het inschakelt.
- De winkelwagen bevat dan één huur tegelijk.
- Huurboekingen die bij ophalen worden betaald, transfers en winkelwagens met andere producten houden de twee stappen.

---

## 💰 Aanbetalingssysteem

MHM Rentiva heeft een geavanceerde logica voor aanbetalingen (vooruitbetaling).
- **Instellen:** Stel de aanbetaling per voertuig in, of voor de hele site via MHM Rentiva > Instellingen > tabblad Betaling: **Betalingstype huur** (*Volledige betaling vereist*, *Aanbetaling (percentage)* of [*Betalen bij ophalen*](#pay-at-pickup)) en **Aanbetalingspercentage (%)**. Een voertuig met een eigen aanbetalingspercentage gebruikt in plaats daarvan dat percentage. De standaard aanbetaling voor de hele site is 10%.
- **Hoe het werkt:** Als de totale huurprijs van het voertuig 1000 is en de aanbetaling op 20% staat, komt alleen 200 in de WooCommerce-winkelwagen. De overige 800 verschijnt als **Te betalen bij ophalen**, of als **Online vóór 24 december 2026 10:00** wanneer het restbedrag online wordt betaald (zie hieronder).
- **De twee delen tellen altijd op tot het totaal.** Het restbedrag is het totaal min de aanbetaling, dus een boeking met aanbetaling kost nooit een cent meer dan het totaal.

:::tip Opmerking voor ontwikkelaars
De klasse `DepositCalculator::calculate_deposit()` wordt gebruikt voor de berekening van aanbetalingen. Deze klasse houdt ook rekening met extra diensten en belastingen.
:::

---

## ⏰ Resterende betaling: bij ophalen of online {#remaining-payment}

Bij een boeking met aanbetaling bepaalt **Resterende betaling** hoe de rest wordt geïnd. Stel dit in via **MHM Rentiva > Instellingen > Boekingsbeheer**, in **Instellingen tijdbeheer**.

| Optie | Wat er gebeurt |
| :--- | :--- |
| **Bij ophalen** (standaard) | De klant betaalt het restbedrag wanneer het voertuig wordt overgedragen. Zo heeft MHM Rentiva altijd gewerkt. |
| **Online, uiterlijk aan het einde van de gratis annuleringsperiode** | De klant betaalt het restbedrag via je site, met een betaallink, voordat de gratis annulering afloopt. Als het dan niet is betaald, wordt de boeking geannuleerd en wordt de aanbetaling niet terugbetaald. |

De gratis annuleringsperiode is **Annuleringstermijn (uren)** in hetzelfde onderdeel. De betalingstermijn ligt zoveel uur vóór het ophalen.

Wanneer je de instelling opslaat als **Online**, somt een melding op wat er verandert: je kunt een restbedrag voor je eigen voertuigen niet meer als contant betaald markeren (het wordt via een betaallink betaald), handmatige boekingen voor deze voertuigen worden volledig aangemaakt met een betaallink in plaats van een offline betaling, en de aanbetalingsoptie wordt niet aangeboden wanneer het ophalen minder dan de annuleringsperiode plus 24 uur verwijderd is.

:::info Bestaande boekingen veranderen niet
Een boeking legt bij het aanmaken de voorwaarden voor de resterende betaling vast: het beleid, de uren voor gratis annulering en de termijn. Als je de instelling later wijzigt, heeft dat geen invloed op bestaande boekingen. Boekingen van vóór 6.5.0 worden zoals voorheen bij het ophalen betaald. Bij de update wordt geen databasestap uitgevoerd.
:::

### Wat de klant ziet

- **Voertuigpagina:** de aanbetalingsregel zegt "Betaald bij het boeken; de rest online voordat de gratis annuleringsperiode afloopt."
- **Winkelwagen en betaalpagina:** de rij waar eerst **Te betalen bij ophalen** stond, toont bijvoorbeeld **Online vóór 24 december 2026 10:00**, met daaronder een zin: "Als het restant niet vóór 24 december 2026 10:00 is betaald, wordt de boeking geannuleerd en wordt de aanbetaling niet terugbetaald." Het boekingsoverzicht, de kaart voor bankoverschrijving en de bevestigingse-mail gebruiken dezelfde formulering.
- **Mijn account:** de boeking toont tot wanneer betaald moet worden en een knop **Restbedrag betalen**. Die opent een WooCommerce-bestelling voor het openstaande bedrag, te betalen met elke betaalmethode die op je site actief is.
- **E-mail:** 24 uur vóór de termijn wordt een herinnering verstuurd met het bedrag en de betaallink.

Een aanbetaling wordt alleen aangeboden als er tijd is om de rest te betalen: wanneer het ophalen dichterbij is dan de uren voor gratis annulering plus 24 uur, betaalt de klant het volledige bedrag.

![Boekingskaart op de voertuigpagina met het restant online](/img/docs/screens/booking-card-remaining-online.webp)

*Voertuigpagina: de boekingskaart met de aanbetaling en "Online vóór …" voor het restant*

![Afrekenen met het restant online](/img/docs/screens/checkout-remaining-online.webp)

*Afrekenen: het boekingsoverzicht met de aanbetaling, het restant en de termijn daarvan*

![Boekingsdetails in Mijn account met Restbedrag betalen](/img/docs/screens/account-booking-remaining.webp)

*Mijn account > boekingsdetails: voortgang, de termijn voor het restant en "Restbedrag betalen"*

### Wat je als beheerder kunt doen

Op het bewerkingsscherm van de boeking, in het vak **Betalingsbeheer**:

- **Betaallink verzenden** e-mailt de klant op elk moment de link voor het restbedrag.
- **Annuleren zonder terugbetaling** verschijnt zodra de tijd van de klant is verstreken en het restbedrag nog niet is betaald. Vul de reden in (die is verplicht en komt in de boekingsgeschiedenis) en bevestig. De klant krijgt geen terugbetaling en ontvangt dezelfde e-mail als bij de automatische annulering.
- **Betaling als ontvangen markeren**, **Restbedrag verwerken** en het uploaden van een betaalbewijs door de klant worden bij deze boekingen niet aangeboden, omdat elke betaling via een WooCommerce-bestelling loopt. Ook het goedkeuren van een betaalbewijs van een bankoverschrijving wordt niet aangeboden.

MHM Rentiva toont ook meldingen in de boekingslijst en op het dashboard voor de gevallen die jouw aandacht nodig hebben: een onbetaalde schuld nadat het voertuig is overgedragen, een vastgehouden boeking die onbetaald is verlopen, een betaling die na de annulering binnenkwam, een bankoverschrijving die na de termijn nog openstaat, en een handmatig ingevoerde boeking die niemand heeft betaald. Elke melding linkt naar de betreffende boekingen.

### Wat er gebeurt bij de termijn

- Een boeking waarvoor het restbedrag nog openstaat, wordt **geannuleerd zonder terugbetaling**, en alleen vóór het ophalen. Wat de klant heeft betaald, blijft behouden en de klant ontvangt de annuleringse-mail.
- **Een bankoverschrijving in de wacht stelt de annulering uit.** Een bestelling die in WooCommerce wacht als **In de wacht** (een overschrijving die je nog niet hebt bevestigd) wordt niet voor je geannuleerd: bevestig de overschrijving of gebruik **Annuleren zonder terugbetaling**. Een bestelling die alleen **In afwachting** is, stelt de annulering niet uit.
- Een boeking wordt **niet door het systeem geannuleerd** als die is gewijzigd zonder dat de klant erom vroeg (je hebt het ophalen verplaatst, de prijs opnieuw berekend of de boeking na een annulering heropend). De klant wordt gemaild en heeft minimaal 24 uur om te betalen of kosteloos te annuleren. Daarna is de beslissing aan jou.
- Een boeking waarvan de betalingen niet uit elkaar te houden zijn (een bestelling die ook andere artikelen bevat, betalingen in meer dan één valuta of gegevens die niet overeenkomen) wordt voor je vastgehouden in plaats van geannuleerd, en er wordt niet automatisch terugbetaald. Handel dit af in WooCommerce.
- **Een betaling die na de annulering binnenkomt, wordt niet verwerkt** en heropent de boeking niet. Je ziet een waarschuwing bij de boeking met **Deze betaling terugbetalen** en **Boeking heropenen**, en de klant krijgt een e-mail dat de betaling wordt beoordeeld.

### Apart betaald

Een boeking waarvan het restbedrag online wordt betaald, wordt apart betaald:

- Ze kan niet worden toegevoegd aan een winkelwagen met andere artikelen, en er kan niets anders naast worden toegevoegd. De klant ziet "Deze boeking wordt apart betaald. Rond eerst de andere artikelen in je winkelwagen af of verwijder ze, en voeg deze boeking daarna opnieuw toe."
- **Kortingsbonnen kunnen voorlopig niet worden gebruikt** bij deze boeking: "Kortingsbonnen kunnen niet worden gebruikt bij een boeking waarvan het restant online vóór een termijn wordt betaald."

### E-mails

Vier e-mails aan de klant horen bij deze flow. Elk heeft een eigen schakelaar **Ingeschakeld** onder **MHM Rentiva > Instellingen > Meldingstemplates** (de tekst ervan wordt daar niet bewerkt): **Herinnering betaling restbedrag (klant)**, **Geannuleerd: restbedrag niet ontvangen (klant)**, **Boeking gewijzigd: restbedrag (klant)** en **Betaling ontvangen na annulering (klant)**. De e-mail met de betaallink, **Betaallink restbedrag (klant)**, wordt verstuurd wanneer je op **Betaallink verzenden** drukt. Zie [Meldingstemplates](./notification-templates.md).

:::info MHM Rentiva Pro
Met MHM Rentiva Pro 6.7.0 int een voertuig van een aanbieder het restbedrag altijd online, ongeacht deze instelling. Zie de pagina's over aanbieders voor wat aanbieders en hun klanten zien.
:::

---

## 🤝 Betalen bij ophalen: geen betaling op de site {#pay-at-pickup}

Sinds 6.9.0. Als je het volledige bedrag int wanneer je het voertuig overdraagt, kies dan **Betalen bij ophalen**. De site vraagt dan niet om een kaart, bankoverschrijving of aanbetaling. De bezoeker verstuurt een **huuraanvraag**, jij keurt die goed of wijst die af, en de boeking is definitief zodra je haar goedkeurt. De instelling staat standaard uit.

:::warning Voordat je dit inschakelt
- **Gebruikers van MHM Rentiva Pro: werk Pro eerst bij naar de nieuwste versie** en schakel dit daarna in. Een oudere Pro-versie telt aanvragen die niemand heeft betaald als omzet.
- Bekijk de omzet in de **eigen rapporten van MHM Rentiva**. WooCommerce Analytics telt ook aanvragen die nog niet zijn betaald.
:::

### Inschakelen

1. Ga naar **MHM Rentiva > Instellingen > tabblad Betaling** en zet **Betalingstype huur** op **Betalen bij ophalen**.
2. Stel **Tijd om een aanvraag goed te keuren (uren)** in: standaard 24, van 1 tot 720. Een aanvraag die je niet binnen deze tijd goedkeurt, wordt geannuleerd, het voertuig kan weer worden verhuurd en de klant krijgt een e-mail. Als het ophalen eerder is, eindigt de tijd bij het ophalen.
3. Sla op. Als het scherm meldt dat je afrekenpagina ontbreekt, druk dan op **Afrekenpagina aanmaken**. Als er staat dat de pagina niet is gepubliceerd, open die dan met **Pagina bewerken** en publiceer haar. Zonder deze pagina kunnen bezoekers geen aanvraag versturen.

Een tweede waarschuwing verschijnt wanneer enkele van de drie klant-e-mails van een aanvraag zijn uitgeschakeld, omdat klanten dan niets van je zouden horen.

![Betalen bij ophalen in de betalingsinstellingen](/img/docs/screens/pickup-settings-en.webp)

*Instellingen > tabblad Betaling met "Betalen bij ophalen"*

Zolang dit aan staat, worden de aanbetalingspercentages van afzonderlijke voertuigen, de instelling **Resterende betaling** en de **Melding vooruitbetaling** niet gebruikt voor je eigen voertuigen. Er wordt niets verwijderd: ze werken weer wanneer je een ander betalingstype kiest.

### Waar het geldt

Het geldt voor de huur van **je eigen voertuigen**. Deze worden betaald zoals voorheen, wat je hier ook kiest:

- voertuigen van aanbieders (Pro),
- transfers,
- andere producten van je winkel.

Ze kunnen geen winkelwagen delen met een huuraanvraag. De klant krijgt te horen dat die eerst de aanvraag moet versturen of verwijderen.

### Wat de bezoeker ziet

- **Afrekenpagina:** het voertuig, de data en de prijs, de gegevens van de klant, en het vak **Betaling bij ophalen** in plaats van de betaalmethoden. **Nu te betalen** is 0 en het volledige bedrag is **Te betalen bij ophalen**. Op de knop staat **Huuraanvraag versturen**.
- **Bedankpagina:** "We hebben je aanvraag ontvangen", met het aanvraagnummer, de data en het tijdstip waarvoor je antwoordt.
- **Mijn account:** de boeking staat op **In afwachting**, met **Te betalen bij ophalen** onder het bedrag. Er is geen betaalknop.
- **Meerdere voertuigen** kunnen in één aanvraag worden gevraagd. Elk voertuig is een eigen boeking: je keurt elke boeking afzonderlijk goed of af en markeert de betaling ervan afzonderlijk.

![Afrekenen van een huuraanvraag](/img/docs/screens/pickup-checkout-en.webp)

*Afrekenpagina: de aanvraag wordt verstuurd zonder betaling*

### Een aanvraag beantwoorden

Een aanvraag wacht in de boekingslijst als **In afwachting**, met het laatste tijdstip om te antwoorden onder de status. Gebruik **Goedkeuren** of **Afwijzen** in de rij, of **Aanvraag goedkeuren** en **Aanvraag afwijzen** in het vak **Betalingsbeheer** van de boeking.

- **Goedkeuren** bevestigt de boeking. Als de data intussen bezet zijn, wordt dit geweigerd met de reden: verplaats de boeking eerst naar andere data of een ander voertuig.
- **Afwijzen** annuleert de boeking. Het voertuig kan weer worden verhuurd.
- **Geen tijdig antwoord:** de aanvraag wordt vanzelf geannuleerd. Dit werkt ook als **Automatisch annuleren inschakelen** uit staat.

De klant krijgt voor elk hiervan één e-mail. De teksten staan onder [Meldingstemplates](./notification-templates.md).

![Vak Betalingsbeheer van een aanvraag](/img/docs/screens/pickup-box-en.webp)

*Bewerkingsscherm van de boeking: de aanvraag wacht op je antwoord*

### De betaling markeren

Int het bedrag wanneer je het voertuig overdraagt en druk daarna op **Betaling als ontvangen markeren** in het vak **Betalingsbeheer**. Vanaf dat moment telt de boeking als omzet.

- Een goedgekeurde boeking wordt **niet geannuleerd omdat ze onbetaald is**. Zodra het ophaaltijdstip is verstreken, tonen de lijst en het vak **Betaling niet gemarkeerd** totdat je haar markeert.
- **Per ongeluk gemarkeerd?** Druk op **Betaalmarkering intrekken**. De status van de boeking verandert niet en ze telt niet langer als omzet. Dit kan zolang er geen terugbetaling is geregistreerd.
- De prijs van een betaalde boeking kan niet worden gewijzigd. Trek eerst de markering in.
- **Een terugbetaling wordt persoonlijk overhandigd.** Je registreert die bij de boeking; er wordt vanzelf geen geld overgemaakt, omdat de site nooit geld heeft ontvangen.

### Bescherming tegen nepaanvragen

Een aanvraag versturen kost niets en houdt het voertuig vast totdat je antwoordt, dus er is een limiet voor aanvragen die niemand heeft beantwoord:

- 5 voor hetzelfde e-mailadres of account, 10 voor hetzelfde internetadres,
- 10 voertuigen in één aanvraag.

Aanvragen die in de afgelopen 7 dagen zonder antwoord zijn verlopen, tellen ook mee. Als er in de afgelopen 7 dagen aanvragen zijn geweigerd vanwege de limiet, wordt hun aantal onder de instelling getoond.

Dit remt misbruik af; het is geen volledige bescherming. Schakel voor meer bescherming afrekenen als gast uit in **WooCommerce > Instellingen > Accounts en privacy**.

:::note Sites achter een proxy of CDN
Als je site achter een proxy zoals Cloudflare staat, kunnen alle bezoekers van het adres van de proxy lijken te komen. Ook een hotel- of kantoornetwerk deelt één adres. Ontwikkelaars kunnen de vertrouwde proxyheaders opgeven met het filter `mhmrentiva_trusted_proxy_ip_headers` en de limieten wijzigen met `mhmrentiva_pickup_request_limits`; 0 schakelt een limiet uit.
:::

### Voordat je teruggaat naar een oudere versie

MHM Rentiva 6.8.x kent geen aanvragen: het zou ze als omzet tellen en zou de onbetaalde kunnen annuleren. Kies voordat je teruggaat een ander betalingstype, sla op, beantwoord de wachtende aanvragen en markeer de betalingen die je hebt ontvangen.

---

## 🧾 Melding vooruitbetaling bij het afrekenen

Sinds 6.6.0 kun je de klant het bedrag tonen waarvan hij akkoord gaat het vooruit te betalen, voordat hij de boeking plaatst. Dit staat standaard uit; schakel het in en kies tekst of een selectievakje onder **Melding vooruitbetaling** in [Boekingsinstellingen](./booking-settings.md#-prepayment-notice).

- De melding staat boven de knop die de boeking bij het afrekenen bevestigt, en op de betaalpagina van een boeking die later wordt betaald. Het bedrag is wat nu verschuldigd is: de aanbetaling bij een boeking met aanbetaling, anders de volledige prijs.
- Ze wordt niet getoond wanneer de klant het restbedrag betaalt.
- Met **De klant vinkt een vak aan** kan een boeking pas worden geplaatst als het vak is aangevinkt.
- Elke weergave wordt bij de boeking opgeslagen en verschijnt in het vak **Documenten** daarvan (zie [Huurdocumenten](../03-features-usage/rental-documents.md)). Als je thema de melding van de pagina verwijdert, staat in het record "niet geverifieerd".
- Het afrekenen blijft op de klassieke pagina wanneer er een huur in de winkelwagen zit, dus daar verschijnt de melding. Een betaling die rechtstreeks naar de WooCommerce Store API wordt gestuurd, zonder de pagina, moet de vooruitbetaling in het verzoek bevestigen wanneer de modus met het vak aan staat.

---

## 🔎 Geannuleerde betaalde bestellingen en controle van terugbetaling {#-cancelled-paid-orders-and-refund-review}

Wanneer je een betaalde bestelling in WooCommerce annuleert, wordt de boeking mee geannuleerd, en als de bestelling nog geld bevat dat kan worden terugbetaald, wordt de boeking voorgelegd voor **controle van terugbetaling**. Sinds 6.6.0.

- Je ontvangt één e-mail, de bestelling krijgt een notitie en de boekingsgeschiedenis legt het vast. De controle is dezelfde als beschreven onder **Controle nodig** op [Boekingen](../03-features-usage/bookings.md#cancellation-and-refund): betaal de bestelling terug (in een gedeelde bestelling alleen de regel van deze boeking), of sluit de controle af met **Geen terugbetaling verschuldigd** en een reden.
- Een controle die je al hebt afgesloten met "Geen terugbetaling verschuldigd" wordt niet heropend; in plaats daarvan krijgt de bestelling een notitie en het logboek een regel.
- Als de bestelling wordt heropend terwijl de controle openstaat, blijft de controle open.
- **Controle per uur.** Eén keer per uur zoekt de plugin naar geannuleerde bestellingen die nog betaald geld bevatten, ook bestellingen die vóór deze versie zijn geannuleerd. De status van een boeking wordt daarbij nooit gewijzigd. Na de update naar 6.6.0 lopen de eerste controles ook oudere geannuleerde bestellingen na, dus je kunt voor elk daarvan één controle-e-mail ontvangen.
- **Melding.** Zolang er boekingen wachten, tonen de boekingslijst en het dashboard een blijvende melding, bijvoorbeeld "1 boeking wacht op een controle van de terugbetaling: ze bevat betaald geld waarover jij moet beslissen", met een link naar de gefilterde lijst.

### Eén bestelling met meerdere boekingen of producten

Sinds 6.10.0 **wordt bij het annuleren van één boeking van zo'n bestelling alleen haar eigen deel terugbetaald**, via de betaalmethode van de bestelling. De andere boekingen en producten blijven ongemoeid. Kan het deel niet met zekerheid worden berekend, dan wordt er niets vanzelf terugbetaald: de boeking wacht in **Controle nodig** en het vak **Terugbetaling** ervan vermeldt wat je moet doen. De stappen staan op [Boekingen](../03-features-usage/bookings.md#shared-orders).

### Een verstuurde terugbetaling die bij de bestelling ontbreekt {#refund-without-record}

Het kan gebeuren dat de betaalmethode een terugbetaling verstuurt, maar WooCommerce die niet bij de bestelling kan opslaan. Sinds 6.10.0 staat er dan in het vak **Terugbetaling** van de boeking **De terugbetaling is verstuurd, maar staat niet geregistreerd bij de bestelling**, en MHM Rentiva start geen nieuwe terugbetaling op die bestelling.

**Betaal het niet nog een keer terug.** Controleer de terugbetaling bij je betaalmethode en leg die daarna handmatig vast bij de WooCommerce-bestelling.

---

## ⏱️ Betalingstermijn en betaalmethode

- **De betalingstermijn wordt gerekend vanaf het boekingstijdstip** en wordt bij de boeking opgeslagen. Automatisch annuleren leest dat opgeslagen tijdstip. Een klant van wie de kaart wordt geweigerd en die daarna overstapt op bankoverschrijving, krijgt een langere termijn, nooit een kortere. Bankoverschrijvingen gebruiken **Betalingsvenster voor bankoverschrijving (minuten)** als je dat instelt (zie [Boekingsinstellingen](./booking-settings.md)).
- **Een bankoverschrijving wacht nooit langer dan tot het ophalen** (sinds 6.10.0). Valt het ophalen vóór het einde van het betalingsvenster, dan eindigt de tijd bij het ophalen.
- **De werkelijke betaalmethode wordt getoond.** Het vak **Betalingsbeheer** en de boekingslijst tonen de betaalmethode van de WooCommerce-bestelling, bijvoorbeeld de titel van je gateway voor bankoverschrijving, in plaats van een algemeen "Online".
- **Het bestelscherm van WooCommerce** toont de interne sleutels van MHM Rentiva niet meer tussen de aangepaste velden; een link **Boeking: #N** brengt je naar de boeking.

:::note Bijwerken vanaf een eerdere versie
Boekingen die vóór de update zijn geopend, kunnen eenmalig een paar minuten eerder dan verwacht worden geannuleerd, omdat de termijn nu vanaf het boekingstijdstip wordt gerekend.
:::

---

## 🔄 Prijswijzigingen en opnieuw geprobeerde betalingen {#price-changes-and-retries}

Sinds 6.7.0:

- **Een open winkelwagen volgt de actuele prijs.** Als je de [prijskalender](../03-features-usage/pricing-calendar.md) wijzigt terwijl er een huur in een winkelwagen wacht, gaat de winkelwagen mee naar de nieuwe prijs. Als het totaal is gewijzigd, of een aanbetaling niet meer mogelijk is, wordt de bestelling één keer geweigerd met "De prijs van je huur is gewijzigd. Controleer het nieuwe totaal.", en ziet de klant het nieuwe totaal vóór het betalen. Een voertuig waarvan de prijs niet kan worden berekend, wordt bij naam genoemd.
- **Limieten voor huurdagen gelden ook in de winkelwagen en bij het afrekenen.** Als je het minimum verhoogt nadat een huur is toegevoegd, wordt de regel ervan met een melding uit de winkelwagen verwijderd. Een betaalde bestelling wordt nooit geweigerd, en transfers zijn uitgezonderd.
- **Na een geweigerde betaling** kan de klant het opnieuw proberen met dezelfde aanbetaling, of wisselen tussen **Aanbetaling** en **Volledige betaling**. De nieuwe bestelling krijgt een eigen boeking. De onbetaalde eerste boeking wordt geannuleerd, de geschiedenis ervan vermeldt het nummer van de nieuwe bestelling, en de klant krijgt geen annuleringse-mail.
- **Er wordt geen aanbetaling meer geïnd** wanneer er minder dan een uur over is vóór de datum waarop het restbedrag verschuldigd is, ook op de betaalpagina van de bestelling. De klant betaalt dan het volledige bedrag.
- **De bestelknop wacht** nadat de klant heeft gewisseld tussen aanbetaling en volledige betaling, totdat het nieuwe totaal op de pagina staat. In een winkelwagen met andere producten blijft **Aanbetaling** geselecteerd.
- **Een volledig betaalde huur** wordt vastgelegd zonder overgebleven aanbetaling, op het boekingsscherm en in de huurovereenkomst.
- **Wanneer een bestelling mislukt of in de wacht gaat,** behoudt een lopende huur haar status, blijft een geannuleerde boeking geannuleerd en blijft een betaling die je handmatig hebt geregistreerd behouden. De bestelling krijgt een notitie.

---

## 🔁 Handige betalingsdetails

- **Een geweigerde kaart annuleert de boeking niet.** De boeking wacht op betaling en de klant kan opnieuw betalen via de link **Betalen** van WooCommerce. Ze wordt alleen automatisch geannuleerd als er binnen de **Betalingstermijn (minuten)** geen betaling binnenkomt (zie [Boekingsinstellingen](./booking-settings.md)).
- **Een transfer die te laat is geboekt voor een aanbetaling** (Pro): wanneer het restbedrag van het voertuig online wordt betaald, wordt een transfer waarvan het begin dichterbij is dan de uren voor gratis annulering plus 24 uur volledig betaald, net als een huur. Dit geldt ook voor een voertuig van een aanbieder, dat het restbedrag altijd online int.
- **Een boeking naar een ander voertuig verplaatsen** terwijl de aanbetaling nog wordt verwerkt (bijvoorbeeld een bankoverschrijving in de wacht) behoudt de betalingsvoorwaarden van de boeking, en het restbedrag gaat niet verloren. Een verplaatsing tussen je eigen voertuigen en voertuigen van aanbieders wacht totdat de betaling is voltooid of de bestelling ervan is geannuleerd.
- **Een bestelling voor het restbedrag vereffent het saldo alleen met nieuw geld.** Een betaling via de huidige link van de boeking, voor het volledige verschuldigde bedrag, sluit het saldo af. Een verouderde link, of een bestelling die na een eerdere betaling opnieuw wordt betaald, laat het saldo ongewijzigd en plaatst een waarschuwing bij de boeking totdat je op **Ik heb het gecontroleerd** klikt.
- **Winkels die prijzen exclusief btw invoeren:** wanneer de prijs van een boeking opnieuw wordt berekend nadat de aanbetaling is betaald, houdt het restbedrag rekening met de btw van de aanbetaling, en worden terugbetalingen zonder hun btw meegeteld wanneer MHM Rentiva berekent hoeveel geld het heeft behouden.
- **Een transfer in de winkelwagen** toont de route en het ophaaltijdstip, en geen inleverdatum.
- **De bedankpagina van een geannuleerde of terugbetaalde huur** zegt niet meer dat de boeking is ontvangen en toont geen bankgegevens meer om ervoor te betalen.

---

## 🛠️ Ondersteunde betaalmethoden

Alle WooCommerce-compatibele plugins werken met MHM Rentiva. De meest gebruikte:
- **Wereldwijd:** Stripe, PayPal, Square.
- **Lokaal (Turkije):** iyzico, PayTR, Param.

---

![Instellingen > tabblad Betalingsinstellingen](/img/docs/screens/settings-payment.webp)

*MHM Rentiva > Instellingen > tabblad Betaling — scherm met aanbetaling en andere instellingen*

---

---

### Samenvatting van dit onderdeel
- **WooCommerce is vereist** voor betalingen aan de voorkant.
- Huur gebruikt de klassieke winkelwagen- en betaalpagina's; **rembours** wordt niet aangeboden voor huur.
- Met de functie **Aanbetaling** kun je vooruitbetalingen innen.
- Ondersteuning voor **offline** betalingen is beschikbaar voor handmatig aangemaakte boekingen.
- **Betalen bij ophalen** neemt huuraanvragen aan zonder betaling op de site.
- Met de instelling **Resterende betaling** kun je de rest van een aanbetaling online innen, voordat de gratis annulering afloopt.

### Wijzigingslogboek
| Datum | Versie | Opmerking |
| :--- | :--- | :--- |
| 02.01.2027 | 6.10.0 | Boeken op één pagina; een geannuleerde boeking betaalt haar eigen deel van een gedeelde bestelling terug; terugbetalingen zonder registratie; bankgegevens in de e-mail en Mijn account; de termijn voor overschrijvingen eindigt bij het ophalen. |
| 29.12.2026 | 6.9.0 | **Betalen bij ophalen**: huuraanvragen zonder betaling op de site. |
| 27.12.2026 | 6.8.0 | Meerdere boekingen of producten in één bestelling: het annuleren van één boeking betaalt de bestelling nooit terug; betaal de regel van de boeking terug. |
| 23.12.2026 | 6.7.0 | Prijswijzigingen in een open winkelwagen, limieten voor huurdagen bij het afrekenen, opnieuw proberen van een geweigerde betaling, late aanbetalingen, en mislukte bestellingen of bestellingen in de wacht. |
| 14.12.2026 | 6.6.0 | Melding vooruitbetaling, controle van terugbetaling bij geannuleerde betaalde bestellingen, controle en melding per uur, betalingstermijn gerekend vanaf het boekingstijdstip, werkelijke betaalmethode en overzichtelijker bestelscherm van WooCommerce. |
| 03.12.2026 | 6.5.2 | Uiterste betaaltijd op de kaart voor bankoverschrijving en in de boekingse-mail; maximale grootte van het betaalbewijs. |
| 02.12.2026 | 6.5.1 | Betaalopties van een gemengde winkelwagen gebruiken de accentkleur van de aanbetalingskaart. |
| 01.12.2026 | 6.5.0 | Instelling Resterende betaling (Bij ophalen of Online), wat er gebeurt bij de termijn, regel voor apart betalen, geweigerde kaart, verplaatsen naar een ander voertuig en opmerkingen over btw toegevoegd. |
| 18.11.2026 | 6.4.0 | Instelling klassieke winkelwagenpagina, labels op de betaalpagina, regel voor rembours, accountaanbod voor gasten en kaart voor bankoverschrijving toegevoegd. |
| 23.04.2026 | 4.27.2 | Engelse vertaling toegevoegd. |
| 18.03.2026 | 4.21.2 | Inhoud bijgewerkt naar hybride model. |
| 26.02.2026 | 4.21.0 | Eerste versie aangemaakt. |
