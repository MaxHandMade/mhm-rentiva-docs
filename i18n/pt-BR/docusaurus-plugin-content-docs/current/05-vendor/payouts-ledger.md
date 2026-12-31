---
id: payouts-ledger
title: "Repasses e livro-razão"
sidebar_label: "Repasses e livro-razão"
sidebar_position: 10
---

![Versão](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Atualizado](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Recurso Pro
Esta página documenta um recurso do complemento **MHM Rentiva Pro**. Ele não faz parte da edição gratuita
Lite no WordPress.org e requer o Pro instalado junto com o Lite, além de uma licença válida.
Consulte [Edições — Lite vs Pro](/docs/) para ver a divisão completa ou adquira o Pro em [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Finalidade
O MHM Rentiva usa um mecanismo financeiro chamado "Model B" — imutável e sempre auditável. Este documento explica como os ganhos dos fornecedores são calculados e como os processos de repasse são gerenciados de forma atômica.
:::

# 💳 Mecanismo financeiro e ciclo de repasse

O sistema calcula os saldos dos fornecedores usando um livro-razão do tipo somente inclusão (append-only), em vez de um campo de saldo dinâmico.

---

## 🏗️ 1. Estrutura do livro-razão Model B

O livro-razão é a única fonte da verdade para todos os dados financeiros do sistema.

### Princípio da imutabilidade
- **Atualização/exclusão proibidas:** nenhuma linha do livro-razão pode ser atualizada ou excluída.
- **Lançamentos de correção:** uma transação com erro só pode ser corrigida por um lançamento de estorno.
- **Isolamento SaaS:** cada lançamento está associado a um `tenant_id`.

### Tipos de lançamento
| Tipo | Direção | Descrição |
|---|---|---|
| `commission_credit` | `+` | Ganhos de um pedido pago de uma reserva, registrados quando o pedido está em Processando (pagamento na entrega: Concluído). |
| `payout_debit` | `−` | Redução do saldo decorrente de uma solicitação de repasse aprovada. |
| `refund` | `−` | Reembolso de uma reserva cancelada. |

### Quem recebe o crédito e como funcionam os reembolsos

- **O proprietário do veículo recebe o crédito.** O crédito de comissão é registrado para o fornecedor dono do veículo alugado, independentemente de quem abriu a reserva (um cliente no checkout ou um administrador inserindo-a manualmente). O valor **Pendente (em compensação)** e **Reservas, últimos 30 dias** do painel do fornecedor contabilizam as reservas dos veículos desse fornecedor.
- **Sua própria frota não registra nenhuma linha.** Um veículo que pertence ao site, e não a um fornecedor, não gera nenhuma linha no livro-razão.
- **Um reembolso estorna o crédito ao qual se refere.** Um reembolso é deduzido do fornecedor cujo crédito ele estorna, na taxa de comissão desse crédito, mesmo que o veículo tenha mudado de dono depois.
- **Sem crédito, sem débito.** Um reembolso de um pedido que nunca foi pago (por exemplo, uma transferência bancária reembolsada enquanto ainda estava em processamento) não registra nada, e o fornecedor não é debitado. Se o pedido for pago mais tarde, o crédito e o reembolso são registrados juntos, na taxa de comissão do crédito; um pedido por transferência bancária reembolsado integralmente antes de ser pago não deixa nada na conta do fornecedor.
- **O selo do perfil do fornecedor** é atualizado quando um aluguel é concluído.
- **Licença expirada:** enquanto o Pro estiver ativo, o livro-razão continua sendo registrado, inclusive quando a licença expirou ou está sendo renovada. Os repasses aguardam a licença.

### Status do crédito

| Status | Significado |
|---|---|
| `pending` | Recém-registrado. Exibido como **Pendente (em compensação)** no painel do fornecedor; ainda não pode ser pago. |
| `cleared` | Uma tarefa executada a cada hora compensa um crédito 7 dias após o seu registro. Somente créditos compensados contam no **Saldo disponível**. |
| `held` | O pedido deixou de estar pago sem um reembolso integral (um pedido com pagamento na entrega que volta de Concluído para Processando conta como não pago). Nenhum saldo, valor pendente, total de ganhos ou repasse o contabiliza; o painel do fornecedor exibe **Em espera**. Você o libera ou reembolsa o pedido no WooCommerce (um reembolso integral o libera automaticamente). |

Consulte [Gerenciamento de fornecedores](/docs/vendor/vendor-management#commission-and-the-remainder) para saber quando um crédito é registrado e como funciona o aviso.

:::info Alterado no Pro 6.5.0
Antes da versão 6.5.0, a comissão podia ser creditada ao cliente que fez a reserva, e um reembolso referente a um veículo do próprio site podia debitar o cliente. As linhas registradas antes da atualização não são corrigidas.
:::

No painel do fornecedor, cada lançamento do livro-razão exibe seu status com um nome traduzido e um tom, e não com a palavra bruta em inglês: um lançamento retido aparece como **Em espera** (desde o Pro 6.8.1).

---

## ⚛️ 2. Processo de repasse atômico (`AtomicPayoutService`)

As aprovações de repasse ocorrem dentro de uma **transação** no nível do banco de dados. Isso garante que todo o processo seja revertido se alguma etapa falhar.

### Etapas do processo:
1. **Verificação prévia:** verificação de saldo e status (fora da transação).
2. **START TRANSACTION:** bloqueio do banco de dados iniciado.
3. **Proteção de concorrência:** `post_status` é lido novamente do banco de dados (prevenção de condição de corrida).
4. **Registro no livro-razão:** o lançamento `payout_pending_debit` é criado.
5. **Atualização do CPT:** o post de repasse recebe o status `publish`.
6. **COMMIT:** todas as operações são persistidas se forem bem-sucedidas.

---

## 🛡️ 3. Camadas de prevenção de gasto duplo

Existem quatro camadas de proteção contra o risco de gasto duplo:

| Camada | Mecanismo | Nível |
|---|---|---|
| **L1: Aplicação** | Verificação de `vendor_has_pending_payout()`. | PHP / AJAX |
| **L2: Saldo** | Validação de `Ledger::get_balance() >= amount`. | Lógica de domínio |
| **L3: Transação** | Bloqueio de linha do InnoDB e proteção de status concorrente. | Banco de dados |
| **L4: Idempotência** | UUID único no formato `payout_{id}`. | Chave única do banco de dados |

---

## ⚙️ 4. Referência técnica da API

### Consulta de saldo
```php
// Returns the sum of entries with 'cleared' and 'reserved' statuses only.
$balance = Ledger::get_balance($vendor_id);
```

### Criando uma solicitação de repasse
```php
// PayoutService::request_payout()
// 1. Minimum limit (mhmrentiva_min_payout_amount) is checked.
// 2. Presence of a pending request is verified.
// 3. mhmrentiva_payout post is created.
```

---

## 📧 5. Notificações e hooks

| Hook | Gatilho | Destinatário |
|---|---|---|
| `mhmrentiva_payout_approved` | Quando o repasse é aprovado de forma atômica. | Fornecedor |
| `mhmrentiva_payout_rejected` | Quando o repasse é rejeitado pelo administrador. | Fornecedor |

## Resumo da seção
- A tabela do livro-razão usa uma arquitetura `APPEND-ONLY`.
- `AtomicPayoutService` garante a consistência do banco de dados por meio de transações.
- A prevenção de gasto duplo (idempotência) é aplicada no nível do UUID.

## Histórico de alterações
| Data | Versão | Observação |
|---|---|---|
| 15.12.2026 | Pro 6.8.1 | O livro-razão do fornecedor exibe cada status com seu nome traduzido; um lançamento retido aparece como **Em espera**. |
| 03.12.2026 | Pro 6.7.2 | Livro-razão registrado enquanto a licença está expirada; pagamento na entrega que volta para Processando fica retido. |
| 01.12.2026 | Pro 6.7.0 | Crédito registrado por pedido pago em Processando; status `held` documentado. |
| 18.11.2026 | Pro 6.5.0 | Documentados: comissão creditada ao proprietário do veículo, reembolsos contra o crédito original e nenhuma linha para a frota do próprio site. |
| 23.04.2026 | 4.27.2 | Tradução para o inglês adicionada. |
| 19.03.2026 | 4.21.2 | Adicionados detalhes do mecanismo Model B, transações atômicas e isolamento SaaS. |
