---
id: booking-settings
title: "Gerenciamento de reservas (Configurações)"
sidebar_label: "Gerenciamento de reservas"
sidebar_position: 3
slug: /core-configuration/booking-settings
---

![Versão](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Atualizado](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

A aba Gerenciamento de reservas é onde você configura as regras de tempo do processo de aluguel, os mecanismos de cancelamento automático e as preferências de notificação por e-mail. Acesse-a em **MHM Rentiva > Configurações > Gerenciamento de reservas**.

---

## 📋 Configurações básicas de reserva

- **Dias de aluguel padrão:** A duração de aluguel padrão pré-selecionada no formulário de reserva do frontend antes de uma data ser escolhida (por exemplo, 1 dia). A barra de pesquisa também abre com esse valor (nunca abaixo do aluguel mínimo); antes ela abria com 3 dias fixos. O cartão de reserva da página do veículo segue o mesmo valor. O valor fica dentro dos dias de aluguel mínimo e máximo.

---

## ⏳ Configurações de gerenciamento de tempo

O ciclo de vida e os prazos operacionais de antecedência das reservas são gerenciados aqui.

- **Prazo para cancelamento (horas):** Define com quantas horas de antecedência em relação ao início da reserva o cliente mantém o direito de cancelar (por exemplo, 24 horas).
- **Prazo para pagamento (minutos):** O tempo permitido para concluir o pagamento após a criação de uma reserva, contado a partir do momento em que a reserva é feita. No mínimo 5 minutos. Para impedir que reservas sejam canceladas por atraso no pagamento, desative **Ativar cancelamento automático** em vez de informar um número.
- **Prazo para pagamento por transferência bancária (minutos):** O tempo dado a um cliente que paga por transferência bancária para que o pagamento seja confirmado (de 5 a 10080 minutos). Se ficar vazio, segue o prazo para pagamento. O veículo fica reservado durante esse tempo, e a reserva é cancelada automaticamente se o pagamento não for confirmado (enquanto o cancelamento automático estiver ativo). Se você confirma transferências durante o horário comercial, aumente esse tempo (por exemplo, 1440 = 24 horas), caso contrário os pagamentos que chegam à noite serão cancelados; uma janela mais longa também significa que alguém que não paga pode segurar o veículo por mais tempo. Desde a 6.6.0. Veja [Pagamentos](./payments.md).
    - Desde a 6.10.0, uma **primeira instalação** começa com 1440 minutos (24 horas). Um site que já usa o MHM Rentiva mantém o próprio valor; enquanto ele for menor que um dia, o painel pergunta uma vez, com os botões **Dar 24 horas às transferências** e **Manter … minutos**.
    - Quando a retirada chega antes, o tempo termina na retirada.
- **Ativar cancelamento automático:** Move automaticamente para o status "Cancelado" as reservas cujo prazo de pagamento expirou. Enquanto estiver ativo, um cliente que paga por transferência bancária vê o horário limite para enviar a transferência (horário da reserva mais o **Prazo para pagamento (minutos)**) na página de agradecimento e no final do e-mail da reserva. Veja [Pagamentos](./payments.md).
- **Pagamento restante:** Como o restante de uma reserva com sinal é cobrado. **Na retirada** (padrão) funciona como antes. **Online, até o fim do prazo de cancelamento gratuito** faz o cliente pagar o restante por meio de um link de pagamento antes do fim do cancelamento gratuito; uma reserva ainda não paga nesse prazo é cancelada e o sinal não é reembolsado. Ao salvar a configuração como Online, é exibido um aviso que explica o que muda. As reservas já existentes mantêm as condições sob as quais foram feitas. Veja [Pagamento restante](./payments.md#remaining-payment).
- **Tempo de intervalo (minutos):** Um intervalo de "preparação e limpeza" inserido entre duas reservas. Durante esse período, o veículo aparece como ocupado no calendário.

---

![Configurações > aba Gerenciamento de reservas](/img/docs/screens/settings-booking.webp)

*Configurações > aba Gerenciamento de reservas, prazos e o campo Pagamento restante definido como Online*

---

## 🔔 Configurações de notificação

Controla as notificações automáticas por e-mail enviadas em etapas críticas do processo.

- **Enviar e-mails de confirmação:** Envia ao cliente uma notificação automática quando uma reserva é confirmada.
- **Enviar e-mails de lembrete:** Envia ao cliente um e-mail de lembrete antes do horário de início da reserva.
- **Notificações do administrador:** Envia ao administrador do site uma notificação por e-mail quando uma nova reserva é criada.
- **Enviar e-mail de cancelamento automático:** Notifica o cliente quando uma reserva é cancelada automaticamente por expiração do prazo de pagamento.

Os quatro e-mails do fluxo de pagamento restante online têm suas próprias chaves **Ativado** na página [Modelos de notificação](./notification-templates.md).

---

## 📜 Contrato de aluguel

Um contrato que o cliente lê e aceita no formulário de reserva antes de reservar.

- **Exigir contrato de aluguel:** Quando ativado, os clientes precisam aceitar o contrato antes de reservar. O horário e a versão do texto aceito são salvos com a reserva. Desativado por padrão, para que um site que for atualizado mantenha seu formulário de reserva como estava.
- **Texto do contrato:** Deixe vazio para usar o modelo integrado (sete seções, traduzido para sites em turco). O modelo é um ponto de partida, não uma orientação jurídica: revise-o e adapte-o ao seu negócio e à legislação local. Formatação: `# Heading`, `**bold**`, `- list item`, linha `---`.

O que acontece quando está ativado:

- O formulário de reserva mostra uma caixa rolável **Contrato de aluguel** abaixo dos serviços adicionais, com uma caixa de seleção "Li e aceito o contrato de aluguel.". Uma reserva sem a marcação é recusada, no navegador e no servidor. Veja [Formulário de reserva](../03-features-usage/shortcodes/booking-form.md).
- Se você alterar o texto, um cliente cuja página estava aberta ou em cache antes da alteração é solicitado a recarregar a página e revisar o novo texto.
- Na tela de edição da reserva, a caixa **Conta do cliente** mostra "Contrato de aluguel: Aceito" com a data e a versão. Uma reserva que você inseriu manualmente mostra "Sem aceite (reserva do administrador)".
- O aceite é incluído na exportação de dados pessoais (como "Contrato de aluguel aceito").
- O contrato não é mostrado para reservas de traslado.
- Desde a 6.6.0, o texto aceito pelo cliente é selado como documento quando a reserva é feita, para que você possa depois entregar ao locatário uma cópia exata. Se a selagem falhar, a reserva e seu pagamento ainda são concluídos, e a caixa **Documentos** da reserva oferece um botão para selá-lo posteriormente. Veja [Documentos de aluguel](../03-features-usage/rental-documents.md).

---

## 🧾 Aviso de pagamento antecipado {#-prepayment-notice}

![Configurações > Gerenciamento de reservas: Aviso de pagamento antecipado](/img/docs/screens/settings-prepayment-notice.webp)

Informa ao cliente, antes de fazer uma reserva, o valor que ele concorda em pagar antecipadamente. Cada confirmação é salva com a reserva. Desativado por padrão, para que um site que for atualizado mantenha seu checkout como estava. Desde a 6.6.0.

- **Mostrar o aviso de pagamento antecipado:** Mostra o aviso acima do botão que confirma a reserva no checkout e na página de pagamento quando uma reserva é paga posteriormente. Ele não é mostrado quando o valor restante é pago.
- **Como é confirmado:** **Mostrado como texto** (o cliente apenas o lê) ou **O cliente marca uma caixa** (uma reserva não pode ser feita até que a caixa seja marcada).
- **Texto do aviso:** Deixe vazio para usar a frase padrão. `{prepayment_amount}` é substituído pelo valor devido quando a reserva é feita (o sinal, quando um sinal é cobrado).

Cada exibição é salva com a reserva: onde foi mostrada, o texto, o valor, a confirmação e se a página realmente exibiu o aviso. Se o seu tema remover o aviso da página de checkout ou de pagamento, o registro indicará "não verificado". Veja [Pagamentos](./payments.md) e a caixa **Documentos** na reserva em [Documentos de aluguel](../03-features-usage/rental-documents.md).

---

## 🏢 Dados da empresa e registros de reservas

![Configurações > Gerenciamento de reservas: Dados da empresa e registros de reservas](/img/docs/screens/settings-business-details.webp)

A empresa de aluguel tal como os documentos da reserva a identificam, e por quanto tempo esses documentos são mantidos. Desde a 6.6.0. Tudo aqui começa vazio ou desativado, então a atualização não muda nada até que você preencha os dados.

- **Razão social:** O nome registrado da empresa que aluga os veículos.
- **Endereço da empresa:** São permitidas várias linhas.
- **Número fiscal**, **Número de registro comercial**, **Telefone da empresa**, **E-mail da empresa**.
- **Contato para panes e acidentes:** Para quem o locatário liga após uma pane ou um acidente, por exemplo, um número de telefone disponível a qualquer hora.
- **Guardar documentos de reserva (anos):** De 0 a 10. O padrão, **0**, desativa o bloqueio de retenção. Acima de 0, uma reserva que possui documentos não pode ser excluída nem anonimizada por esse número de anos. Diminuir o número não encurta a data já definida para documentos existentes. O funcionamento do bloqueio, e como um administrador pode removê-lo, está descrito em [Documentos de aluguel](../03-features-usage/rental-documents.md).
- **Perfil de país:** Aparece apenas quando um plugin registra um perfil. Ele adiciona os campos de documento de um país e mostra as configurações que sugere; nada muda até que você as aplique. Se o plugin de um perfil que você selecionou for desativado, a escolha permanece e indica "(plugin não ativo)".

---

## 💡 Notas técnicas

:::important Dependência do cron
Os recursos "Cancelamento automático" e "E-mails de lembrete" exigem que o sistema de cron do WordPress esteja ativo. Você pode monitorar essas tarefas na aba **Configurações > Monitor de tarefas cron**.
:::

---

### Resumo da seção
- Use o **Gerenciamento de tempo** para deixar claras as regras de pagamento e cancelamento.
- Use o **Tempo de intervalo** para reservar tempo para a preparação operacional.
- Use as **Notificações automáticas** para automatizar a comunicação entre clientes e administradores.

### Registro de alterações
| Data | Versão | Observação |
| :--- | :--- | :--- |
| 02.01.2027 | 6.10.0 | As transferências bancárias têm 24 horas em uma primeira instalação; o prazo termina no máximo na retirada. |
| 14.12.2026 | 6.6.0 | Adicionados o aviso de pagamento antecipado, Dados da empresa e registros de reservas (com o período de retenção) e a Janela de pagamento por transferência bancária; o contrato aceito é selado; o prazo para pagamento não aceita mais 0. |
| 03.12.2026 | 6.5.2 | Dias de aluguel padrão fica dentro do mínimo e do máximo; clientes que pagam por transferência bancária veem o horário limite para pagar enquanto o cancelamento automático está ativo. |
| 02.12.2026 | 6.5.1 | Dias de aluguel padrão também define a barra de pesquisa e o cartão de reserva da página do veículo. |
| 01.12.2026 | 6.5.0 | Adicionada a configuração Pagamento restante. |
| 18.11.2026 | 6.4.0 | Adicionada a seção Contrato de aluguel. |
| 23.04.2026 | 4.27.2 | Adicionada a tradução para o inglês. |
| 19.03.2026 | 4.21.2 | Documentação de Gerenciamento de reservas atualizada com base na captura de tela do painel e na análise do código. |
