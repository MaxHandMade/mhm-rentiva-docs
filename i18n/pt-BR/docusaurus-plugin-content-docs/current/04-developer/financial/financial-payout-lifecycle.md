---
id: financial-payout-lifecycle
title: "Ciclo de vida do repasse (máquina de estados)"
sidebar_label: "Ciclo de vida do repasse"
sidebar_position: 12
---

![Versão](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Atualizado](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Recurso Pro
Esta página documenta um recurso do complemento **MHM Rentiva Pro**. Ele não faz parte da edição gratuita
Lite no WordPress.org e requer o Pro instalado junto com o Lite, além de uma licença válida.
Consulte [Edições — Lite vs Pro](/docs/) para ver a divisão completa ou adquira o Pro em [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Objetivo
Esta página descreve os estados do fluxo de trabalho, as regras de transição e as barreiras de segurança pelas quais uma solicitação de repasse passa, da criação à finalização.
:::

# 🔄 Ciclo de vida do repasse

O MHM Rentiva usa uma **máquina de estados de aprovação** rigorosa para gerenciar os processos de repasse. Cada transição está sujeita tanto à pontuação de risco do sistema quanto à intervenção humana (Maker-Checker).

---

## 🏗️ Estados

Toda solicitação de repasse no sistema está em um dos seguintes estados:

| Estado | Código | Descrição |
| :--- | :--- | :--- |
| **Pendente** | `pending` | Solicitação recém-criada, aguardando análise de risco. |
| **Em análise** | `under_review` | Etapa de análise manual para solicitações de risco médio. |
| **Aprovado – Etapa 1** | `approved_stage_1` | Aprovação de primeiro nível obtida (análise concluída). |
| **Aprovado – Etapa 2** | `approved_stage_2` | Etapa de aprovação final (Finalize). |
| **Bloqueado por tempo** | `time_locked` | Aprovado, mas aguardando dentro do "Período de carência". |
| **Executado** | `executed` | Repasse concluído com sucesso (Ledger fechado). |
| **Rejeitado** | `rejected` | Solicitação rejeitada, saldo devolvido ao fornecedor. |

---

## 🌳 Diagrama de transição de estados

```mermaid
stateDiagram-v2
    [*] --> Pending
    
    Pending --> UnderReview: Medium Risk
    Pending --> ApprovedStage2: Low Risk (Fast Track)
    Pending --> Rejected: Failed Check
    
    UnderReview --> ApprovedStage1: Reviewer Approved
    UnderReview --> Rejected: Reviewer Denied
    
    ApprovedStage1 --> ApprovedStage2: Finalizer Approved
    
    ApprovedStage2 --> TimeLocked: Locked for Cooling
    
    TimeLocked --> Executed: Lock Expired / Bypassed
    TimeLocked --> Rejected: Fraud Detected During Lock
    
    Executed --> [*]
    Rejected --> [*]
```

---

## 🛡️ Regras de transição

### 1. Segregação Maker-Checker
A pessoa que aprova um repasse (`Checker`) não pode ser a mesma que o iniciou ou preparou (`Maker`). Essa regra é aplicada no nível do código (`ApprovalStateMachine::validate_transition`) para evitar condutas internas indevidas.

### 2. Via rápida (Fast-Track)
Solicitações com pontuação de risco **BAIXA** podem passar diretamente de `Pending` para `Approved Stage 2`, ignorando `Under Review`. Essa é uma conveniência aplicada a fornecedores confiáveis para reduzir a carga operacional.

### 3. Atualizações atômicas
As transições de estado são executadas de forma **atômica** no banco de dados. A consulta `UPDATE ... WHERE current_state = old_state` impede que dois administradores atuem simultaneamente na mesma solicitação de repasse (condição de corrida).

---

## ⏳ Bloqueio por tempo e finalização
Quando `Approved Stage 2` é concedido, o saldo é deduzido atomicamente do Ledger como `payout_debit`, mas o pagamento físico ainda não é enviado. Os fundos aguardam no status `Time Locked`. Quando o período de bloqueio expira, o sistema move automaticamente o repasse para `Executed`.

## Resumo da seção
- As transições de estado são restringidas por **uma matriz rigorosa**; transições arbitrárias não são possíveis.
- O **Maker-Checker** é o pilar fundamental de segurança do sistema.
- O **bloqueio por tempo** oferece a oportunidade de "Reverter" transações incorretas.

## Registro de alterações
| Data | Versão | Nota |
|---|---|---|
| 23.04.2026 | 4.27.2 | Tradução para o inglês adicionada. |
| 19.03.2026 | 4.21.2 | Página atualizada com a matriz de estados do ApprovalStateMachine e a lógica de bloqueio por tempo. |
