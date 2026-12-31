---
id: financial-analytics-metrics
title: "Métricas financeiras e de análise"
sidebar_label: "Métricas de análise"
sidebar_position: 4
---

![Versão](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Atualizado](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Recurso Pro
Esta página documenta um recurso do complemento **MHM Rentiva Pro**. Ele não faz parte da edição
Lite gratuita no WordPress.org e requer o Pro instalado junto com o Lite, além de uma licença válida.
Consulte [Edições — Lite vs Pro](/docs/) para ver a divisão completa ou adquira o Pro em [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Objetivo
Esta página descreve a lógica e as fontes de dados por trás das métricas financeiras e operacionais calculadas por `AnalyticsService`.
:::

# 📊 Métricas de análise e financeiras

O MHM Rentiva usa a tabela `mhmrentiva_ledger` exclusivamente como a **Fonte Única da Verdade** para as métricas financeiras. As métricas operacionais (taxa de ocupação etc.) são combinadas com os metadados das reservas.

## 🛠️ Princípios fundamentais

- **Verdade apenas do Ledger:** os cálculos de receita sempre vêm da tabela Ledger, nunca da tabela de pedidos.
- **Normalização em UTC:** todas as janelas de tempo são normalizadas para UTC e usam períodos sem sobreposição.
- **Sanitização:** as consultas de métricas sempre incluem os filtros `status = 'cleared'` e `type IN ('commission_credit', 'commission_refund')`.

---

## 📈 Métricas financeiras

Principais indicadores financeiros calculados pelo sistema:

| Métrica | Método | Lógica de cálculo |
| :--- | :--- | :--- |
| **Receita líquida** | `get_revenue_period()` | `Sum(commission_credit) - Sum(commission_refund)` |
| **Taxa de crescimento** | `get_growth_rate()` | `((Current - Previous) / Previous) * 100` |
| **Média por reserva** | `get_avg_booking_value()` | `Total_Net / Unique_Booking_Count` |
| **Sparkline** | `get_sparkline_data()` | Pontos de saldo normalizados em base diária. |

---

## ⚙️ Métricas operacionais

Métricas usadas para a análise de desempenho por veículo e por fornecedor:

### 1. Taxa de ocupação
Calculada pelo método `get_vehicle_performance()`. É a proporção de dias em que o veículo esteve reservado (completed, confirmed, in_progress) em relação ao número total de dias na janela de tempo especificada.

### 2. Taxa de cancelamento
A porcentagem de registros `cancelled` e `refunded` no total de reservas.

---

## 🔄 Fluxo de cálculo das métricas

```mermaid
graph TD
    A[Ledger Filters: cleared + audited] --> B[get_revenue_period]
    B --> C[get_growth_rate]
    B --> D[get_sparkline_data]
    C --> E[Dashboard KPI: Revenue, Growth, Sparkline]
    D --> E
    
    F[Booking Meta: active_dates] --> G[get_vehicle_performance]
    G --> H[Occupancy vs Cancellation Rate]
```

---

## 🛡️ Detalhes críticos

- **NULL vs 0.0:** em `get_growth_rate()`, se o período anterior não tiver dados, o resultado retorna `NULL`. Isso diferencia "sem alteração" (0.0) de "dados insuficientes" (NULL) nos relatórios financeiros.
- **Preenchimento do sparkline:** para dias sem atividade, o sistema insere automaticamente `0.0` para que os gráficos não tenham lacunas.
- **Arredondamento seguro para uso bancário:** `PHP_ROUND_HALF_UP` é usado em todos os cálculos de porcentagem para manter a precisão financeira.

## Resumo da seção
- As métricas financeiras dependem exclusivamente da tabela **Ledger**.
- As métricas operacionais são protegidas por verificações de janela de tempo (Window Intersection).
- Todos os dados são gerados com base em UTC e de forma consistente (idempotente).

## Registro de alterações
| Data | Versão | Observação |
|---|---|---|
| 23.04.2026 | 4.27.2 | Tradução para o inglês adicionada. |
| 19.03.2026 | 4.21.2 | Página atualizada para refletir a estrutura de métricas do Ledger e operacionais do AnalyticsService. |
