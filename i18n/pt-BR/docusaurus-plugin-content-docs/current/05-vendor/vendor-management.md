---
id: vendor-management
title: "Ecossistema de fornecedores (Gerenciamento de fornecedores)"
sidebar_label: "Gerenciamento de fornecedores"
sidebar_position: 1
---

![Versão](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Atualizado](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Recurso Pro
Esta página documenta um recurso do complemento **MHM Rentiva Pro**. Ele não faz parte da edição gratuita
Lite no WordPress.org e exige o Pro instalado junto com o Lite, além de uma licença válida.
Consulte [Edições — Lite vs Pro](/docs/) para ver a divisão completa ou obtenha o Pro em [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Objetivo
O MHM Rentiva pode transformar um único site de aluguel em um marketplace com vários fornecedores. Esta página explica o marketplace pelos dois lados: o que um fornecedor vê no **painel do fornecedor** e o que você faz como administrador na tela **Gerenciamento de fornecedores**.
:::

# 🤝 Gerenciamento de fornecedores

O Gerenciamento de fornecedores fica em **MHM Rentiva > Gerenciamento de fornecedores**. A página é um aplicativo de página única (React): as abas abaixo carregam sem recarregar a página inteira.

---

## 🏗️ 1. Função de fornecedor e autorização

### Função `rentiva_vendor`
Todo fornecedor aprovado recebe esta função, que vem com as seguintes capacidades:
- `edit_posts`: pode adicionar os próprios veículos.
- `upload_files`: pode enviar imagens de veículos.
- `read`: pode abrir o painel do fornecedor.

### Estados do fornecedor
Uma conta de fornecedor está em um destes estados:

| Estado | O que significa |
| :--- | :--- |
| **Ativo** | Normal. O painel está aberto e os anúncios estão on-line. |
| **Suspenso** | Definido por você. Os anúncios ficam ocultos, os clientes não podem escrever ao fornecedor e o painel mostra um aviso curto no lugar das seções. |
| **Cancelado e bloqueado** | Definido por você com **Cancelar e banir**. A função de fornecedor é removida e a conta não pode se inscrever novamente. A conta continua sendo uma conta de cliente. |
| **Cancelado, banimento revogado** | Uma conta bloqueada cujo banimento você revogou. Ela pode se inscrever novamente; a função não volta sozinha. |

### 🛡️ Controle de propriedade (`VendorOwnershipEnforcer`)
Os fornecedores não podem acessar os veículos ou as reservas uns dos outros:
- Um fornecedor só pode editar os veículos que são dele.
- A lista de veículos no wp-admin é filtrada para os registros do próprio fornecedor.
- Na biblioteca de mídia, um fornecedor vê apenas os arquivos que ele enviou.

---

## 📋 2. Inscrições

Os dados dos candidatos são armazenados como registros `mhmrentiva_vendor_app`: `Pending` → `Approved` / `Rejected`. O formulário, os documentos e o contrato são descritos em [Cadastro de fornecedores](/docs/vendor/onboarding).

Aba **Inscrições pendentes**: abra uma inscrição para lê-la, visualize os documentos (cada abertura é registrada) e aprove ou rejeite. Na aprovação, o usuário recebe a função `rentiva_vendor`, os dados da inscrição são copiados para o perfil do usuário e um e-mail de boas-vindas é enviado. A aprovação também dá ao fornecedor o endereço do perfil público, para que o cartão do diretório leve à página dele. Um fornecedor que você aprovou ou reativou mantém a função de fornecedor quando um administrador salva o perfil de usuário dele.

---

## 🖥️ O painel do fornecedor (o que o fornecedor vê) {#vendor-panel}

O painel do fornecedor é a página chamada **Painel do fornecedor**. O MHM Rentiva a cria automaticamente; o endereço padrão é `/satici-panel/`. Um fornecedor chega a ela pela aba **Painel do fornecedor** em Minha conta. Visitantes que não estão conectados são enviados para a página de login, e um cliente conectado que não é fornecedor é enviado para o formulário de inscrição (ou para Minha conta enquanto as inscrições estiverem fechadas). Um fornecedor cuja inscrição ainda está aguardando, ou cuja conta está suspensa, vê um aviso curto no lugar das seções. Você, como administrador, também pode abrir o painel; ele não mostra dados de fornecedor e informa isso.

### Layout
- **Linha superior:** o nome do fornecedor e um resumo como `★ 4.8 · 214 reviews · 38 listings · 31 active` (ou *Ainda não há avaliações*).
- **Botões:** **+ Novo anúncio** e **Sair**.
- **Menu:** uma fileira de abas acima do conteúdo, como em Minha conta. As abas que não cabem vão para **Mais**; no celular, a fileira rola para os lados.
- **Título da página:** o nome da seção exibida.

### Seções

| Aba | O que mostra |
| :--- | :--- |
| **Painel** (título **Visão geral**) | O **aviso do site** mais recente não lido e, depois, cartões: **Anúncios ativos**, **Reservas, últimos 30 dias**, **Ganhos, últimos 30 dias**, **Saldo disponível** (com **Solicitar repasse**) e a **Pontuação de confiança** (com **O que afeta a pontuação?**). Abaixo: uma lista **A fazer** (oculta quando vazia) e as **Reservas recentes** com **Todas as reservas**. |
| **Meus anúncios** | Uma linha por anúncio, 50 por página. |
| **Reservas** | Todas as reservas dos veículos do fornecedor. |
| **Ganhos e repasses** | Cartões de saldo, solicitação de repasse, histórico de repasses e movimentações da conta. |
| **Avaliações** | A nota média e todas as avaliações que os veículos do fornecedor receberam. |
| **Pontuação de confiança** | Como a pontuação é calculada, o Selo de fornecedor verificado, os avisos do site, as regras e o histórico. |
| **Mensagens** | Conversas com clientes e com o site (exibida somente quando as mensagens estão licenciadas). |
| **Meu perfil** | Dados do perfil público e a conta de repasse. |

Os números ao lado do nome de uma aba são a quantidade de anúncios (**Meus anúncios**), a pontuação de confiança (**Pontuação de confiança**) e as conversas que aguardam o fornecedor (**Mensagens**).

#### Visão geral: a fazer
A lista **A fazer** reúne até cinco itens, do mais urgente para o menos: um anúncio que expirou e ainda pode ser renovado (**Renovar**), um anúncio que **Expira em breve**, uma **Taxa do anúncio pendente** (**Concluir pagamento**), um motivo de penalidade que está **Em análise**, um cliente que **Aguarda sua resposta** (**Responder**) e uma nova resposta da administração do site.

![Painel do fornecedor, Visão geral](/img/docs/screens/vendor-panel-overview.webp)

*Painel do fornecedor > Visão geral: cartões, lista de tarefas e reservas recentes*

#### Meus anúncios
Colunas: **Veículo** (nome, placa e ano), **Categoria**, **Preço diário**, **Prazo**, **Status**, **Ações**. A coluna **Prazo** mostra por quanto tempo o anúncio ainda fica no ar, na cor correspondente à urgência.

| Estado do anúncio | Botões |
| :--- | :--- |
| Ativo | **Pausar**, **Retirar**, **Relatar um problema** |
| Pausado | **Retomar**, **Retirar** |
| Expirado | **Renovar** (dentro do período de renovação; depois disso o anúncio é retirado automaticamente) |
| Retirado | **Reanunciar** (após o período de espera; um anúncio reanunciado é analisado novamente) |
| Aguardando pagamento | **Concluir pagamento** (a taxa de anúncio ainda não foi paga) |
| Rejeitado | O motivo que você informou |

A categoria, o preço e as fotos de um anúncio não podem ser editados pelo painel; o fornecedor usa **Relatar um problema** para pedir uma alteração a você.

**Retirar** e **Pausar** abrem uma janela que mostra primeiro o custo: o número de retiradas nos últimos 12 meses, a penalidade, a pontuação de confiança antes e depois e o período de espera antes de reanunciar. O motivo é opcional. Deixe-o vazio para prosseguir e aceitar a penalidade, ou escreva pelo menos 20 caracteres para contestar: a penalidade então aguarda a sua decisão. Pausar custa pontos de confiança, mas não dinheiro; a janela e a linha do anúncio mostram quantas pausas ainda restam neste mês.

![Painel do fornecedor, Meus anúncios](/img/docs/screens/vendor-panel-listings.webp)

*Painel do fornecedor > Meus anúncios: a tabela de anúncios com Pausar, Retirar e Relatar um problema*

![Janela Retirar veículo](/img/docs/screens/vendor-panel-withdraw.webp)

*A janela Retirar veículo: retiradas nos últimos 12 meses, penalidade, pontuação de confiança e reanúncio*

#### Novo anúncio
**+ Novo anúncio** abre o formulário de anúncio dentro do painel (a aba **Meus anúncios** continua destacada). O mesmo formulário também está disponível em uma página própria com o shortcode `[rentiva_vehicle_submit]`: consulte [Envio de veículos pelo fornecedor](../03-features-usage/shortcodes/vehicle-submit.md). No celular, o formulário abre sem a linha superior e sem o menu, com um link **Meus anúncios** para voltar.

#### Reservas
Abas **Todos**, **Próximo**, **Passado** e **Cancelado**, cada uma com uma contagem, 20 reservas por página. Colunas: **Nº**, **Veículo**, **Cliente**, **Datas**, **Total**, **Status**, **Ações** (**Detalhes** e **Relatar um problema**). Um pedido pago confirma a reserva automaticamente, então o fornecedor não precisa aprovar nada. Um fornecedor não pode cancelar a reserva de um cliente; se uma reserva não puder ser cumprida, o fornecedor escreve para você com **Relatar um problema**.

A página **Detalhes** mostra o número da reserva, o tipo de serviço, o veículo, a retirada e a devolução, o total, o **Status do pagamento** e o cliente. O bloco do cliente sempre mostra o nome. O telefone, a cidade e o país aparecem quando a reserva é confirmada (até lá aparece *Exibido quando a reserva for confirmada*); o endereço de e-mail nunca é exibido. Reservas de traslado acrescentam o trajeto, os passageiros e a bagagem.

Quando o restante da reserva é pago on-line (o que sempre acontece com o veículo de um fornecedor, consulte [Comissão e o valor restante](#commission-and-the-remainder)), uma linha **Restante** mostra em que pé ele está:

| Linha | Significado |
| :--- | :--- |
| *Restante devido até (data e hora)* | O cliente ainda tem até esse momento. |
| *Transferência bancária do restante pendente — prazo vencido (o site decide)* | Uma transferência bancária está sendo aguardada e o prazo venceu; você decide. |
| *Em espera — o site decide* | Você colocou a reserva em espera, ou os registros dela não podem ser lidos automaticamente. |
| *Dívida não paga* | O aluguel começou ou terminou e o restante ainda não foi pago. |
| *Pago* | Não há mais nada a pagar. |

Em uma reserva cujo restante é pago na retirada, a página mostra **A pagar na retirada** no lugar.

#### Ganhos e repasses
- **Cartões de saldo:** **Saldo disponível**, **Pendente (em compensação)** e **Total repassado**. Uma comissão pendente é liberada 7 dias após o pagamento ("Liberado 7 dias após o pagamento."), e não quando o aluguel termina. Um saldo negativo é explicado no cartão: reembolsos ou penalidades superaram os ganhos compensados, e os próximos ganhos cobrem a diferença antes que um repasse possa ser solicitado. Valores mantidos em outra moeda são listados separadamente e não entram nas solicitações de repasse.
- **Solicitar um pagamento:** o fornecedor informa um valor. O formulário mostra o valor mínimo de repasse, o IBAN mascarado para onde o pagamento vai e um link **Alterar o IBAN**. Quando não há um IBAN utilizável, ou o saldo está abaixo do mínimo, o formulário é substituído pelo motivo. Enquanto houver uma solicitação aberta, o cartão **Solicitação de repasse pendente** substitui o formulário: um fornecedor pode ter uma solicitação aberta por vez.
- **Suas solicitações de repasse:** solicitação, última alteração, valor, status e **Recibo**, com o seu motivo de rejeição quando uma solicitação foi rejeitada. Um recibo não é uma nota fiscal.
- **Movimentações da conta:** 20 por página, com data, descrição (pedido, veículo, tipo), **Bruto**, **Comissão**, **Líquido** e status. Um crédito cujo pedido não está mais pago aparece como **Em espera** (consulte [Comissão e o valor restante](#commission-and-the-remainder)). A coluna **Status** é exibida no idioma do site.

#### Pontuação de confiança
A pontuação vai de 0 a 100 e é recalculada todos os dias. A página mostra o **Selo de fornecedor verificado** (com cada condição marcada como *atendida* ou *ainda não atendida*), uma tabela que explica a pontuação linha por linha, os **Avisos do site** que contam contra ela, as regras para pausar, retirar e cancelar e o **Histórico de pontuação e multas**. No histórico, uma penalidade cobrada tem um botão **Contestar penalidade**; uma contestação aberta mostra o estado dela. **Escrever ao administrador** abre uma mensagem livre para você.

#### Meu perfil
- **Exibido no diretório e no seu perfil:** foto do perfil (JPG ou PNG, até 2 MB), endereço do perfil público (um endereço antigo redireciona para o novo; um endereço que outro fornecedor deixou não pode ser usado), telefone (não exibido no perfil público), cidade (novos anúncios usam a cidade definida aqui) e **Sobre**. **Ver meu perfil** abre a página pública.
- **Conta de repasse:** o IBAN mascarado. Para alterá-lo, o fornecedor informa o novo IBAN, recebe por e-mail um código de 6 dígitos (válido por 15 minutos, uso único) e envia a solicitação; você a aprova em **Solicitações de IBAN**. Até lá, os repasses continuam indo para o IBAN registrado. Um fornecedor sem IBAN registrado informa o primeiro da mesma forma. Se o endereço de e-mail da conta tiver sido alterado nas últimas 72 horas, nenhuma solicitação de alteração é aceita.

#### Avisos do site no painel
Quando você avisa um fornecedor (veja abaixo), a **Visão geral** mostra uma caixa bem no topo: o motivo, a data, um link para a conversa, a sua observação, os pontos de confiança descontados e o quanto a conta está perto da suspensão. **Li** fecha a caixa e **Escrever à administração** abre uma mensagem para você; outros avisos não lidos são contados. A página **Pontuação de confiança** lista cada aviso contabilizado em **Avisos do site**. O seu nome nunca é exibido. Um aviso retirado ou expirado não é mostrado ao fornecedor.

#### Mensagens
A aba **Mensagens** lista as conversas do fornecedor em duas colunas em uma tela larga (a lista e a conversa) e uma de cada vez no celular. Filtros: **Aguardando resposta**, **Todos** e **Administração do site**. O número ao lado da aba e os itens de **A fazer** contam as conversas que aguardam o fornecedor. Depois de pelo menos 3 respostas, a página diz *Você costuma responder em (tempo)* e lembra o fornecedor de que uma pergunta sem resposta por 24 horas é informada à administração do site. **Escrever à administração** inicia uma conversa com você. Antes de uma reserva ser confirmada, números de telefone, endereços de e-mail e links na mensagem de um cliente ficam ocultos. O lado do cliente e a sua própria tela de Mensagens são descritos em [Mensagens](../03-features-usage/messages.md).

![Painel do fornecedor, Mensagens](/img/docs/screens/vendor-panel-messages.webp)

*Painel do fornecedor > Mensagens: uma pergunta de cliente aguardando resposta, com a caixa de resposta*

#### E-mail ao fornecedor sobre reservas
Um fornecedor recebe um e-mail quando é feita uma reserva em um dos veículos dele e quando o status dela muda (modelos **Nova reserva (fornecedor)** e **Status da reserva alterado (fornecedor)**). O e-mail traz o nome do cliente, o número da reserva, as datas, o total na moeda da loja e o **Status do pagamento** como a lista de reservas o nomeia. Ele nunca traz o endereço de e-mail do cliente, o número de telefone nem um motivo de cancelamento. Nada é enviado para os veículos do próprio site, nem para um fornecedor suspenso ou bloqueado. O botão abre a aba **Reservas**.

---

## 🛠️ A tela Gerenciamento de fornecedores (o que você faz) {#vendor-management-screen}

Abas: **Fornecedores ativos**, **Inscrições pendentes**, **Solicitações de IBAN**, **Comissão** e **Banidos**, com contadores nas que aguardam você. Os links **Solicitações de repasse** e **Configurações de fornecedores** ficam no cabeçalho da página.

### Fornecedores ativos
Uma tabela pesquisável (filtro por status: **Ativo**, **Suspenso**, **Cancelado, banimento revogado** ou todos) com cidade, número de veículos, taxa de comissão e nota. **Detalhes** abre a página do fornecedor.

A página do fornecedor mostra:
- **Números principais:** saldo disponível, reservas pagas, reembolsos e o índice de confiabilidade.
- **Comissão:** a taxa em vigor e a origem dela, e o campo **Taxa do fornecedor** (consulte [Taxas de comissão](/docs/vendor/commission-rates)).
- **Status:** o estado, **Suspender fornecedor** / **Reativar fornecedor** e **Avisar o fornecedor**.
- **Contato** e **Cidade de atendimento** (você pode alterar a cidade), **Dados de pagamento e fiscais** (o IBAN fica mascarado; **Mostrar** o revela e a visualização é registrada; **Redefinir o IBAN** o remove para que o fornecedor informe um novo).
- **Inscrição:** datas, quem aprovou, o aceite do contrato e os **Documentos** (cada abertura é registrada). **Contrato aceito** mostra o horário no fuso horário do site.
- **Avisos**, **Histórico de confiabilidade e penalidades**, **Histórico de repasses** e a lista de **Veículos**.

### Suspender e reativar
**Suspender fornecedor** funciona somente com um fornecedor ativo, e **Reativar fornecedor** somente com um suspenso; qualquer outra solicitação é recusada. A suspensão remove a função de fornecedor, move os veículos publicados e pendentes do fornecedor para rascunho (para que saiam do site), impede que os clientes escrevam ao fornecedor e envia um e-mail ao fornecedor. **Reativar fornecedor** devolve a função e coloca os veículos em análise: eles voltam ao ar assim que você os aprova.

### Avisar um fornecedor
**Avisar o fornecedor** está na página do fornecedor e, em uma conversa de fornecedor, na tela **Mensagens**. A janela oferece um motivo (*Desviar o cliente para fora do site*, *Compartilhar dados de contato*, *Linguagem grosseira ou desrespeitosa*, *Informação enganosa* ou *Outro*), uma observação ao fornecedor (até 500 caracteres) e, a partir de uma conversa, **Fechar também a denúncia do cliente**. Somente o fornecedor vê um aviso: no painel e por e-mail (modelo **Aviso do site (fornecedor)**).

Um aviso conta para o índice de confiabilidade e para a suspensão durante alguns meses e, depois, permanece no registro como uma linha esmaecida. Você pode **Retirar** um aviso dado por engano; os pontos dele voltam. Quando o número de avisos contabilizados atinge o limite, a página sugere suspender o fornecedor; nada acontece automaticamente. Os três números ficam em **Configurações > Marketplace de fornecedores > Pesos da pontuação de confiabilidade**:

| Configuração | Padrão |
| :--- | :--- |
| Pontos descontados por aviso do site | 10 |
| Meses em que um aviso conta | 12 |
| Avisos antes de sugerir a suspensão | 3 |

### Para desenvolvedores: avisos
- REST (namespace `mhm-rentiva/v1`, somente administradores): `GET` e `POST /vendors/vendors/{id}/warnings` listam e dão um aviso; `POST /vendors/vendors/{id}/warnings/{warning_id}/revoke` retira um aviso.
- A action `mhmrentiva_vendor_warned( int $vendor_id, array $warning )` é disparada depois que um aviso é salvo (o e-mail ao fornecedor escuta essa action).

### Cancelar e banir
Na parte inferior da página do fornecedor, **Cancelar e banir…** encerra a relação com o fornecedor. Você informa um motivo (mantido no registro e enviado por e-mail ao fornecedor) e marca *Entendo que isto não pode ser desfeito*. Em seguida:
- a função de fornecedor é removida e o painel é fechado;
- os anúncios saem do site;
- as conversas abertas são fechadas e permanecem no registro;
- todo o saldo restante vai para uma única solicitação de repasse (sem valor mínimo);
- o fornecedor recebe um único e-mail (**Status de fornecedor cancelado (fornecedor)**);
- a conta e o endereço de e-mail dela nunca mais podem se inscrever, até que você revogue o banimento.

As reservas já feitas continuam; você as resolve com os clientes. A conta continua sendo uma conta de cliente e ainda pode alugar. A página de uma conta bloqueada mostra um cartão **Saldo restante** (**Criar solicitação de repasse do saldo restante**, se ela não foi aberta) e um cartão **Dados bancários**: uma conta cancelada não pode informar o próprio IBAN, então você informa ali o IBAN e o titular da conta (armazenados com criptografia; o fornecedor recebe um e-mail com os quatro últimos dígitos).

### Banidos
A aba **Banidos** lista as contas bloqueadas: conta, e-mail, data, motivo, número de avisos e saldo. **Revogar banimento** permite que a conta se inscreva novamente; isso não devolve a função de fornecedor, os anúncios nem as conversas, e a revogação permanece no registro.

### Solicitações de IBAN e Comissão
**Solicitações de IBAN** lista as alterações de IBAN que os fornecedores pediram (IBAN atual mascarado, IBAN solicitado); aprove ou rejeite cada uma. Uma linha mostra a data da última alteração do endereço de e-mail do fornecedor; se a solicitação mudou enquanto você decidia, a decisão é recusada e você decide de novo. A aba **Comissão** contém a taxa global e as faixas por volume: consulte [Taxas de comissão](/docs/vendor/commission-rates).

### Veículos de fornecedores nos documentos da reserva {#vendor-documents}

Desde o MHM Rentiva Pro 6.8.0 (requer o MHM Rentiva 6.6.0 ou mais recente). Os dados comerciais nos documentos de uma reserva são os do próprio site (**Configurações > Gerenciamento de reservas**). Para um veículo que pertence a um fornecedor, isso é só metade da verdade: o site intermediou o aluguel e o fornecedor é quem aluga o veículo. Por isso, em uma reserva de veículo de fornecedor:

- **Aviso para a equipe.** Na caixa **Documentos** da reserva você vê "Este veículo pertence a um fornecedor. Os dados comerciais em seus documentos são os do próprio site."
- **Título.** O contrato de aluguel e os termos de entrega e devolução dão ao seu bloco o título "Plataforma intermediária".
- **Proprietário do veículo.** Os documentos acrescentam uma linha **Proprietário do veículo** com os dados do fornecedor, registrados no momento em que o documento é selado, para que toda cópia (e-mail, impressão, exportação de dados pessoais) os contenha: o nome do titular da conta (o nome de exibição, se não houver), a cidade e a repartição fiscal com um número fiscal de 10 dígitos. Um número de 11 dígitos é um número de identificação pessoal e nunca é impresso. Cada item é uma linha de texto simples, com no máximo 120 caracteres.

Os dados vêm do perfil do fornecedor e são uma declaração do próprio fornecedor; o site não os verifica. O nome do titular da conta é um campo de repasse; portanto, se um fornecedor informou ali o nome de outra pessoa, esse nome é impresso. Confira os dados no perfil do fornecedor antes de entregar documentos de um novo fornecedor. Isso funciona mesmo quando a licença Pro expirou, para que o veículo de um fornecedor nunca apareça como um veículo alugado pelo próprio site. Um site sem fornecedores não vê nenhuma mudança. Consulte [Documentos de aluguel](../03-features-usage/rental-documents.md).

### Telas relacionadas
- **MHM Rentiva > Solicitações de repasse**: aprovação e rejeição de repasses, consulte [Solicitações de repasse](/docs/vendor/payout-requests).
- **MHM Rentiva > Denúncias de fornecedores**: o que os fornecedores relatam ou contestam, consulte [Denúncias de fornecedores](../03-features-usage/vendor-reports.md).
- **MHM Rentiva > Configurações > Marketplace de fornecedores**: repasses (**Congelar todos os repasses aos fornecedores**, **Valor mínimo de repasse**), regras de anúncio e de retirada, pesos da pontuação de confiabilidade, **Taxa de anúncio**, **Contrato de fornecedor** e **Extrato de repasse**.

:::note Chave de criptografia para IBANs e documentos de identidade
IBANs e documentos de identidade são armazenados com criptografia. Para a proteção mais forte, adicione uma chave própria em `wp-config.php`. Enquanto nenhuma estiver definida, a página Gerenciamento de fornecedores mostra um aviso com uma linha pronta; copie essa linha uma vez em `wp-config.php` acima de "That's all, stop editing!". Não a remova depois: os dados salvos com ela não podem ser lidos sem ela, e uma chave diferente ou ausente os deixa ilegíveis. Mova a linha junto com as chaves do WordPress quando mover o site. **Entendi, não mostrar novamente** oculta o aviso para você; a recomendação continua em **Ferramentas > Saúde do site**. Consulte [Segurança e privacidade](/docs/vendor/security-privacy).
:::

---

## 🚐 5. Gerenciamento de locais e rotas de traslado do fornecedor (v4.23.0)

Os fornecedores podem selecionar locais e trajetos para os serviços de traslado.

### Filtragem por cidade
No formulário de veículo do fornecedor (`[rentiva_vehicle_submit]`), são listados apenas os **locais** e **trajetos** da cidade do perfil do fornecedor. A cidade do fornecedor vem de **Meu perfil**, e o servidor também limita a ela a cidade, o local e o trajeto de um anúncio.

### Preço por trajeto
- O fornecedor seleciona os trajetos que deseja atender.
- Para cada trajeto, ele informa o próprio preço dentro do mínimo e do máximo definidos por você.
- Os dados de capacidade (passageiros, bagagem) são definidos no nível do veículo.

### Visão do administrador
Na tela de edição do veículo, são exibidos a cidade do fornecedor e os locais e trajetos que ele selecionou.

---

## 🔄 Gerenciamento do ciclo de vida do veículo (v4.24.0) {#-vehicle-lifecycle-management-v4240}

| Recurso | Detalhe |
|---------|-------|
| **Status** | Ativo / Pausado / Retirado / Expirado / Aguardando análise |
| **Período do anúncio** | Definido em **Configurações > Marketplace de fornecedores > Configurações de anúncios e duração**, renovável pelo fornecedor |
| **Multa por desistência** | Progressiva: 1ª, 2ª e 3ª retirada em diante em uma janela móvel, como percentual da receita mensal média do fornecedor (padrões 10%, 25%, 50%), em **Configurações de penalidade por retirada** |
| **Índice de confiabilidade** | Avaliação de desempenho de 0 a 100 |
| **Pausas** | Limitadas por mês e por pausa; custam pontos de confiança, não dinheiro |
| **Período de espera** | Após uma retirada, o fornecedor espera antes de reanunciar; um anúncio reanunciado é analisado novamente |

O fornecedor vê tudo isso em **Meus anúncios** e **Pontuação de confiança**, como descrito acima.

---

## 💰 Sistema de anúncios pagos (v4.24.1) {#-paid-listing-system-v4241}

Os fornecedores podem ser obrigados a pagar pelo WooCommerce para publicar um anúncio de veículo. Você pode ativar ou desativar isso.

### Configurações do administrador (Configurações → Marketplace de fornecedores → Taxa de anúncio)

| Configuração | Tipo | Padrão | Descrição |
|------|-----|-----------|----------|
| Ativar taxa de anúncio | Caixa de seleção | Desativado | Ativa/desativa o sistema de anúncios pagos |
| Modelo de taxa | Seleção | Única vez | `one_time` ou `per_period` (a cada período de anúncio) |
| Valor da taxa de anúncio | Número | 0 | Valor da taxa na moeda da loja |

### Fluxo de pagamento

```mermaid
graph TD
    A[Vendor: Add / Renew / Relist Vehicle] --> B{Listing Fee Enabled?}
    B -- No --> C[Existing free flow]
    B -- Yes --> D[Vehicle saved as draft]
    D --> E[Listing fee product added to WC cart]
    E --> F[Redirect to WC checkout]
    F --> G{Payment completed?}
    G -- Yes --> H[Vehicle: Pending Review / Renewed]
    G -- No --> I[Vehicle remains draft, vendor can retry]
```

No painel, um anúncio não pago mostra **Aguardando pagamento** com um botão **Concluir pagamento**, e a lista **A fazer** da Visão geral lembra o fornecedor.

### Pontos de acionamento

| Ação | Fluxo gratuito | Fluxo pago |
|-------|---------------|-------------|
| **Novo veículo** | Formulário → Aguardando análise | Formulário → Rascunho → Pagamento WC → Aguardando análise |
| **Renovação** (expirado) | AJAX → Renovação do ciclo de vida | AJAX → Pagamento WC → Renovação do ciclo de vida |
| **Reanunciar** (retirado) | AJAX → Reanúncio do ciclo de vida | AJAX → Pagamento WC → Reanúncio do ciclo de vida |

### Produto do WooCommerce

- **Tipo:** `WC_Product_Simple` (virtual, oculto)
- **SKU:** `mhm-rentiva-listing-fee`
- **Visibilidade:** oculto na loja (não aparece na loja nem nos resultados de pesquisa)
- **Preço:** lido dinamicamente das configurações do administrador
- **Metadados do carrinho:** `_mhmrentiva_listing_vehicle_id`, `_mhmrentiva_listing_action` (new/renew/relist)
- **Criação automática:** criado automaticamente quando o recurso é ativado pela primeira vez

### Regra de direito adquirido

- Os veículos ativos existentes não são afetados quando o recurso é ativado
- O pagamento de renovação é exigido quando o período do anúncio expira
- Nenhuma taxa retroativa é aplicada

### Relação com a comissão

A taxa de anúncio e a comissão são **independentes uma da outra:**
- O fornecedor paga a taxa de anúncio (antecipada, por anúncio)
- O fornecedor paga comissão (percentual, por reserva)
- Não há desconto nem compensação entre as duas

### Classe técnica

**`ListingFeeManager`** (`src/Admin/Vehicle/ListingFeeManager.php`):
- `is_enabled()` — Verifica se o recurso está ativo
- `requires_payment(string $action)` — Determina se o pagamento é exigido para a ação informada
- `get_or_create_product()` — Cria ou retorna o produto WC existente
- `add_to_cart(int $vehicle_id, string $action)` — Adiciona ao carrinho e retorna a URL de pagamento
- `on_order_completed()` — Publica o veículo quando o pedido é concluído

---

## 💵 Comissão e o valor restante {#commission-and-the-remainder}

Estas regras se aplicam a veículos que pertencem a um fornecedor. Os veículos do próprio site seguem a configuração **Pagamento restante** do Lite e não registram comissão.

- **O valor restante é sempre pago on-line.** No veículo de um fornecedor, o cliente paga o restante de uma reserva com sinal por meio de um link de pagamento antes do fim do cancelamento gratuito. A configuração **Configurações > Reserva > Pagamento restante** do Lite se aplica apenas aos veículos do próprio site. Um traslado de fornecedor reservado tarde demais para cobrar um sinal é pago integralmente. Um valor restante não pago até o prazo cancela a reserva sem reembolso, como o Lite descreve.
- **A comissão é registrada para cada pedido pago de uma reserva:** o sinal, o valor restante e qualquer alteração de preço, cada um como um crédito próprio, no momento em que o pedido fica **Processando**. O pagamento na entrega é registrado quando o pedido fica **Concluído**; se você voltar um pedido desse tipo de Concluído para **Processando**, a comissão dele é retida (o pagamento é considerado ainda não recebido) e uma nota do pedido indica que ela só deve ser liberada quando o pagamento for recebido. Concluir o pedido novamente a libera.
- **Se um pedido deixar de estar pago** (cancelado, em espera, pendente ou com falha) sem um reembolso integral, a comissão dele fica **retida**: ela sai do saldo do fornecedor, dos valores pendentes e dos repasses, e aparece como **Em espera** nas movimentações da conta do fornecedor. Um aviso ao administrador indica o pedido e oferece **Liberar a comissão**, **Reembolsar o pedido** (no WooCommerce) ou **Abrir o pedido**. Um reembolso integral libera a retenção automaticamente. Uma reserva paga on-line junto com outros itens em um único pedido não pode ser creditada; o aviso então oferece **Fechar sem comissão**.
- **Uma reserva com dinheiro comprometido não pode ser movida entre os veículos do site e os veículos de um fornecedor, nem para o veículo de outro fornecedor.** Ela pode ser movida para outros veículos do mesmo fornecedor e mantém suas condições.
- **A comissão é registrada enquanto a licença está expirada.** Enquanto o Pro estiver ativo, créditos, reembolsos e retenções são registrados mesmo quando a licença expirou ou está sendo renovada, para que os ganhos do fornecedor estejam completos quando a licença voltar. Os repasses (solicitações de repasse, extratos, compensação de saldo, o painel do fornecedor) continuam exigindo a licença. O veículo de um fornecedor continua cobrando o valor restante on-line. Pedidos pagos enquanto o Pro está desativado não são registrados.

Consulte [Repasses e livro-razão](/docs/vendor/payouts-ledger) e [Taxas de comissão](/docs/vendor/commission-rates) para ver os valores.

---

## 🔗 Minha conta do WooCommerce — Aba Painel do fornecedor {#my-account-vendor-panel-tab}

Um fornecedor vê uma aba **Painel do fornecedor** em Minha conta; ela abre a página do painel do fornecedor. Todos os demais veem **Torne-se um fornecedor** (a inscrição), e um candidato vê **Minha solicitação de fornecedor**. O antigo endereço do painel do fornecedor em Minha conta redireciona para a página do painel.

---

## Resumo da seção
- Você gerencia inscrições, fornecedores, alterações de IBAN, comissão e banimentos em uma única tela, **MHM Rentiva > Gerenciamento de fornecedores**.
- Os fornecedores trabalham no painel do fornecedor: visão geral, anúncios, reservas, ganhos e repasses, avaliações, pontuação de confiança, mensagens e perfil.
- Avisos, suspensão e **Cancelar e banir** são as suas ferramentas contra o descumprimento das regras; o fornecedor vê os avisos no painel.
- A comissão é registrada por pedido pago e retida quando um pedido deixa de estar pago.
- Os documentos do veículo de um fornecedor indicam o site como plataforma intermediária e imprimem o fornecedor como proprietário do veículo.

## Histórico de alterações
| Data | Versão | Observação |
| :--- | :--- | :--- |
| 14.12.2026 | Pro 6.8.0 | Os documentos de reserva de um veículo de fornecedor indicam o site como plataforma intermediária e imprimem os dados do fornecedor como proprietário do veículo. |
| 03.12.2026 | Pro 6.7.2 | Comissão registrada enquanto a licença está expirada; pagamento na entrega que volta para Processando fica retido; uma reserva paga permanece com o fornecedor dela; comissão pendente liberada 7 dias após o pagamento. |
| 02.12.2026 | Pro 6.7.1 | A aprovação concede o endereço do perfil; a função de fornecedor é mantida ao salvar o perfil; coluna Status e horário do contrato localizados. |
| 01.12.2026 | Pro 6.7.0 | Painel do fornecedor reconstruído (visão geral, anúncios, reservas, ganhos e repasses, pontuação de confiança, mensagens, perfil), avisos do site, Cancelar e banir e a aba Banidos, regras de suspensão/reativação, valor restante sempre on-line em veículos de fornecedores, comissão retida. |
| 07.05.2026 | 4.43.0 | Ação para remover a suspensão. |
| 06.05.2026 | 4.40.0 | Tela Gerenciamento de fornecedores como aplicativo React de página única. |
| 01.04.2026 | 4.24.1 | Sistema de anúncios pagos, exibição do tempo restante, link no menu Minha conta. |
| 29.03.2026 | 4.24.0 | Sistema de ciclo de vida do veículo. |
| 26.03.2026 | 4.23.0 | Gerenciamento de locais/trajetos de traslado do fornecedor e preço por trajeto. |
| 19.03.2026 | 4.21.2 | Funções, controle de propriedade e detalhes do cadastro. |
