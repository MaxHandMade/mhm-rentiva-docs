---
id: theme-json
title: "Konfiguracja motywu (theme.json)"
sidebar_label: "theme.json"
slug: /theme/theme-json
---
![Wersja](https://img.shields.io/badge/version-v0.3.0-blue?style=flat-square) ![Dokumentacja](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Aktualizacja](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Cel
`theme.json` to centrum konfiguracji globalnych stylów, ustawień i zachowania. Definiuje paletę kolorów, hierarchię typografii, skale odstępów oraz globalne style bloków.
:::

## Ustawienia globalne

### 🎨 Paleta kolorów

Motyw korzysta z rozbudowanego, zharmonizowanego systemu kolorów:

| Slug | Kolor | Nazwa | Zastosowanie |
|------|-------|------|-------|
| `base` | `#FFFFFF` | Base | Globalne tło. |
| `surface` | `#F7F7F7` | Surface | Tło sekcji i kart. |
| `contrast` | `#222222` | Contrast | Główny tekst i nagłówki. |
| `accent` | `#0066FF` | Accent | Odnośniki, stany aktywne i główne akcje. |
| `cta` | `#FF5A5F` | CTA | Przyciski wezwania do działania (np. Zarezerwuj teraz). |
| `success` | `#00A699` | Success | Wypłaty, etykiety statusu „potwierdzone”. |
| `warning` | `#FFB400` | Warning | Oczekujące zmiany numeru IBAN lub alerty. |

### 🔡 Hierarchia typografii

Zintegrowane fonty: **Plus Jakarta Sans** (główny) i **Inter** (pomocniczy).

| Skala (slug) | Rozmiar | Nazwa |
|--------------|------|------|
| `display` | `clamp(3rem, 6vw, 4.5rem)` | Wyraziste nagłówki strony głównej. |
| `xx-large` | `clamp(2rem, 4vw, 3rem)` | Główne nagłówki stron. |
| `medium` | `1rem` | Standardowy tekst treści. |
| `small` | `0.875rem` | Odnośniki w stopce i etykiety metadanych. |

### 📏 System odstępów

Motyw korzysta z proporcjonalnych kroków odstępów od `3xs` do `3xl`:

```json
{
  "slug": "xs",
  "size": "0.75rem",
  "name": "XS"
},
{
  "slug": "m",
  "size": "1.5rem",
  "name": "M"
}
```

---

## Style globalne

### Podstawowe elementy

`theme.json` wymusza style globalne, aby komponenty generowane przez wtyczkę dziedziczyły właściwą estetykę motywu:

```json
"styles": {
  "typography": {
    "fontFamily": "var(--wp--preset--font-family--jakarta)",
    "lineHeight": "1.65"
  },
  "elements": {
    "button": {
      "border": { "radius": "9999px" },
      "color": { "background": "var(--wp--preset--color--accent)" }
    }
  }
}
```

### Ograniczenia układu

- **Rozmiar treści**: `1280px` (standardowa szerokość).
- **Rozmiar szeroki**: `1440px` (dla sekcji o pełnej szerokości lub wyrównanych szeroko).

:::info Zmiana w v0.3.0
Szablon `page.html` używa teraz `content-wide` zamiast `content-narrow`. Wartość `max-width` w `3-layout.css` została zsynchronizowana z `theme.json` za pomocą `var(--wp--style--global--content-size, 1280px)`. Oznacza to, że zmiana rozmiaru treści w edytorze motywu automatycznie aktualizuje również strony wtyczki.
:::

---

## Dlaczego ta architektura ma znaczenie

Dzięki scentralizowaniu wszystkich tokenów projektowych w `theme.json` wtyczka `mhm-rentiva` może odwoływać się do tych zmiennych bezpośrednio w swoim CSS:

```css
/* Inheriting global theme colors in plugin components */
.mhm-payout-card {
    background-color: var(--wp--preset--color--surface);
    border-color: var(--wp--preset--color--accent-subtle);
}
```

**To „ścisłe powiązanie”** sprawia, że każda globalna zmiana koloru w edytorze motywu automatycznie przenosi się na:
- Widżet rezerwacji
- Karty analityki sprzedawcy
- Siatkę wyników wyszukiwania
- Interfejs zarządzania wypłatami

---

## Dziennik zmian
| Data | Wersja | Uwaga |
|-------|-------|-----|
| 23.04.2026 | v0.3.0 | Zastosowano tłumaczenie angielskie w sekcjach tureckich. |
| 27.03.2026 | v0.3.0 | Udokumentowano układ `content-wide` i synchronizację zmiennych CSS. |
| 09.03.2026 | 4.21.0-docs | Utworzono dokumentację konfiguracji motywu. |
