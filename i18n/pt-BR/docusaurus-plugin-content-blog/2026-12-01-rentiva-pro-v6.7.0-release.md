---
slug: rentiva-pro-v6.7.0-release
title: "MHM Rentiva Pro 6.7.0 — Painel do fornecedor reconstruído com mensagens, novas telas de Relatórios, Exportação e Locais, e planilhas que não executam fórmulas"
authors: [maxhandmade]
tags: [release, rentiva, pro, vendor, messages, reports, export, transfer, security]
date: 2026-12-01T12:30
---

A versão 6.7.0 reconstrói as áreas em que fornecedores e administradores trabalham. O painel do fornecedor ganhou uma nova estrutura com visão geral, anúncios, reservas, ganhos, pontuação de confiança, perfil e mensagens; clientes e fornecedores trocam mensagens a partir de Minha conta e do painel do fornecedor, e os administradores podem advertir, suspender ou banir um fornecedor. Relatórios, Exportação, Locais e Solicitações de repasse são novas telas administrativas, e a tela de licença foi redesenhada. Todo arquivo CSV e XLS gerado pelo Pro agora neutraliza fórmulas de planilha, e a tela de Exportação exige a permissão "manage options". Em um veículo de fornecedor, o valor restante é pago on-line antes do fim do cancelamento gratuito, e a comissão do fornecedor é registrada para todo pedido pago. **Atualize primeiro o MHM Rentiva (Lite) para a 6.5.0 e depois o Pro:** junto com um Lite mais antigo, o Pro 6.7.0 se desativa e exibe um aviso. O Pro não executa nenhuma etapa de banco de dados nesta atualização. Sites licenciados veem uma linha "6.7.0 está disponível" abaixo de MHM Rentiva Pro na tela Plugins; baixe o ZIP na sua conta wpalemi.com e envie-o.

<!--truncate-->

:::caution Perguntas de clientes sobre o veículo de um fornecedor agora vão para esse fornecedor
Após a atualização, a pergunta de um cliente sobre o veículo de um fornecedor chega ao fornecedor. Para continuar recebendo essas perguntas você mesmo, defina Configurações > Mensagens > Perguntas de clientes como o site. Sem o marketplace de fornecedores, tudo continua indo para o site.
:::

:::caution Os números dos relatórios para o mesmo período podem diferir da 6.6.0
Vários cálculos dos relatórios estavam errados e foram corrigidos (veja Relatórios abaixo), por isso o mesmo período pode mostrar números diferentes dos anteriores.
:::

:::caution A tela de Exportação exige a permissão "manage options"
Uma função que tenha apenas a permissão "export" agora é recusada (403) na tela de Exportação, nos seus downloads e nas suas rotas REST.
:::

## Segurança

- **Todo arquivo CSV e XLS gerado pelo Pro** (exportações, arquivos de relatório, o CSV de repasses) neutraliza fórmulas de planilha, inclusive após um separador ou uma quebra de linha em localidades que usam ; como separador, como o turco e o alemão.
- **A tela de Exportação, seus downloads e suas rotas REST exigem a permissão "manage options"** (veja o quadro acima).
- **O tipo da foto de perfil de um fornecedor é lido a partir do arquivo,** e não do que o navegador informa, e a cidade, o local e a rota de um anúncio também são limitados à cidade do fornecedor no servidor.

## Mensagens entre clientes e fornecedores

- **Clientes (Minha conta) e fornecedores (painel do fornecedor) têm mensagens:** a lista e a conversa lado a lado, nova mensagem, pergunta a um fornecedor, denúncia ao site e um e-mail a cada nova mensagem. Abaixo do quadro de reserva na página de um veículo, uma linha informa quem responde, e "Perguntar sobre este veículo" abre o formulário de pergunta.
- **Limites:** um cliente pode abrir 5 novas conversas e enviar 30 mensagens por hora, cada uma com até 2.000 caracteres. Uma segunda pergunta sobre o mesmo veículo ou a mesma reserva entra na conversa aberta. Antes de uma reserva, números de telefone, endereços de e-mail e links nas mensagens ficam ocultos.
- **A tela administrativa de Mensagens tem seis caixas:** Todas, Veículos próprios, Perguntas gerais, Conversas com fornecedores, Denunciadas e Sem resposta há 24 horas. Um e-mail de lembrete é enviado para conversas sem resposta há 24 horas.
- **As conversas não são mais incluídas no arquivo de exportação do WordPress** (Ferramentas > Exportar). As conversas de um cliente excluído podem ser encontradas por meio de uma solicitação de privacidade pelo último endereço de e-mail dele.

## Um painel do fornecedor reconstruído

