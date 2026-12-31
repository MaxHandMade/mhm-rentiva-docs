---
title: "Rotas populares"
description: "Guia de uso e referência técnica do módulo de vitrine Rotas populares."
sidebar_position: 18
---
![Versão](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Atualizado](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Recurso Pro
Esta página documenta um recurso do complemento **MHM Rentiva Pro**. Ele não faz parte da edição
Lite gratuita no WordPress.org e exige o Pro instalado junto com o Lite, além de uma licença válida.
Consulte [Edições — Lite vs Pro](/docs/) para ver a divisão completa ou adquira o Pro em [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Objetivo
Esta página descreve o módulo Rotas populares — a vitrine da página inicial para rotas de traslado VIP — abordando o uso operacional, a referência completa de atributos e os pontos de extensão para desenvolvedores.

Introduzido na [v4.34.0](/blog/rentiva-v4.34.0-release); os cards clicáveis + o preenchimento prévio via deep link chegaram na [v4.34.1](/blog/rentiva-v4.34.1-release).
:::

# 🌟 Rotas populares

## Conteúdo
- O que é este módulo
- Fluxo de trabalho no painel — fixando rotas
- Uso no front-end (shortcode / bloco do Gutenberg / widget do Elementor)
- Referência de atributos (16 atributos)
- Comportamento do clique no card — preenchimento prévio via deep link
- Pontos de extensão para desenvolvedores (hooks de filtro)
- Comportamento no Lite vs Pro
- Estado vazio

O módulo Rotas populares destaca suas melhores rotas de traslado VIP na página inicial como cards A → B (origem → destino, duração média, distância, preço inicial). Cada card é um link clicável que leva, via deep link, ao formulário de pesquisa de traslados com a origem e o destino escolhidos já selecionados, de modo que o visitante só precisa adicionar data/horário e enviar.

## O que é este módulo

Uma **superfície de conversão para o módulo de traslado**, não uma interface de pesquisa. O módulo de traslado já inclui o formulário de pesquisa (`[rentiva_transfer_search]`) e a listagem de resultados (`[rentiva_transfer_results]`). O Rotas populares é o estímulo inicial que mostra aos visitantes que o traslado VIP está disponível e oferece a eles um caminho de um clique entre "vejo uma rota que quero" e "o formulário de pesquisa já a traz pré-selecionada".

Três superfícies de renderização compartilham um único renderizador canônico (contrato de Paridade de Renderização):

| Superfície | Identificador |
| :--- | :--- |
| Shortcode | `[rentiva_popular_routes]` |
| Bloco do Gutenberg | `mhm-rentiva/popular-routes` (intitulado "MHM Popular Transfer Routes") |
| Widget do Elementor | `mhmrentiva_popular_routes` (intitulado "MHM Popular Routes") |

O bloco e o widget delegam ao shortcode por meio de `do_shortcode()`. Tudo o que o shortcode renderiza, o bloco e o widget renderizam de forma idêntica — sem caminho de código duplicado.

## Fluxo de trabalho no painel — fixando rotas

O módulo lê as suas rotas de traslado — não existe uma fonte de dados separada de "rotas populares". Você decide quais rotas são populares marcando uma caixa.

### 1. Defina suas rotas

Acesse **MHM Rentiva → Locais** e abra a aba **Rotas**. Crie ou edite rotas da forma habitual: escolha a partida e a chegada, defina a distância e a duração, escolha um método de preço (preço fixo ou por quilômetro) e informe o preço. Consulte [Rotas de traslado](../transfer-routes.md).

### 2. Fixe as rotas que você quer na página inicial

O formulário da rota tem uma caixa de seleção:

> **Vitrine**
>
> Exibida primeiro na seção de rotas populares.

Marque a caixa e salve. A rota passa a exibir o rótulo "Na vitrine" na lista de rotas e fica fixada no topo da seção Rotas populares em todas as superfícies que renderizam o shortcode/bloco/widget. No card, os visitantes veem uma etiqueta "Destaque".

O cache transiente (TTL de 1 hora) é invalidado automaticamente a cada salvamento e exclusão, então as alterações entram no ar na próxima requisição de página.

## Uso no front-end

### Shortcode

Insira o shortcode em qualquer página ou post:

```shortcode
[rentiva_popular_routes]
```

Isso renderiza o padrão — seis cards, três colunas no desktop, ordenação "destaques primeiro", todas as opções de visibilidade ativadas, tema claro.

Um exemplo mais configurado:

```shortcode
[rentiva_popular_routes
    columns="3"
    limit="6"
    order="featured"
    heading="Popüler Transfer Rotaları"
    subheading="En çok tercih edilen güzergahlar"
    filter_origin_city="Istanbul"
    show_view_all="true"]
```

### Bloco do Gutenberg

Adicione o bloco **MHM Popular Transfer Routes** pelo insersor de blocos (categoria: Widgets). Os controles do inspetor estão agrupados em quatro painéis:

| Painel | Controles |
| :--- | :--- |
| Layout | Colunas (2/3/4), máximo de cards, tema (claro/escuro) |
| Cabeçalho | Título, subtítulo, alternância de "Ver tudo", substituição da URL de "Ver tudo" |
| Ordenação e filtros | Ordem de classificação (5 opções), alternância para somente fixadas, filtro por cidade de origem, filtro por tipo de origem |
| Exibição do card | Mostrar duração, mostrar distância, mostrar aviso de trânsito, mostrar preço inicial, símbolo da moeda |

O bloco usa `ServerSideRender`, então a pré-visualização no editor corresponde exatamente ao front-end publicado.

### Widget do Elementor

Adicione o widget **MHM Popular Routes** pelo painel do Elementor (categoria: MHM Rentiva). As mesmas quatro seções de controles estão disponíveis, além dos controles padrão de estilo do contêiner do Elementor (margem, preenchimento, cor, tipografia).

## Referência de atributos

Todos os 16 atributos aceitam a forma canônica em snake_case (usada pelo shortcode) e um alias em camelCase (usado pelo bloco / widget). O CAM (Canonical Attribute Mapper) do plugin normaliza ambos para a mesma forma interna.

| Atributo | Padrão | Tipo | Finalidade |
| :--- | :--- | :--- | :--- |
| `limit` | `6` | int (1-50) | Número máximo de cards renderizados. |
| `columns` | `3` | enum | Colunas da grade no desktop: `2`, `3` ou `4`. No tablet sempre 2, no celular sempre 1. |
| `order` | `featured` | enum | `featured` / `price_asc` / `price_desc` / `alphabetical` / `newest` |
| `heading` | "Rotas populares" | string | Título da seção (traduzível). |
| `subheading` | "Rotas de traslado VIP mais procuradas" | string | Subtítulo da seção (traduzível). |
| `show_view_all` | `true` | bool | Mostra o link "Pesquisar traslados" no cabeçalho da seção. |
| `view_all_url` | vazio | url | Substitui o destino do link. Quando vazio, é usado o filtro `mhmrentiva_popular_routes_view_all_url`; quando este também está vazio, o link fica oculto. |
| `show_duration` | `true` | bool | Renderiza a linha "Aprox. X min" em cada card. |
| `show_distance` | `true` | bool | Renderiza a linha "X km" em cada card. |
| `show_traffic_note` | `true` | bool | Renderiza o aviso "Pode variar conforme o trânsito". |
| `show_price` | `true` | bool | Renderiza a linha do preço inicial em cada card. |
| `currency_symbol` | `₺` | string | Prefixo do preço (um único caractere ou um código curto). |
| `filter_origin_city` | vazio | string | Mostra somente rotas cujo local de origem fica nesta cidade (sem diferenciar maiúsculas e minúsculas). |
| `filter_origin_type` | vazio | enum | Mostra somente rotas cuja origem é deste tipo — um tipo de local armazenado: `airport` / `hotel` / `port` / `station` / `city_center` / `hospital`, ou um tipo personalizado que você adicionou. Desde o Pro 6.3.0 os editores listam esses tipos; as antigas opções fixas `train` e `marina` não correspondiam a nenhum local e foram removidas. |
| `featured_only` | `false` | bool | Renderiza somente rotas com **Vitrine** marcada. |
| `theme` | `light` | enum | `light` / `dark` (o claro é o padrão testado em produção). |

### Detalhes da ordem de classificação

- **`featured`** — rotas fixadas primeiro (na ordem `created_at DESC` dentro do conjunto fixado), depois as rotas não fixadas (também `created_at DESC`). Este é o padrão e a ordenação pretendida para a vitrine.
- **`price_asc`** / **`price_desc`** — ordena por `min_price` (preço calculado) ou `base_price` (preço fixo) em ordem crescente ou decrescente.
- **`alphabetical`** — ordena pelo nome da origem e, em seguida, pelo nome do destino.
- **`newest`** — `created_at DESC` pura, independentemente de a rota estar fixada.

### Ícones do tipo de origem

No topo do card, ao lado da cidade, um ícone mostra o tipo do local de origem:

| Tipo | Ícone padrão |
| :--- | :--- |
| `airport` | ✈️ |
| `station` | 🚆 |
| `hotel` | 🏨 |
| `port` | ⛵ |
| `city_center` | 🏙️ |
| (outro) | ↗ |

Substitua esse mapeamento com o filtro `mhmrentiva_popular_routes_type_icon` (veja Pontos de extensão para desenvolvedores abaixo).

## O que um card mostra

Cada card é um único link. De cima para baixo, ele mostra:

- o ícone do tipo da origem e a cidade (em maiúsculas), além de uma etiqueta **Destaque** nas rotas da vitrine;
- a rota no formato "origem — destino";
- a duração aproximada e a distância (quando essas opções estão ativadas);
- **A partir de** e o preço (quando o preço está ativado);
- **Ver veículos →**.

## Comportamento do clique no card — preenchimento prévio via deep link

Cada card é envolvido por um elemento `<a>`. Ao clicar nele, o visitante chega à página de pesquisa de traslados (definida por filtros, veja abaixo) com os valores escolhidos de `origin_id` e `destination_id` anexados como parâmetros de consulta:

```
.../transfer/?origin_id=73&destination_id=76
```

O shortcode de pesquisa de traslados lê esses parâmetros de consulta e pré-seleciona as opções correspondentes em suas listas. O visitante vê:

> **De:** Aeroporto de Istambul (IST)
> **Ponto de chegada:** Escritório Taksim
> **Data:** _(vazio — o visitante preenche)_
> **Horário:** 10:00

…e só precisa adicionar a data e enviar. O caminho entre "clicar em um card da página inicial" e "ver os resultados" passa a ter duas interações em vez de quatro.

O preenchimento prévio é **retrocompatível**: uma página de pesquisa de traslados carregada sem parâmetros de consulta se comporta exatamente como antes da v4.34.1. A alteração é puramente aditiva.

## Pontos de extensão para desenvolvedores

### Marcação do card

Os cards usam as classes `.rvs-transfer-routes`, `.rvs-transfer-routes__grid` e `.rvs-transfer-route` (com `.rvs-transfer-route__line`, `__meta` e `__go`). As classes antigas `mhm-popular-route-card*` e `mhm-popular-route-duration|distance` foram removidas: CSS personalizado ou temas que as utilizam precisam ser atualizados.

### `mhmrentiva_popular_routes_view_all_url`

Filtro para o destino do **link do cabeçalho da seção** (link "Pesquisar traslados"). Retornado por `resolve_view_all_url()`.

```php
add_filter('mhmrentiva_popular_routes_view_all_url', function ($url) {
    return home_url('/transfer/');
});
```

Quando este filtro retorna vazio, o link do cabeçalho da seção fica oculto — útil para instalações que ainda não têm uma página de pesquisa de traslados.

### `mhmrentiva_popular_routes_search_url`

Filtro para a URL base do **destino do clique no card** (introduzido na v4.34.1). É independente do link do cabeçalho da seção, para que os temas possam direcioná-los a páginas diferentes.

```php
add_filter('mhmrentiva_popular_routes_search_url', function ($url) {
    return home_url('/transfer-search/');
});
```

Quando vazio, recorre ao filtro `mhmrentiva_popular_routes_view_all_url`, que por sua vez recorre a `home_url('/transfer/')`.

### `mhmrentiva_popular_routes_type_icon`

Filtra o ícone do tipo de origem. Recebe o ícone padrão e o slug do tipo.

```php
add_filter('mhmrentiva_popular_routes_type_icon', function ($icon, $type) {
    if ($type === 'airport') {
        return '🛫';
    }
    return $icon;
}, 10, 2);
```

Útil quando a identidade da marca pede emojis diferentes ou glifos de texto curtos.

### `TransferRouteProvider::get_popular_routes()`

A classe de repositório faz parte da API semipública. Ela aceita um array de argumentos sanitizado e retorna objetos de rota com os dados de origem/destino agregados. Temas que queiram renderizar a própria marcação de card podem chamá-la diretamente:

```php
$routes = \MHMRentiva\Admin\Transfer\Engine\TransferRouteProvider::get_popular_routes([
    'limit'              => 6,
    'order'              => 'featured',
    'featured_only'      => false,
    'filter_origin_city' => 'Istanbul',
    'filter_origin_type' => 'airport',
]);

foreach ($routes as $route) {
    // $route->origin_name, $route->destination_name, $route->min_price,
    // $route->is_featured, $route->origin_type, etc.
}
```

O resultado da consulta fica em cache transiente por 1 hora. Chamar `TransferRouteProvider::clear_cache()` invalida todas as variantes em cache — salvar ou excluir uma rota faz isso automaticamente.

## Comportamento no Lite vs Pro

O Traslado VIP, e com ele este shortcode, vem com o MHM Rentiva Pro e é liberado com qualquer licença Pro ativa. Não há cota de rotas: o administrador pode definir quantas rotas forem necessárias, e a seção renderiza tantos cards quanto o atributo `limit` solicitar (padrão 6, máximo 50). Sem uma licença Pro ativa, a tag não renderiza nada.

## Estado vazio

Se nenhuma rota passar pelo filtro de elegibilidade (ambas as extremidades `is_active=1` E `allow_transfer=1`, além de quaisquer filtros informados pelo usuário), a seção não renderiza **absolutamente nada** — nenhum espaço reservado "Em breve...", nenhuma grade vazia, nenhum ruído no console. Novas instalações ficam limpas; instalações com conteúdo mostram apenas o que têm.

Isso é intencional. Uma seção presente, mas em branco, parece quebrada; uma seção ausente é invisível.

## Veja também

- [Notas da versão v4.34.0](/blog/rentiva-v4.34.0-release) — introdução original do recurso
- [Notas da versão v4.34.1](/blog/rentiva-v4.34.1-release) — cards clicáveis + preenchimento prévio via deep link
- [Notas da versão v4.34.2](/blog/rentiva-v4.34.2-release) — correção urgente do estilo dos ícones nos cards de traslado
- [Shortcode de pesquisa de traslados](./transfer-search) — o formulário para o qual o Rotas populares direciona via deep link
- [Shortcode de resultados de traslados](./transfer-results) — a página de resultados renderizada após o envio da pesquisa
- [Módulo de Traslado VIP](../vip-transfer) — guia operacional do recurso de traslado como um todo
