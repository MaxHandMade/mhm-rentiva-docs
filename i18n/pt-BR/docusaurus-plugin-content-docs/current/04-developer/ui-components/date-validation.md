---
id: date-validation
title: "Validação de datas (SecurityHelper::validate_date)"
sidebar_label: "Validação de datas"
sidebar_position: 3
---

![Versão](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Atualizado](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Objetivo
Este documento explica os princípios de funcionamento do método `SecurityHelper::validate_date` e os padrões de normalização de datas usados em todo o ecossistema do MHM Rentiva.
:::

# 📅 Validação e normalização de datas

As datas no MHM Rentiva podem chegar em vários formatos (UI, API, DatePicker). O método `SecurityHelper::validate_date` funciona como um "Portão seguro" que converte todas essas entradas para o formato padrão **ISO (YYYY-MM-DD)**.

---

## 🛠️ Hierarquia de validação

O método tenta normalizar os dados recebidos na seguinte ordem:

1.  **Verificação ISO:** se o valor já estiver no formato `YYYY-MM-DD`, ele é retornado diretamente.
2.  **Formato de data do WP:** tenta interpretar usando o valor `date_format` das configurações do WordPress (ex.: `d/m/Y`).
3.  **Formatos comuns:** percorre `d/m/Y`, `m/d/Y`, `d-m-Y`, `Y/m/d` em um loop.
4.  **Normalização e fallback:** converte os separadores (`.`, `/`, ` `) em `-` e faz uma última tentativa com `strtotime`.

---

## 🔄 Diagrama de fluxo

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

## 💻 Exemplo de uso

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

## 🛡️ Segurança e tratamento de erros

-   **Validação rigorosa:** se nenhum formato corresponder, o método lança uma `InvalidArgumentException`.
-   **Segurança contra nulos:** se a entrada estiver vazia ou for nula, ela é limpa via `sanitize_text_field_safe` e uma exceção é lançada.
-   **Fuso horário:** a saída final é sempre gerada com base em UTC via `gmdate('Y-m-d')`.

## Resumo da seção
-   Todas as entradas de data devem passar pelo filtro `validate_date`.
-   A saída é sempre uma string no formato **ISO (YYYY-MM-DD)**.
-   Em caso de falha, é lançada uma `Exception` que interrompe o fluxo da aplicação.

## Registro de alterações
| Data | Versão | Observação |
|---|---|---|
| 23.04.2026 | 4.27.2 | Tradução para o inglês adicionada. |
| 19.03.2026 | 4.21.2 | Atualizado para refletir a lógica de normalização e fallback do SecurityHelper::validate_date. |
