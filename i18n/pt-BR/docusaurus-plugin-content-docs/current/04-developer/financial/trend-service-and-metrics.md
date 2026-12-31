---
id: trend-service-and-metrics
title: "TrendService e infraestrutura de métricas"
sidebar_label: "TrendService e métricas"
sidebar_position: 14
---

![Versão](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Atualizado](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Recurso Pro
Esta página documenta um recurso do complemento **MHM Rentiva Pro**. Ele não faz parte da edição gratuita
Lite no WordPress.org e requer o Pro instalado junto com o Lite, além de uma licença válida.
Consulte [Edições — Lite vs Pro](/docs/) para ver a divisão completa ou adquira o Pro em [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Objetivo
Esta página explica como são calculadas as taxas de crescimento, os dados de tendência e as métricas periódicas exibidas no painel. `TrendService` atua como a "Inteligência analítica" do sistema.
:::

# 📈 TrendService e infraestrutura de métricas

`TrendService` é um mecanismo central que analisa métricas dinâmicas (Reservas, Mensagens, Retiradas etc.) dentro de janelas de tempo específicas.

---

## 🏗️ Arquitetura

O sistema oferece uma estrutura de métricas extensível:
1.  **MetricRegistry:** Cada métrica (por exemplo, `total_bookings`) é registrada no sistema como uma classe que contém sua própria lógica de cálculo.
2.  **TrendService:** Usa as métricas registradas para comparar "Semana passada" com "Esta semana".
3.  **TrendMath:** Converte os resultados da comparação em informações de crescimento percentual (%) e de direção (Alta/Baixa).

---

## 🔄 Fluxo de cálculo das métricas

```mermaid
graph LR
    A[Dashboard Request] --> B[TrendService::get_trend]
    B --> C{Cache Check?}
    C -- Hit --> D[Return Cached Data]
    C -- Miss --> E[MetricRegistry::get]
    
    E --> F[7-Day Window: Current]
    E --> G[14-7 Day Window: Previous]
    
    F & G --> H[TrendMath::calculate]
    H --> I[Growth % & Direction]
    I --> J[JSON Response]
```

---

## ⏱️ Janelas de tempo (Windowing)

`TrendService` usa duas janelas de **7 dias** para a análise comparativa:
-   **Período atual:** Últimos 7 dias (incluindo hoje).
-   **Período anterior:** Os 7 dias anteriores a esse (de 14 dias atrás até 7 dias atrás).

Isso fornece aos usuários dados como "X% de crescimento/queda em relação à semana passada".

---

## 📋 Tipos de métrica disponíveis

| Chave da métrica | Contexto | Descrição |
| :--- | :--- | :--- |
| `total_bookings` | `customer` | Contagem total e do período recente de reservas do usuário. |
| `upcoming_pickups`| `customer` | Número de retiradas de veículos nos próximos 7 dias. |
| `unread_messages` | `customer` | Tendência de mensagens não lidas recebidas de fornecedores. |
| `net_revenue` | `vendor` | Tendência de crescimento dos ganhos do fornecedor (baseada no Ledger). |

---

## ⚡ Desempenho e cache

Os cálculos de métricas podem gerar carga de `WP_Query` em bancos de dados grandes. Graças ao `MetricCacheManager`:
-   As tendências calculadas são armazenadas como transients por **1 hora**.
-   As chaves de cache são baseadas em `context`, `metric` e `subject_id` (ID/e-mail do usuário).
-   Quando uma nova reserva ou mensagem chega, o cache correspondente é invalidado automaticamente.

## Resumo da seção
-   As tendências sempre operam com base em uma **comparação de 7 dias**.
-   Novos tipos de métrica podem ser adicionados facilmente por meio do `MetricRegistry`.
-   Todos os dados são servidos por meio de uma **Camada de cache** virtualizada.

## Registro de alterações
| Data | Versão | Observação |
|---|---|---|
| 23.04.2026 | 4.27.2 | Tradução para o inglês adicionada. |
| 19.03.2026 | 4.21.2 | Página reescrita do zero para refletir a arquitetura TrendService e MetricRegistry. |
