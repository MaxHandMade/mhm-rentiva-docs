---
id: messages-rest-endpoints
title: "API wiadomości i komunikacji (Messages REST)"
sidebar_label: "Wiadomości REST"
sidebar_position: 70
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Cel
API wiadomości opisuje trasy REST, na których opiera się ekran Wiadomości administratora. Klienci i sprzedawcy nie korzystają z REST: ich ekrany (Moje konto i panel sprzedawcy) są renderowane na serwerze.
:::

# 💬 API wiadomości i komunikacji

Trasy wymagają **MHM Rentiva Pro** z licencją obejmującą wiadomości; bez niej nie są rejestrowane. Znajdują się w przestrzeni nazw `mhm-rentiva/v1`, a każda trasa wymaga uprawnienia `manage_options` (zalogowany administrator z nonce REST).

---

## 🏗️ 1. Konwersacje i identyfikatory

Konwersacja to wiadomość główna z odpowiedziami pod nią. Każda trasa przyjmuje ID konwersacji i działa na jej wiadomości głównej: podanie ID odpowiedzi działa na jej konwersacji, a ID dowolnego innego wpisu (na przykład rezerwacji) zwraca 404.

Miejsce rejestracji: `MHMRentiva\Admin\Messages\REST\Messages::register()`

---

## 👨‍💼 2. Trasy administratora

| Endpoint | Metoda | Funkcja |
|---|---|---|
| `/messages` | `GET` | Wyświetla listę konwersacji, domyślnie 20 na stronę. |
| `/messages/{id}` | `GET` | Zwraca jedną konwersację ze wszystkimi jej wiadomościami. |
| `/messages/{id}` | `DELETE` | Przenosi konwersację do kosza. Zwraca `200` z `trashed: false`, gdy nie udało się jej przenieść. |
| `/messages/{id}/reply` | `POST` | Wysyła odpowiedź administratora; `close_thread` jednocześnie zamyka konwersację. |
| `/messages/{id}/status` | `POST` | Ustawia status (`pending`, `answered`, `closed`) lub, z `reopen: true`, ponownie otwiera zamkniętą konwersację. |
| `/messages/{id}/meta` | `POST` | Ustawia `priority` i/lub `category`. Nieznana wartość zwraca `400`. |
| `/messages/{id}/read` | `POST` | Oznacza konwersację jako przeczytaną dla witryny. |
| `/messages/{id}/report/close` | `POST` | Zamyka otwarte zgłoszenie od klienta lub sprzedawcy; sama konwersacja pozostaje bez zmian. |
| `/messages/bulk` | `POST` | Stosuje jedną akcję do maksymalnie 100 konwersacji: `status:pending`, `status:answered`, `status:closed` lub `trash`. |

### Filtry listy

`GET /messages` przyjmuje następujące parametry:

| Parametr | Wartości |
|---|---|
| `status` | puste, `pending`, `answered` lub `closed` |
| `box` | puste (wszystkie), `own`, `general`, `vendor`, `reported`, `waiting` (24 godziny bez odpowiedzi) |
| `category`, `priority` | klucz z ustawień Wiadomości |
| `search` | zwykły tekst |
| `page`, `per_page` | `per_page` od 1 do 100 |

Odpowiedź zawiera `items`, `total`, `pages`, `page`, `counts` (dla każdego statusu), `box_counts` (dla każdej skrzynki) i `stats` (`pending`, `unread`, `answered`, `total`).

### Odpowiedź akcji zbiorczej

Każde ID otrzymuje własny wynik: `{ "id": 45, "ok": true }` lub `{ "id": 45, "ok": false, "error": "not_found" }` / `"not_allowed"`. Konwersacja osiągnięta przez dwa ID jest zmieniana raz. Akcje zbiorcze nie wysyłają e-maili.

---

## 👤 3. Trasy klienta i sprzedawcy — usunięte

Wcześniejsze wersje wymieniały trasy `/customer/messages*` i `/customer/bookings` dla ekranów klienta. Już nie istnieją. Żądanie do nich zwraca 404; ekrany odczytują dane na serwerze. Jeśli integracja z nich korzystała, odczytuj konwersacje za pomocą powyższych tras administratora albo oprzyj się na akcji PHP `mhmrentiva_message_created` i `mhmrentiva_message_reported` (ID konwersacji i strona, która dokonała zgłoszenia).

---

## 🛡️ 4. Uprawnienia i bezpieczeństwo

1. **Sprawdzanie roli:** każda trasa jest dostępna tylko dla użytkowników z `manage_options`.
2. **Zwykły tekst:** wiadomość jest zapisywana i zwracana jako zwykły tekst; znaczniki są usuwane przy zapisie.
3. **Maskowanie danych kontaktowych:** z tego, co klient i sprzedawca piszą do siebie nawzajem, usuwane są numery telefonów, adresy e-mail i linki do czasu potwierdzenia rezerwacji. Trasy administratora zwracają również to, co zostało ukryte, aby można było przeczytać obie wersje.

---

## 📤 5. Przykład odpowiedzi (jedna konwersacja)

```json
{
  "id": 45,
  "subject": "Regarding Vehicle Booking",
  "status": "pending",
  "kind": "vendor",
  "messages": [
    {
      "id": 46,
      "author_type": "customer",
      "author_name": "Ahmet Y.",
      "content_text": "Is a child seat available in the vehicle?",
      "date_iso": "2026-03-19T14:30:00+00:00"
    }
  ]
}
```

Rzeczywista odpowiedź zawiera również priorytet i kategorię, kartę klienta, powiązaną rezerwację, pojazd, sprzedawcę (w przypadku konwersacji ze sprzedawcą — z liczbą aktywnych ostrzeżeń) oraz stan zgłoszenia.

## Podsumowanie sekcji
- REST wiadomości służy wyłącznie do ekranu Wiadomości administratora.
- Trasy klienta i sprzedawcy zostały usunięte; ich ekrany działają na serwerze.
- Każda trasa wymaga `manage_options` i wersji Pro.

## Dziennik zmian
| Data | Wersja | Uwaga |
|---|---|---|
| 01.12.2026 | Pro 6.7.0 | Strona przepisana zgodnie z rzeczywistymi trasami (`/messages…`); usunięto `/customer/messages*` i `/customer/bookings`; dodano filtr `box` i trasy zgłoszeń. |
| 23.04.2026 | 4.27.2 | Dodano tłumaczenie angielskie. |
| 19.03.2026 | 4.21.2 | Dodano architekturę wątków, kontrolę własności i sformatowaną strukturę odpowiedzi. |
