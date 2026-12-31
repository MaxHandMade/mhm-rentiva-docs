---
slug: rentiva-pro-v6.0.0-release
title: "MHM Rentiva Pro 6.0.0 — Tudo com nomes consistentes, e suspensão finalmente significa suspensão"
authors: [maxhandmade]
tags: [release, rentiva, pro, vendors, security, breaking]
date: 2026-08-29T05:00
---

Esta é uma versão principal e a primeira build do Pro publicada desde a 5.2.3, no final de julho. Duas frases resolvem a situação da maioria dos donos de sites: **atualize primeiro o MHM Rentiva para a 6.1.3 e depois o Pro**, e seus dados são migrados sozinhos na próxima vez que você abrir o painel administrativo. Todos os demais — quem tem código personalizado conectado ao Pro — têm uma lista curta para ler antes, porque 70 nomes de hooks mudaram e nada avisa você quando um deles deixa de ser disparado.

<!--truncate-->

## Leia isto primeiro se você tem código personalizado

Os identificadores do Pro passaram a usar um único prefixo consistente, da mesma forma que os do plugin gratuito em sua própria versão 6.0.0. É algo bom de fazer uma única vez e ruim de descobrir por acaso, então aqui está tudo.

**A regra dos hooks tem um só passo.** Substitua `mhm_rentiva_` por `mhmrentiva_`. Assim, `mhm_rentiva_payout_approved` passa a ser `mhmrentiva_payout_approved`. Três hooks de mensagens usavam um prefixo simples `mhm_` e seguem a mesma regra: `mhm_message_created`, `mhm_message_read` e `mhm_message_status_changed`.

**Um hook que a regra não descreve.** `mhm_rentiva/currency_symbol` usava uma barra onde todos os outros nomes usavam um sublinhado. Agora ele é `mhmrentiva_currency_symbol`.

**Um filtro foi removido em vez de renomeado.** `mhm_rentiva_vendor_apply_endpoint_slug` foi levado ao novo prefixo como todo o resto e agora foi removido de vez — porque nunca funcionou. Ele era aplicado apenas onde o redirecionamento pós-envio é montado, enquanto o código que *registra* o endpoint de candidatura de fornecedor nunca o lia, nem nesta versão nem na 5.2.3. Quem o configurava era redirecionado para um endereço do qual o WordPress não tinha sido informado e caía em um erro 404. Nós o removemos em vez de conectá-lo, porque o endereço de um endpoint aqui é um identificador fixado no idioma do seu site, e não um rótulo para outro código reescrever.

**O que pega as pessoas desprevenidas não são os nossos nomes de hooks.** Os três tipos de conteúdo do Pro foram renomeados, e isso muda os hooks do WordPress derivados deles:

| Antes | Agora |
| --- | --- |
| `mhm_message` | `mhmrentiva_message` |
| `mhm_payout` | `mhmrentiva_payout` |
| `mhm_vendor_app` | `mhmrentiva_vendor` |

Assim, `save_post_mhm_payout` agora é `save_post_mhmrentiva_payout`, e o mesmo vale para as famílias `add_meta_boxes_*` e `manage_*_posts_columns`. Qualquer verificação `WP_Query`, `get_posts` ou `pre_get_posts` que cite um tipo antigo agora não corresponde a nada, silenciosamente.

Observe a terceira linha. `mhm_vendor_app` **não** se tornou `mhmrentiva_vendor_app` — esse nome tem 21 caracteres e o WordPress armazena um tipo de conteúdo em uma coluna de 20 caracteres, então o registro falha por completo e o tipo de conteúdo simplesmente deixaria de existir. Ele é `mhmrentiva_vendor`.

**Antes de atualizar, procure no seu código personalizado por** `mhm_rentiva`, `mhm_message_`, `save_post_mhm_payout` e pelos valores entre aspas `'mhm_message'`, `'mhm_payout'` e `'mhm_vendor_app'`.

**Seus shortcodes foram deliberadamente mantidos.** `rentiva_vendor_profile`, `rentiva_vendor_directory`, `rentiva_vendor_ledger`, `rentiva_transfer_search`, `rentiva_transfer_results`, `rentiva_popular_routes` e `rentiva_messages` mantêm os nomes que sempre tiveram, porque esses nomes ficam salvos dentro do conteúdo das suas páginas. Renomeá-los teria deixado páginas publicadas em branco. As páginas criadas com eles não precisam de nenhuma atenção.

## Seus dados são migrados sozinhos

Vinte configurações, quatro tabelas do banco de dados — o registro de comissões, a política de comissões, os relatórios de fornecedores e a fila de tarefas em segundo plano —, dez tarefas agendadas e os campos personalizados dos tipos de conteúdo do Pro são todos levados para os novos nomes por uma migração que é executada uma única vez, na primeira vez que um administrador, o WP-CLI ou uma tarefa agendada acessa o site após a atualização. Nada é excluído e nada precisa ser inserido novamente.

