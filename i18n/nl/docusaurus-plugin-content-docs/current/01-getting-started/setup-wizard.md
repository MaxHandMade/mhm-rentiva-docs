---
id: setup-wizard
title: "Setup wizard"
sidebar_label: "Setup wizard"
sidebar_position: 3
slug: /getting-started/setup-wizard
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

Wanneer je MHM Rentiva voor het eerst activeert, leidt een interactieve **Setup wizard** je door de essentiële configuratiestappen. Met de wizard rond je de belangrijkste instellingen af die nodig zijn om de plugin naadloos met je site te laten samenwerken — en dat binnen enkele minuten. Elke stap is een genummerde kaart; de stappen staan bovenaan het scherm op een rij. Op een smal scherm wordt de lijst met stappen vervangen door één regel, bijvoorbeeld "Stap 2 van 5: Vereiste pagina's".

---
![Setup wizard, stap Systeemcontrole](/img/docs/screens/setup-wizard.webp)

*Een brede schermafbeelding met de genummerde stappen en de kaart Systeemcontrole*

---

## Stappen van de wizard

De Setup wizard bestaat uit 5 stappen:

### 1. Systeemcontrole
De eerste stap controleert of je server klaar is om MHM Rentiva te draaien.
- De WooCommerce-status, **PHP-versie**, **WordPress-versie**, databaseversie, PHP-geheugenlimiet, `max_execution_time`, HTTPS, WP-Cron en e-mailbezorging worden allemaal gecontroleerd.
- De getoonde minimale PHP- en WordPress-versies zijn de versies die de plugin zelf vereist. Zolang een controle die als **Vereist** is gemarkeerd mislukt, is de knop Doorgaan vergrendeld en geeft het scherm aan waarom.
- Je kunt de wizard op elk moment verlaten met **Wizard overslaan**.

