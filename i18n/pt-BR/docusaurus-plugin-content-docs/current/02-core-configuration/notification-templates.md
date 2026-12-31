---
id: notification-templates
title: "Modelos de notificação"
sidebar_label: "Modelos de notificação"
sidebar_position: 9
slug: /core-configuration/notification-templates
---

![Versão](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Atualizado](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

A aba Modelos de notificação é a central onde você pode personalizar, testar e restaurar todo o conteúdo de e-mail (HTML) enviado a clientes e administradores, incluindo o retorno ao design "Padrão Ouro". Acesse-a em **MHM Rentiva > Configurações > Modelos de notificação**. Se um campo estiver vazio, o sistema usa o layout Padrão Ouro.

---

## 🛠️ Ferramentas de gerenciamento

Dois botões essenciais aparecem no canto superior direito da página:
- **Configurações de e-mail:** oferece acesso rápido a configurações globais, como nome do remetente e cor.
- **Restaurar Padrão Ouro:** usado para corrigir erros nos modelos ou voltar ao design profissional original.

---

## 📂 Categorias de modelos

As notificações são agrupadas em abas:

### 1. Notificações de reserva
Mensagens principais relacionadas ao processo de aluguel do cliente. Cada uma tem sua própria chave **Ativado** (quando aplicável), **Assunto** e **Conteúdo (HTML)**:
- **E-mail de nova reserva:** enviado ao cliente quando uma reserva é criada. O assunto padrão é "Reserva recebida: #…" — a reserva foi recebida, mas ainda não confirmada; a confirmação chega ao cliente pelo e-mail de status quando o pagamento é recebido.
- **E-mail de alteração de status da reserva:** atualizações de status, como Confirmada ou Pendente.
- **E-mail de notificação ao administrador:** o alerta enviado a você quando chega uma nova reserva (você escolhe o endereço do destinatário).
- **E-mail de cancelamento automático:** enviado quando o prazo de pagamento expira.
- **E-mail de cancelamento manual:** enviado quando a equipe cancela uma reserva.
- **E-mail de cancelamento para você:** a cópia de um e-mail de cancelamento que vai para o administrador tem um texto próprio, escrito para você em vez do texto destinado ao cliente.
- **Um aviso por cancelamento** (desde a 6.6.1): quando uma reserva é cancelada pelo fluxo de cancelamento do MHM Rentiva (um cancelamento em Minha conta, a tela de sinal ou a análise de reembolso), você recebe apenas o aviso de cancelamento, e não também o **Alteração de status (administrador)**. Uma alteração de status feita na tela de edição, um cancelamento automático e um pedido do WooCommerce cancelado continuam enviando o **Alteração de status (administrador)**.
- **E-mail de lembrete de retirada:** enviado pouco antes da retirada; informa a retirada e a devolução.
- **E-mail de boas-vindas ao cliente:** enviado após a primeira reserva do cliente.
- **E-mails do pagamento restante:** quatro e-mails ao cliente para o pagamento on-line do valor restante (consulte [Pagamento restante](./payments.md#remaining-payment)). Cada um tem apenas uma chave **Ativado**; o texto deles não é editado aqui.
  - **Lembrete do pagamento restante (cliente):** enviado 24 horas antes do vencimento do pagamento.
  - **Cancelada: pagamento restante não recebido (cliente):** enviado quando um valor restante não pago cancela a reserva.
  - **Reserva alterada: pagamento restante (cliente):** enviado quando uma alteração feita pela sua equipe muda o prazo de pagamento; a reserva não é cancelada automaticamente.
  - **Pagamento recebido após o cancelamento (cliente):** enviado quando um pagamento chega depois que a reserva foi cancelada.
  O próprio link de pagamento é enviado pelo **Link de pagamento do valor restante (cliente)** quando você clica em **Enviar link de pagamento** em uma reserva.
- **E-mails de documentos do aluguel** (desde a 6.6.0): três e-mails ao cliente que levam um documento da reserva, enviados quando você entrega o documento ao locatário pela caixa **Documentos** ou **Entrega e devolução** da reserva (consulte [Documentos do aluguel](../03-features-usage/rental-documents.md)):
  - **Cópia do contrato de aluguel (Cliente):** a cópia do contrato que o locatário aceitou.
  - **Termo de entrega do veículo (Cliente):** o registro do estado do veículo na entrega.
  - **Termo de devolução do veículo (Cliente):** o registro do estado do veículo na devolução.
- **E-mails de solicitação de aluguel** (desde a 6.9.0): três e-mails ao cliente para o [Pagamento na retirada](./payments.md#pay-at-pickup). Eles são listados enquanto esse tipo de pagamento estiver selecionado, e você pode editar o assunto e o texto. Solicitações que estiverem aguardando quando você escolher outro tipo de pagamento continuam recebendo-os.
  - **Solicitação de aluguel recebida (cliente):** enviado no lugar do e-mail de nova reserva quando um cliente envia uma solicitação.
  - **Solicitação de aluguel aprovada (cliente):** enviado quando você aprova a solicitação.
  - **Solicitação de aluguel recusada (cliente):** enviado quando você rejeita a solicitação ou não a responde a tempo.

O assunto e o conteúdo que você vê nesses campos são exatamente o que é enviado. Se você salvou a tela de configurações com um assunto padrão anterior, o novo padrão é exibido e usado; um assunto escrito por você é mantido.

### 2. E-mails de reembolso
Modelos específicos para os processos de reembolso:
- **E-mail de reembolso ao cliente:** o valor reembolsado, o número da reserva e como o dinheiro chega ao cliente.
- **E-mail de reembolso ao administrador:** informações enviadas ao administrador para controle contábil e operacional.

Quando um reembolso é devolvido em mãos (transferência bancária, dinheiro), o cliente recebe o e-mail do MHM Rentiva "o reembolso será entregue a você manualmente" em vez do e-mail do WooCommerce "seu pedido foi reembolsado". Se o e-mail do MHM Rentiva estiver desativado, ou se a reserva não tiver um endereço válido, o e-mail do WooCommerce é enviado como antes. Para um reembolso que o próprio gateway de pagamento devolve, o e-mail do WooCommerce não muda. Quando você confirma a entrega em mãos de um reembolso, o cliente recebe um segundo e-mail: "…seu reembolso foi entregue a você", com a referência da transferência, se você tiver informado uma.

### 3. Notificações de mensagens e de fornecedores (Pro)
> Essas abas aparecem quando o **MHM Rentiva Pro** está ativo.

- **Notificações de mensagens:** alerta de nova mensagem para a equipe, o e-mail de resposta ao cliente e a confirmação automática de recebimento.
- **Notificações de fornecedores:** e-mails do marketplace de fornecedores. A parte **Notificações de reserva** (**Nova reserva (fornecedor)** e **Status da reserva alterado (fornecedor)**) aceita estes marcadores: `{{customer.name}}`, `{{vehicle.title}}`, `{{booking.display_id}}`, `{{booking.pickup_date}}`, `{{booking.return_date}}`, `{{booking.total_price}}`, `{{booking.service_type_label}}` (o tipo de serviço, **Aluguel de carro** ou **Traslado**), `{{booking.payment_status_label}}` e `{{status_change.new_status_label}}`. Um corpo escrito por você não tem tabela de rota do traslado; o modelo padrão mostra uma para traslados.
- Uma alteração de status feita pelo próprio fornecedor não é enviada de volta a ele por e-mail. Uma alteração feita pelo sistema (o cancelamento de uma reserva expirada, uma conclusão) sempre chega ao fornecedor.
- Modelos de **Conta do fornecedor** (edite-os com **Assunto** e **Conteúdo (HTML)**; eles não têm chave **Ativado**): **Fornecedor aprovado**, **Fornecedor rejeitado**, **Fornecedor suspenso**, **Aviso do site** (enviado apenas ao fornecedor, quando o site o adverte), **Status de fornecedor cancelado** (enviado uma vez quando o site cancela o status de fornecedor e bloqueia a conta), **Dados bancários salvos pelo site** (enviado a um fornecedor cujo status foi cancelado sempre que o site salva os dados bancários dele), **Solicitação recebida** e **Nova solicitação (administrador)**.
- **E-mails de traslado (Pro).** Eles são enviados pelo fluxo de traslado. Não têm chave **Ativado** e o texto deles não é editado nesta página: **Sobreposição por atraso de voo (fornecedor)** e **Sobreposição por atraso de voo (administrador)** (um atraso de voo informado avança sobre a próxima reserva do veículo), **Troca de veículo (cliente)** (pergunta ao cliente sobre o veículo substituto), **Troca de veículo (fornecedor e administrador)** (a resposta do cliente ou a confirmação da equipe) e **Ligar para o cliente (fornecedor e administrador)** (faltam menos de duas horas para a entrega e o cliente não concordou).

### 4. Pré-visualização do e-mail
Veja abaixo.

---

## 🔍 Pré-visualização e teste de e-mails

Use a aba **Pré-visualização do e-mail** para verificar o estado atual dos modelos:
- **Pré-visualização ao vivo:** mostra como o e-mail aparecerá na caixa de entrada do cliente.
- **Enviar teste:** selecione um modelo específico e envie um "E-mail de teste" para qualquer endereço para verificar a entrega.

---

## 🎨 Caixas e botões nos modelos

O conteúdo dos modelos pode usar caixas (`div`), links com estilo de botão (a classe `cta-button`) e texto em letras pequenas. Eles mantêm a classe e o estilo no e-mail, então um botão ou uma caixa de informações aparece como foi projetado, e não como um link simples. Scripts, manipuladores de eventos e endereços de scripts continuam sendo removidos. Desenvolvedores podem ampliar o HTML permitido com o filtro `mhmrentiva_email_layout_allowed_html` (consulte [Hooks e filtros](../04-developer/core/hooks-and-filters.md)).

---

## 🏷️ Tags dinâmicas disponíveis (marcadores)

Adicione os seguintes códigos entre colchetes `{}` no conteúdo do modelo para que os dados sejam preenchidos automaticamente. A lista de tags também é exibida acima de cada aba. A lista completa está na página [E-mails e notificações](./emails.md):
- `{booking_id}`: número da reserva.
- `{vehicle_title}`: nome do veículo.
- `{pickup_date}` / `{dropoff_date}`: datas.
- `{pickup_time}` / `{return_time}`: horários.
- `{pickup_datetime}` / `{return_datetime}`: data e horário juntos (apenas a data se nenhum horário estiver armazenado).
- `{total_price}`: valor total.
- `{contact_name}` / `{salutation_name}`: nome do cliente; o segundo é destinado a saudações e exibe "prezado cliente" quando não há nome.
- `{site_name}`: o nome do seu site.
- Somente nos três e-mails de solicitação de aluguel: `{request_reference}` (o número da reserva, com o nome do veículo quando vários foram solicitados juntos), `{request_deadline}` (o horário-limite para responder), `{request_due_label}` e `{request_due}` (o rótulo e o valor a pagar na retirada) e `{request_note_received}`, `{request_note_approved}`, `{request_note_declined}` (uma frase que acompanha o pagamento, por exemplo "Não há nada a pagar agora.").

**Os valores são exibidos como texto.** O que uma tag insere no corpo do e-mail (o nome de um cliente, o título de um veículo, uma mensagem) é exibido como texto, não como HTML, então um link ou marcação digitado em um nome não se torna um link no e-mail. Tags cujo nome termina em `url` (por exemplo, `{my_account_url}`) são tratadas como endereço de link. A linha de assunto não muda. Os corpos de e-mail salvos do MHM Rentiva Pro (e-mails de fornecedor, de mensagem, de repasse e de veículo) funcionam da mesma forma a partir do Pro 6.7.2.

**Prazo da transferência bancária.** Enquanto o cancelamento automático estiver ativado, o e-mail de reserva do cliente para um pedido por transferência bancária termina com o prazo para enviar a transferência. Ele é adicionado após o corpo, então um corpo editado o mantém (consulte [Pagamentos](./payments.md)).

![E-mail de reserva com o prazo da transferência bancária](/img/docs/screens/email-transfer-deadline.webp)

*E-mail de reserva para uma transferência bancária, terminando com "Envie sua transferência até"*

---

## ✉️ Enviar um e-mail a um cliente a partir de uma reserva

Na tela de edição de uma reserva, a caixa **Enviar e-mail ao cliente** permite escolher um tipo — Confirmação de reserva, Lembrete de reserva, Cancelamento de reserva ou Mensagem personalizada. O assunto e o corpo são preenchidos a partir do modelo aqui, e você pode alterá-los antes de enviar. Um modelo sem alterações é enviado exatamente como o e-mail automático; se você alterar o assunto, ele se torna o título do e-mail. Se o envio estiver desativado ou o modo de teste estiver ativado, a caixa avisa você; se o cliente tiver desativado as notificações, uma observação é adicionada. O envio é registrado no histórico da reserva.

---

![Aba Configurações > Modelos de notificação](/img/docs/screens/settings-email-templates.webp)

*Aba Configurações > Modelos de notificação, lista de modelos e ferramenta de pré-visualização*

---

### Resumo da seção
- Comece com um design de e-mail profissional usando o **Padrão Ouro**.
- Personalize as mensagens com **Tags dinâmicas**.
- Use a **Ferramenta de pré-visualização** para corrigir erros antes de publicar.

### Histórico de alterações
| Data | Versão | Observação |
| :--- | :--- | :--- |
| 29.12.2026 | 6.9.0 | Três e-mails de uma solicitação de aluguel e suas tags. |
| 15.12.2026 | 6.6.1 | Um cancelamento pelo fluxo de cancelamento do MHM Rentiva envia ao administrador um aviso em vez de dois. |
| 14.12.2026 | 6.6.0 | Adicionados três e-mails de documentos do aluguel: Cópia do contrato de aluguel, Registro de entrega do veículo e Registro de devolução do veículo (cliente). |
| 03.12.2026 | 6.5.2 / Pro 6.7.2 | Valores das tags exibidos como texto; prazo da transferência bancária no final do e-mail de reserva. |
| 02.12.2026 | 6.5.1 | A cópia do e-mail de cancelamento para o administrador tem um texto próprio. |
| 01.12.2026 | 6.5.0 | Adicionados quatro e-mails do pagamento restante, caixas e botões nos modelos e a lista de marcadores do fornecedor. |
| 18.11.2026 | 6.4.0 | Documentados os tipos de modelo, as tags de data e horário, `{salutation_name}`, o assunto "Reserva recebida" da nova reserva, os e-mails de reembolso para reembolsos entregues em mãos e a caixa "Enviar e-mail ao cliente". |
| 23.04.2026 | 4.27.2 | Tradução para o inglês adicionada. |
| 19.03.2026 | 4.21.2 | Documentação dos Modelos de notificação criada com 4 abas e detalhes da ferramenta de pré-visualização. |
