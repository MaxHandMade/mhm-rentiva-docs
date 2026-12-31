---
title: "Resultados da pesquisa"
description: "Guia de uso e referência técnica do módulo Resultados da pesquisa."
sidebar_position: 14
---
![Versão](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Documentação](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Atualizado](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Finalidade
Esta página descreve o módulo Resultados da pesquisa como referência padrão, abrangendo aspectos técnicos e operacionais.
:::

# 🚗 Resultados da pesquisa

## Conteúdo
- Uso
- Recursos
- Notas para desenvolvedores

O módulo Resultados da pesquisa foi criado para gerenciar e apresentar aos visitantes os resultados da pesquisa de **veículos** na plataforma MHM Rentiva.

## Uso

![Visualização deste shortcode no front-end](/img/docs/screens/sc-search-results.webp)

Para adicionar este módulo a qualquer página ou post, use o shortcode abaixo:

```shortcode
[rentiva_search_results layout="grid"]
```

Você também pode inseri-lo visualmente pelo editor de blocos do Gutenberg, selecionando **"MHM Rentiva → Resultados da pesquisa"**.

### Parâmetros

Os seguintes parâmetros estão disponíveis no shortcode:

| Parâmetro | Padrão | Descrição |
| :--- | :--- | :--- |
| `layout` | `grid` | Controla o comportamento **geral** de layout do módulo. |
| `show_filters` | `1` | Controla o comportamento **geral** de exibição do módulo. |
| `results_per_page` | `12` | Controla o comportamento **geral** de exibição do módulo. |
| `show_pagination` | `1` | Controla o comportamento **geral** de exibição do módulo. |
| `show_sorting` | `1` | Controla o comportamento **geral** de exibição do módulo. |
| `show_view_toggle` | `1` | Controla o comportamento **geral** de exibição do módulo. |
| `show_favorite_button` | `1` | Controla o comportamento **geral** de exibição do módulo. |
| `show_compare_button` | `1` | Controla o comportamento **geral** de exibição do módulo. |
| `show_booking_button` | `1` | Controla o comportamento **geral** de exibição do módulo. |
| `show_price` | `1` | Controla o comportamento **geral** de exibição do módulo. |
| `show_title` | `1` | Controla o comportamento **geral** de exibição do módulo. |
| `show_features` | `1` | Controla o comportamento **geral** de exibição do módulo. |
| `show_rating` | `1` | Controla o comportamento **geral** de exibição do módulo. |
| `show_badges` | `1` | Controla o comportamento **geral** de exibição do módulo. |
| `default_sort` | `price_asc` | A ordenação inicial: `relevance`, `price_asc`, `price_desc`, `name_asc`, `name_desc` ou `year_desc`. Substitui `order` e `orderby`, que a 6.2.0 não lê mais. |
| `class` | `(empty)` | Controla o comportamento **geral** de layout do módulo. |


## Recursos

### 📱 Design responsivo
- **Celular:** layout de coluna única.
- **Tablet (abaixo de 782px):** visualização otimizada.
- **Desktop:** visualização completa com o número de colunas ou a largura configurados.

### 🚀 Foco em desempenho
- **Cache inteligente:** as consultas ao banco de dados são otimizadas e armazenadas em cache pelo sistema.
- **Carregamento condicional:** os arquivos estáticos só são carregados nas páginas em que o módulo é usado.

## Filtros da barra lateral

### Filtro de local (seleção múltipla)

A partir da v4.22.1, o filtro de local usa **caixas de seleção** em vez de botões de opção. Isso permite que os usuários selecionem vários locais de uma vez. Os locais selecionados são consultados com uma cláusula SQL `IN()`.

- Seleção única: ao selecionar um local, são listados apenas os veículos daquele local.
- Seleção múltipla: ao selecionar vários locais, são exibidos os veículos disponíveis em qualquer um dos locais selecionados.
- **Agrupado por cidade:** quando os locais ficam em mais de uma cidade, o filtro lista apenas os títulos das cidades com uma contagem, por exemplo "Ankara (2)"; clicar em um título abre os locais daquela cidade. A cidade de um local selecionado já aparece aberta quando a página carrega, e os locais sem cidade ficam por último, em **Outro**. Em um site com uma só cidade, a lista continua simples.
- **Nomes longos:** um nome de local longo quebra a linha sem espremer a caixa de seleção, os locais numerados de uma cidade aparecem em ordem natural (Filial 2 antes de Filial 10) e um nome de cidade longo quebra a linha mantendo visíveis a contagem e a seta.

![Filtro de local agrupado por cidade](/img/docs/screens/sc-search-results-city-filter.webp)

*Resultados da pesquisa: o filtro de local de retirada agrupado por cidade, com uma cidade aberta*

## Cards de veículos e problemas com datas

- **Serviços obrigatórios no total:** quando a página é aberta com datas (por exemplo, a partir de uma pesquisa), cada card mostra o total do período. Se você marcou alguns serviços adicionais como obrigatórios, uma linha abaixo do total os informa, por exemplo "Serviço obrigatório incluído: Seguro completo 25" (vários serviços são listados separados por vírgulas com um único valor somado; um serviço cobrado por dia é multiplicado pelo número de dias). Um card sem datas mostra o preço diário e não exibe essa linha.
- **Preço diário com datas:** quando as datas são escolhidas, o preço diário em um card vem do mesmo cálculo do total, de modo que as tarifas de temporada e de fim de semana aparecem em ambos.
- **Linha do revendedor (Pro):** abaixo do título de um veículo de aluguel que pertence a um fornecedor, o card mostra a etiqueta **Revendedor**, o nome do fornecedor (um link para o perfil do fornecedor) e a avaliação, quando houver. Desenvolvedores podem exibir sua própria linha ali com o filtro `mhmrentiva_vehicle_card_dealer_line` (veja [Hooks e filtros](../../04-developer/core/hooks-and-filters.md)).
- **Pré-visualização no editor de blocos:** a pré-visualização dos resultados da pesquisa no editor de blocos não mostra mais a barra de comparação.
- **Layout do preço e do botão:** a própria largura do card define o layout. Em um card estreito (por exemplo, veículos em destaque na página inicial ou uma página de veículos com três colunas), o preço fica acima do botão **Fazer reserva**; em um card largo (por exemplo, resultados de pesquisa com datas), eles ficam lado a lado. Os cards de uma mesma linha sempre têm a mesma aparência.
- **Formato numérico:** a quilometragem e a cilindrada seguem o idioma da página: em inglês "18,500 km" e "1.6 L", em turco "18.500 km" e "1,6 L".

- **Problemas com datas:** se as datas não puderem ser reservadas (devolução antes da retirada ou um horário de retirada que já passou), a página informa isso em um aviso acima da lista ("A data de devolução deve ser posterior à data de retirada." ou "O horário de retirada já passou. Escolha uma data ou um horário posterior.") com um link **Alterar datas**. Ela não diz "nenhum veículo disponível"; no caso de uma data passada, os veículos são listados sem datas.
- **Vários idiomas:** em um site com Polylang ou WPML, a barra lateral de filtros mostra os nomes de combustível, câmbio e categoria no idioma de cada visitante. Veja [Problemas comuns](../../06-faq/common-issues.md).
- **Datas que suas configurações não permitem (desde a 6.8.0):** o mesmo aviso aparece em uma pesquisa para o mesmo dia quando a reserva no mesmo dia está desativada, e em uma retirada além do limite de **Dias de antecedência para reserva**. Os veículos mostram o preço diário, sem total, e seus links não levam datas.

## Notas para desenvolvedores

- **Estrutura HTML:** todos os contêineres começam com a classe `.mhm-rentiva-search-results-wrapper`.
- **Personalização:** as variáveis CSS (`--mhm-color-primary` etc.) são herdadas do arquivo global `css-variables.css`.
- **Consulta de disponibilidade:** `QueryHelper::get_availability_subquery()` está protegido contra parâmetros de data vazios. `strtotime('')` retorna o timestamp de hoje no PHP em vez de `false`; isso foi corrigido na v4.22.1. Quando uma data vazia é passada, o filtro de disponibilidade é desativado.
- **Consulta de local:** `QueryHelper::get_location_subquery()` aceita IDs de local únicos (`int`) e múltiplos (`array`).

## Resumo da seção
- A página Resultados da pesquisa foi alinhada à estrutura padrão da documentação, com títulos de referência consistentes.

## Histórico de alterações
| Data | Versão | Nota |
|---|---|---|
| 27.12.2026 | 6.8.0 | Pesquisas em datas que não podem ser reservadas informam o motivo e mostram os preços diários. |
| 23.12.2026 | 6.7.0 | Veículos empatados na ordenação escolhida mantêm uma única ordem (mais recentes primeiro) em todas as páginas de resultados. |
| 03.12.2026 | 6.5.2 | Filtro de local agrupado por cidade; nomes longos quebram a linha. |
| 02.12.2026 | 6.5.1 | O preço diário com datas usa o mesmo cálculo do total; linha do revendedor (Pro). |
| 18.11.2026 | 6.4.0 | Linha de serviço obrigatório, layout do card, aviso de problema com datas e nomes de filtros multilíngues. |
| 11.10.2026 | 6.2.0 | Valores de `default_sort` documentados; substitui `order` / `orderby`, que a 6.2.0 não lê mais. |
| 23.04.2026 | 4.27.2 | Tradução para o inglês adicionada. |
| 27.03.2026 | 4.22.1 | Filtro de local alterado de botão de opção para caixa de seleção (seleção múltipla). Consulta de disponibilidade protegida contra datas vazias. Informações sobre o QueryHelper adicionadas às Notas para desenvolvedores. |
| 19.03.2026 | 4.21.0-docs | Página organizada em ordem alfabética e espaço reservado para imagem adicionado. |
