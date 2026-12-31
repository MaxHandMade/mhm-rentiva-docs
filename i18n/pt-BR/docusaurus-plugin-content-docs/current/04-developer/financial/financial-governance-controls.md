---
id: governance-controls
title: "Controles de governança e segurança"
sidebar_label: "Controles de governança"
sidebar_position: 7
---

![Versão](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Atualizado](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Recurso Pro
Esta página documenta um recurso do complemento **MHM Rentiva Pro**. Ele não faz parte da edição gratuita
Lite no WordPress.org e exige o Pro instalado junto com o Lite, além de uma licença válida.
Consulte [Edições — Lite vs Pro](/docs/) para ver a divisão completa ou obtenha o Pro em [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Finalidade
Esta página descreve a análise de risco, a hierarquia de aprovação e os mecanismos de auditoria no processo financeiro de repasse.
:::

# ⚖️ Controles de governança

`GovernanceService` é uma camada inteligente de governança projetada para garantir a correção e a segurança das transações financeiras. Independentemente da mecânica financeira, ela responde apenas à pergunta: "Quem pode aprovar o quê, e com qual risco?"

## 🛡️ Camadas de segurança principais

### 1. Controles de congelamento
Antes que qualquer transação seja iniciada, o sistema realiza uma verificação de congelamento em duas etapas:
- **Congelamento global:** se a configuração `mhmrentiva_global_payout_freeze` estiver ativa, todos os repasses são interrompidos imediatamente.
- **Congelamento de fornecedor:** solicitações de fornecedores com o meta `_mhmrentiva_vendor_payout_freeze` são rejeitadas.

### 2. Motor de risco (análise de risco determinística)
O sistema gera uma pontuação de risco para cada solicitação de repasse com base nos seguintes critérios:
- **Tempo do fornecedor:** fornecedores mais recentes recebem uma pontuação de risco mais alta.
- **Taxa de cancelamento:** fornecedores com alta taxa de reembolso/cancelamento são sinalizados para revisão.
- **Limite de valor:** repasses acima de determinados limites são automaticamente marcados como "Alto risco".

### 3. Maker-Checker (princípio da dupla aprovação)
Para evitar fraudes internas, nenhum administrador pode aprovar sozinho um repasse que ele mesmo iniciou ou criou:
- **Maker:** a pessoa que criou a solicitação ou realizou a revisão inicial.
- **Checker:** outra pessoa autorizada, diferente da primeira, que dá a aprovação final.
- *Exceção:* somente administradores seniores com a capacidade `mhmrentiva_override_maker_checker` podem contornar essa regra (e a ação é registrada no log forense).

---

## 🔄 Fluxo de trabalho de governança

```mermaid
graph TD
    A[Payout Request] --> B{Freeze Check}
    B -- Active --> Error[Transaction Rejected]
    B -- Inactive --> C[Risk Engine: Score Context]
    
    C --> D{Risk Level?}
    D -- High Risk --> E[Auto-Flag & Freeze]
    D -- Mid/Low --> F{Level 1 Approval}
    
    F --> G{Maker == Checker?}
    G -- Yes --> H{Bypass Capability?}
    H -- No --> Error
    H -- Yes --> I[Level 2 Final Approval]
    G -- No --> I
    
    I --> J[Time-Lock: Cooling Period]
    J --> K[Atomic Execute]
```

---

## 🏛️ Trilha de auditoria

Todas as decisões de governança são armazenadas de forma **imutável** na tabela `wp_mhmrentiva_payout_audit`:
- **Hash de IP:** o rastro de IP do autor da ação é armazenado como SHA-256 para preservar a privacidade.
- **Constantes de ação:** ações como `submit_payout`, `review_payout`, `finalize_payout`, `bypass_time_lock` são registradas.
- **Metadados JSON:** a pontuação de risco atual, o estado do fluxo de trabalho e os detalhes contextuais são registrados em cada evento.

---

## ⏳ Bloqueios temporais
Repasses aprovados de alto valor são colocados na fase `STATE_TIME_LOCKED`. Durante esse período, os fundos ficam reservados, mas não são enviados imediatamente ao canal de pagamento (Webhook). Esse "período de resfriamento" é a última linha de defesa para reverter transações incorretas ou suspeitas.

## Resumo da seção
- Hierarquia de segurança: **Congelamento > Motor de risco > Maker-Checker > Bloqueio temporal**.
- Todas as decisões são permanentemente rastreáveis na tabela **payout_audit**.
- `GovernanceService` evita o abuso do processo, não erros financeiros.

## Registro de alterações
| Data | Versão | Observação |
|---|---|---|
| 23.04.2026 | 4.27.2 | Tradução para o inglês adicionada. |
| 19.03.2026 | 4.21.2 | Página atualizada para refletir o motor de risco e a estrutura Maker-Checker do GovernanceService. |
