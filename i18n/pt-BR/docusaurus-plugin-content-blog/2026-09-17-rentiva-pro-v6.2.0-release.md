---
slug: rentiva-pro-v6.2.0-release
title: "MHM Rentiva Pro 6.2.0 — Um painel próprio para fornecedores, uma única moeda no livro-razão e reembolsos que estornam a comissão com exatidão"
authors: [maxhandmade]
tags: [release, rentiva, pro, vendor, payouts, money, security]
date: 2026-09-17T06:30
---

Os fornecedores ganham um painel próprio, e o dinheiro por trás dele passa a ter uma base única: uma só moeda no livro-razão e reembolsos que estornam exatamente a comissão que foi creditada. **Atualize primeiro o MHM Rentiva para a 6.1.5 e depois o Pro.** Se o Pro encontrar uma versão mais antiga do MHM Rentiva, ele se desativa com um aviso e não cria nada.

<!--truncate-->

## Um painel em que os fornecedores podem trabalhar

O Pro cria automaticamente uma página **Painel do fornecedor**, no endereço `satici-panel`, com cinco seções: Painel, Meus anúncios, Reservas, Ganhos e repasses e Avaliações. A antiga área do fornecedor em Minha conta agora redireciona para lá permanentemente.

- Em **Meus anúncios**, o fornecedor pausa, retoma, retira, renova e republica um anúncio. Somente as ações permitidas pelo estado atual do anúncio são exibidas; um anúncio que nunca foi aprovado não exibe nenhuma, e um que aguarda a taxa de anúncio exibe *Concluir pagamento*. Um anúncio rejeitado exibe a nota de rejeição, e um anúncio retirado mantém seu histórico de reservas.
- Em **Ganhos e repasses**, o fornecedor solicita um repasse. Enquanto uma solicitação estiver pendente, o painel exibe essa solicitação em vez do formulário.
- Um administrador pode abrir o painel para ver o que os fornecedores veem. Um fornecedor suspenso vê por que seu acesso foi interrompido, e um candidato cuja inscrição ainda está pendente vê o status dela em vez de ser enviado de volta ao formulário de inscrição.

## Uma única moeda no livro-razão

O livro-razão do fornecedor agora registra todos os valores na **moeda base da loja**, com a precisão decimal da própria loja — mesmo quando um visitante pagou em outra moeda pelo Currency Switcher. A comissão de um pedido assim é convertida com **a taxa de câmbio registrada nesse pedido**, e é por isso que esta versão exige o MHM Rentiva 6.1.5: a 6.1.5 impede que a limpeza do banco de dados do MHM Rentiva exclua justamente essa taxa registrada.

Saldos e totais consideram apenas valores na moeda base. Um saldo que o fornecedor ainda tenha em outra moeda é indicado separadamente no cartão Saldo disponível, em vez de ser somado silenciosamente. As colunas monetárias do livro-razão são ampliadas para quatro casas decimais por uma atualização única do banco de dados; o hash de auditoria de cada linha existente do livro-razão permanece inalterado.

## Os reembolsos estornam exatamente o que foi creditado

Um reembolso agora estorna a comissão de forma **cumulativa**, vinculado à comissão a que pertence. Qualquer série de reembolsos parciais — incluindo um registrado antes da própria comissão — estorna exatamente o que foi creditado, na moeda dessa comissão. Os reembolsos de um mesmo pedido são processados um de cada vez, então dois que cheguem juntos não podem mais estornar, cada um, a comissão inteira.

## "Total repassado" exibia 0 após um repasse real

Os repasses aprovados na tela Repasses eram registrados com um tipo que os totais não reconheciam, e como *reservados* em vez de pagos — um estado do qual nada jamais os tirava. O "Total repassado" do fornecedor exibia 0 e os ganhos contavam o repasse como negativo. Os repasses agora são registrados como pagos, e os aprovados dessa forma antes desta versão são corrigidos no próximo carregamento de uma página do painel administrativo.

## Leia isto antes de atualizar

- **Segurança.** Com as taxas de anúncio ativadas, uma solicitação de renovação ou republicação colocava o anúncio no carrinho do fornecedor solicitante **antes de verificar se o anúncio era dele** — um fornecedor ativo podia renovar ou republicar o anúncio de outro fornecedor. A propriedade agora é verificada primeiro.
- Com as taxas de anúncio ativadas, uma renovação ou republicação paga também cobrava a taxa **antes** de verificar se o anúncio podia ser renovado ou republicado: uma renovação após o período de carência era paga e o anúncio continuava expirado, e uma republicação ignorava seu período de espera. As regras agora são verificadas antes do checkout e novamente quando o pagamento é concluído.
- Em um site onde o MHM Rentiva foi ativado antes do Pro — a única ordem que o Pro permite —, as tabelas do próprio Pro (livro-razão do fornecedor, auditoria de repasses, registro de chaves, política de comissão, relatórios de fornecedores e as tabelas de traslado) nunca eram criadas, então **a comissão não era registrada e nada informava o motivo**. O Pro agora cria qualquer tabela ausente no próximo carregamento de uma página do painel administrativo e continua tentando até que todas existam.
- A verificação de integridade do livro-razão gravava seu resultado dentro de sua própria transação somente leitura, então uma divergência detectada nunca era armazenada. Agora ela é armazenada.

## Também nesta versão

As datas do livro-razão são exibidas no fuso horário do seu site em vez de UTC. O painel do fornecedor não falha mais quando o WooCommerce é desativado fora da tela de plugins, e duas visitas que cheguem juntas no primeiro carregamento não podem mais criar duas páginas Painel do fornecedor. Em Gerenciamento de fornecedores e Relatórios de fornecedores, os avisos administrativos já estão presentes quando a tela aparece pela primeira vez. O painel do fornecedor e as mensagens de taxa de anúncio foram traduzidos para o turco.

---

**Onde obter.** O Pro 6.2.0 está publicado no GitHub como `v6.2.0` e é distribuído pelo download do MHM Rentiva Pro em wpalemi.com. Atualize primeiro o [MHM Rentiva para a 6.1.5](/blog/rentiva-v6.1.5-release). O changelog completo acompanha o plugin nos dois idiomas.
