---
id: shortcodes-overview
title: "Lijst met alle shortcodes"
sidebar_label: "Alle shortcodes"
sidebar_position: 1
slug: /features-usage/shortcodes/overview
---
![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

De sectie Shortcodes is het centrale knooppunt van de architectuur die alle frontend-functionaliteit van MHM Rentiva met WordPress integreert. Het systeem bevat in totaal **28 actieve shortcodes**. Je kunt deze overal op je site plaatsen, via de klassieke teksteditor of via integraties met paginabouwers.

---

## 🏗️ Ondersteuning voor Gutenberg-blokken en Elementor

MHM Rentiva omarmt de moderne WordPress-architectuur. Alle **28 hier vermelde shortcodes** produceren onder de motorkap een standaard "Render Output".

- **Gutenberg-blokken:** Alle shortcodes zijn beschikbaar als native drag-and-drop-blokken in de Gutenberg-editor — je hoeft geen shortcode handmatig in te voeren. De shortcodeparameters zie je terug in het paneel met blokinstellingen (Inspector) aan de rechterkant.
- **Elementor-widgets:** De eigen componenten van de plugin zijn beschikbaar als widgets in het Elementor-paneel. Als je Elementor gebruikt, kun je het betreffende component toevoegen en de visuele instellingen configureren zonder een shortcode in te voeren (`[rentiva_...]`).

In beide gevallen wordt de rendering-backend (Render Parity) aangestuurd door één bron — de shortcode-infrastructuur op deze pagina.

---

## 📋 28 actieve shortcodes en hun gebruik

Het systeem biedt shortcodes die op functie zijn ingedeeld in 6 hoofdcategorieën. Hieronder vind je elke shortcode met voorbeelden van parameters.

### 1. Boekingsmodule
Essentiële shortcodes om de huurflow te starten en af te ronden:

**1. Boekingsformulier:** Formulier voor het kiezen van huurdata, verzekering en extra diensten.
*   **Shortcode:** `[rentiva_booking_form]`
*   **Belangrijkste parameters:** `vehicle_id`, `show_addons`
*   **Voorbeeld:** `[rentiva_booking_form vehicle_id="101" show_addons="1"]`

**2. Beschikbaarheidskalender:** Toont de maandelijkse of dagelijkse beschikbaarheidskalender van een voertuig.
*   **Shortcode:** `[rentiva_availability_calendar]`
*   **Belangrijkste parameters:** `vehicle_id`, `months_to_show`, `show_pricing`
*   **Voorbeeld:** `[rentiva_availability_calendar vehicle_id="101" months_to_show="2" show_pricing="1"]`

### 2. Module voor voertuigoverzicht en zoeken
Maakt het filteren van voertuigen en de voertuigdetails zichtbaar voor klanten:

**3. Voertuigdetails:** Toont alle kenmerken van één voertuig.
*   **Shortcode:** `[rentiva_vehicle_details]`
*   **Belangrijkste parameters:** `vehicle_id`, `show_gallery`, `show_features`, `show_similar_vehicles`
*   **Voorbeeld:** `[rentiva_vehicle_details vehicle_id="45" show_gallery="1"]`

**4. Voertuigenlijst (lijstweergave):**
*   **Shortcode:** `[rentiva_vehicles_list]`
*   **Belangrijkste parameters:** `limit`, `category`, `orderby`, `order`
*   **Voorbeeld:** `[rentiva_vehicles_list limit="10" order="asc"]`

**5. Uitgelichte voertuigen:**
*   **Shortcode:** `[rentiva_featured_vehicles]`
*   **Belangrijkste parameters:** `limit`, `autoplay`, `layout`
*   **Voorbeeld:** `[rentiva_featured_vehicles limit="6" autoplay="1" layout="grid"]`

**6. Voertuigenraster (rasterweergave):**
*   **Shortcode:** `[rentiva_vehicles_grid]`
*   **Belangrijkste parameters:** `limit`, `columns`, `category`, `show_price`
*   **Voorbeeld:** `[rentiva_vehicles_grid limit="12" columns="3" category="suv"]`

**7. Gecombineerd zoeken:** Gecombineerd zoekformulier voor verhuur.
*   **Shortcode:** `[rentiva_unified_search]`
*   **Belangrijkste parameters:** `default_tab`, `show_location_select`, `style`
*   **Voorbeeld:** `[rentiva_unified_search default_tab="rental" style="glass"]`

**8. Weergave zoekresultaten:** Voertuigenraster dat door de zoekopdracht wordt teruggegeven.
*   **Shortcode:** `[rentiva_search_results]`
*   **Belangrijkste parameters:** `layout`, `results_per_page`, `show_filters`
*   **Voorbeeld:** `[rentiva_search_results layout="grid" results_per_page="12"]`

**9. Voertuigvergelijking:** Kenmerken naast elkaar vergelijken.
*   **Shortcode:** `[rentiva_vehicle_comparison]`
*   **Belangrijkste parameters:** `max_vehicles`, `show_prices`
*   **Voorbeeld:** `[rentiva_vehicle_comparison max_vehicles="4" show_prices="1"]`

### 3. Module gebruikersaccount
(**Auth=Yes** — alleen actief voor ingelogde gebruikers):

**10. Klantendashboard (vervallen in 6.2.0):** Toont een ingelogde klant één regel en een link naar Mijn account; bezoekers zien niets. Gebruik in plaats daarvan de pagina Mijn account.
*   **Shortcode:** `[rentiva_user_dashboard]`
*   **Belangrijkste parameters:** -
*   **Referentie:** [Hoofddashboard van het account (vervallen)](./user-dashboard)

**11. Mijn boekingen:** Lijst met actieve of eerdere boekingen.
*   **Shortcode:** `[rentiva_my_bookings]`
*   **Belangrijkste parameters:** `limit`, `status`
*   **Voorbeeld:** `[rentiva_my_bookings limit="10" status="confirmed"]`

**12. Mijn favorieten:** Voertuigen die de gebruiker als favoriet heeft opgeslagen.
*   **Shortcode:** `[rentiva_my_favorites]`
*   **Belangrijkste parameters:** `limit`, `columns`, `show_availability_status`
*   **Voorbeeld:** `[rentiva_my_favorites columns="4"]`

**13. Betalingsgeschiedenis:** Transactiebewijzen en -gegevens.
*   **Shortcode:** `[rentiva_payment_history]`
*   **Belangrijkste parameters:** `limit`, `show_payment_method`
*   **Voorbeeld:** `[rentiva_payment_history limit="20"]`

**14. Commissie-resolver:** Systeem specifiek voor affiliates / aanbieders.
*   **Shortcode:** `[rentiva_commission_resolver]`
*   **Belangrijkste parameters:** -
*   **Voorbeeld:** `[rentiva_commission_resolver]`

### 4. Module transferdiensten

**15. Zoekformulier voor transfers:** Keuze van ophaal- / afzetlocatie van de passagier.
*   **Shortcode:** `[rentiva_transfer_search]`
*   **Belangrijkste parameters:** `show_pickup`, `show_dropoff`
*   **Voorbeeld:** `[rentiva_transfer_search show_pickup="1" show_dropoff="1"]`

**16. Transferresultaten:** Overzicht van transfertarieven.
*   **Shortcode:** `[rentiva_transfer_results]`
*   **Belangrijkste parameters:** `limit`, `show_luggage_info`
*   **Voorbeeld:** `[rentiva_transfer_results limit="10" show_luggage_info="1"]`

**17. Populaire routes (v4.34.0+):** Etalage van VIP-transferroutes op de homepage; klikbare kaarten linken rechtstreeks naar de transferzoekopdracht.
*   **Shortcode:** `[rentiva_popular_routes]`
*   **Belangrijkste parameters:** `limit`, `columns`, `order`, `featured_only`, `filter_origin_city`
*   **Voorbeeld:** `[rentiva_popular_routes columns="3" limit="6" order="featured"]`
*   **Referentie:** [Populaire routes](./popular-routes)

### 5. Module support en betrokkenheid

**18. Berichten (ticketsysteem):**
*   **Shortcode:** `[rentiva_messages]`
*   **Belangrijkste parameters:** `show_thread_preview`
*   **Voorbeeld:** `[rentiva_messages show_thread_preview="1"]`

**19. Contact- en feedbackformulier:**
*   **Shortcode:** `[rentiva_contact]`
*   **Belangrijkste parameters:** `email_to`, `type`, `show_booking_id_field`
*   **Voorbeeld:** `[rentiva_contact email_to="info@rentiva.com" show_booking_id_field="1"]`

**20. Getuigenissen / beoordelingen:**
*   **Shortcode:** `[rentiva_testimonials]`
*   **Belangrijkste parameters:** `limit`, `columns`, `filter_rating`
*   **Voorbeeld:** `[rentiva_testimonials limit="5" columns="3" filter_rating="5"]`

**21. Formulier voor voertuigwaardering en -beoordeling:**
*   **Shortcode:** `[rentiva_vehicle_rating_form]`
*   **Belangrijkste parameters:** `vehicle_id`, `show_form`, `show_ratings_list`
*   **Voorbeeld:** `[rentiva_vehicle_rating_form vehicle_id="45"]`

**22. Proof of Concept (POC) voor homepage:**
*   **Shortcode:** `[rentiva_home_poc]`
*   **Belangrijkste parameters:** (Experimenteel)
*   **Voorbeeld:** `[rentiva_home_poc]`

### 6. Aanbiedersmodule
Voor zakelijke partners die hun voertuigen op het platform willen aanbieden voor verhuur:

**23. Aanmeldformulier voor aanbieders / bedrijven:**
*   **Shortcode:** `[rentiva_vendor_apply]`
*   **Belangrijkste parameters:** -
*   **Voorbeeld:** `[rentiva_vendor_apply]`

**24. Scherm voor het indienen van voertuigen:**
*   **Shortcode:** `[rentiva_vehicle_submit]`
*   **Belangrijkste parameters:** (Parameters voor accountverificatie)
*   **Voorbeeld:** `[rentiva_vehicle_submit]`

**25. Openbaar profiel van aanbieder (v4.37.0+):**
*   **Shortcode:** `[rentiva_vendor_profile]`
*   **Belangrijkste parameters:** `slug`, `show_badge`, `show_about`, `show_vehicles`, `show_reviews`, `show_location`, `max_vehicles`, `max_reviews`
*   **Voorbeeld:** `[rentiva_vendor_profile slug="akif-otomotiv"]`
*   **Referentie:** [Openbaar profiel van aanbieder](./vendor-profile)

**26. Aanbiedersgids (v4.38.0+):**
*   **Shortcode:** `[rentiva_vendor_directory]`
*   **Belangrijkste parameters:** `per_page`, `default_sort`, `show_filter_bar`, `show_breadcrumb`, `show_pagination`, `empty_message`
*   **Voorbeeld:** `[rentiva_vendor_directory per_page="12" default_sort="rating"]`
*   **Referentie:** [Aanbiedersgids](./vendor-directory)

**27. Boekingsinbox van aanbieder (alleen in paneel):**
*   **Shortcode:** `[rentiva_vendor_bookings]`
*   **Belangrijkste parameters:** `limit` (paginagrootte, standaard 10)
*   **Voorbeeld:** `[rentiva_vendor_bookings limit="10"]`
*   **Referentie:** [Boekingslijst van aanbieder](./vendor-bookings)

**28. Grootboek van aanbieder (alleen in paneel, financiële transacties):**
*   **Shortcode:** `[rentiva_vendor_ledger]`
*   **Belangrijkste parameters:** Geen (alleen URL-filters — `paged`, type, datumbereik)
*   **Voorbeeld:** `[rentiva_vendor_ledger]`
*   **Referentie:** [Grootboek van aanbieder](./vendor-ledger)

---

## 🛠️ Beheer en controle op ontbrekende pagina's

MHM Rentiva > Shortcode-pagina's (dashboardscherm) geeft beheerders de volgende informatie:

*   **Meldingen over 19 actieve pagina's:** Bij installatie van de plugin worden automatisch de **hoofd-URL-pagina's aangemaakt die aan 19 van deze shortcodes gekoppeld zijn** (`/booking/`, `/support/`, enz.) en worden deze als "Actief" weergegeven. De overige shortcodes kun je naar behoefte aan extra pagina's toevoegen (bijv. `/vendor-panel/`).
*   **Debuggen en caching:** Als een shortcode per ongeluk van een pagina is verwijderd, kun je met de teller **"Ontbrekende pagina's"** en de knop "Debug" in het paneel achterhalen welke functie niet meer live is.

### Samenvatting van deze sectie
- **28 shortcodes:** Dekt elk onderdeel van je project, van boekingen tot B2B.
- **Rendering vanuit één punt:** Gebruik shortcodes in de klassieke editor, Elementor of Gutenberg — ze worden allemaal aangestuurd door hetzelfde kernsysteem.
- **Flexibiliteit via parameters:** Geef externe gegevens mee aan elke shortcode om de lay-out, querylimieten en meer te wijzigen.
