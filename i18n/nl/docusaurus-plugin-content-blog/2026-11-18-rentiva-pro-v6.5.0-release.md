---
slug: rentiva-pro-v6.5.0-release
title: "MHM Rentiva Pro 6.5.0 — Commissie naar de juiste aanbieder, privacyverzoeken per e-mail, een werkende aanbiedersovereenkomst en rapporten in de tijdzone van de site"
authors: [maxhandmade]
tags: [release, rentiva, pro, vendor, privacy, security]
date: 2026-11-18T22:30
---

6.5.0 verbetert hoe er wordt omgegaan met geld van aanbieders, annuleringen en persoonsgegevens. De commissie gaat nu naar de aanbieder die eigenaar is van het geboekte voertuig; voorheen kon die naar de klant gaan die de boeking had gemaakt. Een terugbetaling draait alleen een commissie terug die daadwerkelijk is bijgeschreven. Berichten, aanbiedersgegevens en toestemmingsregistraties verschijnen nu in de privacytools van WordPress, en de knoppen "Gegevensexport aanvragen" en "Gegevenswissing aanvragen" in Mijn account starten een privacyverzoek dat per e-mail wordt bevestigd. Als je "Aanbiedersovereenkomst vereisen" inschakelt, wordt er nu altijd een overeenkomst getoond, met een starttemplate als de tekst leeg is. Rapporten en aanbiedersanalyses volgen de tijdzone van de site. **Pro 6.5.0 vereist WordPress 7.0 of nieuwer en MHM Rentiva (Lite) 6.4.0 of nieuwer: werk eerst Lite bij, daarna Pro.**

<!--truncate-->

:::caution Commissieregels die vóór deze update zijn geschreven, worden niet gecorrigeerd
De commissie gaat nu naar de eigenaar van het geboekte voertuig, en voor de eigen voertuigen van de site wordt geen commissieregel geschreven. Regels die vóór deze update zijn geschreven, worden niet gecorrigeerd.
:::

:::caution De privacyknoppen in Mijn account werken niet meer direct
"Gegevensexport aanvragen" en "Gegevenswissing aanvragen" openen nu een WordPress-privacyverzoek dat de klant per e-mail bevestigt. Via de knop wordt niets gedownload of verwijderd.
:::

## Commissie gaat naar de juiste aanbieder

- **Commissie wordt bijgeschreven bij de aanbieder die eigenaar is van het voertuig.** Die werd bijgeschreven bij de klant die de boeking had gemaakt (of bij niemand), en een terugbetaling op een eigen voertuig van de site werd afgeschreven bij de klant. Nu wordt een terugbetaling afgeschreven bij de aanbieder van wie de bijschrijving wordt teruggedraaid, en tellen de inkomsten en "boekingen, laatste 30 dagen" in het aanbiederspaneel de juiste boekingen.
- **Een terugbetaling maakt alleen een regel aan tegenover een bestaande bijschrijving.** Een terugbetaling die binnenkwam voordat de bestelling was betaald (bijvoorbeeld een bankoverschrijving die werd terugbetaald terwijl die nog in behandeling was), liet de aanbieder achter met een afschrijving voor geld dat nooit was bijgeschreven. Een wachtende terugbetaling wordt nu geschreven wanneer de betaling is voltooid, tegen het commissiepercentage van die bijschrijving.
- **Annuleringsblokkades gelden alleen voor voertuigen van aanbieders.** Als een beheerder een boeking op een eigen voertuig annuleerde via het bewerkscherm van de boeking, werden de datums van dat voertuig 30 dagen geblokkeerd. De blokkade geldt nu alleen voor voertuigen die door een aanbieder zijn aangeboden.
- **De vertrouwensscore telt de juiste annuleringen.** Die telde elke annulering met het gebruikers-ID van de aanbieder, ook een annulering door een beheerder die later aanbieder werd of door een aanbieder die zijn eigen huur annuleerde via Mijn account, en telde op basis van de aanmaakdatum van de boeking, waardoor een boeking die zeven maanden geleden was gemaakt en gisteren werd geannuleerd, werd gemist. Nu worden alleen annuleringen geteld die als aanbieder zijn gedaan, op basis van de annuleringsdatum, in de tijdzone van de site. De datums worden niet meer geblokkeerd wanneer een aanbieder zijn eigen huur annuleert via Mijn account.
- **Verborgen instellingen:** "Herblokkeringsperiode geannuleerde boeking (dagen)" en "Afgetrokken punten per annulering" zijn verborgen in de instellingen van de aanbiedersmarktplaats, omdat er nog geen scherm is waarmee een aanbieder de boeking van een klant kan annuleren. Opgeslagen waarden blijven behouden en zijn nog steeds van toepassing.
- **Strafdagen:** strafdagen voor annuleringen door aanbieders tellen nu als geboekt bij het zoeken naar voertuigen en worden na 30 dagen automatisch opgeheven (de annuleringsdag plus 29). "Op alles toepassen" en "Van alles verwijderen" kopiëren of wissen geen strafdagen meer. Datums die je handmatig hebt geblokkeerd, blijven behouden.

