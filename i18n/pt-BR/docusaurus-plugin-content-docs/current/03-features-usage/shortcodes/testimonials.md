---
title: "Depoimentos"
description: "Guia de uso e referência técnica do módulo Depoimentos."
sidebar_position: 15
---
![Versão](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Documentação](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Atualizado](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Finalidade
Esta página descreve o módulo Depoimentos como uma referência padrão, abrangendo os aspectos técnicos e operacionais.
:::

# 🚗 Depoimentos

## Conteúdo
- Uso
- Recursos
- Notas para desenvolvedores

O módulo Depoimentos foi projetado para gerenciar e apresentar avaliações de **suporte** aos visitantes na plataforma MHM Rentiva.

## Uso

:::tip IMAGEM EM BREVE
Uma captura de tela mostrando a aparência deste módulo no frontend (voltada para o visitante) será adicionada aqui.
:::

Para adicionar este módulo a qualquer página ou post, use o shortcode abaixo:

```shortcode
[rentiva_testimonials limit="apply_filters(mhmrentiva_testimonials_limit"]
```

Você também pode inseri-lo visualmente pelo editor de blocos do Gutenberg selecionando **"MHM Rentiva → Depoimentos"**.

### Parâmetros

Os seguintes parâmetros estão disponíveis no shortcode:

| Parâmetro | Padrão | Descrição |
| :--- | :--- | :--- |
| `limit` | `apply_filters(mhmrentiva_testimonials_limit` | Número máximo de itens a exibir. |
| `rating` | `apply_filters(mhmrentiva_testimonials_rating` | Controla o comportamento de filtro de **recurso** do módulo. |
| `vehicle_id` | `apply_filters(mhmrentiva_testimonials_vehicle_id` | Controla o comportamento de filtro de **recurso** do módulo. |
| `orderby` | `apply_filters(mhmrentiva_testimonials_orderby` | Controla o comportamento **geral** de ordenação do módulo. |
| `order` | `apply_filters(mhmrentiva_testimonials_order` | Controla a direção **geral** de ordenação do módulo. |
| `show_rating` | `apply_filters(mhmrentiva_testimonials_show_rating` | Controla o comportamento **geral** de exibição do módulo. |
| `show_date` | `apply_filters(mhmrentiva_testimonials_show_date` | Alternância de visibilidade. `1` (ativado) ou `0` (desativado). |
| `show_vehicle` | `apply_filters(mhmrentiva_testimonials_show_vehicle` | Alternância de visibilidade. `1` (ativado) ou `0` (desativado). |
| `show_customer` | `apply_filters(mhmrentiva_testimonials_show_customer` | Alternância de visibilidade. `1` (ativado) ou `0` (desativado). |
| `layout` | `apply_filters(mhmrentiva_testimonials_layout` | Controla o comportamento **geral** de layout do módulo. |
| `columns` | `apply_filters(mhmrentiva_testimonials_columns` | Controla o comportamento **geral** de layout do módulo. |
| `auto_rotate` | `apply_filters(mhmrentiva_testimonials_auto_rotate` | Alternância de visibilidade. `1` (ativado) ou `0` (desativado). |
| `class` | `apply_filters(mhmrentiva_testimonials_class` | Controla o comportamento **geral** de layout do módulo. |


## Recursos

### 📱 Design responsivo
- **Celular:** Layout de coluna única.
- **Tablet (abaixo de 782px):** Visualização otimizada.
- **Desktop:** Visualização completa com o número de colunas ou a largura configurados.

### 🚀 Foco em desempenho
- **Cache inteligente:** As consultas ao banco de dados são otimizadas e armazenadas em cache pelo sistema.
- **Carregamento condicional:** Os arquivos estáticos só são carregados nas páginas em que o módulo é usado.

## Notas para desenvolvedores

- **Estrutura HTML:** Todos os contêineres começam com a classe `.mhm-rentiva-testimonials-wrapper`.
- **Personalização:** As variáveis CSS (`--mhm-color-primary` etc.) são herdadas do arquivo global `css-variables.css`.

## Resumo da seção
- A página Depoimentos foi alinhada à estrutura padrão da documentação, com títulos de referência consistentes.

## Registro de alterações
| Data | Versão | Observação |
|---|---|---|
| 23.04.2026 | 4.27.2 | Tradução para o inglês adicionada. |
| 19.03.2026 | 4.21.0-docs | Página colocada em ordem alfabética e espaço reservado para imagem adicionado. |
