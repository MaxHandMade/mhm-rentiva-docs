---
title: "Calendário de disponibilidade"
description: "Guia de uso e referência técnica do módulo Calendário de disponibilidade."
sidebar_position: 6
---
![Versão](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Documentação](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Atualizado](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Finalidade
Esta página descreve o módulo Calendário de disponibilidade como referência padrão, abrangendo os aspectos técnicos e operacionais.
:::

# 🚗 Calendário de disponibilidade

## Conteúdo
- Uso
- Recursos
- Notas para desenvolvedores

O módulo Calendário de disponibilidade foi projetado para gerenciar e apresentar aos visitantes a disponibilidade de **reservas** na plataforma MHM Rentiva.

## Uso

![Visualização deste shortcode no front-end](/img/docs/screens/sc-availability-calendar.webp)

Para adicionar este módulo a qualquer página ou post, use o shortcode abaixo:

```shortcode
[rentiva_availability_calendar vehicle_id=""]
```

Você também pode inseri-lo visualmente pelo editor de blocos do Gutenberg, selecionando **"MHM Rentiva → Calendário de disponibilidade"**.

### Parâmetros

Os seguintes parâmetros estão disponíveis no shortcode:

| Parâmetro | Padrão | Descrição |
| :--- | :--- | :--- |
| `vehicle_id` | `(empty)` | Controla o comportamento do filtro de **recursos** do módulo. |
| `show_pricing` | `apply_filters(mhmrentiva_availability_calendar_show_pricing` | Controla o comportamento **geral** de exibição do módulo. |
| `show_booking_button` | `apply_filters(` | Controla o comportamento **geral** de exibição do módulo. |
| `theme` | `apply_filters(mhmrentiva_availability_calendar_theme` | Controla o comportamento **geral** de exibição do módulo. |
| `months_ahead` | `apply_filters(mhmrentiva_availability_calendar_months_ahead` | Controla o comportamento **geral** de exibição do módulo. |
| `months_to_show` | `apply_filters(mhmrentiva_availability_calendar_months_to_show` | Controla o comportamento **geral** de exibição do módulo. |
| `start_month` | `(empty)` | Controla o comportamento **geral** de exibição do módulo. |
| `show_weekends` | `apply_filters(mhmrentiva_availability_calendar_show_weekends` | Controla o comportamento **geral** de exibição do módulo. |
| `show_past_dates` | `apply_filters(mhmrentiva_availability_calendar_show_past_dates` | Controla o comportamento **geral** de exibição do módulo. |
| `class` | `(empty)` | Controla o comportamento **geral** de layout do módulo. |


## Recursos

### 📱 Design responsivo
- **Celular:** layout de coluna única.
- **Tablet (abaixo de 782px):** visualização otimizada.
- **Desktop:** visualização completa com o número de colunas ou a largura configurados.

### 🚀 Foco em desempenho
- **Cache inteligente:** as consultas ao banco de dados são otimizadas e armazenadas em cache pelo sistema.
- **Carregamento condicional:** os arquivos estáticos só são carregados nas páginas em que o módulo é usado.

## Como ler o calendário

| Dia | Significado |
| :--- | :--- |
| Disponível | Livre o dia todo. |
| Parcialmente disponível | Uma reserva termina ou começa nesse dia. Um dia de devolução mostra "11:00 →" (horário de devolução mais o tempo de intervalo, arredondado para cima até a meia hora); um dia de retirada mostra "→ 09:00" (horário de retirada menos o intervalo, arredondado para baixo). A célula fica pintada pela metade; no celular, é exibido o horário abreviado. |
| Reservado | Ocupado por uma reserva. |
| Fechado (riscado) | Você fechou o dia manualmente. Ele não aparece mais como "Reservado". |

A legenda abaixo do calendário lista Disponível, Parcialmente disponível, Reservado, Fechado e Passado.

Se o cliente escolher um dia de devolução como início, o horário de retirada passa para esse horário, o painel informa isso ("Em ... o veículo está livre a partir de ...; o horário foi ajustado para ele.") e o link de reserva leva esse horário. Um dia marcado com "→ 09:00" só pode ser um dia de devolução; se o horário de devolução escolhido for posterior a esse, o calendário avisa ("Em ... o veículo está livre até ... Escolha um dia de devolução anterior.").

### "Veículo não encontrado."
Se o `vehicle_id` do shortcode apontar para um veículo que não existe mais ou que não pode ser alugado, o calendário mostra **Veículo não encontrado.** Verifique o ID no shortcode.

:::info Cache de página após atualizar para a 6.4.0
Após a atualização, limpe o cache de página (da sua hospedagem, do LiteSpeed Cache, do WP Rocket etc.). Uma página armazenada em cache na 6.3.x mantém a marcação antiga do formulário de reserva e do calendário, e os novos scripts não conseguem ser executados nela. O cache curto do próprio MHM Rentiva se atualiza sozinho. Consulte [Desempenho e cache](../../06-faq/performance-cache.md).
:::

## Notas para desenvolvedores

- **Estrutura HTML:** todos os contêineres começam com a classe `.mhm-rentiva-availability-calendar-wrapper`.
- **Personalização:** as variáveis CSS (`--mhm-color-primary` etc.) são herdadas do arquivo global `css-variables.css`.

## Resumo da seção
- A página Calendário de disponibilidade foi alinhada à estrutura padrão da documentação, com títulos de referência consistentes.

## Registro de alterações
| Data | Versão | Observação |
|---|---|---|
| 18.11.2026 | 6.4.0 | Dias Parcialmente disponível e Fechado, indicações de horário, "Veículo não encontrado." e nota sobre cache de página. |
| 11.10.2026 | 6.2.0 | `show_seasonal_prices`, `show_discounts`, `start_date` e `integrate_pricing` removidos: a 6.2.0 não os lê mais. |
| 23.04.2026 | 4.27.2 | Tradução para o inglês adicionada. |
| 19.03.2026 | 4.21.0-docs | Página colocada em ordem alfabética e espaço reservado para imagem adicionado. |
