---
title: "Comparação de veículos"
description: "Guia de uso e referência técnica do módulo Comparação de Veículos."
sidebar_position: 19
---
![Versão](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Atualizado](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Objetivo
Esta página descreve o módulo Comparação de Veículos como referência padrão, abordando tanto os aspectos técnicos quanto os operacionais.
:::

# 🚗 Comparação de Veículos

## Conteúdo
- Uso
- Recursos
- Notas para desenvolvedores

O módulo Comparação de Veículos foi projetado para gerenciar e apresentar aos visitantes os processos de comparação de **veículos** na plataforma MHM Rentiva.

## Uso

:::tip IMAGEM EM BREVE
Uma captura de tela mostrando a aparência deste módulo no frontend (voltada aos visitantes) será adicionada aqui.
:::

Para adicionar este módulo a qualquer página ou post, use o shortcode abaixo:

```shortcode
[rentiva_vehicle_comparison vehicle_ids=""]
```

Você também pode inseri-lo visualmente pelo editor de blocos do Gutenberg selecionando **"MHM Rentiva → Vehicle Comparison"**.

### Parâmetros

Os seguintes parâmetros estão disponíveis dentro do shortcode:

| Parâmetro | Padrão | Descrição |
| :--- | :--- | :--- |
| `vehicle_ids` | `(empty)` | Controla o comportamento do filtro de **recursos** do módulo. |
| `max_vehicles` | `4` | Controla o comportamento **geral** de exibição do módulo. |
| `show_add_vehicle` | `1` | Controla o comportamento **geral** de exibição do módulo. |
| `show_remove_buttons` | `1` | Controla o comportamento **geral** de exibição do módulo. |
| `show_prices` | `1` | Controla o comportamento **geral** de exibição do módulo. |
| `show_images` | `1` | Controla o comportamento **geral** de exibição do módulo. |
| `show_booking_buttons` | `1` | Controla o comportamento **geral** de exibição do módulo. |
| `layout` | `table` | Controla o comportamento **geral** de layout do módulo. |
| `title` | `(empty)` | Controla o comportamento **geral** de exibição do módulo. |
| `manual_add` | `0` | Controla o comportamento **geral** de exibição do módulo. |
| `class` | `(empty)` | Controla o comportamento **geral** de layout do módulo. |


## Recursos

### 📱 Design responsivo
- **Celular:** Layout de coluna única.
- **Tablet (abaixo de 782px):** Visualização otimizada.
- **Desktop:** Visualização completa com o número de colunas ou a largura configurados.

### 🚀 Foco em desempenho
- **Cache inteligente:** As consultas ao banco de dados são otimizadas e armazenadas em cache pelo sistema.
- **Carregamento condicional:** Os arquivos estáticos só são enfileirados nas páginas em que o módulo é usado.

## Notas para desenvolvedores

- **Estrutura HTML:** Todos os contêineres começam com a classe `.mhm-rentiva-vehicle-comparison-wrapper`.
- **Personalização:** As variáveis CSS (`--mhm-color-primary` etc.) são herdadas do arquivo global `css-variables.css`.

## Resumo da seção
- A página Comparação de Veículos foi alinhada à estrutura padrão da documentação, com títulos de referência consistentes.

## Registro de alterações
| Data | Versão | Nota |
|---|---|---|
| 11.10.2026 | 6.2.0 | `show_features` removido: a 6.2.0 não o lê mais. |
| 23.04.2026 | 4.27.2 | Tradução para o inglês adicionada. |
| 19.03.2026 | 4.21.0-docs | Página colocada em ordem alfabética e espaço reservado para imagem adicionado. |
