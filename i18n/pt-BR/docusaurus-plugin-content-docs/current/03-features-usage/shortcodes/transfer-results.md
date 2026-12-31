---
title: "Resultados de traslado"
description: "Guia de uso e referência técnica do módulo Resultados de traslado."
sidebar_position: 16
---
![Versão](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Atualizado](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Recurso Pro
Esta página documenta um recurso do complemento **MHM Rentiva Pro**. Ele não faz parte da edição
Lite gratuita no WordPress.org e requer o Pro instalado junto com o Lite, além de uma licença válida.
Consulte [Edições — Lite vs Pro](/docs/) para ver a divisão completa ou obtenha o Pro em [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Finalidade
Esta página descreve o módulo Resultados de traslado como uma referência padrão, abrangendo tanto os aspectos técnicos quanto os operacionais.
:::

# 🚗 Resultados de traslado

## Conteúdo
- Uso
- Recursos
- Notas para desenvolvedores

O módulo Resultados de traslado lista os veículos que podem fazer o traslado que um visitante pesquisou com o [formulário de busca](./transfer-search.md).

## Uso

:::tip IMAGEM EM BREVE
Uma captura de tela mostrando a aparência deste módulo no frontend (voltada ao visitante) será adicionada aqui.
:::

Para adicionar este módulo a qualquer página ou post, use o shortcode abaixo:

```shortcode
[rentiva_transfer_results]
```

Você também pode inseri-lo visualmente pelo editor de blocos do Gutenberg selecionando **"MHM Rentiva → Resultados de traslado"**.

### Parâmetros

Os seguintes parâmetros estão disponíveis dentro do shortcode:

| Parâmetro | Padrão | Descrição |
| :--- | :--- | :--- |
| `layout` | `list` | `list` mostra um card largo por linha, `grid` mostra vários. Os visitantes podem alternar com os botões **Lista** e **Grade**. |
| `columns` | `2` | Cards por linha na visualização em grade (1 a 4). |
| `order` | `asc` | `asc` lista os mais baratos primeiro, `desc` os mais caros primeiro. A página abre nesta ordem e não é reordenada ao carregar. |
| `show_price` | `1` | Preço em cada card. |
| `show_booking_button` | `1` | O botão **Selecionar**. |
| `show_passenger_count` | `1` | "Até N passageiros" em cada card. |
| `show_luggage_info` | `1` | A capacidade de bagagem em cada card. |
| `show_route_info` | `1` | A distância em cada card. |
| `show_vehicle_details` | `1` | A duração em cada card. |
| `show_favorite_button`, `show_compare_button` | `1` | Os botões de favoritos e de comparação. |
| `show_summary_route`, `show_summary_date`, `show_summary_pax` | `1` | A rota, a data e a hora, e as pessoas e bagagens no resumo da busca. |

## O que a página mostra

- **Sua busca:** A rota, a data e a hora, e o número de pessoas e bagagens, com um link **Alterar busca** de volta ao formulário de busca.
- **Tipo de veículo:** Uma linha de filtros (**Todos** e cada tipo de veículo), com o número de veículos na rota.
- **Ordenação:** **Preço: menor para maior**, **Preço: maior para menor** ou **Capacidade: maior primeiro**.
- **Lista ou grade:** Cada veículo tem seu próprio card com foto, tipo, capacidade, bagagens e duração, e o preço **Total**. Quando várias pessoas viajam, o preço por pessoa também é mostrado. No celular, o card mostra o preço, o botão de favorito e **Selecionar** em uma única linha.
- **Linha do fornecedor:** Um veículo que pertence a um fornecedor exibe uma etiqueta **Revendedor**, o nome do fornecedor (um link para o perfil do fornecedor) e a avaliação do fornecedor, quando houver.
- **Selecionar:** Abre a caixa de diálogo **Complete sua viagem** (número do voo para uma retirada no aeroporto, serviços adicionais e o total) e, em seguida, adiciona o traslado ao carrinho. Consulte [Traslado VIP](../vip-transfer.md).
- **Sem resultados:** "Nenhum traslado encontrado" com um botão **Alterar busca**.

## Recursos

### 📱 Design responsivo
- **Celular:** Layout de coluna única.
- **Tablet (abaixo de 782px):** Visualização otimizada.
- **Desktop:** Visualização completa com o número de colunas ou a largura configurados.

### 🚀 Foco em desempenho
- **Cache inteligente:** As consultas ao banco de dados são otimizadas e armazenadas em cache pelo sistema.
- **Carregamento condicional:** Os arquivos estáticos são carregados apenas nas páginas onde o módulo é usado.

## Notas para desenvolvedores

- **Estrutura HTML:** A página é envolvida por um elemento com a classe `.rvs-transfer-results`; cada card de veículo usa `.rvs-transfer-card`.
- **Personalização:** As variáveis CSS (`--mhm-color-primary` etc.) são herdadas do arquivo global `css-variables.css`.

## Resumo da seção
- A página de resultados mostra um card por veículo, com filtro por tipo, ordenação, visualização em lista ou grade e a linha do fornecedor.

## Histórico de alterações
| Data | Versão | Nota |
|---|---|---|
| 01.12.2026 | Pro 6.7.0 | Página de resultados redesenhada: resumo da rota, filtro por tipo, ordenação, lista e grade, linha do fornecedor; parâmetros listados. |
| 23.04.2026 | 4.27.2 | Tradução para o inglês adicionada. |
| 19.03.2026 | 4.21.0-docs | Página ordenada alfabeticamente e espaço reservado para imagem adicionado. |
