---
id: templates-patterns
title: "Własne szablony i wzorce bloków"
sidebar_label: "Szablony i wzorce"
slug: /theme/templates-patterns
---
![Version](https://img.shields.io/badge/version-v0.3.0-blue?style=flat-square) ![FSE](https://img.shields.io/badge/FSE-Full_Site_Editing-success?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Cel
Ta strona opisuje szablony i wzorce bloków, które odpowiadają za wygląd list ofert wynajmu, wyników wyszukiwania oraz interfejsów zarządzania sprzedawcami.
:::

## Szablony podstawowe (`/templates`) — łącznie 10

Te szablony HTML definiują podstawowy układ strukturalny dla określonych typów treści i widoków:

| Szablon | Plik | Opis |
|--------|-------|----------|
| **Strona główna** | `front-page.html` | Układ strony głównej witryny. |
| **Strona ogólna** | `page.html` | Układ `content-wide` dla standardowych stron WordPress. |
| **Pojedynczy pojazd** | `single-vehicle.html` | Układ strony pojedynczej oferty pojazdu. |
| **Archiwum pojazdów** | `archive-vehicle.html` | Wyniki wyszukiwania i ogólne archiwum pojazdów. |
| **Strona konta** | `page-account.html` | Wspólna powłoka dla panelu sprzedawcy. |
| **Strona 404** | `404.html` | Własna strona błędu dla nieznalezionej treści. |
| **Archiwum ogólne** | `archive.html` | Domyślny szablon archiwum. |
| **Główny indeks** | `index.html` | Domyślny szablon zapasowy WordPress. |
| **Szukaj** | `search.html` | Strona wyników wyszukiwania WordPress. |
| **Pojedynczy wpis** | `single.html` | Standardowy szablon wpisu na blogu. |

### Układ archiwum pojazdów (`archive-vehicle.html`)
```text
┌──────────────────────────────────────────┐
│              [Header Part]               │
├──────────────────────────────────────────┤
│           [Search Hero Pattern]          │
├───────────────────┬──────────────────────┤
│                   │                      │
│   [Filter Block]  │    [Results Grid]    │
│   (Collapsible on │    (3-column card)   │
│    Mobile)        │                      │
│                   │                      │
├───────────────────┴──────────────────────┤
│              [Footer Part]               │
└──────────────────────────────────────────┘
```

---

## Wzorce bloków (`/patterns`) — łącznie 31

Wzorce bloków to wstępnie skonfigurowane zestawy bloków Gutenberg zarejestrowane w kategorii `rentiva`. Wersja v0.3.0 zawiera 31 wzorców:

### Wzorce strony głównej

| Wzorzec | Plik | Opis |
|-------|-------|----------|
| **Hero** | `homepage-hero.php` | Sekcja hero strony głównej. |
| **Hero z wyszukiwarką** | `rentiva-search-hero.php` | Wyeksponowana wyszukiwarka z polami lokalizacji i daty. |
| **Pasek zaufania** | `homepage-trust-strip.php` | Logotypy zaufanych marek. |
| **Jak to działa** | `homepage-how-it-works.php` | Przewodnik krok po kroku. |
| **Usługi** | `homepage-services.php` | Sekcja prezentująca usługi. |
| **Siatka informacji** | `homepage-info-grid.php` | Siatka kart informacyjnych. |
| **Wyróżnione pojazdy** | `homepage-featured-vehicles.php` | Sekcja prezentacji pojazdów na stronie głównej. |
| **CTA rezerwacji** | `homepage-booking-cta.php` | Wezwanie do dokonania rezerwacji. |
| **Opinie** | `homepage-testimonials.php` | Sekcja opinii klientów. |

### Wzorce stron

| Wzorzec | Plik | Opis |
|-------|-------|----------|
| **O nas** | `rentiva-about-page.php` | Treść strony „O nas”. |
| **Kontakt** | `rentiva-contact-page.php` | Formularz strony kontaktowej. |
| **FAQ** | `rentiva-faq-page.php` | Najczęściej zadawane pytania. |
| **Prywatność** | `rentiva-privacy-page.php` | Polityka prywatności. |
| **Regulamin** | `rentiva-terms-page.php` | Warunki korzystania. |
| **Wniosek sprzedawcy** | `rentiva-vendor-apply-page.php` | Strona wniosku dla sprzedawców. |

### Wzorce komponentów

| Wzorzec | Plik | Opis |
|-------|-------|----------|
| **Powłoka konta** | `rentiva-account-shell.php` | Główny kontener panelu sprzedawcy. |
| **Szczegóły pojazdu** | `rentiva-vehicle-details.php` | Siatka informacji o pojedynczym pojeździe. |
| **Siatka pojazdów** | `rentiva-vehicles-grid-section.php` | Siatka kart pojazdów. |
| **Wyróżnione pojazdy** | `rentiva-featured-vehicles-section.php` | Sekcja wyróżnionych pojazdów. |
| **Porównanie pojazdów** | `rentiva-vehicle-comparison-page.php` | Strona porównania pojazdów. |
| **Opinie o pojazdach** | `rentiva-vehicle-reviews.php` | Opinie z ocenami pojazdów. |
| **Wyniki wyszukiwania** | `rentiva-search-results.php` | Układ wyników wyszukiwania. |
| **Wyszukiwarka transferów** | `rentiva-transfer-search.php` / `rentiva-transfer-search-page.php` | Formularz i strona wyszukiwania transferów. |
| **Wyniki transferów** | `rentiva-transfer-results.php` / `rentiva-transfer-results-page.php` | Układ wyników transferów. |
| **Marki** | `rentiva-brands.php` | Sekcja marek pojazdów. |
| **Główne CTA** | `rentiva-primary-cta.php` | Ogólne wezwanie do działania. |
| **CTA rezerwacji** | `rentiva-booking-cta.php` | Wezwanie do dokonania rezerwacji. |
| **Zaufane zespoły** | `rentiva-trusted-teams.php` | Zaufani partnerzy biznesowi. |
| **Treść 404** | `404-content.php` | Treść strony 404. |

---

## Implementacja responsywnego projektu

Motyw wykorzystuje podejście „płynnej typografii i odstępów”:

```json
/* theme.json - Fluid Header font size example */
"fontSizes": [
  {
    "slug": "xx-large",
    "size": "clamp(2rem, 4vw, 3rem)",
    "name": "XX Large"
  }
]
```

**System siatki mobile-first**:
- Wszystkie wzorce są zaprojektowane z użyciem **CSS Grid** lub **Flexbox**.
- Wzorzec siatki wyników używa `repeat(auto-fill, minmax(300px, 1fr))` do automatycznego dopasowania kolumn.

---

## Jak dostosować szablony

Ponieważ jest to motyw FSE, szablony możesz nadpisać w edytorze witryny WordPress:
1. Przejdź do **Wygląd → Edytor → Szablony**.
2. Wybierz szablon (np. `Single Vehicle`).
3. Dodaj, usuń lub zmień kolejność bloków według potrzeb.
4. **Opublikuj**: zmiany zostaną zapisane w bazie danych, a pliki motywu pozostaną nienaruszone.

### Nadpisywanie przez motyw potomny (opcjonalnie)
Jeśli wolisz dostosowywanie oparte na plikach, możesz utworzyć motyw potomny i umieścić w nim swoje szablony HTML w tej samej strukturze folderów.

---

## Historia zmian
| Data | Wersja | Uwaga |
|-------|-------|-----|
| 23.04.2026 | v0.3.0 | Zastosowano tłumaczenie angielskie w sekcjach tureckich. |
| 27.03.2026 | v0.3.0 | Zaktualizowano pełną listę szablonów (10) i wzorców (31). |
| 09.03.2026 | 1.0.0-docs | Utworzono dokumentację szablonów i wzorców. |
