---
id: financial-test-strategy
title: "Estratégia de testes financeiros e garantia"
sidebar_label: "Estratégia de testes financeiros"
sidebar_position: 1
---

![Versão](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Documentação](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Atualizado](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::important Aviso crítico
Os testes da camada financeira devem passar com 100% de cobertura. Qualquer falha faz com que todo o sistema de pagamento seja bloqueado.
:::

# 🛡️ Estratégia de testes financeiros

A Camada Financeira do MHM Rentiva usa uma estratégia de testes em várias camadas para rastrear o dinheiro e evitar transações incorretas. Os princípios centrais dessa estratégia são **Imutabilidade** e **Atomicidade**.

---

## 🏗️ Camadas de teste

### 1. Testes do livro-razão
`LedgerTest.php` verifica que os registros do livro-razão nunca podem ser excluídos ou atualizados.
- **Regra:** apenas operações `INSERT` são permitidas.
- **Verificação:** checagens de saldo negativo e consistência do saldo total (checksum).

### 2. Atomicidade e regressão (`AtomicPayoutServiceTest`)
Garante que o sistema permaneça consistente quando uma transação de pagamento é interrompida (condição de corrida).
- **Cenário de teste:** a transação é totalmente revertida quando a conexão com o banco de dados cai.
- **Idempotência:** a mesma solicitação de pagamento não pode ser processada duas vezes.

### 3. Isolamento de locatários (`TenantIsolationTest`)
Verifica que os dados de transferência e de pagamento nunca se misturam entre fornecedores diferentes (locatários).
- **Controle:** o acesso de `vendor_a` aos dados do livro-razão de `vendor_b` é bloqueado.

---

## 🔒 Testes de reforço de segurança (Forensic Hardening)

`ForensicHardeningTest.php` audita a segurança dos dados segundo padrões forenses:
- **Detecção de adulteração:** detecção de qualquer modificação não autorizada em registros históricos.
- **Consistência de auditoria:** se as decisões de governança correspondem aos logs forenses.

---

## 🧪 Testes de governança e congelamento

As classes `GovernanceFreezeTest.php` e `GovernanceAuthorizationTest.php` verificam:
- **Congelamento:** o bloqueio imediato de solicitações de pagamento de um fornecedor de alto risco.
- **Autorização:** que o princípio Maker-Checker (impossibilidade de autoaprovação) não foi violado.

---

## 🔄 Diagrama do fluxo de testes

```mermaid
graph TD
    A[Start Transaction] --> B{Atomic Lock?}
    B -- Yes --> C[Ledger Entry]
    B -- No --> D[Error & Rollback]
    C --> E{Governance Filter}
    E -- Approved --> F[Payout Executed]
    E -- Denied --> G[Ledger Reversal]
```

## Resumo da seção
- Todos os testes financeiros estão localizados no diretório `tests/Core/Financial`.
- O **Forensic Hardening** preserva o valor de evidência forense do sistema.
- Os testes de regressão são executados automaticamente antes de cada versão.

## Registro de alterações
| Data | Versão | Observação |
|---|---|---|
| 23.04.2026 | 4.27.2 | Tradução para o inglês adicionada. |
| 19.03.2026 | 4.21.2 | Página atualizada de acordo com os testes de Forensic Hardening e de isolamento de locatários. |
