---
id: setup-wizard
title: "Setup wizard"
sidebar_label: "Setup wizard"
sidebar_position: 15
slug: /features-usage/setup-wizard
---
![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-usage_guide-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

De setup wizard begeleidt je bij het voorbereiden van MHM Rentiva op een nieuwe WordPress-installatie en bij het configureren van de instellingen. Je kunt deze wizard op elk moment opnieuw openen via **MHM Rentiva > Setup wizard**. De wizard heeft vijf genummerde stappen, elk weergegeven als een kaart: Systeemcontrole, Vereiste pagina's, E-mailinstellingen, Front-end & weergave en Samenvatting & tests.

Op een smal scherm (een telefoon of een klein venster) wordt de stappenbalk vervangen door één regel, bijvoorbeeld **Stap 2 van 5: Vereiste pagina's**.

---

## Stap 1: Systeemvereisten (systeemcontrole)

Scant je WordPress-omgeving om te bevestigen dat MHM Rentiva betrouwbaar kan draaien. Elke rij toont de huidige waarde, de aanbevolen waarde en een status. Los alles op wat als vereist is gemarkeerd voordat je verdergaat:

- **WooCommerce:** De status Geïnstalleerd en Actief wordt gecontroleerd (vereist).
- **PHP-versie:** Vergeleken met het minimum dat de plugin vereist (PHP 8.2+).
- **WordPress-versie:** Vergeleken met het minimum dat de plugin vereist (WordPress 7.0+).
- **Databaseversie:** MySQL 5.7+ of MariaDB 10.3+ wordt aanbevolen.
- **PHP-geheugenlimiet:** 256 MB wordt aanbevolen. Daaronder toont de stap een opmerking met de regel die je aan `wp-config.php` moet toevoegen.
- **PHP `max_execution_time`:** *Waarschuwing* onder 60 seconden; verhoog deze waarde voor grote imports.
- **HTTPS / SSL:** *Waarschuwing* als er geen geldig SSL-certificaat wordt gedetecteerd.
- **WP-Cron:** *Waarschuwing* als WP-Cron is uitgeschakeld; geplande e-mails en herinneringen hebben dit of een echte servercronjob nodig.
- **E-mailbezorging:** *Waarschuwing* als er geen SMTP-provider wordt gedetecteerd.

De minimale PHP- en WordPress-versies worden uit de plugin zelf gelezen, zodat deze stap altijd overeenkomt met de werkelijke vereisten van de plugin.

**Zolang een als Vereist gemarkeerde controle mislukt, kun je niet verdergaan.** De knop is grijs en de regel ernaast luidt "Los de items op die als "Vereist" zijn gemarkeerd om verder te gaan." Herstel die rijen en laad de pagina opnieuw. **Wizard overslaan** werkt nog steeds.

---

## Stap 2: Vereiste pagina's

MHM Rentiva gebruikt aangepaste WordPress-pagina's voor zoeken, voertuiggegevens, boeken en contact (shortcode-pagina's). Je kunt deze pagina's aanmaken met de knop **Ontbrekende pagina's aanmaken**, of **Shortcode-pagina's openen** gebruiken om bestaande pagina's te koppelen. De pagina's die door de wizard worden geconfigureerd (met hun aanbevolen URL's) zijn:

1. **Boekingsformulier** (`[rentiva_booking_form]`) -> `/booking-form/`
2. **Geïntegreerd zoeken** (`[rentiva_unified_search]`) -> `/unified-search/`
3. **Zoekresultaten** (`[rentiva_search_results]`) -> `/search-results/`
4. **Voertuiggegevens** (`[rentiva_vehicle_details]`) -> `/vehicle-details/`
5. **Voertuigenlijst** (`[rentiva_vehicles_list]`) -> `/vehicles-list/`
6. **Contactformulier** (`[rentiva_contact]`) -> `/contact-form/`

