---
id: financial-operations-runbook
title: "Runbook de Operações Financeiras (L1/L2)"
sidebar_label: "Runbook de Operações"
sidebar_position: 1
---

![Versão](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Documentação](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Atualizado](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Objetivo
Este guia define as rotinas diárias e as etapas de intervenção críticas para a equipe de operações financeiras e os administradores do sistema do MHM Rentiva.
:::

# 📖 Runbook de Operações Financeiras

As operações financeiras consistem em etapas sequenciais projetadas para manter o fluxo de caixa e a integridade dos dados do sistema.

---

## 🕒 Conciliação diária

As verificações a seguir devem ser realizadas no início de cada dia útil:
1. **Repasses pendentes:** revise o tempo de espera das solicitações pendentes por meio do `Payout List Table`. Sinalize para revisão todas as solicitações com mais de 48 horas.
2. **Saldo do Ledger:** verifique se o saldo total de débito/crédito nas tabelas do Ledger é consistente com o `Net Balance` informado pelo sistema.
3. **Webhooks com falha:** examine a tabela `WebhookLog` para identificar notificações de pagamento com falha.

---

## ⚖️ Operações de governança

Procedimentos de intervenção via `GovernanceService` para situações críticas:

### ❄️ Congelamento de fornecedor
Quando uma atividade suspeita for detectada:
- Insira o ID do fornecedor no painel `Governance`.
- Ative a flag **Freeze** (congelamento).
- Essa ação suspende todos os repasses pendentes do fornecedor e o impede de criar novas solicitações.

### 🔓 Ciclo de aprovação de repasses (Maker-Checker)
- **Maker:** o responsável pelas operações revisa e lista a solicitação.
- **Checker:** o gerente financeiro executa a ação `Bulk Approve` após confirmar que o responsável pelas operações não aprovou um repasse para a própria conta.

---

## 📝 Verificação do log de auditoria

Em caso de qualquer disputa financeira:
1. Localize o ID da transação na tabela `mhmrentiva_ledger`.
2. Verifique se ele corresponde ao registro de auditoria criado por `GovernanceService::log_decision()`.
3. Confirme a integridade forense verificando a consistência do carimbo de data/hora e do endereço IP.

---

## 🔄 Gerenciamento de estornos

Para pagamentos incorretos ou duplicados:
- Use o método `Ledger::record_reversal()` para adicionar uma nova entrada de "Estorno".
- **Nunca** exclua ou atualize um registro existente do Ledger.

## Resumo da seção
- A permissão "Excluir" não existe em nenhum nível das etapas operacionais.
- Toda intervenção deve deixar um registro de auditoria.
- A conciliação diária é obrigatória para a saúde financeira do sistema.

## Registro de alterações
| Data | Versão | Observação |
|---|---|---|
| 23.04.2026 | 4.27.2 | Tradução para o inglês adicionada. |
| 19.03.2026 | 4.21.2 | Página atualizada com as etapas operacionais de conciliação e governança. |