- **Uma nova estrutura:** o título da página é o nome da seção, o nome e a avaliação do fornecedor ficam acima dele, o menu é uma linha de abas acima do conteúdo (como em Minha conta), "+ Novo anúncio" abre o formulário dentro do painel e "Sair" fica ao lado.
- **Visão geral, anúncios e reservas foram redesenhados:** cartões de saldo, uma lista de tarefas, horários de retirada e devolução, uma página de detalhes da reserva e "relatar um problema". Novas telas mostram a pontuação de confiança, Meu perfil (foto, endereço público, telefone, cidade, sobre) e um arquivo de reservas (Todas, Próximas, Passadas, Canceladas).
- **Um novo IBAN para repasses, com segurança:** o fornecedor solicita outro IBAN em Meu perfil; um código de 6 dígitos é enviado por e-mail, o proprietário do site aprova e, até lá, os repasses continuam indo para o IBAN cadastrado.
- **As páginas de diretório, perfil e candidatura de fornecedores foram redesenhadas** e ficam entre o cabeçalho e o rodapé do tema em temas de blocos. O perfil de um fornecedor lista todos os veículos ativos (veículos que ninguém havia avaliado ficavam de fora), e a aba Torne-se um fornecedor em Minha conta tem a mesma largura das outras abas.
- **Corrigido no painel:** a janela de denúncia e recurso nunca abria; após um saque rejeitado, um recurso podia continuar aberto e ainda registrar uma penalidade; a mesma penalidade podia ser reembolsada duas vezes; uma denúncia aceita tornava o anúncio permanentemente isento; um fornecedor podia denunciar o anúncio, a reserva ou a penalidade de outro fornecedor, ou assumir o endereço de perfil antigo de outro fornecedor. A tabela de reservas não corta mais seus botões, a página de detalhes da reserva tem seus estilos e o formato de valores da loja, os movimentos do livro-razão mostram nomes legíveis, nenhum formulário de repasse é exibido para uma solicitação que seria recusada, as mensagens do formulário de novo anúncio podem ser traduzidas, uma segunda foto não descarta mais a primeira e uma cilindrada vazia não aparece mais como "0".

## Repasses e contas de fornecedores

- **A tela Solicitações de repasse.** As solicitações são aprovadas uma a uma com o número da transferência do banco, que é impresso no comprovante, ou rejeitadas com um motivo; o gerenciamento de fornecedores tem "Redefinir o IBAN". O fornecedor vê o link do comprovante e o motivo da rejeição, e um fornecedor pode ter apenas uma solicitação de repasse aberta por vez.
- **Advertir um fornecedor** a partir de uma conversa ou da página do fornecedor: o fornecedor recebe um e-mail e vê a advertência no painel, e as advertências contam por doze meses para uma sugestão de suspensão. Suspender funciona apenas em um fornecedor ativo e remover a suspensão apenas em um suspenso; caso contrário, a solicitação é recusada (409).
- **Cancelar e banir a conta de um fornecedor:** os anúncios são retirados, as conversas abertas são encerradas, o saldo restante vai para uma única solicitação de repasse e o fornecedor recebe um e-mail. Uma aba Banidos lista essas contas, um fornecedor banido não pode se candidatar novamente, e Ferramentas > Exportar dados pessoais inclui as advertências e o registro do banimento.
- **Corrigido:** a configuração "congelar todos os repasses de fornecedores" agora interrompe os repasses, uma solicitação de repasse pode ser rejeitada, uma solicitação pendente mostra a data correta e um modelo de e-mail que nunca era enviado agora é enviado.

## Dinheiro nas reservas de fornecedores

- **Em um veículo de fornecedor, o valor restante é sempre pago on-line antes do fim do cancelamento gratuito;** a configuração Pagamento restante do Lite se aplica aos veículos do próprio site. Um traslado de fornecedor reservado tarde demais para um sinal é pago integralmente. A página de reserva do painel do fornecedor mostra a situação do valor restante (a pagar até uma data, transferência bancária pendente, em espera, não pago, pago) em vez de "A pagar na retirada".
- **A comissão do fornecedor é registrada para todo pedido pago** de uma reserva (sinal, valor restante, alteração de preço) quando o pedido está Processando, em vez de apenas quando está Concluído; o pagamento na entrega continua sendo registrado em Concluído.
- **Um pedido pago que deixa o status de pago sem um reembolso total** tem sua comissão retida do saldo, dos valores pendentes e dos repasses do fornecedor, e um aviso administrativo oferece liberá-la ou reembolsar o pedido no WooCommerce.
- **Uma reserva com um pagamento feito ou em andamento não pode ser trocada** entre os veículos do site e os veículos de fornecedores; do mesmo lado, ela mantém suas condições.
- **Os fornecedores recebem um e-mail** quando uma reserva é feita em seu veículo ou quando o status dela muda, inclusive quando a alteração ocorre na própria visita do fornecedor à página em sites com `ALTERNATE_WP_CRON`. O e-mail contém apenas o nome do cliente, o número visível da reserva e a moeda da loja, não exibe mais "Status do pagamento: Desconhecido", e um corpo salvo no editor de modelos não congela mais o valor, a situação do pagamento ou "Aluguel de carro" como texto fixo.

## Relatórios

- **A tela de Relatórios foi reconstruída:** um único controle de período para todas as abas, uma comparação com o período anterior e gráficos com um resumo para leitores de tela e uma versão em tabela.
- **Cálculos corrigidos:** a receita média diária era dividida apenas pelos dias com faturamento; a ocupação média ignorava veículos nunca alugados; o último dia do período não era contado como alugado; o total de receita por veículo parava em 20 veículos; "novo cliente" contava clientes recorrentes; um método de pagamento não registrado aparecia como "Unknown" sem tradução.

