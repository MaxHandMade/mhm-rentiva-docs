---
title: "Formulário de pesquisa de traslado"
description: "Guia de uso e referência técnica do módulo Formulário de pesquisa de traslado."
sidebar_position: 17
---
![Versão](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Atualizado](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Recurso Pro
Esta página documenta um recurso do complemento **MHM Rentiva Pro**. Ele não faz parte da edição gratuita
Lite no WordPress.org e exige o Pro instalado junto com o Lite, além de uma licença válida.
Consulte [Edições — Lite vs Pro](/docs/) para ver a divisão completa ou adquira o Pro em [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Finalidade
Esta página descreve o módulo Formulário de pesquisa de traslado como uma referência padrão, abrangendo tanto os aspectos técnicos quanto os operacionais.
:::

# 🚗 Formulário de pesquisa de traslado

## Conteúdo
- Uso
- Recursos
- Notas para desenvolvedores

O Formulário de pesquisa de traslado é a barra de pesquisa que os visitantes usam para procurar um **traslado**. Eles escolhem onde o traslado começa e termina, quando e quantas pessoas e malas, e a página de [resultados](./transfer-results.md) mostra os veículos que podem fazê-lo.

## Uso

:::tip IMAGEM EM BREVE
Uma captura de tela mostrando a aparência no frontend (voltada ao visitante) deste módulo será adicionada aqui.
:::

Para adicionar este módulo a qualquer página ou post, use o shortcode abaixo:

```shortcode
[rentiva_transfer_search]
```

Você também pode inseri-lo visualmente pelo editor de blocos do Gutenberg selecionando **"MHM Rentiva → Formulário de pesquisa de traslado"**.

### Parâmetros

Os seguintes parâmetros estão disponíveis no shortcode:

| Parâmetro | Padrão | Descrição |
| :--- | :--- | :--- |
| `button_text` | vazio | Texto do botão de pesquisa. Vazio exibe "Pesquisar traslado". |
| `show_pickup` | `1` | `0` oculta o campo **De**. |
| `show_dropoff` | `1` | `0` oculta o campo **Ponto de chegada**. |

## O que a barra contém

- **De** e **Ponto de chegada:** listas dos locais disponíveis para traslados. Um botão entre elas inverte os dois. Escolher o mesmo local para ambos é recusado, assim como um par sem rota entre eles.
- **Data** e **Hora.**
- **Passageiros e bagagem:** um botão que mostra um breve resumo, por exemplo "2 passageiros · 1 mala". Ele abre contadores para **Adultos** (12 anos ou mais, no mínimo 1), **Crianças** (até 11 anos), **Malas grandes** e **Malas pequenas**, com **Concluído** para fechá-lo.
- **Pesquisar traslado:** abre a página de resultados.

Um link da seção de [rotas populares](./popular-routes.md) abre a barra com **De** e **Ponto de chegada** já escolhidos (os parâmetros de consulta `origin_id` e `destination_id`).

## Recursos

### 📱 Design responsivo
- **Celular:** layout de coluna única.
- **Tablet (abaixo de 782px):** visualização otimizada.
- **Desktop:** visualização completa com o número de colunas ou a largura configurados.

### 🚀 Foco em desempenho
- **Cache inteligente:** as consultas ao banco de dados são otimizadas e armazenadas em cache pelo sistema.
- **Carregamento condicional:** os recursos estáticos só são carregados nas páginas em que o módulo é usado.

## Notas para desenvolvedores

- **Estrutura HTML:** a barra é envolvida por um elemento com a classe `.rvs-transfer-search`.
- **Personalização:** as variáveis CSS (`--mhm-color-primary` etc.) são herdadas do arquivo global `css-variables.css`.

## Resumo da seção
- A barra de pesquisa recebe uma rota, uma data, um horário e um único controle combinado de passageiros e bagagem.

## Registro de alterações
| Data | Versão | Nota |
|---|---|---|
| 01.12.2026 | Pro 6.7.0 | Barra de pesquisa redesenhada: botão de inversão e um único controle de passageiros e bagagem; parâmetros listados. |
| 23.04.2026 | 4.27.2 | Tradução para o inglês adicionada. |
| 19.03.2026 | 4.21.0-docs | Página organizada em ordem alfabética e espaço reservado para imagem adicionado. |
