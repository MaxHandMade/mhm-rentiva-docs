---
id: bookings
title: "Gerenciamento de reservas"
sidebar_label: "Reservas"
sidebar_position: 6
slug: /features-usage/bookings
---

![Versão](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Documentação](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Atualizado](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

As reservas são o núcleo operacional e financeiro do sistema MHM Rentiva. Use **MHM Rentiva > Reservas** para acompanhar todo o fluxo de reservas, criar novos registros e gerenciar os fluxos financeiros.

Para as páginas de carrinho e finalização da compra que o cliente vê (os rótulos "Pagar agora" e de sinal, contas de visitante, por que um pedido não pago não pode ser pago), consulte [Pagamentos](../02-core-configuration/payments.md).

---

## 📊 Lista de reservas e filtros

No topo da página, quatro cartões mostram a situação atual da sua frota:
- **Total de reservas:** todas as reservas que não estão na lixeira, com quantas foram criadas neste mês.
- **Pendente:** reservas ainda aguardando aprovação ou pagamento, com quantas foram criadas nesta semana.
- **Concluído:** aluguéis que foram encerrados, com quantos neste mês.
- **Valor das reservas neste mês:** o preço reservado (não o valor efetivamente recebido) das reservas confirmadas, em andamento e concluídas criadas neste mês, e a variação em relação ao mês anterior.

Abaixo dos cartões, uma linha de botões de status filtra a lista: **Todos**, **Pendente**, **Confirmado**, **Em andamento**, **Concluído** e **Cancelado** são sempre exibidos, cada um com sua contagem. Outros status (por exemplo, Reembolsado) aparecem somente quando pelo menos uma reserva os possui.

Ao lado dos botões, os menus suspensos **Todos os pagamentos** e **Todos os métodos de pagamento**, além das caixas **ID da reserva** e **Placa**, restringem ainda mais a lista.
- O filtro de pagamento oferece os mesmos status que a coluna **Pagamento** mostra: Não pago, Pendente, Pago, Parcialmente pago, Parcialmente reembolsado, Reembolsado, Cancelado e assim por diante. Somente os status que pelo menos uma reserva possui são listados.
- **Pago** não retorna reservas com sinal que ainda têm saldo a pagar; essas ficam em **Parcialmente pago**.
- O filtro de pagamento atua em conjunto com o botão de status e também funciona na visualização da lixeira.

**Colunas da lista:** Cliente, ID da reserva, Veículo, Datas, Total, Valor do sinal, Valor restante, Pagamento, Status e Tipo de reserva. Um pequeno **M** ao lado do tipo indica uma reserva inserida manualmente. A coluna **Pagamento** também informa o método de pagamento real do pedido, como o seu gateway de transferência bancária (desde a 6.6.0). Na coluna Pagamento, o selo mostra Não pago ou Pendente (amarelo), Pago (verde), Parcialmente pago (azul) ou Reembolsado / Falhou / Cancelado (vermelho). As colunas **ID da reserva**, **Tipo de reserva** e **Valor do sinal** ficam ocultas por padrão; exiba-as em **Opções de tela**, no topo da página. O **Valor restante** de uma reserva cancelada ou reembolsada aparece riscado.

Em uma reserva **Pendente**, a linha tem um link **Aprovar** que a confirma sem abrir a reserva.

Enquanto houver um período de retenção definido, as ações em massa **Mover para a lixeira**, **Excluir permanentemente** e **Esvaziar lixeira** ignoram as reservas retidas, e a lista informa quantas foram retidas e a data mais próxima em que poderão ser removidas (consulte [Documentos de aluguel](../03-features-usage/rental-documents.md)).

(Pro) Quando sua licença inclui exportação, os administradores também veem um botão **Exportar** na barra de ferramentas da lista. Ele abre a tela de exportação. Editores e sites sem o recurso de exportação não o veem.

### Visualização de calendário

O seletor **Lista** / **Calendário** acima da tabela mostra as mesmas reservas como um calendário da frota: uma linha por veículo, uma coluna por dia do mês selecionado. Use as setas de mês para navegar entre os meses; os botões de status e os filtros também se aplicam ao calendário. Os veículos são listados pela retirada futura mais próxima (reservas pendentes ou confirmadas, incluindo traslados), da mais próxima para a mais distante, em todas as páginas; os veículos sem nada programado vêm em seguida, por nome.

**Cores das células (legenda):**
- <span style={{color: '#f0c33c'}}>●</span> **Pendente**
- <span style={{color: '#2f80c4'}}>●</span> **Confirmado**
- <span style={{color: '#37a24a'}}>●</span> **Em andamento**
- <span style={{color: '#b8bbc0'}}>●</span> **Concluído** (cinza-claro)
- Listras diagonais vermelhas: **Dia bloqueado** (um dia fechado na tela de edição do veículo)
- Branco: **Disponível**

Reservas canceladas e reembolsadas não ocupam um veículo, por isso não são coloridas. Se você escolher o botão **Cancelado** no calendário, a página pede que você mude para a visualização de lista.

Clique em uma célula colorida para abrir um resumo com o cliente, o veículo, a placa, os horários de retirada e devolução, o preço total e um botão **Editar reserva**. Quando várias reservas caem no mesmo dia, todas são listadas.

![Reservas > Visualização de calendário, calendário mensal de ocupação](/img/docs/screens/bookings-calendar.webp)

![Resumo da reserva aberto a partir de um dia reservado: cliente, veículo, retirada e devolução com horários, total e data de criação](/img/docs/screens/bookings-calendar-popup.webp)

---

## ➕ Nova reserva

Use **Adicionar nova reserva** para registrar solicitações recebidas por telefone ou pessoalmente. O cabeçalho da página mostra "← Reservas · Novo registro · adicionado por um administrador". O formulário tem estas seções:

1.  **Veículo e cliente:** selecione o veículo e, em seguida, um cliente existente, ou escolha **+ Criar novo cliente** e preencha nome, sobrenome, e-mail e telefone.
2.  **Datas e duração:** data e hora de retirada e de devolução. A devolução deve ser posterior à retirada.
3.  **Serviços adicionais:** marque os serviços adicionais que o cliente solicitou e defina as quantidades. Um serviço com preço por dia é exibido multiplicado pelo número de dias de aluguel.
4.  **Pagamento e notas:** escolha o **Tipo de pagamento** (**Pagamento integral** ou **Sinal**; Sinal vem pré-selecionado), o **Método de pagamento** (**Off-line** vem pré-selecionado, ou **On-line**), o **Status** (**Pendente** ou **Confirmado**; Confirmado vem pré-selecionado) e eventuais notas. Em **On-line**, uma nota informa que o link de pagamento é enviado separadamente.

Clique em **Calcular preço**. O painel de preço mostra o total do veículo, os serviços adicionais e o total geral; com sinal, ele também mostra as linhas **Sinal** e **Restante**. Em seguida, clique em **Criar reserva**. Não há campo para número de passageiros.

**País e estado de um novo cliente.** O cartão de novo cliente tem os campos opcionais **País** e estado. A lista de países vem do WooCommerce (os países para os quais sua loja vende, com o país da própria loja pré-selecionado). Para um país com lista de estados, você escolhe na lista; para um país sem lista, você digita a região; para um país que não usa estados, ou cuja finalização da compra oculta o campo de estado (por exemplo, Chipre, Bósnia e Herzegovina, Botsuana), o campo não é exibido. Os valores são salvos no país e no estado de cobrança do cliente no WooCommerce.

**Conta do cliente.** Quando um novo cliente é criado aqui, ele recebe um e-mail para definir a própria senha, e a mensagem de sucesso informa isso.

### Reservas pagas fora do site

Uma reserva que você insere manualmente com o método de pagamento **Off-line** (dinheiro ou cartão na retirada, uma transferência que você mesmo verifica) não tem prazo de pagamento. Ela não é cancelada automaticamente quando a janela de pagamento expira ou o dia da retirada passa, e o cliente não recebe o e-mail de "prazo de pagamento expirado". Uma reserva inserida manualmente com o método **On-line**, e toda reserva feita no site, mantém o prazo de pagamento (**Prazo para pagamento (minutos)** em **Configurações › Reserva**, usado com **Ativar cancelamento automático**).

:::info Alterado na 6.4.0
Reservas off-line inseridas manualmente eram canceladas pela varredura automática. Na atualização, as antigas que foram canceladas dessa forma voltam a bloquear o veículo. Se outro cliente tiver reservado essas datas nesse meio-tempo, a reserva fica como está e um aviso vinculado a ela aparece em **Registros**.
:::

### Limites de dias de aluguel e o painel de preço {#rental-day-limits}

Desde a 6.7.0, o mínimo e o máximo de dias de aluguel (**Configurações › Gerenciamento de veículos** e, com o MHM Rentiva Pro, o **Mínimo de dias** de um período no [calendário de preços](./pricing-calendar.md)) também se aplicam às reservas inseridas pela equipe:

- **Calcular preço** mostra um aviso quando as datas estão fora dos limites, e **Criar reserva** é recusado.
- Se você combinou isso com o cliente, marque **Salvar fora das regras de aluguel** abaixo das datas e salve novamente. O histórico da reserva registra quem salvou e qual regra não foi atendida.
- Em uma reserva existente, a mesma verificação é feita quando você altera o veículo, as datas ou os horários. Uma atualização que altera apenas uma nota ou o status não é afetada.

O painel de preço mostra uma linha **Diferença por dia** quando uma temporada, um período especial ou um multiplicador de dia da semana altera o preço diário. Ela substitui a antiga linha de fim de semana.

---

## 📝 Editar reserva (layout da tela)

Abra uma reserva na lista para editá-la. O cabeçalho mostra "← Reservas · Dados do cliente, do veículo e do pagamento". O layout padrão é:

**Coluna da direita**
- **Status da reserva:** um breve resumo (veículo, dias, total), o botão **Cancelar reserva** com a nota "O cancelamento inicia o reembolso do valor pago e envia uma notificação ao cliente." e os habituais botões **Atualizar** e **Mover para a lixeira**. Para um pedido que também contém outras reservas ou produtos, apenas a parte desta reserva é reembolsada (veja [abaixo](#shared-orders)).
- **Conta do cliente:** o nome e o e-mail do cliente, um link **Ver perfil do cliente** e uma linha **País / estado** (o país e o estado de cobrança do cliente no WooCommerce). Se nenhuma conta estiver vinculada e a reserva tiver um e-mail, **Criar conta de cliente** cria uma, e o cliente recebe um e-mail para definir a senha. A caixa também mostra a linha **Contrato de aluguel**: **Aceito** com a data e a versão do texto, ou "Sem aceite (reserva do administrador)" para uma reserva que você inseriu manualmente.
- **Comprovante de pagamento:** exibido somente quando o cliente enviou um comprovante de transferência bancária. Consulte [Comprovante do cliente](#customer-receipt).
- **Reembolso:** o estado do reembolso e as ações de reembolso. Consulte [Cancelamento e reembolso](#cancellation-and-refund).
- **Enviar e-mail ao cliente:** consulte [Enviar e-mail ao cliente](#send-email-to-customer).

**Coluna da esquerda**
- **Editar detalhes da reserva:** referência e tipo da reserva, veículo, data e hora de retirada e devolução, status, serviços adicionais com quantidades e observações especiais. Não há campo para número de passageiros (um valor já armazenado é mantido).
- **Gerenciamento de pagamentos:** valores, status do pagamento, prazos, histórico de pagamentos, histórico da reserva e inclusão de notas (abaixo).
- **Documentos** e **Entrega e devolução** (desde a 6.6.0): o contrato de aluguel da reserva, os registros de aviso de pagamento antecipado, os registros de entrega e devolução e o bloqueio de retenção. Consulte [Documentos de aluguel](../03-features-usage/rental-documents.md). Eles não estão disponíveis em uma reserva que ainda não foi salva.

As caixas podem ser arrastadas e o layout é memorizado por usuário; a ordem acima vale até você reorganizá-las.

**Selos de status do pagamento** na caixa Gerenciamento de pagamentos: Pago é verde; Parcialmente pago, Pendente e Verificação pendente são amarelos; Não pago, Falhou e Cancelado são vermelhos; Reembolsado e Parcialmente reembolsado são azuis.

### O veículo está na lixeira

Se o veículo da reserva foi movido para a lixeira ou não está mais publicado, a lista de veículos ainda o mostra como selecionado com "— Na lixeira" ao lado do nome, e uma nota abaixo informa que os clientes não podem mais abrir a página dele e que você pode restaurá-lo pela lista de veículos ou escolher outro veículo. Escolher outro veículo oculta a nota.

### Alterar o veículo

Você pode mover uma reserva para outro veículo com **Atualizar**. O que acontece depende do dinheiro:

- **Nada pago ainda:** a reserva é tratada como feita no novo veículo e assume as condições de pagamento restante desse veículo. Em um veículo cujo valor restante é pago on-line, ela se torna uma reserva de pagamento integral paga por link de pagamento.
- **Um pagamento recebido ou em andamento** (por exemplo, uma transferência bancária em espera, uma finalização de compra ainda não concluída ou um pagamento com cartão que pode ser tentado novamente): a reserva mantém as condições sob as quais foi paga, e o valor restante não se perde. Você pode movê-la para outro veículo do mesmo tipo: seus próprios veículos entre si, ou veículos de fornecedores entre si. Com o MHM Rentiva Pro 6.7.2, a reserva de um fornecedor só pode ser movida para veículos do mesmo fornecedor; a mudança para o veículo de outro fornecedor é recusada com "Uma reserva paga não pode ser movida para o veículo de outro fornecedor. Cancele-a e crie uma nova reserva." (ou, enquanto um pagamento estiver em andamento, um aviso para aguardar o pagamento ou cancelar o pedido dele).
- **Entre seus próprios veículos e veículos de fornecedores**, uma reserva com dinheiro recebido ou a caminho não é movida. O veículo continua o mesmo, o restante do formulário é salvo e um aviso pede para aguardar o pagamento ou cancelar o pedido dele ou, no caso de uma reserva paga, para cancelá-la e criar uma nova.

### Datas e dias fechados

A data e a hora de devolução devem ser posteriores à retirada. Caso contrário, o navegador impede o salvamento e, se um intervalo inválido ainda assim chegar ao servidor, ele não é salvo e as datas permanecem inalteradas. Se o veículo tiver dias fechados no período, a reserva é salva e um aviso os informa.

### Comprovante do cliente {#customer-receipt}

Quando o cliente envia um comprovante de transferência bancária, a caixa **Comprovante de pagamento** mostra o arquivo (**Ver / Baixar**), seu status (Enviado, Aprovado ou Rejeitado), uma **Nota do administrador** e os botões **Aprovar comprovante** e **Rejeitar comprovante**.

---

## 🔄 Quando o preço é recalculado

**Atualizar** recalcula o preço somente quando algo que o afeta foi alterado: o veículo, a data ou a hora de retirada ou de devolução, ou os serviços adicionais e suas quantidades. Se você alterar apenas o status ou uma nota de uma reserva paga, o total e as linhas de serviços adicionais permanecem como estão.

Quando o preço muda:
- **O valor já recebido é mantido.** Se você prolongar uma reserva paga ou torná-la mais cara, ela se torna uma reserva com sinal: o que foi pago é o sinal, a diferença é o **Valor restante**, e você o recebe com **Processar valor restante** ou enviando um link de pagamento.
- **Um novo total menor que o valor recebido não é salvo.** O veículo, as datas e os serviços adicionais permanecem como armazenados (as notas e os demais campos são salvos) e uma mensagem pede que você cancele a reserva, reembolse o pagamento e crie uma nova reserva.
- **O total não pode ser alterado** enquanto existir um link de pagamento do valor restante para a reserva, quando uma reserva reembolsada passaria a ter um total maior, quando a reserva foi paga em mais de uma moeda ou em uma moeda diferente da moeda da loja, ou quando foi paga em um pedido que também contém outras reservas ou produtos. A mensagem informa qual caso se aplica; para alterar o preço nesses casos, cancele a reserva e crie uma nova.

Para uma reserva com sinal que não foi paga (nenhum pagamento recebido, nenhum pedido do WooCommerce), um sinal percentual acompanha o novo total na taxa com que a reserva foi feita: um sinal de 10% continua sendo 10% do novo total, e o valor restante é registrado de acordo. A taxa de sinal atual das configurações não é aplicada a uma reserva existente.

**Lojas que inserem preços sem impostos.** Quando uma reserva desse tipo é reprecificada após o pagamento do sinal, o valor restante leva em conta o imposto do sinal, e a tela de edição aceita todo novo total válido. Quando o MHM Rentiva calcula quanto dinheiro ficou retido após um reembolso, ele considera o reembolso sem o imposto. Um sinal de valor fixo, uma reserva vinculada a um pedido ou uma reserva com pagamento mantém o sinal como está; apenas o valor restante acompanha o novo total.

---

## 💰 Sinal e pagamento restante

A caixa **Gerenciamento de pagamentos** mostra o **Tipo de pagamento** (Sinal ou Pagamento integral), o **Método de pagamento** (On-line ou Off-line), o **Valor total**, o **Valor do sinal**, o **Valor restante**, os **Dias de aluguel** e o **Tipo de sinal**, seguidos do status do pagamento, da **Política de cancelamento** (o prazo e se a reserva ainda pode ser cancelada) e do **Prazo de pagamento**.

Uma reserva com sinal cujo sinal foi pago, mas que ainda tem saldo devedor, mostra **Parcialmente pago** na caixa e na lista. Uma reserva feita antes da existência do sistema de sinal mostra uma nota informando que as informações de sinal não estão disponíveis.

**Botões:**
- **Marcar pagamento como recebido:** para uma reserva Pendente ou Confirmada e ainda não paga (por exemplo, uma transferência bancária que você verificou). Ele marca o pagamento como recebido e confirma a reserva.
- **Processar valor restante:** para uma reserva com sinal cujo sinal foi pago e que ainda tem saldo. Ele registra o saldo como recebido; a reserva passa a Confirmada, ou Concluída se o aluguel já terminou.
- **Enviar link de pagamento:** envia ao cliente por e-mail um link de pagamento do valor restante. Ele não é oferecido quando o sinal foi pago fora do WooCommerce; nesse caso, use **Processar valor restante**.
- **Cancelar sem reembolso:** somente em uma reserva cujo valor restante é pago on-line (consulte [Pagamento restante](../02-core-configuration/payments.md#remaining-payment)), depois que o prazo do cliente para pagar se esgotou. Você deve informar um motivo para o histórico da reserva; uma solicitação sem motivo é recusada ("Informe primeiro o motivo para o histórico da reserva."). O que o cliente pagou é retido e o cliente recebe o e-mail de cancelamento.

Em uma reserva cujo valor restante é pago on-line, **Marcar pagamento como recebido** e **Processar valor restante** não são exibidos, e o cliente não pode enviar um comprovante: todo pagamento passa por um pedido do WooCommerce. Se ainda houver dinheiro devido após a entrega do veículo, a caixa mostra uma linha **Dívida em aberto**; envie um link de pagamento ao cliente.

**Reservas canceladas e encerradas** (desde a 6.6.1)

- **Processar valor restante** e **Marcar pagamento como recebido** ficam ocultos em uma reserva cancelada, reembolsada, de não comparecimento ou na lixeira, e uma solicitação enviada mesmo assim é recusada. Reabra a reserva primeiro.
- Quando **Processar valor restante** registra o restante, uma reserva entregue (em andamento) ou concluída mantém seu status; uma reserva pendente ou confirmada passa a Confirmada, ou Concluída se o aluguel já terminou. Uma reserva pendente só é confirmada enquanto o veículo ainda estiver livre nas datas dela.
- **Marcar pagamento como recebido** também aparece enquanto uma reserva aguarda pagamento e enquanto um comprovante de pagamento aguarda verificação. Ele fica oculto depois que a reserva é entregue ou encerrada.

### Solicitações de aluguel: pagamento na retirada {#rental-requests}

Com [Pagamento na retirada](../02-core-configuration/payments.md#pay-at-pickup), uma reserva feita no site chega como solicitação e nada é pago on-line.

| Na lista | Significado |
| :--- | :--- |
| **Pendente**, com "até …" abaixo | A solicitação aguarda sua resposta. A linha tem **Aprovar** e **Recusar**. |
| **A pagar na retirada** | Nada foi pago ainda. O valor total está em **Valor restante**. |
| **Pagamento não marcado** | O horário de retirada passou e ninguém marcou o pagamento. |
| **Pago** | Você marcou o pagamento como recebido. |

A caixa **Gerenciamento de pagamentos** mostra apenas o próximo passo necessário para a reserva: **Aprovar solicitação** e **Recusar solicitação**, depois **Marcar pagamento como recebido**, depois **Desfazer a marcação de pagamento**.

- **Reservas que você insere manualmente** para seus próprios veículos seguem as mesmas regras enquanto esse tipo de pagamento estiver selecionado: o valor total é devido na retirada, e nenhum sinal ou link de pagamento é oferecido. Elas não têm prazo; uma reserva Pendente bloqueia o veículo até você alterá-la.
- **Uma solicitação paga que não pôde ser aprovada.** Se você marcar o pedido como pago no WooCommerce enquanto as datas já estiverem ocupadas, a reserva permanece Pendente e a caixa informa o motivo. Altere as datas ou o veículo pelo mesmo preço e aprove-a, ou recuse-a e devolva o dinheiro em mãos.
- **Um veículo entre vários:** recusar ou cancelar uma reserva de uma solicitação não afeta as demais.

### O cliente paga o valor restante

Para uma reserva com sinal, o cliente pode clicar em **Pagar valor restante** em **Minha conta**, nos detalhes da reserva. Um pequeno pedido do WooCommerce é criado para o valor em aberto e o cliente o paga com qualquer método de pagamento ativo no seu site. Se o sinal foi pago fora do site, a página informa que você entrará em contato com o cliente para receber o saldo. Se o valor restante for pago na retirada e o sinal ainda não tiver sido recebido (nenhum pagamento registrado e nenhum pedido do WooCommerce pago), o botão não é exibido e o cliente lê "Seu sinal ainda não foi recebido. Entraremos em contato sobre o pagamento."; você ainda pode enviar um link de pagamento pela caixa do sinal.

- Somente o link de pagamento atual da reserva aceita pagamento. Um link mais antigo informa que o valor não está mais atualizado e que o cliente deve pedir um novo. Um cartão recusado pode ser tentado novamente no mesmo link.
- Se o pedido do pagamento restante falhar ou for cancelado, a reserva não é cancelada. Se um pedido restante pago for cancelado depois, o dinheiro permanece nesse pedido; cabe a você reembolsá-lo ou restaurá-lo.
- Um pagamento pelo link atual quita o saldo somente quando cobre o valor total devido. Um pedido pago antes que volte a ficar pago (por exemplo, de Em espera ou Cancelado) nunca apaga uma dívida adicionada depois; um aviso informa que o pagamento dele foi recebido antes da mudança de status. Um link criado pela 6.3 ou anterior segue a mesma regra; em uma loja com impostos, um link antigo desse tipo pode gerar esse aviso.
- Se chegar um pagamento de um valor que não está mais atualizado, o valor restante não é zerado. Um aviso permanece na tela de edição da reserva com o número do pedido, o valor recebido e o valor restante, até você clicar em **Já verifiquei**; corrija o saldo manualmente.

:::info Alterado na 6.4.0
Um link de pagamento do valor restante criado antes da atualização pode ser recusado na finalização da compra por causa de diferenças de impostos ou de moeda. Nesse caso, o cliente pede um novo link.
:::

**Dinheiro de um link de pagamento substituído** (desde a 6.6.1)

- Quando uma reserva cujo restante é pago na retirada é reprecificada, um novo link de pagamento é criado e o antigo não é cancelado. Um pagamento pelo link antigo continua sendo recusado, mas, se um pagamento já tiver sido iniciado e for concluído depois, esse dinheiro conta para o valor pago e reembolsável da reserva.
- A equipe vê um aviso que identifica o pedido ("um pagamento chegou pelo pedido #N, que não tem mais um link de pagamento; verifique-o"). Um pedido pago assim substitui um pagamento que você registrou manualmente, por isso verifique-o quando vir o aviso.
- Enquanto esse pedido permanecer pago, o dinheiro que você registrou manualmente na reserva deixa de ser contado, e um reembolso feito no pedido substitui um reembolso registrado manualmente. O aviso informa isso.
- Reembolsar os dois pedidos no WooCommerce registra o total no registro de reembolso da reserva.
- Um link antigo não pago e abandonado não impede mais a alteração do veículo ou do fornecedor. Um pedido antigo que aguarda uma transferência bancária ainda impede: cancele esse pedido se a transferência não for chegar.
- Em **Minha conta**, a linha do tempo da reserva lista os pedidos de pagamento restante como **Saldo pago**, também quando o primeiro pedido foi o que foi pago.

---

## 🧾 Histórico da reserva

A caixa **Gerenciamento de pagamentos** termina com o **Histórico da reserva**.

- **Adicionar nota:** escreva uma nota, escolha o **Tipo** (**Nota** ou **Contato com o cliente**) e clique em **Adicionar nota**. Uma nota vazia é recusada sem bloquear **Atualizar**, e o resultado é exibido dentro da caixa. O MHM Rentiva registra sozinho as linhas de status, pagamento e sistema.
- **Histórico:** do mais recente para o mais antigo, cada linha com seu tipo (Nota, Alteração de status, Atualização de pagamento, Contato com o cliente, Sistema), data e o nome em "Por". As linhas registradas pelas tarefas automáticas mostram **Sistema**. Somente as cinco mais recentes ficam abertas; as demais ficam em "+ N entradas a mais".
- Cada alteração de pagamento é uma linha, por exemplo "Pagamento: Pendente → Parcialmente pago". A aprovação do sinal, o pagamento restante, um pedido do WooCommerce, um reembolso, um cancelamento automático, uma reprecificação em **Atualizar** e uma alteração do tipo de pagamento registram uma linha desse tipo.
- Outras linhas: o encerramento da entrega em mãos de um reembolso, o motivo quando nenhum reembolso é devido, um e-mail enviado ao cliente e a criação ou o envio por e-mail do link de pagamento do valor restante.
- As notas são incluídas na exportação de dados pessoais do cliente. A linha do tempo de Minha conta do cliente não mostra as linhas de pagamento.

---

## ❌ Cancelamento e reembolso {#cancellation-and-refund}

**Cancelar reserva**, na caixa **Status da reserva**, cancela uma reserva Pendente ou Confirmada. Ele inicia o reembolso do que foi pago (exceto em um [pedido compartilhado](#shared-orders)) e envia uma notificação ao cliente e ao administrador. Um aluguel que já começou não pode ser cancelado aqui.

Escolher **Cancelado** na lista **Status** e clicar em **Atualizar** faz exatamente o mesmo. Outras alterações feitas no formulário ao mesmo tempo não são salvas, e a tela informa isso ("edite a reserva primeiro e depois cancele"). Um usuário sem permissões financeiras não vê **Cancelado** na lista de status.

**Prazo para cancelamento.** O prazo é contado regressivamente a partir da retirada (**Configurações › Reserva › Prazo para cancelamento (horas)**). Depois dele, o cliente não pode cancelar. O cancelamento feito pelo administrador ignora o prazo e reembolsa todo o saldo reembolsável, exceto em um [pedido compartilhado](#shared-orders). Na caixa Gerenciamento de pagamentos, as frases "Esta reserva pode ser cancelada." e "O prazo para cancelamento expirou." aparecem somente em reservas abertas; as canceladas, concluídas e reembolsadas mantêm apenas as linhas de prazo.

**Caixa Reembolso.** A primeira linha é **Status do reembolso:** (por exemplo, Reembolso em andamento, Aguardando entrega em mãos, Entrega em mãos confirmada, Reembolsado pelo gateway de pagamento, Nenhum reembolso era devido).
- **Processar reembolso** aparece para uma reserva cancelada com saldo reembolsável; ele conclui o reembolso ou tenta novamente. Se parte do dinheiro já tiver sido devolvida, ele oferece o restante.
- Uma reserva paga pelo WooCommerce que não está cancelada mostra "Ele pode ser reembolsado na tela do pedido do WooCommerce."
- Para dinheiro off-line, a caixa lista **Canal**, **Pago**, **Já reembolsado** e **Restante reembolsável**.

**Entrega em mãos (dinheiro, transferência bancária).** Quando o reembolso é devolvido em mãos, o status mostra **Aguardando entrega em mãos**. Depois de entregar o dinheiro, digite opcionalmente uma **Referência do pagamento (opcional)** e clique em **Confirmar entrega em mãos**. O histórico da reserva registra isso e, quando uma referência é informada, o cliente recebe um e-mail dizendo que o reembolso foi entregue com essa referência. Para um reembolso devolvido em mãos, o cliente recebe o e-mail do MHM Rentiva "o reembolso será entregue a você manualmente", e não o e-mail "pedido reembolsado" do WooCommerce; quando o e-mail do MHM Rentiva está desativado ou não há endereço, o do WooCommerce é mantido. Um reembolso devolvido pelo gateway de pagamento mantém o e-mail do WooCommerce.

**Requer revisão.** Quando um cancelamento automático encontra um pedido pago e nenhum dinheiro foi movimentado, o status mostra **Requer revisão**. **Cancelar e iniciar o reembolso** cancela e inicia o reembolso. **Nenhum reembolso é devido** encerra a revisão; você deve escrever o motivo em **Por que nenhum reembolso é devido?**, e ele é registrado no histórico. Se a reserva já estiver cancelada, reembolse primeiro o pedido pago na tela do pedido do WooCommerce. Em um [pedido compartilhado](#shared-orders), reembolse apenas a linha desta reserva.

Desde a 6.6.0, uma reserva também passa para **Requer revisão** quando você cancela o pedido pago dela no WooCommerce (consulte [Pedidos pagos cancelados e revisão de reembolso](../02-core-configuration/payments.md#-cancelled-paid-orders-and-refund-review)). Enquanto houver reservas aguardando, a lista de reservas mostra um aviso permanente com o número de reservas em espera, por exemplo "1 reserva está aguardando uma revisão de reembolso: ela contém dinheiro pago que precisa da sua decisão", e um link para a lista filtrada por elas.

### Um pedido com várias reservas ou produtos {#shared-orders}

Um cliente pode pagar dois aluguéis, ou um aluguel e um produto da loja, em um único pedido. Desde a 6.10.0, **cancelar uma dessas reservas reembolsa apenas a parte dela**, pela forma de pagamento do pedido, e não afeta as outras reservas. A caixa **Reembolso** mostra o valor antes de você cancelar. Uma forma de pagamento que não consegue devolver o dinheiro sozinha, como uma transferência bancária, deixa a parte como **Aguardando entrega em mãos**.

**Quando uma pessoa decide.** Se a parte não puder ser calculada com certeza, nada é reembolsado automaticamente. Com o Pro, isso também acontece quando o pedido contém a reserva de outro fornecedor. A reserva cancelada então aguarda você em **Requer revisão**:

1. Abra a reserva. A caixa **Reembolso** identifica cada pedido e o valor que pertence a esta reserva, por exemplo "Pedido #123, apenas a linha desta reserva: …".
2. Siga esse link até a tela do pedido do WooCommerce e reembolse **a linha desta reserva**, com esse valor. Não reembolse o pedido inteiro.
3. Volte à reserva. O que a caixa mostra agora depende de quem enviou o dinheiro:
   - O método de pagamento o devolveu: **Requer revisão — o pagamento desta reserva foi reembolsado**. Não há mais nada a pagar.
   - O WooCommerce apenas o registrou (o botão de reembolso manual, uma transferência bancária): **Requer revisão — o reembolso está registrado; confira se o dinheiro foi enviado**. Verifique se o valor chegou ao cliente; se não chegou, transfira-o manualmente. Não registre o reembolso novamente.
4. Escreva uma nota curta e clique em **Encerrar a revisão**. O histórico da reserva registra isso.

**Sempre reembolse uma linha.** Um valor informado sem escolher uma linha não é atribuído a nenhuma reserva, e as reservas desse pedido são colocadas em revisão de reembolso. O pedido recebe uma nota. Se o dinheiro era destinado a uma reserva, exclua esse reembolso e informe-o novamente na linha dessa reserva com o botão de reembolso manual: ele não envia o dinheiro uma segunda vez.

Minha conta, os e-mails e as telas de reserva mostram o que foi pago e reembolsado para aquela reserva, não para o pedido inteiro.

**O reembolso foi enviado, mas não há registro dele no pedido.** Você vê isso quando a forma de pagamento enviou o dinheiro e o WooCommerce não conseguiu salvar o reembolso. Não reembolse de novo: confira na forma de pagamento e depois registre manualmente no pedido. Até lá, o MHM Rentiva não inicia nenhum outro reembolso nesse pedido.

**Reembolso pela tela do pedido do WooCommerce.** Se um pedido for reembolsado integralmente ali:
- Uma reserva que não começou (Pendente, Pagamento pendente, Confirmado) é cancelada e as datas dela são liberadas; o status do pagamento passa a Reembolsado.
- Um aluguel concluído permanece como **Reembolsado**.
- Um aluguel em andamento mantém suas datas, porque o veículo está com o cliente; você mesmo o encerra.
- O cliente recebe um único e-mail de reembolso, e nenhum e-mail separado de "reserva cancelada".

**Um reembolso que só é concluído em parte** (desde a 6.6.1). Quando um reembolso que abrange vários pedidos só é bem-sucedido em parte, a tela mostra um aviso amarelo com o valor devolvido, em vez de uma falha em vermelho, e a página não é recarregada sozinha. Verifique na caixa de reembolso o que ainda é devido.

**Um pedido que ainda não foi pago.** Desde a 6.9.0, cancelar uma reserva de um pedido desse tipo remove apenas a linha dela; o cliente paga o restante. O pedido recebe uma nota. Se o cliente já tiver iniciado um pagamento nesse momento, ele ainda pode chegar com o valor anterior: compare o total do pedido com o seu provedor de pagamento. O WooCommerce não reembolsa mais do que o total do pedido, então devolva a diferença no painel do provedor de pagamento.

---

## ✉️ Enviar e-mail ao cliente {#send-email-to-customer}

A caixa **Enviar e-mail ao cliente** mostra o nome e o e-mail do cliente e, em seguida:
1.  **Tipo do e-mail:** **Confirmação da reserva**, **Lembrete da reserva**, **Cancelamento da reserva** ou **Mensagem personalizada**.
2.  **Assunto** e **Mensagem:** escolher um tipo preenche ambos a partir do modelo correspondente em **Configurações → Modelos de e-mail**; você pode editá-los antes de enviar (mudar o tipo novamente pede confirmação antes de substituir suas edições). **Mensagem personalizada** começa vazia e exige assunto e mensagem.
3.  **Enviar e-mail.**

O tipo **Cancelamento da reserva** preenche o assunto e a mensagem e envia. Se o cliente desativou as notificações automáticas, a caixa informa isso; um e-mail enviado aqui é enviado mesmo assim. Um e-mail enviado é registrado no histórico da reserva.

---

## 🆔 ID de exibição

As listas e os widgets de reservas mostram o número do pedido do WooCommerce quando a integração com o WooCommerce está ativa; caso contrário, mostram o número próprio da reserva. Assim, o número que o cliente vê é o mesmo do painel administrativo.

---

### Resumo da seção
- Filtre a **lista** por status, pagamento, método, ID da reserva ou placa, ou mude para o **Calendário**.
- **Nova reserva** registra solicitações por telefone e presenciais; as reservas off-line que você insere nunca são canceladas automaticamente.
- **Atualizar** reprecifica somente quando um dado que afeta o preço muda e nunca reduz o valor recebido.
- Acompanhe sinais e saldos em **Gerenciamento de pagamentos**; use **Processar valor restante** ou **Enviar link de pagamento**.
- **Cancelar reserva** e **Cancelado + Atualizar** fazem a mesma coisa e iniciam o reembolso, exceto em um pedido compartilhado com outras reservas ou produtos.
- O **Histórico da reserva** registra toda alteração de pagamento, status e e-mail.

### Histórico de alterações
| Data | Versão | Nota |
| :--- | :--- | :--- |
| 02.01.2027 | 6.10.0 | Uma reserva cancelada reembolsa a parte dela em um pedido compartilhado; um reembolso que foi enviado, mas não está no pedido, é indicado e não é enviado de novo. |
| 29.12.2026 | 6.9.0 | Solicitações de aluguel: aprovar ou recusar, marcar o pagamento e desfazer a marcação. |
| 27.12.2026 | 6.8.0 | Cancelar uma reserva de um pedido compartilhado não reembolsa mais o pedido: reembolse a linha dela e depois encerre a revisão. |
| 23.12.2026 | 6.7.0 | Limites de dias de aluguel para reservas inseridas ou alteradas pela equipe, **Salvar fora das regras de aluguel** e a linha Diferença por dia. |
| 15.12.2026 | 6.6.2 | O aviso de pagamento por um link de pagamento restante substituído também informa que o dinheiro e os reembolsos registrados manualmente são substituídos pelo pedido pago. |
| 15.12.2026 | 6.6.1 | Botões de pagamento ocultos em reservas canceladas, reembolsadas, de não comparecimento e na lixeira; registrar o restante mantém o status de uma reserva entregue ou concluída; **Marcar pagamento como recebido** também em reservas aguardando pagamento; reembolso parcial exibido como aviso; dinheiro de um link de pagamento restante substituído contabilizado e reembolsado; **Saldo pago** na linha do tempo de Minha conta. |
| 14.12.2026 | 6.6.0 | Aviso de revisão de reembolso e lista filtrada, método de pagamento real na lista, caixas Documentos e Entrega e devolução, reservas retidas ignoradas ao mover para a lixeira e excluir em massa. |
| 03.12.2026 | 6.5.2 / Pro 6.7.2 | Cancelar sem reembolso também exige um motivo no servidor; sem Pagar valor restante antes do recebimento do sinal; uma reserva paga permanece com seu fornecedor (Pro). |
| 02.12.2026 | 6.5.1 | Ordem da visualização de calendário pela retirada mais próxima; colunas ID, Tipo e Sinal ocultas por padrão; valor restante riscado. |
| 01.12.2026 | 6.5.0 | Pagamento restante on-line na tela de edição (Cancelar sem reembolso, botões ocultos), alteração do veículo com pagamento em andamento, reprecificação sem impostos, regra do pedido de pagamento restante e o botão Exportar (Pro). |
| 18.11.2026 | 6.4.0 | Cartões, filtros e calendário da frota na lista de reservas; layout das telas de nova reserva e de edição; caixa Gerenciamento de pagamentos com histórico; regras de reprecificação; cancelamento e reembolso pela tela de edição; confirmação de entrega em mãos; reservas manuais off-line não são mais canceladas automaticamente. |
| 23.04.2026 | 4.27.2 | Documentação sincronizada com a versão atual do plugin. |
| 27.03.2026 | 4.23.0 | Informações de horário no pop-up do calendário, ID de exibição e hooks de status documentados. |
| 19.03.2026 | 4.21.2 | Lista de reservas, calendário, inserção manual e gerenciamento de pagamentos reescritos com base na interface real. |
| 18.03.2026 | 4.21.0 | Versão inicial criada. |
