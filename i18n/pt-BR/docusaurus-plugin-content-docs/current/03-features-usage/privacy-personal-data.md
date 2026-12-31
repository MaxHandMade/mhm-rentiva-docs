---
id: privacy-personal-data
title: "Privacidade e dados pessoais"
sidebar_label: "Privacidade e dados pessoais"
sidebar_position: 17
slug: /features-usage/privacy-personal-data
---

![Versão](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-usage_guide-0f766e?style=flat-square) ![Atualizado](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

O MHM Rentiva se integra às ferramentas de dados pessoais do próprio WordPress. Quando um cliente pergunta quais dados você tem sobre ele, ou pede que você os apague, você atende à solicitação em **Ferramentas > Exportar dados pessoais** e **Ferramentas > Apagar dados pessoais**, e o MHM Rentiva adiciona os dados dele às duas. Ele também adiciona uma seção pronta ao guia da sua política de privacidade.

> As partes marcadas com **(Pro)** exigem o **MHM Rentiva Pro**. Elas continuam funcionando depois que uma licença expira, porque os dados e os direitos do cliente sobre eles permanecem.

---

## Exportar dados pessoais

Informe o endereço de e-mail do cliente; a exportação reúne o seguinte (as ferramentas do próprio WordPress exportam a conta do WordPress, e as do WooCommerce, os campos de cobrança). As conversas de mensagens não fazem parte do arquivo de conteúdo de **Ferramentas > Exportar**; elas são exportadas somente aqui:

| Grupo | O que está incluído |
| :--- | :--- |
| **Reservas do MHM Rentiva** | Todas as reservas da pessoa, incluindo reservas de visitantes (associadas pelo endereço de e-mail): número, status, veículo, datas de retirada e devolução, nome, e-mail, telefone, observações, total, status do pagamento, detalhes de cancelamento e reembolso, link e observação do comprovante de pagamento, a linha **Contrato de aluguel aceito** (data e versão do texto) e as notas de histórico da reserva, incluindo as notas da equipe. Quem a cancelou e o registro interno de ações ficam de fora. |
| **Mensagens de contato do MHM Rentiva** | Data, tipo, nome, e-mail, telefone, empresa, mensagem, consentimento, endereço IP, navegador e nome do anexo. |
| **Documentos de reserva do MHM Rentiva** | Cada documento das reservas da pessoa em uma linha própria, por exemplo "Documento de reserva: Registro de entrega do veículo (versão 1)": quando foi selado, sua impressão digital (sha256) e seu conteúdo, e uma linha de entrega para cada forma como foi fornecido (enviado por e-mail, entregue em papel, não pôde ser enviado ou enviado em modo de teste; o endereço de teste não é registrado). Se a reserva foi desbloqueada, a data e o motivo do desbloqueio são incluídos. "Guardado até" aparece somente enquanto a reserva é guardada; uma reserva desbloqueada não mostra essa data. A equipe que emitiu ou entregou um documento e os motoristas adicionais não são exportados. |
| **Registro de e-mails do MHM Rentiva** | Data e assunto dos e-mails enviados. |
| **Detalhes da conta do MHM Rentiva** | Telefone, endereço, veículos favoritos, veículos para comparar, último login e atividade, e as escolhas de notificação (e-mail de boas-vindas, notificações de reserva, e-mails de marketing). |
| **Mensagens do MHM Rentiva Pro (Pro)** | As conversas de mensagens da pessoa: assunto, número da reserva e cada mensagem, com quem a escreveu (a pessoa, o fornecedor ou o site), e a denúncia da pessoa ao site, se houver. Uma conversa é encontrada pelo endereço da conta e também pelo último endereço de uma conta que já foi excluída. |
| **Mensagens do MHM Rentiva Pro para clientes (Pro)** | O que um fornecedor escreveu aos clientes, com a data, e as denúncias do próprio fornecedor ao site. |
| **Dados de fornecedor do MHM Rentiva Pro (Pro)** | Perfil do fornecedor, todas as candidaturas, todos os repasses (incluindo os rejeitados, com seu status) e os relatórios, página por página. A conta bancária (IBAN) aparece **somente com os 4 últimos dígitos**. |
| **Advertências e banimento de fornecedor do MHM Rentiva Pro (Pro)** | As advertências do site a um fornecedor (motivo, observação, data, a conversa de origem, quando o fornecedor a leu e quando foi retirada) e o registro de banimento, se o fornecedor foi cancelado e impedido (data, motivo). Depois que um banimento é suspenso, o registro é encontrado pelo endereço e não mostra mais o endereço em texto simples. |
| **Registros de consentimento do MHM Rentiva Pro (Pro)** | Quando o consentimento de privacidade foi dado ou retirado. |

---

## Apagar dados pessoais

A remoção segue estas regras:

- **Reservas:** reservas concluídas, canceladas, reembolsadas e de não comparecimento são **anonimizadas**: nome, dados de contato e observações são removidos; a data, o veículo e o valor permanecem para a sua contabilidade, e a cópia na linha do pedido do WooCommerce vinculado também é anonimizada. Os documentos e os registros de entrega da reserva são removidos junto com ela. Reservas pendentes, confirmadas ou em andamento são **mantidas** e listadas no resultado, porque um aluguel em andamento ainda precisa de alguém a quem contatar. Execute a remoção novamente quando elas terminarem.
- **Reservas sob o bloqueio de retenção:** uma reserva mantida integralmente pelo período de retenção que você definiu (consulte [Documentos de aluguel](./rental-documents.md)) não é anonimizada. O resultado diz "A reserva #N é mantida integralmente até o fim do período de retenção que você definiu (data). Solicite novamente após essa data para que ela seja anonimizada." e a solicitação é encerrada. Após essa data, ou depois que um administrador suspender o bloqueio, uma nova solicitação a anonimiza. Os documentos são registros selados, então a remoção nunca edita um documento; ela apenas os remove junto com uma reserva anonimizada. Se uma reserva não puder ser totalmente anonimizada, o resultado informa isso; execute novamente em 15 minutos.
- **Mensagens de contato, registro de e-mails e registro do aplicativo:** excluídos. As entradas do registro de e-mails de uma reserva mantida também são **mantidas**, e o resultado diz "N entradas do registro de e-mails são mantidas até o fim do período de retenção da reserva correspondente." Isso abrange os e-mails de documentos e os e-mails comuns de confirmação e de status.
- **Processamento agendado:** se a reserva estiver sendo processada quando a solicitação chegar (por exemplo, um documento está sendo enviado), a reserva aguarda cerca de dois minutos e a remoção é executada novamente; o resultado indica que você deve tentar de novo.
- **Detalhes da conta:** os detalhes da conta do MHM Rentiva são excluídos. A conta de usuário do WordPress **não** é excluída; exclua-a em **Usuários**, se necessário. Se o cliente tinha **desativado** uma notificação por e-mail, essa escolha é mantida para que a conta excluída não volte a receber e-mails.
- **Pedidos vinculados do WooCommerce** mantêm seus dados de cobrança de acordo com a sua configuração de privacidade do WooCommerce.
- **Mensagens (Pro):** as conversas da pessoa são excluídas por completo, incluindo as suas respostas. Uma conversa com uma denúncia aberta permanece até que você feche a denúncia, e o resultado informa isso. Uma conversa cuja primeira mensagem ou qualquer resposta pertença a uma reserva mantida pelo período de retenção que você definiu **não** é excluída: o resultado diz "N conversas de mensagens são mantidas até o fim do período de retenção da reserva correspondente." (isso não é uma falha). Quando o período terminar, ou o bloqueio for suspenso, uma nova solicitação a exclui. Se não for possível verificar a reserva, a conversa também não é excluída e o resultado diz "não foi possível verificar a sua reserva".
- **Esvaziamento automático da lixeira (Pro):** uma conversa de mensagens na lixeira que pertença a uma reserva mantida não é excluída pelo esvaziamento automático da lixeira do WordPress (30 dias); ela permanece na lixeira até o fim do bloqueio. Excluí-la manualmente com **Excluir permanentemente** é uma ação deliberada e não é bloqueada.
- **Limpeza automática de contas (Pro):** a limpeza de contas de clientes inativas mantém um cliente cuja reserva esteja sob o período de retenção que você definiu (incluindo reservas na lixeira) ou cujas reservas não possam ser lidas. Ela não exclui nem anonimiza essa conta, mesmo quando a anonimização está ativada.
- **Mensagens para clientes (Pro):** as conversas de um fornecedor permanecem com os clientes, fechadas, sem o nome e os dados de contato do fornecedor.
- **Dados de fornecedor (Pro):** candidaturas, repasses, o livro-razão e os relatórios são **mantidos** para retenção legal, e o resultado informa isso.
- **Advertências e banimento de fornecedor (Pro):** as advertências são excluídas e a pontuação de confiança do fornecedor é recalculada. O registro de banimento é **mantido** para evitar abusos, de modo que um endereço impedido não possa se candidatar novamente, e o resultado informa isso. Se as advertências não puderem ser apagadas naquele momento, o resultado pede que você execute a remoção novamente.
- **Registros de consentimento (Pro):** apagados. O resultado também lembra que as cópias nos caches de relatórios são atualizadas em até 24 horas.

- **O que a anonimização de uma conta faz (Pro 6.8.1):** a limpeza automática de contas substitui o login por `anonymous_<id>`, o e-mail por `anonymous_<id>@anonymized.invalid` e o nome de exibição por "Usuário anônimo". Ela limpa o perfil (nome e sobrenome, apelido, descrição, site), o telefone e o endereço do MHM Rentiva, os campos de cobrança e entrega do WooCommerce e os cartões de pagamento salvos, as senhas de aplicativo, as sessões e o carrinho persistente, e altera a senha. Nenhuma mensagem de "seu e-mail foi alterado" é enviada ao endereço antigo. Uma escolha de "não me envie e-mails" é mantida. Em multisite, somente uma conta que pertença exclusivamente a este site e que não seja de superadministrador é anonimizada.
- **Quando uma etapa falha:** se o WordPress recusar a atualização ou uma etapa não for concluída, a conta não é marcada como anonimizada, o registro de erros diz "User anonymization failed" e a próxima limpeza tenta novamente.
- **Fornecedores:** uma conta de fornecedor suspensa ou banida (mesmo que sua função tenha voltado a ser cliente) não é excluída nem anonimizada pela limpeza; o registro do fornecedor está sob retenção legal.
- **Contas mantidas no registro:** uma conta mantida para retenção legal é registrada no nível de registro padrão ("User retained…", uma vez por dia por usuário).

---

## Texto do guia da política

Em **Configurações > Privacidade** (o guia da política), o MHM Rentiva adiciona duas sugestões que você copia para a sua própria política de privacidade. Mantenha o que se aplica ao seu site e ajuste os períodos de retenção:

- **MHM Rentiva:** seções para **Reservas**, **Formulário de contato**, **E-mails e registros** e **Sua conta**, além de um lembrete de que os backups do banco de dados feitos com as ferramentas de banco de dados do MHM Rentiva contêm esses dados e não são alterados por uma solicitação de remoção: exclua os backups antigos você mesmo.
- **Parágrafo de retenção:** enquanto **Guardar documentos de reserva (anos)** for maior que 0, a seção **Reservas** adiciona um parágrafo: uma reserva que foi realizada é mantida integralmente até o fim do período de retenção, e uma solicitação de remoção feita antes disso é encerrada com a reserva marcada como retida; solicite novamente após o período.
- **MHM Rentiva Pro (Pro):** seções para **Mensagens** (incluindo que um fornecedor vê o primeiro nome e a inicial do cliente, e que os dados de contato ficam ocultos até que uma reserva seja confirmada), **Fornecedores** (incluindo as advertências e o registro de banimento) e **Consentimento**, além de um lembrete de que os caches de relatórios guardam cópias de nomes e endereços de e-mail de clientes por até 24 horas, de que os arquivos CSV de relatórios salvos em `uploads/mhm-rentiva-exports/` não são excluídos automaticamente (exclua-os quando não precisar mais deles) e de que o registro de auditoria do administrador, que registra qual membro da equipe visualizou dados bancários ou de documentos, é mantido.

---

## Controles de privacidade em Minha conta (Pro)

Os clientes veem estes itens em **Minha conta**:

- **Cartão de consentimento de privacidade:** enquanto o cliente não tiver dado consentimento, um cartão com **Aceitar** e **Recusar** aparece no topo do painel de Minha conta, dentro da página. Ele não é mais uma janela pop-up sobre outras páginas.
- Seção **Controles de privacidade**: **Solicitar exportação de dados**, **Solicitar remoção de dados** e, somente depois que o cliente tiver dado consentimento, **Retirar consentimento**.

**Solicitar exportação de dados** e **Solicitar remoção de dados** abrem uma solicitação padrão do WordPress que o cliente confirma por e-mail (um novo e-mail de confirmação pode ser enviado a cada 10 minutos). Depois de confirmada, você processa a solicitação nas telas de **Ferramentas** acima. O consentimento mostrado no cartão é a mesma resposta que a verificação de consentimento do formulário de reserva lê.

:::info Alterado na 6.4.0
A exportação e a remoção de dados pessoais, o texto do guia da política e as solicitações em Minha conta são novidades da 6.4.0. **Retirar consentimento** agora aparece somente depois que o cliente tiver dado consentimento, e o cartão de consentimento fica no topo do painel de Minha conta em vez de abrir em uma caixa sobre a página.
:::

---

### Parágrafo sugerido para a política

Ajuste-o ao seu site e ao seu período de retenção:

> Se um período de retenção estiver definido, uma reserva que foi realizada (uma da qual você recebeu um documento, ou uma que foi paga e confirmada) é mantida integralmente até o fim desse período. Uma solicitação de remoção feita antes disso é encerrada com a reserva marcada como retida; solicite novamente após o período para que ela seja anonimizada.

---

## Limpeza do registro de e-mails e reservas mantidas

Com **Retenção de registros (dias)** nas configurações de e-mail, o registro de e-mails exclui as entradas antigas após o número de dias que você definir. Essa limpeza diária ignora as entradas de uma reserva mantida pelo período de retenção que você definiu; ela verifica novamente a cada 30 dias e as exclui quando o bloqueio terminar. Consulte [Configuração de e-mail](../02-core-configuration/email-configuration.md).

:::info Desde a 6.6.0
A exportação de documentos de reserva, o bloqueio de retenção na remoção e as entradas mantidas do registro de e-mails são novidades da 6.6.0; as conversas de mensagens mantidas e a limpeza de contas são novidades do MHM Rentiva Pro 6.8.0.
:::

### Resumo da seção
- Use **Ferramentas > Exportar / Apagar dados pessoais**; o MHM Rentiva adiciona reservas, mensagens de contato, registro de e-mails, detalhes da conta e o registro do aplicativo (somente na remoção). O Pro adiciona mensagens, dados de fornecedor, advertências e registros de banimento de fornecedores, e registros de consentimento.
- Reservas encerradas são anonimizadas, as em andamento são mantidas, assim como as reservas sob o período de retenção que você definiu (com suas entradas do registro de e-mails e, com o Pro, suas conversas de mensagens).
- Copie as seções do guia da política para a sua política de privacidade.

### Histórico de alterações
| Data | Versão | Observação |
| :--- | :--- | :--- |
| 15.12.2026 | Pro 6.8.1 | A anonimização de contas na limpeza automática de contas substitui o login, o e-mail e o nome de exibição e apaga os dados de perfil, do MHM Rentiva, do WooCommerce e de cartões salvos da conta; uma etapa com falha não é marcada como concluída e é repetida; fornecedores suspensos ou banidos não são mais excluídos nem anonimizados; contas mantidas são registradas. |
| 14.12.2026 | 6.6.0 / Pro 6.8.0 | Documentos de reserva na exportação; a remoção, a limpeza do registro de e-mails, as conversas de mensagens e a limpeza de contas respeitam o período de retenção que você definiu. |
| 01.12.2026 | Pro 6.7.0 | As conversas não estão no arquivo de **Ferramentas > Exportar** e são encontradas pelo último endereço de uma conta excluída; exportadores e removedores para advertências de fornecedores, o registro de banimento e mensagens para clientes. |
| 18.11.2026 | 6.4.0 / Pro 6.5.0 | Página criada: exportação e remoção de dados pessoais, texto do guia da política, controles de privacidade em Minha conta. |
