---
id: rental-documents
title: "Huurdocumenten"
sidebar_label: "Huurdocumenten"
sidebar_position: 6.5
slug: /features-usage/rental-documents
---

![Versie](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Documentatie](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Bijgewerkt](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Sinds 6.6.0
Huurdocumenten zijn nieuw in 6.6.0. Alles hier staat standaard uit of is leeg; bijwerken verandert niets totdat je het inschakelt.
:::

:::caution Disclaimer
MHM Rentiva is software. Het registreert en verstrekt documenten, maar je wettelijke verplichtingen blijven de jouwe. Laat de tekst van de overeenkomst en de meldingen die je gebruikt door je advocaat controleren.
:::

MHM Rentiva kan een verzegeld document bijhouden van wat de klant is verteld en wat hij heeft geaccepteerd, en van de staat waarin het voertuig is overgedragen en ingeleverd. Je werkt met deze documenten op het boekingsscherm, in twee vakken: **Documenten** en **Overdracht en inleveren**.

Stel eerst je bedrijfsgegevens en de bewaartermijn in: zie [Boekingsinstellingen](../02-core-configuration/booking-settings.md), sectie **Bedrijfsgegevens en boekingsdocumenten**. De documenten vermelden je bedrijf met die gegevens. Voor de Turkse huurregelgeving van 2027, zie [Turkse huurregelgeving 2027](../02-core-configuration/tr-kiralama-yonetmeligi-2027.md).

## Wat wordt opgeslagen

Een document wordt **verzegeld** wanneer het wordt gemaakt: de inhoud wordt vastgelegd en krijgt een vingerafdruk, zodat het achteraf niet kan worden gewijzigd. Een correctie overschrijft nooit een document; er wordt een nieuwe versie geopend en de eerdere versie blijft bewaard.

| Document | Wanneer het wordt gemaakt |
| :--- | :--- |
| **Melding vooruitbetaling** | Elke keer dat de melding bij het afrekenen wordt getoond (wanneer de melding vooruitbetaling is ingeschakeld). Het document bewaart de tekstversie, het bedrag, de modus, of de klant het vakje heeft aangevinkt en of de pagina de melding echt heeft getoond. |
| **Huurovereenkomst** | Wanneer de klant de tekst van de overeenkomst bij het afrekenen accepteert (**Huurovereenkomst vereisen** ingeschakeld). De tekst die de klant heeft geaccepteerd wordt verzegeld samen met het bedrijf, de huurder, het voertuig, de data, de ophaal- en inleverlocaties, de extra diensten, de totalen en de annuleringsvoorwaarden. |
| **Overdrachtsverslag voertuig** | Wanneer je het verstrekt vanuit **Overdracht en inleveren**. |
| **Inleververslag voertuig** | Wanneer je het verstrekt vanuit **Overdracht en inleveren**. |

:::note Niet-opgeslagen boekingen
Een boeking die nog niet is opgeslagen heeft geen documenten. Het vak **Documenten** toont "Sla de boeking eerst op: documenten worden verstrekt voor een opgeslagen boeking." Sla de boeking op en verstrek daarna de documenten.
:::

## Het vak Documenten

![Het vak Documenten bij een boeking: melding vooruitbetaling, huurovereenkomst, overdrachtsverslag voertuig en de rij Bewaring](/img/docs/screens/booking-documents-box.webp)

Het vak **Documenten** staat in de zijkolom van het boekingsscherm. Het toont:

- **Melding vooruitbetaling:** elke weergave, met de tekstversie en of de melding op de betaalpagina is getoond ("Getoond op de betaalpagina") of is bevestigd zonder dat de pagina is geverifieerd ("Bevestigd; weergave op de pagina is niet geverifieerd"). De pagina wordt niet geverifieerd wanneer je thema de hook voor de afrekenmelding verwijdert.
- **Huurovereenkomst:** de versie, wanneer de klant deze heeft geaccepteerd, of deze online is geaccepteerd ("Online geaccepteerd") of op papier is ondertekend, de afleverstatus, de vingerafdruk en de rij **Bewaring**.
- **Overdrachts- en inleverdocumenten,** met hun versies en afleverstatus.

### De overeenkomst verzegelen

De geaccepteerde tekst van de overeenkomst wordt automatisch verzegeld wanneer de boeking wordt gemaakt. Als het verzegelen mislukt, wordt de betaling toch afgerond en toont het vak een knop **Verzegelen**; klik erop om de tekst die de klant heeft geaccepteerd te verzegelen. Een boeking zonder acceptatiedocument (de overeenkomst was uitgeschakeld, of een medewerker heeft de boeking ingevoerd) heeft geen kopie om te geven, en het vak vermeldt waarom.

### De kopie aan de huurder geven

- **Kopie geven** stuurt de verzegelde overeenkomst per e-mail naar de huurder (e-mailsjabloon **Kopie huurovereenkomst (klant)**).
- **Afdrukken** opent een afdrukweergave. Klik na het overhandigen op **Markeren als overhandigd** om dit vast te leggen.
- Een boeking zonder e-mailadres kan alleen op papier worden gegeven.
- Als het voertuig, de data of het totaal zijn gewijzigd nadat de huurder heeft geaccepteerd, bevat de kopie een addendum, **Wijzigingen na acceptatie**, met beide waarden. Dezelfde wijziging wordt één keer toegevoegd.

Elke aflevering wordt vastgelegd: "Verzonden per e-mail", "Op papier overhandigd", of dat de e-mail niet kon worden verzonden.

- Als het voertuig, de data of het totaal zijn gewijzigd nadat de huurder heeft geaccepteerd en de lijst met wijzigingen nog niet is opgeslagen, wordt deze niet meer vanzelf opgeslagen wanneer je **Afdrukken** opent. De pagina waarschuwt "Overhandig deze kopie niet" en biedt **Opslaan en printen** aan, waarmee de lijst wordt opgeslagen en de overeenkomst opnieuw wordt geopend met de lijst erin.
- Een papieren kopie wordt alleen bevestigd (**De afgedrukte overeenkomst en het verslag markeren als overhandigd** in het vak **Overdracht en inleveren**, **Markeren als overhandigd** in het vak **Documenten**) zolang de lijst met wijzigingen is opgeslagen en de kopie na de laatste wijziging is afgedrukt. Anders krijg je de melding om Afdrukken te openen, **Opslaan en printen** te kiezen, die kopie te overhandigen en daarna te bevestigen; als de kopie vóór de wijziging is afgedrukt, druk je deze opnieuw af. Een kopie die per e-mail wordt verzonden slaat de lijst zelf op, zoals voorheen.
- Een boeking in de prullenbak krijgt geen ophaal- of inleverdocument, geen kopie van de overeenkomst en geen afleverregistratie. Zet de boeking eerst terug; daarna kan deze weer worden bewerkt.

### Testmodus

Wanneer de e-mailtestmodus aan staat (zie [E-mailconfiguratie](../02-core-configuration/email-configuration.md)), gaat een kopie die vanuit het vak wordt verzonden alleen naar je testadres. Het vak toont "Verzonden in testmodus — niet bij de huurder aangekomen". Een kopie die in testmodus is verzonden telt niet als gegeven: wanneer je de testmodus uitschakelt, krijgt de huurder alsnog een echte kopie. Een overdracht die in testmodus is gedaan laat een notitie achter in de boekingsgeschiedenis.

## Het vak Overdracht en inleveren

![Het tabblad Overdracht van het vak Overdracht en inleveren, voordat het document is verstrekt](/img/docs/screens/booking-handover-form.webp)

![Het tabblad Inleveren, met de waarden bij overdracht naast de waarden bij inleveren](/img/docs/screens/booking-return-tab.webp)

Het vak **Overdracht en inleveren** heeft de tabbladen **Overdracht** en **Inleveren**. Het werkt zonder dat je de boeking opnieuw hoeft op te slaan, en elk tabblad toont hoe de huurder het document zal ontvangen.

**Overdrachtsdocument.** Voer de tijd en plaats in, de kilometerstand, het brandstof- of laadniveau, schade en gebreken die het voertuig al heeft, de controle van de uitrusting (een niet-aangevinkt item wordt als ontbrekend vastgelegd), de bestuurders (naam en of het rijbewijs is gezien en past bij het voertuig; rijbewijsnummers worden niet vastgelegd), de medewerker en een notitie. Met één actie krijgt de huurder eerst de kopie van de overeenkomst en daarna het document. Als de boeking geen acceptatiedocument heeft, geef je een reden op om door te gaan en die wordt op het document vermeld. Je kunt bij het verstrekken ook de boekingsstatus op 'in behandeling' zetten. Notities over schade en gebreken kunnen uit meerdere regels bestaan: regeleinden blijven behouden in het document en op de afgedrukte kopie ("Plek op het voertuig" blijft één regel).

**Inleverdocument.** Dit toont de waarden van de overdracht naast de waarden bij inleveren. Schade van de overdracht wordt overgenomen als "bij overdracht", en nieuwe schade wordt toegevoegd. Een **Contactloos inleveren (de huurder heeft het voertuig achtergelaten)** legt vast wanneer de huurder het voertuig heeft achtergelaten; als het document niet per e-mail wordt verzonden, waarschuwt het vak je. Je kunt voorwerpen vastleggen die in het voertuig zijn gevonden en de boeking op voltooid zetten. Een inleverdocument vereist een overdrachtsdocument dat de huurder heeft ontvangen; zonder dat document geef je een reden op en die wordt op het document vermeld.

**Aflevering.** Kies e-mail, een afgedrukte kopie of beide. Bij de afgedrukte variant worden de overeenkomst, het addendum en het document op één pagina afgedrukt, en **De afgedrukte overeenkomst en het verslag markeren als overhandigd** legt ze samen vast. Totdat de aflevering is bevestigd, toont het vak "Vergrendeld, nog niet aan de huurder gegeven", met **Per e-mail verzenden** en **Afdrukken**.

**Correcties.** Een document dat is gegeven kan niet worden bewerkt. **Correctie maken (opent versie N)** opent een nieuwe versie; de redenen van de eerdere versie worden overgenomen, en de eerdere versie blijft geldig totdat de nieuwe is verstrekt. Een geannuleerde of terugbetaalde boeking kan geen nieuw document krijgen.

De e-mailsjablonen zijn **Overdrachtsrapport voertuig (klant)** en **Registratie inlevering voertuig (klant)**; ze bevatten het bezwaarkanaal dat je als contact voor pech en ongevallen hebt ingesteld.

Op smalle schermen lopen de snelkoppelingen voor het brandstofniveau (kwart, half, driekwart en vol) samen door naar de volgende regel (sinds 6.6.1).

## Voertuigen van aanbieders (Pro)

Wanneer een voertuig van een aanbieder van **MHM Rentiva Pro** is, zijn de bedrijfsgegevens op de documenten nog steeds die van de site zelf. De documenten plaatsen het siteblok onder het kopje **Bemiddelingsplatform** en voegen een regel **Voertuigeigenaar** toe met de gegevens van de aanbieder: de naam van de rekeninghouder (of de weergavenaam), de plaats, en het belastingkantoor en het 10-cijferige belastingnummer. Een 11-cijferig nummer is een persoonlijk identificatienummer en komt nooit in het document van de huurder. De gegevens zijn een eigen verklaring van de aanbieder en worden niet geverifieerd; de rekeninghouder is het betalingsveld, dus de getoonde naam is de naam die de aanbieder heeft ingevoerd. De regel wordt vastgelegd wanneer het document wordt verzegeld.

In het vak **Documenten** zien medewerkers een melding: "Dit voertuig is van een aanbieder. De bedrijfsgegevens op de documenten zijn die van de site zelf." Sites zonder aanbieders zien geen verandering. Dit blijft werken nadat een licentie is verlopen.

## Bewaarvergrendeling

Met **Boekingsdocumenten bewaren (jaren)** boven 0 wordt een boeking die is doorgegaan volledig bewaard totdat de door jou ingestelde bewaartermijn afloopt. Een boeking is doorgegaan wanneer de huurder een document heeft gekregen, of wanneer deze is betaald en daarna bevestigd, in behandeling of voltooid is.

**Wat de vergrendeling doet:**

- De boeking kan niet naar de prullenbak worden verplaatst of worden verwijderd; de links voor prullenbak en verwijderen worden niet getoond.
- Een verzoek om persoonsgegevens te wissen anonimiseert de boeking niet. Het verzoek wordt afgesloten met de melding dat de boeking tot een bepaalde datum wordt bewaard; dien het verzoek na die datum opnieuw in.
- De bulkacties **Naar prullenbak verplaatsen**, **Permanent verwijderen** en **Prullenbak legen** slaan vergrendelde boekingen over en een melding geeft aan hoeveel er zijn bewaard: "N boekingen bewaard totdat de door jou ingestelde bewaartermijn afloopt (vroegste: datum)".
- De e-maillogitems van de boeking worden ook bewaard (zie [Privacy en persoonsgegevens](./privacy-personal-data.md)).

**Wanneer de vergrendeling begint en eindigt.** De termijn telt vanaf het laatste document, of vanaf het moment dat de boeking voor het eerst in aanmerking kwam (voor een boeking die al vóór de update bestond: vanaf het einde van de huur). Het verlagen van het aantal jaren verkort een bestaande datum niet; het verhogen verlengt deze vanaf het laatste document. Eenmaal gestart blijft de vergrendeling bestaan, ook als de status of betaling later wordt teruggedraaid.

**De rij Bewaring.** Het vak **Documenten** toont de datum: "bewaard tot" de datum. Dit wordt alleen getoond zolang de boeking vergrendeld is; een niet-vergrendelde boeking toont geen "bewaard"-datum.

### Ontgrendelen met een reden

Een beheerder kan op **Bewaarvergrendeling opheffen** klikken, de **Reden** invullen en bevestigen met **Vergrendeling opheffen**. Gebruik dit alleen wanneer de documenten niet langer bewaard hoeven te worden, bijvoorbeeld door een beslissing van een rechter of instantie, of wanneer een boeking per vergissing als betaald is gemarkeerd. Het opheffen wordt vastgelegd met je naam, het tijdstip en de reden, en er wordt een notitie aan de boekingsgeschiedenis toegevoegd. Het kan niet worden gedaan terwijl de huur loopt; doe het nadat het voertuig is ingeleverd. Als later een nieuw document wordt verzegeld, komt de vergrendeling terug.

:::caution De plugin verwijderen
Als je MHM Rentiva verwijdert met **ALLE GEGEVENS WISSEN BIJ DEÏNSTALLATIE** ingeschakeld, worden de boekingen die nog binnen de door jou ingestelde bewaartermijn vallen samen met hun documenten bewaard. Het deïnstallatierapport vertelt je hoeveel. De overige gegevens worden zoals gebruikelijk verwijderd. Zie [Onderhoud](../02-core-configuration/maintenance.md).
:::

Het openen van de afdrukpagina van een overeenkomst brengt een opgeheven vergrendeling niet terug; alleen opslaan doet dat. Wanneer het opslaan van de lijst met wijzigingen de vergrendeling zou terugbrengen, vermeldt de tekst boven de knop **Opslaan en printen** dat (sinds 6.6.1).

## Boekingen waarvan de persoonsgegevens zijn gewist

Wanneer de persoonsgegevens van een boeking zijn gewist, hebben de vakken geen knoppen en tonen ze: "De persoonsgegevens van deze boeking zijn gewist; er kan geen nieuw document worden verstrekt." Als er op dat moment een kopie werd verzonden en het wissen eerst plaatsvond, wordt de e-mail verzonden maar wordt er geen aflevering vastgelegd, en een melding vermeldt dat. Een wisverzoek dat binnenkomt terwijl een document wordt verzonden, houdt de boeking ongeveer twee minuten vast ("Dit verzoek wordt nog verwerkt. Probeer het over een paar seconden opnieuw.") en wordt daarna opnieuw uitgevoerd.

### Samenvatting van de sectie
- Documenten worden gemaakt vanuit het boekingsscherm (**Documenten**, **Overdracht en inleveren**); een verzegeld document wordt nooit bewerkt, alleen gecorrigeerd met een nieuwe versie.
- Geef elk document per e-mail of op papier; testmodus telt nooit als gegeven.
- Met **Boekingsdocumenten bewaren (jaren)** boven 0 kunnen boekingen die zijn doorgegaan niet worden verwijderd of geanonimiseerd totdat de door jou ingestelde bewaartermijn afloopt. Hef de vergrendeling op met een reden als het moet.
- Niet-opgeslagen boekingen en boekingen waarvan de persoonsgegevens zijn gewist krijgen geen nieuwe documenten.

### Wijzigingslog
| Datum | Versie | Opmerking |
| :--- | :--- | :--- |
| 15.12.2026 | 6.6.2 | Notities over schade en gebreken in de overdrachts- en inleverdocumenten kunnen uit meerdere regels bestaan. |
| 15.12.2026 | 6.6.1 | De afdrukpagina van een overeenkomst slaat niets op en brengt een opgeheven bewaarvergrendeling niet terug; **Opslaan en printen** slaat de lijst met wijzigingen op; een papieren kopie wordt alleen bevestigd met de actuele wijzigingen; een boeking in de prullenbak krijgt geen document of afleverregistratie; brandstofsnelkoppelingen lopen op smalle schermen samen door. |
| 14.12.2026 | 6.6.0 / Pro 6.8.0 | Pagina aangemaakt: vak Documenten, overdrachts- en inleverdocumenten, voertuigen van aanbieders, bewaarvergrendeling. |
