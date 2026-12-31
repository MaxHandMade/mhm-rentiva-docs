---
id: transfer-and-webhook-testing
title: "Estratégia de testes de traslado e webhook"
sidebar_label: "Testes de traslado/webhook"
sidebar_position: 4
---

![Versão](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Atualizado](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Recurso Pro
Esta página documenta um recurso do complemento **MHM Rentiva Pro**. Ele não faz parte da edição gratuita
Lite no WordPress.org e requer o Pro instalado junto com o Lite, além de uma licença válida.
Consulte [Edições — Lite vs Pro](/docs/) para ver a divisão completa ou adquira o Pro em [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Objetivo
Esta página documenta os processos de teste do módulo de traslado do MHM Rentiva, que opera de forma assíncrona, e dos endpoints de webhook expostos externamente.
:::

# 🛰️ Modelo de testes de traslado e webhook

As camadas de traslado e webhook são os endpoints mais críticos pelos quais o sistema se comunica com o mundo externo. Por esse motivo, os cenários de teste são construídos com base no princípio "Safe Reject" (rejeição segura).

---

## 🛣️ Testes de traslado e localização

Os testes executados via `HybridLocationTest.php` verificam a lógica de busca baseada em localização e de cálculo de rotas:
- **Lógica de dados híbrida:** verifica se as localizações são obtidas de forma consistente tanto dos metadados quanto das tabelas personalizadas.
- **Integridade das rotas:** testa se o sistema produz o "Fallback" correto (mensagem de erro ou rota alternativa) para rotas não definidas.
- **Busca assíncrona:** executa testes de desempenho e precisão nas consultas de busca baseadas em localização feitas pelo frontend.

---

## 🛡️ Segurança de webhooks e limitação de taxa

As notificações vindas de fontes externas (banco, provedor de pagamento etc.) passam por uma verificação rigorosa com `WebhookRateLimiterTest.php`:
- **Limitação de taxa (Rate Limiting):** bloqueio imediato de picos anormais de tráfego (DDoS ou tentativas de força bruta) vindos do mesmo IP ou origem.
- **Validação do payload:** verificação da assinatura (HMAC) e validação do esquema JSON dos dados recebidos.
- **Idempotência:** prevenção do processamento duplicado da mesma notificação de webhook.

---

## ⚠️ Cenários negativos (casos extremos)

As seguintes situações são sempre testadas para medir a resiliência do sistema:
- **Conflito entre linhas:** tentativa de reservar um veículo em duas rotas de traslado diferentes simultaneamente.
- **Assinatura de webhook inválida:** requisições com assinaturas incorretas ou expiradas devem retornar `401 Unauthorized`.
- **Parâmetro ausente:** tratamento de requisições feitas sem dados de coordenadas ou cidade durante o cálculo de rotas.

---

## 📊 Diagrama do fluxo de testes (webhook)

```mermaid
graph LR
    A[External Request] --> B{Rate Limiter?}
    B -- Valid --> C{Signature Check?}
    B -- Blocked --> H[429 Too Many Requests]
    C -- Valid --> D[Message Processing]
    C -- Invalid --> I[401 Unauthorized]
    D --> E[Ledger Update]
```

## Resumo da seção
- Os testes de webhook colocam a segurança no centro.
- Os testes de traslado validam a arquitetura de "Localização híbrida".
- Ambos os módulos passam por testes de resiliência contra erros assíncronos (timeout, condição de corrida).

## Registro de alterações
| Data | Versão | Observação |
|---|---|---|
| 23.04.2026 | 4.27.2 | Tradução para o inglês adicionada. |
| 19.03.2026 | 4.21.2 | Página atualizada de acordo com os padrões HybridLocationTest e WebhookRateLimiterTest. |
