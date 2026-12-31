---
id: date-validation
title: "Validazione delle date (SecurityHelper::validate_date)"
sidebar_label: "Validazione date"
sidebar_position: 3
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Scopo
Questo documento spiega i principi di funzionamento del metodo `SecurityHelper::validate_date` e gli standard di normalizzazione delle date utilizzati in tutto l'ecosistema MHM Rentiva.
:::

# 📅 Validazione e normalizzazione delle date

In MHM Rentiva le date possono arrivare in vari formati (UI, API, DatePicker). Il metodo `SecurityHelper::validate_date` funge da "Porta sicura" che converte tutti questi input nel formato standard **ISO (YYYY-MM-DD)**.

---

## 🛠️ Gerarchia di validazione

Il metodo tenta di normalizzare i dati in ingresso nel seguente ordine:

1.  **Controllo ISO:** se il valore è già nel formato `YYYY-MM-DD`, viene restituito direttamente.
2.  **Formato data di WP:** tenta l'analisi usando il valore `date_format` delle impostazioni di WordPress (ad es. `d/m/Y`).
3.  **Formati comuni:** scorre `d/m/Y`, `m/d/Y`, `d-m-Y`, `Y/m/d` in un ciclo.
4.  **Normalizzazione e fallback:** converte i separatori (`.`, `/`, ` `) in `-` ed effettua un ultimo tentativo con `strtotime`.

---

## 🔄 Diagramma di flusso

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

## 💻 Esempio di utilizzo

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

## 🛡️ Sicurezza e gestione degli errori

-   **Validazione rigorosa:** se nessun formato corrisponde, il metodo lancia una `InvalidArgumentException`.
-   **Sicurezza sui valori null:** se l'input è vuoto o null, viene ripulito tramite `sanitize_text_field_safe` e viene lanciata un'eccezione.
-   **Fuso orario:** l'output finale viene sempre prodotto in base UTC tramite `gmdate('Y-m-d')`.

## Riepilogo della sezione
-   Tutti gli input di data devono passare attraverso il filtro `validate_date`.
-   L'output è sempre una stringa in formato **ISO (YYYY-MM-DD)**.
-   In caso di errore, viene lanciata una `Exception` che interrompe il flusso dell'applicazione.

## Registro delle modifiche
| Data | Versione | Nota |
|---|---|---|
| 23.04.2026 | 4.27.2 | Aggiunta la traduzione in inglese. |
| 19.03.2026 | 4.21.2 | Aggiornato per riflettere la logica di normalizzazione e fallback di SecurityHelper::validate_date. |
