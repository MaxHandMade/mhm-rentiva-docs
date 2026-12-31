---
slug: rentiva-pro-v6.0.0-release
title: "MHM Rentiva Pro 6.0.0 — Alles heeft nu een consequente naam, en schorsing betekent eindelijk echt schorsing"
authors: [maxhandmade]
tags: [release, rentiva, pro, vendors, security, breaking]
date: 2026-08-29T05:00
---

Dit is een grote release, en de eerste Pro-build die is gepubliceerd sinds 5.2.3 eind juli. Voor de meeste site-eigenaren volstaan twee zinnen: **werk eerst MHM Rentiva bij naar 6.1.3, daarna Pro**, en je gegevens verhuizen vanzelf de volgende keer dat je de beheeromgeving opent. Alle anderen — iedereen met eigen code die aan Pro is gekoppeld — moeten eerst een korte lijst lezen, want 70 hooknamen zijn gewijzigd en niets waarschuwt je wanneer er één niet meer wordt uitgevoerd.

<!--truncate-->

## Lees dit eerst als je eigen code hebt

De identifiers van Pro zijn overgezet naar één consistent voorvoegsel, op dezelfde manier als die van de gratis plugin in diens eigen 6.0.0. Dat is goed om één keer gedaan te hebben en vervelend om per ongeluk te ontdekken, dus hier is het volledige overzicht.

**De hookregel bestaat uit één stap.** Vervang `mhm_rentiva_` door `mhmrentiva_`. Zo wordt `mhm_rentiva_payout_approved` `mhmrentiva_payout_approved`. Drie berichthooks gebruikten een kaal `mhm_`-voorvoegsel en volgen dezelfde regel: `mhm_message_created`, `mhm_message_read` en `mhm_message_status_changed`.

**Eén hook die de regel niet beschrijft.** `mhm_rentiva/currency_symbol` gebruikte een slash waar elke andere naam een underscore gebruikte. Die heet nu `mhmrentiva_currency_symbol`.

**Eén filter is verwijderd in plaats van hernoemd.** `mhm_rentiva_vendor_apply_endpoint_slug` werd net als al het andere naar het nieuwe voorvoegsel omgezet en is nu volledig verwijderd — omdat het nooit heeft gewerkt. Het werd alleen toegepast waar de doorverwijzing na het indienen wordt opgebouwd, terwijl de code die het endpoint voor aanbiedersaanvragen *registreert* het nooit uitlas, niet in deze versie en niet in 5.2.3. Iedereen die het instelde, werd doorgestuurd naar een adres waarvan WordPress niet op de hoogte was gebracht en kwam op een 404 terecht. We hebben het verwijderd in plaats van het alsnog aan te sluiten, omdat het adres van een endpoint hier een identifier is die vastligt op de taal van je site, en geen label dat andere code mag herschrijven.

**Wat mensen overvalt, zijn niet onze hooknamen.** De drie contenttypes van Pro zijn hernoemd, en dat verandert de WordPress-hooks die daarvan zijn afgeleid:

| Was | Is nu |
| --- | --- |
| `mhm_message` | `mhmrentiva_message` |
| `mhm_payout` | `mhmrentiva_payout` |
| `mhm_vendor_app` | `mhmrentiva_vendor` |

Zo is `save_post_mhm_payout` nu `save_post_mhmrentiva_payout`, en hetzelfde geldt voor de families `add_meta_boxes_*` en `manage_*_posts_columns`. Elke controle met `WP_Query`, `get_posts` of `pre_get_posts` die een oud type noemt, komt nu stilletjes met helemaal niets meer overeen.

Let op de derde rij. `mhm_vendor_app` werd **niet** `mhmrentiva_vendor_app` — die naam telt 21 tekens en WordPress slaat een contenttype op in een kolom van 20 tekens, dus het registreren mislukt volledig en het contenttype zou simpelweg ophouden te bestaan. Het is `mhmrentiva_vendor` geworden.

**Doorzoek voordat je bijwerkt je eigen code op** `mhm_rentiva`, `mhm_message_`, `save_post_mhm_payout` en de waarden tussen aanhalingstekens `'mhm_message'`, `'mhm_payout'` en `'mhm_vendor_app'`.

**Je shortcodes zijn bewust ongemoeid gelaten.** `rentiva_vendor_profile`, `rentiva_vendor_directory`, `rentiva_vendor_ledger`, `rentiva_transfer_search`, `rentiva_transfer_results`, `rentiva_popular_routes` en `rentiva_messages` behouden de namen die ze altijd hebben gehad, omdat die namen in de inhoud van je pagina's zijn opgeslagen. Ze hernoemen zou live pagina's leeg hebben gemaakt. Pagina's die ermee zijn gebouwd, hebben geen aandacht nodig.

## Je gegevens verhuizen vanzelf

Twintig instellingen, vier databasetabellen — het commissiegrootboek, het commissiebeleid, de aanbiedersrapporten en de wachtrij voor achtergrondtaken —, tien geplande taken en de aangepaste velden op de contenttypes van Pro worden allemaal naar de nieuwe namen overgezet door een migratie die één keer draait, de eerste keer dat een beheerder, WP-CLI of een geplande taak de site na de update bereikt. Er wordt niets verwijderd en niets hoeft opnieuw te worden ingevoerd.

