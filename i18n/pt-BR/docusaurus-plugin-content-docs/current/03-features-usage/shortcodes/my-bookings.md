---
title: "Reservas da conta"
description: "Guia de uso e referência técnica do módulo Reservas da conta."
sidebar_position: 2
---
![Versão](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Atualizado](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Finalidade
Esta página descreve o módulo Reservas da conta como referência padrão, abrangendo aspectos técnicos e operacionais.
:::

# 🚗 Reservas da conta

## Conteúdo
- Uso
- Recursos
- Notas para desenvolvedores

O módulo Reservas da conta foi projetado para gerenciar e apresentar aos visitantes os processos de reserva da **conta** na plataforma MHM Rentiva.

## Uso

:::tip IMAGEM EM BREVE
Uma captura de tela mostrando a aparência deste módulo no frontend (voltada aos visitantes) será adicionada aqui.
:::

Para adicionar este módulo a qualquer página ou post, use o shortcode abaixo:

```shortcode
[rentiva_my_bookings limit="10"]
```

Você também pode inseri-lo visualmente pelo editor de blocos do Gutenberg selecionando **"MHM Rentiva → Account Bookings"**.

### Parâmetros

Os seguintes parâmetros estão disponíveis no shortcode:

| Parâmetro | Padrão | Descrição |
| :--- | :--- | :--- |
| `limit` | `10` | Número máximo de itens a exibir. |
| `status` | `(empty)` | Controla o comportamento de **fluxo de trabalho** do módulo. |
| `order` | `DESC` | Controla a direção de ordenação **geral** do módulo. |
| `hide_nav` | `false` | Alternância de visibilidade. `1` (ativado) ou `0` (desativado). |

As opções **Ocultar navegação** e **Mostrar imagem do veículo** não são mais oferecidas nos editores. Com o WooCommerce ativo (o MHM Rentiva exige isso), elas nunca tiveram efeito, então as páginas que ainda as contêm são exibidas da mesma forma.


## A página Minha conta {#my-account-page}

As telas de reservas, favoritos, pagamentos e mensagens ficam dentro da página **Minha conta** do WooCommerce. O menu é uma **única linha de abas acima do conteúdo**. As abas que não cabem na largura da página vão para um menu **Mais** e, no celular, a linha rola para os lados. Uma aba mostra uma contagem quando há algo a contar, por exemplo "Minhas reservas (2)" para as próximas reservas.

### Detalhes da reserva

Abra uma reserva para ver o veículo, as datas, os valores e a linha do tempo.

Os pedidos de pagamento restante aparecem na linha do tempo como **Saldo pago** (desde a 6.6.1).

- **Retirada** e **Devolução** mostram a data e a hora, com o local abaixo de cada uma.
- Em uma reserva de **traslado**, a segunda linha mostra **Chegada**: a linha de retirada mostra o ponto de partida e a linha de chegada mostra o destino, e a linha do tempo usa os mesmos dois locais. O resumo para impressão mostra **Trajeto** (origem → destino). Um aluguel continua mostrando o local do veículo.
- Quando a reserva tem um valor restante, um botão **Pagar valor restante** abre um pagamento para ele. Se o valor restante for pago on-line, a reserva também mostra até quando pagar e o que acontece se ele não for pago (veja [Pagamento restante](../../02-core-configuration/payments.md#remaining-payment)). O envio de comprovante não é oferecido para essa reserva.
- Quando o valor restante é pago na retirada e o sinal ainda não foi recebido, **Pagar valor restante** não é exibido. A reserva mostra "Seu sinal ainda não foi recebido. Entraremos em contato com você sobre o pagamento."
- Um comprovante de transferência bancária pode ser um JPG, PNG ou PDF de até 5 MB (ou o limite de upload do servidor, se for menor).

![Detalhes da reserva em Minha conta](/img/docs/screens/account-booking-remaining.webp)

*Minha conta > detalhes de uma reserva com sinal cujo restante é pago on-line*

## Recursos

### 📱 Design responsivo
- **Celular:** Layout de coluna única.
- **Tablet (abaixo de 782px):** Visualização otimizada.
- **Desktop:** Visualização completa com o número de colunas ou a largura configurados.

### 🚀 Foco em desempenho
- **Cache inteligente:** As consultas ao banco de dados são otimizadas e armazenadas em cache pelo sistema.
- **Carregamento condicional:** Os arquivos estáticos são carregados apenas nas páginas em que o módulo é usado.

## Notas para desenvolvedores

- **Estrutura HTML:** Todos os contêineres começam com a classe `.mhm-rentiva-my-bookings-wrapper`.
- **Personalização:** As variáveis CSS (`--mhm-color-primary` etc.) são herdadas do arquivo global `css-variables.css`.

## Resumo da seção
- A página Reservas da conta foi alinhada à estrutura padrão da documentação, com títulos de referência consistentes.

## Histórico de alterações
| Data | Versão | Observação |
|---|---|---|
| 15.12.2026 | 6.6.1 | Os pedidos de pagamento restante aparecem como **Saldo pago** na linha do tempo da reserva. |
| 03.12.2026 | 6.5.2 | Sem Pagar valor restante antes de o sinal ser recebido; limite de tamanho do comprovante. |
| 02.12.2026 | 6.5.1 | Ocultar navegação e Mostrar imagem do veículo removidos dos editores (sem efeito). |
| 01.12.2026 | 6.5.0 | Menu Minha conta como uma linha de abas com um menu Mais; origem e destino do traslado nos detalhes da reserva; linhas de pagamento restante. |
| 11.10.2026 | 6.2.0 | `orderby` removido: a 6.2.0 não o lê mais. |
| 23.04.2026 | 4.27.2 | Tradução para o inglês adicionada. |
| 19.03.2026 | 4.21.0-docs | Página organizada em ordem alfabética e espaço reservado para imagem adicionado. |
