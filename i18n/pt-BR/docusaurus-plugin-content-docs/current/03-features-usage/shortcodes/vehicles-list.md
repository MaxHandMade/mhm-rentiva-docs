---
title: "Lista de veículos"
description: "Guia de uso e referência técnica do módulo Lista de veículos."
sidebar_position: 23
---
![Versão](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Documentação](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Atualizado](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Objetivo
Esta página descreve o módulo Lista de veículos como uma referência padrão, abrangendo aspectos técnicos e operacionais.
:::

# 🚗 Lista de veículos

## Conteúdo
- Uso
- Recursos
- Notas para desenvolvedores

O módulo Lista de veículos foi criado para gerenciar e apresentar as listagens de **veículos** aos visitantes na plataforma MHM Rentiva.

## Uso

![Visualização no front-end deste shortcode](/img/docs/screens/sc-vehicles-list.webp)

Para adicionar este módulo a qualquer página ou post, use o shortcode abaixo:

```shortcode
[rentiva_vehicles_list limit="12"]
```

Você também pode inseri-lo visualmente pelo editor de blocos do Gutenberg, selecionando **"MHM Rentiva → Lista de veículos"**.

### Parâmetros

Os seguintes parâmetros estão disponíveis no shortcode:

| Parâmetro | Padrão | Descrição |
| :--- | :--- | :--- |
| `limit` | `12` | Número máximo de itens a exibir. |
| `columns` | `1` | Controla o comportamento de layout **geral** do módulo. |
| `orderby` | `title` | Ordem de classificação: `title`, `date`, `price`, `featured` ou uma ordem por avaliação. `price` exclui veículos sem preço; `featured` não oculta nenhum (use `order="DESC"` para colocar os veículos em destaque primeiro). Veículos empatados são listados do mais recente para o mais antigo. |
| `order` | `ASC` | Controla a direção de classificação **geral** do módulo. |
| `category` | `(empty)` | Controla o comportamento do filtro de **recursos** do módulo. |
| `featured` | `0` | Alternância de visibilidade. `1` (ativado) ou `0` (desativado). |
| `show_image` | `1` | Alternância de visibilidade. `1` (ativado) ou `0` (desativado). |
| `show_title` | `1` | Controla o comportamento de exibição **geral** do módulo. |
| `show_price` | `1` | Controla o comportamento de exibição **geral** do módulo. |
| `show_features` | `1` | Controla o comportamento de exibição **geral** do módulo. |
| `show_rating` | `1` | Controla o comportamento de exibição **geral** do módulo. |
| `show_booking_button` | `1` | Controla o comportamento de exibição **geral** do módulo. |
| `show_favorite_button` | `1` | Controla o comportamento de exibição **geral** do módulo. |
| `show_category` | `1` | Controla o comportamento de exibição **geral** do módulo. |
| `show_brand` | `0` | Alternância de visibilidade. `1` (ativado) ou `0` (desativado). |
| `show_description` | `1` | Alternância de visibilidade. `1` (ativado) ou `0` (desativado). |
| `show_compare_button` | `1` | Controla o comportamento de exibição **geral** do módulo. |
| `enable_lazy_load` | `1` | Alternância de visibilidade. `1` (ativado) ou `0` (desativado). |
| `enable_ajax_filtering` | `0` | Alternância de visibilidade. `1` (ativado) ou `0` (desativado). |
| `enable_infinite_scroll` | `0` | Alternância de visibilidade. `1` (ativado) ou `0` (desativado). |
| `image_size` | `medium` | Controla o comportamento de **layout** do módulo. |
| `ids` | `(empty)` | Lista de IDs separados por vírgula (ex.: `12,15,44`). |
| `max_features` | `5` | Controla o comportamento do filtro de **recursos** do módulo. |
| `class` | `(empty)` | Controla o comportamento de layout **geral** do módulo. |
| `custom_css_class` | `(empty)` | Controla o comportamento de **layout** do módulo. |
| `min_rating` | `(empty)` | Controla o comportamento de **consulta** do módulo. |
| `min_reviews` | `(empty)` | Controla o comportamento de **consulta** do módulo. |


## Recursos

### 📱 Design responsivo
- **Celular:** layout de coluna única.
- **Tablet (abaixo de 782px):** visualização otimizada.
- **Desktop:** visualização completa com o número de colunas ou a largura configurados.

### 🚀 Foco em desempenho
- **Cache inteligente:** as consultas ao banco de dados são otimizadas e armazenadas em cache pelo sistema.
- **Carregamento condicional:** os arquivos estáticos só são carregados nas páginas em que o módulo é usado.

## Detalhes do card de veículo

- **Serviços obrigatórios no total:** quando a página é aberta com datas (por exemplo, a partir de uma busca), cada card mostra o total do período. Se você marcou alguns serviços adicionais como obrigatórios, uma linha abaixo do total os nomeia, por exemplo "Serviço obrigatório incluído: Seguro completo 25" (vários serviços são listados separados por vírgulas com um valor combinado; um serviço cobrado por dia é multiplicado pelo número de dias). Um card sem datas mostra o preço diário e não exibe essa linha.
- **Preço diário com datas:** quando as datas são escolhidas, o preço diário em um card vem do mesmo cálculo do total, de modo que as tarifas de temporada e de fim de semana aparecem em ambos.
- **Linha do revendedor (Pro):** abaixo do título de um veículo de aluguel que pertence a um fornecedor, o card mostra uma etiqueta **Revendedor**, o nome do fornecedor (um link para o perfil do fornecedor) e a avaliação, quando houver. Os desenvolvedores podem exibir sua própria linha nesse local com o filtro `mhmrentiva_vehicle_card_dealer_line` (consulte [Hooks e filtros](../../04-developer/core/hooks-and-filters.md)).
- **Layout do preço e do botão:** a própria largura do card define o layout. Em um card estreito (por exemplo, veículos em destaque na página inicial ou uma página de veículos com três colunas), o preço fica acima do botão **Fazer reserva**; em um card largo (por exemplo, resultados de busca com datas), eles ficam lado a lado. Os cards da mesma linha sempre têm a mesma aparência.
- **Formato de números:** a quilometragem e a cilindrada seguem o idioma da página: em inglês "18,500 km" e "1.6 L", em turco "18.500 km" e "1,6 L".

## Notas para desenvolvedores

- **Estrutura HTML:** todos os contêineres começam com a classe `.mhm-rentiva-vehicles-list-wrapper`.
- **Personalização:** as variáveis CSS (`--mhm-color-primary` etc.) são herdadas do arquivo global `css-variables.css`.

## Resumo da seção
- A página Lista de veículos foi alinhada à estrutura padrão da documentação, com títulos de referência consistentes.

## Registro de alterações
| Data | Versão | Observação |
|---|---|---|
| 23.12.2026 | 6.7.0 | `orderby="price"` e `"featured"` classificam conforme documentado; veículos empatados mantêm uma única ordem. |
| 02.12.2026 | 6.5.1 | O preço diário com datas usa o mesmo cálculo do total; linha do revendedor (Pro). |
| 18.11.2026 | 6.4.0 | Detalhes do card de veículo: linha de serviço obrigatório, layout do preço/botão, formato de números. |
| 11.10.2026 | 6.2.0 | `show_badges`, `show_availability` e `price_format` removidos: a versão 6.2.0 não os lê mais. |
| 23.04.2026 | 4.27.2 | Tradução para o inglês adicionada. |
| 19.03.2026 | 4.21.0-docs | Página organizada em ordem alfabética e espaço reservado para imagem adicionado. |
