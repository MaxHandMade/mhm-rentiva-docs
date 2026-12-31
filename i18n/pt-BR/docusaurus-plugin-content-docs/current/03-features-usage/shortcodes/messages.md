---
title: "Mensagens da conta"
description: "Guia de uso e referência técnica do módulo Mensagens da conta."
sidebar_position: 4
---
![Versão](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Atualizado](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Recurso Pro
Esta página documenta um recurso do complemento **MHM Rentiva Pro**. Ele não faz parte da edição gratuita
Lite no WordPress.org e exige o Pro instalado junto com o Lite, além de uma licença válida.
Consulte [Edições — Lite vs Pro](/docs/) para ver a divisão completa, ou adquira o Pro em [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Finalidade
Esta página descreve o módulo Mensagens da conta: a tela em que um cliente conectado lê e escreve conversas. Ele é a aba **Mensagens** de Minha conta e também pode ser colocado em qualquer página.
:::

# 🚗 Mensagens da conta

## Conteúdo
- Uso
- O que o cliente vê
- Recursos
- Notas para desenvolvedores

O módulo Mensagens da conta mostra ao cliente as conversas dele com os fornecedores a quem ele fez perguntas e com a administração do site. Os administradores leem as mesmas conversas em **MHM Rentiva > Mensagens**; consulte [Sistema de mensagens](../messages.md).

## Uso

:::tip IMAGEM EM BREVE
Uma captura de tela mostrando a aparência no frontend (voltada ao cliente) deste módulo será adicionada aqui.
:::

Para adicionar este módulo a qualquer página ou post, use o shortcode abaixo:

```shortcode
[rentiva_messages]
```

Você também pode inseri-lo visualmente no editor de blocos do Gutenberg selecionando **"MHM Rentiva → Mensagens da conta"**, ou com o widget do Elementor **Minhas mensagens**. Um visitante que não esteja conectado é solicitado a fazer login primeiro.

### Parâmetros

Os seguintes parâmetros estão disponíveis no shortcode:

| Parâmetro | Padrão | Descrição |
| :--- | :--- | :--- |
| `hide_nav` | `0` | `1` oculta a navegação de Minha conta acima das mensagens. |
| `show_thread_preview` | `0` | `1` mostra as primeiras palavras da última mensagem abaixo de cada assunto. |
| `class` | `(empty)` | Adiciona sua própria classe CSS ao módulo. |

A opção **Ocultar navegação** não é mais oferecida nos editores. Com o WooCommerce ativo (o MHM Rentiva o exige), ela nunca teve efeito, então as páginas que ainda a utilizam são exibidas da mesma forma.

## O que o cliente vê

- **A lista e a conversa** ficam lado a lado; no celular, o cliente vê uma de cada vez. Cada linha mostra com quem é a conversa, o assunto, há quanto tempo ela teve movimento e uma etiqueta (por exemplo **Nova resposta**, **Aguardando resposta**, **Respondida** ou **Fechado**). Os filtros **Todos**, **Fornecedores** e **Administração do site** restringem a lista.
- **Nova mensagem:** o cliente escolhe **Para** entre as reservas dele (uma reserva de um veículo de fornecedor vai para o fornecedor; uma dos veículos próprios do site vai para a administração do site) ou um assunto geral. Uma **Categoria** é solicitada apenas para um assunto geral. Uma pergunta feita a partir do perfil de um fornecedor ou da página de um veículo abre um formulário mais curto, **Pergunta para** o fornecedor ou a administração do site, com uma lista opcional **Qual veículo?**.
- **Dentro de uma conversa**, o cliente pode responder, **Denunciar à administração** (uma breve nota que somente a administração do site lê) e fechar a conversa. Não é mais possível escrever em uma conversa fechada.
- **Números de telefone, endereços de e-mail e links** escritos pela outra parte ficam ocultos até que o cliente tenha uma reserva confirmada com esse fornecedor; uma pequena etiqueta como "telefone oculto" indica onde algo foi removido.
- **Limites:** uma mensagem tem no máximo 2.000 caracteres, e um cliente pode abrir 5 novas conversas e enviar 30 mensagens por hora. Uma segunda pergunta sobre o mesmo veículo ou a mesma reserva é incluída na conversa aberta. Cada caixa de texto mostra seu limite ("Até 2.000 caracteres.").

## Recursos

### 📱 Design responsivo
- **Celular:** layout de coluna única.
- **Tablet (abaixo de 782px):** visualização otimizada.
- **Desktop:** lista e conversa lado a lado.

### 🚀 Foco em desempenho
- **Sem cache:** a tela mostra as conversas de uma única pessoa, por isso é renderizada no servidor a cada visita e nunca é mantida como HTML em cache.
- **Carregamento condicional:** os arquivos estáticos são enfileirados apenas nas páginas em que o módulo é usado.

## Notas para desenvolvedores

- **Estrutura HTML:** o elemento raiz do módulo tem a classe `.rvs-msgs`.
- **Personalização:** as variáveis CSS (`--mhm-color-primary` etc.) são herdadas do arquivo global `css-variables.css`.
- **REST:** a tela do cliente não usa mais rotas REST; as antigas rotas `/customer/messages*` foram removidas. Consulte [REST de mensagens](../../08-api/v1/messages-rest-endpoints.md).
- **Hook:** `mhmrentiva_message_reported` é disparado quando um cliente ou um fornecedor denuncia uma conversa. Seus argumentos são o ID da conversa e a parte que fez a denúncia.

## Resumo da seção
- Mensagens da conta é a tela de mensagens do próprio cliente: lista, conversa, nova mensagem e denúncia.
- Os dados de contato ficam ocultos até que uma reserva seja confirmada, e os limites protegem os fornecedores contra excesso de mensagens.

## Registro de alterações
| Data | Versão | Observação |
|---|---|---|
| 02.12.2026 | Pro 6.7.1 | Ocultar navegação removido dos editores (sem efeito). |
| 01.12.2026 | Pro 6.7.0 | Tela reconstruída: lista e conversa lado a lado, formulários de nova mensagem e de pergunta ao fornecedor, denúncia, limites. Parâmetros `hide_nav` e `show_thread_preview` documentados. |
| 23.04.2026 | 4.27.2 | Tradução para o inglês adicionada. |
| 19.03.2026 | 4.21.0-docs | Página ordenada alfabeticamente e espaço reservado para imagem adicionado. |
