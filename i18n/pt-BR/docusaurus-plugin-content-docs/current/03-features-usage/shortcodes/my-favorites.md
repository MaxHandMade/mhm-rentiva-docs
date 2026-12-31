---
title: "Favoritos da conta"
description: "Guia de uso e referência técnica do módulo Favoritos da conta."
sidebar_position: 3
---
![Versão](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Atualizado](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Finalidade
Esta página descreve o módulo Favoritos da conta como referência padrão, abrangendo aspectos técnicos e operacionais.
:::

# 🚗 Favoritos da conta

## Conteúdo
- Uso
- Recursos
- Notas para desenvolvedores

O módulo Favoritos da conta foi criado para gerenciar e apresentar os favoritos da **conta** aos visitantes na plataforma MHM Rentiva.

## Uso

![Visualização deste shortcode no front-end](/img/docs/screens/sc-my-favorites.webp)

Para adicionar este módulo a qualquer página ou post, use o shortcode abaixo:

```shortcode
[rentiva_my_favorites limit="12"]
```

Você também pode inseri-lo visualmente pelo editor de blocos do Gutenberg selecionando **"MHM Rentiva → Account Favorites"**.

### Parâmetros

Os seguintes parâmetros estão disponíveis no shortcode:

| Parâmetro | Padrão | Descrição |
| :--- | :--- | :--- |
| `limit` | `12` | Número máximo de itens a exibir. |
| `columns` | `3` | Controla o comportamento **geral** de layout do módulo. |
| `orderby` | `date` | Controla o comportamento **geral** de ordenação do módulo. |
| `order` | `DESC` | Controla a direção **geral** de ordenação do módulo. |
| `show_image` | `1` | Alternância de visibilidade. `1` (ativado) ou `0` (desativado). |
| `show_title` | `1` | Controla o comportamento **geral** de exibição do módulo. |
| `show_price` | `1` | Controla o comportamento **geral** de exibição do módulo. |
| `show_features` | `1` | Controla o comportamento **geral** de exibição do módulo. |
| `show_rating` | `1` | Controla o comportamento **geral** de exibição do módulo. |
| `show_booking_button` | `1` | Controla o comportamento **geral** de exibição do módulo. |
| `show_favorite_button` | `1` | Controla o comportamento **geral** de exibição do módulo. |
| `layout` | `grid` | Controla o comportamento **geral** de layout do módulo. |
| `no_results_text` | `__(You have no favorite vehicles yet.` | Controla o comportamento de **conteúdo** do módulo. |


## Recursos

### 📱 Design responsivo
- **Celular:** layout de coluna única.
- **Tablet (abaixo de 782px):** visualização otimizada.
- **Desktop:** visualização completa com o número de colunas ou a largura configurados.

### 🚀 Foco em desempenho
- **Cache inteligente:** as consultas ao banco de dados são otimizadas e armazenadas em cache pelo sistema.
- **Carregamento condicional:** os arquivos estáticos só são carregados nas páginas em que o módulo é usado.

## Detalhes do card de veículo

Os favoritos usam o mesmo card de veículo da grade de veículos. O preço e o botão **Fazer reserva** acompanham a largura do card (empilhados em um card estreito, lado a lado em um card largo), e a quilometragem e a cilindrada seguem o idioma da página ("18,500 km" em inglês, "18.500 km" em turco).

## Notas para desenvolvedores

- **Estrutura HTML:** todos os contêineres começam com a classe `.mhm-rentiva-my-favorites-wrapper`.
- **Personalização:** as variáveis CSS (`--mhm-color-primary` etc.) são herdadas do arquivo global `css-variables.css`.

## Resumo da seção
- A página Favoritos da conta foi alinhada à estrutura padrão da documentação, com títulos de referência consistentes.

## Histórico de alterações
| Data | Versão | Nota |
|---|---|---|
| 18.11.2026 | 6.4.0 | Layout do card e formato numérico documentados. |
| 11.10.2026 | 6.2.0 | `show_badges`, `show_remove_button` e `show_added_date` removidos: a versão 6.2.0 não os lê mais. |
| 23.04.2026 | 4.27.2 | Tradução para o inglês adicionada. |
| 19.03.2026 | 4.21.0-docs | Página colocada em ordem alfabética e espaço reservado para imagem adicionado. |
