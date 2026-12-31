---
id: date-validation
title: "Validation des dates (SecurityHelper::validate_date)"
sidebar_label: "Validation des dates"
sidebar_position: 3
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Objectif
Ce document explique les principes de fonctionnement de la méthode `SecurityHelper::validate_date` et les normes de normalisation des dates utilisées dans l’ensemble de l’écosystème MHM Rentiva.
:::

# 📅 Validation et normalisation des dates

Dans MHM Rentiva, les dates peuvent arriver dans différents formats (interface, API, DatePicker). La méthode `SecurityHelper::validate_date` joue le rôle de « porte sécurisée » qui convertit toutes ces entrées au format standard **ISO (YYYY-MM-DD)**.

---

## 🛠️ Hiérarchie de validation

La méthode tente de normaliser les données entrantes dans l’ordre suivant :

1.  **Vérification ISO :** si la valeur est déjà au format `YYYY-MM-DD`, elle est renvoyée directement.
2.  **Format de date WP :** tente l’analyse à l’aide de la valeur `date_format` des réglages de WordPress (par ex. `d/m/Y`).
3.  **Formats courants :** parcourt `d/m/Y`, `m/d/Y`, `d-m-Y`, `Y/m/d` dans une boucle.
4.  **Normalisation et solution de repli :** convertit les séparateurs (`.`, `/`, ` `) en `-` et effectue une dernière tentative avec `strtotime`.

---

## 🔄 Diagramme de flux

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

## 💻 Exemple d’utilisation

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

## 🛡️ Sécurité et gestion des erreurs

-   **Validation stricte :** si aucun format ne correspond, la méthode lève une `InvalidArgumentException`.
-   **Protection contre les valeurs nulles :** si l’entrée est vide ou nulle, elle est nettoyée via `sanitize_text_field_safe` et une exception est levée.
-   **Fuseau horaire :** la sortie finale est toujours produite en UTC via `gmdate('Y-m-d')`.

## Résumé de la section
-   Toutes les dates saisies doivent passer par le filtre `validate_date`.
-   La sortie est toujours une chaîne au format **ISO (YYYY-MM-DD)**.
-   En cas d’échec, une `Exception` est levée, ce qui interrompt le flux de l’application.

## Journal des modifications
| Date | Version | Remarque |
|---|---|---|
| 23.04.2026 | 4.27.2 | Ajout de la traduction anglaise. |
| 19.03.2026 | 4.21.2 | Mise à jour pour refléter la logique de normalisation et de repli de SecurityHelper::validate_date. |