De paginatabel toont het werkelijke adres van een pagina die al bestaat; voor een ontbrekende pagina toont hij het adres dat **Ontbrekende pagina's aanmaken** zal aanmaken, namelijk de paginanaam in de taal van de site (er wordt een nummer toegevoegd als het adres al in gebruik is). Op een site met eenvoudige permalinks toont de tabel in plaats daarvan `?page_id=`-links. De pagina's die worden aangemaakt, gebruiken de brede paginalay-out.

:::info Optionele pagina's
De pagina's **Voertuigenraster** (`[rentiva_vehicles_grid]`) en **Voertuigvergelijking** (`[rentiva_vehicle_comparison]`) zijn optioneel en worden niet door de wizard vereist. Je kunt ze naar behoefte handmatig aanmaken.
:::

Naast elke pagina wordt de status "Aanwezig" of "Ontbrekend" getoond, samen met een link "Bewerken" voor bestaande pagina's.

---

## Stap 3: E-mailinstellingen en meldingen

Het scherm waarin je de afzendergegevens en automatische e-mailmeldingen voor boekingen configureert.
*De wizard waarschuwt vooraf dat het standaard e-mailsysteem van WordPress onbetrouwbaar kan zijn en raadt een SMTP-plugin aan, zoals WP Mail SMTP of Fluent SMTP.*

**Configuratievelden:**
- **Naam afzender** en **E-mail afzender:** De naam en het adres die worden gebruikt in e-mails aan klanten.
- **Antwoordadres (Reply-To):** Waar de e-mail naartoe gaat wanneer een klant op "Antwoorden" klikt.
- **Testmodus** en **Test-e-mailadres:** Zolang de testmodus aan staat, gaat elke e-mail alleen naar het testadres. Schakel deze uit voordat je live gaat.

**Automatiseringsopties:**
- **Verzenden van e-mails ingeschakeld**
- **Automatisch verzenden van e-mails ingeschakeld** (bijvoorbeeld wanneer de status van een boeking verandert)
- **E-mails loggen in het berichttype voor e-maillogs:** houdt een overzicht bij van verzonden e-mails.

---

## Stap 4: Front-end en weergave

Basisinstellingen voor financiën, duur en kleuren die aan de klantzijde verschijnen, in boekingsformulieren en voertuigkaarten:

- **Valuta en valutapositie:** *MHM Rentiva integreert met WooCommerce.* Als WooCommerce actief is, toont de wizard "Beheerd door WooCommerce: …" en wijzigt hij de valuta niet; via een link ga je naar de WooCommerce-instellingen als je iets wilt wijzigen.
- **Standaard aantal huurdagen:** De standaard huurduur die vooraf in formulieren wordt ingevuld (1–30).
- **Minimaal aantal huurdagen:** Het minimale aantal dagen dat het systeem accepteert.
- **Maximaal aantal huurdagen:** Een limiet die buitensporig lange huurperiodes voorkomt.
- **Accentkleur:** Dezelfde instelling als **Instellingen > Front-end & weergave > Kleuren** (Automatisch of Aangepast, met een voorbeeld).

:::info Gewijzigd in 6.4.0
De schakelaars "Kenmerkbadges tonen" en "Beschikbaarheidsbadge tonen" voor voertuigkaarten zijn verdwenen; deze worden geregeld via shortcode-parameters (`show_features`, `show_badges`, enz.).
:::

---

## Stap 5: Samenvatting & tests

Toont elke stap met de bijbehorende status. Als je permalinkstructuur "Eenvoudig" is, vraagt een waarschuwing je deze te wijzigen (bijvoorbeeld in "Berichtnaam") zodat de front-endpagina's werken. Gebruik **Instellingen openen**, **Shortcode-pagina's controleren** of **Test-e-mail verzenden** om alles te controleren en klik daarna op **Setup afronden**.

## Voorbeeldvoertuigen {#sample-vehicles}

Sinds 6.8.0 kan een themapakket voorbeeldvoertuigen toevoegen, zodat een nieuwe site er niet leeg uitziet. MHM Rentiva voegt er zelf geen toe.

