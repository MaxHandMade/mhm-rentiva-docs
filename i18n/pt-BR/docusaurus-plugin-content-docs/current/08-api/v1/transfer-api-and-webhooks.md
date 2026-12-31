---
id: transfer-api-and-webhooks
title: "Serviços de traslado e fluxos de webhook"
sidebar_label: "API de traslado e webhooks"
sidebar_position: 100
---

![Versão](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Atualizado](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Objetivo
Esta página explica a estrutura de operação assíncrona do módulo de traslado, o processo de adição ao carrinho e o tráfego de comunicação via webhook com serviços externos.
:::

# 🛣️ Serviços de traslado e fluxos de webhook

Diferentemente do módulo de aluguel, o módulo de traslado inclui precificação ponto a ponto e cálculos de rota personalizados. Esses processos são gerenciados de forma híbrida via AJAX e REST API.

---

## 🛒 1. Fluxo de reserva de traslado (frontend)

As interações do lado do cliente são executadas via AJAX para alto desempenho:

- **Ação:** `rentiva_transfer_add_to_cart`
- **Segurança:** a verificação de `rentiva_transfer_nonce` é obrigatória.
- **Modelo de dados:** adicionado ao carrinho do WooCommerce com uma tag `booking_type=transfer`.
- **Fluxo de trabalho:** o tipo de veículo selecionado, o número de passageiros e as informações da rota são validadas por `TransferPricingEngine` antes de serem refletidos no carrinho.
- **Serviços adicionais:** `selected_addons` lista os IDs dos serviços adicionais escolhidos, e `addon_qty` associa o ID de um serviço adicional à sua quantidade. A quantidade é limitada à **Quantidade máxima** do serviço adicional; um serviço adicional opcional solicitado 0 vezes é descartado, e uma solicitação sem quantidades recebe uma unidade de cada. A linha do carrinho e do pedido mostra "Nome × 2" quando mais de uma unidade é escolhida.
- **Número do voo:** `flight_number` só é lido quando o local de retirada é um aeroporto e a opção **Pedir o número do voo** está ativada. Ele é armazenado na reserva em letras maiúsculas, com espaços simples e no máximo 16 caracteres.

---

## 📡 2. Mecanismo de webhook e callback

A comunicação com provedores de pagamento externos e parceiros de traslado é feita por meio de endpoints REST.

### Callback de repasse e de reserva
- **Rota:** `/mhm-rentiva/v1/payouts/{id}/callback`
- **Verificação:** verificação de assinatura baseada em `HMAC-SHA256`.
- **Fluxo:** depois que um sinal de "Sucesso" é recebido do serviço de pagamento, `TransferService` confirma a reserva e envia notificações às partes envolvidas (cliente/fornecedor).

---

## 🏥 3. Verificação de integridade do sistema (endpoint de integridade)

Oferece observabilidade externa (monitoramento) do sistema.

- **URL:** `/wp-json/mhm-rentiva/v1/health`
- **Casos de uso:** monitoramento de disponibilidade (uptime), testes de fumaça (smoke tests) e verificações de funcionamento após CI/CD.
- **Dados retornados:** status das tabelas do banco de dados, permissões de gravação do diretório `/tmp` e compatibilidade da versão do PHP.

---

## 🛡️ 4. Segurança e limitação de requisições

- **Limite geral:** 30 requisições por minuto para os endpoints de busca de traslado.
- **Limite de callback:** limites personalizados são aplicados por identidade de PSP, não por IP.
- **Idempotência:** requisições repetidas com o mesmo ID de notificação não são processadas, mas `200 OK` é retornado.

## Resumo da seção
- O módulo de traslado usa as camadas AJAX (frontend) e REST (backend/externo) em conjunto.
- Todas as interações financeiras estão sujeitas à verificação baseada em assinatura (`HMAC`).
- O endpoint `Health` permite o monitoramento em tempo real do status operacional do sistema.

## Histórico de alterações
| Data | Versão | Observação |
|---|---|---|
| 01.12.2026 | Pro 6.7.0 | Quantidades de serviços adicionais (`addon_qty`) e o número do voo adicionados à requisição de adição ao carrinho. |
| 23.04.2026 | 4.27.2 | Tradução para o inglês adicionada. |
| 19.03.2026 | 4.21.2 | Integração do TransferPricingEngine, detalhes do endpoint de integridade e fluxo de verificação HMAC adicionados. |
