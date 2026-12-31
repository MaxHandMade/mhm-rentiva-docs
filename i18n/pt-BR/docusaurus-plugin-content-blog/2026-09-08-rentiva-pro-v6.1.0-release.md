---
slug: rentiva-pro-v6.1.0-release
title: "MHM Rentiva Pro 6.1.0 — Um botão de exclusão que só o cliente pode apertar"
authors: [maxhandmade]
tags: [release, rentiva, pro, privacy, gdpr, security, money]
date: 2026-09-08T02:00
---

Esta versão trata principalmente de uma pergunta: o que acontece quando uma conta é excluída. A resposta, na 6.0.0, era pior do que deveria em três pontos distintos — e um deles destruía as mensagens de um cliente em sites que nunca haviam comprado o recurso de conformidade. **Atualize primeiro o MHM Rentiva para a 6.1.4 e depois o Pro.** Desta vez não há migração de dados nem renomeação de hooks.

<!--truncate-->

## O botão de exclusão por autoatendimento estava ativo para todos

As ferramentas de LGPD/GDPR do Pro colocam um botão "excluir meus dados" na área da conta do cliente. A única condição para acessá-lo era estar logado, e nada mais.

Qualquer usuário logado chegava até ele — um editor, um gerente da loja, **um administrador**. Digitar DELETE e confirmar executava a exclusão de conta do WordPress sobre a própria conta da sessão atual. Tudo o que essa conta havia criado ia junto, e os anexos não são enviados para a lixeira a menos que o site ative isso explicitamente, então os arquivos enviados eram destruídos de vez, sem possibilidade de recuperação. Qualquer outro tipo de conteúdo criado pela conta — incluindo modelos do Elementor — era excluído da mesma forma.

O manipulador agora recusa qualquer conta que não tenha a função de cliente e somente ela. Um administrador que apertar o botão é informado de que a conta não pode ser apagada por autoatendimento.

## Uma proteção contra perda de dados que estava atrás da licença errada

O Pro mantém fornecedores, repasses e mensagens fora da exclusão de uma conta. Essa proteção estava vinculada ao recurso de ferramentas de LGPD/GDPR — mas o tipo de conteúdo que ela mais protege, as **mensagens**, é registrado por outro recurso de licença.

Assim, um site licenciado para mensagens e *não* para as ferramentas de LGPD/GDPR registrava o tipo de conteúdo de mensagem sem vincular proteção nenhuma. Uma mensagem tem autor e não é nem post nem página, o que significa que o WordPress a exclui de vez em vez de enviá-la para a lixeira. Excluir esse cliente na tela de Clientes do plugin gratuito destruía a parte do cliente em todas as conversas de que ele havia participado, sem nada na lixeira para restaurar, e deixava as respostas da outra parte em uma conversa que já não fazia sentido como tal.

A proteção agora é vinculada sempre que o Pro é carregado, independentemente do que diga a licença. Ela é um escudo contra perda de dados, não um recurso — precisa cobrir exclusões que não são iniciadas pelo próprio Pro.

## A limpeza por retenção não verificava a quem a conta pertencia

O Pro pode excluir dados de clientes inativos após um período de retenção. Na 6.0.0, a consulta que escolhia as contas fazia três perguntas: esta conta está inativa há tempo suficiente, foi registrada há tempo suficiente e não tem reservas? Ela não perguntava **de quem era a conta**, e também não havia nenhuma verificação de função em todo o loop.

Portanto, uma conta inativa sem reservas era candidata fosse ela o que fosse: um fornecedor, um gerente da loja, um administrador.

A consulta agora restringe da mesma forma, e uma segunda passada mantém apenas as contas cujas funções sejam a de cliente e nenhuma outra. Ela tende a não excluir, que é a direção certa para um código cuja função é destruir dados.

Mais três mudanças no mesmo subsistema:

- **O período de retenção não pode ser menor que um ano.** Qualquer valor menor, configurado ou passado como parâmetro, é elevado para 365 dias, e a substituição é registrada no log.
- **A exclusão agendada agora realmente exclui.** A função de exclusão de conta do WordPress fica em um arquivo exclusivo do painel administrativo que uma execução agendada nunca carrega, então, no caminho do cron, a etapa de exclusão não fazia absolutamente nada, sem nenhum aviso. Medido em um contexto real de cron: a função estava ausente antes da correção e presente depois dela.
- **O endereço de e-mail do cliente apagado não faz mais parte do que a limpeza registra no log.** Apenas o ID da conta é registrado. E dois avisos de segurança — incluindo o que é disparado quando uma conta não pôde ser excluída e foi anonimizada em vez disso — eram gravados em um nível que a configuração padrão descarta. Agora eles são erros e, portanto, são de fato registrados.

