---
id: payment-troubleshooting
title: "Solução de problemas de pagamento e financeiros"
sidebar_label: "Problemas de pagamento"
sidebar_position: 30
---

![Versão](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Atualizado](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Objetivo
Um guia técnico para diagnosticar e resolver divergências entre os processos de pagamento (WooCommerce, iyzico, Stripe etc.) e o Ledger financeiro.
:::

# 💳 Solução de problemas de pagamento e financeiros

Erros de pagamento normalmente têm origem em conexões de API, mapeamentos de status ou bloqueios do banco de dados.

---

## 🛑 1. Códigos de erro comuns e soluções

### HTTP 400 / 401 (Bad Request / Unauthorized)
- **Motivo:** Chaves de API (chave pública/privada) inseridas incorretamente ou divergência entre o modo de teste e o modo de produção.
- **Solução:** Confirme as chaves e o "Modo de operação" na aba MHM Rentiva > Configurações de pagamento.

### HTTP 403 (Acesso negado)
- **Motivo:** Os endereços IP do provedor de pagamento podem estar bloqueados pelo firewall do servidor (WAF/Cloudflare).
- **Solução:** Adicione à lista de permissões as faixas de IP do provedor de pagamento (por exemplo, iyzico, Stripe).

### HTTP 500 (Erro do servidor)
- **Motivo:** Um erro de PHP ou conflito no banco de dados durante o processo de callback.
- **Solução:** Inspecione o arquivo `wp-content/debug.log` e depure os erros no método `WooCommerceBridge::handle_webhook()`.

---

## 🔄 2. Problemas de mapeamento de status

### Pagamento "Concluído", mas a reserva continua "Pendente"?
- **Verificação:** Certifique-se de que o status do pedido do WooCommerce seja `processing` ou `completed`.
- **Detalhe técnico:** O MHM Rentiva escuta os hooks de status do WooCommerce (`woocommerce_order_status_changed`). Se o acionamento automático não estiver ocorrendo, pode haver um conflito de plugins.
- **Solução:** Faça uma atualização manual do pedido e teste se o status do MHM Rentiva é sincronizado.

---

## 📖 3. Inconsistências no Ledger

### Tentativas de gasto duplo
- **Situação:** Uma solicitação de repasse aparece como aprovada, mas o saldo não foi reduzido.
- **Motivo:** `AtomicPayoutService` pode ter travado em um bloqueio de transação.
- **Solução:** Verifique via SQL se existe um registro na tabela `mhmrentiva_ledger` com o `UUID` correspondente.

### O crédito de comissão não foi criado?
- **Motivo:** O mecanismo de comissão (`CommissionEngine`) processa apenas reservas com o status `completed` (Viagem encerrada).
- **Solução:** Confirme se a reserva realmente foi encerrada e se o status dela é `completed`.

---

## 🛠️ 4. Teste de conexão da API (idempotência)

Uma chave `idempotency` é usada em todas as chamadas de API:
- **Diagnóstico:** Impede que a mesma solicitação de pagamento seja enviada várias vezes.
- **Solução:** Se você estiver recebendo um erro de callback, procure o valor `transaction_id` do provedor de pagamento em `AdvancedLogger` e verifique se há uma entrada duplicada.

## 🙋 5. Carrinho, página de pagamento e visitantes: perguntas frequentes

### Por que meu carrinho ou minha página de pagamento parece "clássico" quando uso o bloco Carrinho/Finalizar compra?
Enquanto houver um aluguel no carrinho, o MHM Rentiva exibe o carrinho clássico do WooCommerce e a página de pagamento clássica, para que as etapas da reserva, o sinal e o valor restante apareçam. Um carrinho apenas com produtos da loja mantém o bloco Carrinho. Para manter o bloco Carrinho, desative **Página de carrinho clássica** em MHM Rentiva > Configurações > aba Pagamento; consulte [Configurações de pagamento](../02-core-configuration/payments.md).

### Por que não há "Pagamento na entrega" para um aluguel?
Essa opção nunca é oferecida para uma reserva: um sinal pago na porta não é um sinal, e o valor restante é pago na retirada de qualquer forma. Pedidos apenas da loja mantêm essa opção. Se o pagamento na entrega for o único método ativado, ative cartão ou transferência bancária em WooCommerce > Configurações > Pagamentos. Se ele for escolhido mesmo assim (por exemplo, no bloco Finalizar compra com a configuração de carrinho clássico desativada), ele aparece na lista, mas é recusado ao ser escolhido, com a mensagem "O pagamento na entrega não está disponível para uma reserva. Escolha outra forma de pagamento."

### Por que há duas linhas para o mesmo veículo no carrinho, ou por que uma linha mudou?
Escolher o mesmo veículo novamente para datas sobrepostas (por exemplo, depois de usar o botão Voltar do navegador) substitui a linha anterior, e o cliente é avisado com "Seu carrinho já continha ... Agora ele contém sua escolha mais recente". O valor não é duplicado. Um veículo diferente, ou datas consecutivas, permanecem como linhas separadas. Se um carrinho ainda contiver o mesmo veículo duas vezes para datas sobrepostas, a página de pagamento exibe "Seu carrinho contém ... mais de uma vez para datas sobrepostas. Remova a linha extra para continuar." e o cliente remove a linha extra.

### Um cliente diz que o veículo ficou indisponível no momento do pagamento.
Outro cliente reservou essas datas primeiro. O cliente vê uma mensagem informando que o veículo não está mais disponível para as datas e, na página do carrinho, a linha é removida com esse motivo. Ele pode escolher outras datas ou outro veículo.

### Um botão diz "Entendi, não mostrar novamente". O que ele faz?
Ele oculta o aviso sobre páginas de carrinho ou de pagamento baseadas em blocos apenas para você; outros administradores continuam vendo o aviso. O aviso aparece somente nas telas do MHM Rentiva e na página Plugins.

### O cliente é um visitante sem conta. Como ele vê a reserva?
Na página de pagamento, um visitante vê a caixa **Criar uma conta?** do WooCommerce enquanto houver um aluguel no carrinho. Se ele criar uma conta, a reserva aparece em **Minha conta**. Sem uma conta, não há página Minha conta para ele; a página de agradecimento e os e-mails trazem os detalhes da reserva.

## 🙋 6. Pagamento restante online: perguntas frequentes {#remaining-payment-faq}

Estas perguntas se aplicam quando **Pagamento restante** está definido como **Online, até o fim do prazo de cancelamento gratuito**. Consulte [Pagamento restante](../02-core-configuration/payments.md#remaining-payment).

### Por que uma reserva foi cancelada sem reembolso?
O cliente não pagou o valor restante até o prazo (retirada menos **Prazo para cancelamento (horas)**). O que foi pago é retido, e o cliente recebeu o e-mail de cancelamento. O histórico da reserva informa o motivo. Se você quiser cancelar você mesmo uma reserva assim depois que o prazo do cliente terminou, use **Cancelar sem reembolso** na caixa **Gerenciamento de pagamentos**.

### O prazo passou e a reserva não foi cancelada.
O MHM Rentiva não cancela automaticamente quando uma transferência bancária do valor restante está **Em espera** no WooCommerce (confirme-a ou use **Cancelar sem reembolso**), quando a reserva foi alterada sem que o cliente pedisse (o cliente tem pelo menos 24 horas após o e-mail) ou quando os pagamentos dela não podem ser distinguidos (um pedido compartilhado com outros itens, mais de uma moeda ou registros que não coincidem). Um aviso na lista de reservas e no painel conta essas reservas e leva até elas.

### O cliente pagou depois que a reserva foi cancelada.
O pagamento não é aplicado e a reserva não é reaberta. Um alerta na reserva oferece **Reembolsar este pagamento** ou **Reabrir a reserva** (se as datas ainda estiverem livres). O cliente é informado de que o pagamento está em análise.

### A opção de sinal não é oferecida para uma reserva.
Com o pagamento restante online, o sinal só é oferecido quando a retirada está mais distante do que as horas de cancelamento gratuito mais 24 horas. Se estiver mais próxima, o cliente paga o valor integral.

### Um cliente não consegue adicionar outro item, ou usar um cupom, com uma reserva.
Uma reserva cujo valor restante é pago online é paga separadamente, e por enquanto não é possível usar cupons com ela. O cliente a conclui primeiro e depois continua comprando.

### Marcar pagamento como recebido, Processar valor restante ou o envio do comprovante não aparecem.
Essas opções não são oferecidas em uma reserva cujo valor restante é pago online, porque todo pagamento passa por um pedido do WooCommerce. Use **Enviar link de pagamento** para cobrar o restante.

### Um cartão foi recusado. A reserva é cancelada?
Não. A reserva fica aguardando o pagamento, e o cliente pode pagar novamente pelo link **Pagar** do WooCommerce. Ela só é cancelada automaticamente se nenhum pagamento chegar dentro do **Prazo para pagamento (minutos)**.

### Os visitantes não conseguem enviar uma solicitação de aluguel (pagamento na retirada).
Abra MHM Rentiva > Configurações > aba Pagamento. A página de finalização de compra precisa existir e estar publicada; a tela avisa você se não estiver. Se o visitante vir "Aguarde até que suas solicitações pendentes sejam respondidas antes de enviar outra.", responda primeiro às solicitações em espera. "Uma solicitação anterior sua não pôde ser confirmada a tempo. Entre em contato conosco para reservar." significa que várias solicitações dele expiraram sem resposta nos últimos 7 dias. Consulte [Pagamento na retirada](../02-core-configuration/payments.md#pay-at-pickup).

### O WooCommerce Analytics mostra mais receita do que o MHM Rentiva.
Com o pagamento na retirada, o WooCommerce Analytics também conta solicitações que ainda não foram pagas. Use os relatórios do MHM Rentiva: eles contam uma reserva assim que você marca o pagamento dela como recebido.

## Checklist
1. Validade das chaves de API (teste x produção).
2. Bloqueios do firewall (WAF).
3. Correção da URL de webhook/callback.
4. Sincronização de status do WooCommerce.
5. Um método de pagamento diferente de pagamento na entrega está ativado para aluguéis.

## Histórico de alterações
| Data | Versão | Observação |
|---|---|---|
| 29.12.2026 | 6.9.0 | Perguntas sobre pagamento na retirada. |
| 01.12.2026 | 6.5.0 | Perguntas sobre pagamento restante adicionadas. |
| 01.12.2026 | 6.5.0 | Perguntas sobre pagamento restante adicionadas. |
| 18.11.2026 | 6.4.0 | Perguntas sobre carrinho, página de pagamento e visitantes adicionadas. |
| 23.04.2026 | 4.27.2 | Tradução para o inglês adicionada. |
| 19.03.2026 | 4.21.2 | Códigos de erro de API, mapeamento de status e detalhes de consistência do Ledger adicionados. |
