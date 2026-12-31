---
id: email-configuration
title: "Configuração de e-mail"
sidebar_label: "Configuração de e-mail"
sidebar_position: 8
slug: /core-configuration/email-configuration
---

![Versão](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Atualizado](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

A aba Configuração de e-mail é onde você define a identidade do remetente, os detalhes de design e os modos de envio das notificações automáticas enviadas pelo sistema. Acesse-a em **MHM Rentiva > Configurações > Configuração de e-mail**.

:::info Integração com o WooCommerce
Quando o WooCommerce está instalado, os principais e-mails transacionais (confirmações de pedido etc.) são gerenciados pelo WooCommerce. As configurações aqui se aplicam às notificações internas específicas do plugin (alertas para o administrador, mensagens personalizadas para clientes etc.).
:::

---

## 📧 Configurações de remetente e design

Defina como os e-mails aparecem para os clientes:

- **Nome do remetente:** O nome exibido no campo "De" dos e-mails (ex.: City Car Rental).
- **E-mail do remetente:** O endereço a partir do qual os e-mails são enviados (ex.: info@site.com).
- **Endereço de resposta (Reply-To):** O endereço para onde vão as respostas quando um cliente responde a um e-mail.
- **Cor base:** Define as cores dos botões, títulos e destaques nos modelos de e-mail.
- **Imagem de cabeçalho (URL do logo):** O logotipo exibido no topo dos e-mails.
- **Texto do rodapé:** A nota de direitos autorais e contato que aparece na parte inferior de todos os e-mails.

---

## 🛠️ Ferramentas de envio e teste

- **Enviar e-mail de teste de conexão:** Envia a você uma mensagem de teste instantânea para verificar se sua configuração está funcionando corretamente.
- **Ativar e-mails de saída:** Ativa ou desativa a permissão do sistema para enviar e-mails automáticos.
- **Sandbox de produção (modo de teste):** Quando ativo, nenhum e-mail é entregue aos clientes — todas as mensagens são redirecionadas para o "Endereço de e-mail de teste" definido.

---

## ⚙️ Configurações técnicas avançadas

- **Caminho de substituição de modelos:** O caminho da pasta usado quando você deseja personalizar o design dos e-mails pelo seu tema (Padrão: `mhm-rentiva/emails/`).
- **Envio automático em segundo plano:** Envia os e-mails automáticos em segundo plano para não afetar a velocidade de carregamento das páginas.
- **Ativar registros de comunicação:** Armazena uma cópia de todos os e-mails enviados no banco de dados.
- **Retenção de registros (dias):** Define após quantos dias os registros são excluídos automaticamente (ex.: 30 dias).
  - A limpeza diária não exclui os registros de e-mail de uma reserva que é mantida até o fim do período de retenção que você definiu (consulte [Configurações de reserva](./booking-settings.md)). Ela os verifica novamente a cada 30 dias e os exclui assim que a reserva deixa de ser mantida. Desde a versão 6.6.0.

---

![Configurações > aba Configuração de e-mail](/img/docs/screens/settings-email.webp)

*Configurações > aba Configuração de e-mail, área de configurações de remetente e registros*

---

### Resumo da seção
- Defina o nome do remetente e as cores de acordo com a sua **identidade de marca**.
- Use o **Modo de teste** para verificar as notificações com segurança antes de entrar no ar.
- Use o **envio em segundo plano** para manter o desempenho do seu site.

### Histórico de alterações
| Data | Versão | Nota |
| :--- | :--- | :--- |
| 14.12.2026 | 6.6.0 | A limpeza de registros mantém os registros de uma reserva que é mantida dentro do período de retenção que você definiu. |
| 23.04.2026 | 4.27.2 | Tradução para o inglês adicionada. |
| 19.03.2026 | 4.21.2 | Documentação de Configuração de e-mail criada com base em captura de tela do painel e análise do código. |
