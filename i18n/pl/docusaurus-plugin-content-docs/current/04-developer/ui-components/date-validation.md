---
id: date-validation
title: "Walidacja dat (SecurityHelper::validate_date)"
sidebar_label: "Walidacja dat"
sidebar_position: 3
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Cel
Ten dokument wyjaśnia zasady działania metody `SecurityHelper::validate_date` oraz standardy normalizacji dat stosowane w całym ekosystemie MHM Rentiva.
:::

# 📅 Walidacja i normalizacja dat

Daty w MHM Rentiva mogą trafiać w różnych formatach (UI, API, DatePicker). Metoda `SecurityHelper::validate_date` pełni rolę „Bezpiecznej bramy”, która konwertuje wszystkie te dane wejściowe do standardowego formatu **ISO (YYYY-MM-DD)**.

---

## 🛠️ Hierarchia walidacji

Metoda próbuje znormalizować dane wejściowe w następującej kolejności:

1.  **Sprawdzenie ISO:** Jeśli wartość jest już w formacie `YYYY-MM-DD`, zostaje zwrócona bezpośrednio.
2.  **Format daty WP:** Próbuje przetworzyć wartość przy użyciu `date_format` z ustawień WordPress (np. `d/m/Y`).
3.  **Popularne formaty:** W pętli sprawdza kolejno `d/m/Y`, `m/d/Y`, `d-m-Y`, `Y/m/d`.
4.  **Normalizacja i rozwiązanie awaryjne:** Zamienia separatory (`.`, `/`, ` `) na `-` i podejmuje ostatnią próbę przy użyciu `strtotime`.

---

## 🔄 Diagram przepływu

```mermaid
graph TD
    A[Input: 20/03/2026] --> B{ISO?}
    B -- No --> C{WP Format?}
    C -- No --> D{Common Format Loop?}
    D -- No --> E[Normalize: 20-03-2026]
    E --> F[strtotime]
    F --> G[Output: 2026-03-20]
```

---

## 💻 Przykład użycia

```php
use MHMRentiva\Admin\Core\SecurityHelper;

try {
    // Validation with different formats
    $date1 = SecurityHelper::validate_date('2026-01-01'); // Returns '2026-01-01'
    $date2 = SecurityHelper::validate_date('31/12/2025'); // Returns '2025-12-31'
    $date3 = SecurityHelper::validate_date('2025.05.20'); // Returns '2025-05-20'
} catch (\InvalidArgumentException $e) {
    // Invalid format handling
    AdvancedLogger::error('Invalid date attempt: ' . $e->getMessage());
}
```

---

## 🛡️ Bezpieczeństwo i obsługa błędów

-   **Ścisła walidacja:** Jeśli żaden format nie pasuje, metoda zgłasza wyjątek `InvalidArgumentException`.
-   **Ochrona przed null:** Jeśli dane wejściowe są puste lub mają wartość null, są czyszczone przez `sanitize_text_field_safe` i zgłaszany jest wyjątek.
-   **Strefa czasowa:** Wynik końcowy jest zawsze generowany w oparciu o UTC przy użyciu `gmdate('Y-m-d')`.

## Podsumowanie sekcji
-   Wszystkie daty wejściowe muszą przechodzić przez filtr `validate_date`.
-   Wynikiem jest zawsze ciąg znaków w formacie **ISO (YYYY-MM-DD)**.
-   W przypadku niepowodzenia zgłaszany jest wyjątek `Exception`, który przerywa działanie aplikacji.

## Historia zmian
| Data | Wersja | Uwagi |
|---|---|---|
| 23.04.2026 | 4.27.2 | Dodano tłumaczenie na język angielski. |
| 19.03.2026 | 4.21.2 | Zaktualizowano, aby uwzględnić normalizację i logikę awaryjną SecurityHelper::validate_date. |
