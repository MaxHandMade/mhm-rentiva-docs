---
id: emails
title: "E-maile i powiadomienia"
sidebar_label: "Konfiguracja e-maili"
sidebar_position: 5
slug: /core-configuration/emails
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

MHM Rentiva zawiera system powiadomień e-mail, który na każdym etapie procesu rezerwacji informuje zarówno administratora, jak i klienta. Dane nadawcy i wygląd e-maili ustawisz w **MHM Rentiva > Ustawienia > Adres e-mail**, a treść każdego e-maila edytujesz w **MHM Rentiva > Ustawienia > Szablony powiadomień**.

---

## 📧 Ogólna konfiguracja e-maili

Skonfiguruj podstawowe ustawienia, aby wszystkie e-maile wyglądały profesjonalnie (opis wszystkich pól znajdziesz w sekcji [Konfiguracja e-maili](./email-configuration.md)):
- **Nazwa nadawcy i e-mail nadawcy:** nazwa i adres, które klienci zobaczą w swojej skrzynce odbiorczej.
- **Obrazek nagłówka (adres URL logo):** logo firmy wyświetlane u góry e-maili.
- **Kolor podstawowy:** kolor przycisków i nagłówków dopasowany do Twojej marki.

:::important Zalecenie dotyczące SMTP
Domyślna funkcja WordPressa `mail()` często sprawia, że e-maile trafiają do folderu „Spam”. Aby zapewnić niezawodne dostarczanie, zdecydowanie zalecamy podłączenie serwera SMTP — np. SendGrid, Mailgun lub własnego — za pomocą wtyczki takiej jak **WP Mail SMTP**.
:::

---

## 📝 Zmienne szablonów (symbole zastępcze)

Użyj poniższych znaczników dynamicznych, aby spersonalizować szablony. Podczas wysyłania e-maila system zastępuje te znaczniki rzeczywistymi danymi. W treści e-maila wartości są wstawiane jako tekst (link lub kod znaczników wpisany w imieniu pozostaje zwykłym tekstem); znaczniki kończące się na `url` są oczyszczane jako adresy linków:

| Znacznik | Opis |
| :--- | :--- |
| `{salutation_name}` | Imię klienta do powitania („`Dear {salutation_name},`”). Gdy rezerwacja nie zawiera imienia, wstawiany jest tekst „szanowny kliencie”, dzięki czemu klient nigdy nie przeczyta „Drogi ,”. |
| `{contact_name}` / `{customer_name}` | Imię i nazwisko klienta. |
| `{contact_email}` | Adres e-mail klienta. |
| `{booking_id}` | Numer rezerwacji wyświetlany klientowi (numer zamówienia, jeśli istnieje). |
| `{vehicle_title}` | Nazwa wynajmowanego pojazdu. |
| `{pickup_date}` | Data odbioru. |
| `{dropoff_date}` / `{return_date}` | Data zwrotu. |
| `{pickup_time}` | Godzina odbioru. |
| `{return_time}` / `{dropoff_time}` | Godzina zwrotu. |
| `{pickup_datetime}` | Data i godzina odbioru razem, np. „01/07/2099, 10:00”. Gdy godzina nie jest zapisana, wstawiana jest sama data. |
| `{return_datetime}` / `{dropoff_datetime}` | Data i godzina zwrotu razem; sama data, gdy godzina nie jest zapisana. |
| `{total_price}` | Całkowity koszt wynajmu (z symbolem waluty). |
| `{status}` | Status rezerwacji. |
| `{site_name}` | Nazwa Twojej witryny. |
| `{site_url}` | Adres Twojej witryny. |
| `{my_account_url}` | Strona Moje konto klienta. |

E-maile dotyczące zwrotu środków obsługują także `{amount}`, `{currency}` i `{reason}`.

:::info Daty i godziny
Daty i godziny w e-mailach są zgodne z formatem daty, formatem godziny, strefą czasową i językiem Twojej witryny (**Ustawienia > Ogólne** w WordPressie), a domyślne e-maile dotyczące rezerwacji wyświetlają datę razem z godziną obok niej. E-mail z przypomnieniem zawiera zarówno odbiór, jak i zwrot pojazdu, a e-mail o anulowaniu również wyświetla daty.
:::

---

## 🧪 Testowanie i podgląd

Zawsze sprawdzaj zmiany w szablonach przed ich opublikowaniem:
1. **Podgląd:** użyj karty **Podgląd e-maila** na stronie Szablony powiadomień, aby zobaczyć projekt w przeglądarce.
2. **Wyślij testowy e-mail:** wyślij prawdziwą wiadomość testową na wskazany adres e-mail, aby sprawdzić, jak wyświetla się na urządzeniach mobilnych.

---

![Ustawienia > karta Szablony powiadomień, edytor szablonów](/img/docs/screens/settings-email-templates.webp)

*MHM Rentiva > Ustawienia > karta Szablony powiadomień — ekran edytora szablonów*

---

## Uwaga techniczna: dziennik e-maili

Gdy opcja **Włącz dziennik komunikacji** jest włączona, wtyczka zapisuje wysłane e-maile jako własny typ treści (CPT) `EmailLog`. Jeśli klient twierdzi, że „nie otrzymał e-maila”, możesz sprawdzić w panelu administracyjnym WordPressa, czy e-mail został wysłany, przeglądając te wpisy.

```php
// Use the Mailer class for programmatic email sending:
Mailer::send($to, $subject, $template_id, $data);
```

---

### Podsumowanie sekcji
- **Korzystanie z SMTP** ma kluczowe znaczenie dla skutecznego dostarczania.
- Szablony można personalizować za pomocą **znaczników dynamicznych**.
- Wszystkie wysyłki można śledzić w dzienniku e-maili.

### Historia zmian
| Data | Wersja | Uwagi |
| :--- | :--- | :--- |
| 03.12.2026 | 6.5.2 | Wartości znaczników wstawiane jako tekst w treści e-maila. |
| 18.11.2026 | 6.4.0 | Lista symboli zastępczych jest teraz zgodna z wtyczką (dodano `{salutation_name}` oraz znaczniki godziny i daty z godziną; usunięto `{vehicle_name}` i `{site_title}`, ponieważ nie są obsługiwane); data i godzina są zgodne z formatem witryny; poprawiono nazwy ustawień. |
| 23.04.2026 | 4.27.2 | Dodano tłumaczenie angielskie. |
| 18.03.2026 | 4.21.2 | Treść zaktualizowana do modelu hybrydowego; dodano uwagi dotyczące SMTP. |
| 26.02.2026 | 4.21.0 | Utworzono pierwszą wersję. |
