---
title: "Veículos em destaque"
description: "Guia de uso e referência técnica do módulo Veículos em destaque."
sidebar_position: 12
---
![Versão](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Documentação](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Atualizado](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Objetivo
Esta página descreve o módulo Veículos em destaque como referência padrão, abrangendo os aspectos técnicos e operacionais.
:::

# 🚗 Veículos em destaque

## Conteúdo
- Uso
- Recursos
- Notas para desenvolvedores

O módulo Veículos em destaque foi criado para gerenciar e apresentar aos visitantes as listagens de **veículos** na plataforma MHM Rentiva.

## Uso

![Visualização deste shortcode no front-end](/img/docs/screens/sc-featured-vehicles.webp)

Para adicionar este módulo a qualquer página ou post, use o shortcode abaixo:

```shortcode
[rentiva_featured_vehicles limit="6"]
```

Você também pode inseri-lo visualmente pelo editor de blocos do Gutenberg selecionando **"MHM Rentiva → Featured Vehicles"**.

### Parâmetros

Os seguintes parâmetros estão disponíveis no shortcode:

| Parâmetro | Padrão | Descrição |
| :--- | :--- | :--- |
| `ids` | `(empty)` | Lista de IDs separados por vírgula (ex.: `12,15,44`). |
| `category` | `(empty)` | Controla o comportamento do filtro de **recursos** do módulo. |
| `limit` | `6` | Número máximo de itens a exibir. |
| `layout` | `grid` | Controla o comportamento **geral** de layout do módulo. |
| `columns` | `3` | Controla o comportamento **geral** de layout do módulo. |
| `autoplay` | `1` | Alternância de visibilidade. `1` (ativado) ou `0` (desativado). |
| `interval` | `5000` | Controla o comportamento de **layout** do módulo. |
| `orderby` | `date` | Controla o comportamento **geral** de ordenação do módulo. |
| `order` | `DESC` | Controla a direção **geral** de ordenação do módulo. |
| `show_price` | `1` | Controla o comportamento **geral** de exibição do módulo. |
| `show_rating` | `1` | Controla o comportamento **geral** de exibição do módulo. |
| `show_category` | `1` | Controla o comportamento **geral** de exibição do módulo. |
| `show_booking_button` | `1` | Mostra o botão de reserva em cada card. `1` (ativado) ou `0` (desativado). Substitui `show_book_button`, que a versão 6.2.0 não lê mais. |
| `show_features` | `1` | Controla o comportamento **geral** de exibição do módulo. |
| `max_features` | `5` | Controla o comportamento do filtro de **recursos** do módulo. |
| `show_brand` | `0` | Alternância de visibilidade. `1` (ativado) ou `0` (desativado). |
| `show_compare_button` | `1` | Controla o comportamento **geral** de exibição do módulo. |
| `show_favorite_button` | `1` | Controla o comportamento **geral** de exibição do módulo. |
| `image_size` | `medium_large` | Controla o comportamento de **layout** do módulo. |
| `filter_brands` | `(empty)` | Controla o comportamento de consulta de **dados** do módulo. |
| `filter_categories` | `(empty)` | Controla o comportamento do filtro de **recursos** do módulo. |


## Recursos

### 📱 Design responsivo
- **Celular:** layout de coluna única.
- **Tablet (abaixo de 782px):** visualização otimizada.
- **Desktop:** visualização completa com o número de colunas ou a largura configurados.

### 🚀 Foco em desempenho
- **Cache inteligente:** as consultas ao banco de dados são otimizadas e armazenadas em cache pelo sistema.
- **Carregamento condicional:** os arquivos estáticos só são carregados nas páginas em que o módulo é usado.

## Detalhes do card de veículo

- **Serviços obrigatórios no total:** quando a página é aberta com datas (por exemplo, a partir de uma busca), cada card mostra o total do período. Se você marcou alguns serviços adicionais como obrigatórios, uma linha abaixo do total os informa, por exemplo "Serviço obrigatório incluído: Seguro completo 25" (vários serviços são listados separados por vírgulas, com um único valor somado; um serviço cobrado por dia é multiplicado pelo número de dias). Um card sem datas mostra o preço diário e não exibe essa linha.
- **Preço diário com datas:** quando as datas são escolhidas, o preço diário no card vem do mesmo cálculo do total, de modo que as tarifas de temporada e de fim de semana aparecem em ambos.
- **Linha do revendedor (Pro):** abaixo do título de um veículo de aluguel que pertence a um fornecedor, o card mostra a etiqueta **Revendedor**, o nome do fornecedor (um link para o perfil do fornecedor) e a avaliação, quando houver. Os desenvolvedores podem exibir a própria linha nesse local com o filtro `mhmrentiva_vehicle_card_dealer_line` (consulte [Hooks e filtros](../../04-developer/core/hooks-and-filters.md)).
- **Layout do preço e do botão:** a largura do próprio card define o layout. Em um card estreito (por exemplo, veículos em destaque na página inicial ou uma página de veículos com três colunas), o preço fica acima do botão **Fazer reserva**; em um card largo (por exemplo, resultados de busca com datas), eles ficam lado a lado. Os cards da mesma linha sempre têm a mesma aparência.
- **Formato de números:** a quilometragem e a cilindrada seguem o idioma da página: em inglês "18,500 km" e "1.6 L", em turco "18.500 km" e "1,6 L".
- **Colunas:** `columns` é o máximo que o slider mostra de uma vez. Ele mede a própria largura, então uma área de conteúdo estreita mostra menos cards (cada um com pelo menos 240 px de largura).

## Notas para desenvolvedores

- **Estrutura HTML:** todos os contêineres começam com a classe `.mhm-rentiva-featured-vehicles-wrapper`.
- **Personalização:** as variáveis CSS (`--mhm-color-primary` etc.) são herdadas do arquivo global `css-variables.css`.

## Resumo da seção
- A página Veículos em destaque foi alinhada à estrutura padrão da documentação, com títulos de referência consistentes.

## Histórico de alterações
| Data | Versão | Nota |
|---|---|---|
| 27.12.2026 | 6.8.0 | O número de cards acompanha a largura do slider; `columns` é o máximo. |
| 02.12.2026 | 6.5.1 | O preço diário com datas usa o mesmo cálculo do total; linha do revendedor (Pro). |
| 18.11.2026 | 6.4.0 | Detalhes do card de veículo: linha de serviço obrigatório, layout do preço/botão, formato de números. |
| 11.10.2026 | 6.2.0 | `title`, `show_book_button`, `show_availability`, `show_badges` e `price_format` removidos: a versão 6.2.0 não os lê mais. `show_booking_button` documentado (substitui `show_book_button`). |
| 23.04.2026 | 4.27.2 | Tradução para o inglês adicionada. |
| 19.03.2026 | 4.21.0-docs | Página organizada em ordem alfabética e espaço reservado para imagem adicionado. |
