---
id: financial-overview
title: "Visão geral do sistema financeiro"
sidebar_label: "Visão financeira"
sidebar_position: 1
---

![Versão](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Atualizado](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Recurso Pro
Esta página documenta um recurso do complemento **MHM Rentiva Pro**. Ele não faz parte da edição gratuita
Lite no WordPress.org e exige o Pro instalado junto com o Lite, além de uma licença válida.
Consulte [Edições — Lite vs Pro](/docs/) para ver a divisão completa ou adquira o Pro em [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Objetivo
Esta página resume o Núcleo Financeiro do MHM Rentiva, a lógica de cálculo de comissão e os padrões de segurança de dados.
:::

# 💰 Visão geral do sistema financeiro

O sistema financeiro no centro do MHM Rentiva é construído sobre cálculos de alta precisão e uma estrutura de dados auditável. O sistema registra cada transação usando uma abordagem de **Livro-razão imutável** (Immutable Ledger).

## 🏗️ Componentes principais

As operações financeiras são gerenciadas pelos seguintes mecanismos:

| Componente | Responsabilidade |
| :--- | :--- |
| `CommissionResolver` | Mecanismo de decisão que determina a política de comissão mais adequada para uma reserva. |
| `Ledger` | Serviço que grava atomicamente todas as movimentações monetárias na tabela `wp_mhmrentiva_ledger`. |
| `PayoutService` | Camada que calcula os ganhos do fornecedor e gerencia as solicitações de repasse. |
| `GovernanceService` | Audita limites financeiros, controles de risco e autorizações. |
| `PolicyRepository` | Armazena políticas de comissão versionadas e acordos corporativos. |

---

## 🔄 Fluxo de dados financeiros

Quando uma reserva é concluída, o sistema financeiro é acionado na seguinte ordem:

```mermaid
graph TD
    A[Booking Completed] --> B[CommissionResolver]
    B --> C{Policy Found?}
    C -- Yes --> D[Calculate Commission]
    D --> E[Ledger::record]
    E --> F[Financial Ledger Entry]
    F --> G[Update Vendor Balance]
    G --> H[Payout Request Can Be Created]
```

---

## 📉 Hierarquia de resolução de comissão (ordem de decisão)

O sistema determina qual taxa aplicar a uma reserva com base na seguinte ordem de prioridade:

1.  **Por veículo (Vehicle Override):** se uma taxa de comissão personalizada estiver definida nas configurações do veículo, ela será usada.
2.  **Por fornecedor (Vendor Override):** se existir um acordo personalizado para o fornecedor, ele será aplicado.
3.  **Sistema de níveis (Tier Discount):** um desconto ou acréscimo pode ser aplicado com base no desempenho do fornecedor.
4.  **Política global (Global Policy):** se nenhuma regra corresponder, será aplicada a taxa padrão das configurações globais do sistema.

---

## 🛡️ Princípios de segurança financeira (invariantes)

- **Imutabilidade:** um registro na tabela `ledger` nunca é excluído nem sofre `UPDATE`. Transações incorretas são corrigidas por meio de um "Lançamento de compensação".
- **Operações atômicas:** o cálculo da comissão e a gravação no Livro-razão ocorrem como uma única unidade (Transação Atômica).
- **Trilha de auditoria:** cada movimentação financeira é assinada com o usuário responsável e um carimbo de data/hora.
- **Idempotência:** a criação de lançamentos de comissão duplicados para a mesma reserva é impedida no nível da aplicação.

## Resumo da seção
- O sistema financeiro opera com base no princípio **Ledger-first** (livro-razão em primeiro lugar).
- As decisões são tomadas hierarquicamente pelo `CommissionResolver` modular.
- Todos os dados são armazenados em conformidade com os requisitos de auditoria financeira.

## Registro de alterações
| Data | Versão | Observação |
|---|---|---|
| 23.04.2026 | 4.27.2 | Tradução para o inglês adicionada. |
| 19.03.2026 | 4.21.2 | Visão geral financeira atualizada para refletir a hierarquia v1.9 e a arquitetura do Livro-razão. |
