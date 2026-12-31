---
title: "Formulário de reserva"
description: "Guia de uso e referência técnica do módulo Formulário de reserva."
sidebar_position: 8
---
![Versão](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Documentação](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Atualizado](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Objetivo
Esta página descreve o módulo Formulário de reserva como referência padrão, abrangendo os aspectos técnicos e operacionais.
:::

# 🚗 Formulário de reserva

## Conteúdo
- Uso
- Recursos
- Notas para desenvolvedores

O módulo Formulário de reserva foi criado para gerenciar e apresentar os processos de **reserva** aos visitantes na plataforma MHM Rentiva.

## Uso

![Visualização deste shortcode no front-end](/img/docs/screens/sc-booking-form.webp)

Para adicionar este módulo a qualquer página ou post, use o shortcode abaixo:

```shortcode
[rentiva_booking_form vehicle_id=""]
```

Você também pode inseri-lo visualmente pelo editor de blocos do Gutenberg, selecionando **"MHM Rentiva → Formulário de reserva"**.

### Parâmetros

Os seguintes parâmetros estão disponíveis no shortcode:

| Parâmetro | Padrão | Descrição |
| :--- | :--- | :--- |
| `vehicle_id` | `(empty)` | Controla o comportamento do filtro de **recursos** do módulo. |
| `start_date` | `(empty)` | Controla o comportamento de exibição **geral** do módulo. |
| `end_date` | `(empty)` | Controla o comportamento do **fluxo de trabalho** do módulo. |
| `show_vehicle_selector` | `1` | Controla o comportamento de exibição **geral** do módulo. |
| `default_days` | `(from settings)` | Controla o comportamento do **fluxo de trabalho** do módulo. |
| `show_addons` | `1` | Alterna a visibilidade. `1` (ativado) ou `0` (desativado). |
| `class` | `(empty)` | Controla o comportamento de layout **geral** do módulo. |
| `redirect_url` | `(empty)` | Controla o comportamento do **fluxo de trabalho** do módulo. |
| `enable_deposit` | `1` | Alterna a visibilidade. `1` (ativado) ou `0` (desativado). |
| `form_title` | `(empty)` | Controla o comportamento do **conteúdo** do módulo. |
| `show_vehicle_info` | `1` | Alterna a visibilidade. `1` (ativado) ou `0` (desativado). |
| `show_time_select` | `1` | Alterna a visibilidade. `1` (ativado) ou `0` (desativado). |

### Sinal e pagamento restante

Quando **Pagamento restante** está definido como **Online, até o fim do prazo de cancelamento gratuito** (veja [Pagamento restante](../../02-core-configuration/payments.md#remaining-payment)), a opção de sinal exibe "Pague agora o sinal e o valor restante online antes do fim do prazo de cancelamento gratuito". A opção de sinal não é oferecida quando a retirada está mais próxima do que as horas de cancelamento gratuito mais 24 horas; nesse caso, o cliente paga o valor total. Uma reserva feita dessa forma é paga separadamente: ela não pode dividir o carrinho com outros itens, e não é possível usar cupons.


## Recursos

### 📱 Design responsivo
- **Celular:** layout de coluna única.
- **Tablet (abaixo de 782px):** visualização otimizada.
- **Desktop:** visualização completa com o número de colunas ou a largura configurados.

### 🚀 Foco em desempenho
- **Cache inteligente:** as consultas ao banco de dados são otimizadas e armazenadas em cache pelo sistema.
- **Carregamento condicional:** os arquivos estáticos só são carregados nas páginas em que o módulo é usado.

## É bom saber

### Contrato de aluguel
Se você ativar **Exigir contrato de aluguel** (veja [Configurações de reserva](../../02-core-configuration/booking-settings.md)), o formulário exibe uma seção **Contrato de aluguel** abaixo dos serviços adicionais: uma caixa de texto com rolagem e uma caixa de seleção **Li e aceito o contrato de aluguel.** O cliente que não a marcar vê a mensagem "Para concluir sua reserva, aceite o contrato de aluguel." e a reserva é recusada, no navegador e novamente no servidor. A data e a hora do aceite e a versão do texto são salvas com a reserva. A mensagem aparece uma única vez, abaixo da caixa, e o foco do teclado é movido para ela.

Se você editar o texto enquanto um cliente já estiver com a página aberta (ou com uma cópia dela em cache), o envio dele é recusado com a mensagem "O contrato de aluguel foi alterado. Recarregue a página e revise-o antes de reservar." e ele revisa o novo texto. O contrato não é exibido em reservas de traslado.

### Datas de devolução e retirada
- Se a devolução for anterior (ou igual) à retirada, o formulário exibe "A data de devolução deve ser posterior à data de retirada." e mantém **Fazer reserva** bloqueado até que as datas sejam corrigidas.
- Um horário de retirada que já passou não pode ter preço calculado nem ser reservado por um cliente: "O horário de retirada já passou. Escolha uma data ou um horário posterior." Um administrador ainda pode inserir manualmente uma reserva passada.

### Horários e datas aceitos pelo formulário
- Os horários de retirada e devolução são listados em intervalos de meia hora, portanto uma retirada às 10:30 escolhida na página do veículo é mantida.
- Se o formulário for aberto com uma data de retirada que não pode ser reservada (passada, no mesmo dia quando isso está desativado ou muito distante), ele informa o motivo e começa com as datas vazias.
- A data de devolução pode ser posterior ao limite de reserva antecipada, em até o número máximo de dias de aluguel. Um aluguel longo que começa dentro do limite não é encurtado.
- Os visitantes não podem escolher um [veículo de exemplo](../setup-wizard.md#sample-vehicles).

### Dias ocupados do veículo
Depois que um veículo é escolhido, os calendários de retirada e devolução mostram o mesmo que o calendário da página do veículo. Os dias ocupados por outra reserva e os dias que você fechou manualmente aparecem em vermelho, riscados, e não podem ser selecionados.

- **Retirada:** o dia em que outro aluguel começa não pode ser selecionado. O dia em que um aluguel termina ("livre após \<time>") pode.
- **Devolução:** depois que a retirada é escolhida, o período não pode ultrapassar o primeiro dia ocupado. Os dias livres depois dele aparecem em cinza: eles não estão reservados, apenas fora de alcance com essa retirada.
- O dia em que outro aluguel começa pode ser o último dia de devolução se o horário de devolução não for posterior ao horário até o qual o calendário mostra esse dia como livre: o início desse aluguel, ou antes, se você definiu um intervalo entre aluguéis.
- Um dia com apenas um bloqueio curto (algumas horas, por exemplo uma reserva inserida pela equipe) continua disponível para uma devolução antes desse bloqueio e uma retirada depois dele.

A verificação de conflitos no servidor não foi alterada.

### Quando o veículo está ocupado
Se o veículo escolhido estiver reservado para essas datas, o formulário exibe "O veículo selecionado não está disponível, mas podemos sugerir veículos semelhantes:" e lista os veículos livres para as mesmas datas, cada um com um botão **Selecionar este veículo** que mantém as datas.

:::info Cache de página após atualizar para a 6.4.0
Limpe o cache de página uma vez após a atualização. Veja [Desempenho e cache](../../06-faq/performance-cache.md).
:::

## Notas para desenvolvedores

- **Estrutura HTML:** todos os contêineres começam com a classe `.mhm-rentiva-booking-form-wrapper`.
- **Personalização:** as variáveis CSS (`--mhm-color-primary` etc.) são herdadas do arquivo global `css-variables.css`.

## Resumo da seção
- A página Formulário de reserva foi alinhada à estrutura padrão da documentação, com títulos de referência consistentes.

## Histórico de alterações
| Data | Versão | Nota |
|---|---|---|
| 27.12.2026 | 6.8.0 | Horários de meia em meia hora; data de retirada recusada abre um formulário vazio com o motivo; data de devolução além do limite de antecedência; veículos de exemplo. |
| 15.12.2026 | 6.6.2 | Os calendários de retirada e devolução mostram os dias ocupados por outra reserva e os dias fechados manualmente. |
| 02.12.2026 | 6.5.1 | A mensagem do contrato é exibida uma única vez abaixo da caixa e recebe o foco. |
| 18.11.2026 | 6.4.0 | Documentados o contrato de aluguel, as verificações de datas e as sugestões de veículos semelhantes. |
| 01.12.2026 | 6.5.0 | Texto e regras da opção de sinal com pagamento restante online. |
| 11.10.2026 | 6.2.0 | `min_days`, `max_days`, `show_payment_options` e `default_payment` removidos: a 6.2.0 não os lê mais; as configurações globais continuam valendo. |
| 23.04.2026 | 4.27.2 | Tradução para o inglês adicionada. |
| 19.03.2026 | 4.21.0-docs | Página organizada em ordem alfabética e espaço reservado para imagem adicionado. |
