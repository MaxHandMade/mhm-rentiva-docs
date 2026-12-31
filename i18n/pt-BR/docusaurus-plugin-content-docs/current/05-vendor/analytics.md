---
id: analytics
title: "Análises do fornecedor"
sidebar_label: "Análises"
sidebar_position: 20
---

![Versão](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Atualizado](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Recurso Pro
Esta página documenta um recurso do complemento **MHM Rentiva Pro**. Ele não faz parte da edição gratuita
Lite no WordPress.org e exige o Pro instalado junto com o Lite, além de uma licença válida.
Consulte [Edições — Lite vs Pro](/docs/) para ver a divisão completa ou adquira o Pro em [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Objetivo
O MHM Rentiva oferece aos fornecedores Business Intelligence em tempo real. Este documento explica os cálculos dos cartões de KPI, a análise de tendências e as estratégias de agregação de dados no nível do banco de dados.
:::

# 📊 Sistema de análises e relatórios

A **única fonte da verdade** para as análises financeiras é a tabela Ledger. As análises operacionais são calculadas dinamicamente com base nos status das reservas.

---

## 🏗️ 1. Estratégia de agregação de dados (`AnalyticsService`)

`AnalyticsService` opera sobre a tabela Ledger usando os filtros `status = 'cleared'` e `vendor_id`.

### Métricas financeiras
- **Receita líquida:** A soma das entradas `commission_credit` (positivas) e `commission_refund` (negativas) dentro de um determinado intervalo de datas.
- **Valor médio da reserva (ABV):** Receita líquida total dividida pelo número de valores distintos de `booking_id`.

### Métricas operacionais
- **Taxa de ocupação:** `(Rented Days / Total Available Days) * 100`.
- **Taxa de cancelamento:** `(Cancelled Bookings / Total Requests) * 100`.

---

## 📉 2. Análise de crescimento e tendências

O sistema calcula as taxas de crescimento comparando o intervalo de datas selecionado com o período equivalente anterior.

### Modelo de cálculo
`Growth = ((Current Period - Previous Period) / Previous Period) * 100`

**Detalhes técnicos:**
- **Espelhamento de janela:** Se os últimos 7 dias forem selecionados, os 7 dias anteriores (sem sobreposição) serão usados como base de comparação.
- **Proteção contra divisão por zero:** Se a receita do período anterior for 0, a taxa de crescimento retorna `NULL` em vez de `0%`. Isso é exibido como "—" na interface.

---

## 📈 3. Estrutura de dados do sparkline

O método `get_sparkline_data()` é usado nos gráficos de tendência do painel.

- **Preenchimento retroativo:** Datas sem atividade que retornam vazias do banco de dados são preenchidas automaticamente com `0.0` no lado do PHP.
- **Normalização UTC:** Todos os agrupamentos de datas usam a função `DATE()` do MySQL sobre UTC para evitar desvios de fuso horário.

---

## ⚡ 4. Desempenho e cache (`MetricCacheManager`)

Os dados de análise envolvem consultas SQL custosas, por isso é usado um mecanismo de cache em várias camadas.

| Camada | Duração | Invalidação |
|---|---|---|
| **Transients** | 15 minutos | Nova reserva, confirmação de pagamento ou mudança de status. |
| **Object Cache** | Por sessão | Nenhuma nova consulta ao alternar entre as abas do painel. |
| **Bypass** | — | O cache é desativado para buscas com intervalo de datas personalizado. |

---

## ⚙️ 5. Referência técnica da API

### Cálculo de receita
```php
// AnalyticsService::get_revenue_period($vendor_id, $from_ts, $to_ts)
// PostgreSQL/MySQL compatible UTC normalization.
```

### Desempenho por veículo
```php
// AnalyticsService::get_vehicle_performance($vehicle_id, $from_ts, $to_ts)
// Returns occupancy and revenue report for a specific vehicle.
```

## Resumo da seção
- Somente as entradas do ledger `cleared` são usadas como base para os relatórios financeiros; créditos `pending` ou `held` (o pedido deixou de estar pago) não são contabilizados.
- As taxas de crescimento são calculadas usando um algoritmo de deslocamento temporal linear.
- `MetricCacheManager` minimiza a carga no banco de dados.

## Registro de alterações
| Data | Versão | Nota |
|---|---|---|
| 23.04.2026 | 4.27.2 | Tradução para o inglês adicionada. |
| 19.03.2026 | 4.21.2 | Análises baseadas no ledger e fórmulas de crescimento documentadas. |
