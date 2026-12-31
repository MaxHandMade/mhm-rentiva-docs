---
id: payment-settings
title: "Architektura klasy PaymentSettings (interfejs i integracja)"
sidebar_label: "Ustawienia płatności (techniczne)"
sidebar_position: 5
---

![Wersja](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Dokumentacja](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Aktualizacja](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Cel
Ta strona wyjaśnia architekturę ustawień płatności w MHM Rentiva oraz to, jak klasa `PaymentSettings` tworzy pomost do **WooCommerce** w zakresie zarządzania bramkami płatności — zamiast zarządzać nimi bezpośrednio.
:::

# 💳 Klasa PaymentSettings

MHM Rentiva kieruje się zasadą „Nie wymyślaj koła na nowo” w kwestii bezpieczeństwa i elastyczności płatności, przekazując całe przetwarzanie płatności do warstwy **WooCommerce**. `PaymentSettings` to centrum kontroli, które nadzoruje kondycję tej integracji.

---

## 🏗️ Strategia architektoniczna: delegowanie

Rdzeń MHM Rentiva nie przetwarza bezpośrednio danych kart kredytowych ani danych bankowych. Zamiast tego:
1.  **Frontend:** Po wypełnieniu formularza rezerwacji tworzone jest zamówienie WooCommerce.
2.  **PaymentSettings:** Ta klasa sprawdza, czy WooCommerce jest aktywne, i kieruje administratora do właściwego miejsca w ustawieniach WC.
3.  **Zgodność z przepisami:** Dane płatności są przechowywane zgodnie ze standardami WC; MHM Rentiva odwołuje się jedynie do identyfikatora transakcji.

---

## 🛡️ Monitorowanie stanu integracji

Metoda `render_payment_section_description()` w czasie rzeczywistym weryfikuje, czy system może przyjmować płatności:

```php
// Is WooCommerce loaded?
if ( class_exists( 'WooCommerce' ) ) {
    // Quick link to WC Settings and Status Active badge
} else {
    // Critical warning prompting the admin to install WC
}
```

---

## 🔗 Rejestracja i Settings API

`PaymentSettings` jest rejestrowana jako sekcja na centralnej stronie ustawień MHM Rentiva (`SettingsCore::PAGE`).

-   **ID sekcji:** `mhmrentiva_general_payment_section`
-   **Hook:** `admin_init` (za pośrednictwem centralnej klasy `SettingsManager`).

---

## 📋 Powiązane klasy

Ustawienia płatności nie ograniczają się wyłącznie do tej klasy; ustawienia operacyjne są rozproszone w następujących klasach:

| Klasa | Odpowiedzialność |
| :--- | :--- |
| `WooCommerceBridge` | Mapowania produktów i zamówień. |
| `EmailSettings` | Konfiguracja e-maili z potwierdzeniem po płatności. |
| `MaintenanceSettings` | Ograniczanie liczby żądań i reguły bezpieczeństwa na stronach płatności. |

## Podsumowanie sekcji
- MHM Rentiva nie zarządza bramkami płatności; wykorzystuje **WooCommerce** jako silnik.
- `PaymentSettings` wizualizuje ustawienia i stan połączenia tego pomostu.
- Ustawienia specyficzne dla bramek (iyzico, Stripe itp.) zawsze konfiguruje się przez WC.

## Historia zmian
| Data | Wersja | Uwaga |
|---|---|---|
| 23.04.2026 | 4.27.2 | Dodano tłumaczenie na język angielski. |
| 19.03.2026 | 4.21.2 | Stronę napisano od nowa, aby odzwierciedlała strategię delegowania do WooCommerce. |
