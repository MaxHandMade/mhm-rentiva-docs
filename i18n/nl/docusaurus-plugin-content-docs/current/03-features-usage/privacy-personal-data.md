---
id: privacy-personal-data
title: "Privacy en persoonsgegevens"
sidebar_label: "Privacy en persoonsgegevens"
sidebar_position: 17
slug: /features-usage/privacy-personal-data
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-usage_guide-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

MHM Rentiva sluit aan op de eigen hulpmiddelen van WordPress voor persoonsgegevens. Wil een klant weten welke gegevens je over hem bewaart, of vraagt hij je die te wissen, dan handel je het verzoek af via **Gereedschap > Persoonlijke gegevens exporteren** en **Gereedschap > Persoonlijke gegevens wissen**, en MHM Rentiva voegt zijn gegevens aan beide toe. Daarnaast voegt het een kant-en-klare sectie toe aan je privacybeleid-handleiding.

> Onderdelen met **(Pro)** vereisen **MHM Rentiva Pro**. Ze blijven werken nadat een licentie is verlopen, omdat de gegevens en de rechten van de klant daarover blijven bestaan.

---

## Persoonlijke gegevens exporteren

Voer het e-mailadres van de klant in; de export verzamelt het volgende (de eigen hulpmiddelen van WordPress exporteren het WordPress-account en die van WooCommerce de factuurvelden). Berichtgesprekken maken geen deel uit van het inhoudsbestand van **Gereedschap > Exporteren**; ze worden alleen hier geëxporteerd:

| Groep | Wat is inbegrepen |
| :--- | :--- |
| **MHM Rentiva-boekingen** | Elke boeking van de persoon, inclusief gastboekingen (gekoppeld via e-mailadres): nummer, status, voertuig, ophaal- en inleverdatum, naam, e-mail, telefoon, notities, totaal, betaalstatus, annulerings- en terugbetalingsgegevens, link naar en notitie bij het betaalbewijs, de regel **Huurovereenkomst geaccepteerd** (datum en tekstversie) en de geschiedenisnotities van de boeking, inclusief notities van medewerkers. Wie de boeking heeft geannuleerd en het interne actielog worden weggelaten. |
| **MHM Rentiva-contactberichten** | Datum, type, naam, e-mail, telefoon, bedrijf, bericht, toestemming, IP-adres, browser en naam van de bijlage. |
| **MHM Rentiva-boekingsdocumenten** | Elk document van de boekingen van de persoon als eigen regel, bijvoorbeeld "Boekingsdocument: Overdrachtsrapport voertuig (versie 1)": wanneer het werd verzegeld, de vingerafdruk (sha256) en de inhoud, en een afleverregel voor elke manier waarop het is verstrekt (per e-mail verzonden, op papier overhandigd, kon niet worden verzonden, of verzonden in testmodus; het testadres wordt niet vermeld). Als de boeking is ontgrendeld, worden de datum en de reden van de ontgrendeling meegenomen. "Bewaard tot" verschijnt alleen zolang de boeking wordt bewaard; een ontgrendelde boeking toont zo'n datum niet. Medewerkers die een document hebben uitgegeven of overhandigd en extra bestuurders worden niet geëxporteerd. |
| **MHM Rentiva-e-maillog** | Datum en onderwerp van de verzonden e-mails. |
| **MHM Rentiva-accountgegevens** | Telefoon, adres, favoriete voertuigen, voertuigen om te vergelijken, laatste login en activiteit, en de meldingskeuzes (welkomstmail, boekingsmeldingen, marketingmails). |
| **MHM Rentiva Pro-berichten (Pro)** | De berichtgesprekken van de persoon: onderwerp, boekingsnummer en elk bericht, met wie het heeft geschreven (de persoon, de aanbieder of de site), en de melding van de persoon aan de site als die er is. Een gesprek wordt gevonden via het adres van het account, en ook via het laatste adres van een account dat inmiddels is verwijderd. |
| **MHM Rentiva Pro-berichten aan klanten (Pro)** | Wat een aanbieder aan klanten heeft geschreven, met de datum, en de eigen meldingen van de aanbieder aan de site. |
| **MHM Rentiva Pro-aanbiedersgegevens (Pro)** | Aanbiedersprofiel, elke aanvraag, elke uitbetaling (inclusief afgewezen uitbetalingen, met hun status) en de rapporten, pagina voor pagina. De bankrekening (IBAN) verschijnt alleen met de **laatste 4 cijfers**. |
| **MHM Rentiva Pro-waarschuwingen en -blokkering van aanbieders (Pro)** | De waarschuwingen van de site aan een aanbieder (reden, notitie, datum, het gesprek waaruit de waarschuwing voortkwam, wanneer de aanbieder hem las en wanneer hij werd ingetrokken) en het blokkeringsrecord als de aanbieder is opgezegd en geblokkeerd (datum, reden). Nadat een blokkering is opgeheven, wordt het record via het adres gevonden en toont het het adres niet meer leesbaar. |
| **MHM Rentiva Pro-toestemmingsrecords (Pro)** | Wanneer privacytoestemming werd gegeven of ingetrokken. |

