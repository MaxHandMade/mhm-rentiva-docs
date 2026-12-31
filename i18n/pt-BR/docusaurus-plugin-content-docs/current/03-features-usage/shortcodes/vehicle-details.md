---
title: "Detalhes do veículo"
description: "Guia de uso e referência técnica do módulo Detalhes do veículo."
sidebar_position: 20
---
![Versão](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Atualizado](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Objetivo
Esta página descreve o módulo Detalhes do veículo como uma referência padrão, abrangendo aspectos técnicos e operacionais.
:::

# 🚗 Detalhes do veículo

## Conteúdo
- Uso
- Recursos
- Notas para desenvolvedores

O módulo Detalhes do veículo foi projetado para gerenciar e apresentar aos visitantes as informações detalhadas do **veículo** na plataforma MHM Rentiva.

## Uso

![Visualização do shortcode no front-end](/img/docs/screens/sc-vehicle-details.webp)

Para adicionar este módulo a qualquer página ou post, use o shortcode abaixo:

```shortcode
[rentiva_vehicle_details vehicle_id=""]
```

Você também pode inseri-lo visualmente no editor de blocos do Gutenberg selecionando **"MHM Rentiva → Detalhes do veículo"**.

### Parâmetros

Os seguintes parâmetros estão disponíveis no shortcode:

| Parâmetro | Padrão | Descrição |
| :--- | :--- | :--- |
| `vehicle_id` | `(empty)` | Controla o comportamento do filtro de **recursos** do módulo. |
| `show_gallery` | `1` | Alternância de visibilidade. `1` (ativado) ou `0` (desativado). |
| `show_features` | `1` | Controla o comportamento de exibição **geral** do módulo. |
| `show_pricing` | `1` | Controla o comportamento de exibição **geral** do módulo. |
| `show_booking` | `1` | Alternância de visibilidade. `1` (ativado) ou `0` (desativado). |
| `show_calendar` | `1` | Alternância de visibilidade. `1` (ativado) ou `0` (desativado). |
| `show_price` | `1` | Controla o comportamento de exibição **geral** do módulo. |
| `show_booking_button` | `1` | Controla o comportamento de exibição **geral** do módulo. |
| `show_favorite_button` | `1` | Controla o comportamento de exibição **geral** do módulo. |
| `show_compare_button` | `1` | Controla o comportamento de exibição **geral** do módulo. |
| `class` | `(empty)` | Controla o comportamento de layout **geral** do módulo. |


## Recursos

### 📱 Design responsivo
- **Celular:** layout de coluna única.
- **Tablet (abaixo de 782px):** visualização otimizada.
- **Desktop:** visualização completa com o número de colunas ou a largura configurados.

### 🚀 Foco em desempenho
- **Cache inteligente:** as consultas ao banco de dados são otimizadas e armazenadas em cache pelo sistema.
- **Carregamento condicional:** os arquivos estáticos só são carregados nas páginas em que o módulo é usado.

## É bom saber

- **Galeria:** as fotos ficam em uma grade de duas linhas. Com cinco ou mais fotos, a primeira é grande e quatro pequenas ficam ao lado dela; quando há mais de cinco, o último quadrado mostra "Todas as fotos (N)". Com uma a quatro fotos, a grade mantém as mesmas duas linhas (uma foto ocupa toda a largura; quatro resultam em uma foto grande, dois quadrados ao lado e uma foto larga abaixo), para que a caixa de reserva não seja empurrada para baixo. Um clique abre o visualizador em tela cheia. No celular, as fotos rolam para o lado com um contador como "1 / 4".
- **Título no navegador:** a aba do navegador, um resultado de pesquisa e um link compartilhado mostram o nome do veículo seguido do nome do site. Quando o endereço não indica nenhum veículo, a página mantém o próprio título, e um plugin de SEO que define o título por conta própria continua no controle dele.
- **Datas ocupadas:** se a página for aberta com datas que já estão reservadas (por exemplo, a partir de uma pesquisa), o cartão de reserva mostra o preço diário em vez de um total ou sinal e, em "Veículos alternativos", sugere até dois veículos semelhantes que estejam livres nessas datas. Cada um tem um botão **Selecionar este veículo** que abre a página desse veículo com as mesmas datas. Quando o cliente altera as datas, a disponibilidade e o preço são atualizados na hora.
- **Dias bloqueados nos calendários:** os calendários de retirada e devolução do cartão marcam os dias ocupados por outra reserva e os dias fechados manualmente, como faz o [formulário de reserva](./booking-form.md): em vermelho, riscados e não selecionáveis; o intervalo de devolução não pode atravessar um dia bloqueado; o dia em que outro aluguel começa é o último dia possível de devolução, até o horário de início desse aluguel; um dia com apenas um bloqueio curto continua disponível antes e depois do bloqueio.
- **Dias de aluguel:** o cartão de reserva segue **Dias de aluguel padrão** das configurações de reserva (nunca abaixo do aluguel mínimo), assim como a barra de pesquisa.
- **Datas passadas ou inválidas:** um horário de retirada que já passou ou uma devolução antes da retirada não recebe preço; o cartão mostra o motivo ("O horário de retirada já passou. Escolha uma data ou um horário posterior." / "A data de devolução deve ser posterior à data de retirada.").
- **Celular:** a legenda de disponibilidade (Selecionado, Parcialmente disponível, Reservado, Fechado) passa para uma segunda linha em vez de transbordar.
- **Formato de números:** a quilometragem e a cilindrada seguem o idioma da página ("18,500 km" e "1.6 L" em inglês, "18.500 km" e "1,6 L" em turco).
- **Perguntar sobre este veículo (Pro):** abaixo da caixa de reserva, uma linha informa quem responde: o fornecedor (nome, avaliação e "Costuma responder em até 2 horas" depois que o fornecedor tiver respondido pelo menos três vezes) ou "Tem uma pergunta? A administração do site responde." O botão **Perguntar sobre este veículo** abre o formulário de pergunta em Minha conta > Mensagens; um visitante que não está conectado faz login primeiro e volta ao formulário. A linha não é exibida no seu próprio anúncio nem para um fornecedor que não pode receber mensagens. Consulte [Sistema de mensagens](../messages.md).
- **Vários idiomas:** em um site com Polylang ou WPML, a mensagem de disponibilidade aparece no idioma de cada visitante.
- **Aberto sem datas:** o cartão de reserva começa em datas nas quais o veículo está livre.
- **Veículo desconhecido:** o endereço de um veículo que não existe, ou que não está publicado, mostra a página "página não encontrada" (404) do seu site.
- **Veículo de exemplo:** os visitantes veem **Este é um veículo de exemplo e não pode ser alugado.** em vez do cartão de reserva. Consulte [Veículos de exemplo](../setup-wizard.md#sample-vehicles).

## Notas para desenvolvedores

- **Estrutura HTML:** todos os contêineres começam com a classe `.mhm-rentiva-vehicle-details-wrapper`.
- **Personalização:** as variáveis CSS (`--mhm-color-primary` etc.) são herdadas do arquivo global `css-variables.css`.

## Resumo da seção
- A página Detalhes do veículo foi alinhada à estrutura padrão da documentação, com títulos de referência consistentes.

## Registro de alterações
| Data | Versão | Observação |
|---|---|---|
| 27.12.2026 | 6.8.0 | Abre em datas livres; veículo desconhecido responde com 404; aviso de veículo de exemplo. |
| 15.12.2026 | 6.6.2 | Os calendários do cartão marcam os dias ocupados por outra reserva e os dias fechados manualmente. |
| 02.12.2026 | 6.5.1 | O cartão de reserva segue Dias de aluguel padrão. |
| 01.12.2026 | 6.5.0 / Pro 6.7.0 | Galeria com uma a quatro fotos, nome do veículo no título do navegador, "Perguntar sobre este veículo" abaixo da caixa de reserva. |
| 18.11.2026 | 6.4.0 | Sugestões para datas ocupadas, mensagens de data, formato de números e mensagem de disponibilidade multilíngue. |
| 23.04.2026 | 4.27.2 | Tradução para o inglês adicionada. |
| 19.03.2026 | 4.21.0-docs | Página organizada em ordem alfabética e espaço reservado para imagem adicionado. |
