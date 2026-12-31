---
id: notification-templates
title: "Szablony powiadomień"
sidebar_label: "Szablony powiadomień"
sidebar_position: 9
slug: /core-configuration/notification-templates
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

Zakładka Szablony powiadomień to centrum, w którym możesz dostosowywać, testować i przywracać całą treść e-maili (HTML) wysyłanych do klientów i administratorów, łącznie z powrotem do projektu „Złoty Standard”. Otwórz ją przez **MHM Rentiva > Ustawienia > Szablony powiadomień**. Jeśli pole jest puste, system używa układu Złoty Standard.

---

## 🛠️ Narzędzia zarządzania

W prawym górnym rogu strony znajdują się dwa kluczowe przyciski:
- **Ustawienia e-mail:** Zapewniają szybki dostęp do ustawień globalnych, takich jak nazwa nadawcy i kolor.
- **Przywróć Gold Standard:** Służy do naprawiania błędów w szablonach lub powrotu do oryginalnego, profesjonalnego projektu.

---

## 📂 Kategorie szablonów

Powiadomienia są pogrupowane w zakładkach:

### 1. Powiadomienia o rezerwacjach
Podstawowe wiadomości związane z procesem wynajmu klienta. Każda ma własny przełącznik **Włączono** (tam, gdzie ma to zastosowanie), pola **Temat** i **Treść (HTML)**:
- **E-mail o nowej rezerwacji:** Wysyłany do klienta po utworzeniu rezerwacji. Jego domyślny temat to „Otrzymano rezerwację: #…” — rezerwacja została otrzymana, ale nie jest jeszcze potwierdzona; potwierdzenie dociera do klienta w e-mailu o zmianie statusu, gdy wpłynie płatność.
- **E-mail o zmianie statusu rezerwacji:** Aktualizacje statusu, takie jak Potwierdzona lub Oczekująca.
- **E-mail z powiadomieniem dla administratora:** Alert wysyłany do ciebie, gdy wpłynie nowa rezerwacja (adres odbiorcy wybierasz sam).
- **E-mail o automatycznym anulowaniu:** Wysyłany po upływie terminu płatności.
- **E-mail o ręcznym anulowaniu:** Wysyłany, gdy pracownicy anulują rezerwację.
- **E-mail o anulowaniu do ciebie:** kopia e-maila o anulowaniu trafiająca do administratora ma własny tekst, napisany dla ciebie zamiast sformułowań skierowanych do klienta.
- **Jedno powiadomienie na anulowanie** (od wersji 6.6.1): gdy rezerwacja zostanie anulowana w ramach procesu anulowania MHM Rentiva (anulowanie w Moim koncie, na ekranie zaliczki lub podczas weryfikacji zwrotu środków), otrzymujesz tylko powiadomienie o anulowaniu, a nie dodatkowo **Zmiana statusu (administrator)**. Zmiana statusu na ekranie edycji, automatyczne anulowanie i anulowane zamówienie WooCommerce nadal wysyłają **Zmiana statusu (administrator)**.
- **E-mail z przypomnieniem o odbiorze:** Wysyłany krótko przed odbiorem; zawiera odbiór i zwrot pojazdu.
- **E-mail powitalny dla klienta:** Wysyłany po pierwszej rezerwacji klienta.
- **E-maile dotyczące pozostałej kwoty:** cztery e-maile do klienta związane z płatnością online pozostałej kwoty (zobacz [Pozostała kwota](./payments.md#remaining-payment)). Każdy ma tylko przełącznik **Włączono**; ich tekstu nie edytuje się tutaj.
  - **Przypomnienie o płatności pozostałej kwoty (klient):** wysyłane 24 godziny przed terminem płatności.
  - **Anulowano: nie otrzymano pozostałej kwoty (klient):** wysyłany, gdy nieopłacona pozostała kwota powoduje anulowanie rezerwacji.
  - **Zmiana rezerwacji: pozostała kwota (klient):** wysyłany, gdy zmiana wprowadzona przez twój zespół przesuwa termin płatności; rezerwacja nie jest anulowana automatycznie.
  - **Płatność otrzymana po anulowaniu (klient):** wysyłany, gdy płatność wpłynie po anulowaniu rezerwacji.
  Sam odnośnik do płatności wysyła szablon **Odnośnik do płatności pozostałej kwoty (klient)**, gdy klikniesz **Wyślij odnośnik do płatności** przy rezerwacji.
- **E-maile z dokumentami wynajmu** (od wersji 6.6.0): trzy e-maile do klienta zawierające dokument rezerwacji, wysyłane, gdy przekazujesz najemcy dokument z pola **Dokumenty** lub **Wydanie i zwrot pojazdu** w rezerwacji (zobacz [Dokumenty wynajmu](../03-features-usage/rental-documents.md)):
  - **Kopia umowy wynajmu (klient):** kopia umowy zaakceptowanej przez najemcę.
  - **Protokół wydania pojazdu (klient):** zapis stanu pojazdu przy wydaniu.
  - **Protokół zwrotu pojazdu (klient):** zapis stanu pojazdu przy zwrocie.
- **E-maile dotyczące zapytania o wynajem** (od wersji 6.9.0): trzy e-maile do klienta dla opcji [Płatność przy odbiorze](./payments.md#pay-at-pickup). Są widoczne na liście, gdy wybrany jest ten rodzaj płatności, i możesz edytować ich temat oraz tekst. Zapytania oczekujące w chwili wybrania innego rodzaju płatności nadal je otrzymują.
  - **Otrzymano zapytanie o wynajem (klient):** wysyłany zamiast e-maila o nowej rezerwacji, gdy klient wyśle zapytanie.
  - **Zaakceptowano zapytanie o wynajem (klient):** wysyłany, gdy zatwierdzisz zapytanie.
  - **Odrzucono zapytanie o wynajem (klient):** wysyłany, gdy odrzucisz zapytanie lub nie odpowiesz na nie na czas.

Temat i treść widoczne w tych polach są dokładnie tym, co zostanie wysłane. Jeśli zapisałeś ekran ustawień z wcześniejszym domyślnym tematem, wyświetlany i używany jest nowy domyślny temat; temat napisany przez ciebie zostaje zachowany.

### 2. E-maile o zwrocie środków
Szablony przeznaczone dla procesów zwrotu środków:
- **E-mail o zwrocie środków do klienta:** Zwrócona kwota, numer rezerwacji i sposób, w jaki pieniądze trafią do klienta.
- **E-mail o zwrocie środków do administratora:** Informacje wysyłane do administratora na potrzeby księgowości i śledzenia operacyjnego.

Gdy zwrot środków jest wypłacany ręcznie (przelew bankowy, gotówka), klient otrzymuje e-mail MHM Rentiva „zwrot środków zostanie przekazany ci ręcznie” zamiast e-maila WooCommerce „twoje zamówienie zostało zwrócone”. Jeśli e-mail MHM Rentiva jest wyłączony lub rezerwacja nie ma prawidłowego adresu, e-mail WooCommerce jest wysyłany tak jak wcześniej. W przypadku zwrotu środków realizowanego samodzielnie przez bramkę płatności e-mail WooCommerce pozostaje bez zmian. Gdy potwierdzisz przekazanie zwrotu środków do rąk własnych, klient otrzyma drugi e-mail: „…twój zwrot środków został ci przekazany”, z numerem referencyjnym przekazania, jeśli go wpisałeś.

### 3. Powiadomienia o wiadomościach i dla sprzedawców (Pro)
> Te zakładki pojawiają się, gdy **MHM Rentiva Pro** jest aktywne.

- **Powiadomienia o wiadomościach:** Alert o nowej wiadomości dla pracowników, e-mail z odpowiedzią do klienta i automatyczne potwierdzenie otrzymania.
- **Powiadomienia dla sprzedawców:** E-maile dla marketplace’u sprzedawców. Jego część **Powiadomienia o rezerwacjach** (**Nowa rezerwacja (sprzedawca)** i **Zmiana statusu rezerwacji (sprzedawca)**) akceptuje następujące symbole zastępcze: `{{customer.name}}`, `{{vehicle.title}}`, `{{booking.display_id}}`, `{{booking.pickup_date}}`, `{{booking.return_date}}`, `{{booking.total_price}}`, `{{booking.service_type_label}}` (rodzaj usługi, **Wynajem samochodów** lub **Transfer**), `{{booking.payment_status_label}}` i `{{status_change.new_status_label}}`. Treść napisana przez ciebie nie zawiera tabeli trasy transferu; domyślny szablon wyświetla ją dla transferów.
- Zmiana statusu wprowadzona przez samego sprzedawcę nie jest mu odsyłana e-mailem. Zmiana wprowadzona przez system (anulowanie wygasłej rezerwacji, zakończenie) zawsze trafia do sprzedawcy.
- Szablony **Konto sprzedawcy** (edytujesz je w polach **Temat** i **Treść (HTML)**; nie mają przełącznika **Włączono**): **Sprzedawca zatwierdzony**, **Sprzedawca odrzucony**, **Sprzedawca zawieszony**, **Ostrzeżenie od witryny** (wysyłane tylko do sprzedawcy, gdy witryna go ostrzega), **Anulowano status sprzedawcy** (wysyłany jednorazowo, gdy witryna anuluje status sprzedawcy i blokuje konto), **Dane bankowe zapisane przez witrynę** (wysyłany do sprzedawcy z anulowanym statusem za każdym razem, gdy witryna zapisze jego dane bankowe), **Otrzymano wniosek** i **Nowy wniosek (administrator)**.
- **E-maile dotyczące transferów (Pro).** Są wysyłane przez proces transferu. Nie mają przełącznika **Włączono**, a ich tekstu nie edytuje się na tej stronie: **Nakładanie się opóźnienia lotu (sprzedawca)** i **Nakładanie się opóźnienia lotu (administrator)** (zgłoszone opóźnienie lotu koliduje z następną rezerwacją pojazdu), **Zmiana pojazdu (klient)** (pyta klienta o pojazd zastępczy), **Zmiana pojazdu (sprzedawca i administrator)** (odpowiedź klienta lub potwierdzenie zespołu) oraz **Telefon do klienta (sprzedawca i administrator)** (do wydania zostało mniej niż dwie godziny, a klient nie wyraził zgody).

### 4. Podgląd e-maila
Zobacz poniżej.

---

## 🔍 Podgląd i testowanie e-maili

Użyj zakładki **Podgląd e-maila**, aby sprawdzić bieżący stan szablonów:
- **Podgląd na żywo:** Pokazuje, jak e-mail będzie wyglądał w skrzynce odbiorczej klienta.
- **Wyślij test:** Wybierz konkretny szablon i wyślij „Testowy e-mail” na dowolny adres, aby sprawdzić dostarczanie.

---

## 🎨 Pola i przyciski w szablonach

Treść szablonu może zawierać pola (`div`), odnośniki w stylu przycisków (klasa `cta-button`) i drobny druk. Zachowują one swoją klasę i styl w e-mailu, dzięki czemu przycisk lub pole informacyjne wyświetla się zgodnie z projektem, a nie jako zwykły odnośnik. Skrypty, procedury obsługi zdarzeń i adresy skryptów nadal są usuwane. Programiści mogą rozszerzyć dozwolony HTML za pomocą filtra `mhmrentiva_email_layout_allowed_html` (zobacz [Hooki i filtry](../04-developer/core/hooks-and-filters.md)).

---

## 🏷️ Dostępne tagi dynamiczne (symbole zastępcze)

Dodaj poniższe kody w nawiasach `{}` w treści szablonu, aby dane były uzupełniane automatycznie. Lista tagów jest też wyświetlana nad każdą zakładką. Pełna lista znajduje się na stronie [E-maile i powiadomienia](./emails.md):
- `{booking_id}`: Numer rezerwacji.
- `{vehicle_title}`: Nazwa pojazdu.
- `{pickup_date}` / `{dropoff_date}`: Daty.
- `{pickup_time}` / `{return_time}`: Godziny.
- `{pickup_datetime}` / `{return_datetime}`: Data i godzina razem (sama data, jeśli godzina nie jest zapisana).
- `{total_price}`: Łączna kwota.
- `{contact_name}` / `{salutation_name}`: Imię i nazwisko klienta; drugi tag jest przeznaczony do powitań i wyświetla „szanowny kliencie”, gdy brak imienia.
- `{site_name}`: Nazwa twojej witryny.
- Tylko w trzech e-mailach dotyczących zapytania o wynajem: `{request_reference}` (numer rezerwacji, z nazwą pojazdu, gdy wysłano zapytanie o kilka pojazdów jednocześnie), `{request_deadline}` (ostateczny termin odpowiedzi), `{request_due_label}` i `{request_due}` (etykieta i kwota do zapłaty przy odbiorze) oraz `{request_note_received}`, `{request_note_approved}`, `{request_note_declined}` (zdanie dotyczące płatności, na przykład „Teraz nie ma nic do zapłaty.”).

**Wartości są wyświetlane jako tekst.** To, co tag wstawia do treści e-maila (imię i nazwisko klienta, nazwa pojazdu, wiadomość), jest wyświetlane jako tekst, a nie jako HTML, więc odnośnik lub znaczniki wpisane w imieniu nie stają się odnośnikiem w e-mailu. Tagi, których nazwa kończy się na `url` (na przykład `{my_account_url}`), są oczyszczane jako adres odnośnika. Wiersz tematu pozostaje bez zmian. Zapisane treści e-maili MHM Rentiva Pro (e-maile dla sprzedawców, o wiadomościach, wypłatach i pojazdach) działają tak samo od wersji Pro 6.7.2.

**Termin przelewu bankowego.** Gdy automatyczne anulowanie jest włączone, e-mail o rezerwacji do klienta dla zamówienia opłacanego przelewem bankowym kończy się terminem, do którego należy wysłać przelew. Jest on dodawany po treści, więc edytowana treść go zachowuje (zobacz [Płatności](./payments.md)).

![E-mail o rezerwacji z terminem przelewu bankowego](/img/docs/screens/email-transfer-deadline.webp)

*E-mail o rezerwacji opłacanej przelewem bankowym, kończący się tekstem „Wyślij przelew do”*

---

## ✉️ Wysyłanie e-maila do klienta z poziomu rezerwacji

Na ekranie edycji rezerwacji pole **Wyślij e-mail do klienta** pozwala wybrać typ — Potwierdzenie rezerwacji, Przypomnienie o rezerwacji, Anulowanie rezerwacji lub Wiadomość niestandardowa. Temat i treść są tu uzupełniane z szablonu i możesz je zmienić przed wysłaniem. Niezmieniony szablon zostaje wysłany dokładnie tak jak e-mail automatyczny; jeśli zmienisz temat, stanie się on tytułem e-maila. Jeśli wysyłanie jest wyłączone lub włączony jest tryb testowy, pole cię o tym poinformuje; jeśli klient wyłączył powiadomienia, dodawana jest uwaga. Wysyłka jest zapisywana w historii rezerwacji.

---

![Zakładka Ustawienia > Szablony powiadomień](/img/docs/screens/settings-email-templates.webp)

*Zakładka Ustawienia > Szablony powiadomień, lista szablonów i narzędzie podglądu*

---

### Podsumowanie sekcji
- Zacznij od profesjonalnego projektu e-maila, korzystając ze **Złotego Standardu**.
- Personalizuj wiadomości za pomocą **tagów dynamicznych**.
- Używaj **narzędzia podglądu**, aby poprawić błędy przed publikacją.

### Dziennik zmian
| Data | Wersja | Uwaga |
| :--- | :--- | :--- |
| 29.12.2026 | 6.9.0 | Trzy e-maile dotyczące zapytania o wynajem i ich tagi. |
| 15.12.2026 | 6.6.1 | Anulowanie w ramach procesu anulowania MHM Rentiva wysyła administratorowi jedno powiadomienie zamiast dwóch. |
| 14.12.2026 | 6.6.0 | Dodano trzy e-maile z dokumentami wynajmu: Kopia umowy wynajmu, Protokół wydania pojazdu i Protokół zwrotu pojazdu (klient). |
| 03.12.2026 | 6.5.2 / Pro 6.7.2 | Wartości tagów wyświetlane jako tekst; termin przelewu bankowego na końcu e-maila o rezerwacji. |
| 02.12.2026 | 6.5.1 | Kopia e-maila o anulowaniu dla administratora ma własny tekst. |
| 01.12.2026 | 6.5.0 | Dodano cztery e-maile dotyczące pozostałej kwoty, pola i przyciski w szablonach oraz listę symboli zastępczych dla sprzedawców. |
| 18.11.2026 | 6.4.0 | Udokumentowano typy szablonów, tagi daty i godziny, `{salutation_name}`, temat nowej rezerwacji „Otrzymano rezerwację”, e-maile o zwrocie środków dla zwrotów ręcznych oraz pole „Wyślij e-mail do klienta”. |
| 23.04.2026 | 4.27.2 | Dodano tłumaczenie angielskie. |
| 19.03.2026 | 4.21.2 | Utworzono dokumentację Szablonów powiadomień z 4 zakładkami i szczegółami narzędzia podglądu. |
