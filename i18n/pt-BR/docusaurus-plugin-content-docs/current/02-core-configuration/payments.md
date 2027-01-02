---
id: payments
title: "Configuração de pagamentos"
sidebar_label: "Configurações de pagamento"
sidebar_position: 4
slug: /core-configuration/payments
---

![Versão](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Documentação](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Atualizado](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

O MHM Rentiva baseia suas operações financeiras no **WooCommerce**, a plataforma de e-commerce mais popular do mundo. Isso significa que você pode usar centenas de gateways de pagamento (Stripe, PayPal, iyzico etc.) sem nenhum desenvolvimento adicional.

---

## 💳 Cenários de fluxo de pagamento

O sistema gerencia pagamentos por meio de dois canais principais:

### 1. Pagamentos no frontend (cliente)
Todas as transações de aluguel feitas pelos clientes no seu site passam pelo carrinho do **WooCommerce**.
- **Processo:** o cliente seleciona um veículo > define as datas > clica em "Alugar agora" > o produto é adicionado ao carrinho > os dados do cartão são informados na página de pagamento.
- **Observação importante:** quando o cliente conclui o pagamento, o pedido do WooCommerce passa para "Processando" ou "Concluído"; com isso, a reserva do MHM Rentiva é automaticamente definida como "Confirmado".
- **Visitantes:** um visitante que não está conectado pode reservar sem conta. O formulário de reserva não pede nada a mais; o nome, o e-mail e o telefone dos dados de cobrança da página de pagamento são salvos na reserva.

### 2. Aparência das páginas de carrinho e de pagamento

As páginas de carrinho e de pagamento mostram as etapas da reserva e um resumo do aluguel (veículo, datas, detalhamento do preço) acima do formulário do WooCommerce. Os valores são identificados pelo que o cliente paga:

| Onde | Rótulo | Significado |
| :--- | :--- | :--- |
| Carrinho e página de pagamento | **A pagar agora** | O valor cobrado agora (o sinal ou o preço integral; 0 para uma [solicitação de aluguel](#pay-at-pickup)). |
| Resumo da reserva | **A pagar na retirada** | O valor restante pago quando o veículo é entregue. Quando o valor restante é pago on-line, essa linha mostra, por exemplo, **Online até 24 de dezembro de 2026 10:00**. |
| Página de agradecimento | **Sinal pago** / **Sinal a enviar** | A linha do sinal acompanha a situação do dinheiro: pagamento recebido ou transferência bancária ainda a ser enviada. |

Quando o carrinho contém um aluguel junto com outros produtos, as opções de pagamento na página de pagamento usam a cor de destaque do cartão do sinal. Desenvolvedores de temas: nesse caso, os tokens de destaque `--rvs-*` são declarados em `#payment`, então um tema os lê em `#payment` ou em um elemento abaixo dele.

### 3. Página de carrinho clássica

Quando o carrinho contém um aluguel, o MHM Rentiva mostra as páginas **clássicas** de carrinho e de pagamento do WooCommerce, mesmo que suas páginas usem o bloco Carrinho ou Finalização de compra, para que as etapas da reserva, o sinal e o valor restante sejam exibidos. Um carrinho apenas com produtos da loja mantém o bloco Carrinho, e um pedido sem reserva continua usando o bloco Finalização de compra.

- **Configuração:** MHM Rentiva > Configurações > aba Pagamento > **Página de carrinho clássica** (ativada por padrão). Desative-a somente se você personalizou o próprio bloco Carrinho.
- O carrinho clássico permanece até que esse carrinho seja esvaziado.
- Se a sua página de carrinho ou de finalização de compra usa um bloco, um administrador vê um aviso nas telas do MHM Rentiva e na página Plugins explicando isso. Clique em **Entendi, não mostrar novamente** para ocultá-lo; a escolha é salva por administrador.
- Com a configuração desativada, o bloco Finalização de compra ainda pode listar todos os métodos de pagamento para um aluguel, mas um método que não é permitido para aluguéis (veja abaixo) é recusado quando escolhido.

### 4. O pagamento na entrega não é oferecido para aluguéis

O método **Pagamento na entrega** do WooCommerce nunca é oferecido para um aluguel: um sinal pago na porta não é um sinal, e o restante é pago na retirada de qualquer forma. Isso vale para qualquer carrinho que contenha uma reserva, incluindo um carrinho misto (um pedido tem um único método de pagamento). A configuração de pagamento na entrega da sua loja não é alterada, então pedidos apenas da loja continuam com ela.

- Se o pagamento na entrega for o único método ativado, o cliente vê: "O pagamento na entrega não é oferecido para aluguéis, e nenhum outro método de pagamento foi configurado ainda. Entre em contato conosco para concluir sua reserva." Ative outro método (cartão, transferência bancária) em WooCommerce > Configurações > Pagamentos.
- Se o método for escolhido mesmo assim (por exemplo, no bloco Finalização de compra com a configuração de carrinho clássico desativada), ele é recusado com "O pagamento na entrega não está disponível para uma reserva. Escolha outro método de pagamento." e nenhuma reserva é feita.

### 5. Oferta de conta para visitantes

Enquanto houver um aluguel no carrinho, um visitante vê a caixa "Criar uma conta?" do WooCommerce na página de pagamento, mesmo que a configuração da sua loja para criação de conta na finalização da compra esteja desativada. Essa configuração da loja não é alterada e os demais carrinhos a seguem. Um visitante que cria uma conta vê a reserva em **Minha conta**; um visitante que não cria não tem página Minha conta, então a página de agradecimento e os e-mails são onde ele vê a reserva.

### 6. Escolher o mesmo veículo novamente

Se o mesmo veículo for enviado ao carrinho novamente com datas sobrepostas (por exemplo, o cliente pressiona o botão Voltar do navegador e clica em "Alugar agora" outra vez), a nova escolha **substitui** a linha anterior em vez de ser adicionada ao lado dela. O cliente vê: "Seu carrinho já continha "Veículo" para datas sobrepostas. Agora ele contém sua escolha mais recente (data - data)." O valor não é duplicado. Um veículo diferente, ou datas consecutivas (um aluguel devolvido quando o próximo é retirado), permanecem como linhas separadas.

Se ainda assim um carrinho acabar contendo o mesmo veículo duas vezes para datas sobrepostas, a página de pagamento não culpa outro cliente; ela diz: "Seu carrinho contém "Veículo" mais de uma vez para datas sobrepostas. Remova a linha extra para continuar."

Quando dois clientes disputam as mesmas datas, aquele que perde vê uma única mensagem informando que o veículo não está mais disponível para essas datas. Na página do carrinho, a linha é removida, com esse motivo exibido.

### 7. Pagamentos no backend (administração) e off-line
Usados para reservas criadas manualmente no painel de administração.
- **Recebimento em dinheiro:** se você recebe em dinheiro na entrega do veículo, pode marcá-lo como "Pagamento off-line" nos detalhes da reserva.
- **Transferência bancária:** funciona integrada ao método "BACS" (transferência bancária) do WooCommerce. Após um pedido por transferência, a página de agradecimento mostra um cartão **Sua transferência** com o número do pedido como referência, o valor a enviar (o total do pedido conforme cobrado pelo WooCommerce, incluindo impostos, cupons e taxas) e o valor a pagar na retirada. Um cliente conectado envia o comprovante da transferência a partir da reserva em Minha conta (**Enviar comprovante**); um visitante é solicitado a enviar o comprovante por e-mail, com o número do pedido, para o endereço de e-mail da loja. A reserva é confirmada assim que você aprova o pagamento.
  - **Prazo para pagar:** enquanto **Ativar cancelamento automático** estiver ativado (Configurações > Reserva), o cartão também mostra **Envie até** com o horário (o horário da reserva mais o **Prazo para pagamento (minutos)**) e a frase "Se o pagamento não for aprovado até lá, a reserva será cancelada automaticamente." O e-mail de reserva do cliente termina com o mesmo aviso, com data e hora ("Envie sua transferência até: …"); ele é adicionado mesmo quando você editou o corpo do e-mail e também quando você reenvia o e-mail pela tela da reserva. Ele não é exibido para uma transferência do valor restante, enquanto o cancelamento automático estiver desativado, ou para uma reserva que não é cancelada automaticamente (por exemplo, uma que você inseriu manualmente como off-line ou uma que aguarda uma revisão de reembolso).
  - **Os dados da sua conta (desde a 6.10.0):** o e-mail de confirmação e a reserva em Minha conta também mostram suas contas bancárias, a referência e o valor a enviar, para o primeiro pagamento e para o valor restante.
  - **Arquivo do comprovante:** JPG, PNG ou PDF, de até 5 MB (ou o limite de upload do servidor, se for menor). Um arquivo maior é recusado com "O comprovante é grande demais. O tamanho máximo é 5 MB."
- **Pedidos não pagos:** um pedido que não tem uma reserva por trás (por exemplo, uma página de pagamento que foi interrompida) não pode ser pago, então nenhum dinheiro pode chegar sem uma reserva.

![Cartão de transferência bancária na página de agradecimento](/img/docs/screens/thankyou-transfer-send-by.webp)

*Página de agradecimento: dados bancários e o cartão de transferência com "Envie até"*

### 8. Reserva em uma só página {#one-page-booking}

Desde a 6.10.0. Com **Reserva em uma só página** ativada em **MHM Rentiva > Configurações > aba Pagamento**, o botão **Reservar agora** de um carro com datas leva direto para a página de finalização de compra. Lá o cliente escolhe as datas e os extras, aceita o contrato de aluguel, informa seus dados e paga. Não há uma etapa de reserva separada.

- Ela fica **ativada em uma primeira instalação e desativada em um site que já usa o MHM Rentiva**, até você ativá-la.
- Nesse caso, o carrinho contém um aluguel por vez.
- Os aluguéis pagos na retirada, os traslados e os carrinhos com outros produtos mantêm as duas etapas.

---

## 💰 Sistema de sinal

O MHM Rentiva oferece uma lógica avançada de sinal (pagamento antecipado).
- **Configuração:** defina o sinal por veículo ou para todo o site em MHM Rentiva > Configurações > aba Pagamento: **Tipo de pagamento do aluguel** (*Pagamento integral obrigatório*, *Sinal (percentual)* ou [*Pagamento na retirada*](#pay-at-pickup)) e **Taxa de sinal (%)**. Um veículo com sua própria taxa de sinal usa essa taxa. O sinal padrão para todo o site é de 10%.
- **Como funciona:** se o custo total do aluguel do veículo for 1000 e o sinal estiver definido em 20%, apenas 200 aparecem no carrinho do WooCommerce. Os 800 restantes aparecem como **A pagar na retirada**, ou como **Online até 24 de dezembro de 2026 10:00** quando o valor restante é pago on-line (veja abaixo).
- **As duas partes sempre somam o total.** O valor restante é o total menos o sinal, então uma reserva com sinal nunca custa um centavo a mais que seu total.

:::tip Observação para desenvolvedores
A classe `DepositCalculator::calculate_deposit()` é usada para os cálculos do sinal. Essa classe também considera os serviços adicionais e os impostos.
:::

---

## ⏰ Pagamento restante: na retirada ou on-line {#remaining-payment}

Em uma reserva com sinal, **Pagamento restante** define como o restante é cobrado. Configure-o em **MHM Rentiva > Configurações > Gerenciamento de reservas**, em **Configurações de gerenciamento de tempo**.

| Opção | O que acontece |
| :--- | :--- |
| **Na retirada** (padrão) | O cliente paga o valor restante quando o veículo é entregue. É assim que o MHM Rentiva sempre funcionou. |
| **Online, até o fim do prazo de cancelamento gratuito** | O cliente paga o valor restante pelo seu site, por meio de um link de pagamento, antes do fim do cancelamento gratuito. Se não for pago até lá, a reserva é cancelada e o sinal não é reembolsado. |

O prazo de cancelamento gratuito é o **Prazo para cancelamento (horas)** na mesma seção. O prazo de pagamento é essa quantidade de horas antes da retirada.

Quando você salva a configuração como **On-line**, um aviso lista o que ela altera: você não pode mais marcar um valor restante como pago em dinheiro para seus próprios veículos (ele é pago por meio de um link de pagamento), reservas manuais nesses veículos são criadas integralmente com um link de pagamento em vez de um pagamento off-line, e a opção de sinal não é oferecida quando faltar menos que o prazo de cancelamento mais 24 horas para a retirada.

:::info Reservas existentes não mudam
Uma reserva registra suas condições de pagamento restante quando é feita: a política, as horas de cancelamento gratuito e o prazo. Alterar a configuração depois não afeta as reservas já existentes. Reservas feitas antes da 6.5.0 são pagas na retirada, como antes. Nenhuma etapa de banco de dados é executada na atualização.
:::

### O que o cliente vê

- **Página do veículo:** a linha do sinal diz "Pago na reserva; o restante on-line antes do fim do prazo de cancelamento gratuito."
- **Carrinho e página de pagamento:** a linha que antes mostrava **A pagar na retirada** mostra, por exemplo, **Online até 24 de dezembro de 2026 10:00**, com uma frase abaixo: "Se o restante não for pago até 24 de dezembro de 2026 10:00, a reserva será cancelada e o sinal não será reembolsado." O resumo da reserva, o cartão de transferência bancária e o e-mail de confirmação usam o mesmo texto.
- **Minha conta:** a reserva mostra até quando pagar e um botão **Pagar valor restante**. Ele abre um pedido do WooCommerce para o valor em aberto, pago com qualquer método de pagamento ativo no seu site.
- **E-mail:** um lembrete com o valor e o link de pagamento é enviado 24 horas antes do prazo.

O sinal só é oferecido quando há tempo para pagar o restante: quando faltar menos que as horas de cancelamento gratuito mais 24 horas para a retirada, o cliente paga o valor integral.

![Cartão de reserva da página do veículo com o restante on-line](/img/docs/screens/booking-card-remaining-online.webp)

*Página do veículo: o cartão de reserva com o sinal e "Online até …" para o restante*

![Finalização de compra com o restante on-line](/img/docs/screens/checkout-remaining-online.webp)

*Finalização de compra: o resumo da reserva com o sinal, o restante e seu prazo*

![Detalhe da reserva em Minha conta com Pagar valor restante](/img/docs/screens/account-booking-remaining.webp)

*Minha conta > detalhe da reserva: progresso, o prazo do restante e "Pagar valor restante"*

### O que você pode fazer como administrador

Na tela de edição da reserva, na caixa **Gerenciamento de pagamentos**:

- **Enviar link de pagamento** envia ao cliente, por e-mail, o link para o valor restante, a qualquer momento.
- **Cancelar sem reembolso** aparece assim que o prazo do cliente se esgota e o valor restante continua não pago. Informe o motivo (é obrigatório e vai para o histórico da reserva) e confirme. O cliente não é reembolsado e recebe o mesmo e-mail do cancelamento automático.
- **Marcar pagamento como recebido**, **Processar valor restante** e o envio de comprovante pelo cliente não são oferecidos nessas reservas, porque todo pagamento passa por um pedido do WooCommerce. A aprovação de um comprovante de transferência bancária também não é oferecida.

O MHM Rentiva também mostra avisos na lista de reservas e no painel para os casos que precisam da sua atenção: uma dívida não paga após a entrega do veículo, uma retenção que expirou sem pagamento, um pagamento que chegou após o cancelamento, uma transferência bancária ainda pendente após o prazo e uma reserva inserida manualmente que ninguém pagou. Cada um tem um link para as reservas correspondentes.

### O que acontece no prazo

- Uma reserva que ainda deve o valor restante é **cancelada sem reembolso**, e somente antes da retirada. O que o cliente pagou é retido, e o cliente recebe o e-mail de cancelamento.
- **Uma transferência bancária em espera adia o cancelamento.** Um pedido aguardando no WooCommerce como **Em espera** (uma transferência que você ainda não confirmou) não é cancelado automaticamente: confirme a transferência ou use **Cancelar sem reembolso**. Um pedido que está apenas **Pendente** não o adia.
- Uma reserva **não é cancelada pelo sistema** quando foi alterada sem que o cliente pedisse (você mudou a retirada, recalculou o preço ou a reabriu após um cancelamento). O cliente recebe um e-mail e tem pelo menos 24 horas para pagar ou cancelar sem custo. Depois disso, a decisão é sua.
- Uma reserva cujos pagamentos não podem ser distinguidos (um pedido que também contém outros itens, pagamentos em mais de uma moeda ou registros que não batem) fica retida para você em vez de ser cancelada, e nenhum reembolso é feito automaticamente. Resolva-a no WooCommerce.
- **Um pagamento que chega após o cancelamento não é aplicado** e não reabre a reserva. Você vê um alerta na reserva com **Reembolsar este pagamento** e **Reabrir a reserva**, e o cliente recebe um e-mail informando que o pagamento está em análise.

### Pago separadamente

Uma reserva cujo valor restante é pago on-line é paga sozinha:

- Ela não pode ser adicionada a um carrinho que contém outros itens, e nada mais pode ser adicionado junto a ela. O cliente vê "Esta reserva é paga separadamente. Conclua ou remova primeiro os outros itens do seu carrinho e depois adicione esta reserva novamente."
- **Cupons não podem ser usados** com ela por enquanto: "Cupons não podem ser usados com uma reserva cujo restante é pago on-line até um prazo."

### E-mails

Quatro e-mails para o cliente fazem parte desse fluxo. Cada um tem sua própria chave **Ativado** em **MHM Rentiva > Configurações > Modelos de notificação** (o texto deles não é editado ali): **Lembrete do pagamento restante (cliente)**, **Cancelada: pagamento restante não recebido (cliente)**, **Reserva alterada: pagamento restante (cliente)** e **Pagamento recebido após o cancelamento (cliente)**. O e-mail com o link de pagamento, **Link de pagamento do valor restante (cliente)**, é enviado quando você clica em **Enviar link de pagamento**. Consulte [Modelos de notificação](./notification-templates.md).

:::info MHM Rentiva Pro
Com o MHM Rentiva Pro 6.7.0, o veículo de um fornecedor sempre cobra o valor restante on-line, independentemente desta configuração. Consulte as páginas de fornecedores para ver o que os fornecedores e seus clientes veem.
:::

---

## 🤝 Pagamento na retirada: nenhum pagamento no site {#pay-at-pickup}

Desde a 6.9.0. Se você recebe o valor total ao entregar o veículo, escolha **Pagamento na retirada**. O site então não pede cartão, transferência bancária nem sinal. O visitante envia uma **solicitação de aluguel**, você a aprova ou recusa, e a reserva se torna definitiva assim que você a aprova. A configuração vem desativada por padrão.

:::warning Antes de ativar
- **Usuários do MHM Rentiva Pro: atualizem primeiro o Pro para a versão mais recente** e só então ativem isto. Uma versão mais antiga do Pro conta como receita solicitações que ninguém pagou.
- Consulte a receita nos **relatórios do próprio MHM Rentiva**. O WooCommerce Analytics também conta solicitações que ainda não foram pagas.
:::

### Ativar

1. Acesse **MHM Rentiva > Configurações > aba Pagamento** e defina **Tipo de pagamento do aluguel** como **Pagamento na retirada**.
2. Defina **Prazo para aprovar uma solicitação (horas)**: 24 por padrão, de 1 a 720. Uma solicitação que você não aprovar nesse prazo é cancelada, o veículo pode ser alugado novamente e o cliente recebe um e-mail. Se a retirada for antes, o prazo termina na retirada.
3. Salve. Se a tela informar que sua página de finalização de compra está faltando, clique em **Criar a página de finalização de compra**. Se informar que a página não está publicada, abra-a com **Editar a página** e publique-a. Sem essa página, os visitantes não podem enviar uma solicitação.

Um segundo alerta aparece quando algum dos três e-mails de uma solicitação para o cliente está desativado, porque nesse caso os clientes não teriam notícias suas.

![Pagamento na retirada nas configurações de pagamento](/img/docs/screens/pickup-settings-en.webp)

*Configurações > aba Pagamento com "Pagamento na retirada"*

Enquanto estiver ativado, as taxas de sinal de veículos individuais, a configuração **Pagamento restante** e o **Aviso de pagamento antecipado** não são usados para seus próprios veículos. Nada é excluído: eles voltam a funcionar quando você escolhe outro tipo de pagamento.

### Onde se aplica

Aplica-se aos aluguéis dos **seus próprios veículos**. Estes são pagos como antes, independentemente do que você escolher aqui:

- veículos de fornecedores (Pro),
- traslados,
- outros produtos da sua loja.

Eles não podem dividir o carrinho com uma solicitação de aluguel. O cliente é orientado a enviar ou remover a solicitação primeiro.

### O que o visitante vê

- **Página de finalização de compra:** o veículo, as datas e o preço, os dados do cliente e a caixa **Pagamento na retirada** no lugar dos métodos de pagamento. **A pagar agora** é 0 e o valor total fica **A pagar na retirada**. O botão mostra **Enviar solicitação de aluguel**.
- **Página de agradecimento:** "Recebemos sua solicitação", com o número da solicitação, as datas e o prazo até o qual você responderá.
- **Minha conta:** a reserva está **Pendente**, com **A pagar na retirada** abaixo do valor. Não há botão de pagamento.
- **Vários veículos** podem ser solicitados em uma única solicitação. Cada um é uma reserva própria: você aprova, recusa e marca o pagamento de cada um separadamente.

![Finalização de compra de uma solicitação de aluguel](/img/docs/screens/pickup-checkout-en.webp)

*Página de finalização de compra: a solicitação é enviada sem pagamento*

### Responder a uma solicitação

Uma solicitação aguarda na lista de reservas como **Pendente**, com o prazo final para resposta abaixo do status. Use **Aprovar** ou **Recusar** na linha, ou **Aprovar solicitação** e **Recusar solicitação** na caixa **Gerenciamento de pagamentos** da reserva.

- **Aprovar** confirma a reserva. Se as datas tiverem sido ocupadas nesse meio-tempo, a aprovação é recusada com o motivo: primeiro mova a reserva para outras datas ou outro veículo.
- **Recusar** cancela a reserva. O veículo pode ser alugado novamente.
- **Sem resposta no prazo:** a solicitação é cancelada automaticamente. Isso também funciona enquanto **Ativar cancelamento automático** estiver desativado.

O cliente recebe um e-mail para cada um desses casos. Os textos estão em [Modelos de notificação](./notification-templates.md).

![Caixa Gerenciamento de pagamentos de uma solicitação](/img/docs/screens/pickup-box-en.webp)

*Tela de edição da reserva: a solicitação aguarda sua resposta*

### Marcar o pagamento

Receba o valor ao entregar o veículo e depois clique em **Marcar pagamento como recebido** na caixa **Gerenciamento de pagamentos**. A partir daí, a reserva conta como receita.

- Uma reserva aprovada **não é cancelada por falta de pagamento**. Depois que o horário de retirada passar, a lista e a caixa mostram **Pagamento não marcado** até você marcá-lo.
- **Marcou por engano?** Clique em **Desfazer a marcação de pagamento**. O status da reserva não muda e ela deixa de contar como receita. Isso é possível enquanto nenhum reembolso estiver registrado.
- O preço de uma reserva paga não pode ser alterado. Desfaça a marcação primeiro.
- **O reembolso é entregue em mãos.** Você o registra na reserva; nenhum dinheiro é movimentado automaticamente, porque o site nunca recebeu nada.

### Proteção contra solicitações falsas

Enviar uma solicitação não custa nada e ela reserva o veículo até você responder, por isso há um limite para solicitações que ninguém respondeu:

- 5 para o mesmo endereço de e-mail ou conta, 10 para o mesmo endereço de internet,
- 10 veículos em uma solicitação.

Solicitações que expiraram sem resposta nos últimos 7 dias também contam. Se solicitações foram recusadas por causa do limite nos últimos 7 dias, a quantidade é exibida abaixo da configuração.

Isso dificulta o uso indevido; não é uma proteção completa. Para mais proteção, desative a finalização de compra como visitante em **WooCommerce > Configurações > Contas e privacidade**.

:::note Sites atrás de um proxy ou CDN
Se o seu site estiver atrás de um proxy como o Cloudflare, todos os visitantes podem parecer vir do endereço do proxy. Uma rede de hotel ou de escritório também compartilha um único endereço. Desenvolvedores podem indicar os cabeçalhos de proxy confiáveis com o filtro `mhmrentiva_trusted_proxy_ip_headers` e alterar os limites com `mhmrentiva_pickup_request_limits`; 0 desativa um limite.
:::

### Antes de voltar para uma versão anterior

O MHM Rentiva 6.8.x não reconhece solicitações: ele as contaria como receita e poderia cancelar as que não foram pagas. Antes de voltar, escolha outro tipo de pagamento, salve, responda às solicitações pendentes e marque os pagamentos que você recebeu.

---

## 🧾 Aviso de pagamento antecipado na finalização da compra

Desde a 6.6.0, você pode mostrar ao cliente o valor que ele concorda em pagar antecipadamente antes de fazer a reserva. Vem desativado por padrão; ative-o e escolha texto ou caixa de seleção em **Aviso de pagamento antecipado** nas [Configurações de reserva](./booking-settings.md#-prepayment-notice).

- O aviso fica acima do botão que confirma a reserva na finalização da compra e na página de pagamento de uma reserva paga posteriormente. O valor é o que deve ser pago agora: o sinal, em uma reserva com sinal; caso contrário, o preço integral.
- Ele não é exibido quando o cliente paga o valor restante.
- Com **O cliente marca uma caixa**, a reserva não pode ser feita até que a caixa seja marcada.
- Cada exibição é salva com a reserva e aparece na caixa **Documentos** dela (consulte [Documentos do aluguel](../03-features-usage/rental-documents.md)). Se o seu tema remover o aviso da página, o registro mostra "não verificado".
- A finalização da compra permanece na página clássica quando há um aluguel no carrinho, então o aviso aparece ali. Um pagamento enviado diretamente à Store API do WooCommerce, sem a página, precisa confirmar o pagamento antecipado na requisição quando o modo de caixa estiver ativado.

---

## 🔎 Pedidos pagos cancelados e revisão de reembolso {#-cancelled-paid-orders-and-refund-review}

Quando você cancela um pedido pago no WooCommerce, a reserva é cancelada junto e, se o pedido ainda contiver dinheiro que pode ser reembolsado, a reserva é enviada para **revisão de reembolso**. Desde a 6.6.0.

- Você recebe um e-mail, o pedido recebe uma nota e o histórico da reserva registra o fato. A revisão é a mesma descrita em **Requer revisão** em [Reservas](../03-features-usage/bookings.md#cancellation-and-refund): reembolse o pedido (em um pedido compartilhado, apenas a linha desta reserva) ou encerre a revisão com **Nenhum reembolso é devido** e um motivo.
- Uma revisão que você já encerrou com "Nenhum reembolso é devido" não é reaberta; em vez disso, o pedido recebe uma nota e o log recebe uma linha.
- Se o pedido for reaberto enquanto a revisão estiver aberta, a revisão permanece aberta.
- **Verificação de hora em hora.** Uma vez por hora, o plugin procura pedidos cancelados que ainda contêm dinheiro pago, incluindo pedidos cancelados antes desta versão. Ele nunca altera o status de uma reserva. Após atualizar para a 6.6.0, as primeiras verificações também percorrem pedidos cancelados mais antigos, então você pode receber um e-mail de revisão para cada um deles.
- **Aviso.** Enquanto houver reservas aguardando, a lista de reservas e o painel mostram um aviso permanente, por exemplo "1 reserva aguarda uma revisão de reembolso: ela contém dinheiro pago que precisa da sua decisão", com um link para a lista filtrada.

### Um pedido com várias reservas ou produtos

Desde a 6.10.0, cancelar uma reserva de um pedido assim **reembolsa apenas a parte dela**, pela forma de pagamento do pedido. As outras reservas e os outros produtos não são alterados. Quando a parte não pode ser calculada com certeza, nada é reembolsado automaticamente: a reserva aguarda em **Requer revisão**, e a caixa **Reembolso** dela indica o que fazer. As etapas estão em [Reservas](../03-features-usage/bookings.md#shared-orders).

### Um reembolso que foi enviado, mas não está no pedido {#refund-without-record}

Pode acontecer de a forma de pagamento enviar um reembolso, mas o WooCommerce não conseguir salvá-lo no pedido. Desde a 6.10.0, a caixa **Reembolso** da reserva então mostra **O reembolso foi enviado, mas não há registro dele no pedido**, e o MHM Rentiva não inicia nenhum outro reembolso nesse pedido.

**Não reembolse de novo.** Confira o reembolso na sua forma de pagamento e depois registre-o manualmente no pedido do WooCommerce.

---

## ⏱️ Prazo de pagamento e método de pagamento

- **O prazo de pagamento é contado a partir do horário da reserva** e é armazenado com a reserva. O cancelamento automático lê esse horário armazenado. Um cliente cujo cartão falha e que depois muda para transferência bancária recebe um prazo maior, nunca menor. As transferências bancárias usam o **Prazo para pagamento por transferência bancária (minutos)** quando você o define (consulte [Configurações de reserva](./booking-settings.md)).
- **Uma transferência bancária nunca espera além da retirada** (desde a 6.10.0). Quando a retirada chega antes do prazo de pagamento, o tempo termina na retirada.
- **O método de pagamento real é exibido.** A caixa **Gerenciamento de pagamentos** e a lista de reservas mostram o método de pagamento do pedido do WooCommerce, por exemplo o título do seu gateway de transferência bancária, em vez de um genérico "On-line".
- **A tela do pedido do WooCommerce** não lista mais as chaves internas do MHM Rentiva entre os campos personalizados; um link **Reserva: #N** leva você à reserva.

:::note Atualizando de uma versão anterior
Reservas abertas antes da atualização podem ser canceladas, uma única vez, alguns minutos antes do esperado, porque o prazo agora é contado a partir do horário da reserva.
:::

---

## 🔄 Alterações de preço e novas tentativas de pagamento {#price-changes-and-retries}

Desde a 6.7.0:

- **Um carrinho aberto acompanha o preço atual.** Se você alterar o [calendário de preços](../03-features-usage/pricing-calendar.md) enquanto um aluguel aguarda em um carrinho, o carrinho passa para o novo preço. Se o total mudou, ou se um sinal não é mais possível, o pedido é recusado uma vez com "O preço do seu aluguel mudou. Confira o novo total.", e o cliente vê o novo total antes de pagar. Um veículo cujo preço não pode ser calculado é identificado pelo nome.
- **Os limites de dias de aluguel também se aplicam no carrinho e na finalização da compra.** Se você aumentar o mínimo depois que um aluguel foi adicionado, a linha dele é removida do carrinho com uma mensagem. Um pedido pago nunca é recusado, e os traslados ficam isentos.
- **Após um pagamento recusado**, o cliente pode tentar novamente com o mesmo sinal ou alternar entre **Sinal** e **Pagamento integral**. O novo pedido recebe sua própria reserva. A primeira reserva não paga é cancelada, seu histórico registra o número do novo pedido e o cliente não recebe e-mail de cancelamento.
- **O sinal não é mais cobrado** quando falta menos de uma hora para a data de vencimento do valor restante, inclusive na página de pagamento do pedido. Nesse caso, o cliente paga o valor integral.
- **O botão do pedido aguarda** depois que o cliente alterna entre sinal e pagamento integral, até que o novo total esteja na página. Em um carrinho com outros produtos, **Sinal** permanece selecionado.
- **Um aluguel pago integralmente** é registrado sem sinal remanescente, na tela da reserva e no contrato de aluguel.
- **Quando um pedido falha ou fica em espera,** um aluguel em andamento mantém seu status, uma reserva cancelada continua cancelada e um pagamento que você registrou manualmente é mantido. O pedido recebe uma nota.

---

## 🔁 Detalhes de pagamento que vale a pena conhecer

- **Um cartão recusado não cancela a reserva.** A reserva aguarda o pagamento e o cliente pode pagar novamente com o link **Pagar** do WooCommerce. Ela só é cancelada automaticamente se nenhum pagamento chegar dentro do **Prazo para pagamento (minutos)** (consulte [Configurações de reserva](./booking-settings.md)).
- **Um traslado reservado tarde demais para sinal** (Pro): quando o valor restante do veículo é pago on-line, um traslado cujo início ocorre antes das horas de cancelamento gratuito mais 24 horas é pago integralmente, como um aluguel. Isso inclui o veículo de um fornecedor, que sempre cobra o valor restante on-line.
- **Mover uma reserva para outro veículo** enquanto o pagamento do sinal ainda está em andamento (por exemplo, uma transferência bancária em espera) mantém as condições de pagamento da reserva, e o valor restante não é perdido. Uma mudança entre seus próprios veículos e veículos de fornecedores aguarda até que o pagamento seja concluído ou que o pedido seja cancelado.
- **Um pedido de pagamento restante quita o saldo somente com dinheiro novo.** Um pagamento pelo link atual da reserva, no valor integral devido, quita o saldo. Um link desatualizado, ou um pedido pago novamente após um pagamento anterior, mantém o saldo como está e coloca um alerta na reserva até você clicar em **Já verifiquei**.
- **Lojas que informam preços sem impostos:** quando o preço de uma reserva é recalculado após o pagamento do sinal, o valor restante leva em conta o imposto do sinal, e os reembolsos são contados sem impostos quando o MHM Rentiva calcula quanto dinheiro reteve.
- **Um traslado no carrinho** mostra sua rota e o horário de retirada, sem data de devolução.
- **A página de agradecimento de um aluguel cancelado ou reembolsado** não diz mais que a reserva foi recebida e não mostra mais dados bancários para pagá-la.

---

## 🛠️ Métodos de pagamento compatíveis

Todos os plugins compatíveis com o WooCommerce funcionam com o MHM Rentiva. Os mais usados:
- **Globais:** Stripe, PayPal, Square.
- **Locais (Turquia):** iyzico, PayTR, Param.

---

![Configurações > aba Configurações de pagamento](/img/docs/screens/settings-payment.webp)

*MHM Rentiva > Configurações > aba Pagamento — tela de sinal e outras configurações*

---

---

### Resumo da seção
- **O WooCommerce é obrigatório** para pagamentos no frontend.
- Os aluguéis usam as páginas clássicas de carrinho e de pagamento; o **pagamento na entrega** não é oferecido para aluguéis.
- O recurso de **Sinal** permite cobrar pagamentos antecipados.
- O suporte a pagamento **off-line** está disponível para reservas criadas manualmente.
- **Pagamento na retirada** recebe solicitações de aluguel sem pagamento no site.
- A configuração **Pagamento restante** permite cobrar on-line o restante de um sinal, antes do fim do cancelamento gratuito.

### Registro de alterações
| Data | Versão | Observação |
| :--- | :--- | :--- |
| 02.01.2027 | 6.10.0 | Reserva em uma só página; uma reserva cancelada reembolsa a parte dela em um pedido compartilhado; reembolsos sem registro; dados bancários no e-mail e em Minha conta; o prazo da transferência termina na retirada. |
| 29.12.2026 | 6.9.0 | **Pagamento na retirada**: solicitações de aluguel sem pagamento no site. |
| 27.12.2026 | 6.8.0 | Várias reservas ou produtos em um pedido: cancelar uma nunca reembolsa o pedido; reembolse a linha da reserva. |
| 23.12.2026 | 6.7.0 | Alterações de preço em um carrinho aberto, limites de dias de aluguel na finalização da compra, nova tentativa de pagamento recusado, sinais tardios e pedidos com falha ou em espera. |
| 14.12.2026 | 6.6.0 | Aviso de pagamento antecipado, revisão de reembolso de pedidos pagos cancelados, verificação de hora em hora e aviso, prazo de pagamento contado a partir do horário da reserva, método de pagamento real e tela de pedido do WooCommerce mais limpa. |
| 03.12.2026 | 6.5.2 | Prazo para pagar no cartão de transferência bancária e no e-mail de reserva; limite de tamanho do comprovante. |
| 02.12.2026 | 6.5.1 | As opções de pagamento de um carrinho misto usam a cor de destaque do cartão do sinal. |
| 01.12.2026 | 6.5.0 | Adicionadas a configuração de pagamento restante (na retirada ou on-line), o que acontece no prazo, a regra de pagamento separado, cartão recusado, mudança de veículo e observações sobre impostos. |
| 18.11.2026 | 6.4.0 | Adicionados a configuração de página de carrinho clássica, os rótulos da página de pagamento, a regra de pagamento na entrega, a oferta de conta para visitantes e o cartão de transferência bancária. |
| 23.04.2026 | 4.27.2 | Tradução para o inglês adicionada. |
| 18.03.2026 | 4.21.2 | Conteúdo atualizado para o modelo híbrido. |
| 26.02.2026 | 4.21.0 | Versão inicial criada. |