---

## Persoonlijke gegevens wissen

Het wissen volgt deze regels:

- **Boekingen:** voltooide, geannuleerde, terugbetaalde en niet-verschenen boekingen worden **geanonimiseerd**: naam, contactgegevens en notities worden verwijderd; de datum, het voertuig en het bedrag blijven bewaard voor je boekhouding, en de kopie op de regel van de gekoppelde WooCommerce-bestelling wordt ook geanonimiseerd. De documenten en afleverrecords van de boeking worden mee verwijderd. Boekingen die in afwachting, bevestigd of lopend zijn, worden **bewaard** en in het resultaat vermeld, omdat je bij een lopende huur nog iemand moet kunnen bereiken. Voer het wissen opnieuw uit zodra ze zijn afgelopen.
- **Boekingen onder de bewaarvergrendeling:** een boeking die volledig wordt bewaard door de bewaartermijn die je hebt ingesteld (zie [Huurdocumenten](./rental-documents.md)), wordt niet geanonimiseerd. Het resultaat meldt "Boeking #N wordt volledig bewaard tot de door jou ingestelde bewaartermijn afloopt (datum). Vraag het na die datum opnieuw aan om de boeking te laten anonimiseren." en het verzoek wordt gesloten. Na die datum, of nadat een beheerder de vergrendeling opheft, anonimiseert een nieuw verzoek de boeking. Documenten zijn verzegelde records, dus het wissen bewerkt nooit een document; het verwijdert ze alleen samen met een geanonimiseerde boeking. Als een boeking niet volledig kan worden geanonimiseerd, meldt het resultaat dat; voer het dan over 15 minuten opnieuw uit.
- **Contactberichten, e-maillog en applicatielog:** verwijderd. De e-maillogitems van een boeking die wordt bewaard, worden ook **bewaard**, en het resultaat meldt "N e-maillogitems worden bewaard tot de bewaartermijn van hun boeking afloopt." Dit geldt voor de documentmails en de gewone bevestigings- en statusmails.
- **Geplande verwerking:** als er aan de boeking wordt gewerkt wanneer het verzoek binnenkomt (bijvoorbeeld als er een document wordt verzonden), wacht de boeking ongeveer twee minuten en wordt het wissen opnieuw uitgevoerd; het resultaat vraagt je het opnieuw te proberen.
- **Accountgegevens:** de accountgegevens van MHM Rentiva worden verwijderd. Het WordPress-gebruikersaccount wordt **niet** verwijderd; verwijder het via **Gebruikers** als dat nodig is. Als de klant een e-mailmelding had **uitgeschakeld**, blijft die keuze bewaard, zodat het verwijderde account niet opnieuw e-mails gaat ontvangen.
- **Gekoppelde WooCommerce-bestellingen** behouden hun factuurgegevens volgens je privacy-instelling in WooCommerce.
- **Berichten (Pro):** de gesprekken van de persoon worden volledig verwijderd, inclusief je antwoorden. Een gesprek met een openstaande melding blijft bestaan totdat je de melding sluit, en het resultaat vermeldt dat. Een gesprek waarvan het eerste bericht of een antwoord bij een boeking hoort die door de ingestelde bewaartermijn wordt bewaard, wordt **niet** verwijderd: het resultaat meldt "N berichtgesprekken worden bewaard tot de bewaartermijn van hun boeking afloopt." (dit is geen fout). Zodra de termijn afloopt of de vergrendeling wordt opgeheven, verwijdert een nieuw verzoek het gesprek. Als de boeking niet kan worden gecontroleerd, wordt het gesprek ook niet verwijderd en meldt het resultaat "de bijbehorende boeking kon niet worden gecontroleerd".
- **Automatisch legen van de prullenbak (Pro):** een berichtgesprek in de prullenbak dat bij een bewaarde boeking hoort, wordt niet verwijderd door het automatisch legen van de prullenbak van WordPress (30 dagen); het blijft in de prullenbak totdat de vergrendeling afloopt. Het handmatig verwijderen met **Permanent verwijderen** is een bewuste actie en wordt niet geblokkeerd.
- **Automatisch opschonen van accounts (Pro):** het opschonen van inactieve klantaccounts slaat een klant over van wie een boeking onder de ingestelde bewaartermijn valt (inclusief boekingen in de prullenbak) of van wie de boekingen niet kunnen worden gelezen. Dat account wordt niet verwijderd en niet geanonimiseerd, ook niet als anonimiseren is ingeschakeld.
- **Berichten aan klanten (Pro):** de gesprekken van een aanbieder blijven bij de klanten, gesloten, zonder de naam en contactgegevens van de aanbieder.
- **Aanbiedersgegevens (Pro):** aanvragen, uitbetalingen, het grootboek en rapporten worden **bewaard** vanwege de wettelijke bewaarplicht, en het resultaat vermeldt dat.
- **Waarschuwingen en blokkering van aanbieders (Pro):** de waarschuwingen worden verwijderd en de vertrouwensscore van de aanbieder wordt opnieuw berekend. Het blokkeringsrecord wordt **bewaard** om misbruik te voorkomen, zodat een geblokkeerd adres niet opnieuw kan aanvragen, en het resultaat vermeldt dat. Als de waarschuwingen op dat moment niet kunnen worden gewist, vraagt het resultaat je het wissen opnieuw uit te voeren.
- **Toestemmingsrecords (Pro):** gewist. Het resultaat herinnert je er ook aan dat kopieën in rapportcaches binnen 24 uur worden vernieuwd.

