---
title: "Shortcode experimental de POC"
description: "Guia de uso e referência técnica do módulo Shortcode experimental de POC."
sidebar_position: 11
---
![Versão](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Documentação](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Atualizado](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Objetivo
Esta página descreve o módulo Shortcode experimental de POC como uma referência padrão, abrangendo tanto os aspectos técnicos quanto os operacionais.
:::

# 🚗 Shortcode experimental de POC

## Conteúdo
- Uso
- Recursos
- Notas para desenvolvedores

O módulo Shortcode experimental de POC foi projetado para gerenciar e apresentar processos de **suporte** aos visitantes na plataforma MHM Rentiva.

## Uso

:::tip IMAGEM EM BREVE
Uma captura de tela mostrando a aparência deste módulo no frontend (voltada aos visitantes) será adicionada aqui.
:::

Para adicionar este módulo a qualquer página ou post, use o shortcode abaixo:

```shortcode
[rentiva_home_poc]
```

Você também pode inseri-lo visualmente pelo editor de blocos do Gutenberg selecionando **"MHM Rentiva → Experimental POC Shortcode"**.

### Parâmetros

Os seguintes parâmetros estão disponíveis no shortcode:

| Parâmetro | Padrão | Descrição |
| :--- | :--- | :--- |
| - | - | Este shortcode não aceita parâmetros. |


## Recursos

### 📱 Design responsivo
- **Celular:** Layout de coluna única.
- **Tablet (abaixo de 782px):** Visualização otimizada.
- **Desktop:** Visualização completa com o número de colunas ou a largura configurados.

### 🚀 Foco em desempenho
- **Cache inteligente:** As consultas ao banco de dados são otimizadas e armazenadas em cache pelo sistema.
- **Carregamento condicional:** Os recursos estáticos só são carregados nas páginas em que o módulo é usado.

## Notas para desenvolvedores

- **Estrutura HTML:** Todos os contêineres começam com a classe `.mhm-rentiva-home-poc-wrapper`.
- **Personalização:** As variáveis CSS (`--mhm-color-primary` etc.) são herdadas do arquivo global `css-variables.css`.

## Resumo da seção
- A página Shortcode experimental de POC foi alinhada à estrutura padrão da documentação, com títulos de referência consistentes.

## Histórico de alterações
| Data | Versão | Nota |
|---|---|---|
| 23.04.2026 | 4.27.2 | Tradução para o inglês adicionada. |
| 19.03.2026 | 4.21.0-docs | Página organizada em ordem alfabética e espaço reservado para imagem adicionado. |
