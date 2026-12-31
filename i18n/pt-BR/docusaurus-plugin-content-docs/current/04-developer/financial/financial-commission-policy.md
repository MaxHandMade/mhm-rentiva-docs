---
id: financial-commission-policy
title: "Sistema de comissão e políticas"
sidebar_label: "Comissão e políticas"
sidebar_position: 5
---

![Versão](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Atualizado](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Recurso Pro
Esta página documenta um recurso do complemento **MHM Rentiva Pro**. Ele não faz parte da edição gratuita
Lite no WordPress.org e exige o Pro instalado junto com o Lite, além de uma licença válida.
Consulte [Edições — Lite vs Pro](/docs/) para ver a divisão completa ou adquira o Pro em [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Objetivo
Esta página documenta como as taxas de comissão são determinadas, como funcionam as políticas versionadas (`PolicyService`) e como operam os incentivos por desempenho (`TierService`).
:::

# 🏷️ Sistema de comissão e políticas

O MHM Rentiva usa uma **Hierarquia de resolução de comissões** determinística e em várias camadas para calcular as taxas de comissão. O sistema oferece suporte tanto a regras globais quanto a acordos comerciais personalizados (substituições).

## 📉 Hierarquia de resolução

`CommissionResolver` determina qual taxa se aplica a uma reserva por meio de uma verificação em 4 níveis, do mais específico ao mais geral:

| Prioridade | Nível | Meta / Origem | Descrição |
| :--- | :--- | :--- | :--- |
| **1** | **Substituição por Veículo** | `_mhmrentiva_vendor_commission_rate` | Se uma taxa específica for atribuída ao próprio veículo, ela tem a prioridade mais alta. |
| **2** | **Substituição por Fornecedor** | `_mhmrentiva_vendor_commission_rate` | Se uma taxa específica for atribuída ao usuário fornecedor (e não houver substituição por veículo), ela se aplica. |
| **3** | **Incentivo por Faixa** | `TierService` | Um desconto adicional é aplicado sobre a taxa global com base no desempenho do fornecedor nos últimos 30 dias. |
| **4** | **Política global** | `CommissionPolicy` | Se nenhuma outra regra corresponder, a taxa da política padrão do sistema é aplicada. |

---

## 🌳 Árvore de decisão da resolução de comissões

```mermaid
graph TD
    Start[Commission Calculation Started] --> V{Vehicle Override exists?}
    V -- Yes --> VR[Rate = Vehicle Rate]
    V -- No --> Vend{Vendor Override exists?}
    
    Vend -- Yes --> VendR[Rate = Vendor Rate]
    Vend -- No --> Tier{Eligible for Tier System?}
    
    Tier -- Yes --> TierR[Rate = Policy - Tier Discount]
    Tier -- No --> GP[Rate = Global Policy Rate]
    
    VR --> Result[CommissionResult]
    VendR --> Result
    TierR --> Result
    GP --> Result
```

---

## 📜 Versionamento e auditoria de políticas

Toda taxa de comissão no sistema está vinculada a um objeto **Política** (`MHMRentiva\Core\Financial\CommissionPolicy`).

- **Hash imutável:** um `version_hash` exclusivo é gerado a cada alteração de política.
- **Consistência de auditoria:** quando uma entrada do Ledger é criada, o `policy_id` e o `version_hash` atuais são registrados no lançamento. Isso comprova por que determinada taxa foi usada, mesmo 2 anos depois.
- **Resolução baseada em tempo:** o método `PolicyService::resolve_policy_at()` encontra a política que estava ativa no momento em que a reserva foi criada. Atualizações retroativas não corrompem registros antigos.

---

## 💎 Sistema de faixas e incentivos

`TierService` foi projetado para recompensar fornecedores com alto volume de vendas:
- **Verificação da receita líquida:** calculada a partir do saldo "Liberado" dos últimos 30 dias.
- **Desconto adicional:** o desconto por faixa se aplica somente sobre a **Política global**. Fornecedores com acordo personalizado (substituição) não podem se beneficiar adicionalmente do desconto por faixa.

## Resumo da seção
- Ordem de resolução: **Veículo > Fornecedor > Faixa > Global**.
- Todas as decisões se baseiam em políticas **determinísticas** e **versionadas**.
- Um instantâneo da política é capturado em cada cálculo para fins de auditoria financeira.

## Registro de alterações
| Data | Versão | Observação |
|---|---|---|
| 23.04.2026 | 4.27.2 | Tradução para o inglês adicionada. |
| 19.03.2026 | 4.21.2 | Página atualizada com a hierarquia de 4 níveis e a lógica de desconto por faixa. |
