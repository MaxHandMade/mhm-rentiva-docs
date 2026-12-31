---
id: shortcodes-overview
title: "Elenco di tutti gli shortcode"
sidebar_label: "Elenco shortcode"
sidebar_position: 1
slug: /features-usage/shortcodes/overview
---
![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

La sezione Shortcode è il fulcro centrale dell'architettura che integra tutte le funzionalità frontend di MHM Rentiva con WordPress. Il sistema include in totale **28 shortcode attivi**. Puoi inserirli ovunque nel tuo sito utilizzando l'editor di testo classico o le integrazioni con i page builder.

---

## 🏗️ Supporto per blocchi Gutenberg ed Elementor

MHM Rentiva adotta l'architettura moderna di WordPress. Tutti i **28 shortcode elencati** qui producono internamente un "Render Output" standard.

- **Blocchi Gutenberg:** tutti gli shortcode sono disponibili come blocchi nativi drag-and-drop nell'editor Gutenberg, senza bisogno di inserire manualmente lo shortcode. I parametri dello shortcode si riflettono nel pannello delle impostazioni del blocco (Inspector) sulla destra.
- **Widget Elementor:** i componenti del plugin sono disponibili come widget nel pannello di Elementor. Usando Elementor, puoi aggiungere il componente desiderato e configurarne le impostazioni visive senza inserire uno shortcode (`[rentiva_...]`).

In entrambi i casi, il backend di rendering (Render Parity) è alimentato da un'unica fonte: l'infrastruttura degli shortcode descritta in questa pagina.

---

## 📋 I 28 shortcode attivi e il loro utilizzo

Il sistema fornisce shortcode organizzati in 6 categorie principali in base alla funzione. Di seguito trovi ciascuno shortcode con esempi di parametri.

### 1. Modulo Prenotazione
Shortcode essenziali per avviare e completare il flusso di noleggio:

**1. Modulo di prenotazione:** modulo per selezionare le date del noleggio, l'assicurazione e i servizi aggiuntivi.
*   **Shortcode:** `[rentiva_booking_form]`
*   **Parametri principali:** `vehicle_id`, `show_addons`
*   **Esempio:** `[rentiva_booking_form vehicle_id="101" show_addons="1"]`

**2. Calendario disponibilità:** mostra il calendario di disponibilità mensile o giornaliero di un veicolo.
*   **Shortcode:** `[rentiva_availability_calendar]`
*   **Parametri principali:** `vehicle_id`, `months_to_show`, `show_pricing`
*   **Esempio:** `[rentiva_availability_calendar vehicle_id="101" months_to_show="2" show_pricing="1"]`

### 2. Modulo Elenco e ricerca veicoli
Visualizza per i clienti i processi di filtraggio dei veicoli e di dettaglio del veicolo:

**3. Dettagli veicolo:** elenca tutti gli attributi di un singolo veicolo.
*   **Shortcode:** `[rentiva_vehicle_details]`
*   **Parametri principali:** `vehicle_id`, `show_gallery`, `show_features`, `show_similar_vehicles`
*   **Esempio:** `[rentiva_vehicle_details vehicle_id="45" show_gallery="1"]`

**4. Elenco veicoli (vista elenco):**
*   **Shortcode:** `[rentiva_vehicles_list]`
*   **Parametri principali:** `limit`, `category`, `orderby`, `order`
*   **Esempio:** `[rentiva_vehicles_list limit="10" order="asc"]`

**5. Veicoli in evidenza:**
*   **Shortcode:** `[rentiva_featured_vehicles]`
*   **Parametri principali:** `limit`, `autoplay`, `layout`
*   **Esempio:** `[rentiva_featured_vehicles limit="6" autoplay="1" layout="grid"]`

**6. Griglia veicoli (vista griglia):**
*   **Shortcode:** `[rentiva_vehicles_grid]`
*   **Parametri principali:** `limit`, `columns`, `category`, `show_price`
*   **Esempio:** `[rentiva_vehicles_grid limit="12" columns="3" category="suv"]`

**7. Ricerca unificata:** modulo di ricerca noleggio combinato.
*   **Shortcode:** `[rentiva_unified_search]`
*   **Parametri principali:** `default_tab`, `show_location_select`, `style`
*   **Esempio:** `[rentiva_unified_search default_tab="rental" style="glass"]`

**8. Vista risultati di ricerca:** formato a griglia dei veicoli restituiti dalla ricerca.
*   **Shortcode:** `[rentiva_search_results]`
*   **Parametri principali:** `layout`, `results_per_page`, `show_filters`
*   **Esempio:** `[rentiva_search_results layout="grid" results_per_page="12"]`

**9. Confronto veicoli:** confronto affiancato delle caratteristiche.
*   **Shortcode:** `[rentiva_vehicle_comparison]`
*   **Parametri principali:** `max_vehicles`, `show_prices`
*   **Esempio:** `[rentiva_vehicle_comparison max_vehicles="4" show_prices="1"]`

### 3. Modulo Account utente
(**Auth=Sì**: attivo solo per gli utenti che hanno effettuato l'accesso):

**10. Dashboard cliente (ritirata nella 6.2.0):** mostra al cliente che ha effettuato l'accesso una riga e un link a Il mio account; i visitatori non vedono nulla. Usa invece la pagina Il mio account.
*   **Shortcode:** `[rentiva_user_dashboard]`
*   **Parametri principali:** -
*   **Riferimento:** [Dashboard account principale (ritirata)](./user-dashboard)

**11. Le mie prenotazioni:** elenco delle prenotazioni attive o passate.
*   **Shortcode:** `[rentiva_my_bookings]`
*   **Parametri principali:** `limit`, `status`
*   **Esempio:** `[rentiva_my_bookings limit="10" status="confirmed"]`

**12. I miei preferiti:** veicoli salvati nei preferiti dall'utente.
*   **Shortcode:** `[rentiva_my_favorites]`
*   **Parametri principali:** `limit`, `columns`, `show_availability_status`
*   **Esempio:** `[rentiva_my_favorites columns="4"]`

**13. Cronologia pagamenti:** ricevute e registrazioni delle transazioni.
*   **Shortcode:** `[rentiva_payment_history]`
*   **Parametri principali:** `limit`, `show_payment_method`
*   **Esempio:** `[rentiva_payment_history limit="20"]`

**14. Risoluzione commissioni:** sistema specifico per affiliati / venditori.
*   **Shortcode:** `[rentiva_commission_resolver]`
*   **Parametri principali:** -
*   **Esempio:** `[rentiva_commission_resolver]`

### 4. Modulo Servizi di transfer

**15. Modulo di ricerca transfer:** selezione del ritiro / della riconsegna del passeggero.
*   **Shortcode:** `[rentiva_transfer_search]`
*   **Parametri principali:** `show_pickup`, `show_dropoff`
*   **Esempio:** `[rentiva_transfer_search show_pickup="1" show_dropoff="1"]`

**16. Risultati transfer:** elenco delle tariffe di transfer.
*   **Shortcode:** `[rentiva_transfer_results]`
*   **Parametri principali:** `limit`, `show_luggage_info`
*   **Esempio:** `[rentiva_transfer_results limit="10" show_luggage_info="1"]`

**17. Percorsi popolari (v4.34.0+):** vetrina in homepage dei percorsi di transfer VIP; le schede cliccabili rimandano direttamente alla ricerca transfer.
*   **Shortcode:** `[rentiva_popular_routes]`
*   **Parametri principali:** `limit`, `columns`, `order`, `featured_only`, `filter_origin_city`
*   **Esempio:** `[rentiva_popular_routes columns="3" limit="6" order="featured"]`
*   **Riferimento:** [Percorsi popolari](./popular-routes)

### 5. Modulo Supporto e coinvolgimento

**18. Messaggi (sistema di ticket):**
*   **Shortcode:** `[rentiva_messages]`
*   **Parametri principali:** `show_thread_preview`
*   **Esempio:** `[rentiva_messages show_thread_preview="1"]`

**19. Modulo di contatto e feedback:**
*   **Shortcode:** `[rentiva_contact]`
*   **Parametri principali:** `email_to`, `type`, `show_booking_id_field`
*   **Esempio:** `[rentiva_contact email_to="info@rentiva.com" show_booking_id_field="1"]`

**20. Testimonianze / recensioni:**
*   **Shortcode:** `[rentiva_testimonials]`
*   **Parametri principali:** `limit`, `columns`, `filter_rating`
*   **Esempio:** `[rentiva_testimonials limit="5" columns="3" filter_rating="5"]`

**21. Modulo di valutazione e recensione del veicolo:**
*   **Shortcode:** `[rentiva_vehicle_rating_form]`
*   **Parametri principali:** `vehicle_id`, `show_form`, `show_ratings_list`
*   **Esempio:** `[rentiva_vehicle_rating_form vehicle_id="45"]`

**22. Proof of Concept (POC) della homepage:**
*   **Shortcode:** `[rentiva_home_poc]`
*   **Parametri principali:** (sperimentale)
*   **Esempio:** `[rentiva_home_poc]`

### 6. Modulo Venditori
Per i partner commerciali che vogliono mettere a noleggio i propri veicoli sulla piattaforma:

**23. Modulo di candidatura venditore / azienda:**
*   **Shortcode:** `[rentiva_vendor_apply]`
*   **Parametri principali:** -
*   **Esempio:** `[rentiva_vendor_apply]`

**24. Schermata di invio veicolo:**
*   **Shortcode:** `[rentiva_vehicle_submit]`
*   **Parametri principali:** (parametri di verifica dell'account)
*   **Esempio:** `[rentiva_vehicle_submit]`

**25. Profilo pubblico del venditore (v4.37.0+):**
*   **Shortcode:** `[rentiva_vendor_profile]`
*   **Parametri principali:** `slug`, `show_badge`, `show_about`, `show_vehicles`, `show_reviews`, `show_location`, `max_vehicles`, `max_reviews`
*   **Esempio:** `[rentiva_vendor_profile slug="akif-otomotiv"]`
*   **Riferimento:** [Profilo pubblico del venditore](./vendor-profile)

**26. Elenco venditori (v4.38.0+):**
*   **Shortcode:** `[rentiva_vendor_directory]`
*   **Parametri principali:** `per_page`, `default_sort`, `show_filter_bar`, `show_breadcrumb`, `show_pagination`, `empty_message`
*   **Esempio:** `[rentiva_vendor_directory per_page="12" default_sort="rating"]`
*   **Riferimento:** [Elenco venditori](./vendor-directory)

**27. Posta in arrivo prenotazioni del venditore (solo pannello):**
*   **Shortcode:** `[rentiva_vendor_bookings]`
*   **Parametri principali:** `limit` (dimensione pagina, predefinita 10)
*   **Esempio:** `[rentiva_vendor_bookings limit="10"]`
*   **Riferimento:** [Elenco prenotazioni del venditore](./vendor-bookings)

**28. Registro contabile del venditore (solo pannello, transazioni finanziarie):**
*   **Shortcode:** `[rentiva_vendor_ledger]`
*   **Parametri principali:** nessuno (solo filtri URL: `paged`, tipo, intervallo di date)
*   **Esempio:** `[rentiva_vendor_ledger]`
*   **Riferimento:** [Registro contabile del venditore](./vendor-ledger)

---

## 🛠️ Gestione e controllo delle pagine mancanti

La schermata MHM Rentiva > Pagine shortcode (Bacheca) fornisce le seguenti informazioni per aiutare gli amministratori:

*   **Messaggi su 19 pagine attive:** quando il plugin viene installato, crea automaticamente le **pagine URL principali collegate a 19 di questi shortcode** (`/booking/`, `/support/`, ecc.) e le mostra come "Attivo". Gli shortcode rimanenti possono essere aggiunti a pagine aggiuntive secondo necessità (ad es. `/vendor-panel/`).
*   **Debug e caching:** se uno shortcode viene rimosso accidentalmente da una pagina, il contatore **"Pagine mancanti"** e il pulsante "Debug" nel pannello ti permettono di individuare quale funzione non è più attiva.

### Riepilogo della sezione
- **28 shortcode:** coprono ogni punto del tuo progetto, dalle prenotazioni al B2B.
- **Rendering da un unico punto:** usa gli shortcode nell'editor classico, in Elementor o in Gutenberg: sono tutti alimentati dallo stesso sistema centrale.
- **Flessibilità parametrica:** passa dati esterni a ciascuno shortcode per modificare il layout, i limiti delle query e altro ancora.