- **Wat het anonimiseren van een account doet (Pro 6.8.1):** het automatisch opschonen van accounts vervangt de login door `anonymous_<id>`, het e-mailadres door `anonymous_<id>@anonymized.invalid` en de weergavenaam door "Anonymous User". Het wist het profiel (voor- en achternaam, bijnaam, beschrijving, website), het telefoonnummer en adres in MHM Rentiva, de factuur- en verzendvelden en opgeslagen betaalkaarten in WooCommerce, applicatiewachtwoorden, sessies en de permanente winkelwagen, en wijzigt het wachtwoord. Er gaat geen bericht "je e-mailadres is gewijzigd" naar het oude adres. Een keuze "stuur mij geen e-mail" blijft bewaard. Op een multisite wordt alleen een account geanonimiseerd dat uitsluitend bij deze site hoort en geen superbeheerder is.
- **Als een stap mislukt:** als WordPress de update weigert of een stap niet wordt voltooid, wordt het account niet als geanonimiseerd gemarkeerd, vermeldt het foutenlog "User anonymization failed" en probeert de volgende opschoning het opnieuw.
- **Aanbieders:** een geschorst of geblokkeerd aanbiedersaccount (ook als de rol is teruggezet naar klant) wordt door het opschonen niet verwijderd en niet geanonimiseerd; het aanbiedersrecord valt onder de wettelijke bewaarplicht.
- **Bewaarde accounts in het log:** een account dat vanwege de wettelijke bewaarplicht wordt bewaard, wordt gelogd op het standaard logniveau ("User retained…", één keer per dag per gebruiker).

---

## Tekst voor de beleidshandleiding

Onder **Instellingen > Privacy** (de beleidshandleiding) voegt MHM Rentiva twee suggesties toe die je naar je eigen privacybeleid kopieert. Behoud wat voor je site van toepassing is en pas de bewaartermijnen aan:

- **MHM Rentiva:** secties voor **Boekingen**, **Contactformulier**, **E-mails en logs** en **Je account**, plus een herinnering dat databaseback-ups die met de databasehulpmiddelen van MHM Rentiva zijn gemaakt deze gegevens bevatten en niet worden gewijzigd door een wisverzoek: verwijder oude back-ups zelf.
- **Alinea over bewaartermijn:** zolang **Boekingsdocumenten bewaren (jaren)** groter is dan 0, voegt de sectie **Boekingen** een alinea toe: een boeking die is doorgegaan, wordt volledig bewaard tot de bewaartermijn afloopt, en een wisverzoek dat daarvoor wordt ingediend, wordt gesloten met de boeking gemarkeerd als bewaard; vraag het na de termijn opnieuw aan.
- **MHM Rentiva Pro (Pro):** secties voor **Berichten** (inclusief dat een aanbieder de voornaam en initiaal van de klant ziet, en dat contactgegevens verborgen zijn totdat een boeking is bevestigd), **Aanbieders** (inclusief de waarschuwingen en het blokkeringsrecord) en **Toestemming**, plus een herinnering dat rapportcaches tot 24 uur kopieën van klantnamen en e-mailadressen bevatten, dat rapport-CSV-bestanden die in `uploads/mhm-rentiva-exports/` zijn opgeslagen niet automatisch worden verwijderd (verwijder ze wanneer je ze niet meer nodig hebt), en dat het auditlog voor beheerders, dat vastlegt welke medewerker bank- of documentgegevens heeft bekeken, wordt bewaard.

---

## Privacy-instellingen in Mijn account (Pro)

Klanten zien deze in **Mijn account**:

