---
id: emails
title: "E-mails e notificações"
sidebar_label: "Configuração de e-mail"
sidebar_position: 5
slug: /core-configuration/emails
---

![Versão](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Atualizado](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

O MHM Rentiva inclui um sistema de notificações por e-mail que mantém tanto o administrador quanto o cliente informados em cada etapa do processo de reserva. Os dados do remetente e a aparência dos e-mails são definidos em **MHM Rentiva > Configurações > E-mail**; o conteúdo de cada e-mail é editado em **MHM Rentiva > Configurações > Modelos de notificação**.

---

## 📧 Configuração geral de e-mail

Configure o básico para que todos os e-mails tenham uma aparência profissional (consulte [Configuração de e-mail](./email-configuration.md) para ver todos os campos):
- **Nome e e-mail do remetente:** o nome e o endereço que seus clientes verão na caixa de entrada.
- **Imagem de cabeçalho (URL do logo):** o logotipo da empresa que aparece no topo dos e-mails.
- **Cor base:** uma cor que combine com a sua marca para botões e títulos.

:::important Recomendação de SMTP
A função padrão `mail()` do WordPress muitas vezes faz com que os e-mails caiam na pasta "Spam". Para uma entrega confiável, recomendamos fortemente conectar um servidor SMTP — como SendGrid, Mailgun ou o seu próprio — usando um plugin como o **WP Mail SMTP**.
:::

---

## 📝 Variáveis de modelo (placeholders)

Use as seguintes tags dinâmicas para personalizar os modelos. O sistema substitui essas tags por dados reais ao enviar o e-mail. No corpo do e-mail, os valores são impressos como texto (um link ou marcação digitado em um nome permanece como texto simples); as tags terminadas em `url` são tratadas como endereços de link:

| Tag | Descrição |
| :--- | :--- |
| `{salutation_name}` | O nome do cliente para uma saudação ("`Dear {salutation_name},`"). Quando a reserva não tem nome, imprime "prezado cliente", para que o cliente nunca leia "Prezado ,". |
| `{contact_name}` / `{customer_name}` | O nome completo do cliente. |
| `{contact_email}` | O endereço de e-mail do cliente. |
| `{booking_id}` | O número da reserva exibido ao cliente (o número do pedido, quando houver). |
| `{vehicle_title}` | O título do veículo alugado. |
| `{pickup_date}` | A data de retirada. |
| `{dropoff_date}` / `{return_date}` | A data de devolução. |
| `{pickup_time}` | O horário de retirada. |
| `{return_time}` / `{dropoff_time}` | O horário de devolução. |
| `{pickup_datetime}` | A data e o horário de retirada juntos, por exemplo "01/07/2099, 10:00". Imprime apenas a data quando nenhum horário está armazenado. |
| `{return_datetime}` / `{dropoff_datetime}` | A data e o horário de devolução juntos; apenas a data quando nenhum horário está armazenado. |
| `{total_price}` | Custo total do aluguel (com símbolo da moeda). |
| `{status}` | O status da reserva. |
| `{site_name}` | O nome do seu site. |
| `{site_url}` | O endereço do seu site. |
| `{my_account_url}` | A página Minha conta do cliente. |

Os e-mails de reembolso também aceitam `{amount}`, `{currency}` e `{reason}`.

:::info Datas e horários
As datas e os horários nos e-mails seguem o formato de data, o formato de hora, o fuso horário e o idioma do seu site (**Configurações > Geral** no WordPress), e os e-mails de reserva padrão imprimem a data com o horário ao lado. O e-mail de lembrete lista tanto a retirada quanto a devolução, e o e-mail de cancelamento também imprime as datas.
:::

---

## 🧪 Testes e pré-visualização

Sempre verifique as alterações nos modelos antes de publicá-las:
1. **Pré-visualização:** use a aba **Pré-visualização do e-mail** na página Modelos de notificação para ver o design no seu navegador.
2. **Enviar e-mail de teste:** envie uma mensagem de teste real para um endereço de e-mail especificado para verificar a compatibilidade com dispositivos móveis.

---

![Configurações > aba Modelos de notificação, editor de modelos](/img/docs/screens/settings-email-templates.webp)

*MHM Rentiva > Configurações > aba Modelos de notificação — tela do editor de modelos*

---

## Nota técnica: registros de e-mail

Quando **Ativar registros de comunicação** está ativado, o plugin registra os e-mails enviados no tipo de post personalizado (CPT) `EmailLog`. Se um cliente disser "Não recebi um e-mail", você pode verificar no painel do WordPress se o e-mail foi enviado consultando esses registros.

```php
// Use the Mailer class for programmatic email sending:
Mailer::send($to, $subject, $template_id, $data);
```

---

### Resumo da seção
- **O uso de SMTP** é fundamental para uma entrega bem-sucedida.
- Os modelos podem ser personalizados com **tags dinâmicas**.
- Todos os envios podem ser acompanhados no registro de e-mails.

### Histórico de alterações
| Data | Versão | Nota |
| :--- | :--- | :--- |
| 03.12.2026 | 6.5.2 | Valores das tags impressos como texto no corpo do e-mail. |
| 18.11.2026 | 6.4.0 | A lista de placeholders agora corresponde ao plugin (`{salutation_name}` e tags de horário e de data e horário adicionadas; `{vehicle_name}` e `{site_title}` removidas: não são suportadas); data e horário seguem o formato do site; nomes das configurações corrigidos. |
| 23.04.2026 | 4.27.2 | Tradução para o inglês adicionada. |
| 18.03.2026 | 4.21.2 | Conteúdo atualizado para o modelo híbrido; notas sobre SMTP adicionadas. |
| 26.02.2026 | 4.21.0 | Versão inicial criada. |
