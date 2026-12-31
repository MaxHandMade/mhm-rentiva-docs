---
id: payment-settings
title: "Arquitetura da classe PaymentSettings (UI e integração)"
sidebar_label: "Configurações de pagamento (técnico)"
sidebar_position: 5
---

![Versão](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Atualizado](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Objetivo
Esta página explica a arquitetura das configurações de pagamento do MHM Rentiva e como a classe `PaymentSettings` faz a ponte com o **WooCommerce** para gerenciar os gateways de pagamento, em vez de gerenciá-los diretamente.
:::

# 💳 Classe PaymentSettings

O MHM Rentiva segue o princípio "Não reinvente a roda" para garantir segurança e flexibilidade nos pagamentos, delegando todo o processamento de pagamentos à camada do **WooCommerce**. `PaymentSettings` é uma central de controle que monitora a saúde dessa integração.

---

## 🏗️ Estratégia arquitetural: delegação

O núcleo do MHM Rentiva não processa diretamente dados de cartão de crédito ou bancários. Em vez disso:
1.  **Frontend:** quando o formulário de reserva é concluído, um pedido do WooCommerce é criado.
2.  **PaymentSettings:** esta classe verifica se o WooCommerce está ativo e direciona o administrador para o local correto nas configurações do WC.
3.  **Conformidade legal:** os dados de pagamento são armazenados conforme os padrões do WC; o MHM Rentiva apenas referencia o ID da transação.

---

## 🛡️ Monitoramento do status da integração

O método `render_payment_section_description()` verifica em tempo real se o sistema pode aceitar pagamentos:

```php
// Is WooCommerce loaded?
if ( class_exists( 'WooCommerce' ) ) {
    // Quick link to WC Settings and Status Active badge
} else {
    // Critical warning prompting the admin to install WC
}
```

---

## 🔗 Registro e Settings API

`PaymentSettings` é registrada como uma seção na página central de configurações do MHM Rentiva (`SettingsCore::PAGE`).

-   **ID da seção:** `mhmrentiva_general_payment_section`
-   **Hook:** `admin_init` (por meio do `SettingsManager` central).

---

## 📋 Classes relacionadas

As configurações de pagamento não se limitam a esta classe; as configurações operacionais estão distribuídas entre as seguintes classes:

| Classe | Responsabilidade |
| :--- | :--- |
| `WooCommerceBridge` | Mapeamentos de produtos e pedidos. |
| `EmailSettings` | Configuração dos e-mails de confirmação pós-pagamento. |
| `MaintenanceSettings` | Limitação de taxa e regras de segurança nas páginas de pagamento. |

## Resumo da seção
- O MHM Rentiva não gerencia gateways de pagamento; ele usa o **WooCommerce** como motor.
- `PaymentSettings` exibe as configurações e o status de conexão dessa ponte.
- As configurações específicas de cada gateway (iyzico, Stripe etc.) são sempre feitas pelo WC.

## Histórico de alterações
| Data | Versão | Observação |
|---|---|---|
| 23.04.2026 | 4.27.2 | Tradução para o inglês adicionada. |
| 19.03.2026 | 4.21.2 | Página reescrita do zero para refletir a estratégia de delegação ao WooCommerce. |
