---
id: email-delivery
title: "Problemas de envio e entrega de e-mails"
sidebar_label: "Entrega de e-mails"
sidebar_position: 20
---

![Versão](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Atualizado](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Finalidade
O MHM Rentiva depende fortemente do sistema de e-mails para confirmações de reserva e notificações de fornecedores. Esta página explica como diagnosticar e resolver falhas no envio de e-mails.
:::

# 📧 Problemas de envio e entrega de e-mails

Os e-mails do sistema (`Mailer::send`) usam a função padrão `wp_mail()` do WordPress. Problemas de entrega geralmente estão relacionados à configuração do servidor ou ao provedor de serviço de e-mail.

---

## ❌ 1. E-mails não enviados (erros do sistema)

### Verificação de logs
- **Diagnóstico:** verifique os erros de e-mail na aba MHM Rentiva > System Logs (AdvancedLogger). O tipo de post `EmailLog` registra todas as tentativas de envio.
- **Solução:** atualize suas configurações de SMTP com base na mensagem de erro retornada pela classe `Mailer`.

### Configuração de SMTP
- **Motivo:** a função PHP `mail()` é bloqueada em muitos servidores modernos.
- **Solução:** configure um provedor SMTP (SendGrid, Mailgun etc.) usando um plugin como o "WP Mail SMTP" ou diretamente nas configurações do MHM Rentiva.

---

## 📂 2. E-mails caindo no spam

### Registros SPF, DKIM e DMARC
- **Motivo:** a autorização de envio de e-mails do seu domínio pode não estar definida corretamente.
- **Solução:** verifique os seguintes registros nas configurações de DNS:
    - **SPF:** deve incluir o endereço IP do servidor que envia os e-mails.
    - **DKIM:** permite a assinatura digital dos e-mails.
    - **DMARC:** define uma política contra e-mails falsificados.

### Endereço do remetente divergente
- **Motivo:** o "E-mail do remetente" nas configurações pode não corresponder ao e-mail da conta SMTP.
- **Solução:** faça com que o endereço do remetente (`From:`) corresponda ao endereço SMTP autorizado.

---

## 🕒 3. Entrega atrasada e problemas de fila

### Status do WordPress Cron (WP-Cron)
- **Motivo:** o sistema processa e-mails em massa ou notificações adiadas pelo WP-Cron. Se o seu site não recebe tráfego, o Cron pode não ser executado.
- **Solução:** configure um Cron real no servidor para acionar `wp-cron.php` a cada minuto.

### Limites do provedor de serviço
- **Motivo:** planos de hospedagem compartilhada podem impor limites de e-mails por hora.
- **Solução:** verifique seus limites ou mude para um serviço profissional de entrega de e-mails.

---

## 🛠️ 4. Modo de teste e depuração

### Modo de teste de e-mail
- **Verificação:** se a configuração `mhmrentiva_email_test_mode` estiver ativada, os e-mails são apenas registrados em `AdvancedLogger` em vez de serem enviados aos destinatários reais.
- **Solução:** certifique-se de que o modo de teste esteja desativado antes de colocar o site no ar.

### Erros de template
- **Motivo:** se um template HTML personalizado (`EmailTemplates`) for usado, código PHP com falhas pode interromper a entrega.
- **Solução:** teste o envio usando o template padrão.

## Checklist
1. Verifique o tipo de post `EmailLog`.
2. Teste a conexão SMTP.
3. Verifique os registros DNS do domínio (SPF/DKIM).
4. Confirme que o modo de teste está desativado.

## Histórico de alterações
| Data | Versão | Observação |
|---|---|---|
| 23.04.2026 | 4.27.2 | Tradução para o inglês adicionada. |
| 19.03.2026 | 4.21.2 | Detalhes sobre SMTP, DNS (SPF/DKIM) e modo de teste adicionados. |
