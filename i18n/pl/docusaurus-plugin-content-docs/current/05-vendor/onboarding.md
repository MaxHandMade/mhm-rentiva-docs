---
id: onboarding
title: "Wdrażanie sprzedawców"
sidebar_label: "Wdrażanie"
sidebar_position: 2
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Funkcja Pro
Ta strona opisuje funkcję dodatku **MHM Rentiva Pro**. Nie jest ona częścią darmowej
edycji Lite w WordPress.org i wymaga zainstalowania Pro obok Lite oraz ważnej licencji.
Pełny podział znajdziesz w [Edycje — Lite a Pro](/docs/), a Pro możesz kupić na [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Cel
Ta strona zawiera techniczne objaśnienie procesu wdrażania sprzedawców — od formularza zgłoszeniowego, przez zatwierdzenie przez administratora i przypisanie roli, po synchronizację danych.
:::

# 🚀 Proces wdrażania sprzedawców

Moduł wdrażania MHM Rentiva korzysta z **dwuetapowego mechanizmu zatwierdzania**, aby zagwarantować kontrolowaną strukturę platformy.

---

## 📝 1. Formularz zgłoszeniowy i shortcode

Wnioski sprzedawców są wysyłane przez formularz generowany przez shortcode `[rentiva_vendor_apply]`.

### Implementacja techniczna
- **Klasa:** `MHMRentiva\Admin\Frontend\Shortcodes\Vendor\VendorApply`
- **Obsługa AJAX:** Działa przez metodę `handle_ajax()` dla akcji `mhmrentiva_vendor_apply`.
- **Bezpieczeństwo:** Ochronę przed CSRF zapewnia `wp_create_nonce('mhmrentiva_vendor_apply_nonce')` dla każdego wniosku.

### Pola wymagane
| Pole | Klucz meta | Typ | Szyfrowane |
|---|---|---|---|
| Imię i nazwisko | `_vendor_full_name` | Tekst | Nie |
| Telefon | `_vendor_phone` | Tekst | Nie |
| Miasto / region | `_vendor_city` | SelectWoo | Nie |
| **IBAN** | `_vendor_iban` | Tekst | **Tak (szyfrowane)** |
| **Właściciel rachunku** | `_vendor_account_holder` | Tekst | Nie |
| Dokument tożsamości | `_vendor_doc_id` | Plik | Nie |
| Prawo jazdy | `_vendor_doc_license` | Plik | Nie |
| Potwierdzenie adresu | `_vendor_doc_address` | Plik | Nie |

### Pola opcjonalne
| Pole | Klucz meta | Typ | Uwaga |
|---|---|---|---|
| Urząd skarbowy | `_vendor_tax_office` | Tekst | Dodane w v4.23.1 |

:::info Zmiany w formularzu w v4.23.1
- **Obszary obsługi:** Sekcja pól wyboru została usunięta i zastąpiona notatką informacyjną.
- **Ubezpieczenie pojazdu:** Usunięte z formularza zgłoszeniowego i przeniesione do formularza dodawania pojazdu (`[rentiva_vehicle_submit]`).
- **Wybór miasta:** Zmieniony z pola tekstowego (`<datalist>`) na komponent `<select>` + WooCommerce SelectWoo (`CityHelper::render_select()`).
- **Właściciel rachunku:** Nowe pole wymagane — dane właściciela rachunku bankowego.
- **Urząd skarbowy:** Nowe pole opcjonalne.
:::

### Umowa sprzedawcy (v4.61.0)

Możesz wymagać, aby zgłaszający przeczytali i zaakceptowali **umowę sprzedawcy**, zanim będą mogli wysłać wniosek.

- Włącz **Wymagaj umowy sprzedawcy** w **Ustawienia → Platforma sprzedawców → Umowa sprzedawcy**. Pole **Treść umowy** pod spodem zawiera tekst wyświetlany zgłaszającym.
- Po włączeniu formularz zgłoszeniowy wyświetla umowę i **wymagane pole zgody** — formularza nie można wysłać, dopóki nie zostanie zaznaczone. Ten sam wymóg jest egzekwowany **po stronie serwera**, więc nie da się go obejść, manipulując formularzem.
- Akceptacja jest zapisywana jako dowód (ze **znacznikiem czasu**) we wniosku i wyświetlana w szczegółach wniosku, dzięki czemu masz zapis, kto i kiedy ją zaakceptował.
- **Pusta treść:** jeśli włączysz umowę i zostawisz treść pustą, zgłaszający zobaczą wbudowany szablon z ośmioma sekcjami: twoje pojazdy i ogłoszenia, rezerwacje, prowizja i wypłaty, anulowania, szkody, ubezpieczenie i odpowiedzialność, dane osobowe, zawieszenie i rozwiązanie umowy oraz zmiany. Szablon jest punktem wyjścia, a nie poradą prawną: przejrzyj go i dostosuj do swojej działalności i lokalnych przepisów.
- **Formatowanie:** treść obsługuje proste formatowanie: `# Heading`, `**bold**`, `- list item` oraz `---` dla linii. Żaden inny kod HTML nie jest wyświetlany.

---

## 🛡️ 2. Sprawdzanie uprawnień (`Eligibility`)

Zanim użytkownik będzie mógł złożyć wniosek, przez `VendorApplicationManager::can_apply()` sprawdzane są następujące reguły:
1. Użytkownik nie może już mieć roli `rentiva_vendor`.
2. Nie może istnieć żaden oczekujący wniosek.
3. Sprawdzenie `Mode::canUseVendorMarketplace()` musi potwierdzić, że licencja obsługuje tę funkcję.

---

## 🔒 3. Przechowywanie danych i bezpieczeństwo

Wnioski są przechowywane jako wpisy CPT `mhmrentiva_vendor_app`.

### Szyfrowanie numerów IBAN i dokumentów
Numery IBAN i dokumenty tożsamości nigdy nie są zapisywane w bazie danych jako zwykły tekst; są szyfrowane i powiązane ze swoim rekordem, a dokumenty są przechowywane w prywatnym magazynie. Możesz je chronić własnym kluczem. Zobacz [Bezpieczeństwo i prywatność](/docs/vendor/security-privacy).

---

## ⚙️ 4. Zatwierdzanie przez administratora i przypisanie roli

### Przebieg zatwierdzania (`Approve`)
Po kliknięciu „Zatwierdź” w panelu administracyjnym `VendorOnboardingController::approve()` wykonuje kolejno:
1. **Podniesienie roli:** Użytkownikowi przypisywana jest rola `rentiva_vendor`.
2. **Synchronizacja meta:** Dane z wpisu wniosku (`_vendor_*`) są kopiowane do tabel meta użytkownika (`_mhmrentiva_vendor_*`). Od v4.23.1 synchronizowane są również pola `_vendor_account_holder` i `_vendor_tax_office`.
3. **Rejestrowanie:** Zapisywane są data zatwierdzenia i ID zatwierdzającego administratora.
4. **Powiadomienie:** Wywoływany jest hook `mhmrentiva_vendor_approved`.

### Przebieg odrzucenia (`Reject`)
Gdy administrator odrzuci wniosek:
1. Status wniosku zmienia się na `trash`.
2. Powód odrzucenia jest zapisywany w `_vendor_rejection_note`.
3. Wywoływany jest hook `mhmrentiva_vendor_rejected`.

---

## 📧 5. Powiadomienia e-mail

Wszystkie zmiany statusu w cyklu życia sprzedawcy obsługuje klasa `VendorNotifications`:
- **Otrzymano wniosek:** Wnioskodawca otrzymuje informację, że wniosek jest rozpatrywany.
- **Zatwierdzone:** Wysyłana jest wiadomość powitalna i dane dostępu do kokpitu.
- **Odrzucone:** Wysyłany jest informacyjny e-mail z powodem odrzucenia.

---

## 🚗 6. Proces dodawania pojazdów (v4.23.0)

Po zatwierdzeniu sprzedawca może dodawać pojazdy za pomocą formularza `[rentiva_vehicle_submit]`. Funkcje dodane w v4.23.0:

### Wybór lokalizacji/tras filtrowany według miasta
Lokalizacje i trasy transferów są filtrowane na podstawie wartości meta `_vendor_city` sprzedawcy. Do zapytań według miasta używane jest `LocationProvider::get_by_city()`.

### Ceny dla poszczególnych tras
Sprzedawcy mogą ustalać własną cenę dla każdej trasy. Egzekwowany jest zakres `min_price` / `max_price` zdefiniowany przez administratora. Klucz meta: `_mhmrentiva_transfer_route_prices` (JSON).

### Pola pojemności
- **Liczba pasażerów:** Maksymalna liczba pasażerów.
- **Limity bagażu:** Pojemność na duży i mały bagaż.

### Przesyłanie dowodu rejestracyjnego pojazdu
Sprzedawcy mogą przesłać dowód rejestracyjny pojazdu przez formularz. Dokument jest weryfikowany przez administratora.

### Przesyłanie dokumentu ubezpieczenia pojazdu (v4.23.1)
Oprócz dowodu rejestracyjnego można przesłać dokument ubezpieczenia. Klucz meta: `_mhmrentiva_vehicle_insurance_doc`. To pole zostało przeniesione z formularza zgłoszeniowego do formularza dodawania pojazdu — co pozwala na osobny dokument ubezpieczenia dla każdego pojazdu.

### Bramka płatnych ogłoszeń (v4.24.1)

Jeśli administrator włączył system płatnych ogłoszeń, po wysłaniu formularza przez sprzedawcę pojazd jest zapisywany jako **szkic**, a sprzedawca jest przekierowywany na stronę płatności WooCommerce. Po zakończeniu płatności pojazd automatycznie otrzymuje status „Oczekuje na przegląd”. Szczegóły znajdziesz w [System płatnych ogłoszeń](/docs/vendor/vendor-management#-paid-listing-system-v4241).

### Edycja i ponowny przegląd
Gdy sprzedawca zmieni kluczowe pole (marka, model, numer rejestracyjny itp.), pojazd jest automatycznie ponownie kierowany do przeglądu (`VendorVehicleReviewManager`). Drobne zmiany (cena, opis) są publikowane natychmiast.

### Plakietka sprzedawcy
Pojazdy sprzedawców są oznaczone plakietką sprzedawcy na kartach pojazdów.

---

### Co widzi zgłaszający (6.7.0)
Formularz (**Dane osobowe**, **Dane finansowe**, **O tobie**, **Wymagane dokumenty** oraz, jeśli jest włączona, **Umowa sprzedawcy**) jest dostępny także w zakładce **Zostań sprzedawcą** w Moim koncie. **Numer podatkowy** (10 lub 11 cyfr) i **Urząd skarbowy** są opcjonalne; **Krótki opis** jest wyświetlany w profilu publicznym. Numer IBAN jest sprawdzany przy wysyłaniu formularza. Po wysłaniu wnioskodawca widzi komunikat *Twój wniosek jest rozpatrywany.* i otrzymuje wynik e-mailem. Zawieszony sprzedawca widzi *Twoje konto sprzedawcy jest zawieszone.* Zatwierdzony sprzedawca widzi *Jesteś już sprzedawcą w tej witrynie.* z przyciskiem **Przejdź do panelu sprzedawcy**. Konto, którego status sprzedawcy anulowałeś i zablokowałeś, widzi *To konto nie może ubiegać się o status sprzedawcy.* z przyciskami **Przeglądaj pojazdy** i **Napisz do administracji witryny**.

### Formularz ogłoszenia w panelu sprzedawcy (6.7.0)
**+ Nowe ogłoszenie** w panelu sprzedawcy otwiera formularz pojazdu wewnątrz panelu. Miasto pochodzi z **Mój profil** i jest tylko do odczytu; miejsce odbioru nie jest wymagane dla pojazdów obsługujących wyłącznie transfery; kolor i przebieg są opcjonalne; pojemność silnika nie jest wymagana dla pojazdu elektrycznego. Zdjęcia gromadzą się w miarę dodawania przez sprzedawcę (pierwsze jest zdjęciem głównym, każde można usunąć, a licznik pokazuje, ile z minimalnej i maksymalnej liczby zostało wykorzystanych). Dowód rejestracyjny i dokument ubezpieczenia widzisz tylko ty. Przy opłacie za ogłoszenie sprzedawca po wysłaniu trafia na stronę płatności; w przeciwnym razie ogłoszenie trafia do przeglądu, a po zatwierdzeniu pozostaje aktywne przez okres ogłoszenia.

## Podsumowanie sekcji
- Proces wdrażania jest w pełni oparty na AJAX i nie wymaga odświeżania strony.
- Wrażliwe dane finansowe (IBAN) i dokumenty tożsamości są przechowywane w postaci zaszyfrowanej.
- Synchronizacja roli i meta jest wykonywana jako operacja atomowa.
- Formularz zgłoszeniowy obsługuje przesyłanie 3 dokumentów (dokument tożsamości, prawo jazdy, potwierdzenie adresu). Dokument ubezpieczenia został przeniesiony do formularza dodawania pojazdu w v4.23.1.
- Formularz dodawania pojazdu obejmuje wybór lokalizacji/tras filtrowany według miasta, ceny dla poszczególnych tras oraz przesyłanie dokumentu ubezpieczenia.
- Wybór miasta korzysta z komponentu SelectWoo we wszystkich formularzach (v4.23.1).
- Jeśli funkcja płatnych ogłoszeń jest włączona, wysłanie formularza pojazdu przekierowuje na stronę płatności WC (v4.24.1).

## Dziennik zmian
| Data | Wersja | Uwaga |
|---|---|---|
| 01.12.2026 | Pro 6.7.0 | Zaktualizowano stany wniosku, formularz ogłoszenia w panelu sprzedawcy oraz szyfrowanie numerów IBAN i dokumentów. |
| 18.11.2026 | Pro 6.5.0 | Opisano wbudowany szablon umowy dla pustej treści oraz proste formatowanie. |
| 29.06.2026 | 4.61.0 | Opisano bramkę umowy sprzedawcy: wymagane pole zgody w formularzu zgłoszeniowym, egzekwowanie po stronie serwera oraz dowód akceptacji ze znacznikiem czasu we wniosku. |
| 23.04.2026 | 4.27.2 | Dodano tłumaczenie angielskie. |
| 01.04.2026 | 4.24.1 | Bramka płatnych ogłoszeń: dodano przepływ dodanie pojazdu → szkic → płatność WC → oczekuje na przegląd. |
| 28.03.2026 | 4.23.1 | Formularz zgłoszeniowy: usunięto Obszary obsługi i Ubezpieczenie pojazdu. Dodano Właściciela rachunku (wymagane) i Urząd skarbowy (opcjonalne). Wybór miasta zmieniono na SelectWoo. Dokument ubezpieczenia pojazdu przeniesiono do formularza dodawania pojazdu. Zaktualizowano synchronizację meta. |
| 27.03.2026 | 4.23.0 | Dodano przesyłanie dokumentów (4 typy), proces dodawania pojazdów, wybór tras filtrowany według miasta, ceny tras, pola pojemności i mechanizm ponownego przeglądu. |
| 19.03.2026 | 4.21.2 | Zaktualizowano stronę o szczegóły szyfrowania HMAC i synchronizacji meta. |
