---
id: rental-documents
title: "Documentos de aluguel"
sidebar_label: "Documentos de aluguel"
sidebar_position: 6.5
slug: /features-usage/rental-documents
---

![Versão](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Atualizado](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Desde a 6.6.0
Os documentos de aluguel são novidade na versão 6.6.0. Tudo aqui vem desativado ou vazio por padrão; a atualização não muda nada até que você ative.
:::

:::caution Aviso legal
O MHM Rentiva é um software. Ele registra e emite documentos, mas suas obrigações legais continuam sendo suas. Peça ao seu advogado para revisar o texto do contrato e os avisos que você usa.
:::

O MHM Rentiva pode manter um registro selado do que foi informado ao cliente e do que ele aceitou, bem como do estado em que o veículo foi entregue e devolvido. Você trabalha com esses registros na tela da reserva, em duas caixas: **Documentos** e **Entrega e devolução**.

Configure primeiro os dados da sua empresa e o período de retenção: consulte [Configurações de reserva](../02-core-configuration/booking-settings.md), seção **Dados da empresa e registros de reservas**. Os documentos identificam sua empresa com esses dados. Para o regulamento turco de aluguel de 2027, consulte [Regulamento turco de aluguel 2027](../02-core-configuration/tr-kiralama-yonetmeligi-2027.md).

## O que é armazenado

Um documento é **selado** quando é gerado: seu conteúdo é fixado e recebe uma impressão digital, de modo que não pode ser alterado depois. Uma correção nunca sobrescreve um documento; ela abre uma nova versão, e a versão anterior permanece registrada.

| Documento | Quando é gerado |
| :--- | :--- |
| **Aviso de pagamento antecipado** | Toda vez que o aviso é exibido no checkout (quando o aviso de pagamento antecipado está ativado). O registro guarda a versão do texto, o valor, o modo, se o cliente marcou a caixa e se a página realmente o exibiu. |
| **Contrato de aluguel** | Quando o cliente aceita o texto do contrato no checkout (**Exigir contrato de aluguel** ativado). O texto que o cliente aceitou é selado com a empresa, o locatário, o veículo, as datas, os locais de retirada e devolução, os serviços adicionais, os totais e as condições de cancelamento. |
| **Termo de entrega do veículo** | Quando você o emite em **Entrega e devolução**. |
| **Termo de devolução do veículo** | Quando você o emite em **Entrega e devolução**. |

:::note Reservas não salvas
Uma reserva que ainda não foi salva não tem documentos. A caixa **Documentos** informa "Salve a reserva primeiro: os documentos são emitidos para uma reserva salva." Salve a reserva e depois emita os documentos.
:::

## A caixa Documentos

![A caixa Documentos em uma reserva: aviso de pagamento antecipado, contrato de aluguel, termo de entrega do veículo e a linha Retenção](/img/docs/screens/booking-documents-box.webp)

A caixa **Documentos** fica na coluna lateral da tela da reserva. Ela mostra:

- **Aviso de pagamento antecipado:** cada exibição, com a versão do texto e se ele foi exibido na página de pagamento ("Exibido na página de pagamento") ou confirmado sem que a página fosse verificada ("Confirmado; a exibição na página não foi verificada"). A página não é verificada quando seu tema remove o hook do aviso do checkout.
- **Contrato de aluguel:** a versão, quando o cliente o aceitou, se foi aceito on-line ("Aceito on-line") ou assinado em papel, o estado da entrega, a impressão digital e a linha **Retenção**.
- **Termos de entrega e devolução,** com suas versões e estado da entrega.

### Selando o contrato

O texto do contrato aceito é selado automaticamente quando a reserva é feita. Se a selagem falhar, o pagamento é concluído mesmo assim e a caixa mostra um botão **Selar**; clique nele para selar o texto que o cliente aceitou. Uma reserva sem registro de aceite (o contrato estava desativado ou a equipe inseriu a reserva) não tem cópia para entregar, e a caixa informa o motivo.

### Entregando a cópia ao locatário

- **Entregar cópia** envia o contrato selado ao locatário por e-mail (modelo de e-mail **Cópia do contrato de aluguel (Cliente)**).
- **Imprimir** abre uma visualização para impressão. Depois de entregá-la, clique em **Marcar como entregue** para registrar a entrega.
- Uma reserva sem endereço de e-mail só pode ser entregue em papel.
- Se o veículo, as datas ou o total mudaram depois que o locatário aceitou, a cópia inclui um aditivo, **Alterações após a aceitação**, mostrando os dois valores. A mesma alteração é adicionada uma única vez.

Toda entrega é registrada: "Enviado por e-mail", "Entregue em papel" ou o e-mail não pôde ser enviado.

- Se o veículo, as datas ou o total mudaram depois que o locatário aceitou e a lista de alterações ainda não foi salva, abrir **Imprimir** não a salva mais automaticamente. A página avisa "Não entregue esta cópia" e oferece **Salvar e imprimir**, que salva a lista e reabre o contrato com ela.
- Uma cópia em papel só é confirmada (**Marcar o contrato e o termo impressos como entregues** na caixa **Entrega e devolução**, **Marcar como entregue** na caixa **Documentos**) enquanto a lista de alterações estiver salva e a cópia tiver sido impressa após a última alteração. Caso contrário, você será orientado a abrir Imprimir, escolher **Salvar e imprimir**, entregar essa cópia e depois confirmar; se a cópia foi impressa antes da alteração, imprima-a novamente. Uma cópia enviada por e-mail salva a lista por si só, como antes.
- Uma reserva na lixeira não recebe termo de retirada ou de devolução, cópia do contrato nem registro de entrega. Restaure-a primeiro; depois disso, ela pode ser editada novamente.

### Modo de teste

Quando o modo de teste de e-mail está ativado (consulte [Configuração de e-mail](../02-core-configuration/email-configuration.md)), uma cópia enviada pela caixa vai apenas para o seu endereço de teste. A caixa mostra "Enviado em modo de teste — não chegou ao locatário". Uma cópia enviada em modo de teste não conta como entregue: quando você desativar o modo de teste, o locatário ainda receberá uma cópia real. Uma entrega feita em modo de teste deixa uma nota no histórico da reserva.

## A caixa Entrega e devolução

![A aba Entrega da caixa Entrega e devolução, antes da emissão do termo](/img/docs/screens/booking-handover-form.webp)

![A aba Devolução, com os valores na entrega ao lado dos valores na devolução](/img/docs/screens/booking-return-tab.webp)

A caixa **Entrega e devolução** tem as abas **Entrega** e **Devolução**. Ela funciona sem que você precise salvar a reserva novamente, e cada aba mostra como o locatário receberá o termo.

**Termo de entrega.** Informe a data, a hora e o local, a quilometragem, o nível de combustível ou de carga, os danos e defeitos que o veículo já apresenta, a conferência de equipamentos (um item não marcado é registrado como ausente), os condutores (nome e se a habilitação foi verificada e é compatível com o veículo; os números da habilitação não são registrados), o membro da equipe e uma observação. Uma única ação entrega ao locatário primeiro a cópia do contrato e depois o termo. Se a reserva não tiver registro de aceite, você informa uma justificativa para continuar, e ela é registrada no termo. Você também pode definir o status da reserva como em andamento ao emiti-lo. As observações sobre danos e defeitos aceitam várias linhas: as quebras de linha são mantidas no termo e na cópia impressa ("Onde no veículo" continua com uma linha).

**Termo de devolução.** Ele mostra os valores da entrega ao lado dos valores na devolução. Os danos registrados na entrega aparecem como "na entrega", e os novos danos são adicionados. Uma **Devolução sem contato (o locatário deixou o veículo)** registra quando o locatário o deixou; se o termo não for enviado por e-mail, a caixa avisa você. Você pode registrar itens encontrados no veículo e definir a reserva como concluída. Um termo de devolução exige um termo de entrega que o locatário tenha recebido; sem ele, você informa uma justificativa, e ela é registrada no termo.

**Entrega ao locatário.** Escolha e-mail, cópia impressa ou ambos. Na opção impressa, o contrato, o aditivo e o termo são impressos em uma única página, e **Marcar o contrato e o termo impressos como entregues** registra a entrega de todos juntos. Até a entrega ser confirmada, a caixa mostra "Selado, ainda não entregue ao locatário", com **Enviar por e-mail** e **Imprimir**.

**Correções.** Um termo já entregue não pode ser editado. **Fazer uma correção (abre a versão N)** abre uma nova versão; as justificativas da versão anterior são mantidas, e a versão anterior continua válida até que a nova seja emitida. Uma reserva cancelada ou reembolsada não pode receber um novo termo.

Os modelos de e-mail são **Termo de entrega do veículo (Cliente)** e **Termo de devolução do veículo (Cliente)**; eles incluem o canal de contestação que você definiu como contato para panes e acidentes.

Em telas estreitas, os atalhos de nível de combustível (um quarto, metade, três quartos e cheio) passam juntos para a linha seguinte (desde a 6.6.1).

## Veículos de fornecedores (Pro)

Quando um veículo pertence a um fornecedor do **MHM Rentiva Pro**, os dados da empresa em seus documentos continuam sendo os do próprio site. Os documentos identificam o bloco do site como **Plataforma intermediária** e acrescentam uma linha **Proprietário do veículo** com os dados do fornecedor: o nome do titular da conta (ou o nome de exibição), a cidade, a repartição fiscal e o número fiscal de 10 dígitos. Um número de 11 dígitos é um número de identidade pessoal e nunca entra no documento do locatário. Os dados são uma declaração do próprio fornecedor e não são verificados; o titular da conta é o campo de pagamento, portanto o nome exibido é aquele que o fornecedor informou. A linha é fixada quando o documento é selado.

Na caixa **Documentos**, a equipe vê um aviso: "Este veículo pertence a um fornecedor. Os dados da empresa em seus documentos são os do próprio site." Sites sem fornecedores não veem nenhuma mudança. Isso continua funcionando depois que uma licença expira.

## Bloqueio de retenção

Com **Guardar documentos de reserva (anos)** acima de 0, uma reserva que foi efetivada é mantida integralmente até o fim do período de retenção definido por você. Uma reserva é considerada efetivada quando o locatário recebeu um documento ou quando ela foi paga e depois confirmada, colocada em andamento ou concluída.

**O que o bloqueio faz:**

- A reserva não pode ser movida para a lixeira nem excluída; os links de lixeira e de exclusão não são exibidos.
- Uma solicitação de exclusão de dados pessoais não a anonimiza. A solicitação é encerrada informando que a reserva será mantida até uma data; faça a solicitação novamente após essa data.
- As ações em massa **Mover para a lixeira**, **Excluir permanentemente** e **Esvaziar lixeira** ignoram as reservas bloqueadas, e um aviso informa quantas foram mantidas: "N reservas mantidas até o fim do período de retenção definido por você (a mais próxima: data)".
- As entradas do registro de e-mails da reserva também são mantidas (consulte [Privacidade e dados pessoais](./privacy-personal-data.md)).

**Quando começa e termina.** O período é contado a partir do último documento ou do momento em que a reserva se qualificou pela primeira vez (para uma reserva que já existia antes da atualização, a partir do fim do aluguel). Reduzir o número de anos não encurta uma data já existente; aumentá-lo estende a data a partir do último documento. Depois de iniciado, o bloqueio permanece mesmo que o status ou o pagamento sejam revertidos posteriormente.

**A linha Retenção.** A caixa **Documentos** mostra a data: "mantida até" a data. Ela só é exibida enquanto a reserva está bloqueada; uma reserva desbloqueada não mostra data de "mantida".

### Desbloqueando com uma justificativa

Um administrador pode clicar em **Remover o bloqueio de retenção**, escrever a **Justificativa** e confirmar com **Remover o bloqueio**. Use isso somente quando os documentos não precisarem mais ser guardados, por exemplo por decisão judicial ou de uma autoridade, ou quando uma reserva foi marcada como paga por engano. A remoção é registrada com seu nome, a hora e a justificativa, e uma nota é adicionada ao histórico da reserva. Ela não pode ser feita enquanto o aluguel estiver em andamento; faça-a depois que o veículo for devolvido. Se um novo documento for selado depois, o bloqueio volta.

:::caution Removendo o plugin
Se você remover o MHM Rentiva com **APAGAR TODOS OS DADOS AO DESINSTALAR** ativado, as reservas que ainda estão dentro do período de retenção definido por você são mantidas junto com seus registros. O relatório de desinstalação informa quantas. Os demais dados são excluídos normalmente. Consulte [Manutenção](../02-core-configuration/maintenance.md).
:::

Abrir a página de impressão de um contrato não traz de volta um bloqueio removido; só salvar traz. Quando salvar a lista de alterações traria o bloqueio de volta, o texto acima do botão **Salvar e imprimir** informa isso (desde a 6.6.1).

## Reservas cujos dados pessoais foram apagados

Quando os dados pessoais de uma reserva foram apagados, suas caixas não têm botões e informam: "Os dados pessoais desta reserva foram apagados; nenhum novo documento pode ser emitido." Se uma cópia estava sendo enviada nesse momento e a exclusão ocorreu primeiro, o e-mail é enviado, mas nenhuma entrega é registrada, e um aviso informa isso. Uma solicitação de exclusão que chega enquanto um documento está sendo enviado retém a reserva por cerca de dois minutos ("Esta solicitação ainda está sendo processada. Tente novamente em alguns segundos.") e depois é executada novamente.

### Resumo da seção
- Os documentos são gerados na tela da reserva (**Documentos**, **Entrega e devolução**); um documento selado nunca é editado, apenas corrigido com uma nova versão.
- Entregue cada termo por e-mail ou em papel; o modo de teste nunca conta como entregue.
- Com **Guardar documentos de reserva (anos)** acima de 0, as reservas efetivadas não podem ser excluídas nem anonimizadas até o fim do período de retenção definido por você. Remova o bloqueio com uma justificativa, se necessário.
- Reservas não salvas e reservas cujos dados pessoais foram apagados não recebem novos documentos.

### Histórico de alterações
| Data | Versão | Observação |
| :--- | :--- | :--- |
| 15.12.2026 | 6.6.2 | As observações sobre danos e defeitos nos termos de entrega e devolução aceitam várias linhas. |
| 15.12.2026 | 6.6.1 | A página de impressão de um contrato não salva nada e não traz de volta um bloqueio de retenção removido; **Salvar e imprimir** salva a lista de alterações; uma cópia em papel só é confirmada com suas alterações atuais; uma reserva na lixeira não recebe documento nem registro de entrega; os atalhos de combustível passam juntos para a linha seguinte em telas estreitas. |
| 14.12.2026 | 6.6.0 / Pro 6.8.0 | Página criada: caixa de documentos, termos de entrega e devolução, veículos de fornecedores, bloqueio de retenção. |
