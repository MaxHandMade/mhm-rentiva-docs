---
id: locations
title: "Gerenciamento de locais"
sidebar_label: "Gerenciamento de locais"
sidebar_position: 7
slug: /features-usage/locations
---

![Versão](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Atualizado](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Recurso Pro
Esta página documenta um recurso do complemento **MHM Rentiva Pro**. Ele não faz parte da edição gratuita
Lite no WordPress.org e exige o Pro instalado junto com o Lite, além de uma licença válida.
Consulte [Edições — Lite vs Pro](/docs/) para ver a divisão completa ou adquira o Pro em [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

A tela Locais é onde você define os lugares (aeroporto, hotel, centro da cidade etc.) a partir dos quais seu serviço de aluguel de veículos e de traslado opera, além das rotas de traslado entre eles. Abra-a em **MHM Rentiva > Locais**.

A tela tem duas abas: **Locais** e **Rotas**. Esta página aborda a aba Locais. A aba Rotas é descrita em [Rotas de traslado](./transfer-routes.md).

:::note Atualização
A entrada de menu separada **Rotas de traslado** não existe mais. Um favorito ou link antigo para ela abre a aba **Rotas** desta tela.
:::

---

## 📍 A aba Locais

Três cartões ficam acima da lista: o número de locais (com quantos estão abertos para aluguel e quantos para traslados), o número de rotas e a data da reserva de traslado mais recente.

A lista pode ser pesquisada por nome e filtrada por tipo, cidade e serviço (Aluguel ou Traslado). Cada linha mostra a cidade do local, o tipo, os serviços para os quais ele está aberto, o número de rotas que começam ou terminam nele e sua ordem. Selecione a contagem de rotas para abrir a aba Rotas filtrada por esse local.

---

## ➕ Adicionar ou editar um local

Use o formulário ao lado da lista (no celular, ele aparece acima da lista). Ele tem estes campos:

- **Nome:** O que o cliente vê, por exemplo "Aeroporto de Dalaman".
- **Cidade:** Escolha a cidade na lista. Os fornecedores só veem os locais e as rotas da própria cidade.
- **Tipo:** Aeroporto, Hotel, Porto / Cruzeiro, Estação de trem / ônibus, Centro da cidade, Hospital / Clínica ou um dos seus próprios tipos (consulte [Configurações de traslado](../02-core-configuration/transfer-settings.md)). Um traslado que começa em um local do tipo **Aeroporto** recebe os recursos de [retirada no aeroporto](./vip-transfer.md#airport-pickup).
- **Ordem:** Números menores aparecem primeiro nas listas.
- **Onde aparece:** Marque **Buscas de aluguel de carro** se o lugar puder ser um ponto de retirada e devolução para aluguéis, e **Buscas de transfer** se puder ser a partida ou a chegada de uma rota de traslado. Um local com traslado desativado não pode ser usado em uma nova rota. Uma rota que já o utiliza permanece, é marcada como "Local fechado para transfers" e deixa de aparecer nas buscas.
- **Informações para os visitantes (opcional)** (desde o Pro 6.10.0): **Endereço**, **Telefone**, **Horário de funcionamento** e **Posição no mapa**. Para a posição, clique com o botão direito no lugar em um mapa, copie os dois números e cole-os. Um tema compatível mostra essas informações aos visitantes.

Um novo local não aparece nas buscas de traslado até que você o vincule a uma rota.

---

![Aba Locais](/img/docs/screens/locations-tab.webp)

*Locais > aba Locais: cartões, filtros, a lista de locais e o formulário*

---

## 🗑️ Excluir um local

Um local que ainda está em uso não pode ser excluído: o botão **Excluir** fica desativado, e o servidor também recusa a solicitação. Um local está em uso quando qualquer um destes aponta para ele:

- uma rota (como partida ou chegada),
- o local de aluguel de um veículo,
- os locais de traslado de um veículo,
- o local de um fornecedor,
- uma reserva de traslado, incluindo as passadas,
- a configuração de local de aluguel padrão.

Se uma exclusão for recusada, a mensagem informa o que está usando o local. Se você não precisar mais do lugar, desative **Buscas de aluguel de carro** e **Buscas de transfer** para ele.

---

## 🚘 Atribuição de veículos

Um veículo é vinculado a um local por meio do seu local de aluguel. Quando um cliente escolhe um local, somente os veículos que o atendem são listados.

---

## 🗺️ Conexão com traslados

Os locais são os pontos de partida e chegada das rotas de Traslado VIP. Uma rota não pode ser criada até que seus lugares existam aqui e estejam abertos para traslados.

### Hierarquia cidade → ponto

Todo local tem uma **cidade**. Isso mantém os fornecedores restritos à própria área:
- **Administrador:** Vê e edita todos os locais e rotas.
- **Fornecedor:** Vê apenas os locais da própria cidade. O formulário de envio de veículos lista apenas locais e rotas dessa cidade.
- **Busca:** A busca por rota mostra ao cliente apenas veículos ativos da cidade correspondente.

---

### Resumo da seção
- **Defina seus pontos** na aba Locais e depois vincule-os com rotas na aba Rotas.
- **Onde aparece** decide se um lugar é usado para aluguéis, traslados ou ambos.
- **Um local em uso não pode ser excluído;** em vez disso, desative-o.

### Registro de alterações
| Data | Versão | Observação |
| :--- | :--- | :--- |
| 02.01.2027 | Pro 6.10.0 | Endereço, telefone, horário de funcionamento e posição no mapa para os visitantes. |
| 01.12.2026 | Pro 6.7.0 | Locais e Rotas são uma única tela com duas abas; um local em uso não pode ser excluído; campos que o formulário não tem foram removidos desta página. |
| 23.04.2026 | 4.27.2 | Documentação sincronizada com a versão atual do plugin. |
| 26.03.2026 | 4.23.0 | Adicionada a documentação do campo Cidade e da hierarquia Cidade→Ponto. |
| 19.03.2026 | 4.21.2 | Criado o guia de uso do Gerenciamento de locais. |
