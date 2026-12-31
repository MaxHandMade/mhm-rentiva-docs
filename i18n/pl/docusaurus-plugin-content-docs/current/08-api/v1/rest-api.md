---
id: rest-api-v1
title: "Przegląd REST API v1"
sidebar_label: "REST API"
sidebar_position: 10
---

![Wersja](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Dokumentacja](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Aktualizacja](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Cel
REST API v1 MHM Rentiva udostępnia podstawowe punkty końcowe do integracji z systemami zewnętrznymi, obsługi aplikacji mobilnych i operacji asynchronicznych. Wszystkie punkty końcowe są udostępniane w przestrzeni nazw `wp-json/mhm-rentiva/v1`.
:::

# 🌐 Struktura REST API v1

Warstwa API v1 zapewnia bezpieczny i szybki dostęp do danych przy zachowaniu zgodności wstecznej.

---

## 🔑 1. Uwierzytelnianie i bezpieczeństwo

Dostęp do punktów końcowych API zapewniają trzy różne metody, zależnie od rodzaju operacji:

| Metoda | Zastosowanie | Szczegóły |
|---|---|---|
| **Publiczna** | Lokalizacje, dostępność | Dane publicznie dostępne nie wymagają uwierzytelniania. |
| **Nonce** | Interakcje AJAX/Web | Wymagana weryfikacja nagłówka/parametru `_wpnonce`. |
| **Klucz API** | Integracje z usługami zewnętrznymi | Uwierzytelnianie przez `X-Rentiva-API-Key` lub Bearer Token. |

---

## 🚀 2. Podstawowe punkty końcowe

### A. Stan systemu (`/health`)
- **Metoda:** `GET`
- **Funkcja:** Sprawdza istnienie tabel bazy danych, wersję wtyczki i status licencji.
- **Odpowiedź:** `{"status": "ok", "version": "4.21.2"}`

### B. Usługi lokalizacji (`/locations`)
- **Metoda:** `GET`
- **Funkcja:** Zwraca zdefiniowane aktywne lokalizacje dla modułów rezerwacji i transferów.
- **Parametry:** `?type=airport`, `?city=istanbul`

### C. Dostępność i ceny (`/availability`)
- **Metoda:** `POST`
- **Funkcja:** Sprawdza dostępność dla określonych dat i identyfikatora pojazdu oraz oblicza cenę netto za pomocą silnika cen (Pricing Engine).
- **Dane wejściowe:** `vehicle_id`, `pickup_date`, `return_date`

---

## 🛡️ 3. Warstwa bezpieczeństwa (AuthHelper)

`AuthHelper` jest używany przy wszystkich operacjach „zapisu” (POST/PUT/DELETE):
- **Ograniczanie liczby żądań:** Limit żądań na minutę dla każdego klucza API.
- **Weryfikacja HMAC:** Gwarantuje integralność danych w wywołaniach zwrotnych webhooków.

---

## 📊 4. Format odpowiedzi i błędów

System zwraca standardowe odpowiedzi JSON:

```json
{
  "success": true,
  "data": { ... },
  "message": "İşlem başarılı."
}
```

W przypadku błędu:
```json
{
  "success": false,
  "error_code": "INVALID_PARAMS",
  "message": "Eksik parametre gönderildi."
}
```

---

## ⚛️ 5. Punkty końcowe Admin React SPA (v4.36.0+)

Od wersji v4.36.0 wszystkie główne strony panelu administracyjnego zostały przeniesione do aplikacji React SPA. Każdą stronę obsługuje dedykowany kontroler REST. Wszystkie punkty końcowe wymagają uprawnienia `manage_options`.

### Kokpit (v4.36.0)

| Metoda | Punkt końcowy | Opis |
| :--- | :--- | :--- |
| `GET` | `/dashboard/stats` | Karty KPI: łączna liczba rezerwacji, przychód, aktywne pojazdy, klienci |
| `GET` | `/dashboard/recent-bookings` | Widżet ostatnich rezerwacji z paginacją |
| `GET` | `/dashboard/recent-transfers` | Przegląd nadchodzących transferów |

### Raporty (v4.37.x)

| Metoda | Punkt końcowy | Opis |
| :--- | :--- | :--- |
| `GET` | `/reports/overview` | Zbiorcze statystyki ze wszystkich kart |
| `GET` | `/reports/revenue` | Dane wykresu słupkowego przychodów + szczegółowa lista dzienna |
| `GET` | `/reports/bookings` | Rozkład statusów rezerwacji |
| `GET` | `/reports/vehicles` | Wskaźniki KPI wydajności pojazdów + najlepsze pojazdy |
| `GET` | `/reports/customers` | Wykres cyklu życia klienta + metryki podsumowujące |

Wszystkie punkty końcowe raportów akceptują `?start_date=YYYY-MM-DD&end_date=YYYY-MM-DD` do filtrowania według zakresu dat.

### Klienci (v4.39.0)

| Metoda | Punkt końcowy | Opis |
| :--- | :--- | :--- |
| `GET` | `/customers` | Lista z paginacją — obsługuje `?search=`, `?sort_by=`, `?sort_order=`, `?page=` |
| `GET` | `/customers/{id}` | Szczegóły pojedynczego klienta (liczba rezerwacji, łączne wydatki, pierwsza/ostatnia rezerwacja) |
| `DELETE` | `/customers/bulk` | Usuwanie zbiorcze — przyjmuje tablicę `ids[]` w treści żądania |

### Wiadomości (v4.40.0)

| Metoda | Punkt końcowy | Opis |
| :--- | :--- | :--- |
| `GET` | `/messages` | Skrzynka odbiorcza z paginacją — filtrowanie według statusu, priorytetu, kategorii |
| `GET` | `/messages/{id}` | Widok wątku pojedynczej wiadomości |
| `POST` | `/messages/{id}/reply` | Wysłanie odpowiedzi w wątku |
| `POST` | `/messages/{id}/status` | Aktualizacja statusu wiadomości (oczekująca/odpowiedziana/zamknięta) |

### Zgłoszenia sprzedawców (v4.40.0)

| Metoda | Punkt końcowy | Opis |
| :--- | :--- | :--- |
| `GET` | `/vendor-reports` | Lista z paginacją — filtrowanie według statusu i typu kontekstu |
| `GET` | `/vendor-reports/{id}` | Szczegóły pojedynczego zgłoszenia z pełnym opisem i historią audytu |
| `POST` | `/vendor-reports/{id}/resolve` | Oznaczenie jako rozwiązane (zależnie od kontekstu zwalnia lub nakłada karę) |
| `POST` | `/vendor-reports/{id}/reject` | Odrzucenie zgłoszenia (wywołuje odroczoną karę dla kontekstu vehicle_action) |

### Zarządzanie sprzedawcami (v4.40.0)

| Metoda | Punkt końcowy | Opis |
| :--- | :--- | :--- |
| `GET` | `/vendor-management/applications` | Oczekujące wnioski sprzedawców |
| `GET` | `/vendor-management/vendors` | Lista aktywnych sprzedawców z wyszukiwaniem/filtrowaniem |
| `GET` | `/vendor-management/{id}` | Szczegóły sprzedawcy (zamaskowany IBAN, dokumenty, statystyki) |
| `POST` | `/vendor-management/{id}/approve` | Zatwierdzenie oczekującego wniosku |
| `POST` | `/vendor-management/{id}/reject` | Odrzucenie oczekującego wniosku |
| `POST` | `/vendor-management/{id}/suspend` | Zawieszenie aktywnego sprzedawcy |
| `POST` | `/vendor-management/{id}/unsuspend` | Cofnięcie zawieszenia sprzedawcy (v4.43.0) |
| `GET` | `/vendor-management/{id}/audit-log` | Dziennik audytu prowizji + kar (v4.43.0) |

### Eksport (v4.52.0)

| Metoda | Punkt końcowy | Opis |
| :--- | :--- | :--- |
| `GET` | `/admin/export/history` | Dziennik eksportu z paginacją — oparty na transientach, maks. 50 wpisów, TTL 1 tydzień |
| `DELETE` | `/admin/export/{id}` | Usunięcie określonego wpisu z historii eksportu |
| `POST` | `/admin/export/preview` | Łączna liczba rekordów + próbka 5 wierszy dla wybranego typu wpisu i filtrów dat |

---

## Podsumowanie sekcji
- API v1 działa w ramach `mhm-rentiva/v1`.
- Metoda uwierzytelniania zależy od krytyczności operacji.
- Wszystkie operacje są audytowane za pomocą centralnych `AuthHelper` i `ErrorHandler`.
- Wszystkie punkty końcowe Admin React SPA (v4.36.0+) wymagają uprawnienia `manage_options`.

## Historia zmian
| Data | Wersja | Uwagi |
| :--- | :--- | :--- |
| 12.05.2026 | 4.52.0 | Kontroler REST eksportu: `/admin/export/history`, `/admin/export/{id}`, `/admin/export/preview`. |
| 07.05.2026 | 4.43.0 | Dodano punkty końcowe `/vendor-management/{id}/unsuspend` + `/vendor-management/{id}/audit-log`. |
| 06.05.2026 | 4.40.0 | Dodano kontrolery REST wiadomości, zgłoszeń sprzedawców i zarządzania sprzedawcami (12 nowych punktów końcowych). |
| 10.04.2026 | 4.39.0 | Kontroler REST klientów: `GET /customers`, `/customers/{id}`, `DELETE /customers/bulk`. |
| 05.04.2026 | 4.37.x | Kontroler REST raportów: 5 punktów końcowych kart z filtrem zakresu dat. |
| 10.05.2026 | 4.36.0 | Kontroler REST kokpitu: /dashboard/stats, /dashboard/recent-bookings, /dashboard/recent-transfers. |
| 23.04.2026 | 4.27.2 | Dodano tłumaczenie angielskie. |
| 19.03.2026 | 4.21.2 | Zaktualizowano architekturę API v1 i warstwy bezpieczeństwa. |