## Exportação

- **A tela de Exportação foi reconstruída** com as abas Reservas, Veículos e Logs do aplicativo, filtros, uma pré-visualização, uma caixa de arquivo e um histórico. As datas no CSV estão no horário do site em vez de GMT; os arquivos de reservas passam a incluir o veículo, os horários de retirada e devolução e os locais do traslado; os cabeçalhos do CSV seguem o idioma do site. O histórico mantém as últimas 50 exportações em vez de uma semana. Um administrador licenciado ganha um atalho de Exportação na lista de reservas.
- **Corrigido:** os arquivos JSON de veículos não incluem mais campos de log do aplicativo, as exportações JSON não são mais cortadas em 50 linhas, a contagem da pré-visualização é igual à do arquivo, e uma exportação sem registros não baixa nada e informa isso.
- **Obsoleto:** nas exportações JSON, as chaves antigas de data e contato permanecem ao lado das novas chaves `created` e `customer_*` e serão removidas na 7.0. O número vazio de "distribuição regional" do relatório também será removido na 7.0.

## Locais, rotas e traslados VIP

- **Locais e Rotas de traslado são uma única tela com duas abas;** o antigo item de menu Rotas de traslado foi removido e seu endereço abre a aba Rotas. Uma rota pode adicionar seu trajeto de volta, mostra uma pré-visualização do preço por km e lista seus veículos.
- **Corrigido:** um local ou uma rota ainda usados por anúncios, veículos, fornecedores ou reservas passadas podiam ser excluídos, e estes perdiam o nome do lugar; agora Excluir fica desativado e o servidor recusa a ação. Uma segunda rota entre os mesmos dois lugares e uma rota que começa onde termina são recusadas. Uma rota salva com preço vazio não aparece mais como gratuita.
- **A barra de busca, os resultados, a janela de serviços adicionais e as rotas populares do traslado VIP foram redesenhados,** com uma configuração de cadeirinha infantil e uma linha do fornecedor. Um serviço adicional de traslado pode ser escolhido mais de uma vez, até o seu próprio máximo.
- **Traslados de aeroporto incluem um número de voo e um período de espera gratuito.** Um atraso de voo informado desloca a retirada dentro da reserva, avisa o administrador e o fornecedor, alerta sobre sobreposições e aparece em uma caixa do painel. Quando um atraso invade a reserva seguinte no mesmo veículo, um administrador ou o fornecedor pode atribuir a essa reserva outro veículo da mesma categoria ou superior, e o cliente aprova ou recusa por um link enviado por e-mail.

## Tela de licença, traduções e visual administrativo

- **A tela de licença foi redesenhada,** com a chave exibida mascarada, dez estados claros (nenhuma, ativa, expirando, carência, expirada e outros) e um layout que se adapta ao celular. Ela não mostra mais uma chave expirada como "Edição Lite ativa" e, após o período de carência, informa que o site ficou off-line por tempo demais em vez de "mais 0 dias".
- **As traduções para alemão, espanhol, francês, italiano e português do Brasil acompanham o Pro,** além do turco.
- **As telas administrativas do Pro compartilham o visual administrativo do MHM Rentiva:** cartões de 4 px, selos de status arredondados, um espaçamento de bloco único e avisos abaixo do título da página. No celular, tabelas largas rolam dentro da sua caixa e os valores dos Relatórios não transbordam mais. Em temas com coluna de conteúdo estreita, a tela de Mensagens do painel do fornecedor mostra a lista ou a conversa, em vez de espremer a conversa a uma palavra por linha.
- **Também:** a recomendação de dar aos IBANs e documentos de identidade uma chave de criptografia própria pode ser dispensada ("Entendi, não mostrar novamente") e permanece em Ferramentas > Saúde do site. Textos escritos por uma pessoa (marca do anúncio, observações, mensagens, denúncias, motivos de rejeição, comprovantes, o texto Sobre) mantêm "%10" e barras invertidas; textos salvos anteriormente não são restaurados. Após uma importação do WordPress, o painel administrativo não exibe mais um aviso apontando para uma página "Transfer Import" que nunca existiu, e a tela de Licença em alemão não diz mais "noch" duas vezes.

## Para desenvolvedores e proprietários de sites

- **Removido:** as rotas REST `/customer/messages*` e `/customer/bookings`. Os locais e rotas do painel administrativo usam novas rotas REST `admin/places`; os antigos manipuladores de formulário permanecem nesta versão.
- **O novo filtro** `mhmrentiva_pro_unpaid_processing_methods` lista os métodos de pagamento cuja comissão aguarda o status Concluído (pagamento na entrega por padrão). As linhas do livro-razão podem ter o novo status `held`, que nenhum saldo ou repasse contabiliza.
- **Na atualização:** o histórico de exportações passa do cache de uma semana para uma opção armazenada na primeira leitura, os caches de relatórios são reconstruídos na primeira visualização e uma tarefa horária de lembrete para conversas sem resposta é agendada no próximo carregamento de página.
