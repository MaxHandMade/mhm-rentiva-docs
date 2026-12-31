---
title: "Formulário de contato"
description: "Guia de uso e referência técnica do módulo Formulário de contato."
sidebar_position: 10
---
![Versão](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Atualizado](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Objetivo
Esta página descreve o módulo Formulário de contato como referência padrão, abrangendo aspectos técnicos e operacionais.
:::

# 🚗 Formulário de contato

## Conteúdo
- Uso
- Parâmetros
- Proteção contra spam
- Leitura das mensagens
- Notas para desenvolvedores

O Formulário de contato permite que os visitantes escrevam para você pelo seu site. Cada mensagem é armazenada em **MHM Rentiva > Mensagens de contato** e enviada a você por e-mail.

## Uso

![Visualização deste shortcode no front-end](/img/docs/screens/sc-contact.webp)

Para adicionar este módulo a qualquer página ou post, use o shortcode abaixo:

```shortcode
[rentiva_contact]
```

Você também pode inseri-lo visualmente pelo editor de blocos do Gutenberg selecionando **"MHM Rentiva → Formulário de contato"**. O Assistente de configuração cria uma página de Formulário de contato para você.

### Parâmetros

| Parâmetro | Padrão | Descrição |
| :--- | :--- | :--- |
| `type` | `general` | Tipo de formulário: `general`, `booking`, `support` ou `feedback`. |
| `show_topic_selector` | `1` | Permite que o visitante escolha o assunto. Defina como `0` para manter `type` fixo. |
| `title` | vazio | Título personalizado. |
| `description` | vazio | Descrição personalizada. |
| `show_phone` | `1` | Exibe o campo de telefone. |
| `show_company` | `0` | Exibe o campo de empresa. |
| `show_vehicle_selector` | `0` | Exibe um seletor de veículo (para consultas de reserva). |
| `show_priority` | `0` | Exibe o seletor de prioridade (para solicitações de suporte). |
| `show_attachment` | `1` | Exibe o campo de anexo de arquivo. |
| `show_booking_id_field` | `0` | Exibe o campo de número da reserva. |
| `show_company_info` | `1` | Exibe a caixa de informações de contato (preenchida em **Configurações > Geral > Informações da marca e de contato**). |
| `redirect_url` | vazio | Página a ser aberta após um envio bem-sucedido (somente do mesmo site). |
| `success_message` | vazio | Substitui o texto de sucesso padrão. |
| `email_to` | vazio | Envia as mensagens deste formulário para outro endereço em vez do destinatário padrão. |
| `auto_reply` | `1` | Envia ao visitante uma resposta automática. |
| `theme` | `default` | `default`, `compact` ou `detailed`. |
| `class` | vazio | Classe CSS adicional. |

## Proteção contra spam

O formulário não precisa de configuração e não pede ao visitante que resolva nada. Uma mensagem que parece spam é salva com o status **Spam**, e nenhum e-mail ou resposta automática é enviado; o visitante vê a resposta normal de "recebido", de modo que um bot não descobre nada. Uma mensagem é tratada como spam quando:

- um campo-armadilha oculto é preenchido;
- ela é enviada cedo demais após a abertura da página;
- ela corresponde à lista **Configurações > Discussão > Chaves de comentários não permitidos** do seu WordPress;
- ela contém mais links do que o permitido;
- a mesma mensagem veio do mesmo endereço nos últimos 10 minutos;
- o Akismet, se estiver instalado e tiver uma chave, a marca como spam.

Dois limites são definidos em **MHM Rentiva > Configurações > Geral > Informações da marca e de contato**:

- **Mínimo de segundos antes do envio** (padrão 3; 0 desativa): um formulário ou uma nova avaliação enviados antes desse tempo após a abertura da página são considerados bot.
- **Máximo de links em uma mensagem** (padrão 3): uma mensagem com mais links do que isso vai para Spam. Com 0, qualquer link faz isso.

A mesma seção contém **Consentimento do aviso de privacidade**: quando ativado, os remetentes precisam marcar uma caixa de aviso de privacidade antes de enviar.

## Leitura das mensagens

Abra **MHM Rentiva > Mensagens de contato**. As mensagens são listadas como Nova, Lida ou Respondida; as mensagens bloqueadas ficam no filtro **Spam**, com o motivo exibido em cada uma. Se uma mensagem não for spam, use **Não é spam** e ela se tornará uma nova mensagem normal (nada é enviado por e-mail nesse momento). O filtro de tipo oferece os mesmos tipos do formulário; Suporte técnico aparece somente quando existe uma mensagem desse tipo. Uma mensagem enviada por um cliente conectado sobre uma de suas próprias reservas exibe a reserva selecionada.

## Recursos

### 📱 Design responsivo
- **Celular:** Layout de coluna única.
- **Tablet (abaixo de 782px):** Visualização otimizada.
- **Desktop:** Visualização completa com o número de colunas ou a largura configurados.

### 🚀 Foco em desempenho
- **Carregamento condicional:** Os arquivos estáticos são carregados somente nas páginas em que o módulo é usado.
- O formulário contém um token de segurança, por isso não é armazenado no cache de páginas HTML.

## Notas para desenvolvedores

- **Estrutura HTML:** Todos os contêineres começam com a classe `.mhm-rentiva-contact-wrapper`.
- **Personalização:** As variáveis CSS (`--mhm-color-primary` etc.) são herdadas do arquivo global `css-variables.css`.
- **Filtros:** `mhmrentiva_contact_min_seconds`, `mhmrentiva_contact_max_links`, `mhmrentiva_contact_spam_reason` e `mhmrentiva_contact_attachment_max_bytes`.

## Resumo da seção
- O formulário vem protegido contra spam por padrão; verifique o filtro **Spam** se uma mensagem parecer estar faltando.

## Histórico de alterações
| Data | Versão | Nota |
|---|---|---|
| 18.11.2026 | 6.4.0 | Proteção contra spam, opção de consentimento de privacidade, filtro de spam e vínculo com a reserva em Mensagens de contato; tabela de parâmetros completada. |
| 23.04.2026 | 4.27.2 | Tradução para o inglês adicionada. |
| 19.03.2026 | 4.21.0-docs | Página organizada em ordem alfabética e espaço reservado para imagem adicionado. |
