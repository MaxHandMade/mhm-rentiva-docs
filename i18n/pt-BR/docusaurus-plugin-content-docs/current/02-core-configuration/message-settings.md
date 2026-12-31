---
id: message-settings
title: "Configurações de mensagens"
sidebar_label: "Configurações de mensagens"
sidebar_position: 10
slug: /core-configuration/message-settings
---

![Versão](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Atualizado](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Recurso Pro
Esta página documenta um recurso do complemento **MHM Rentiva Pro**. Ele não faz parte da edição
Lite gratuita no WordPress.org e requer o Pro instalado junto com o Lite, além de uma licença válida.
Consulte [Edições — Lite vs Pro](/docs/) para ver a divisão completa ou adquira o Pro em [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

A aba Configurações de mensagens é onde você configura o sistema de chat interno entre clientes e equipe, as preferências de notificação e as categorias de fluxo de trabalho. Acesse-a em **MHM Rentiva > Configurações > Configurações de mensagens**. A tela **MHM Rentiva > Mensagens** também tem um link **Configurações de mensagens**; a página dele tem as abas **E-mail**, **Categorias**, **Status** e **Perguntas de clientes**, e salva nas mesmas configurações.

:::important Recurso Pro
O sistema de mensagens está disponível como parte do pacote Premium. Sua licença precisa oferecer suporte a este recurso para que as configurações fiquem ativas.
:::

---

## 🛠️ Ferramentas de gerenciamento

- **Redefinir conversas:** Apaga permanentemente todo o histórico de mensagens do banco de dados (usado para limpeza operacional).
- **Redefinir esta aba:** Restaura as configurações de mensagens para os valores padrão de fábrica.

---

## 📂 Abas de configurações

O sistema de mensagens é configurado em quatro seções principais:

### 1. Notificações
- **E-mail da administração:** O endereço de destino para os alertas da equipe (se ficar em branco, é usado o e-mail global do administrador).
- **Nome do remetente:** O nome do remetente exibido nos e-mails de notificação de mensagens (se ficar em branco, é usado o nome do site).
- **Alertar a equipe sobre novas mensagens de clientes:** Envia à equipe um alerta por e-mail quando chega uma nova mensagem de cliente.
- **Notificar os clientes sobre respostas da equipe:** Envia um e-mail ao cliente quando a equipe responde a uma mensagem.

### 2. Regras do sistema
- **Visibilidade no painel:** Ativa o widget de mensagens no Painel do WordPress.
- **Capacidade do widget:** Define quantas mensagens recentes são listadas no Painel (padrão: 5, de 1 a 20).
- **Resposta automática:** Envia ao cliente um e-mail automático de confirmação de recebimento quando ele envia uma mensagem (desativado por padrão).

### 3. Categorias
Permite classificar as mensagens por assunto. As categorias padrão são:
- Geral, Reserva, Pagamento, Suporte técnico, Reclamação, Sugestão.
- *Você pode renomear ou excluir categorias e adicionar novas com **Adicionar categoria**.*

### 4. Status do fluxo de trabalho
Usados para acompanhar o ciclo de vida das mensagens:
- Pendente, Respondida, Fechada.
- *Os três estados são fixos; você pode renomear a forma como cada um é exibido. A urgência é definida pela prioridade da mensagem (Normal, Alta, Urgente), e não por um status.*

:::note Mensagens do formulário de contato
As mensagens enviadas pelo formulário de contato do site ficam em uma lista separada (**MHM Rentiva > Mensagens de contato**) com proteção própria contra spam; consulte [Formulário de contato](../03-features-usage/shortcodes/contact.md).
:::

---

## Perguntas de clientes {#customer-questions}

Esta configuração define quem recebe a pergunta de um cliente sobre o veículo ou o perfil de um fornecedor. Ela fica na aba **Perguntas de clientes** de **MHM Rentiva > Mensagens > Configurações de mensagens**.

- **Para o fornecedor do veículo** (padrão): a pergunta vai para esse fornecedor; você vê todas as conversas e pode escrever nelas. As perguntas sobre os veículos do próprio site e as perguntas gerais continuam chegando a você.
- **À administração do site:** todas as perguntas chegam a você. As conversas já abertas com um fornecedor continuam.

Sem o marketplace de fornecedores, todas as perguntas vão para a administração do site, e a aba informa isso. Quando um site que já usava mensagens é atualizado, um aviso informa uma única vez que as perguntas agora vão para o fornecedor. Salvar esta aba ou escolher **Dispensar** remove o aviso. O link **Alterar** acima da lista na tela Mensagens abre esta aba.

Consulte [Sistema de mensagens](../03-features-usage/messages.md#who-gets-a-customers-question) para saber o que acontece em seguida.

---

### 🖼️ IMAGEM: PAINEL DE CONFIGURAÇÕES DE MENSAGENS
*(Aba Configurações > Configurações de mensagens, área de gerenciamento de categorias e notificações)*

---

### Resumo da seção
- Use **Notificações** para aumentar ao máximo sua capacidade de responder imediatamente às perguntas dos clientes.
- Use **Categorias** para encaminhar as solicitações recebidas aos departamentos responsáveis (Vendas, Suporte etc.).
- Use o **Fluxo de trabalho** para garantir que nenhuma solicitação de cliente fique sem resposta.

### Registro de alterações
| Data | Versão | Observação |
| :--- | :--- | :--- |
| 01.12.2026 | Pro 6.7.0 | Nova configuração **Perguntas de clientes**: as perguntas sobre o veículo de um fornecedor vão para o fornecedor por padrão. |
| 18.11.2026 | 6.5.0 | Nomes de campos, categorias e status fixos do fluxo de trabalho corrigidos para corresponder à tela; adicionada referência às Mensagens de contato e à proteção contra spam. |
| 23.04.2026 | 4.27.2 | Tradução para o inglês adicionada. |
| 19.03.2026 | 4.21.2 | Documentação de Configurações de mensagens criada com 4 subabas e detalhes do gerenciamento de categorias. |
