---
id: date-validation
title: "Datumvalidatie (SecurityHelper::validate_date)"
sidebar_label: "Datumvalidatie"
sidebar_position: 3
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Doel
Dit document legt de werking van de methode `SecurityHelper::validate_date` uit en beschrijft de standaarden voor datumnormalisatie die in het hele MHM Rentiva-ecosysteem worden gebruikt.
:::

# 📅 Datumvalidatie en normalisatie

Datums in MHM Rentiva kunnen in verschillende formaten binnenkomen (UI, API, DatePicker). De methode `SecurityHelper::validate_date` fungeert als een 'beveiligde poort' die al deze invoer omzet naar het standaardformaat **ISO (JJJJ-MM-DD)**.

---

## 🛠️ Validatiehiërarchie

De methode probeert binnenkomende gegevens in de volgende volgorde te normaliseren:

1.  **ISO-controle:** Als de waarde al in het formaat `YYYY-MM-DD` staat, wordt deze direct teruggegeven.
2.  **WP-datumformaat:** Probeert te parsen met de waarde `date_format` uit de WordPress-instellingen (bijv. `d/m/Y`).
3.  **Gangbare formaten:** Loopt in een lus door `d/m/Y`, `m/d/Y`, `d-m-Y`, `Y/m/d`.
4.  **Normalisatie en fallback:** Zet scheidingstekens (`.`, `/`, ` `) om naar `-` en doet een laatste poging met `strtotime`.

---

## 🔄 Stroomdiagram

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

## 💻 Gebruiksvoorbeeld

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

## 🛡️ Beveiliging en foutafhandeling

-   **Strikte validatie:** Als geen enkel formaat overeenkomt, gooit de methode een `InvalidArgumentException`.
-   **Null-veiligheid:** Als de invoer leeg of null is, wordt deze opgeschoond via `sanitize_text_field_safe` en wordt er een exception gegooid.
-   **Tijdzone:** De uiteindelijke uitvoer wordt altijd op UTC-basis gegenereerd via `gmdate('Y-m-d')`.

## Samenvatting van de sectie
-   Alle datuminvoer moet door het filter `validate_date` gaan.
-   De uitvoer is altijd een string in het formaat **ISO (JJJJ-MM-DD)**.
-   Bij een fout wordt een `Exception` gegooid die de uitvoering van de applicatie onderbreekt.

## Wijzigingslogboek
| Datum | Versie | Opmerking |
|---|---|---|
| 23.04.2026 | 4.27.2 | Engelse vertaling toegevoegd. |
| 19.03.2026 | 4.21.2 | Bijgewerkt om de normalisatie- en fallbacklogica van SecurityHelper::validate_date weer te geven. |
