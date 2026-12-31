---
id: financial-data-dictionary
title: "Dicionário de dados financeiros"
sidebar_label: "Dicionário de dados financeiros"
sidebar_position: 6
---

![Versão](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Atualizado](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Recurso Pro
Esta página documenta um recurso do complemento **MHM Rentiva Pro**. Ele não faz parte da edição gratuita
Lite no WordPress.org e exige o Pro instalado junto com o Lite, além de uma licença válida.
Consulte [Edições — Lite vs Pro](/docs/) para ver a divisão completa ou adquira o Pro em [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Objetivo
Esta página é a documentação de referência padrão para todas as palavras-chave, campos de banco de dados e definições técnicas usadas no módulo financeiro do MHM Rentiva.
:::

# 📖 Dicionário de dados financeiros

Os dados financeiros no ecossistema MHM Rentiva são armazenados em três camadas principais: **Configurações globais (Options)**, **Informações do usuário (User Meta)** e **Detalhes da transação (Payout/Booking Meta)**.

## ⚙️ Configurações globais (Options)
Configurações financeiras de todo o sistema armazenadas na tabela `wp_options`:

| Chave | Tipo | Descrição |
| :--- | :--- | :--- |
| `mhmrentiva_min_payout_amount` | `float` | Saldo mínimo que um fornecedor precisa ter para solicitar um repasse. |
| `mhmrentiva_global_payout_freeze` | `bool` | Chave de emergência que interrompe todos os repasses em todo o sistema. |
| `mhmrentiva_payout_webhook_secret`| `string` | Chave secreta assinada com HMAC usada para notificações de repasse. |
| `mhmrentiva_commission_tiers` | `json` | Valores-limite que determinam as taxas de desconto com base no volume de vendas. |

---

## 👤 Dados financeiros do fornecedor (User Meta)
Dados armazenados por fornecedor na tabela `wp_usermeta`:

| Chave | Tipo | Descrição |
| :--- | :--- | :--- |
| `_mhmrentiva_vendor_commission_rate` | `float` | Taxa de comissão fixa definida especificamente para este fornecedor (substituição). |
| `_mhmrentiva_vendor_payout_freeze` | `bool` | Status de bloqueio que impede apenas este fornecedor de receber repasses. |
| `_mhmrentiva_vendor_tier_id` | `string` | O nível de desempenho ao qual o fornecedor pertence atualmente. |

---

## 💰 Dados de repasse (Post Meta)
Metadados armazenados no tipo de post `mhmrentiva_payout`:

| Chave | Tipo | Descrição |
| :--- | :--- | :--- |
| `_mhmrentiva_payout_amount` | `float` | Valor líquido solicitado ou pago. |
| `_mhmrentiva_payout_status` | `string` | Status: `pending`, `processing`, `completed`, `rejected`. |
| `_mhmrentiva_payout_external_ref` | `string` | Número de referência do banco ou do gateway de pagamento (Stripe etc.). |
| `_mhmrentiva_payout_rejection_reason` | `string` | Texto explicativo inserido para solicitações rejeitadas. |

---

## 🔑 Capacidades
Capacidades do WordPress necessárias para gerenciar operações financeiras:

- **`mhmrentiva_approve_payout`**: Permissão para aprovar solicitações de repasse.
- **`mhmrentiva_freeze_payout`**: Permissão para congelar/bloquear repasses.
- **`mhmrentiva_view_financial_audit`**: Permissão para visualizar logs de auditoria e detalhes do Ledger.

---

## 🔄 Mapa de relacionamento dos dados

```mermaid
graph LR
    U[User Meta] -- overrides --> P[Policy]
    O[Options] -- defines --> P
    P -- resolves --> C[Commission]
    C -- records --> L[Ledger]
    L -- sums to --> PM[Payout Meta]
```

## Resumo da seção
- Todas as chaves financeiras são armazenadas com o prefixo `_mhmrentiva_` (meta privado).
- Operações críticas (por exemplo, `payout_status`) só podem ser alteradas por usuários autorizados (Capacidades).
- Para os campos da tabela Ledger, consulte a página [Modelo do Ledger](./financial-ledger-model).

## Histórico de alterações
| Data | Versão | Observação |
|---|---|---|
| 23.04.2026 | 4.27.2 | Tradução para o inglês adicionada. |
| 19.03.2026 | 4.21.2 | Página atualizada para refletir as chaves Meta e Option atuais do plugin. |
