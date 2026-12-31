---
id: vendor-management
title: "Aanbiedersecosysteem (Aanbiedersbeheer)"
sidebar_label: "Aanbiedersbeheer"
sidebar_position: 1
---

![Versie](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Bijgewerkt](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Pro-functie
Deze pagina beschrijft een functie van de add-on **MHM Rentiva Pro**. Deze maakt geen deel uit van de gratis
Lite-editie op WordPress.org en vereist dat Pro naast Lite is geïnstalleerd, plus een geldige licentie.
Zie [Edities — Lite vs Pro](/docs/) voor de volledige verdeling, of koop Pro op [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Doel
MHM Rentiva kan één verhuursite omvormen tot een marktplaats met meerdere aanbieders. Deze pagina legt de marktplaats van beide kanten uit: wat een aanbieder ziet in het **aanbiederspaneel**, en wat jij als beheerder doet op het scherm **Aanbiedersbeheer**.
:::

# 🤝 Aanbiedersbeheer

Aanbiedersbeheer vind je onder **MHM Rentiva > Aanbiedersbeheer**. De pagina is een single-page app (React): de tabbladen hieronder laden zonder dat de hele pagina opnieuw wordt geladen.

---

## 🏗️ 1. Aanbiedersrol & autorisatie

### Rol `rentiva_vendor`
Elke goedgekeurde aanbieder krijgt deze rol, die de volgende rechten met zich meebrengt:
- `edit_posts`: kan eigen voertuigen toevoegen.
- `upload_files`: kan voertuigafbeeldingen uploaden.
- `read`: kan het aanbiederspaneel openen.

### Statussen van aanbieders
Een aanbiedersaccount heeft een van deze statussen:

| Status | Wat het betekent |
| :--- | :--- |
| **Actief** | Normaal. Het paneel is open en de advertenties staan online. |
| **Geschorst** | Door jou ingesteld. Advertenties zijn verborgen, klanten kunnen de aanbieder niet schrijven en het paneel toont een korte melding in plaats van de onderdelen. |
| **Geannuleerd en geblokkeerd** | Door jou ingesteld met **Intrekken en blokkeren**. De aanbiedersrol is verdwenen en het account kan zich niet opnieuw aanmelden. Het account blijft een klantaccount. |
| **Ingetrokken, blokkering opgeheven** | Een geblokkeerd account waarvan je de blokkade hebt opgeheven. Het mag zich opnieuw aanmelden; de rol komt niet vanzelf terug. |

### 🛡️ Afdwinging van eigendom (`VendorOwnershipEnforcer`)
Aanbieders kunnen niet bij elkaars voertuigen of boekingen:
- Een aanbieder kan alleen voertuigen bewerken die van hem zijn.
- De voertuiglijst in wp-admin wordt gefilterd op de eigen records van de aanbieder.
- In de mediabibliotheek ziet een aanbieder alleen de bestanden die hij zelf heeft geüpload.

---

## 📋 2. Aanmeldingen

Gegevens van aanvragers worden opgeslagen als `mhmrentiva_vendor_app`-records: `Pending` → `Approved` / `Rejected`. Het formulier, de documenten en de overeenkomst worden beschreven in [Onboarding van aanbieders](/docs/vendor/onboarding).

Tabblad **Aanvragen in afwachting**: open een aanmelding om deze te lezen, bekijk de documenten (elke keer openen wordt vastgelegd) en keur de aanmelding goed of wijs haar af. Bij goedkeuring krijgt de gebruiker de rol `rentiva_vendor`, worden de aanmeldingsgegevens naar het profiel van de gebruiker gekopieerd en wordt een welkomstmail verstuurd. Goedkeuring geeft de aanbieder ook een openbaar profieladres, zodat de kaart in de gids naar zijn pagina linkt. Een aanbieder die je hebt goedgekeurd of opnieuw geactiveerd, behoudt de aanbiedersrol wanneer een beheerder zijn gebruikersprofiel opslaat.

---

## 🖥️ Het aanbiederspaneel (wat de aanbieder ziet) {#vendor-panel}

Het aanbiederspaneel is de pagina met de naam **Aanbiederspaneel**. MHM Rentiva maakt deze zelf aan; het adres is standaard `/satici-panel/`. Een aanbieder komt er via het tabblad **Aanbiederspaneel** in Mijn account. Bezoekers die niet zijn ingelogd, worden naar de inlogpagina gestuurd, en een ingelogde klant die geen aanbieder is, wordt naar het aanmeldformulier gestuurd (of naar Mijn account zolang aanmeldingen gesloten zijn). Een aanbieder van wie de aanmelding nog in afwachting is, of van wie het account geschorst is, ziet een korte melding in plaats van de onderdelen. Jij kunt als beheerder het paneel ook openen; het toont dan geen aanbiedersgegevens en meldt dat ook.

### Indeling
- **Bovenste regel:** de naam van de aanbieder en een samenvatting zoals `★ 4.8 · 214 reviews · 38 listings · 31 active` (of *Nog geen beoordelingen*).
- **Knoppen:** **+ Nieuwe advertentie** en **Uitloggen**.
- **Menu:** een rij tabbladen boven de inhoud, zoals in Mijn account. Tabbladen die niet passen, verschuiven naar **Meer**; op een telefoon scrolt de rij zijwaarts.
- **Paginatitel:** de naam van het getoonde onderdeel.

### Onderdelen

| Tabblad | Wat het toont |
| :--- | :--- |
| **Paneel** (titel **Overzicht**) | De nieuwste ongelezen **sitewaarschuwing**, daarna kaarten: **Actieve advertenties**, **Boekingen, afgelopen 30 dagen**, **Inkomsten, afgelopen 30 dagen**, **Beschikbaar saldo** (met **Uitbetaling aanvragen**) en de **Vertrouwensscore** (met **Wat beïnvloedt de score?**). Daaronder: een lijst **Te doen** (verborgen als die leeg is) en de **Recente boekingen** met **Alle boekingen**. |
| **Mijn advertenties** | Eén rij per advertentie, 50 per pagina. |
| **Boekingen** | Alle boekingen op de voertuigen van de aanbieder. |
| **Inkomsten & uitbetalingen** | Saldokaarten, uitbetalingsaanvraag, uitbetalingsgeschiedenis en rekeningmutaties. |
| **Beoordelingen** | De gemiddelde waardering en elke beoordeling die de voertuigen van de aanbieder hebben gekregen. |
| **Vertrouwensscore** | Hoe de score wordt berekend, de Badge geverifieerde aanbieder, sitewaarschuwingen, de regels en de geschiedenis. |
| **Berichten** | Gesprekken met klanten en met de site (alleen getoond als berichten onder de licentie vallen). |
| **Mijn profiel** | Openbare profielgegevens en de uitbetalingsrekening. |

De getallen naast een tabbladnaam zijn het aantal advertenties (**Mijn advertenties**), de vertrouwensscore (**Vertrouwensscore**) en de gesprekken die op de aanbieder wachten (**Berichten**).

#### Overzicht: te doen
De lijst **Te doen** bevat maximaal vijf items, de dringendste eerst: een advertentie die verlopen is en nog verlengd kan worden (**Verlengen**), een advertentie die **Verloopt binnenkort**, **Advertentiekosten verschuldigd** (**Betaling voltooien**), een reden voor een sanctie die **In beoordeling** is, een klant die **Wacht op je antwoord** (**Beantwoorden**), en een nieuw antwoord van het sitebeheer.

![Aanbiederspaneel, Overzicht](/img/docs/screens/vendor-panel-overview.webp)

*Aanbiederspaneel > Overzicht: kaarten, takenlijst en recente boekingen*

#### Mijn advertenties
Kolommen: **Voertuig** (naam, kenteken en bouwjaar), **Categorie**, **Dagprijs**, **Termijn**, **Status**, **Acties**. De kolom **Termijn** toont hoe lang de advertentie nog loopt, in de kleur die bij de urgentie hoort.

| Status van advertentie | Knoppen |
| :--- | :--- |
| Actief | **Pauzeren**, **Intrekken**, **Een probleem melden** |
| Gepauzeerd | **Hervatten**, **Intrekken** |
| Verlopen | **Verlengen** (binnen de verlengingsperiode; daarna wordt de advertentie automatisch ingetrokken) |
| Ingetrokken | **Opnieuw plaatsen** (na de wachtperiode; een opnieuw geplaatste advertentie wordt opnieuw beoordeeld) |
| Wacht op betaling | **Betaling voltooien** (de plaatsingskosten zijn nog niet betaald) |
| Afgewezen | De reden die jij hebt opgegeven |

De categorie, prijs en foto's van een advertentie kunnen niet vanuit het paneel worden bewerkt; de aanbieder gebruikt **Een probleem melden** om je om een wijziging te vragen.

**Intrekken** en **Pauzeren** openen een venster dat eerst de kosten toont: het aantal intrekkingen in de afgelopen 12 maanden, de boete, de vertrouwensscore voor en na, en de wachtperiode voordat de advertentie opnieuw geplaatst kan worden. De reden is optioneel. Laat het veld leeg om door te gaan en de boete te accepteren, of schrijf minstens 20 tekens om bezwaar te maken: de boete wacht dan op jouw beslissing. Pauzeren kost vertrouwenspunten maar geen geld; het venster en de advertentierij tonen hoeveel pauzes er deze maand nog over zijn.

![Aanbiederspaneel, Mijn advertenties](/img/docs/screens/vendor-panel-listings.webp)

*Aanbiederspaneel > Mijn advertenties: de advertentietabel met Pauzeren, Intrekken en Een probleem melden*

![Venster Voertuig intrekken](/img/docs/screens/vendor-panel-withdraw.webp)

*Het venster Voertuig intrekken: intrekkingen in de afgelopen 12 maanden, boete, vertrouwensscore en opnieuw plaatsen*

#### Nieuwe advertentie
**+ Nieuwe advertentie** opent het advertentieformulier binnen het paneel (het tabblad **Mijn advertenties** blijft gemarkeerd). Hetzelfde formulier is ook beschikbaar op een eigen pagina met de shortcode `[rentiva_vehicle_submit]`: zie [Voertuigen indienen als aanbieder](../03-features-usage/shortcodes/vehicle-submit.md). Op een telefoon opent het formulier zonder de bovenste regel en het menu, met een link **Mijn advertenties** om terug te gaan.

#### Boekingen
Tabbladen **Alles**, **Aankomend**, **Verstreken** en **Geannuleerd**, elk met een aantal, 20 boekingen per pagina. Kolommen: **Nr.**, **Voertuig**, **Klant**, **Datums**, **Totaal**, **Status**, **Acties** (**Details** en **Een probleem melden**). Een betaalde bestelling bevestigt de boeking vanzelf, dus de aanbieder hoeft niets goed te keuren. Een aanbieder kan de boeking van een klant niet annuleren; als een boeking niet kan worden nagekomen, schrijft de aanbieder je via **Een probleem melden**.

De pagina **Details** toont het reserveringsnummer, het type dienst, het voertuig, ophalen en inleveren, het totaal, de **Betalingsstatus** en de klant. Het klantblok toont altijd de naam. Het telefoonnummer en de plaats en het land verschijnen zodra de boeking is bevestigd (tot dan staat er *Zichtbaar zodra de boeking is bevestigd*); het e-mailadres wordt nooit getoond. Bij transferboekingen komen de route, passagiers en bagage erbij.

Wanneer het restbedrag van de boeking online wordt betaald (altijd het geval bij een voertuig van een aanbieder, zie [Commissie en het restbedrag](#commission-and-the-remainder)), toont een regel **Restbedrag** hoe het ervoor staat:

| Regel | Betekenis |
| :--- | :--- |
| *Restbedrag verschuldigd uiterlijk (datum en tijd)* | De klant heeft nog tot dat moment. |
| *Bankoverschrijving voor het restbedrag in afwachting — termijn verstreken (de site beslist)* | Er wordt een bankoverschrijving verwacht en de termijn is verstreken; jij beslist. |
| *In de wacht — de site beslist* | Je hebt de boeking in de wacht gezet, of de records ervan kunnen niet automatisch worden gelezen. |
| *Onbetaalde schuld* | De huur is begonnen of afgelopen en het restbedrag is nog steeds niet betaald. |
| *Betaald* | Er hoeft niets meer betaald te worden. |

Bij een boeking waarvan het restbedrag bij het ophalen wordt betaald, toont de pagina in plaats daarvan **Te betalen bij ophalen**.

#### Inkomsten & uitbetalingen
- **Saldokaarten:** **Beschikbaar saldo**, **In afwachting (vrijgave)** en **Totaal uitbetaald**. Een commissie in afwachting wordt 7 dagen na de betaling vrijgegeven ("Vrijgegeven 7 dagen na betaling."), niet wanneer de huur afloopt. Een negatief saldo wordt op de kaart toegelicht: terugbetalingen of boetes waren hoger dan de vrijgegeven inkomsten, en de volgende inkomsten vullen het tekort aan voordat er een uitbetaling kan worden aangevraagd. Bedragen in een andere valuta worden apart vermeld en vallen niet onder uitbetalingsaanvragen.
- **Een uitbetaling aanvragen:** de aanbieder voert een bedrag in. Het formulier toont het minimale uitbetalingsbedrag, de gemaskeerde IBAN waarnaar de betaling gaat en een link **IBAN wijzigen**. Als er geen bruikbare IBAN is, of het saldo onder het minimum ligt, wordt het formulier vervangen door de reden. Zolang een aanvraag openstaat, vervangt de kaart **Uitbetalingsaanvraag in afwachting** het formulier: een aanbieder kan maar één openstaande aanvraag tegelijk hebben.
- **Je uitbetalingsaanvragen:** aanvraag, laatste wijziging, bedrag, status en **Kwitantie**, met jouw reden voor afwijzing als een aanvraag is afgewezen. Een kwitantie is geen factuur.
- **Accountmutaties:** 20 per pagina, met datum, omschrijving (bestelling, voertuig, soort), **Bruto**, **Commissie**, **Netto** en status. Een creditering waarvan de bestelling niet langer betaald is, wordt getoond als **In de wacht** (zie [Commissie en het restbedrag](#commission-and-the-remainder)). De kolom **Status** wordt in de taal van de site getoond.

#### Vertrouwensscore
De score loopt van 0 tot 100 en wordt elke dag opnieuw berekend. De pagina toont de **Badge geverifieerde aanbieder** (met elke voorwaarde gemarkeerd als *voldaan* of *nog niet voldaan*), een tabel die de score regel voor regel uitlegt, de **Sitewaarschuwingen** die meetellen, de regels voor pauzeren, intrekken en annuleren, en de **Geschiedenis van score en boetes**. In de geschiedenis heeft een opgelegde boete een knop **Bezwaar maken tegen de sanctie**; een openstaand bezwaar toont de status ervan. **Schrijf de beheerder** opent een vrij bericht aan jou.

#### Mijn profiel
- **Getoond in het overzicht en op je profiel:** profielfoto (JPG of PNG, maximaal 2 MB), openbaar profieladres (een oud adres verwijst door naar het nieuwe; een adres dat een andere aanbieder heeft opgegeven, kan niet worden overgenomen), telefoonnummer (niet getoond op het openbare profiel), plaats (nieuwe advertenties nemen hun plaats hiervan over) en **Over**. **Mijn profiel bekijken** opent de openbare pagina.
- **Uitbetalingsrekening:** de gemaskeerde IBAN. Om deze te wijzigen voert de aanbieder de nieuwe IBAN in, ontvangt hij per e-mail een 6-cijferige code (15 minuten geldig, eenmalig te gebruiken) en verstuurt hij de aanvraag; jij keurt die goed onder **IBAN-aanvragen**. Tot die tijd gaan uitbetalingen naar de geregistreerde IBAN. Een aanbieder zonder geregistreerde IBAN voert de eerste op dezelfde manier in. Als het e-mailadres van het account in de afgelopen 72 uur is gewijzigd, wordt geen wijzigingsaanvraag geaccepteerd.

#### Sitewaarschuwingen in het paneel
Wanneer je een aanbieder waarschuwt (zie hieronder), toont het **Overzicht** helemaal bovenaan een kader: de reden, de datum, een link naar het gesprek, jouw notitie, de afgetrokken vertrouwenspunten en hoe dicht het account bij schorsing is. **Ik heb het gelezen** sluit het kader en **Schrijf naar het sitebeheer** opent een bericht aan jou; meer ongelezen waarschuwingen worden geteld. De pagina **Vertrouwensscore** vermeldt elke meetellende waarschuwing onder **Sitewaarschuwingen**. Jouw naam wordt nooit getoond. Een ingetrokken of verlopen waarschuwing wordt niet aan de aanbieder getoond.

#### Berichten
Het tabblad **Berichten** toont de gesprekken van de aanbieder in twee kolommen op een breed scherm (de lijst en het gesprek), en één tegelijk op een telefoon. Filters: **Wacht op antwoord**, **Alles** en **Sitebeheer**. Het getal naast het tabblad en de items in **Te doen** tellen de gesprekken die op de aanbieder wachten. Na minstens 3 antwoorden staat er op de pagina *Je antwoordt meestal binnen (tijd)*, en wordt de aanbieder eraan herinnerd dat een vraag die 24 uur onbeantwoord blijft, aan het sitebeheer wordt gemeld. **Schrijf naar het sitebeheer** start een gesprek met jou. Voordat een boeking is bevestigd, worden telefoonnummers, e-mailadressen en links in het bericht van een klant verborgen. De kant van de klant en je eigen scherm Berichten worden beschreven in [Berichten](../03-features-usage/messages.md).

![Aanbiederspaneel, Berichten](/img/docs/screens/vendor-panel-messages.webp)

*Aanbiederspaneel > Berichten: een vraag van een klant die wacht op antwoord, met het antwoordvak*

#### E-mail aan de aanbieder over boekingen
Een aanbieder ontvangt een e-mail wanneer er een boeking op een van zijn voertuigen wordt gemaakt en wanneer de status daarvan wijzigt (sjablonen **Nieuwe reservering (aanbieder)** en **Reserveringsstatus gewijzigd (aanbieder)**). De e-mail bevat de naam van de klant, het reserveringsnummer, de datums, het totaal in de winkelvaluta en de **Betalingsstatus** zoals de boekingslijst die noemt. De e-mail bevat nooit het e-mailadres of telefoonnummer van de klant of een reden voor annulering. Er wordt niets verstuurd voor de eigen voertuigen van de site, en ook niet aan een geschorste of geblokkeerde aanbieder. De knop opent het tabblad **Boekingen**.

---

## 🛠️ Het scherm Aanbiedersbeheer (wat jij doet) {#vendor-management-screen}

Tabbladen: **Actieve aanbieders**, **Aanvragen in afwachting**, **IBAN-aanvragen**, **Commissie** en **Geblokkeerd**, met tellers op de tabbladen die op jou wachten. De links **Uitbetalingsaanvragen** en **Instellingen aanbieders** staan in de paginakop.

### Actieve aanbieders
Een doorzoekbare tabel (filter op status: **Actief**, **Geschorst**, **Ingetrokken, blokkering opgeheven** of iedereen) met plaats, aantal voertuigen, commissiepercentage en waardering. **Details** opent de pagina van de aanbieder.

De pagina van de aanbieder toont:
- **Kerncijfers:** beschikbaar saldo, betaalde boekingen, terugbetalingen en de vertrouwensscore.
- **Commissie:** het geldende percentage en de bron daarvan, en het veld **Percentage aanbieder** (zie [Commissiepercentages](/docs/vendor/commission-rates)).
- **Status:** de status, **Aanbieder schorsen** / **Aanbieder heractiveren** en **Aanbieder waarschuwen**.
- **Contact** en **Plaats van dienstverlening** (je kunt de plaats wijzigen), **Betalings- en belastinggegevens** (de IBAN is gemaskeerd; **Tonen** maakt hem zichtbaar en het bekijken wordt vastgelegd; **IBAN resetten** verwijdert hem zodat de aanbieder een nieuwe invoert).
- **Aanmelding:** datums, wie heeft goedgekeurd, de acceptatie van de overeenkomst en de **Documenten** (elke keer openen wordt vastgelegd). **Overeenkomst geaccepteerd** toont het tijdstip in de tijdzone van de site.
- **Waarschuwingen**, **Betrouwbaarheid en sanctiegeschiedenis**, **Uitbetalingsgeschiedenis** en de lijst **Voertuigen**.

### Schorsen en heractiveren
**Aanbieder schorsen** werkt alleen bij een actieve aanbieder, en **Aanbieder heractiveren** alleen bij een geschorste; elk ander verzoek wordt geweigerd. Schorsen neemt de aanbiedersrol af, zet de gepubliceerde voertuigen en voertuigen in afwachting van de aanbieder op concept (zodat ze van de site verdwijnen), voorkomt dat klanten de aanbieder schrijven en stuurt de aanbieder een e-mail. **Aanbieder heractiveren** geeft de rol terug en zet de voertuigen in beoordeling: ze gaan weer live zodra jij ze goedkeurt.

### Een aanbieder waarschuwen
**Aanbieder waarschuwen** staat op de pagina van de aanbieder en, bij een gesprek met een aanbieder, op het scherm **Berichten**. Het venster biedt een reden (*De klant buiten de site om leiden*, *Contactgegevens delen*, *Grof of respectloos taalgebruik*, *Misleidende informatie* of *Overig*), een notitie aan de aanbieder (maximaal 500 tekens) en, vanuit een gesprek, **Ook de melding van de klant sluiten**. Alleen de aanbieder ziet een waarschuwing: in het paneel en per e-mail (sjabloon **Waarschuwing van de site (aanbieder)**).

Een waarschuwing telt een aantal maanden mee voor de vertrouwensscore en voor schorsing, en blijft daarna als vervaagde rij in het dossier staan. Een per vergissing gegeven waarschuwing kun je **Intrekken**; de punten komen dan terug. Wanneer het aantal meetellende waarschuwingen de drempel bereikt, stelt de pagina voor de aanbieder te schorsen; er gebeurt niets vanzelf. De drie getallen staan onder **Instellingen > Marktplaats voor aanbieders > Gewichten vertrouwensscore**:

| Instelling | Standaard |
| :--- | :--- |
| Aftrekpunten per sitewaarschuwing | 10 |
| Maanden dat een waarschuwing meetelt | 12 |
| Waarschuwingen voordat schorsing wordt voorgesteld | 3 |

### Voor ontwikkelaars: waarschuwingen
- REST (namespace `mhm-rentiva/v1`, alleen beheerders): `GET` en `POST /vendors/vendors/{id}/warnings` tonen de lijst en geven een waarschuwing; `POST /vendors/vendors/{id}/warnings/{warning_id}/revoke` trekt er een in.
- Action `mhmrentiva_vendor_warned( int $vendor_id, array $warning )` wordt uitgevoerd nadat een waarschuwing is opgeslagen (de e-mail aan de aanbieder luistert ernaar).

### Intrekken en uitsluiten
Onderaan de pagina van de aanbieder beëindigt **Intrekken en blokkeren…** de relatie met de aanbieder. Je geeft een reden op (deze wordt bewaard en per e-mail naar de aanbieder gestuurd) en vinkt *Ik begrijp dat dit niet ongedaan kan worden gemaakt* aan. Daarna:
- wordt de aanbiedersrol verwijderd en sluit het paneel;
- verdwijnen de advertenties van de site;
- worden openstaande gesprekken gesloten en blijven ze bewaard;
- gaat het volledige resterende saldo naar één uitbetalingsaanvraag (geen minimumbedrag);
- krijgt de aanbieder één e-mail (**Aanbiedersstatus ingetrokken (aanbieder)**);
- kunnen het account en het e-mailadres zich nooit meer aanmelden, totdat jij de blokkade opheft.

Boekingen die al gemaakt zijn, gaan door; die handel je af met de klanten. Het account blijft een klantaccount en kan nog steeds huren. De pagina van een geblokkeerd account toont een kaart **Resterend saldo** (**Uitbetaling van het resterende saldo aanvragen** als die niet werd geopend) en een kaart **Bankgegevens**: een geannuleerd account kan zijn eigen IBAN niet invoeren, dus voer jij daar de IBAN en de rekeninghouder in (versleuteld opgeslagen; de aanbieder krijgt een e-mail met de laatste vier cijfers).

### Geblokkeerd
Het tabblad **Geblokkeerd** toont geblokkeerde accounts: account, e-mail, datum, reden, aantal waarschuwingen en saldo. **Blokkering opheffen** laat het account zich opnieuw aanmelden; het geeft de aanbiedersrol, de advertenties of de gesprekken niet terug, en het opheffen blijft vastgelegd.

### IBAN-aanvragen en Commissie
**IBAN-aanvragen** toont de IBAN-wijzigingen die aanbieders hebben aangevraagd (huidige IBAN gemaskeerd, aangevraagde IBAN); keur elke wijziging goed of wijs haar af. Een rij toont de datum waarop het e-mailadres van de aanbieder voor het laatst is gewijzigd; als de aanvraag veranderde terwijl jij aan het beslissen was, wordt de beslissing geweigerd en beslis je opnieuw. Het tabblad **Commissie** bevat het algemene percentage en de volumestaffels: zie [Commissiepercentages](/docs/vendor/commission-rates).

### Voertuigen van aanbieders op boekingsdocumenten {#vendor-documents}

Sinds MHM Rentiva Pro 6.8.0 (vereist MHM Rentiva 6.6.0 of nieuwer). De bedrijfsgegevens op de documenten van een boeking zijn die van de site zelf (**Instellingen > Boekingsbeheer**). Bij een voertuig dat van een aanbieder is, is dat maar de halve waarheid: de site heeft de huur bemiddeld en de aanbieder verhuurt het voertuig. Dus bij een boeking van een voertuig van een aanbieder:

- **Melding voor medewerkers.** In het kader **Documenten** van de boeking zie je "Dit voertuig is van een aanbieder. De bedrijfsgegevens op de documenten zijn die van de site zelf."
- **Kop.** De huurovereenkomst en de overdrachts- en inleverrapporten geven jouw blok de kop "Bemiddelingsplatform".
- **Voertuigeigenaar.** De documenten krijgen een regel **Voertuigeigenaar** met de gegevens van de aanbieder, vastgelegd op het moment dat het document wordt verzegeld, zodat elk exemplaar (e-mail, afdruk, export van persoonsgegevens) ze bevat: de naam van de rekeninghouder (de weergavenaam als die er niet is), de plaats, en het belastingkantoor met een 10-cijferig belastingnummer. Een 11-cijferig nummer is een persoonlijk identificatienummer en wordt nooit afgedrukt. Elk gegeven is één regel platte tekst van maximaal 120 tekens.

De gegevens komen uit het profiel van de aanbieder en zijn de eigen verklaring van de aanbieder; de site controleert ze niet. De naam van de rekeninghouder is een uitbetalingsveld, dus als een aanbieder daar de naam van iemand anders heeft ingevoerd, wordt die naam afgedrukt. Controleer de gegevens in het profiel van de aanbieder voordat je documenten van een nieuwe aanbieder uitgeeft. Dit werkt ook als de Pro-licentie is verlopen, zodat een voertuig van een aanbieder nooit overkomt als een voertuig dat de site zelf verhuurt. Een site zonder aanbieders merkt geen verschil. Zie [Huurdocumenten](../03-features-usage/rental-documents.md).

### Gerelateerde schermen
- **MHM Rentiva > Uitbetalingsaanvragen**: uitbetalingen goedkeuren en afwijzen, zie [Uitbetalingsaanvragen](/docs/vendor/payout-requests).
- **MHM Rentiva > Meldingen van aanbieders**: wat aanbieders melden of aanvechten, zie [Meldingen van aanbieders](../03-features-usage/vendor-reports.md).
- **MHM Rentiva > Instellingen > Marktplaats voor aanbieders**: uitbetalingen (**Alle uitbetalingen aan aanbieders bevriezen**, **Minimaal uitbetalingsbedrag**), regels voor advertenties en intrekking, gewichten van de vertrouwensscore, **Plaatsingskosten**, **Aanbiedersovereenkomst** en **Uitbetalingsoverzicht**.

:::note Versleutelingssleutel voor IBAN's en identiteitsdocumenten
IBAN's en identiteitsdocumenten worden versleuteld opgeslagen. Voor de sterkste bescherming voeg je een eigen sleutel toe aan `wp-config.php`. Zolang er geen is ingesteld, toont de pagina Aanbiedersbeheer een melding met een kant-en-klare regel; kopieer die regel eenmalig naar `wp-config.php` boven "That's all, stop editing!". Verwijder hem daarna niet: gegevens die ermee zijn opgeslagen, kunnen zonder de sleutel niet worden gelezen, en een andere of ontbrekende sleutel maakt ze onleesbaar. Verplaats de regel samen met de WordPress-sleutels wanneer je de site verhuist. **Begrepen, niet meer tonen** verbergt de melding voor jou; het advies blijft staan onder **Gereedschap > Sitestatus**. Zie [Beveiliging & privacy](/docs/vendor/security-privacy).
:::

---

## 🚐 5. Transferlocaties en -routes voor aanbieders (v4.23.0)

Aanbieders kunnen locaties en routes kiezen voor transferdiensten.

### Filteren op plaats
In het voertuigformulier voor aanbieders (`[rentiva_vehicle_submit]`) worden alleen de **locaties** en **routes** in de plaats van het profiel van de aanbieder getoond. De plaats van de aanbieder komt uit **Mijn profiel**, en de server beperkt ook de plaats, locatie en route van een advertentie daartoe.

### Prijzen per route
- De aanbieder kiest de routes die hij wil bedienen.
- Per route voert hij zijn eigen prijs in, binnen het minimum en maximum dat jij hebt ingesteld.
- Capaciteitsgegevens (passagiers, bagage) worden op voertuigniveau vastgelegd.

### Beheerweergave
In het bewerkscherm van het voertuig worden de plaats van de aanbieder en de door hem gekozen locaties en routes getoond.

---

## 🔄 Beheer van de levenscyclus van voertuigen (v4.24.0) {#-vehicle-lifecycle-management-v4240}

| Functie | Detail |
|---------|-------|
| **Statussen** | Actief / Gepauzeerd / Ingetrokken / Verlopen / Wacht op beoordeling |
| **Advertentieperiode** | In te stellen onder **Instellingen > Marktplaats voor aanbieders > Instellingen advertenties & looptijd**, door de aanbieder te verlengen |
| **Boete voor intrekking** | Oplopend: 1e, 2e en 3e en volgende intrekking binnen een voortschrijdende periode, als percentage van de gemiddelde maandomzet van de aanbieder (standaard 10%, 25%, 50%), onder **Instellingen boete bij intrekking** |
| **Betrouwbaarheidsscore** | Prestatiewaardering van 0–100 |
| **Pauzeren** | Beperkt per maand en per pauze; kost vertrouwenspunten, geen geld |
| **Wachtperiode** | Na een intrekking wacht de aanbieder voordat hij opnieuw plaatst; een opnieuw geplaatste advertentie wordt opnieuw beoordeeld |

De aanbieder ziet dit allemaal in **Mijn advertenties** en **Vertrouwensscore**, zoals hierboven beschreven.

---

## 💰 Systeem voor betaalde advertenties (v4.24.1) {#-paid-listing-system-v4241}

Aanbieders kan worden gevraagd via WooCommerce te betalen om een voertuigadvertentie te publiceren. Je kunt dit in- of uitschakelen.

### Beheerinstellingen (Instellingen → Marktplaats voor aanbieders → Plaatsingskosten)

| Instelling | Type | Standaard | Beschrijving |
|------|-----|-----------|----------|
| Plaatsingskosten inschakelen | Selectievakje | Uit | Het systeem voor betaalde advertenties in-/uitschakelen |
| Kostenmodel | Keuzelijst | Eenmalig | `one_time` of `per_period` (elke advertentieperiode) |
| Bedrag plaatsingskosten | Getal | 0 | Bedrag van de kosten in de winkelvaluta |

### Betalingsflow

```mermaid
graph TD
    A[Vendor: Add / Renew / Relist Vehicle] --> B{Listing Fee Enabled?}
    B -- No --> C[Existing free flow]
    B -- Yes --> D[Vehicle saved as draft]
    D --> E[Listing fee product added to WC cart]
    E --> F[Redirect to WC checkout]
    F --> G{Payment completed?}
    G -- Yes --> H[Vehicle: Pending Review / Renewed]
    G -- No --> I[Vehicle remains draft, vendor can retry]
```

In het paneel toont een onbetaalde advertentie **Wacht op betaling** met een knop **Betaling voltooien**, en de lijst **Te doen** in het Overzicht herinnert de aanbieder eraan.

### Triggerpunten

| Actie | Gratis flow | Betaalde flow |
|-------|---------------|-------------|
| **Nieuw voertuig** | Formulier → Wacht op beoordeling | Formulier → Concept → WC-betaling → Wacht op beoordeling |
| **Verlenging** (verlopen) | AJAX → Verlenging via levenscyclus | AJAX → WC-betaling → Verlenging via levenscyclus |
| **Opnieuw plaatsen** (ingetrokken) | AJAX → Opnieuw plaatsen via levenscyclus | AJAX → WC-betaling → Opnieuw plaatsen via levenscyclus |

### WooCommerce-product

- **Type:** `WC_Product_Simple` (virtueel, verborgen)
- **SKU:** `mhm-rentiva-listing-fee`
- **Zichtbaarheid:** verborgen in de winkel (niet getoond in winkel-/zoekresultaten)
- **Prijs:** dynamisch uitgelezen uit de beheerinstellingen
- **Winkelwagen-meta:** `_mhmrentiva_listing_vehicle_id`, `_mhmrentiva_listing_action` (new/renew/relist)
- **Automatisch aanmaken:** wordt automatisch aangemaakt wanneer de functie voor het eerst wordt ingeschakeld

### Overgangsregel

- Bestaande actieve voertuigen worden niet beïnvloed wanneer de functie wordt ingeschakeld
- Een verlengingsbetaling is vereist wanneer de advertentieperiode verloopt
- Er worden geen kosten met terugwerkende kracht in rekening gebracht

### Relatie met commissie

De plaatsingskosten en de commissie staan **los van elkaar:**
- De aanbieder betaalt plaatsingskosten (vooraf, per advertentie)
- De aanbieder betaalt commissie (percentage, per boeking)
- Er is geen korting of verrekening tussen de twee

### Technische klasse

**`ListingFeeManager`** (`src/Admin/Vehicle/ListingFeeManager.php`):
- `is_enabled()` — controleert of de functie actief is
- `requires_payment(string $action)` — bepaalt of betaling vereist is voor de opgegeven actie
- `get_or_create_product()` — maakt het WC-product aan of retourneert het bestaande
- `add_to_cart(int $vehicle_id, string $action)` — voegt toe aan de winkelwagen en retourneert de betalings-URL
- `on_order_completed()` — publiceert het voertuig wanneer de bestelling is afgerond

---

## 💵 Commissie en het restbedrag {#commission-and-the-remainder}

Deze regels gelden voor voertuigen die van een aanbieder zijn. De eigen voertuigen van de site volgen de Lite-instelling **Resterende betaling** en registreren geen commissie.

- **Het restbedrag wordt altijd online betaald.** Bij een voertuig van een aanbieder betaalt de klant de rest van een aanbetalingsboeking via een betaallink voordat de gratis annulering afloopt. De Lite-instelling **Instellingen > Boeking > Resterende betaling** geldt alleen voor de eigen voertuigen van de site. Een transfer van een aanbieder die te laat wordt geboekt om een aanbetaling te innen, wordt volledig betaald. Een onbetaald restbedrag op de uiterste datum annuleert de boeking zonder terugbetaling, zoals Lite beschrijft.
- **Voor elke betaalde bestelling van een boeking wordt commissie geregistreerd:** de aanbetaling, het restbedrag en elke prijswijziging, elk als eigen creditering, op het moment dat de bestelling **In behandeling** is. Rembours wordt geregistreerd wanneer de bestelling **Afgerond** is; als je zo'n bestelling van Afgerond terugzet naar **In behandeling**, wordt de commissie ervan vastgehouden (de betaling geldt als nog niet ontvangen) en zegt een bestellingsnotitie dat je die pas vrijgeeft zodra de betaling is ontvangen. Door de bestelling opnieuw af te ronden, wordt de commissie vrijgegeven.
- **Als een bestelling niet langer betaald is** (geannuleerd, in de wacht, in afwachting of mislukt) zonder volledige terugbetaling, wordt de commissie ervan **vastgehouden**: die verdwijnt uit het saldo van de aanbieder, de cijfers in afwachting en de uitbetalingen, en wordt getoond als **In de wacht** in de rekeningmutaties van de aanbieder. Een beheerdersmelding noemt de bestelling en biedt **Commissie vrijgeven**, **Bestelling terugbetalen** (in WooCommerce) of **Bestelling openen**. Een volledige terugbetaling heft het vasthouden vanzelf op. Een boeking die online is betaald samen met andere artikelen in één bestelling kan niet worden gecrediteerd; de melding biedt dan **Afsluiten zonder commissie**.
- **Een boeking waarvoor geld is vastgelegd, kan niet worden verplaatst tussen de eigen voertuigen van de site en de voertuigen van een aanbieder, of naar het voertuig van een andere aanbieder.** Ze kan wel naar andere voertuigen van dezelfde aanbieder worden verplaatst en behoudt dan haar voorwaarden.
- **Commissie wordt geregistreerd terwijl de licentie verlopen is.** Zolang Pro actief is, worden crediteringen, terugbetalingen en vastgehouden bedragen geregistreerd, ook als de licentie verlopen is of wordt verlengd, zodat de inkomsten van een aanbieder compleet zijn wanneer de licentie terugkomt. Uitbetalingen (uitbetalingsaanvragen, overzichten, vrijgave van saldo, het aanbiederspaneel) vereisen nog steeds de licentie. Een voertuig van een aanbieder blijft het restbedrag online innen. Bestellingen die zijn betaald terwijl Pro gedeactiveerd is, worden niet geregistreerd.

Zie [Uitbetalingen & grootboek](/docs/vendor/payouts-ledger) en [Commissiepercentages](/docs/vendor/commission-rates) voor de cijfers.

---

## 🔗 WooCommerce Mijn account — tabblad Aanbiederspaneel {#my-account-vendor-panel-tab}

Een aanbieder ziet een tabblad **Aanbiederspaneel** in Mijn account; het opent de pagina van het aanbiederspaneel. Alle anderen zien **Word aanbieder** (de aanmelding), en een aanvrager ziet **Mijn aanmelding als aanbieder**. Het oude adres van het aanbiederspaneel in Mijn account verwijst door naar de paneelpagina.

---

## Samenvatting van dit onderdeel
- Je beheert aanmeldingen, aanbieders, IBAN-wijzigingen, commissie en blokkades op één scherm, **MHM Rentiva > Aanbiedersbeheer**.
- Aanbieders werken in het aanbiederspaneel: overzicht, advertenties, boekingen, inkomsten en uitbetalingen, beoordelingen, vertrouwensscore, berichten en profiel.
- Waarschuwingen, schorsing en **Intrekken en blokkeren** zijn je middelen tegen regelovertredingen; de aanbieder ziet de waarschuwingen in het paneel.
- Commissie wordt per betaalde bestelling geregistreerd en vastgehouden wanneer een bestelling niet langer betaald is.
- Documenten van een voertuig van een aanbieder noemen de site als bemiddelingsplatform en vermelden de aanbieder als voertuigeigenaar.

## Wijzigingslog
| Datum | Versie | Opmerking |
| :--- | :--- | :--- |
| 14.12.2026 | Pro 6.8.0 | Boekingsdocumenten van een voertuig van een aanbieder noemen de site als bemiddelingsplatform en vermelden de gegevens van de aanbieder als voertuigeigenaar. |
| 03.12.2026 | Pro 6.7.2 | Commissie geregistreerd terwijl de licentie verlopen is; rembours dat is teruggezet naar In behandeling wordt vastgehouden; een betaalde boeking blijft bij haar aanbieder; commissie in afwachting wordt 7 dagen na betaling vrijgegeven. |
| 02.12.2026 | Pro 6.7.1 | Goedkeuring geeft het profieladres; de aanbiedersrol blijft behouden bij het opslaan van een profiel; kolom Status en tijdstip van de overeenkomst gelokaliseerd. |
| 01.12.2026 | Pro 6.7.0 | Vernieuwd aanbiederspaneel (overzicht, advertenties, boekingen, inkomsten en uitbetalingen, vertrouwensscore, berichten, profiel), sitewaarschuwingen, Intrekken en uitsluiten en het tabblad Geblokkeerd, regels voor schorsen/heractiveren, restbedrag altijd online bij voertuigen van aanbieders, vastgehouden commissie. |
| 07.05.2026 | 4.43.0 | Actie om schorsing op te heffen. |
| 06.05.2026 | 4.40.0 | Single-page scherm Aanbiedersbeheer in React. |
| 01.04.2026 | 4.24.1 | Systeem voor betaalde advertenties, weergave van resterende tijd, menulink in Mijn account. |
| 29.03.2026 | 4.24.0 | Systeem voor de levenscyclus van voertuigen. |
| 26.03.2026 | 4.23.0 | Beheer van transferlocaties/-routes voor aanbieders en prijzen per route. |
| 19.03.2026 | 4.21.2 | Rollen, afdwinging van eigendom en details over onboarding. |