## Privacytools

- **Drie Pro-items in de privacytools van WordPress.** Gereedschap > Persoonlijke gegevens exporteren en Persoonlijke gegevens wissen bevatten nu Berichten (de gesprekken van de klant), Aanbiedersgegevens (aanmeldingen, profiel, uitbetalingen, meldingen en vertrouwensscore, ook van afgewezen aanmelders) en Toestemmingsregistraties. Ze werken ook als de licentie is verlopen. Bankrekeningen worden alleen met hun laatste vier cijfers geëxporteerd. Aanbiedersgegevens blijven bij het wissen behouden (wettelijke bewaarplicht) en het resultaat vermeldt dat. De voorgestelde tekst voor de privacyverklaring krijgt een Pro-sectie.
- **De aanbiedersexport is volledig.** Die doorloopt nu elke aanmelding, uitbetaling en melding; voorheen stopte die bij 20 aanmeldingen en 500 uitbetalingen of meldingen en meldde die altijd dat hij klaar was, en afgewezen uitbetalingen werden weggelaten.
- **Verzoeken via Mijn account worden per e-mail bevestigd** (zie het kader hierboven). De bevestigingsmail wordt binnen 10 minuten niet opnieuw verstuurd voor hetzelfde account en dezelfde actie, en de oude export die ook sessietokens en het versleutelde IBAN bevatte, is verdwenen.
- **Eén toestemmingsantwoord.** De privacytoestemmingskaart in Mijn account en de controle bij de boeking lazen verschillende antwoorden, waardoor een klant die de kaart had geaccepteerd toch kon worden behandeld alsof hij geen toestemming had gegeven. Beide lezen nu één antwoord.
- **Turks:** de toestemmingsmelding noemt KVKK (Wet nr. 6698) in plaats van de AVG.

## Een aanbiedersovereenkomst die altijd wordt getoond