- **Kaart voor privacytoestemming:** zolang de klant geen toestemming heeft gegeven, verschijnt bovenaan het dashboard van Mijn account, binnen de pagina, een kaart met **Accepteren** en **Weigeren**. Het is niet langer een pop-up over andere pagina's.
- Sectie **Privacy-instellingen**: **Gegevensexport aanvragen**, **Gegevenswissing aanvragen** en, alleen nadat de klant toestemming heeft gegeven, **Toestemming intrekken**.

**Gegevensexport aanvragen** en **Gegevenswissing aanvragen** openen een standaard WordPress-verzoek dat de klant per e-mail bevestigt (er kan elke 10 minuten een nieuwe bevestigingsmail worden verzonden). Na bevestiging verwerk je het verzoek via de bovenstaande schermen onder **Gereedschap**. De toestemming die op de kaart wordt getoond, is hetzelfde antwoord dat de toestemmingscontrole van het boekingsformulier leest.

:::info Gewijzigd in 6.4.0
De export en het wissen van persoonsgegevens, de tekst voor de beleidshandleiding en de verzoeken in Mijn account zijn nieuw in 6.4.0. **Toestemming intrekken** verschijnt nu alleen nadat de klant toestemming heeft gegeven, en de toestemmingskaart staat bovenaan het dashboard van Mijn account in plaats van in een venster boven de pagina te openen.
:::

---

### Voorgestelde beleidsalinea

Pas dit aan je site en je bewaartermijn aan:

> Als er een bewaartermijn is ingesteld, wordt een boeking die is doorgegaan (een boeking waarvan je een document hebt ontvangen, of een die is betaald en bevestigd) volledig bewaard tot die termijn afloopt. Een wisverzoek dat daarvoor wordt ingediend, wordt gesloten met de boeking gemarkeerd als bewaard; vraag het na de termijn opnieuw aan om de boeking te laten anonimiseren.

---

## Opschonen van het e-maillog en bewaarde boekingen

Met **Bewaartermijn logs (dagen)** in de e-mailinstellingen verwijdert het e-maillog oude items na het aantal dagen dat je instelt. Die dagelijkse opschoning slaat de items over van een boeking die door de ingestelde bewaartermijn wordt bewaard; ze controleert ze elke 30 dagen opnieuw en verwijdert ze zodra de vergrendeling afloopt. Zie [E-mailconfiguratie](../02-core-configuration/email-configuration.md).

:::info Sinds 6.6.0
De export van boekingsdocumenten, de bewaarvergrendeling bij het wissen en de bewaarde e-maillogitems zijn nieuw in 6.6.0; de bewaarde berichtgesprekken en het opschonen van accounts zijn nieuw in MHM Rentiva Pro 6.8.0.
:::

### Samenvatting van de sectie
- Gebruik **Gereedschap > Persoonlijke gegevens exporteren / wissen**; MHM Rentiva voegt boekingen, contactberichten, het e-maillog, accountgegevens en het applicatielog (alleen wissen) toe. Pro voegt berichten, aanbiedersgegevens, waarschuwingen en blokkeringsrecords van aanbieders en toestemmingsrecords toe.
- Afgesloten boekingen worden geanonimiseerd, lopende boekingen worden bewaard, en dat geldt ook voor boekingen onder de door jou ingestelde bewaartermijn (met hun e-maillogitems en, met Pro, hun berichtgesprekken).
- Kopieer de secties uit de beleidshandleiding naar je privacybeleid.

### Wijzigingslogboek
| Datum | Versie | Opmerking |
| :--- | :--- | :--- |
| 15.12.2026 | Pro 6.8.1 | Het anonimiseren van accounts bij het automatisch opschonen van accounts vervangt de login, het e-mailadres en de weergavenaam en wist de profiel-, MHM Rentiva-, WooCommerce- en opgeslagen-kaartgegevens van het account; een mislukte stap wordt niet als voltooid gemarkeerd en opnieuw geprobeerd; geschorste of geblokkeerde aanbieders worden niet langer verwijderd of geanonimiseerd; bewaarde accounts worden gelogd. |
| 14.12.2026 | 6.6.0 / Pro 6.8.0 | Boekingsdocumenten in de export; het wissen, het opschonen van het e-maillog, berichtgesprekken en het opschonen van accounts houden rekening met de door jou ingestelde bewaartermijn. |
| 01.12.2026 | Pro 6.7.0 | Gesprekken staan niet in het bestand van **Gereedschap > Exporteren** en worden gevonden via het laatste adres van een verwijderd account; exporteurs en wisfuncties voor waarschuwingen van aanbieders, het blokkeringsrecord en berichten aan klanten. |
| 18.11.2026 | 6.4.0 / Pro 6.5.0 | Pagina aangemaakt: export en wissen van persoonsgegevens, tekst voor de beleidshandleiding, privacy-instellingen in Mijn account. |
