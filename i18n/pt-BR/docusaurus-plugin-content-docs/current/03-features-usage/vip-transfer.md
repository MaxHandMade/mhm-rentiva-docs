---
id: vip-transfer
title: "Módulo de Traslado VIP"
sidebar_label: "Traslado VIP"
sidebar_position: 10
slug: /features-usage/vip-transfer
---

![Versão](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Atualizado](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Recurso Pro
Esta página documenta um recurso do complemento **MHM Rentiva Pro**. Ele não faz parte da edição gratuita
Lite no WordPress.org e exige o Pro instalado junto com o Lite, além de uma licença válida.
Consulte [Edições — Lite vs Pro](/docs/) para ver a divisão completa ou adquira o Pro em [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

O módulo de Traslado VIP foi projetado para gerenciar serviços de transporte com motorista (traslados de aeroporto, viagens intermunicipais etc.) separadamente do aluguel padrão de veículos. Este módulo é baseado em preços por rota e controle de capacidade.

---

## Locais e rotas

Use **MHM Rentiva > Locais** para definir os pontos que você atende e os preços entre eles. A tela tem duas abas:

1. **Locais:** Os lugares onde os traslados começam ou terminam (Aeroporto, Hotel, Centro da cidade etc.); consulte [Gerenciamento de locais](./locations.md).
2. **Rotas:** A conexão entre dois lugares com um preço fixo ou um preço por quilômetro, uma faixa de preço para o fornecedor e a opção de adicionar o trajeto de volta em uma única etapa; consulte [Rotas de traslado](./transfer-routes.md).

Um local em uso e uma rota oferecida por um veículo não podem ser excluídos.

---

## Capacidade e compatibilidade de veículos

O fator mais crítico nas reservas de traslado é a quantidade de passageiros e de bagagem.
- **Número de passageiros:** A filtragem se baseia na capacidade de assentos informada no cadastro do veículo.
- **Capacidade de bagagem:** A quantidade de bagagem especificada no formulário de reserva é comparada com o volume de bagagem do veículo.

:::warning Importante
Se um veículo for um "Micro-ônibus VIP" com capacidade para 8 pessoas, ele não aparecerá nos resultados quando um grupo de 10 pessoas fizer uma busca.
:::

---

## Busca baseada em rotas

- Os veículos são filtrados com base nas rotas que correspondem aos pontos de retirada e de chegada selecionados.
- Se existir um preço do fornecedor, ele é usado; caso contrário, aplica-se o preço da rota.
- A capacidade de passageiros e bagagem é verificada automaticamente.

---

## O que o cliente vê

1. **Busca:** A [barra de busca](./shortcodes/transfer-search.md) tem **De** e **Ponto de chegada** (com um botão para invertê-los), **Data**, **Hora** e um botão **Passageiros e bagagem** que abre contadores de adultos, crianças, malas grandes e malas pequenas.
2. **Resultados:** A [página de resultados](./shortcodes/transfer-results.md) mostra a rota e a busca, com **Alterar busca**, um filtro por tipo de veículo, ordenação por preço ou capacidade e visualização em lista ou grade. Cada veículo tem seu próprio card com o preço total e, para vários passageiros, o preço por pessoa. Um veículo de um fornecedor exibe uma etiqueta **Revendedor** com o nome do fornecedor (um link para o perfil do fornecedor) e a avaliação.
3. **Serviços adicionais e voo:** **Selecionar** abre a janela **Complete sua viagem**. Para uma retirada no aeroporto, ela primeiro pede o número do voo; abaixo, os serviços adicionais para traslados são listados com seus preços e um total atualizado. **Continuar sem serviços adicionais** ignora os opcionais; os serviços adicionais obrigatórios continuam sendo adicionados.
4. **Pagamento:** O veículo e seus serviços adicionais vão para o carrinho do WooCommerce. O sinal é exibido no carrinho e no checkout.
5. **Confirmação:** Uma reserva do tipo "Traslado" aparece no painel administrativo.

Os cards de [rotas populares](./shortcodes/popular-routes.md) na sua página inicial levam a essa busca com a rota já escolhida.

### Serviços adicionais de traslado

Um serviço adicional de traslado é um serviço adicional comum cujo tipo é **Somente traslado** ou **Ambos**.

- **Quantidade máxima:** Quando a **Quantidade máxima** de um serviço adicional é maior que 1, a janela mostra um seletor de quantidade, e o preço é multiplicado por ela. A linha do carrinho e do pedido exibe, por exemplo, "Cadeirinha × 2".
- **Cadeirinha:** Na tela de edição do serviço adicional, marque **Cadeirinha: em um traslado com crianças, já vem marcada**. Quando a busca inclui crianças, esse serviço adicional já vem marcado, com uma cadeirinha por criança até a quantidade máxima, mesmo quando é obrigatório. O cliente pode desmarcá-lo. A **Observação para o cliente** abaixo dela é exibida com o serviço adicional; se você deixá-la vazia, é exibida uma observação sobre a regra legal (crianças com menos de 150 cm e 36 kg precisam de cadeirinha, e as com mais de 135 cm podem usar o cinto de segurança no banco traseiro).

---

## ✈️ Retirada no aeroporto {#airport-pickup}

Quando um traslado começa em um local cujo tipo é **Aeroporto**, a reserva pode incluir um número de voo e um período de espera gratuito, e um atraso de voo informado altera o horário da retirada.

### Configurações

Em **MHM Rentiva > Configurações > Configurações de traslado**, a seção **Retirada no aeroporto** contém:

- **Tempo de espera gratuito (minutos):** Quanto tempo o motorista espera sem custo após o horário de pouso. 0 significa sem espera gratuita. O máximo que você pode definir é 240.
- **Taxa de espera após o tempo gratuito:** Um valor a cada 15 minutos, na moeda do site. Ele é exibido apenas para informação e pago ao motorista; o site não o cobra. Deixe vazio para ocultar a linha da taxa.
- **Pedir o número do voo:** Exibe um campo opcional de número do voo.

As alterações se aplicam apenas a novas reservas. Uma reserva mantém as condições de espera que foram mostradas ao cliente.

### O que o cliente vê

Na janela **Complete sua viagem**, uma retirada no aeroporto exibe **Seu voo** com o campo opcional **Número do voo** (código da companhia aérea e número, por exemplo TK 1984). Abaixo dele, o cliente lê que um voo atrasado altera a retirada sem custo, quantos minutos gratuitos estão incluídos e a taxa por espera adicional. O número do voo é armazenado na reserva. Se você desativar **Pedir o número do voo**, nenhum número é solicitado nem guardado.

O tempo de espera é reservado no calendário do veículo, mas o cliente vê o horário de término da reserva sem ele.

### Informar um atraso

Um administrador informa um atraso na caixa **Informar atraso** da tela da reserva. A caixa aparece em retiradas no aeroporto pendentes ou confirmadas, até que tenha passado o horário previsto de retirada mais a espera gratuita. O fornecedor do veículo pode fazer o mesmo com **Informar atraso** na página da reserva no painel do fornecedor; um fornecedor cuja conta não esteja ativa não pode.

1. Informe o **Novo pouso estimado** (data e hora). A data começa no dia previsto; altere-a para um pouso após a meia-noite. Ela não pode ser anterior ao previsto.
2. Opcionalmente, adicione uma observação.
3. A caixa mostra uma prévia do novo horário de retirada e se ele **se sobrepõe** à próxima reserva do veículo, incluindo o intervalo de segurança.
4. **Salvar atraso.** A reserva é salva mesmo quando há sobreposição. **Remover atraso** restaura a reserva.

A retirada e a devolução se deslocam juntas dentro da reserva. Nenhum e-mail é enviado ao cliente; **Minha conta** mostra o horário de retirada previsto e o novo. Editar manualmente as datas da reserva, ou atribuir a ela outro veículo, remove o registro do atraso.

### Sobreposições com a próxima reserva

Quando um atraso invade a próxima reserva do mesmo veículo:

- o administrador e o fornecedor recebem um e-mail ("Um atraso de voo invade a reserva #…"),
- a lista de reservas exibe uma caixa, e o item de menu **Reservas** exibe uma contagem,
- a caixa **Operações de traslado** no painel do WordPress lista as sobreposições e as retiradas no aeroporto das próximas 24 horas.

Uma nova sobreposição também é informada quando é causada por uma alteração no intervalo de segurança.

:::tip Use um cron do sistema
As verificações de sobreposição e os lembretes abaixo são executados pelo WP-Cron, que só roda quando o site recebe visitantes. Em um site com pouco tráfego, configure um cron real do sistema (por exemplo `wp cron event run --due-now` a cada minuto).
:::

### Atribuir outro veículo à próxima reserva

Uma sobreposição pode ser resolvida transferindo a próxima reserva para outro veículo. Abra a reserva sobreposta (pela tela da reserva, pela lista ou pela caixa do painel) e escolha **Atribuir um veículo**. O administrador, ou o fornecedor ativo dono do veículo, pode fazer isso para uma reserva pendente ou confirmada que ainda não começou.

- A janela lista os veículos adequados, marcados como **Mesma classe** ou **Classe superior**. Os veículos que não são adequados aparecem em **Não listados**, com o motivo. Um veículo é adequado quando está na mesma frota (o mesmo fornecedor ou a frota própria do site), na mesma cidade, tem o mesmo tipo de câmbio e pelo menos o mesmo número de assentos, é da mesma classe ou de uma classe superior (nenhum veículo com diária mais baixa) e está livre nas datas da reserva, incluindo o intervalo de segurança.
- O pagamento do cliente e os ganhos do fornecedor não mudam.
- O cliente recebe um e-mail com **Aprovo** e **Não aprovo**. Os botões abrem uma página de aprovação (sem necessidade de login) onde o cliente dá a resposta; a mesma resposta pode ser dada em Minha conta. O link funciona até o horário de retirada.
- A reserva permanece **Confirmado**, com um selo ao lado: **Troca de veículo aguardando aprovação**, **Cliente aprovou**, **Cliente não aprovou** ou **Sem resposta, o novo veículo permanece**.
- Se o cliente recusar, a sobreposição continua em aberto: atribua outro veículo ou cancele com reembolso integral manualmente. Nada é cancelado ou reembolsado automaticamente. Se o cliente não responder até o horário de retirada, o novo veículo permanece.
- Duas horas antes da retirada, quando o cliente recusou ou o e-mail não pôde ser enviado, a equipe recebe um e-mail "Ligue para o cliente".
- Se o cliente não tiver endereço de e-mail, confirme que você falou com ele por telefone e marque essa caixa; a reserva é marcada como "Confirmado por telefone (informado)".

Os três e-mails (cliente, fornecedor e administrador, e o lembrete de ligação) podem ser editados na tela de modelos de e-mail.

Se o complemento que responde a um link de aprovação não estiver ativo (Pro desativado ou licença expirada), o link abre uma página simples com "Este link não é mais válido.".

---

<div style={{ border: '1px solid #e5e7eb', padding: '20px', borderRadius: '8px', background: '#f9fafb', marginBottom: '20px' }}>
  <strong>IMAGEM EM BREVE: Formulário de busca de traslado</strong><br/>
  <em>Visualização no front-end do mecanismo de busca de traslados.</em>
</div>

---

### Resumo da seção
- **Traslado** é um módulo focado em rotas e capacidade.
- **Preços** podem ser fixos ou baseados na distância.
- **Limites de capacidade** (passageiros/bagagem) são aplicados automaticamente pelo sistema.
- **Retiradas no aeroporto** aceitam número do voo, período de espera gratuito e atraso de voo informado; uma sobreposição pode ser resolvida atribuindo outro veículo à próxima reserva.

### Histórico de alterações
| Data | Versão | Observação |
| :--- | :--- | :--- |
| 01.12.2026 | Pro 6.7.0 | Busca, resultados e janela de serviços adicionais redesenhados; quantidade de serviços adicionais e configuração de cadeirinha; retirada no aeroporto com número do voo, período de espera, informe de atraso, avisos de sobreposição e troca de veículo; Locais e Rotas em uma única tela. |
| 23.04.2026 | 4.27.2 | Documentação sincronizada com a versão atual do plugin. |
| 26.03.2026 | 4.23.0 | Adicionados mecanismo de busca baseado em rotas, preços do fornecedor, max_price e hierarquia Cidade-Ponto. |
| 18.03.2026 | 4.21.2 | Conteúdo atualizado para o modelo híbrido. |
| 26.02.2026 | 4.21.0 | Versão inicial criada. |
