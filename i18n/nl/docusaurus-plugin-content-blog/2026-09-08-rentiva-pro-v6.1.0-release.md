---
slug: rentiva-pro-v6.1.0-release
title: "MHM Rentiva Pro 6.1.0 — Een verwijderknop die alleen een klant kan indrukken"
authors: [maxhandmade]
tags: [release, rentiva, pro, privacy, gdpr, security, money]
date: 2026-09-08T02:00
---

Deze release draait vooral om één vraag: wat gebeurt er als een account wordt verwijderd? Het antwoord was in 6.0.0 op drie afzonderlijke plekken slechter dan het had moeten zijn — en op een van die plekken werden de berichten van een klant vernietigd op sites die de compliancefunctie nooit hadden gekocht. **Werk eerst MHM Rentiva bij naar 6.1.4 en daarna Pro.** Er is deze keer geen datamigratie en er zijn geen hooks hernoemd.

<!--truncate-->

## De selfservice-verwijderknop was voor iedereen actief

De AVG-tools van Pro plaatsen een knop 'mijn gegevens verwijderen' in het accountgedeelte van de klant. De enige voorwaarde was dat je ingelogd was, verder niets.

Elke ingelogde gebruiker kwam erbij — een redacteur, een winkelmanager, **een beheerder**. Wie DELETE typte en bevestigde, startte de accountverwijdering van WordPress voor het eigen account van de huidige sessie. Alles wat dat account had gemaakt, verdween mee, en bijlagen gaan niet naar de prullenbak tenzij een site dat expliciet inschakelt, dus de geüploade bestanden werden direct vernietigd in plaats van dat ze te herstellen waren. Elk ander contenttype dat het account had gemaakt — waaronder Elementor-templates — werd op dezelfde manier verwijderd.

De handler weigert nu elk account dat niet uitsluitend de klantrol heeft. Een beheerder die op de knop drukt, krijgt te horen dat het account niet via selfservice kan worden gewist.

## Een beveiliging tegen gegevensverlies die achter de verkeerde licentie zat

Pro houdt aanbieders, uitbetalingen en berichten buiten een accountverwijdering. Die bescherming was gekoppeld binnen de functie AVG-tools — maar het contenttype dat ze het meest beschermt, **berichten**, wordt geregistreerd door een andere licentiefunctie.

Een site met een licentie voor berichten maar *niet* voor AVG-tools registreerde dus het contenttype voor berichten zonder enige beveiliging te koppelen. Een bericht heeft een auteur en is geen bericht of pagina in WordPress-zin, waardoor WordPress het direct verwijdert in plaats van het naar de prullenbak te verplaatsen. Als je die klant verwijderde via het klantenscherm van de gratis plugin, werd de helft van de klant in elk gesprek waaraan die had deelgenomen vernietigd, zonder dat er iets in de prullenbak stond om te herstellen. De antwoorden van de andere partij bleven achter in een thread die niet meer als gesprek te lezen is.

De beveiliging wordt nu gekoppeld zodra Pro laadt, ongeacht wat de licentie zegt. Het is een schild tegen gegevensverlies, geen functie — het moet ook verwijderingen afdekken die Pro niet zelf start.

## De bewaaropschoning vroeg niet van wie het account was

Pro kan gegevens van inactieve klanten verwijderen na een bewaartermijn. In 6.0.0 stelde de query die de accounts selecteerde drie vragen: is dit account lang genoeg inactief, is het lang genoeg geleden geregistreerd, en heeft het geen boekingen? Er werd niet gevraagd **van wie het account was**, en er zat ook nergens in de lus een rolcontrole.

Een inactief account zonder boeking kwam daardoor in aanmerking, wat het ook was: een aanbieder, een winkelmanager, een beheerder.

De query filtert nu op dezelfde manier, en een tweede ronde houdt alleen accounts over waarvan de rollen uitsluitend uit de klantrol bestaan. Bij twijfel wordt er niet verwijderd, en dat is de juiste richting voor code die als taak heeft gegevens te vernietigen.

Nog drie dingen in hetzelfde subsysteem:

- **De bewaartermijn kan niet korter zijn dan een jaar.** Elke kleinere waarde, ingesteld of doorgegeven, wordt verhoogd naar 365 dagen en de vervanging wordt in het logboek vastgelegd.
- **Geplande verwijdering verwijdert nu echt.** De accountverwijderingsfunctie van WordPress staat in een bestand dat alleen in de beheeromgeving wordt geladen en dat een geplande uitvoering nooit laadt. Op het cron-pad deed de verwijderstap dus helemaal niets, zonder melding. Gemeten in een echte cron-context: de functie ontbrak vóór de fix en was er daarna wel.
- **Het e-mailadres van de gewiste klant maakt niet langer deel uit van wat de opschoning logt.** Alleen het account-id wordt vastgelegd. En twee veiligheidswaarschuwingen — waaronder de waarschuwing die afgaat wanneer een account niet kon worden verwijderd en in plaats daarvan werd geanonimiseerd — werden geschreven op een niveau dat de standaardconfiguratie weggooit. Het zijn nu fouten, dus ze worden daadwerkelijk vastgelegd.