**Wat bezoekers zien.** Voorbeelden verschijnen in je voertuigenlijsten en hebben hun eigen pagina's, maar bezoekers kunnen ze niet huren. Op de voertuigpagina wordt de boekingskaart vervangen door de zin **Dit is een voorbeeldvoertuig en kan niet worden gehuurd.** Kaarten hebben geen boekingsknop en de vergelijking heeft geen selectielink voor deze voertuigen.

**Je testboeking.** Een sitebeheerder kan een voorbeeld nog steeds boeken om de site uit te proberen. Een voorbeeld met een boeking of een bestelling kan pas worden verwijderd nadat je die boeking hebt verwijderd.

**Een voorbeeld wijzigen maakt het niet van jou.** Het blijft een voorbeeld en bezoekers kunnen het nog steeds niet huren. Voeg een nieuw voertuig toe om je eigen auto te verhuren.

### Voorbeeldvoertuigen verwijderen

Zolang er voorbeelden op de site staan, geeft een melding boven **MHM Rentiva > Voertuigen** aan hoeveel het er zijn. Klik daarin op **Voorbeelden verwijderen**. Het scherm **Voorbeeldvoertuigen verwijderen** deelt ze in drie groepen in:

| Groep | Wat er gebeurt |
| :--- | :--- |
| **… voorbeeldvoertuigen worden verwijderd** | Voorbeelden die je niet hebt aangeraakt. **Lijst tonen** geeft hun namen. |
| **Je hebt … voertuigen gewijzigd** | Je hebt de naam, prijs, foto's of gegevens gewijzigd. Ze blijven staan, tenzij je naast een voertuig **Ook deze verwijderen** aanvinkt. |
| **… voertuigen kunnen niet worden verwijderd** | Ze hebben een boeking of staan in een bestelling. Het scherm linkt ernaar. Als het je eigen testboeking is, verwijder die dan eerst (ook uit de prullenbak) en kom daarna terug. |

Klik op de verwijderknop en bevestig met **Ja, verwijderen**. **Dit kan niet ongedaan worden gemaakt:** de voertuigen en hun foto's worden definitief verwijderd.

Wat behouden blijft:
- de voertuigen die je hebt toegevoegd, je pagina's en je menu,
- een voorbeeld met een boeking of een bestelling,
- een foto die door iets anders wordt gebruikt, of waarvan je de tekst hebt gewijzigd,
- een voertuigcategorie die nog een voertuig of een andere categorie bevat, of die je hebt gewijzigd.

---

### Samenvatting van deze sectie
- De setup wizard begint met een systeemcontrole en gebruikt WooCommerce voor de valuta, zodat je een stevige basis hebt.
- Zodra de wizard is afgerond, zijn de vereiste pagina's, shortcodes en e-mailautomatisering klaar.

### Wijzigingslog
| Datum | Versie | Opmerking |
| :--- | :--- | :--- |
| 27.12.2026 | 6.8.0 | Doorgaan is geblokkeerd zolang een vereiste controle mislukt; stappenlabel op één regel op smalle schermen; voorbeeldvoertuigen en hoe je ze verwijdert. |
| 24.12.2026 | 6.7.1 | Minimale PHP-versie is 8.2. |
| 02.12.2026 | 6.5.1 | Aanbevolen paginaadressen zijn de werkelijke adressen; aangemaakte pagina's gebruiken de brede lay-out. |
| 18.11.2026 | 6.4.0 | Wizard geeft de werkelijke vijf stappen weer (de licentiestap maakt geen deel uit van de wizard); accentkleur toegevoegd; e-mail- en weergavestappen bijgewerkt; minimumwaarden worden uit de plugin gelezen. |
| 23.04.2026 | 4.27.2 | Documentatie gesynchroniseerd met de huidige pluginrelease. |
| 27.03.2026 | 4.22.1 | Lijst met vereiste pagina's bijgewerkt: `rentiva_vehicle_details` toegevoegd, `rentiva_vehicles_grid` en `rentiva_vehicle_comparison` verwijderd (nu optioneel). 7 -> 6 pagina's. |
| 19.03.2026 | 4.21.2 | Gebruikershandleiding aangemaakt. |