## Em uma rede multisite, a exclusão agora falha de forma honesta

O WordPress não consegue remover uma conta de uma rede a partir de um único site — a chamada de exclusão apenas remove o usuário daquele site, e a conta e o endereço continuam existindo em toda a rede.

A solicitação era respondida como se tivesse sido executada. Agora ela é recusada, com um erro informando que a exclusão de conta não está disponível nesta instalação.

Esta é uma mudança de comportamento: quem antes via "Exclusão de dados concluída" agora verá um erro. O erro é a resposta verdadeira. Antes também nada era excluído.

**Uma coisa que não mudou e que vale a pena saber:** quando um cliente apaga a própria conta, as reservas dele vão junto com a conta. Ele é o titular da solicitação, então elas são excluídas em vez de mantidas — permanentemente, sem passar pela lixeira. A proteção descrita acima cobre fornecedores, repasses e mensagens, não as reservas do próprio solicitante. Não há uma opção por site para isso na 6.1.0. Uma versão que anonimiza a reserva em vez de removê-la é a próxima etapa deste trabalho.

## Uma única fonte para a moeda

Dez pontos do Pro decidiam a moeda por conta própria quando o WooCommerce não estava disponível — e discordavam entre si. Seis diziam TRY e um dizia USD; o símbolo era escrito como o da lira duas vezes e como o do dólar uma vez.

Esses são valores de fallback, então são executados exatamente quando a condição que protegem é verdadeira: uma execução agendada, uma loja desativada, um retorno de pagamento que chega antes de o WooCommerce ter sido inicializado. Nessa janela, um único repasse podia ser registrado em USD enquanto a exportação em CSV, o lançamento de penalidade no livro-razão, o retorno do webhook e o extrato impresso referentes ao mesmo dinheiro diziam TRY.

Todos os dez agora consultam o mesmo helper, que consulta o WooCommerce quando ele está ativo e a configuração de moeda do próprio plugin quando não está. A auditoria pré-lançamento encontrou então mais cinco pontos da mesma categoria — o painel de análises do fornecedor, o próprio fallback para moeda ausente do extrato impresso, o lançamento de estorno de penalidade no livro-razão, o e-mail de extrato pronto e a dica de preço no formulário de veículo do fornecedor — e esses também passaram a usar o helper.

Dois bugs de valores foram corrigidos no caminho, e ambos chegavam ao fornecedor:

- **Uma penalidade enviada por e-mail a um fornecedor parecia um crédito.** Quando o WooCommerce não estava disponível, a notificação formatava o valor por conta própria e usava seu valor absoluto. Penalidades são registradas como valores negativos, então o fornecedor recebia o tamanho da dedução sem sinal — o mesmo texto que um pagamento gera.
- **O extrato de repasse impresso podia estar errado por um fator de mil.** Seus números vêm de dados armazenados, e um valor já formatado como `1.234.567,89` era convertido diretamente em número, o que resulta em `1.234` — sem nenhum aviso, no documento que o fornecedor guarda.

## Quatro atalhos voltaram ao painel

Relatórios, Fornecedores, Mensagens e Exportação saíram do painel com a separação do plugin gratuito para o WordPress.org em 8 de agosto, e nada podia trazê-los de volta até que o plugin gratuito abrisse um ponto de extensão para isso. As páginas permaneceram no menu administrativo o tempo todo; apenas haviam perdido seus atalhos.

Cada um é adicionado conforme o recurso de licença, então uma licença que não pode abrir uma tela não recebe um link para ela, e uma instalação sem licença não adiciona nenhum. Traslado ficou de fora de propósito — ele leva a locais e rotas, que são configurados uma vez e deixados como estão.

É também por isso que **o Pro agora exige o MHM Rentiva 6.1.4 ou mais recente**, requisito elevado da 6.1.3 durante a auditoria pré-lançamento: os atalhos se vinculam a um filtro que o plugin gratuito só disponibiliza a partir da 6.1.4. Em um site com a 6.1.3, a combinação teria sido aceita e os atalhos simplesmente nunca teriam aparecido, sem nada que explicasse o motivo. Se o Pro encontrar uma versão mais antiga do plugin gratuito, ele se desativa com um aviso e não mexe em nenhum dado.

## Também nesta versão

O subsistema de monitoramento foi removido — um registrador de mensagens, um gerenciador de monitoramento e um monitor de desempenho, cerca de 1.400 linhas que nenhum caminho de código conseguia alcançar. A biblioteca de interface compartilhada da MHM passou da 0.4 para a 0.9.4, acompanhando o plugin gratuito.

---

O changelog completo acompanha o plugin nos dois idiomas.
