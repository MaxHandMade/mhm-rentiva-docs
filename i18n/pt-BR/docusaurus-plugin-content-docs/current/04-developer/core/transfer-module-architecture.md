---
id: transfer-module-architecture
title: "Arquitetura de traslados do MHM Rentiva"
sidebar_label: "Arquitetura de traslados"
sidebar_position: 5
---

![Versão](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Atualizado](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Recurso Pro
Esta página documenta um recurso do complemento **MHM Rentiva Pro**. Ele não faz parte da edição gratuita
Lite do WordPress.org e requer o Pro instalado junto com o Lite, além de uma licença válida.
Consulte [Edições — Lite vs Pro](/docs/) para ver a divisão completa ou adquira o Pro em [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Objetivo
Esta página explica as classes principais do módulo de traslados, o mecanismo de preços baseado em rotas e o fluxo de dados.
:::

# 🚕 Arquitetura de traslados do MHM Rentiva

O módulo de traslados é um subsistema construído sobre um mecanismo de busca e preços baseado em "Horário + Local", separado do módulo de aluguel de veículos.

## 🛠️ Componentes principais (mapa de classes)

As operações de traslado são gerenciadas pelas seguintes classes principais:

| Classe | Função |
| :--- | :--- |
| `TransferSearchEngine` | O mecanismo principal que aplica a filtragem de veículos por rota, os preços de fornecedores e os filtros de pontuação de bagagem. |
| `LocationProvider` | Serviço de consulta de locais; oferece suporte à filtragem por cidade por meio do método `get_by_city()`. |
| `TransferShortcodes` | Gerencia os formulários de busca e as listagens de resultados no frontend (`[rentiva_transfer_search]`). |
| `TransferCartIntegration` | Integra o serviço de traslado selecionado ao carrinho do WooCommerce. |
| `TransferBookingHandler` | Salva os detalhes do traslado (ID da rota, KM, duração) na reserva após a finalização da compra. |

---

## 🔄 Fluxo de dados e processo de busca

Quando uma busca de traslado é realizada, o sistema segue estas etapas:

```mermaid
sequenceDiagram
    participant U as User
    participant S as TransferSearchEngine
    participant R as DB: Transfer Routes
    participant V as DB: Vehicle Meta
    
    U->>S: Search (Origin, Dest, Pax, Luggage)
    S->>R: Fetch Route Info (KM, Duration, Price type)
    R-->>S: Route Data
    S->>V: Filter Eligible Vehicles (Pax >= N, Luggage Score)
    V-->>S: Vehicle List
    S->>S: Conflict Check (Overlap Check)
    S-->>U: Priced Results
```

---

## 🔍 Lógica de preços e capacidade

### 1. Preços baseados em rotas
Os preços de traslado são calculados com base nas regras da tabela `wp_rentiva_transfer_routes`:
- **Fixo:** O `base_price` definido é aplicado diretamente.
- **Distância:** É usada a fórmula `base_price * distance_km`. Opcionalmente, é possível adicionar um piso `min_price`.
- **Multiplicador:** Um multiplicador por veículo (`_mhmrentiva_transfer_price_multiplier`) permite aumentos automáticos de preço para veículos VIP.

### 1a. Preços de fornecedores (v4.23.0)
Na integração com o marketplace de fornecedores, os preços funcionam da seguinte forma:
- O administrador define um intervalo de `min_price` e `max_price` para cada rota.
- O fornecedor atribui um preço por rota ao próprio veículo (meta JSON `_mhmrentiva_transfer_route_prices`).
- `TransferSearchEngine` verifica primeiro o preço do fornecedor; se ele não existir, recorre ao `base_price` da rota.
- Se o preço do fornecedor estiver fora do intervalo definido pelo administrador, ele é considerado inválido.

### 2. Cálculo da pontuação de bagagem
O sistema calcula a capacidade de bagagem de um veículo usando o seguinte modelo matemático:
`Luggage Score = (Small Bags * 1) + (Large Bags * 2.5)`
Durante a busca, se a carga de bagagem solicitada exceder o valor `_mhmrentiva_transfer_max_luggage_score` do veículo, o veículo é excluído.

---

## 🛡️ Hooks e ações críticos

- **Busca AJAX:** `mhmrentiva_transfer_search_results` — Retorna os resultados da busca.
- **Adicionar ao carrinho:** `rentiva_transfer_add_to_cart` — Envia os dados do traslado com campos meta para o carrinho.
- **Criação do pedido:** `woocommerce_checkout_create_order_line_item` — Converte os detalhes da rota em um registro permanente do pedido.

## Filtragem por cidade (v4.23.0)

O método `LocationProvider::get_by_city()` consulta os locais da cidade em que o fornecedor está cadastrado. Essa estrutura é usada da seguinte forma:

1. No formulário de envio de veículos do fornecedor (`VehicleSubmit.php`), são exibidos apenas os locais e rotas da própria cidade do fornecedor.
2. No painel de administração, `VehicleTransferMetaBox` exibe as informações de cidade do fornecedor.

---

## Estrutura de metadados do veículo

O módulo de traslados usa as seguintes chaves meta:

| Chave meta | Tipo | Descrição |
|---|---|---|
| `_mhmrentiva_transfer_locations` | array | IDs dos locais atendidos pelo veículo |
| `_mhmrentiva_transfer_routes` | array | IDs das rotas atendidas pelo veículo |
| `_mhmrentiva_transfer_route_prices` | JSON | Preços de fornecedores por rota (`{route_id: price}`) |

---

## Resumo da seção
- O módulo de traslados é um mecanismo de preços independente e baseado em rotas.
- **Preços de fornecedores:** O administrador define o intervalo `min_price`/`max_price`; os fornecedores definem o próprio preço.
- **Filtragem por cidade:** Com `LocationProvider::get_by_city()`, os fornecedores veem apenas as rotas da própria cidade.
- **Pontuação de bagagem** e **Capacidade de passageiros** são os filtros de dados mais críticos.
- Os conflitos de reserva são verificados por meio de `Util::has_overlap()`, compartilhado com o sistema principal.

## Registro de alterações
| Data | Versão | Observação |
|---|---|---|
| 23.04.2026 | 4.27.2 | Tradução para o inglês adicionada. |
| 27.03.2026 | 4.23.0 | Adicionados preços de fornecedores, `LocationProvider::get_by_city()`, filtragem por cidade e chaves meta de veículos. |
| 19.03.2026 | 4.21.2 | Arquitetura de traslados atualizada com detalhes de preços baseados em rotas e gerenciamento de bagagem. |
