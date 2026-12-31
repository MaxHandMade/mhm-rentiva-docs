---
id: locations-rest
title: "Serviços de localização (REST de locais)"
sidebar_label: "REST de locais"
sidebar_position: 60
---

![Versão](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Atualizado](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Objetivo
Esta página descreve os endpoints que listam os locais de aluguel e de traslado definidos no sistema (aeroportos, hotéis, centros urbanos etc.) e os endpoints administrativos que a tela de Locais usa para gerenciar locais e rotas.
:::

:::note Pro
Os dois grupos de endpoints pertencem ao MHM Rentiva Pro. O endpoint de listagem exige uma licença Pro ativa.
:::

# 📍 Endpoint de serviços de localização

Os dados de localização são fornecidos por uma fonte central tanto para o módulo "Rent-a-Car" (Aluguel) quanto para o módulo "Traslado". A classe `LocationProvider` processa os dados retornados por este endpoint para preencher os componentes da interface.

---

## 📍 Detalhes do endpoint
- **URL:** `/wp-json/mhm-rentiva/v1/locations`
- **Método:** `GET`
- **Permissão:** um nonce REST válido (cabeçalho `X-WP-Nonce`, como as próprias páginas do plugin o enviam) ou um administrador conectado (`manage_options`). As requisições têm limite de taxa por endereço IP.

---

## 🔍 1. Parâmetros de consulta

| Parâmetro | Tipo | Valores | Descrição |
|---|---|---|---|
| `service_type` | `string` | `rental`, `transfer`, `both` | Quais locais retornar: os disponíveis para aluguéis, os disponíveis para traslados ou todos os ativos (Padrão: `both`). |

Somente locais ativos são retornados, ordenados pelo número de ordem e depois pelo nome.

---

## 📤 2. Exemplo de estrutura da resposta

A resposta é um array JSON simples:

```json
[
  {
    "id": "101",
    "name": "Istanbul Airport (IST)",
    "type": "airport",
    "city": "Istanbul",
    "allow_rental": "1",
    "allow_transfer": "1"
  },
  {
    "id": "102",
    "name": "Taksim Office",
    "type": "city_center",
    "city": "Istanbul",
    "allow_rental": "1",
    "allow_transfer": "0"
  }
]
```

Os valores vêm diretamente do banco de dados, por isso os números chegam como strings. `type` é a chave do tipo (`airport`, `hotel`, `port`, `station`, `city_center`, `hospital` ou uma chave personalizada).

---

## ⚡ 3. Desempenho e cache

Como os dados da lista de locais mudam com pouca frequência, `LocationProvider` armazena a lista em cache por uma hora, por `service_type`. Salvar ou excluir um local na tela de Locais limpa o cache.

---

## 🛠️ 4. Endpoints administrativos (tela de Locais)

A tela de Locais lê e grava por meio destas rotas. Todas exigem a capacidade `manage_options` e um nonce REST. Elas substituem os antigos manipuladores de formulário, que permanecem por mais uma versão.

| Método e caminho | Objetivo |
|---|---|
| `GET /mhm-rentiva/v1/admin/places/locations` | Todos os locais com o que os utiliza, as contagens dos cartões, a lista de tipos e a lista de cidades. |
| `POST /mhm-rentiva/v1/admin/places/locations` | Adicionar um local (201). |
| `POST /mhm-rentiva/v1/admin/places/locations/{id}` | Atualizar um local. |
| `DELETE /mhm-rentiva/v1/admin/places/locations/{id}` | Excluir um local (204). |
| `GET /mhm-rentiva/v1/admin/places/routes` | Todas as rotas com seus veículos e as contagens dos cartões. |
| `POST /mhm-rentiva/v1/admin/places/routes` | Adicionar uma rota (201). Com `with_reverse` definido, o trajeto de volta também é adicionado e a resposta traz `item` e `reverse`. |
| `POST /mhm-rentiva/v1/admin/places/routes/{id}` | Atualizar uma rota. |
| `DELETE /mhm-rentiva/v1/admin/places/routes/{id}` | Excluir uma rota (204). |

**Corpo do local:** `name`, `city`, `type`, `priority`, `allow_rental`, `allow_transfer`.

**Corpo da rota:** `origin_id`, `destination_id`, `distance_km`, `duration_min`, `pricing_method` (`fixed` ou `calculated`), `base_price`, `min_price`, `max_price`, `is_featured` e `with_reverse` em uma nova rota.

### Erros

- **422:** uma regra foi violada. Os dados do erro trazem o `field` ao qual ela pertence, por exemplo, uma rota com a mesma partida e chegada, uma segunda rota para o mesmo par, um `base_price` vazio ou um `max_price` abaixo do preço. Se o trajeto de volta de uma nova rota fosse recusado, nenhuma das rotas é salva.
- **409 `in_use`:** o local ou a rota ainda está em uso (rotas, veículos, fornecedores, reservas de traslado ou a configuração de local de aluguel padrão, no caso de um local; veículos, no caso de uma rota). A mensagem informa o que o utiliza, e os dados do erro trazem as contagens.
- **404:** o local ou a rota não existe.

---

## 🚀 5. Observações operacionais
- **Integração com traslados:** os cálculos de distância e preço dos traslados são feitos com base nos IDs retornados por este endpoint.
- **Formulários de busca:** os campos `name` e `city` alimentam as listas de locais nos formulários de busca.

## Resumo da seção
- O endpoint de Locais é a base de todos os módulos baseados em localização.
- Ele filtra por tipo de serviço (`rental`, `transfer`, `both`) e fica em cache por uma hora.
- As rotas administrativas de locais permitem que a tela de Locais adicione, altere e exclua locais e rotas, e recuse uma exclusão enquanto algo ainda usar o registro.

## Registro de alterações
| Data | Versão | Observação |
|---|---|---|
| 01.12.2026 | Pro 6.7.0 | Parâmetros, permissão e resposta corrigidos conforme o código; rotas administrativas de locais adicionadas. |
| 23.04.2026 | 4.27.2 | Tradução para o inglês adicionada. |
| 19.03.2026 | 4.21.2 | Suporte a coordenadas, filtros por tipo de serviço e detalhes de cache adicionados. |
