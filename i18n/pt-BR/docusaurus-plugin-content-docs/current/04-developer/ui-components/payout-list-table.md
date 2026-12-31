---
id: payout-list-table
title: "Tabela de lista de repasses (interface do admin)"
sidebar_label: "Tabela de lista de repasses"
sidebar_position: 6
---

![Versão](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Atualizado](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Recurso Pro
Esta página documenta um recurso do complemento **MHM Rentiva Pro**. Ele não faz parte da edição gratuita
Lite no WordPress.org e requer o Pro instalado junto com o Lite, além de uma licença válida.
Consulte [Edições — Lite vs Pro](/docs/) para ver a divisão completa ou adquira o Pro em [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Objetivo
Este documento descreve os recursos técnicos e o fluxo operacional da classe `PayoutListTable`, que gerencia a tela "Solicitações de repasse" no painel administrativo.
:::

# 🧾 Tabela de lista de repasses

`PayoutListTable` é o principal componente de interface do lado administrativo da camada de governança financeira do MHM Rentiva. Construído sobre a classe `WP_List_Table`, ele apresenta dados financeiros complexos em um formato legível e acionável.

---

## 🏗️ Responsabilidades principais

1.  **Visão analítica:** exibição em tempo real dos saldos dos fornecedores e dos valores de repasse solicitados.
2.  **Filtragem segura:** listagem apenas das solicitações de repasse em estados válidos.
3.  **Gerenciamento de transações:** aprovação em massa e integração com exportação CSV.

---

## 📊 Estrutura das colunas e fontes de dados

Cada coluna da tabela é alimentada por diferentes camadas do banco de dados:

| Coluna | Fonte de dados | Descrição |
| :--- | :--- | :--- |
| **Fornecedor** | `WP_User` | Nome de exibição e ID do fornecedor que enviou a solicitação. |
| **Valor** | `post_meta` | Valor de repasse solicitado (formatado com `wc_price`). |
| **Saldo** | `Ledger` | Saldo disponível atual do fornecedor na tabela Ledger. |
| **Status** | `post_status` | Status da solicitação (Pendente, Aprovado, Rejeitado). |
| **Solicitado em**| `post_date` | Data em que a solicitação foi criada (com normalização GMT). |

---

## ⚡ Ações em massa

### Aprovar em massa
Os administradores podem selecionar várias solicitações e acionar o mecanismo central de aprovação:
- **Método:** `process_bulk_approve()`
- **Como funciona:** chama `GovernanceService::process_approval` para cada ID selecionado.
- **Idempotência:** apenas solicitações `pending` são processadas; as já aprovadas são ignoradas (proteção contra débito duplo).

---

## 🔄 Status e códigos de cores

A tabela exibe os status das transações com cores dinâmicas:
- 🟡 **Pendente:** aguardando aprovação.
- 🔵 **Aprovado:** aprovado (ordem de pagamento emitida).
- 🟢 **Confirmado:** finalizado (concluído no lado do banco/processador).
- 🔴 **Rejeitado / Falhou:** rejeitado ou ocorreu um erro.

## 🛡️ Segurança e autorização

- **Capacidade:** a capacidade `mhmrentiva_approve_payout` é necessária para executar ações em massa.
- **Nonce:** todas as ações em massa passam pela segurança padrão do WP.
- **Proteção de idempotência:** dentro de `PayoutListTable`, uma verificação `post_status` é realizada antes de cada operação para evitar processamento duplicado no nível do código.

## Resumo da seção
- `PayoutListTable` é uma ferramenta administrativa interna que exibe o livro-razão financeiro.
- Os dados são obtidos de forma híbrida a partir de `Ledger` e `post_meta`.
- A aprovação em massa passa pelo filtro **GovernanceService**.

## Registro de alterações
| Data | Versão | Observação |
|---|---|---|
| 23.04.2026 | 4.27.2 | Tradução para o inglês adicionada. |
| 19.03.2026 | 4.21.2 | Classe PayoutListTable atualizada com aprovação em massa e integração com o livro-razão. |
