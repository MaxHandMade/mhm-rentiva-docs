---
title: "Formulário de avaliação de veículo"
description: "Guia de uso e referência técnica do módulo Formulário de Avaliação de Veículo."
sidebar_position: 21
---
![Versão](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Atualizado](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Objetivo
Esta página descreve o módulo Formulário de Avaliação de Veículo como uma referência padrão, abordando tanto os aspectos técnicos quanto os operacionais.
:::

# 🚗 Formulário de Avaliação de Veículo

## Conteúdo
- Uso
- Recursos
- Notas para desenvolvedores

O módulo Formulário de Avaliação de Veículo foi projetado para gerenciar e apresentar formulários de avaliação de **suporte** aos visitantes na plataforma MHM Rentiva.

## Uso

:::tip IMAGEM EM BREVE
Uma captura de tela mostrando a aparência do frontend (voltada aos visitantes) deste módulo será adicionada aqui.
:::

Para adicionar este módulo a qualquer página ou post, use o shortcode abaixo:

```shortcode
[rentiva_vehicle_rating_form vehicle_id=""]
```

Você também pode inseri-lo visualmente pelo editor de blocos do Gutenberg selecionando **"MHM Rentiva → Vehicle Rating Form"**.

### Parâmetros

Os seguintes parâmetros estão disponíveis no shortcode:

| Parâmetro | Padrão | Descrição |
| :--- | :--- | :--- |
| `vehicle_id` | `(empty)` | Controla o comportamento do filtro de **recursos** do módulo. |
| `show_rating_display` | `1` | Alternância de visibilidade. `1` (ativado) ou `0` (desativado). |
| `show_form` | `1` | Alternância de visibilidade. `1` (ativado) ou `0` (desativado). |
| `show_ratings_list` | `1` | Alternância de visibilidade. `1` (ativado) ou `0` (desativado). |
| `class` | `(empty)` | Controla o comportamento do layout **geral** do módulo. |


## Recursos

### 📱 Design responsivo
- **Celular:** Layout de coluna única.
- **Tablet (abaixo de 782px):** Visualização otimizada.
- **Desktop:** Visualização completa com o número de colunas ou a largura configurados.

### 🚀 Foco em desempenho
- **Cache inteligente:** As consultas ao banco de dados são otimizadas e armazenadas em cache pelo sistema.
- **Carregamento condicional:** Os arquivos estáticos só são carregados nas páginas em que o módulo é usado.

## Notas para desenvolvedores

- **Estrutura HTML:** Todos os contêineres começam com a classe `.mhm-rentiva-vehicle-rating-form-wrapper`.
- **Personalização:** As variáveis CSS (`--mhm-color-primary` etc.) são herdadas do arquivo global `css-variables.css`.

## Resumo da seção
- A página Formulário de Avaliação de Veículo foi alinhada à estrutura padrão da documentação, com títulos de referência consistentes.

## Registro de alterações
| Data | Versão | Nota |
|---|---|---|
| 23.04.2026 | 4.27.2 | Tradução para o inglês adicionada. |
| 19.03.2026 | 4.21.0-docs | Página organizada em ordem alfabética e espaço reservado para imagem adicionado. |
