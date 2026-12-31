---
title: "Pesquisa unificada"
description: "Guia de uso e referência técnica do módulo Busca Unificada."
sidebar_position: 18
---
![Versão](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Atualizado](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Objetivo
Esta página descreve o módulo Busca Unificada como uma referência padrão, abrangendo os aspectos técnicos e operacionais.
:::

# 🚗 Busca Unificada

## Conteúdo
- Uso
- Recursos
- Notas para desenvolvedores

O módulo Busca Unificada foi projetado para gerenciar e apresentar aos visitantes os processos de busca de **veículos** na plataforma MHM Rentiva.

## Uso

![Visualização deste shortcode no front-end](/img/docs/screens/sc-unified-search.webp)

Para adicionar este módulo a qualquer página ou post, use o shortcode abaixo:

```shortcode
[rentiva_unified_search default_tab="default"]
```

Você também pode inseri-lo visualmente no editor de blocos do Gutenberg selecionando **"MHM Rentiva → Unified Search"**.

### Parâmetros

Os seguintes parâmetros estão disponíveis dentro do shortcode:

| Parâmetro | Padrão | Descrição |
| :--- | :--- | :--- |
| `default_tab` | `default` | Controla o comportamento do **fluxo de trabalho** do módulo. |
| `default_tab_alias` | `defaultTab` | Controla o comportamento do filtro de **recursos** do módulo. |
| `show_rental_tab` | `default` | Alternância de visibilidade. `1` (ativado) ou `0` (desativado). |
| `show_transfer_tab` | `default` | Alternância de visibilidade. `1` (ativado) ou `0` (desativado). |
| `show_location_select` | `default` | Alternância de visibilidade. `1` (ativado) ou `0` (desativado). |
| `show_time_select` | `default` | Alternância de visibilidade. `1` (ativado) ou `0` (desativado). |
| `show_date_picker` | `default` | Alternância de visibilidade. `1` (ativado) ou `0` (desativado). |
| `show_dropoff_location` | `default` | Alternância de visibilidade. `1` (ativado) ou `0` (desativado). |
| `show_pax` | `default` | Alternância de visibilidade. `1` (ativado) ou `0` (desativado). |
| `show_luggage` | `default` | Alternância de visibilidade. `1` (ativado) ou `0` (desativado). |
| `service_type` | `both` | Controla o comportamento do filtro de **recursos** do módulo. |
| `redirect_page` | `default` | Controla o comportamento do **fluxo de trabalho** do módulo. |
| `search_layout` | `horizontal` | `horizontal` ou `vertical` (empilha os campos). Substitui `layout`, que a 6.2.0 não lê mais. |
| `style` | `glass` | Controla o comportamento do **layout** do módulo. |
| `location_required` | `0` | Controla se a seleção de local é obrigatória. `1` (obrigatória) ou `0` (opcional). |
| `class` | `(empty)` | Controla o comportamento **geral** do layout do módulo. |

### Comportamento de obrigatoriedade dos campos

O comportamento de obrigatoriedade dos campos no formulário de busca varia conforme a aba:

- **Aba Aluguel:** a obrigatoriedade dos campos é condicional, com base na configuração global `mhmrentiva_fields_required`. O valor padrão é `0` (não obrigatório).
- **Dias de aluguel:** a barra de busca abre com o valor de **Dias de aluguel padrão** das configurações de reserva (nunca abaixo do aluguel mínimo), em vez de 3 dias fixos. O cartão de reserva da página do veículo segue o mesmo valor.
- **Aba Traslado:** os campos de traslado (`origin_id`, `destination_id`, `date`, `luggage_count`, `luggage_large`) são sempre obrigatórios (`required` fixo no código). Como o traslado é um serviço baseado em rota, esses campos não podem ficar vazios.

:::tip Gerenciamento de configurações
O valor de `mhmrentiva_fields_required` pode ser alterado em **MHM Rentiva > Configurações**. Essa configuração afeta apenas a aba de aluguel; na aba de traslado, os campos são sempre obrigatórios.
:::

## Recursos

### 📱 Design responsivo
- **Celular:** layout de coluna única.
- **Tablet (abaixo de 782px):** visualização otimizada.
- **Desktop:** visualização completa com o número de colunas ou a largura configurados.

### 🚀 Foco em desempenho
- **Cache inteligente:** as consultas ao banco de dados são otimizadas e armazenadas em cache pelo sistema.
- **Carregamento condicional:** os arquivos estáticos só são carregados nas páginas em que o módulo é usado.

## Locais de retirada

A lista de locais de retirada é agrupada pela cidade de cada local. Os locais sem cidade ficam em **Outro**. Se isso resultar em um único grupo, a lista permanece sem agrupamento.

## Datas que não podem ser reservadas

Se um visitante escolher uma data de devolução anterior à retirada, ou um horário de retirada que já passou, a página de resultados explica o problema e oferece **Alterar datas**, em vez de informar que não há veículos disponíveis.

## Notas para desenvolvedores

- **Estrutura HTML:** todos os contêineres começam com a classe `.mhm-rentiva-unified-search-wrapper`.
- **Personalização:** as variáveis CSS (`--mhm-color-primary` etc.) são herdadas do arquivo global `css-variables.css`.

## Resumo da seção
- A página Busca Unificada foi alinhada à estrutura padrão da documentação, com títulos de referência consistentes.

## Histórico de alterações
| Data | Versão | Nota |
|---|---|---|
| 15.12.2026 | 6.6.2 | Os locais de retirada são agrupados por cidade. |
| 02.12.2026 | 6.5.1 | A barra de busca abre com o valor de Dias de aluguel padrão. |
| 18.11.2026 | 6.4.0 | Adicionada nota sobre datas que não podem ser reservadas. |
| 11.10.2026 | 6.2.0 | `filter_categories` e `layout` removidos: a 6.2.0 não os lê mais. Use `search_layout="vertical"` em vez de `layout`. |
| 23.04.2026 | 4.27.2 | Tradução para o inglês adicionada. |
| 27.03.2026 | 4.22.1 | Parâmetro `location_required` adicionado. Documentado o comportamento de obrigatoriedade dos campos (fields_required): no aluguel é condicional, no traslado é sempre obrigatório. |
| 19.03.2026 | 4.21.0-docs | Página organizada em ordem alfabética e espaço reservado para imagem adicionado. |