## Werk eerst de gratis plugin bij

Pro heeft altijd aangegeven welke versie van MHM Rentiva het nodig heeft. Tot nu toe werd dat nooit gecontroleerd: de enige test vroeg of de gratis plugin was geïnstalleerd, nooit of die recent genoeg was.

Nu wordt het wel gecontroleerd, en is **6.1.1 of nieuwer** vereist. Daaronder registreert Pro niets, raakt het geen gegevens aan en toont het een melding met beide versies — en daarom is bijwerken in de verkeerde volgorde ook veilig in plaats van destructief. Het wacht gewoon. In 5.2.3 leverde dezelfde mismatch een fatale fout op in het aanbiederspaneel in plaats van een melding.

## Schorsing betekent nu echt schorsing

Hier gingen drie dingen tegelijk mis, en samen zorgden ze ervoor dat een geschorste aanbieder minder geschorst was dan het scherm beweerde.

Een geschorste aanbieder **behield de mogelijkheid om zijn eigen voertuigvermeldingen te bewerken en te verwijderen**. Schorsing verwijdert de aanbiedersrol en zet die vermeldingen op concept, maar een rechtenfilter gaf bewerk- en verwijderrechten terug op elk voertuig waarvan de aanroeper de auteur was. Inclusief boekingsgeschiedenis. Het deel van dat filter dat rechten toekent, vraagt nu of de aanbieder actief is; het deel dat beperkt, blijft precies zo ruim als het was.

Schorsen was ook **een deur die maar één kant op ging**. Het werkte, en elke poging om de schorsing daarna op te heffen mislukte met "aanbieder niet gevonden" — permanent — terwijl het scherm de aanbieder als geschorst bleef tonen en de knop bleef aanbieden. Vijf endpoints vroegen om een rol die door schorsing wordt verwijderd. Een beheerder kon ook de stad of het commissiepercentage van een geschorste aanbieder niet corrigeren.

En bij een geschorste aanbieder **verdween het openstaande verzoek tot wijziging van de bankrekening** uit het tabblad van de beheerder en de bijbehorende teller, omdat die ook op rol filterden. Een verzoek dat vlak voor een schorsing binnenkwam, kan nu nog steeds worden afgehandeld.

Daarnaast namen twee oudere formulierhandlers een gebruikers-ID rechtstreeks uit het verzoek over en schreven daar een aanbiedersstatus op — gericht op een willekeurig account kon je zo een vreemde als geschorste aanbieder markeren en alles waarvan die de auteur was op concept zetten. Niets in de plugin genereert de tokens die deze handlers vereisen, dus ze waren in de praktijk onbereikbaar, maar het was dezelfde bewerking achter een zwakkere controle dan de routes die daadwerkelijk worden gebruikt. Beide controleren nu het doel en weigeren zichtbaar.

## Vijf beheerschermen die niet werkten

Vijf Pro-beheerschermen lazen de lijst met REST-endpoints van de gratis plugin, die de endpoints van Pro zelf niet beschrijft — dus elk scherm laadde en mislukte daarna. Pro levert nu een eigen overzicht mee, en een controle vergelijkt dat overzicht met de routes die daadwerkelijk zijn geregistreerd. Twee andere schermen die leeg werden in plaats van een fout te tonen wanneer er gegevens ontbraken, zijn nu afgeschermd, zodat de rest van de pagina overeind blijft.

Het aanbiedersdashboard is ook gerepareerd: een aanbieder met een geldige licentie werd als klant herkend, waardoor hij zijn navigatie en zijn paneel kwijtraakte, en de financiële cijfers bovenaan toonden nul in plaats van het commissiegrootboek uit te lezen.

## Je krijgt nu te horen wanneer er een nieuwe Pro is

Pro wordt verspreid vanaf wpalemi.com in plaats van via de WordPress.org-directory, dus de eigen updatecontrole van WordPress heeft er nooit iets over te zeggen gehad — en tot nu toe wij ook niet. Het scherm Plugins toont nu een eigen regel van ons wanneer er een nieuwere versie beschikbaar is. Die haakt niet in op de updateprocedure van WordPress; hij laat het je alleen weten.

## Ook opgelost

Een groep betaalde functies werkte niet meer toen de gratis plugin code verwijderde die Pro had geleend: het cluster voor de context van extra diensten, het cluster voor voertuigbetrouwbaarheid en boetes, de e-mailteksten van berichtmeldingen, de verplaatste e-mailsjablonen samen met eventuele overrides die je had opgeslagen, de attribuutdefinities van de betaalde shortcodes, het premium stylesheet voor transferresultaten en de aanbiedersrol zelf.

Pro laadde ook zijn eigen vertaalcatalogus niet, waardoor de Turkse vertaling nooit verscheen. Extra diensten die alleen voor transfers bedoeld zijn, werden aan de verhuurkant aangeboden. Het rapportagescherm schreef een vertaald label in het statusveld van een boeking. En de databasemigraties draaien nu zowel op MySQL 8 als op MariaDB.

---

De volledige changelog wordt in beide talen met de plugin meegeleverd. Als je bijwerkt vanaf 5.2.3, is alles hierboven in de tussentijd gebeurd.
