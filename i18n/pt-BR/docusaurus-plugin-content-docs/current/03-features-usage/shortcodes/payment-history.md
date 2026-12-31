---
title: "Pagamentos da conta"
description: "Guia de uso e referência técnica do módulo Pagamentos da conta."
sidebar_position: 5
---
![Versão](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Atualizado](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Objetivo
Esta página descreve o módulo Pagamentos da conta como referência padrão, abrangendo tanto os aspectos técnicos quanto os operacionais.
:::

# 🚗 Pagamentos da conta

## Conteúdo
- Uso
- Recursos
- Notas para desenvolvedores

O módulo Pagamentos da conta foi criado para gerenciar e apresentar o histórico de pagamentos da **conta** aos visitantes na plataforma MHM Rentiva.

## Uso

:::tip IMAGEM EM BREVE
Uma captura de tela mostrando a aparência do frontend (voltada ao visitante) deste módulo será adicionada aqui.
:::

Para adicionar este módulo a qualquer página ou post, use o shortcode abaixo:

```shortcode
[rentiva_payment_history limit="20"]
```

Você também pode inseri-lo visualmente no editor de blocos do Gutenberg selecionando **"MHM Rentiva → Account Payments"**.

### Parâmetros

Os seguintes parâmetros estão disponíveis no shortcode:

| Parâmetro | Padrão | Descrição |
| :--- | :--- | :--- |
| `limit` | `20` | Número máximo de itens a exibir. |
| `hide_nav` | `false` | Alternância de visibilidade. `1` (ativado) ou `0` (desativado). |

A opção **Ocultar navegação** não é mais oferecida nos editores. Com o WooCommerce ativo (o MHM Rentiva exige isso), ela nunca teve efeito, então as páginas que ainda a contêm são exibidas da mesma forma.

Um pagamento feito fora do WooCommerce mostra **Pagamento off-line** como método; os e-mails de reserva usam o mesmo rótulo.


## Recursos

### 📱 Design responsivo
- **Celular:** Layout de coluna única.
- **Tablet (abaixo de 782px):** Visualização otimizada.
- **Desktop:** Visualização completa com o número de colunas ou a largura configurados.

### 🚀 Foco em desempenho
- **Cache inteligente:** As consultas ao banco de dados são otimizadas e armazenadas em cache pelo sistema.
- **Carregamento condicional:** Os arquivos estáticos só são enfileirados nas páginas em que o módulo é usado.

## Notas para desenvolvedores

- **Estrutura HTML:** Todos os contêineres começam com a classe `.mhm-rentiva-payment-history-wrapper`.
- **Personalização:** As variáveis CSS (`--mhm-color-primary` etc.) são herdadas do arquivo global `css-variables.css`.

## Resumo da seção
- A página Pagamentos da conta foi alinhada à estrutura padrão da documentação, com títulos de referência consistentes.

## Registro de alterações
| Data | Versão | Nota |
|---|---|---|
| 03.12.2026 | 6.5.2 | Pagamento off-line em vez da chave bruta do método. |
| 02.12.2026 | 6.5.1 | Ocultar navegação removido dos editores (sem efeito). |
| 23.04.2026 | 4.27.2 | Tradução para o inglês adicionada. |
| 19.03.2026 | 4.21.0-docs | Página colocada em ordem alfabética e espaço reservado para imagem adicionado. |
