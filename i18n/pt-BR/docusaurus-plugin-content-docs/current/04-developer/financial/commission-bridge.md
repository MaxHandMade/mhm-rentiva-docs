---
id: commission-bridge
title: "Ponte de comissão do WooCommerce"
sidebar_label: "Ponte de comissão"
sidebar_position: 3
---

![Versão](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Atualizado](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Recurso Pro
Esta página documenta um recurso do complemento **MHM Rentiva Pro**. Ele não faz parte da edição gratuita
Lite no WordPress.org e requer o Pro instalado junto com o Lite, além de uma licença válida.
Consulte [Edições — Lite vs Pro](/docs/) para ver a divisão completa ou adquira o Pro em [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Finalidade
Esta página descreve como o componente `CommissionBridge` gerencia o fluxo de dados entre os pedidos do WooCommerce e o núcleo financeiro do MHM Rentiva (Ledger).
:::

# 🌉 Ponte de comissão do WooCommerce

`CommissionBridge` atua como um tradutor entre a camada de e-commerce (WooCommerce) e a camada de registro financeiro (Ledger). Ela escuta os eventos de pedido e os converte em lançamentos financeiros no Ledger.

## 🚀 Eventos de disparo (hooks)

A ponte funciona monitorando os seguintes eventos críticos do WooCommerce:

- **`woocommerce_payment_complete`**: disparado quando o pagamento é concluído com sucesso.
- **`woocommerce_order_status_processing`**: disparado quando um pedido passa para Processando. A comissão é registrada aqui, assim que o dinheiro estiver disponível.
- **`woocommerce_order_status_completed`**: disparado quando um pedido é marcado como concluído, manual ou automaticamente.
- **`woocommerce_order_status_changed`**: usado para reter um crédito quando um pedido pago deixa de estar pago.
- **`woocommerce_order_refunded`**: usado para criar um lançamento de estorno em operações de reembolso.

### Quando a comissão é registrada

Um crédito é registrado para **cada pedido pago** de uma reserva de um veículo de um fornecedor (sinal, saldo, alteração de preço), cada um com seu próprio UUID, quando o pedido está em Processando, Concluído ou Reembolsado. Os métodos de pagamento listados no filtro `mhmrentiva_pro_unpaid_processing_methods` (padrão `array( 'cod' )`, pagamento na entrega) chegam a Processando antes de o dinheiro ser recebido, por isso a comissão deles é registrada somente quando o pedido está **Concluído**.

### Créditos retidos

Se um pedido pago passar para `cancelled`, `on-hold`, `pending` ou `failed` sem um reembolso total, nenhuma linha de estorno é registrada. O status do crédito no ledger passa a ser `held`, que não é contabilizado em nenhum saldo, valor pendente, total de ganhos ou repasse, e que a rotina de compensação ignora. Um aviso ao administrador (**Liberar a comissão**, **Reembolsar o pedido**, **Abrir o pedido**) define o que acontece; um reembolso total pelo WooCommerce libera a retenção assim que as linhas de reembolso cancelam o crédito. Um pedido que contém uma reserva paga on-line junto com outros itens não pode ser atribuído: nenhum crédito é registrado e o aviso oferece **Fechar sem comissão**.

---

## 🔄 Fluxo de processamento financeiro

Quando um pedido é pago, o sistema segue estas etapas:

```mermaid
sequenceDiagram
    participant WC as WooCommerce
    participant CB as CommissionBridge
    participant CR as CommissionResolver
    participant L as Ledger
    
    WC->>CB: Payment Complete
    CB->>CB: Parse Booking ID & Vendor
    CB->>CR: Calculate(Amount, VendorID)
    CR-->>CB: Commission Logic Result
    CB->>CB: Generate UUID (pay_cmp_...)
    CB->>L: add_entry(LedgerEntry)
    L-->>CB: Entry Recorded
    CB->>CB: Flush Metric Cache
```

---

## 🛠️ Principais recursos e lógica

### 1. Idempotência (prevenção de lançamentos duplicados)
Um **UUID** exclusivo no formato `pay_cmp_{order_id}_{booking_id}` é gerado para cada lançamento. Mesmo que o WooCommerce dispare o mesmo evento várias vezes, a classe `Ledger` impede lançamentos duplicados graças a esse UUID.

### 2. Tratamento de reembolsos e lançamentos de estorno
Quando um pedido é reembolsado (`on_order_refunded`), em vez de excluir o lançamento existente, o sistema cria um novo **lançamento de reembolso** com valores opostos (saldo `-`). Isso é necessário para a integridade da trilha de auditoria financeira.

### 3. Sincronização de métricas
Assim que um lançamento financeiro é gravado no Ledger, `MetricCacheManager` é disparado para que os gráficos de desempenho por fornecedor e por veículo sejam atualizados imediatamente.

---

## 📋 Mapeamento de dados

| Campo do WooCommerce | Campo do Ledger | Descrição |
| :--- | :--- | :--- |
| `order_id` | `parent_id` / `source_id` | Indica que a origem é um pedido do WC. |
| `order_total` | `gross_amount` | Valor total incluindo impostos. |
| `currency` | `currency` | Moeda do pedido. |
| `_mhmrentiva_booking_id` | `reference_id` | Referência da reserva no MHM Rentiva. |

## Resumo da seção
- `CommissionBridge` converte eventos do WooCommerce em estruturas financeiras de transação.
- A **lógica de lançamento de estorno** impede a exclusão de dados.
- O uso de **UUID** garante a consistência dos dados (idempotência).

## Registro de alterações
| Data | Versão | Observação |
|---|---|---|
| 01.12.2026 | Pro 6.7.0 | Comissão registrada em Processando para cada pedido pago; créditos retidos. |
| 23.04.2026 | 4.27.2 | Tradução para o inglês adicionada. |
| 19.03.2026 | 4.21.2 | Página atualizada com a lógica de reembolso e detalhes de idempotência. |
