---
title: "Livro-razão do fornecedor"
description: "Guia de uso e referência técnica do shortcode de livro-razão financeiro do lado do fornecedor — histórico de transações paginado com filtragem."
sidebar_position: 29
---
![Versão](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Atualizado](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Recurso Pro
Esta página documenta um recurso do complemento **MHM Rentiva Pro**. Ele não faz parte da edição gratuita
Lite no WordPress.org e requer o Pro instalado junto com o Lite, além de uma licença válida.
Consulte [Edições — Lite vs Pro](/docs/) para ver a divisão completa ou adquira o Pro em [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Finalidade
Esta página documenta o shortcode `[rentiva_vendor_ledger]` — o livro-razão financeiro do lado do fornecedor que lista todas as transações (créditos de comissão de reservas, reembolsos, repasses) na conta do fornecedor atual. Não se destina a páginas públicas; o painel do fornecedor tem sua própria aba **Ganhos e repasses**.
:::

# 📊 Livro-razão do fornecedor (transações financeiras)

## Conteúdo
- O que é este shortcode
- Autenticação e verificação de função
- Tipos de transação exibidos
- Uso no front-end (filtros de URL)
- Paginação
- Estados vazios
- Onde isto se encaixa no painel do fornecedor

## O que é este shortcode

`[rentiva_vendor_ledger]` exibe o histórico de transações financeiras do fornecedor — créditos obtidos por reserva, reembolsos estornados e repasses pagos — com base no serviço central `Ledger`. Cada linha mostra o tipo de transação, a reserva relacionada (quando aplicável), o valor (formatado de acordo com as configurações de moeda do WooCommerce) e a data e hora. A coluna **Status** é exibida no idioma do site.

Este é o **registro transparente** por trás do valor de ganhos do fornecedor no painel. Quando um cliente reserva e paga por um dos veículos do fornecedor, um lançamento de crédito é registrado aqui automaticamente; o crédito sempre vai para o fornecedor que é dono do veículo. Quando o administrador processa um repasse, um débito correspondente é registrado aqui. Quando uma reserva é reembolsada, um lançamento de estorno é gravado contra o fornecedor cujo crédito ele estorna, para que o livro-razão nunca fique desequilibrado. O reembolso de um pedido que nunca foi pago não grava nada até que o pedido seja pago (então o crédito e o reembolso são gravados juntos), e os veículos do próprio site não geram linhas.

## Autenticação e verificação de função

O shortcode executa duas verificações:

1. `is_user_logged_in()` — visitantes anônimos recebem uma string vazia.
2. O usuário atual deve ter a função `rentiva_vendor` — usuários que não são fornecedores veem o aviso "Acesso negado. Somente fornecedores podem ver o livro-razão financeiro.".

A verificação do Pro é **herdada da página** — um posicionamento típico é uma página para fornecedores, que requer o recurso Pro `vendor_marketplace`.

## Tipos de transação exibidos

| Tipo | Origem | Direção |
| :--- | :--- | :--- |
| Comissão de reserva | Gravada para cada pedido pago da reserva (sinal, restante, alteração de preço) quando o pedido está em Processando (pagamento na entrega: Concluído), para o dono do veículo alugado. Um crédito cujo pedido deixa de estar pago fica **Em espera** e não é contabilizado em lugar nenhum até que você o libere | Crédito (+) |
| Reembolso | Gravado quando o pedido é reembolsado, contra o crédito que ele estorna | Débito (−) |
| Repasse | O envio de repasse pelo administrador grava via `Ledger::debit()` | Débito (−) |
| Ajuste manual | Lançamentos manuais no livro-razão feitos pelo administrador (raros) | Ambos |

O saldo corrente exibido no painel do fornecedor é `SUM(credits) - SUM(debits)` sobre o livro-razão do fornecedor.

## Uso no front-end

```shortcode
[rentiva_vendor_ledger]
```

Sem atributos de shortcode — em vez disso, o shortcode lê os filtros da query string da URL, o que mantém cada combinação de filtros compartilhável / salvável nos favoritos / vinculável a partir de um controle de paginação do fornecedor:

| Parâmetro de consulta | Finalidade |
| :--- | :--- |
| `paged` | Número da página (no servidor, padrão 1) |
| Outros argumentos de filtro | Tipo, intervalo de datas, ID da reserva — tratados dentro de `Ledger::query()` |

O shortcode valida cada parâmetro de consulta por meio de helpers dedicados `get_query_int()` / `get_query_string()`; o docblock observa "complex shortcode wrappers limiting inputs securely via GET processing."

## Paginação

No servidor. O tamanho padrão da página é de **15 lançamentos** por página; `?paged=N` avança. O controle de paginação na parte inferior da grade exibida mantém os filtros de URL ativos, de modo que, ao navegar para a página 2, o filtro de intervalo de datas ou de tipo que o usuário aplicou na página 1 é mantido.

## Estados vazios

| Estado | Exibição |
| :--- | :--- |
| Fornecedor ainda sem transações | Texto provisório "Ainda não há transações" (ex.: fornecedor recém-cadastrado) |
| O filtro exclui todas as linhas | "Nenhuma transação corresponde a estes filtros" com um link "Limpar filtros" |
| Usuário que não é fornecedor | Aviso "Acesso negado. Somente fornecedores podem ver o livro-razão financeiro." |
| Usuário desconectado | String vazia (silencioso) |

## Onde isto se encaixa no painel do fornecedor

O painel do fornecedor não monta mais sua tela financeira a partir deste shortcode: sua aba **Ganhos e repasses** tem cartões de saldo, um formulário de solicitação de repasse, o histórico de repasses com recibos e as movimentações da conta, descritos em [Gerenciamento de fornecedores](/docs/vendor/vendor-management#vendor-panel). `[rentiva_vendor_ledger]` continua disponível como uma lista simples de transações para uma página personalizada de fornecedor.

O equivalente do lado do cliente para o histórico de transações é `[rentiva_payment_history]` ([referência](./payment-history)), que exibe os pagamentos do cliente em vez dos ganhos do fornecedor.

## Arquitetura relacionada

- **Serviço `Ledger`** (`MHMRentiva\Core\Financial\Ledger`) — a única fonte de verdade para as transações do fornecedor. Todas as gravações no livro-razão passam por esta classe, para que o saldo corrente nunca se desvie.
- **`CommissionBridge`** — escuta os eventos de pagamento, conclusão e reembolso do WooCommerce e grava o crédito e os lançamentos de reembolso na direção inversa, para que a trilha de auditoria permaneça bidirecional.

## Veja também

- [Shortcode de reservas do fornecedor](./vendor-bookings) — caixa de entrada de reservas do lado do fornecedor
- [Shortcode de histórico de pagamentos do cliente](./payment-history) — a contraparte do lado do cliente
- [Cadastro de fornecedores](/docs/vendor/onboarding) — guia operacional
- [Documentação do livro-razão de repasses](/docs/vendor/payouts-ledger) — fluxo de repasses do lado do administrador + modelo contábil


## Registro de alterações
| Data | Versão | Observação |
|---|---|---|
| 02.12.2026 | Pro 6.7.1 | A coluna Status é traduzida. |
| 01.12.2026 | Pro 6.7.0 | Comissão gravada por pedido pago em Processando; créditos retidos; o shortcode não faz mais parte do painel do fornecedor. |
| 18.11.2026 | Pro 6.5.0 | O crédito vai para o dono do veículo alugado; os reembolsos seguem o crédito original; origens corrigidas. |