---
id: financial-ledger-model
title: "Modelo de dados do livro-razão (esquema e lógica)"
sidebar_label: "Modelo do livro-razão"
sidebar_position: 11
---

![Versão](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Atualizado](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Recurso Pro
Esta página documenta um recurso do complemento **MHM Rentiva Pro**. Ele não faz parte da edição gratuita
Lite no WordPress.org e exige o Pro instalado junto com o Lite, além de uma licença válida.
Consulte [Edições — Lite vs Pro](/docs/) para ver a divisão completa ou adquira o Pro em [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Objetivo
Esta página detalha o esquema de dados do livro-razão imutável (Immutable Ledger), as regras de armazenamento e a lógica financeira que formam a base do sistema financeiro do MHM Rentiva.
:::

# 🧾 Modelo de dados do livro-razão

A tabela `wp_mhmrentiva_ledger` é o repositório definitivo de registros de todos os eventos financeiros. Esta tabela é **somente de inclusão (Append-Only)**; as linhas existentes nunca são atualizadas nem excluídas.

---

## 🏗️ Esquema SQL (esquema técnico)

A estrutura principal da tabela usada pelo sistema é mostrada abaixo. `DECIMAL(12,2)` é usado para cálculos financeiros precisos.

```sql
CREATE TABLE wp_mhmrentiva_ledger (
    id BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
    tenant_id BIGINT UNSIGNED NOT NULL DEFAULT 1,
    transaction_uuid CHAR(36) NOT NULL, -- Idempotency Key
    vendor_id BIGINT UNSIGNED NOT NULL,
    booking_id BIGINT UNSIGNED NULL,
    order_id BIGINT UNSIGNED NULL,
    type VARCHAR(30) NOT NULL,          -- Transaction Type
    amount DECIMAL(12,2) NOT NULL,      -- Net Impact Amount
    gross_amount DECIMAL(12,2) NULL,    -- WC Order Total
    status VARCHAR(30) NOT NULL,        -- 'pending', 'cleared', 'reserved', 'revoked', 'held'
    policy_id BIGINT UNSIGNED NULL,     -- Associated Policy ID
    policy_version_hash CHAR(64) NULL,  -- Policy Hash for Auditing
    created_at DATETIME NOT NULL,
    PRIMARY KEY (id),
    UNIQUE KEY (transaction_uuid),      -- Duplicate Entry Prevention
    INDEX (vendor_id, status, created_at)
) ENGINE=InnoDB;
```

---

## 🔄 Tipos de transação e impacto no saldo

A coluna `type` determina como a transação afeta o saldo do fornecedor:

| Tipo de transação (`type`) | Impacto no saldo | Descrição |
| :--- | :--- | :--- |
| `commission_credit` | **Positivo (+)** | Ganhos de uma venda concluída. |
| `commission_refund` | **Negativo (-)** | Lançamento de estorno para um pedido reembolsado. |
| `payout_debit` | **Negativo (-)** | Repasse bem-sucedido feito ao fornecedor (saída). |
| `payout_reversal` | **Positivo (+)** | Estorno de um repasse que falhou ou foi devolvido. |

---

## 🛡️ Regras de domínio e segurança

### 1. Imutabilidade
De acordo com os padrões de auditoria financeira, operações `UPDATE` ou `DELETE` nesta tabela são estritamente proibidas. Se for necessária uma correção, deve ser adicionado um novo lançamento de estorno (correção/reembolso) que neutralize o erro.

### 2. UUID da transação (idempotência)
Cada evento financeiro (pagamento de pedido, aprovação de repasse) gera um UUID na sua origem. A restrição `UNIQUE` no nível do banco de dados impede que o sistema processe o mesmo evento duas vezes no nível do hardware.

### 3. Auditoria temporal
Todas as transações recebem um carimbo de data/hora em UTC por meio da coluna `created_at`. Os campos `policy_id` e `policy_version_hash` permitem verificar a política de comissão ativa no momento da transação mesmo 2 anos depois.

---

## 📊 Lógica de cálculo do saldo

O saldo disponível de um fornecedor é obtido somando as linhas "cleared" (liberadas) e "reserved" (reservadas). Um crédito `pending` ainda não pode ser pago (uma tarefa o libera 7 dias após ter sido registrado), e um crédito `held` (cujo pedido deixou de ser pago sem um reembolso integral) não é contabilizado em nenhum saldo, valor pendente, total de ganhos ou repasse até que um administrador o libere:

```sql
SELECT SUM(amount) FROM wp_mhmrentiva_ledger 
WHERE vendor_id = %d AND status IN ('cleared', 'reserved');
```

## Resumo da seção
- O tipo de dado é sempre **DECIMAL** (Float é proibido).
- A estrutura da tabela é **somente de inclusão (Append-Only)** e **isolada por locatário (Tenant-Isolated)**.
- Cada lançamento tem um **UUID** exclusivo.

## Histórico de alterações
| Data | Versão | Observação |
|---|---|---|
| 01.12.2026 | Pro 6.7.0 | Valores de status, incluindo `held`, e a regra de saldo corrigidos. |
| 23.04.2026 | 4.27.2 | Tradução para o inglês adicionada. |
| 19.03.2026 | 4.21.2 | Página atualizada com o esquema LedgerMigration e a matriz de impacto no saldo. |
