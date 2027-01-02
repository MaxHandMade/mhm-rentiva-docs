---
id: booking-settings
title: "Boekingsbeheer (Instellingen)"
sidebar_label: "Boekingsbeheer"
sidebar_position: 3
slug: /core-configuration/booking-settings
---

![Versie](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Bijgewerkt](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

In het tabblad Boekingsbeheer configureer je de tijdsregels van het verhuurproces, de mechanismen voor automatisch annuleren en je voorkeuren voor e-mailmeldingen. Je opent het via **MHM Rentiva > Instellingen > Boekingsbeheer**.

---

## 📋 Basisinstellingen voor boekingen

- **Standaard aantal huurdagen:** De standaard huurduur die vooraf is geselecteerd in het boekingsformulier aan de voorkant, voordat er een datum is gekozen (bijv. 1 dag). De zoekbalk opent ook met deze waarde (nooit onder de minimale huurduur); voorheen opende deze altijd met een vaste 3 dagen. De boekingskaart op de voertuigpagina volgt dit ook. De waarde blijft binnen het minimale en maximale aantal huurdagen.

---

## ⏳ Instellingen voor tijdbeheer

Hier beheer je de levenscyclus en de operationele voorbereidingstijden van boekingen.

- **Annuleringstermijn (uren):** Bepaalt hoeveel uur vóór de starttijd van de boeking de klant het recht behoudt om te annuleren (bijv. 24 uur).
- **Betalingstermijn (minuten):** De tijd die beschikbaar is om de betaling af te ronden nadat een boeking is aangemaakt, gerekend vanaf het moment dat de boeking wordt gedaan. Minimaal 5 minuten. Wil je voorkomen dat boekingen worden geannuleerd wegens te late betaling, schakel dan **Automatisch annuleren inschakelen** uit in plaats van een getal in te vullen.
- **Betalingsvenster voor bankoverschrijving (minuten):** De tijd die een klant die per bankoverschrijving betaalt krijgt om de betaling bevestigd te laten worden (5 tot 10080 minuten). Laat je dit leeg, dan volgt het de betalingstermijn. Het voertuig wordt gedurende deze tijd vastgehouden en de boeking wordt automatisch geannuleerd als de betaling niet wordt bevestigd (zolang automatisch annuleren aan staat). Als je overschrijvingen tijdens kantooruren bevestigt, maak het venster dan langer (bijvoorbeeld 1440 = 24 uur), anders worden betalingen die 's nachts binnenkomen geannuleerd; een langer venster betekent ook dat iemand die niet betaalt het voertuig langer kan vasthouden. Sinds 6.6.0. Zie [Betalingen](./payments.md).
    - Sinds 6.10.0 begint een **eerste installatie** met 1440 minuten (24 uur). Een site die MHM Rentiva al gebruikt, houdt haar eigen waarde; zolang die korter is dan een dag, vraagt het dashboard het één keer, met de knoppen **Overschrijvingen 24 uur geven** en **… minuten houden**.
    - Is het ophalen eerder, dan eindigt de tijd bij het ophalen.
- **Automatisch annuleren inschakelen:** Zet boekingen waarvan de betalingsperiode is verlopen automatisch op de status "Geannuleerd". Zolang dit aan staat, ziet een klant die per bankoverschrijving betaalt op de bedankpagina en aan het einde van de boekingsmail het tijdstip waarvoor de overschrijving verstuurd moet zijn (boekingstijd plus **Betalingstermijn (minuten)**). Zie [Betalingen](./payments.md).
- **Resterende betaling:** Hoe het restant van een boeking met aanbetaling wordt geïnd. **Bij ophalen** (standaard) werkt zoals voorheen. **Online, uiterlijk aan het einde van de gratis annuleringsperiode** laat de klant het restant via een betaallink betalen voordat de gratis annuleringsperiode afloopt; een boeking die op die deadline nog niet is betaald, wordt geannuleerd en de aanbetaling wordt niet terugbetaald. Als je de instelling als Online opslaat, verschijnt er een melding die uitlegt wat er verandert. Bestaande boekingen behouden de voorwaarden waaronder ze zijn gemaakt. Zie [Resterende betaling](./payments.md#remaining-payment).
- **Buffertijd (minuten):** Een tussenruimte voor "voorbereiding en schoonmaak" die tussen twee boekingen wordt ingevoegd. Gedurende deze periode wordt het voertuig in de kalender als bezet weergegeven.

---

![Instellingen > tabblad Boekingsbeheer](/img/docs/screens/settings-booking.webp)

*Instellingen > tabblad Boekingsbeheer, termijnen en het veld Resterende betaling ingesteld op Online*

---

## 🔔 Instellingen voor meldingen

Beheert de automatische e-mailmeldingen die op belangrijke momenten in het proces worden verstuurd.

- **Bevestigingsmails verzenden:** Stuurt de klant een automatische melding wanneer een boeking is bevestigd.
- **Herinneringsmails verzenden:** Stuurt de klant een herinneringsmail vóór de starttijd van de boeking.
- **Beheerdersmeldingen:** Stuurt de sitebeheerder een e-mailmelding wanneer er een nieuwe boeking is aangemaakt.
- **E-mail bij automatisch annuleren versturen:** Brengt de klant op de hoogte wanneer een boeking automatisch is geannuleerd omdat de betalingstermijn is verlopen.

De vier e-mails van de online resterende betaling hebben hun eigen schakelaars **Ingeschakeld** op de pagina [Meldingssjablonen](./notification-templates.md).

---

## 📜 Huurovereenkomst

Een overeenkomst die de klant vóór het boeken in het boekingsformulier leest en accepteert.

- **Huurovereenkomst vereisen:** Als dit aan staat, moeten klanten de overeenkomst accepteren voordat ze kunnen boeken. Het tijdstip en de versie van de geaccepteerde tekst worden bij de boeking opgeslagen. Standaard uit, zodat een site die wordt bijgewerkt haar boekingsformulier behoudt zoals het was.
- **Tekst van de overeenkomst:** Laat leeg om het ingebouwde sjabloon te gebruiken (zeven secties, vertaald voor Turkse sites). Het sjabloon is een startpunt, geen juridisch advies: controleer het en pas het aan je bedrijf en de lokale wetgeving aan. Opmaak: `# Heading`, `**bold**`, `- list item`, `---`-regel.

Wat er gebeurt als dit aan staat:

- Het boekingsformulier toont onder de aanvullende diensten een scrollbaar vak **Huurovereenkomst** met een selectievakje "Ik heb de huurovereenkomst gelezen en ga ermee akkoord.". Een boeking zonder vinkje wordt geweigerd, zowel in de browser als op de server. Zie [Boekingsformulier](../03-features-usage/shortcodes/booking-form.md).
- Als je de tekst wijzigt, wordt een klant van wie de pagina vóór de wijziging al open stond of in de cache stond, gevraagd de pagina opnieuw te laden en de nieuwe tekst te bekijken.
- Op het bewerkscherm van de boeking toont het vak **Klantaccount** "Huurovereenkomst: Geaccepteerd" met de datum en de versie. Een boeking die je handmatig hebt ingevoerd toont "Geen acceptatie (boeking door beheerder)".
- De acceptatie wordt opgenomen in de export van persoonsgegevens (als "Huurovereenkomst geaccepteerd").
- De overeenkomst wordt niet getoond bij transferboekingen.
- Sinds 6.6.0 wordt de tekst die de klant heeft geaccepteerd bij het maken van de boeking als document verzegeld, zodat je de huurder later een exacte kopie kunt geven. Als het verzegelen mislukt, worden de boeking en de betaling toch afgerond en biedt het vak **Documenten** van de boeking een knop om het achteraf te verzegelen. Zie [Huurdocumenten](../03-features-usage/rental-documents.md).

---

## 🧾 Melding vooruitbetaling {#-prepayment-notice}

![Instellingen > Boekingsbeheer: Melding vooruitbetaling](/img/docs/screens/settings-prepayment-notice.webp)

Vertelt de klant, voordat die een boeking plaatst, welk bedrag hij of zij akkoord gaat vooruit te betalen. Elke bevestiging wordt bij de boeking opgeslagen. Standaard uit, zodat een site die wordt bijgewerkt haar afrekenpagina behoudt zoals die was. Sinds 6.6.0.

- **Melding over vooruitbetaling tonen:** Toont de melding boven de knop die de boeking bij het afrekenen bevestigt, en op de betaalpagina wanneer een boeking later wordt betaald. De melding wordt niet getoond wanneer het restbedrag wordt betaald.
- **Hoe het wordt bevestigd:** **Getoond als tekst** (de klant leest het alleen) of **De klant vinkt een vak aan** (een boeking kan pas worden geplaatst als het vak is aangevinkt).
- **Meldingstekst:** Laat leeg om de standaardzin te gebruiken. `{prepayment_amount}` wordt vervangen door het bedrag dat verschuldigd is bij het plaatsen van de boeking (de aanbetaling, wanneer er een aanbetaling wordt geïnd).

Elke weergave wordt bij de boeking opgeslagen: waar de melding werd getoond, de tekst, het bedrag, de bevestiging en of de pagina de melding echt heeft weergegeven. Als je thema de melding van de afreken- of betaalpagina verwijdert, staat er in het record "niet geverifieerd". Zie [Betalingen](./payments.md) en het vak **Documenten** bij de boeking in [Huurdocumenten](../03-features-usage/rental-documents.md).

---

## 🏢 Bedrijfsgegevens en boekingsrecords

![Instellingen > Boekingsbeheer: Bedrijfsgegevens en boekingsrecords](/img/docs/screens/settings-business-details.webp)

Het verhuurbedrijf zoals boekingsdocumenten het vermelden, en hoe lang die documenten worden bewaard. Sinds 6.6.0. Alles hier begint leeg of uitgeschakeld, dus een update verandert niets totdat je het invult.

- **Officiële bedrijfsnaam:** De geregistreerde naam van het bedrijf dat de voertuigen verhuurt.
- **Bedrijfsadres:** Meerdere regels zijn toegestaan.
- **Btw-nummer**, **KvK-nummer**, **Telefoonnummer bedrijf**, **E-mailadres bedrijf**.
- **Contact bij pech en ongevallen:** Wie de huurder belt na pech of een ongeval, bijvoorbeeld een telefoonnummer dat dag en nacht bereikbaar is.
- **Boekingsdocumenten bewaren (jaren):** Van 0 tot 10. De standaardwaarde, **0**, schakelt de bewaarvergrendeling uit. Boven 0 kan een boeking met documenten gedurende dit aantal jaren niet worden verwijderd of geanonimiseerd. Een lager getal verkort de datum die al voor bestaande documenten is ingesteld niet. Hoe de vergrendeling werkt en hoe een beheerder deze opheft, staat beschreven in [Huurdocumenten](../03-features-usage/rental-documents.md).
- **Landprofiel:** Verschijnt alleen wanneer een plugin een profiel registreert. Het voegt de documentvelden van een land toe en toont de instellingen die het voorstelt; er verandert niets totdat je ze toepast. Als de plugin van een profiel dat je hebt geselecteerd wordt uitgeschakeld, blijft de keuze staan en toont deze "(plugin niet actief)".

---

## 💡 Technische opmerkingen

:::important Afhankelijkheid van cron
De functies "Automatisch annuleren" en "Herinneringsmails" vereisen dat het WordPress Cron-systeem actief is. Je kunt deze taken volgen via het tabblad **Instellingen > Cronjob-monitor**.
:::

---

### Samenvatting van de sectie
- Gebruik **Tijdbeheer** om betalings- en annuleringsregels duidelijk te maken.
- Gebruik **Buffertijd** om tijd te geven voor operationele voorbereiding.
- Gebruik **Automatische meldingen** om de communicatie tussen klanten en beheerders te automatiseren.

### Wijzigingslog
| Datum | Versie | Opmerking |
| :--- | :--- | :--- |
| 02.01.2027 | 6.10.0 | Bankoverschrijvingen krijgen 24 uur bij een eerste installatie; de tijd eindigt uiterlijk bij het ophalen. |
| 14.12.2026 | 6.6.0 | Melding vooruitbetaling, Bedrijfsgegevens en boekingsrecords (met de bewaartermijn) en Betaalvenster bankoverschrijving toegevoegd; de geaccepteerde overeenkomst wordt verzegeld; de betalingstermijn accepteert geen 0 meer. |
| 03.12.2026 | 6.5.2 | Standaard aantal huurdagen blijft binnen het minimum en maximum; klanten die per bankoverschrijving betalen zien het tijdstip waarvoor ze moeten betalen zolang automatisch annuleren aan staat. |
| 02.12.2026 | 6.5.1 | Standaard aantal huurdagen stelt ook de zoekbalk en de boekingskaart op de voertuigpagina in. |
| 01.12.2026 | 6.5.0 | Instelling Resterende betaling toegevoegd. |
| 18.11.2026 | 6.4.0 | Sectie Huurovereenkomst toegevoegd. |
| 23.04.2026 | 4.27.2 | Engelse vertaling toegevoegd. |
| 19.03.2026 | 4.21.2 | Documentatie van Boekingsbeheer bijgewerkt op basis van een schermafbeelding van het paneel en code-analyse. |
