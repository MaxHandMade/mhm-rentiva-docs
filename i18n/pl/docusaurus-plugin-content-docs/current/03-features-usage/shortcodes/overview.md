---
id: shortcodes-overview
title: "Lista wszystkich shortcode’ów"
sidebar_label: "Lista shortcode’ów"
sidebar_position: 1
slug: /features-usage/shortcodes/overview
---
![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

Sekcja shortcode’ów to centralny element architektury, która integruje całą funkcjonalność frontendu MHM Rentiva z WordPressem. System obejmuje łącznie **28 aktywnych shortcode’ów**. Możesz umieszczać je w dowolnym miejscu witryny, korzystając z klasycznego edytora tekstu lub integracji z kreatorami stron.

---

## 🏗️ Obsługa bloków Gutenberg i Elementora

MHM Rentiva wykorzystuje nowoczesną architekturę WordPressa. Wszystkie **28 wymienionych tutaj shortcode’ów** generuje w tle standardowy „Render Output”.

- **Bloki Gutenberg:** Wszystkie shortcode’y są dostępne w edytorze Gutenberg jako natywne bloki typu „przeciągnij i upuść” — bez konieczności ręcznego wpisywania shortcode’u. Parametry shortcode’u są odzwierciedlone w panelu ustawień bloku (Inspektor) po prawej stronie.
- **Widżety Elementora:** Komponenty wtyczki są dostępne jako widżety w panelu Elementora. Korzystając z Elementora, możesz dodać odpowiedni komponent i skonfigurować jego ustawienia wizualne bez wpisywania shortcode’u (`[rentiva_...]`).

W obu przypadkach mechanizm renderowania (Render Parity) opiera się na jednym źródle — infrastrukturze shortcode’ów opisanej na tej stronie.

---

## 📋 28 aktywnych shortcode’ów i ich użycie

System udostępnia shortcode’y uporządkowane według funkcji w 6 głównych kategoriach. Poniżej znajdziesz każdy shortcode wraz z przykładowymi parametrami.

### 1. Moduł rezerwacji
Podstawowe shortcode’y do rozpoczęcia i zakończenia procesu wynajmu:

**1. Formularz rezerwacji:** Formularz wyboru dat wynajmu, ubezpieczenia i usług dodatkowych.
*   **Shortcode:** `[rentiva_booking_form]`
*   **Kluczowe parametry:** `vehicle_id`, `show_addons`
*   **Przykład:** `[rentiva_booking_form vehicle_id="101" show_addons="1"]`

**2. Kalendarz dostępności:** Wyświetla miesięczny lub dzienny kalendarz dostępności pojazdu.
*   **Shortcode:** `[rentiva_availability_calendar]`
*   **Kluczowe parametry:** `vehicle_id`, `months_to_show`, `show_pricing`
*   **Przykład:** `[rentiva_availability_calendar vehicle_id="101" months_to_show="2" show_pricing="1"]`

### 2. Moduł listy pojazdów i wyszukiwania
Przedstawia klientom filtrowanie pojazdów i szczegóły pojazdów:

**3. Szczegóły pojazdu:** Wyświetla wszystkie atrybuty pojedynczego pojazdu.
*   **Shortcode:** `[rentiva_vehicle_details]`
*   **Kluczowe parametry:** `vehicle_id`, `show_gallery`, `show_features`, `show_similar_vehicles`
*   **Przykład:** `[rentiva_vehicle_details vehicle_id="45" show_gallery="1"]`

**4. Lista pojazdów (widok listy):**
*   **Shortcode:** `[rentiva_vehicles_list]`
*   **Kluczowe parametry:** `limit`, `category`, `orderby`, `order`
*   **Przykład:** `[rentiva_vehicles_list limit="10" order="asc"]`

**5. Wyróżnione pojazdy:**
*   **Shortcode:** `[rentiva_featured_vehicles]`
*   **Kluczowe parametry:** `limit`, `autoplay`, `layout`
*   **Przykład:** `[rentiva_featured_vehicles limit="6" autoplay="1" layout="grid"]`

**6. Siatka pojazdów (widok siatki):**
*   **Shortcode:** `[rentiva_vehicles_grid]`
*   **Kluczowe parametry:** `limit`, `columns`, `category`, `show_price`
*   **Przykład:** `[rentiva_vehicles_grid limit="12" columns="3" category="suv"]`

**7. Wyszukiwarka zintegrowana:** Połączony formularz wyszukiwania wynajmu.
*   **Shortcode:** `[rentiva_unified_search]`
*   **Kluczowe parametry:** `default_tab`, `show_location_select`, `style`
*   **Przykład:** `[rentiva_unified_search default_tab="rental" style="glass"]`

**8. Widok wyników wyszukiwania:** Siatka pojazdów zwrócona przez wyszukiwanie.
*   **Shortcode:** `[rentiva_search_results]`
*   **Kluczowe parametry:** `layout`, `results_per_page`, `show_filters`
*   **Przykład:** `[rentiva_search_results layout="grid" results_per_page="12"]`

**9. Porównanie pojazdów:** Porównanie cech obok siebie.
*   **Shortcode:** `[rentiva_vehicle_comparison]`
*   **Kluczowe parametry:** `max_vehicles`, `show_prices`
*   **Przykład:** `[rentiva_vehicle_comparison max_vehicles="4" show_prices="1"]`

### 3. Moduł konta użytkownika
(**Auth=Yes** — działa tylko dla zalogowanych użytkowników):

**10. Panel klienta (wycofany w 6.2.0):** Zalogowanemu klientowi pokazuje jedną linię i link do Mojego konta; odwiedzający nie widzą niczego. Zamiast tego używaj strony Moje konto.
*   **Shortcode:** `[rentiva_user_dashboard]`
*   **Kluczowe parametry:** -
*   **Dokumentacja:** [Główny panel konta (wycofany)](./user-dashboard)

**11. Moje rezerwacje:** Lista aktywnych lub archiwalnych rezerwacji.
*   **Shortcode:** `[rentiva_my_bookings]`
*   **Kluczowe parametry:** `limit`, `status`
*   **Przykład:** `[rentiva_my_bookings limit="10" status="confirmed"]`

**12. Moje ulubione:** Pojazdy zapisane przez użytkownika w ulubionych.
*   **Shortcode:** `[rentiva_my_favorites]`
*   **Kluczowe parametry:** `limit`, `columns`, `show_availability_status`
*   **Przykład:** `[rentiva_my_favorites columns="4"]`

**13. Historia płatności:** Potwierdzenia i zapisy transakcji.
*   **Shortcode:** `[rentiva_payment_history]`
*   **Kluczowe parametry:** `limit`, `show_payment_method`
*   **Przykład:** `[rentiva_payment_history limit="20"]`

**14. Commission Resolver:** System przeznaczony dla partnerów afiliacyjnych / sprzedawców.
*   **Shortcode:** `[rentiva_commission_resolver]`
*   **Kluczowe parametry:** -
*   **Przykład:** `[rentiva_commission_resolver]`

### 4. Moduł usług transferowych

**15. Formularz wyszukiwania transferu:** Wybór miejsca odbioru / wysadzenia pasażera.
*   **Shortcode:** `[rentiva_transfer_search]`
*   **Kluczowe parametry:** `show_pickup`, `show_dropoff`
*   **Przykład:** `[rentiva_transfer_search show_pickup="1" show_dropoff="1"]`

**16. Wyniki transferu:** Lista taryf transferowych.
*   **Shortcode:** `[rentiva_transfer_results]`
*   **Kluczowe parametry:** `limit`, `show_luggage_info`
*   **Przykład:** `[rentiva_transfer_results limit="10" show_luggage_info="1"]`

**17. Popularne trasy (v4.34.0+):** Prezentacja tras transferów VIP na stronie głównej; klikalne karty prowadzą bezpośrednio do wyszukiwania transferu.
*   **Shortcode:** `[rentiva_popular_routes]`
*   **Kluczowe parametry:** `limit`, `columns`, `order`, `featured_only`, `filter_origin_city`
*   **Przykład:** `[rentiva_popular_routes columns="3" limit="6" order="featured"]`
*   **Dokumentacja:** [Popularne trasy](./popular-routes)

### 5. Moduł wsparcia i zaangażowania

**18. Wiadomości (system zgłoszeń):**
*   **Shortcode:** `[rentiva_messages]`
*   **Kluczowe parametry:** `show_thread_preview`
*   **Przykład:** `[rentiva_messages show_thread_preview="1"]`

**19. Formularz kontaktowy / opinii:**
*   **Shortcode:** `[rentiva_contact]`
*   **Kluczowe parametry:** `email_to`, `type`, `show_booking_id_field`
*   **Przykład:** `[rentiva_contact email_to="info@rentiva.com" show_booking_id_field="1"]`

**20. Referencje / opinie:**
*   **Shortcode:** `[rentiva_testimonials]`
*   **Kluczowe parametry:** `limit`, `columns`, `filter_rating`
*   **Przykład:** `[rentiva_testimonials limit="5" columns="3" filter_rating="5"]`

**21. Formularz oceny i opinii o pojeździe:**
*   **Shortcode:** `[rentiva_vehicle_rating_form]`
*   **Kluczowe parametry:** `vehicle_id`, `show_form`, `show_ratings_list`
*   **Przykład:** `[rentiva_vehicle_rating_form vehicle_id="45"]`

**22. Strona główna – Proof of Concept (POC):**
*   **Shortcode:** `[rentiva_home_poc]`
*   **Kluczowe parametry:** (eksperymentalne)
*   **Przykład:** `[rentiva_home_poc]`

### 6. Moduł sprzedawców
Dla partnerów biznesowych, którzy chcą udostępniać swoje pojazdy do wynajmu na platformie:

**23. Formularz zgłoszeniowy sprzedawcy / firmy:**
*   **Shortcode:** `[rentiva_vendor_apply]`
*   **Kluczowe parametry:** -
*   **Przykład:** `[rentiva_vendor_apply]`

**24. Ekran dodawania pojazdu:**
*   **Shortcode:** `[rentiva_vehicle_submit]`
*   **Kluczowe parametry:** (parametry weryfikacji konta)
*   **Przykład:** `[rentiva_vehicle_submit]`

**25. Publiczny profil sprzedawcy (v4.37.0+):**
*   **Shortcode:** `[rentiva_vendor_profile]`
*   **Kluczowe parametry:** `slug`, `show_badge`, `show_about`, `show_vehicles`, `show_reviews`, `show_location`, `max_vehicles`, `max_reviews`
*   **Przykład:** `[rentiva_vendor_profile slug="akif-otomotiv"]`
*   **Dokumentacja:** [Publiczny profil sprzedawcy](./vendor-profile)

**26. Katalog sprzedawców (v4.38.0+):**
*   **Shortcode:** `[rentiva_vendor_directory]`
*   **Kluczowe parametry:** `per_page`, `default_sort`, `show_filter_bar`, `show_breadcrumb`, `show_pagination`, `empty_message`
*   **Przykład:** `[rentiva_vendor_directory per_page="12" default_sort="rating"]`
*   **Dokumentacja:** [Katalog sprzedawców](./vendor-directory)

**27. Skrzynka rezerwacji sprzedawcy (tylko w panelu):**
*   **Shortcode:** `[rentiva_vendor_bookings]`
*   **Kluczowe parametry:** `limit` (rozmiar strony, domyślnie 10)
*   **Przykład:** `[rentiva_vendor_bookings limit="10"]`
*   **Dokumentacja:** [Lista rezerwacji sprzedawcy](./vendor-bookings)

**28. Księga rozliczeń sprzedawcy (tylko w panelu, transakcje finansowe):**
*   **Shortcode:** `[rentiva_vendor_ledger]`
*   **Kluczowe parametry:** Brak (tylko filtry URL — `paged`, typ, zakres dat)
*   **Przykład:** `[rentiva_vendor_ledger]`
*   **Dokumentacja:** [Księga rozliczeń sprzedawcy](./vendor-ledger)

---

## 🛠️ Zarządzanie i sprawdzanie brakujących stron

Ekran MHM Rentiva > Shortcode Pages (Kokpit) dostarcza administratorom następujących informacji:

*   **Komunikaty o 19 aktywnych stronach:** Po instalacji wtyczka automatycznie tworzy **główne strony URL powiązane z 19 z tych shortcode’ów** (`/booking/`, `/support/` itd.) i wyświetla je jako „Aktywna”. Pozostałe shortcode’y możesz w razie potrzeby dodać na dodatkowych stronach (np. `/vendor-panel/`).
*   **Debugowanie i pamięć podręczna:** Jeśli shortcode zostanie przypadkowo usunięty ze strony, licznik **„Missing Pages”** i przycisk „Debug” w panelu pozwalają ustalić, która funkcja przestała działać.

### Podsumowanie sekcji
- **28 shortcode’ów:** Obejmują każdy element Twojego projektu — od rezerwacji po B2B.
- **Renderowanie z jednego źródła:** Używaj shortcode’ów w klasycznym edytorze, Elementorze lub Gutenbergu — wszystkie opierają się na tym samym systemie bazowym.
- **Elastyczność parametrów:** Przekazuj do każdego shortcode’u zewnętrzne dane, aby zmienić układ, limity zapytań i nie tylko.