## Op een multisite-netwerk mislukt verwijdering nu eerlijk

WordPress kan een account niet vanuit één afzonderlijke site uit een netwerk verwijderen — de verwijderaanroep haalt de gebruiker alleen van die ene site, en het account en het adres blijven in het hele netwerk bestaan.

Het verzoek werd beantwoord alsof het was uitgevoerd. Nu wordt het geweigerd, met een foutmelding dat accountverwijdering op deze installatie niet beschikbaar is.

Dit is een gedragswijziging: wie vroeger 'Gegevensverwijdering voltooid' zag, ziet nu een foutmelding. De foutmelding is het eerlijke antwoord. Ook vroeger werd er niets verwijderd.

**Eén ding is niet veranderd en is goed om te weten:** wanneer een klant zichzelf wist, gaan de eigen boekingen mee met het account. De klant is het onderwerp van het verzoek, dus die boekingen worden verwijderd in plaats van bewaard — definitief, niet naar de prullenbak. De beveiliging hierboven dekt aanbieders, uitbetalingen en berichten af, niet de eigen boekingen van de aanvrager. In 6.1.0 is hier geen instelling per site voor. Een versie die de boeking anonimiseert in plaats van verwijdert, is de volgende stap in dit werk.

## Eén bron voor de valuta

Tien plekken in Pro bepaalden zelf de valuta wanneer WooCommerce niet beschikbaar was — en waren het onderling oneens. Zes zeiden TRY en één zei USD; het symbool werd twee keer als het lira-teken en één keer als het dollarteken geschreven.

Dit zijn fallbacks, dus ze worden juist uitgevoerd wanneer de situatie waartegen ze beschermen zich voordoet: een geplande uitvoering, een gedeactiveerde winkel, een betalingscallback die binnenkomt voordat WooCommerce is opgestart. In dat venster kon één uitbetaling als USD worden vastgelegd, terwijl de CSV-export, de boetepost in het grootboek, de webhook-callback en het afgedrukte overzicht voor hetzelfde geld allemaal TRY vermeldden.

Alle tien raadplegen nu dezelfde helper, die WooCommerce gebruikt als het actief is en anders de eigen valuta-instelling van de plugin. De audit vóór de release vond daarna nog vijf plekken van hetzelfde type — het analysepaneel voor aanbieders, de eigen fallback voor ontbrekende valuta van het afgedrukte overzicht, de grootboekpost voor het terugdraaien van een boete, de e-mail 'overzicht gereed' en de prijshint op het voertuigformulier voor aanbieders — en ook die gebruiken nu de helper.

Onderweg zijn twee geldbugs opgelost, en beide hebben een aanbieder bereikt:

- **Een boete die per e-mail naar een aanbieder werd gestuurd, leek op een tegoed.** Waar WooCommerce niet beschikbaar was, formatteerde de melding het bedrag zelf en nam de absolute waarde. Boetes worden als negatieve bedragen opgeslagen, dus de aanbieder kreeg de hoogte van de inhouding zonder minteken — dezelfde tekst die een betaling oplevert.
- **Het afgedrukte uitbetalingsoverzicht kon er een factor duizend naast zitten.** De bedragen komen uit opgeslagen gegevens, en een waarde die al als `1.234.567,89` was geformatteerd, werd direct naar een getal omgezet, wat `1.234` oplevert — zonder melding, op het document dat een aanbieder bewaart.

## Vier snelkoppelingen staan weer op het dashboard

Rapporten, Aanbieders, Berichten en Export verdwenen op 8 augustus van het dashboard door de WordPress.org-scheiding van de gratis plugin, en niets kon ze terugzetten totdat de gratis plugin daar een aansluitpunt voor opende. De pagina's bleven al die tijd in het beheermenu staan; alleen hun snelkoppelingen waren weg.

Elke snelkoppeling wordt per licentiefunctie toegevoegd, dus een licentie die een scherm niet kan openen, krijgt er ook geen link naartoe, en een installatie zonder licentie voegt er helemaal geen toe. Transfer zit er bewust niet bij — dat leidt naar locaties en routes, die je één keer instelt en daarna met rust laat.

Dit is ook de reden dat **Pro nu MHM Rentiva 6.1.4 of nieuwer vereist**, tijdens de audit vóór de release verhoogd van 6.1.3: de snelkoppelingen koppelen aan een filter dat de gratis plugin pas in 6.1.4 opent. Op een site met 6.1.3 zou de combinatie zijn geaccepteerd en zouden de snelkoppelingen gewoon nooit zijn verschenen, zonder enige uitleg waarom. Als Pro een oudere gratis plugin vindt, schakelt het zichzelf uit met een melding en raakt het geen gegevens aan.

## Verder in deze release

Het monitoringsubsysteem is verwijderd — een berichtenlogger, een monitoringmanager en een prestatiemonitor, ongeveer 1.400 regels die door geen enkel codepad bereikt konden worden. De gedeelde MHM-interfacebibliotheek is van 0.4 naar 0.9.4 gegaan, gelijk met de gratis plugin.

---

De volledige changelog wordt in beide talen met de plugin meegeleverd.
