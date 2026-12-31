---
id: introduction
title: "Wprowadzenie do motywu"
sidebar_label: "Wprowadzenie"
slug: /theme/introduction
---
![Wersja](https://img.shields.io/badge/version-1.0.0-blue?style=flat-square) ![FSE](https://img.shields.io/badge/FSE-Full_Site_Editing-success?style=flat-square) ![Zaktualizowano](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Cel
`mhm-rentiva-theme` to nowoczesny, wydajny motyw **Full Site Editing (FSE)**, zaprojektowany specjalnie jako uzupełnienie pakietu wtyczek `mhm-rentiva`. Zapewnia spójny, jednolity język projektowania zarówno dla treści statycznych, jak i dynamicznych funkcji wynajmu.
:::

## Przegląd

W odróżnieniu od tradycyjnych motywów WordPress `mhm-rentiva-theme` wykorzystuje najnowsze możliwości WordPressa oparte na blokach. Oznacza to, że każdą część witryny — od nagłówka i stopki po listy pojazdów i kokpit sprzedawcy — możesz dostosować bezpośrednio w Edytorze witryny.

### Dlaczego to „idealne dopasowanie”

Motyw i wtyczka są rozwijane równolegle, aby zapewnić:
1. **Jednolity język projektowania**: spójne użycie typografii (Plus Jakarta Sans) i palet kolorów.
2. **Zoptymalizowane układy**: gotowe wzorce bloków dla typowych scenariuszy wynajmu (sekcja hero z wyszukiwarką, szczegóły pojazdu, siatka wyników).
3. **Wydajność**: minimalna logika PHP, oparta na standardowych blokach Gutenberg i lekkim systemie narzędziowych klas CSS.
4. **Reaktywność**: wbudowana obsługa komponentów wtyczki opartych na AJAX (Kokpit, Wypłaty, Wyszukiwanie).

---

## Stos technologiczny

- **Rdzeń**: WordPress Block API (Gutenberg).
- **Style**: `theme.json` dla stylów globalnych + atomowe klasy narzędziowe CSS do drobnych korekt.
- **Typografia**: `Plus Jakarta Sans` dla nagłówków i `Inter` dla tekstu głównego.
- **Ikony**: `Material Symbols Outlined` (Google Fonts).
- **Szablony FSE**: szablony oparte na HTML dla standardowych i własnych typów treści (np. `single-vehicle`, `archive-vehicle`).

---

## Hierarchia wizualna (struktura bloków)

Kluczowe strony mają modułową strukturę bloków:

### Strona szczegółów pojazdu (`single-vehicle.html`)
```text
┌──────────────────────────────────────────┐
│              [Header Part]               │
├──────────────────────────────────────────┤
│         [Vehicle Images Slider]          │
├───────────────────┬──────────────────────┤
│                   │                      │
│ [Vehicle Specs]   │  [Booking Widget]    │
│ [Description]     │  (Sticky in Sidebar) │
│ [Features List]   │                      │
│                   │                      │
├───────────────────┴──────────────────────┤
│        [Similar Vehicles Pattern]        │
├──────────────────────────────────────────┤
│              [Footer Part]               │
└──────────────────────────────────────────┘
```

---

## Kluczowe katalogi

- `/templates`: struktura HTML stron i wpisów.
- `/parts`: wielokrotnego użytku części witryny, takie jak `header` i `footer`.
- `/patterns`: złożone zestawy bloków (np. sekcja hero strony głównej, siatka usług).
- `/assets`: komponenty CSS specyficzne dla motywu oraz JavaScript do interaktywności interfejsu.

---

## Dziennik zmian
| Data | Wersja | Uwagi |
|------|---------|------|
| 2026-03-09 | 1.0.0-docs | Pierwsza wersja dokumentacji wprowadzającej do motywu. |
