---
id: payout-webhook-auth
title: "Autenticação de webhooks de pagamento"
sidebar_label: "Autenticação de webhook de repasse"
sidebar_position: 80
---

![Versão](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Atualizado](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Finalidade
`PayoutWebhookAuth` é uma camada de segurança especializada usada para verificar a autenticidade das notificações (webhooks) recebidas de serviços de pagamento externos.
:::

# 🔒 Autenticação de webhooks de pagamento

O MHM Rentiva submete toda notificação de pagamento recebida do mundo externo a um rigoroso processo de verificação para manter a integridade dos dados financeiros.

---

## 🛡️ 1. Modelo de autenticação

Este componente funciona como uma extensão da classe `AuthHelper` e usa apenas as chaves dedicadas definidas para os provedores de serviços de pagamento (PSPs).

- **Verificação da origem:** verifica se as requisições vêm apenas de endereços IP conhecidos ou com uma identidade de aplicativo válida.
- **Chave secreta:** uma `Webhook Secret` exclusiva é definida para cada integração de PSP.

---

## ✍️ 2. Verificação de assinatura

O método de segurança mais usado é `HMAC-SHA256`. O processo consiste nas seguintes etapas:

1. **Extração do cabeçalho:** o valor `X-Rentiva-Signature` do cabeçalho da requisição é obtido.
2. **Geração do hash:** um novo hash é calculado no servidor usando o corpo bruto da requisição recebida e a `Webhook Secret` do sistema.
3. **Comparação:** o hash calculado é comparado com a assinatura do cabeçalho usando `hash_equals()` (seguro contra ataques de temporização).

---

## ⏳ 3. Proteção contra repetição e limite de taxa

### Verificação do carimbo de data/hora
O carimbo de data/hora da requisição é comparado com a hora do servidor. Se a diferença ultrapassar 5 minutos (300 s), a requisição é tratada como um "ataque de repetição" (Replay Attack) e rejeitada.

### Limitador de taxa de webhooks
- Se mais de uma notificação chegar para o mesmo ID de transação por segundo, o sistema processa apenas a primeira.
- A classe `WebhookRateLimiter` gerencia as chamadas duplicadas (novas tentativas) originadas do provedor de pagamento.

---

## ⚙️ 4. Estratégia de operação idempotente

Se o provedor de serviços de pagamento enviar novamente a mesma notificação de sucesso (`confirmed`):
- O sistema verifica o status dessa operação no banco de dados.
- Se a operação já estiver "Concluída", nenhuma operação no Ledger é realizada, mas `200 OK` é retornado ao provedor de serviços para sinalizar que o processo foi finalizado.

## Resumo da seção
- `PayoutWebhookAuth` é a camada de segurança mais crítica para impedir manipulações financeiras.
- O uso de `hash_equals` protege contra ataques de temporização.
- A proteção contra repetição impede que requisições antigas ou interceptadas sejam executadas novamente.

## Registro de alterações
| Data | Versão | Observação |
|---|---|---|
| 23.04.2026 | 4.27.2 | Tradução para o inglês adicionada. |
| 19.03.2026 | 4.21.2 | Adicionados detalhes sobre HMAC-SHA256, hash_equals e proteção contra Replay Attack. |
