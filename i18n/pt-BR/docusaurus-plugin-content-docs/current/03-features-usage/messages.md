---
id: messages
title: "Sistema de mensagens"
sidebar_position: 12
slug: /features-usage/messages
---
![Versão](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Atualizado](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Recurso Pro
Esta página documenta um recurso do complemento **MHM Rentiva Pro**. Ele não faz parte da edição gratuita
Lite no WordPress.org e exige o Pro instalado junto com o Lite, além de uma licença válida.
Consulte [Edições — Lite vs Pro](/docs/) para ver a divisão completa, ou adquira o Pro em [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

As mensagens são as conversas entre seus clientes, seus fornecedores e você. Um cliente escreve em **Minha conta > Mensagens**, um fornecedor na aba **Mensagens** do painel do fornecedor, e você lê e responde tudo em **MHM Rentiva > Mensagens**. Um número no item de menu mostra quantas conversas não foram lidas.

:::note Mensagens do formulário de contato
As mensagens que os visitantes enviam pelo [formulário de contato](./shortcodes/contact.md) do site ficam em outra lista: **MHM Rentiva > Mensagens de contato**. Lá, a reserva selecionada aparece na mensagem, o filtro de tipo corresponde aos tipos do formulário, e é lá que ficam a proteção contra spam do formulário e o filtro **Spam**. Esta página trata das conversas de clientes e fornecedores conectados.
:::

---

## Quem recebe a pergunta de um cliente {#who-gets-a-customers-question}

O cliente nunca escolhe a pessoa para quem vai escrever. O site decide:

- Uma pergunta sobre **o veículo de um fornecedor** ou **o perfil de um fornecedor** vai para esse fornecedor. Você continua vendo a conversa e pode escrever nela.
- Uma pergunta sobre **um veículo próprio do site** e uma **pergunta geral** chegam até você.
- Uma pergunta sobre uma **reserva** vai para o fornecedor do veículo reservado, ou para você quando o veículo é do próprio site.

Você pode, em vez disso, receber todas as perguntas: abra **MHM Rentiva > Mensagens**, escolha **Configurações de mensagens** e, na aba **Perguntas de clientes**, selecione **À administração do site**. Consulte [Configurações de mensagens](../02-core-configuration/message-settings.md#customer-questions). Sem o marketplace de fornecedores, todas as perguntas chegam até você.

Quando um site que já usava mensagens é atualizado, um aviso informa uma única vez que as perguntas de clientes agora vão para o fornecedor; **Configurar** abre a configuração e **Dispensar** fecha o aviso.

---

## A tela Mensagens

No topo, três números mostram **Aguardando resposta**, **Não lidas** e **Total de conversas**. Abaixo deles, a lista pode ser filtrada de duas formas.

**Caixas** (exibidas enquanto o marketplace de fornecedores está ativo) organizam as conversas de acordo com o interlocutor:

| Caixa | O que contém |
| :--- | :--- |
| **Todos** | Todas as conversas. |
| **Veículos próprios** | Perguntas sobre seus próprios veículos e reservas. |
| **Perguntas gerais** | Perguntas que não são sobre um veículo. |
| **Conversas de fornecedores** | Conversas entre um cliente e um fornecedor. |
| **Denunciadas** | Conversas que um cliente ou um fornecedor denunciou a você. |
| **Sem resposta há 24 horas** | Conversas de fornecedores que ninguém respondeu em 24 horas. |

Uma linha acima da lista informa para onde as perguntas de clientes vão agora, com um link **Alterar** para a configuração.

As **abas de status** (**Todos**, **Pendente**, **Respondida**, **Fechado**) filtram ainda mais a lista, e a caixa de pesquisa e os filtros de categoria e prioridade funcionam em conjunto com ambos. As colunas são **Assunto**, **Cliente**, uma coluna que depende da caixa (para quem foi enviada, o veículo, a reserva, a categoria ou o fornecedor), **Status**, **Prioridade** e **Última atividade**. Marque várias linhas para alterar o status delas de uma vez ou movê-las para a lixeira com **Ações em massa**.

Em uma tela com 782 px de largura ou menos, cada linha vira um cartão.

---

## Ler e responder a uma conversa

Abra uma conversa para ver todo o histórico, os dados do cliente e a reserva relacionada. Na parte de baixo, você escreve sua resposta; **Responder e encerrar** responde e encerra em uma única etapa. Na coluna lateral, você pode alterar o **Status**, a **Prioridade** e a **Categoria**; as alterações são salvas imediatamente. Uma conversa fechada pode ser aberta novamente com **Reabrir conversa**.

O que você escreve em uma conversa de fornecedor é visto pelos dois lados.

### Sobre uma conversa de fornecedor

Uma conversa entre um cliente e um fornecedor tem uma caixa **Sobre esta conversa** que identifica o cliente, o fornecedor, o veículo e a reserva.

- **Os dados de contato ficam ocultos.** Até que o cliente tenha uma reserva confirmada, em andamento ou concluída com esse fornecedor, números de telefone, endereços de e-mail e links são removidos das mensagens para o outro lado. Você sempre vê o original: **Mostrar o que foi ocultado** destaca o que foi removido, e o assunto é exibido como foi escrito.
- **Denúncias.** Qualquer um dos lados pode denunciar uma conversa a você. A caixa mostra o que cada lado denunciou; **Encerrar a denúncia** indica que você já a analisou. A conversa em si permanece como está.

### Avisar um fornecedor

Se um fornecedor violar as regras em uma conversa, escolha **Avisar o fornecedor** na mesma caixa. Uma janela pede uma **Justificativa** (desviar o cliente para fora do site, compartilhar dados de contato, linguagem grosseira ou desrespeitosa, informações enganosas ou outro) e uma **Nota para o fornecedor** de até 500 caracteres, e informa quantos avisos o fornecedor já tem e a partir de qual número a suspensão do fornecedor é sugerida. Você pode encerrar a denúncia do cliente na mesma etapa. Somente o fornecedor vê o aviso, no painel do fornecedor e por e-mail; o cliente não. O botão fica desativado para um fornecedor que não está ativo.

Avisos, a pontuação de confiança e a suspensão de fornecedores são abordados em [Gerenciamento de fornecedores](../05-vendor/vendor-management.md).

---

## O lembrete de 24 horas

Quando a mensagem de um cliente a um fornecedor fica sem resposta por 24 horas, o site envia um e-mail sobre essa conversa ao fornecedor (se ainda for possível escrever para ele) e outro para você. A espera termina com qualquer resposta, inclusive a sua, ou quando a conversa é encerrada. Essas mesmas conversas aparecem na caixa **Sem resposta há 24 horas**.

---

## Conversas sobre uma reserva e o período de retenção que você definiu {#retention}

A partir do MHM Rentiva Pro 6.8.0 (requer MHM Rentiva 6.6.0 ou mais recente). Se você definir um período de retenção para os documentos de reserva (consulte [Configurações de reserva](../02-core-configuration/booking-settings.md) e [Documentos de aluguel](./rental-documents.md)), uma reserva mantida durante esse período também mantém suas conversas. Uma conversa é considerada vinculada à reserva quando a primeira mensagem ou qualquer resposta trata dessa reserva.

- **Exclusão de dados pessoais.** A conversa não é excluída. O resultado da exclusão informa "N conversas são mantidas até o fim do período de retenção da sua reserva." Isso não é uma falha, portanto não há nada a executar novamente daqui a quinze minutos. Quando o período termina, ou um administrador remove o bloqueio da reserva, uma nova solicitação de exclusão apaga a conversa.
- **Se não for possível verificar a reserva** (por exemplo, se a reserva não pôde ser lida naquele momento), a conversa também não é excluída, e o resultado indica o motivo "não foi possível verificar a sua reserva". Execute a exclusão novamente mais tarde.
- **Esvaziamento automático da lixeira do WordPress.** Uma conversa (ou uma de suas respostas) na lixeira permanece lá enquanto sua reserva é mantida, em vez de ser excluída após 30 dias. Ela é excluída quando o período termina ou o bloqueio é removido.
- **Excluir permanentemente.** Excluir uma conversa manualmente com **Excluir permanentemente** é uma ação deliberada e não é bloqueada.
- **Com uma versão mais antiga do MHM Rentiva** (anterior à 6.6.0), não há bloqueio de retenção, então as conversas são excluídas como antes.

---

## O que clientes e fornecedores veem

- **Clientes:** **Minha conta > Mensagens** mostra a lista de conversas e a conversa aberta lado a lado (uma de cada vez no celular), um botão **Nova mensagem** e os filtros **Todos**, **Fornecedores** e **Administração do site**. Dentro de uma conversa, o cliente pode responder, usar **Denunciar à administração** e encerrar a conversa. Consulte [Mensagens da conta](./shortcodes/messages.md).
- **Fornecedores:** o painel do fornecedor tem uma aba **Mensagens** com os filtros **Aguardando resposta**, **Todos** e **Administração do site**, e um botão **Escrever à administração**. Depois de pelo menos três respostas, ele mostra a rapidez com que o fornecedor costuma responder.
- **Perguntar sobre este veículo:** abaixo da caixa de reserva da página de um veículo, uma linha informa quem responde (o nome do fornecedor, a avaliação e o tempo habitual de resposta, ou "A administração do site responde") e **Perguntar sobre este veículo** abre o formulário de pergunta em Minha conta. Um visitante que não está conectado é convidado a fazer login e retorna ao formulário. Se o cliente já tiver uma conversa aberta sobre esse veículo, ela é aberta em vez de um novo formulário.

### Limites

| Regra | Valor |
| :--- | :--- |
| Novas conversas por cliente | 5 por hora |
| Mensagens por cliente (incluindo respostas) | 30 por hora |
| Tamanho de uma mensagem | 2.000 caracteres |
| Tamanho de uma denúncia | 500 caracteres |

Uma segunda pergunta sobre o mesmo veículo ou a mesma reserva é adicionada à conversa aberta. As respostas de um fornecedor não contam para o limite.

---

## E-mails

- Uma nova mensagem em uma conversa é enviada por e-mail ao outro lado, o fornecedor ou o cliente. Um único e-mail é enviado até que esse lado leia a conversa ou passe um dia. O e-mail traz o texto, mas nenhum endereço, e a resposta é escrita no site, não respondendo ao e-mail.
- Cada denúncia é enviada a você.
- O lembrete de 24 horas vai para o fornecedor e para você.

Você pode editar o texto desses e-mails em **MHM Rentiva > Configurações > Modelos de notificação**; consulte [Modelos de notificação](../02-core-configuration/notification-templates.md).

---

### Resumo da seção
- Clientes e fornecedores escrevem em Minha conta e no painel do fornecedor; você lê tudo em **MHM Rentiva > Mensagens**.
- Escolha para onde vão as perguntas de clientes em **Configurações de mensagens > Perguntas de clientes**.
- Os dados de contato ficam ocultos até que uma reserva seja confirmada; você pode avisar um fornecedor a partir da conversa.
- Um cliente pode abrir 5 novas conversas e enviar 30 mensagens por hora.
- Uma conversa sobre uma reserva mantida durante o período de retenção que você definiu é mantida junto com ela, inclusive na exclusão de dados pessoais e na lixeira (Pro 6.8.0).

### Registro de alterações
| Data | Versão | Observação |
| :--- | :--- | :--- |
| 14.12.2026 | Pro 6.8.0 | Conversas sobre uma reserva mantida durante o período de retenção que você definiu são mantidas na exclusão de dados pessoais e no esvaziamento automático da lixeira. |
| 01.12.2026 | Pro 6.7.0 | Telas de mensagens para clientes e fornecedores, seis caixas no painel administrativo, encaminhamento de perguntas, denúncias, avisos, limites e lembrete de 24 horas. |
| 11.05.2026 | 4.48.0 | Layout empilhado para celular na tabela de mensagens (≤782px). |
| 11.05.2026 | 4.40.0 | Migração completa da tela Mensagens para React SPA. |
| 23.04.2026 | 4.27.2 | Documentação sincronizada com a versão atual do plugin. |
| 19.03.2026 | 4.21.2 | Documentação de mensagens atualizada com o fluxo de resposta e os recursos de vinculação a reservas, conforme a interface real. |
| 26.02.2026 | 4.21.0 | Versão inicial criada. |