## Atualize primeiro o plugin gratuito

O Pro sempre declarou qual versão do MHM Rentiva precisa. Até agora, ele nunca verificava isso: o único teste perguntava se o plugin gratuito estava instalado, nunca se era recente o suficiente.

Agora ele verifica, e precisa da **6.1.1 ou mais recente**. Abaixo disso, o Pro não registra nada, não toca em nenhum dado e exibe um aviso com as duas versões — e é também por isso que atualizar na ordem errada é seguro em vez de destrutivo. Ele simplesmente aguarda. Na 5.2.3, a mesma incompatibilidade gerava um erro fatal no painel do fornecedor em vez de uma mensagem.

## Suspensão agora significa suspensão

Três coisas estavam erradas ao mesmo tempo aqui e, juntas, faziam com que um fornecedor suspenso estivesse menos suspenso do que a tela afirmava.

Um fornecedor suspenso **mantinha a capacidade de editar e excluir os próprios anúncios de veículos**. A suspensão remove a função de fornecedor e transforma esses anúncios em rascunhos, mas um filtro de permissões devolvia os direitos de edição e exclusão em qualquer veículo de autoria de quem fazia a solicitação. Histórico de reservas incluído. A metade desse filtro que concede direitos agora pergunta se o fornecedor está ativo; a metade que restringe continua exatamente tão abrangente quanto era.

Suspender também era **um caminho sem volta**. Funcionava, e toda tentativa de revertê-la depois falhava com "fornecedor não encontrado" — permanentemente —, enquanto a tela continuava listando o fornecedor como suspenso e continuava oferecendo o botão. Cinco endpoints pediam uma função que a suspensão remove. Um operador também não conseguia corrigir a cidade ou a taxa de comissão de um fornecedor suspenso.

E a **solicitação pendente de alteração de conta bancária** de um fornecedor suspenso **desaparecia** da aba do operador e do respectivo contador, porque eles também listavam por função. Uma solicitação que chegou pouco antes de uma suspensão agora ainda pode ser resolvida.

Separadamente, dois manipuladores de formulário mais antigos pegavam um ID de usuário diretamente da requisição e gravavam nele o status de fornecedor — apontado para qualquer conta, um deles podia marcar um desconhecido como fornecedor suspenso e transformar em rascunho tudo o que ele tinha criado. Nada no plugin gera os tokens que esses manipuladores exigem, então eles eram inacessíveis na prática, mas eram a mesma operação protegida por uma barreira mais fraca do que as rotas realmente em uso. Ambos agora verificam o alvo e recusam de forma visível.

## Cinco telas administrativas que não funcionavam

Cinco telas administrativas do Pro liam a lista de endpoints REST do plugin gratuito, que não descreve os do próprio Pro — então cada tela carregava e depois falhava. O Pro agora inclui o próprio mapa, e uma verificação compara esse mapa com as rotas realmente registradas. Outras duas telas, que ficavam em branco em vez de mostrar um erro quando faltavam dados, agora têm o problema contido, de modo que o restante da página continua funcionando.

O painel do fornecedor também foi corrigido: um fornecedor com uma licença válida estava sendo identificado como cliente, o que lhe custava a navegação e o painel, e os números financeiros no topo mostravam zero em vez de ler o registro de comissões.

## Agora você será avisado quando houver um novo Pro

O Pro é distribuído pelo wpalemi.com e não pelo diretório do WordPress.org, então a verificação de atualizações do próprio WordPress nunca teve nada a dizer sobre ele — e, até agora, nós também não. A tela Plugins agora mostra uma linha nossa quando há uma versão mais recente disponível. Ela não entra no fluxo de atualizações do WordPress; apenas avisa você.

## Também corrigido

Um grupo de recursos pagos tinha parado de funcionar quando o plugin gratuito removeu código que o Pro vinha usando emprestado: o conjunto de contexto de serviços adicionais, o conjunto de confiabilidade e penalidades de veículos, os corpos dos e-mails de notificação de mensagens, os modelos de e-mail realocados junto com quaisquer personalizações que você tivesse salvado, as definições de atributos dos shortcodes pagos, a folha de estilos premium dos resultados de traslado e a própria função de fornecedor.

O Pro também não carregava o próprio catálogo de traduções, então a tradução para o turco nunca aparecia. Serviços adicionais exclusivos de traslado estavam sendo oferecidos no lado do aluguel. A tela de relatórios gravava um rótulo traduzido no campo de status de uma reserva. E as migrações do banco de dados agora funcionam no MySQL 8, além do MariaDB.

---

O changelog completo acompanha o plugin nos dois idiomas. Se você está atualizando a partir da 5.2.3, tudo o que foi descrito acima aconteceu nesse intervalo.