Met "Aanbiedersovereenkomst vereisen" ingeschakeld en een lege tekst zagen aanmelders geen overeenkomst en zag de beheerder geen waarschuwing. Een lege tekst toont nu een ingebouwde, vertaalbare template over aanbiedingen, boekingen, commissie en uitbetalingen, annuleringen, schade en verzekering, persoonsgegevens, schorsing en beëindiging, en wijzigingen. Het is een startpunt om te controleren, geen juridisch advies. De overeenkomst toont ook eenvoudige opmaak (# koppen, **vet**, - lijsten, --- lijnen) in plaats van ruwe symbolen.

## Rapporten in de tijdzone van de site

Boekingsdatums in de rapporten Klanten en Boekingen en de CSV-export, de geboekte dagen in het voertuigrapport, de standaardperiodes van rapporten, de vervaldatum van de annuleringsblokkade en de dagindeling van de aanbiedersanalyses volgen nu de tijdzone van de site, zodat een boeking rond middernacht niet meer op de verkeerde dag terechtkomt.

## Oplossingen en opschoning

- **Backslashes blijven behouden.** Een backslash die werd getypt in het voertuigformulier voor aanbieders (titel, beschrijving, merk, model, kleur, kilometerstand, kenteken, plaats), in velden van de aanbiedersaanmelding en de afwijzingsnotitie, in de externe referentie van een uitbetaling ("BANK\6" werd opgeslagen als "BANK6"), in regels van transfer-extra diensten en in de scoregeschiedenis van aanbieders, ging bij het opslaan verloren.
- **De aanbiederstabel:** als je op pagina 2 een filter wijzigde, werd pagina 2 met het nieuwe filter verstuurd en daarna pagina 1, en een traag antwoord kon een nieuwer antwoord overschrijven. Pagina en filters veranderen nu samen in één verzoek, de tabel en paginering blijven zichtbaar tijdens het laden, en "Aan het laden…" wordt alleen vóór het eerste antwoord getoond.
- **Scherm Voertuig bewerken.** Dit toont de Pro-boxen in de volgorde van het nieuwe ontwerp, na de zijboxen van Lite (tenzij je de boxen zelf hebt geordend), elk met een label "Pro". De box Levenscyclus toont de status als een gekleurd label met een waarschuwing bij 10 of minder resterende dagen, en de kleuren zijn leesbaar op wit. De boxen Documenten en Transfer gebruiken dezelfde stijlen, en "alleen verhuur" verbergt de transfervelden direct in plaats van met een schuifanimatie.
- **De kaart van een voertuig dat alleen voor transfers is** heeft geen vergelijkknop meer, zodat de vergelijking alleen voertuigen bevat die gehuurd kunnen worden.
- **Werkt met Lite 6.4.0.** Pro werkt met het vernieuwde boekingsformulier, Mijn account, de vergelijking, de kalender, het contactformulier en de beoordelingen in Lite 6.4.0. Het venster voor transfer-extra diensten toont het valutasymbool van de site afzonderlijk, en de pagina met aanbiedersboekingen laadt zijn eigen stijlen. Het wijzigen van locaties of het uitvoeren van een transferimport ververst de gecachete locatielijst.
- **Licentieherinnering.** In de laatste 14 dagen noemt deze de vervaldatum, linkt naar de licentiepagina en biedt "Herinner me over 3 dagen" aan; de herinnering verschijnt op de MHM Rentiva-schermen, Plugins en het WordPress-dashboard in plaats van op elke beheerpagina.
- **Turks:** "Details" is overal "Ayrıntı", net als in Lite, en de kop van het filterpaneel in de aanbiedersgids luidt "Filtre" en de toepassingsknop in het aanbiedersgrootboek "Filtrele".

## Wat je na het bijwerken moet controleren

- **Volgorde van bijwerken:** eerst MHM Rentiva (Lite) 6.4.0, daarna Pro 6.5.0. Beide vereisen WordPress 7.0 of nieuwer (dit was 6.7).
- **Commissie:** regels die vóór deze update zijn geschreven, worden niet gecorrigeerd; bekijk eerdere inkomsten van aanbieders met dat in gedachten.
- **Aanbiedersovereenkomst:** als "Aanbiedersovereenkomst vereisen" is ingeschakeld, lees dan de tekst die aanmelders nu zien, vooral als die van jou leeg was.
- **Privacyverzoeken:** laat je klanten weten dat de knoppen in Mijn account nu een bevestigingsmail versturen.
- **Instellingen van de aanbiedersmarktplaats:** de twee annuleringsinstellingen zijn verborgen, maar hun opgeslagen waarden zijn nog steeds van toepassing.

---

**Waar je het kunt krijgen.** Pro 6.5.0 is beschikbaar op dezelfde plek als voorheen, voor licentiehouders op wpalemi.com. Werk eerst [MHM Rentiva bij naar 6.4.0](/blog/rentiva-v6.4.0-release). De volledige changelog wordt in beide talen met de plugin meegeleverd.
