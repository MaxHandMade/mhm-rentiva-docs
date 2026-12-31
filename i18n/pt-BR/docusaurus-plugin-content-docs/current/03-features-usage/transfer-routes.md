---
id: transfer-routes
title: "Rotas de traslado e gerenciamento de rotas"
sidebar_label: "Rotas de traslado"
sidebar_position: 8
slug: /features-usage/transfer-routes
---

![Versão](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Atualizado](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Recurso Pro
Esta página documenta um recurso do complemento **MHM Rentiva Pro**. Ele não faz parte da edição
Lite gratuita no WordPress.org e exige o Pro instalado junto com o Lite, além de uma licença válida.
Consulte [Edições — Lite vs Pro](/docs/) para ver a divisão completa ou adquira o Pro em [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

Rotas são as conexões entre dois lugares, com o preço para percorrê-las. Você as gerencia na aba **Rotas** da tela de locais: **MHM Rentiva > Locais** e depois **Rotas**.

Não existe mais um item de menu separado para Rotas de traslado. Um favorito antigo para ele abre a aba Rotas. Os lugares que uma rota conecta são definidos na outra aba; consulte [Gerenciamento de locais](./locations.md).

---

## A aba Rotas

Três cartões ficam acima da lista: o número de rotas (e quantas estão na vitrine), quantas rotas têm veículos (e quantos veículos) e quantas rotas são precificadas por quilômetro (e quantas têm preço fixo).

Você pode pesquisar na lista e filtrá-la por local ou vitrine. Um filtro de local escolhido na aba Locais aparece como "Local: …" com um link para removê-lo. Cada linha mostra a rota, sua distância e tempo, o preço, o teto do fornecedor e o número de veículos. Selecione a contagem de veículos para listar os veículos que oferecem a rota.

Uma rota cujo local de partida ou de chegada foi posteriormente fechado para traslados permanece na lista, marcada como "Local fechado para transfers", e não aparece nas pesquisas.

---

## Adicionar ou editar uma rota

Use o formulário ao lado da lista. Uma rota tem estes campos:

- **Partida** e **Chegada:** Somente os locais abertos para traslados são listados.
- **Distância (km)** e **Duração (min):** Ambos devem ser maiores que zero.
- **Precificação:** **Preço fixo** ou **Por quilômetro**.
- **Preço:** O preço fixo ou o preço por km.
- **Mínimo do fornecedor** (preço fixo) ou **Preço mínimo** (por quilômetro): O menor preço que um fornecedor pode cobrar. Deixe vazio para não haver mínimo. Em uma rota por quilômetro, ele também é o mínimo que o cliente paga.
- **Teto do fornecedor:** O maior preço que um fornecedor pode cobrar nesta rota. Deixe vazio para não haver teto. Ele não pode ser menor que o preço ou o mínimo.
- **Vitrine:** Mostra a rota em primeiro lugar na seção de [rotas populares](./shortcodes/popular-routes.md).
- **Adicionar também a volta** (somente rotas novas): Cria também a rota da chegada para a partida com a mesma distância, duração e preços. Fica indisponível quando já existe uma rota de volta. Se a volta não puder ser adicionada, nenhuma das rotas é salva.

Em uma rota por quilômetro, o formulário mostra uma prévia, como "12 km × 1.50 = 18.00. O cliente vê 18.00.", e avisa quando o preço mínimo se aplica no lugar.

Uma rota precisa ter um preço. Um preço vazio é recusado, de modo que uma rota não pode mais acabar gratuita por acidente. Um preço 0 digitado por você é mantido.

### Regras aplicadas pelo formulário

- A partida e a chegada devem ser lugares diferentes.
- Uma segunda rota entre os mesmos dois lugares na mesma direção é recusada. A volta é uma rota separada.
- O teto do fornecedor não pode ser menor que o preço ou o preço mínimo.

---

![Aba Rotas](/img/docs/screens/routes-tab.webp)

*Aba Rotas: o formulário de rota precificado por quilômetro, com sua prévia e "Adicionar também a volta"*

![Aba Rotas com uma lista de veículos aberta](/img/docs/screens/routes-vehicle-list.webp)

*Aba Rotas: a lista de veículos de uma rota aberta a partir da coluna Veículo*

---

## Excluir uma rota

Uma rota que ainda é oferecida ou precificada por veículos não pode ser excluída. **Excluir** fica desativado e o servidor recusa a solicitação. Primeiro, remova a rota das rotas de traslado do veículo; a contagem de veículos na linha lista os veículos.

---

## Preços do fornecedor

Em uma configuração com vários fornecedores, cada fornecedor define seu próprio preço para as rotas que atende, dentro da faixa que você definiu:

- Você define o preço, o **Mínimo do fornecedor** e o **Teto do fornecedor** ao criar a rota.
- O fornecedor informa um preço dentro dessa faixa no formulário de envio de veículo.
- A pesquisa de traslados usa o preço do fornecedor. Se o fornecedor não tiver definido nenhum, ela usa o preço da rota.

---

## Pesquisa de traslados

Quando um cliente pesquisa, as rotas correspondentes à partida e à chegada escolhidas são encontradas, e os veículos atribuídos a essas rotas são filtrados pela capacidade de passageiros e bagagem. Os preços de diferentes fornecedores para a mesma rota podem ser comparados. A pesquisa em si é descrita em [Traslado VIP](./vip-transfer.md).

---

### Resumo da seção
- Defina **rotas** entre lugares abertos para traslados.
- Escolha um **preço fixo** ou um **preço por quilômetro** e uma faixa para fornecedores.
- Use **Adicionar também a volta** para criar as duas direções de uma vez.
- Uma rota oferecida por um veículo não pode ser excluída.

### Registro de alterações
| Data | Versão | Nota |
| :--- | :--- | :--- |
| 01.12.2026 | Pro 6.7.0 | Rotas movidas para a aba Rotas da tela de locais; volta, prévia por quilômetro e lista de veículos adicionadas; uma rota em uso não pode ser excluída; rotas com o mesmo lugar e duplicadas são recusadas; um preço vazio é recusado. |
| 23.04.2026 | 4.27.2 | Documentação sincronizada com a versão atual do plugin. |
| 26.03.2026 | 4.23.0 | Modelo de preços do fornecedor, max_price, mecanismo de pesquisa baseado em rotas e hierarquia Cidade-a-Ponto adicionados. |
| 19.03.2026 | 4.21.2 | Guia de uso de Rotas de traslado (Gerenciamento de rotas) criado. |
