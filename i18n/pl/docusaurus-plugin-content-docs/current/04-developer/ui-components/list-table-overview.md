---
id: list-table-overview
title: "Standardy tabel list (AbstractListTable)"
sidebar_label: "Uwagi o tabelach list"
sidebar_position: 4
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Cel
Ta strona opisuje klasę `AbstractListTable` — podstawę wszystkich tabel w panelu administracyjnym MHM Rentiva — oraz egzekwowane przez nią standardy wyświetlania danych.
:::

# 📋 Standardy tabel list

MHM Rentiva korzysta z warstwy **abstrakcyjnej**, która unowocześnia wbudowaną w WordPress klasę `WP_List_Table` i eliminuje powielanie kodu.

---

## 🏗️ Architektura AbstractListTable

`AbstractListTable` centralnie obsługuje wspólne potrzeby wszystkich tabel podrzędnych (Płatności, Klienci, Wiadomości itd.):
- **Automatyczna paginacja:** zarządzanie limitem i przesunięciem (offset) za pomocą `set_pagination_args`.
- **Sortowanie:** automatyczne stosowanie logiki ASC/DESC dla poszczególnych kolumn.
- **Wyszukiwanie:** integracja globalnego wyszukiwania za pomocą parametru `s`.
- **Bezpieczeństwo (nonce):** automatyczna weryfikacja nonce dla działań masowych.

---

## 🛠️ Tworzenie tabeli listy

Aby dodać nową tabelę do systemu, rozszerz klasę `AbstractListTable` i zaimplementuj następujące metody:

| Metoda | Odpowiedzialność |
| :--- | :--- |
| `get_singular_name()` | Nazwa w liczbie pojedynczej (np. `payout`). |
| `get_plural_name()` | Nazwa w liczbie mnogiej (np. `payouts`). |
| `get_data_query_args()` | Argumenty pobierania danych (zgodne z `WP_Query`). |
| `get_total_count()` | Łączna liczba rekordów (na potrzeby paginacji). |
| `process_bulk_action()` | Logika działań masowych (zatwierdzanie, usuwanie itd.). |

---

## 🔄 Przepływ przygotowania danych

```mermaid
graph TD
    A[prepare_items] --> B[handle_bulk_actions]
    B --> C[get_pagenum & per_page]
    C --> D[get_paginated_data]
    D --> E[apply_sorting & apply_custom_filters]
    E --> F[WP_Query]
    F --> G[populate items array]
```

---

## 🧩 Wbudowane metody pomocnicze

Klasy podrzędne mogą korzystać z wbudowanych metod zamiast złożonych struktur HTML:
- **`render_status_badge()`:** zamienia kody statusów na kolorowe etykiety.
- **`format_price()`:** formatuje walutę i separatory tysięcy.
- **`render_row_actions()`:** generuje linki szybkich działań, takie jak Edytuj/Usuń.
- **`create_view_link()`:** zapewnia bezpieczny link do strony szczegółów elementu.

## 🛡️ Protokół bezpieczeństwa

- **Wymuszanie nonce:** wszystkie działania masowe są weryfikowane za pomocą `mhmrentiva_listtable_nonce`.
- **Przekierowania:** po działaniach masowych używane jest `wp_safe_redirect`, aby zapobiec błędom „ponownego przesłania formularza”.
- **Oczyszczanie danych:** wszystkie parametry filtrów trafiające do tabeli są przepuszczane przez `sanitize_text_field_safe`.

## Podsumowanie sekcji
- Nowe tabele muszą zawsze korzystać z klasy `AbstractListTable`.
- Logika pobierania danych musi być zamknięta w `get_data_query_args`.
- Na wszystkich warstwach wyjściowych wymagane jest `safe_output` lub funkcje escapowania WordPress.

## Dziennik zmian
| Data | Wersja | Uwaga |
|---|---|---|
| 23.04.2026 | 4.27.2 | Dodano tłumaczenie na język angielski. |
| 19.03.2026 | 4.21.2 | Strona napisana od nowa, aby odzwierciedlić centralną architekturę AbstractListTable. |
