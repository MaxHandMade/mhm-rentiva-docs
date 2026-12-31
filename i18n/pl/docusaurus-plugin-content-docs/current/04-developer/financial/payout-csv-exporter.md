---
id: payout-csv-exporter
title: "Eksporter wypłat do CSV (raportowanie)"
sidebar_label: "Eksporter wypłat do CSV"
sidebar_position: 13
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Funkcja Pro
Ta strona opisuje funkcję dodatku **MHM Rentiva Pro**. Nie jest ona częścią darmowej
edycji Lite dostępnej na WordPress.org i wymaga zainstalowania wersji Pro obok Lite oraz ważnej licencji.
Pełny podział znajdziesz w sekcji [Edycje — Lite a Pro](/docs/), a wersję Pro możesz kupić na [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Cel
Ta strona opisuje działanie techniczne oraz zasady bezpieczeństwa danych komponentu `PayoutCsvExporter`, który umożliwia zbiorczy eksport finansowych rekordów wypłat.
:::

# 📊 Eksporter wypłat do CSV

`PayoutCsvExporter` to klasa narzędziowa, z której korzystają administratorzy, aby audytować historię wypłat lub pobierać zbiorcze dane na potrzeby integracji bankowych. Przesyła dane strumieniowo bezpośrednio do przeglądarki bez ładowania ich do pamięci, co zapewnia wysoką wydajność.

---

## 🛠️ Działanie techniczne

### 1. Dostęp i bezpieczeństwo
Operacja eksportu jest wykonywana za pomocą standardowego hooka WordPress `admin_post`:
- **Punkt końcowy:** `/wp-admin/admin-post.php?action=mhmrentiva_export_payouts`
- **Sprawdzanie uprawnień:** Dostęp mają wyłącznie użytkownicy z uprawnieniem `manage_options` (Administrator).
- **Weryfikacja nonce:** Poprawność żądania jest weryfikowana za pomocą **WP Nonce** z kluczem `mhmrentiva_export_payouts`.

### 2. Format danych (zgodność z Excelem)
System używa kodowania **UTF-8 z BOM (Byte Order Mark)**, aby pliki CSV otwierały się poprawnie w Excelu:
- **BOM:** Na początku pliku dodawana jest sekwencja znaków `\xEF\xBB\xBF`.
- **Separator:** Jako separator używany jest standardowy przecinek (`,`).
- **Zabezpieczenie formuł:** Każda komórka podlega tej samej regule co pozostałe eksporty Pro (`CsvCell`). Komórka zaczynająca się od `=`, `+`, `-` lub `@` (także po niewidocznych znakach albo po `;`, `,`, tabulatorze, `|` lub podziale wiersza wewnątrz komórki) otrzymuje na początku `'`, dzięki czemu arkusz kalkulacyjny otwiera ją jako tekst. Właśnie przed tym chronione są m.in. nazwy sprzedawców.

---

## 📋 Struktura kolumn CSV (mapowanie)

Kolumny w eksportowanym pliku i ich źródła są następujące:

| Nazwa kolumny | Źródło danych | Opis |
| :--- | :--- | :--- |
| `Payout ID` | `Post ID` | Unikalny identyfikator nadany przez system. |
| `Vendor Name` | Nazwa wyświetlana `WP_User` | Pełna nazwa sprzedawcy, któremu wypłacane są środki. |
| `Amount` | `_mhmrentiva_payout_amount` | Kwota wypłaty (format dziesiętny). |
| `Currency` | Waluta WC | Waluta podstawowa WooCommerce. |
| `CPT Status` | `post_status` | Status po stronie WordPressa (Oczekująca, Zatwierdzona itp.). |
| `Processor Status`| `_mhmrentiva_payout_status` | Kod statusu zwrócony przez operatora płatności (n/a, jeśli oczekuje). |
| `Requested At` | `post_date_gmt` | Znacznik czasu UTC żądania. |

---

## 🔒 Protokoły bezpieczeństwa

### Maskowanie danych osobowych (PII)
Ponieważ pliki CSV są przeznaczone do audytu finansowego, wrażliwe informacje o sprzedawcy (IBAN, NIP) domyślnie nie są uwzględniane w tym eksporcie. Dane te są dostępne wyłącznie przez zaszyfrowaną warstwę meta w rekordzie wypłaty.

### Rejestrowanie
Każda operacja eksportu jest zapisywana w tabeli `mhmrentiva_payout_audit` z akcją "export_triggered". W systemie analizy śledczej możesz sprawdzić, kto i kiedy pobrał dane.

---

## 💡 Uwagi dla programistów

Aby dynamicznie wygenerować link do eksportu po stronie PHP, użyj następującej metody:

```php
// Get a secure (Nonce-protected) Export URL
$export_url = \MHMRentiva\Admin\PostTypes\Payouts\PayoutCsvExporter::get_export_url();
```

## Podsumowanie sekcji
- `PayoutCsvExporter` używa metody **strumieniowania** przy dużych wolumenach danych.
- Cała operacja jest chroniona sprawdzaniem **nonce** i **uprawnień**.
- Pliki wynikowe są w formacie **gotowym dla Excela (UTF-8 BOM)**.

## Historia zmian
| Data | Wersja | Uwaga |
|---|---|---|
| 01.12.2026 | Pro 6.7.0 | Udokumentowano zabezpieczenie formuł w każdej komórce. |
| 23.04.2026 | 4.27.2 | Dodano tłumaczenie angielskie. |
| 19.03.2026 | 4.21.2 | Zaktualizowano stronę, aby odzwierciedlała logikę strumieniowania i strukturę BOM dla Excela w PayoutCsvExporter. |