### 2. Vereiste pagina's
De plugin heeft aparte pagina's nodig voor functies zoals het zoeken, weergeven en bekijken van voertuigen en het maken van een boeking.
- Met **één klik** (**Ontbrekende pagina's aanmaken**) kun je alle vereiste pagina's automatisch aanmaken, inclusief hun shortcodes. In totaal worden **6 vereiste pagina's** gecontroleerd: Boekingsformulier, Geïntegreerd zoeken, Zoekresultaten, Voertuigdetails, Voertuigenlijst en Contactformulier.
- De paginatabel toont het echte adres van een pagina die al bestaat; voor een ontbrekende pagina toont hij het adres dat **Ontbrekende pagina's aanmaken** zal aanmaken, namelijk de paginanaam in de taal van de site (er wordt een nummer toegevoegd als het adres al in gebruik is). Op een site met Eenvoudige permalinks toont de tabel in plaats daarvan `?page_id=`-links. De pagina's die worden aangemaakt gebruiken de brede paginalay-out.
- Als deze pagina's al bestaan, detecteert de wizard ze en markeert ze als "Aanwezig".
- **Opmerking:** De pagina's Voertuigenraster (`rentiva_vehicles_grid`) en Voertuigvergelijking (`rentiva_vehicle_comparison`) zijn optioneel en worden niet door de wizard afgedwongen.

### 3. E-mailinstellingen
Stel je afzendergegevens in voor boekingsbevestigingen en communicatie met klanten.
- **Naam afzender**, **E-mail afzender** en **Antwoordadres (Reply-To)** stel je hier in.
- **Testmodus** verzendt elke e-mail alleen naar het **Test-e-mailadres** totdat je klaar bent om live te gaan.
- **Automatisering:** zet het verzenden van e-mails, automatisch verzenden en het e-maillogboek aan of uit.
- **SMTP-opmerking:** Het gebruik van een externe SMTP-plugin (WP Mail SMTP of Fluent SMTP) wordt sterk aanbevolen om problemen met e-mailbezorging op je site te voorkomen.

### 4. Front-end & weergave
Leg standaardwaarden vast voor boekingsformulieren en voertuigkaarten op je site.
- **Valuta en valutapositie:** Als WooCommerce is geïnstalleerd, worden deze door WooCommerce beheerd en ter informatie getoond; wijzig ze in de WooCommerce-instellingen. De wizard wijzigt de valuta niet.
- **Standaard, minimum en maximum aantal huurdagen:** De huurperiodes die in formulieren en limieten worden gebruikt.
- **Accentkleur:** Dezelfde instelling als **Instellingen > Front-end & weergave > Kleuren** (Automatisch of Aangepast).

### 5. Samenvatting & tests
Er wordt een laatste checklist getoond met de status van elke stap.
- Als je WordPress-permalinks op "Eenvoudig" staan, vraagt een waarschuwing je over te stappen op een structuur zoals "Berichtnaam", omdat de front-end pagina's dat nodig hebben.
- Gebruik **Instellingen openen**, **Shortcode-pagina's controleren** of **Test-e-mail verzenden** voor een laatste controle en daarna **Setup afronden** (of **Naar het dashboard**).

:::info Licentie
De wizard heeft geen licentiestap. Als je MHM Rentiva Pro gebruikt, activeer je je sleutel via de pagina **Licentie**.
:::

:::tip Voorbeeldvoertuigen
Als je thema voorbeeldvoertuigen heeft toegevoegd, zien bezoekers deze wel, maar kunnen ze ze niet huren. Zie [Voorbeeldvoertuigen](../03-features-usage/setup-wizard.md#sample-vehicles) voor hoe je ze verwijdert.
:::

---

## De wizard opnieuw starten

Als je denkt dat je na het afronden van de wizard een fout in de instellingen hebt gemaakt, of als je ontbrekende pagina's opnieuw wilt aanmaken:

1. Ga in het WordPress-beheerpaneel naar **MHM Rentiva > Setup wizard**.
2. Doorloop de stappen opnieuw vanaf het begin om de configuratie bij te werken.

:::important Waarschuwing voor gegevensverlies
De wizard opnieuw uitvoeren verwijdert je bestaande gegevens (voertuigen, boekingen) **niet** — alleen de algemene instellingen en paginatoewijzingen worden bijgewerkt.
:::

---

## Technische opmerking: automatische doorverwijzing (voor ontwikkelaars)

Wanneer de plugin voor het eerst wordt geïnstalleerd, zet hij de optie `mhmrentiva_setup_redirect` op `1`. De hook `admin_init` controleert deze optie, stuurt de gebruiker door naar de wizard en verwijdert de optie. De doorverwijzing wordt overgeslagen wanneer meerdere plugins tegelijk worden geactiveerd.

Om de status van de wizard programmatisch te controleren:
```php
$is_completed = get_option('mhmrentiva_setup_completed'); // '1' means completed
```

---

### Samenvatting van dit onderdeel
- De Setup wizard bestaat uit **5 stappen**.
- De functie voor **automatisch pagina's aanmaken** versnelt het installatieproces.
- De wizard kan worden gesloten zodra de configuratie is voltooid.

### Wijzigingslog
| Datum | Versie | Opmerking |
| :--- | :--- | :--- |
| 27.12.2026 | 6.8.0 | Doorgaan is vergrendeld zolang een vereiste controle mislukt; stapregel op smalle schermen; verwijzing naar voorbeeldvoertuigen. |
| 02.12.2026 | 6.5.1 | Aanbevolen paginadressen zijn de echte adressen; aangemaakte pagina's gebruiken de brede lay-out. |
| 18.11.2026 | 6.4.0 | Nieuw uiterlijk met genummerde stappen; accentkleur toegevoegd aan de stap Front-end & weergave; schakelaars voor voertuigkaarten verwijderd; stappen weergegeven zoals in de plugin (geen licentiestap). |
| 23.04.2026 | 4.27.2 | Engelse vertaling toegevoegd. |
| 27.03.2026 | 4.22.1 | Lijst met vereiste pagina's bijgewerkt: `rentiva_vehicle_details` toegevoegd, `rentiva_vehicles_grid` en `rentiva_vehicle_comparison` verwijderd (nu optioneel). 7 → 6 pagina's. |
| 18.03.2026 | 4.21.2 | Inhoud bijgewerkt naar hybride model (gebruiker + technisch). |
| 26.02.2026 | 4.21.0 | Eerste versie aangemaakt. |
