---
id: commission-rates
title: "Configuração da taxa de comissão"
sidebar_label: "Taxas de comissão"
sidebar_position: 11
slug: /vendor/commission-rates
---

![Versão](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Atualizado](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Recurso Pro
Esta página documenta um recurso do complemento **MHM Rentiva Pro**. Ele não faz parte da edição
Lite gratuita no WordPress.org e requer o Pro instalado junto com o Lite, além de uma licença válida.
Consulte [Edições — Lite vs Pro](/docs/) para ver a divisão completa ou adquira o Pro em [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Objetivo
Este documento explica como o MHM Rentiva decide **qual taxa de comissão** se aplica a uma determinada reserva e onde fica cada uma das quatro telas de configuração no wp-admin. Para saber como o lançamento `commission_credit` resultante no livro-razão é criado, liberado e pago, consulte [Repasses e livro-razão](/docs/vendor/payouts-ledger).
:::

# 💰 Configuração da taxa de comissão

A comissão é registrada para cada pedido pago de uma reserva (sinal, valor restante, alteração de preço) quando o pedido está em **Processando**; o pagamento na entrega é registrado quando o pedido está **Concluído**. Consulte [Gerenciamento de fornecedores](/docs/vendor/vendor-management#commission-and-the-remainder).

Toda reserva paga de um veículo de fornecedor gera um crédito de comissão para o fornecedor dono desse veículo, independentemente de quem abriu a reserva. Veículos que pertencem ao próprio site, e não a um fornecedor, não geram nenhum. A **taxa** usada nesse cálculo é definida por meio de uma hierarquia de 4 camadas — a camada mais específica que tiver um valor prevalece, e qualquer camada deixada vazia simplesmente passa para a próxima.

---

## 🏗️ 1. A hierarquia de taxas

| Prioridade | Camada | Onde é definida | Aplica-se a |
|---|---|---|---|
| 1 (mais alta) | **Substituição por veículo** | Nenhuma tela; apenas uma taxa armazenada anteriormente no veículo | Um único veículo |
| 2 | **Substituição por fornecedor** | Gerenciamento de fornecedores → página do fornecedor → cartão Comissão → campo **Taxa do fornecedor** | Todas as reservas de um fornecedor (a menos que se aplique uma substituição por veículo) |
| 3 | **Faixa de desconto por volume** | Gerenciamento de fornecedores → aba Comissão → "Faixas de desconto por volume" | Fornecedores cuja receita liberada nos últimos 30 dias ultrapassa um limite |
| 4 (mais baixa) | **Taxa global** | Gerenciamento de fornecedores → aba Comissão → taxa atual | O padrão de toda a plataforma; sempre definida |

:::tip Como funciona o "vazio"
Deixar o campo de substituição por veículo ou de substituição por fornecedor em branco **não** significa "0% de comissão" — significa "nenhuma substituição aqui, verifique a próxima camada abaixo". Um `0` literal é uma substituição real e intencional (0% de comissão para aquele veículo/fornecedor).

O aviso "As comissões de fornecedores não estão sendo registradas: nenhuma taxa de comissão da plataforma está definida." fica oculto em um site que não tem fornecedores.
:::

---

## 🚗 2. Substituição no nível do veículo

Nenhuma tela define uma taxa por veículo nesta versão. Uma taxa armazenada anteriormente em um veículo continua sendo respeitada e prevalece sobre todas as outras camadas; um veículo sem ela passa para a taxa no nível do fornecedor. Para negociar uma taxa para um fornecedor, use a substituição no nível do fornecedor abaixo.

---

## 🧑‍💼 3. Substituição no nível do fornecedor

**Local:** Gerenciamento de fornecedores → **Fornecedores ativos** → **Detalhes** → cartão **Comissão** → campo **Taxa do fornecedor**.

Defina uma porcentagem para aplicar uma taxa de comissão fixa a todas as reservas desse fornecedor (qualquer veículo sem substituição própria). Deixe vazio para recorrer à faixa de desconto por volume do fornecedor ou à taxa global.

Use isso para contratos de fornecedores negociados individualmente, sem precisar mexer em cada veículo que eles anunciam.

---

## 📉 4. Faixas de desconto por volume

**Local:** Gerenciamento de fornecedores → aba **Comissão** → seção **Faixas de desconto por volume**.

Fornecedores sem substituição manual recebem automaticamente um desconto sobre a taxa global assim que sua **receita líquida liberada** nos últimos 30 dias ultrapassa um limite. Há sempre exatamente **3 faixas** — os limites e os valores de desconto (em pontos percentuais) são editáveis, mas não é possível adicionar nem remover faixas.

| Faixa padrão | Limite de receita em 30 dias | Desconto |
|---|---|---|
| 1 | 30.000 | −6 pontos |
| 2 | 15.000 | −4 pontos |
| 3 | 5.000 | −2 pontos |

Exemplo: com os padrões acima, um fornecedor cuja receita liberada nos últimos 30 dias é de 18.000 recebe o desconto da faixa 2 (−4 pontos) sobre a taxa global.

---

## 🌐 5. Taxa global

**Local:** Gerenciamento de fornecedores → aba **Comissão** → seção superior.

A taxa padrão de toda a plataforma. Esta é a única camada que sempre tem um valor — é o piso ao qual toda reserva recorre quando nenhuma substituição por veículo, substituição por fornecedor ou desconto por faixa se aplica. Alterá-la cria uma nova versão da política de taxas; reservas existentes, já creditadas, mantêm a taxa com que foram calculadas originalmente (consulte [Repasses e livro-razão](/docs/vendor/payouts-ledger) para saber como os registros instantâneos de taxa protegem transações passadas de alterações posteriores).

---

## 📐 6. Exemplo prático

Uma reserva é registrada para um veículo cujo fornecedor não tem substituição no nível do fornecedor, mas o próprio veículo tem uma substituição de `4%` definida:

1. **Substituição por veículo** → `4%` está presente → **esta taxa é usada**, nenhuma camada inferior é verificada.

Se esse mesmo veículo não tivesse substituição, mas o fornecedor tivesse uma substituição de `10%`:

2. **Substituição por veículo** → vazia → passa para a próxima.
3. **Substituição por fornecedor** → `10%` está presente → **esta taxa é usada**.

Se nem o veículo nem o fornecedor tivessem substituição, e a receita liberada do fornecedor em 30 dias fosse de 20.000 (ultrapassando a faixa de 15.000):

4. **Substituição por veículo** → vazia → passa para a próxima.
5. **Substituição por fornecedor** → vazia → passa para a próxima.
6. **Faixa de desconto por volume** → corresponde à faixa 2 → é usada a taxa global menos 4 pontos.

---

## Resumo da seção
- A hierarquia sempre resulta em um valor — um campo vazio significa "verifique a próxima camada", nunca "0%".
- As substituições por **veículo** e por **fornecedor** servem para acordos pontuais e negociados.
- As **faixas** recompensam automaticamente fornecedores de alto volume, sem trabalho manual por fornecedor.
- A **taxa global** é o recurso permanente e a única camada que nunca pode ficar vazia.

## Histórico de alterações
| Data | Versão | Observação |
| :--- | :--- | :--- |
| 02.12.2026 | Pro 6.7.1 | O aviso sobre comissões de fornecedores não registradas fica oculto em um site sem fornecedores. |
| 01.12.2026 | Pro 6.7.0 | A comissão é registrada por pedido pago quando o pedido está em Processando (pagamento na entrega: Concluído). O campo de taxa do fornecedor fica no cartão Comissão do fornecedor; nenhuma tela define uma taxa por veículo. |
| 18.11.2026 | Pro 6.5.0 | O crédito vai para o fornecedor dono do veículo reservado; os veículos do próprio site não registram comissão. |
| 07.07.2026 | Não lançada | Versão inicial — documenta as telas administrativas de substituição por veículo, substituição por fornecedor e faixa de desconto por volume. |
