---
slug: rentiva-pro-v6.5.0-release
title: "MHM Rentiva Pro 6.5.0 — Comissão creditada ao fornecedor correto, solicitações de privacidade por e-mail, contrato de fornecedor funcional e relatórios no fuso horário do site"
authors: [maxhandmade]
tags: [release, rentiva, pro, vendor, privacy, security]
date: 2026-11-18T22:30
---

A versão 6.5.0 corrige a forma como o dinheiro dos fornecedores, os cancelamentos e os dados pessoais são tratados. A comissão agora vai para o fornecedor dono do veículo reservado; antes, ela podia ir para o cliente que fez a reserva. Um reembolso só estorna uma comissão que foi de fato creditada. Mensagens, dados de fornecedores e registros de consentimento agora aparecem nas ferramentas de privacidade do WordPress, e os botões "Solicitar exportação de dados" e "Solicitar remoção de dados" de Minha conta iniciam uma solicitação de privacidade confirmada por e-mail. Ativar "Exigir contrato de fornecedor" agora sempre exibe um contrato, com um modelo inicial quando o texto está vazio. Os relatórios e as análises de fornecedores seguem o fuso horário do site. **O Pro 6.5.0 exige WordPress 7.0 ou mais recente e MHM Rentiva (Lite) 6.4.0 ou mais recente: atualize primeiro o Lite e depois o Pro.**

<!--truncate-->

:::caution As linhas de comissão gravadas antes desta atualização não são corrigidas
A comissão agora vai para o dono do veículo reservado, e os veículos do próprio site não geram nenhuma linha de comissão. As linhas gravadas antes desta atualização não são corrigidas.
:::

:::caution Os botões de privacidade de Minha conta não agem mais imediatamente
"Solicitar exportação de dados" e "Solicitar remoção de dados" agora abrem uma solicitação de privacidade do WordPress que o cliente confirma por e-mail. Nada é baixado nem excluído a partir do botão.
:::

## A comissão vai para o fornecedor correto

- **A comissão é creditada ao fornecedor dono do veículo.** Ela era creditada ao cliente que fez a reserva (ou a ninguém), e um reembolso em um veículo do próprio site debitava o cliente. Agora um reembolso debita o fornecedor cujo crédito ele estorna, e os ganhos e as "reservas, últimos 30 dias" do painel do fornecedor contam as reservas corretas.
- **Um reembolso só cria uma linha quando há um crédito existente.** Um reembolso que chegava antes de o pedido ser pago (por exemplo, uma transferência bancária reembolsada ainda em processamento) deixava o fornecedor com um débito de um dinheiro que nunca foi creditado. Um reembolso pendente agora é gravado quando o pagamento é concluído, com a taxa de comissão desse crédito.
- **Os bloqueios por cancelamento se aplicam apenas a veículos de fornecedores.** Um administrador que cancelava uma reserva de um veículo próprio na tela de edição da reserva bloqueava as datas desse veículo por 30 dias. O bloqueio agora se aplica apenas a veículos anunciados por um fornecedor.
- **A pontuação de confiabilidade conta os cancelamentos corretos.** Ela contava qualquer cancelamento que tivesse o ID de usuário do fornecedor, incluindo um feito por um administrador que depois se tornou fornecedor ou por um fornecedor cancelando o próprio aluguel em Minha conta, e contava pela data de criação da reserva, de modo que uma reserva feita há sete meses e cancelada ontem era ignorada. Agora ela conta apenas os cancelamentos feitos como fornecedor, pela data do cancelamento, no fuso horário do site. As datas não são mais bloqueadas quando um fornecedor cancela o próprio aluguel em Minha conta.
- **Configurações ocultas:** "Período de rebloqueio de reserva cancelada (dias)" e "Pontos deduzidos por cancelamento" ficam ocultas nas configurações do Marketplace de fornecedores, porque ainda não há nenhuma tela que permita a um fornecedor cancelar a reserva de um cliente. Os valores salvos são mantidos e continuam valendo.
- **Dias de penalidade:** os dias de penalidade por cancelamento do fornecedor agora contam como reservados na busca de veículos e são liberados automaticamente após 30 dias (o dia do cancelamento mais 29). "Aplicar a todos" e "Remover de todos" não copiam nem apagam mais os dias de penalidade. As datas que você bloqueou manualmente são mantidas.

## Ferramentas de privacidade

- **Três entradas do Pro nas ferramentas de privacidade do WordPress.** Ferramentas > Exportar dados pessoais e Apagar dados pessoais agora incluem Mensagens (as conversas do cliente), Dados do fornecedor (solicitações, perfil, repasses, relatórios e pontuação de confiabilidade, incluindo candidatos recusados) e Registros de consentimento. Elas funcionam mesmo quando a licença expirou. As contas bancárias são exportadas apenas com os quatro últimos dígitos. Os registros de fornecedores são mantidos na remoção (retenção legal), e o resultado informa isso. O texto sugerido para a política de privacidade ganha uma seção do Pro.
- **A exportação do fornecedor é completa.** Agora ela percorre todas as solicitações, repasses e relatórios; antes, parava em 20 solicitações e 500 repasses ou relatórios e sempre informava que havia terminado, e os repasses recusados ficavam de fora.
- **As solicitações de Minha conta são confirmadas por e-mail** (veja o quadro acima). O e-mail de confirmação não é reenviado em até 10 minutos para a mesma conta e ação, e a exportação antiga, que também incluía tokens de sessão e o IBAN criptografado, foi removida.
- **Uma única resposta de consentimento.** O cartão de consentimento de privacidade em Minha conta e a verificação da reserva liam respostas diferentes, então um cliente que aceitou o cartão ainda podia ser tratado como se não tivesse consentido. Agora ambos leem uma única resposta.
- **Turco:** o aviso de consentimento cita a KVKK (Lei nº 6698) em vez do GDPR.

## Um contrato de fornecedor que sempre aparece

Com "Exigir contrato de fornecedor" ativado e o texto vazio, os candidatos não viam nenhum contrato e o administrador não via nenhum aviso. Um texto vazio agora exibe um modelo integrado e traduzível que abrange anúncios, reservas, comissão e repasses, cancelamentos, danos e seguro, dados pessoais, suspensão e rescisão, e alterações. Ele é um ponto de partida para revisão, não aconselhamento jurídico. O contrato também exibe formatação simples (títulos com #, **negrito**, listas com -, linhas divisórias com ---) em vez dos símbolos brutos.

## Relatórios no fuso horário do site

As datas das reservas nos relatórios de Clientes e de Reservas e na exportação CSV, os dias reservados do relatório de veículos, os intervalos padrão dos relatórios, o vencimento do bloqueio por cancelamento e os agrupamentos diários das análises de fornecedores agora seguem o fuso horário do site, então uma reserva perto da meia-noite não cai mais no dia errado.

## Correções e ajustes

- **As barras invertidas são mantidas.** Uma barra invertida digitada no formulário de veículo do fornecedor (título, descrição, marca, modelo, cor, quilometragem, placa, cidade), nos campos da solicitação de fornecedor e na nota de recusa, na referência externa de um repasse ("BANK\6" era salvo como "BANK6"), nas linhas de serviços adicionais do traslado e no histórico de pontuação do fornecedor era perdida ao salvar.
- **A tabela de fornecedores:** alterar um filtro na página 2 enviava a página 2 com o novo filtro e depois a página 1, e uma resposta lenta podia sobrescrever uma mais recente. Agora a página e os filtros mudam juntos em uma única requisição, a tabela e a paginação continuam visíveis durante o carregamento, e "Carregando…" aparece apenas antes da primeira resposta.
- **Tela de edição do veículo.** Ela exibe as caixas do Pro na ordem do novo design, depois das caixas laterais do Lite (a menos que você mesmo tenha organizado as caixas), cada uma com o rótulo "Pro". A caixa Ciclo de vida exibe o status como uma etiqueta colorida com um aviso quando faltam 10 dias ou menos, e suas cores são legíveis sobre o branco. As caixas Documentos e Traslado usam os mesmos estilos, e "somente aluguel" oculta os campos de traslado imediatamente em vez de deslizar.
- **O cartão de um veículo exclusivo para traslado** não tem mais botão de comparação, então a comparação contém apenas veículos que podem ser alugados.
- **Funciona com o Lite 6.4.0.** O Pro funciona com o formulário de reserva, Minha conta, comparação, calendário, contato e avaliações redesenhados no Lite 6.4.0. A janela de serviços adicionais do traslado exibe o símbolo da moeda do site sozinho, e a página de reservas do fornecedor carrega seus próprios estilos. Alterar locais ou executar uma importação de traslados atualiza a lista de locais em cache.
- **Lembrete de licença.** Nos últimos 14 dias, ele informa a data de vencimento, tem um link para a página da licença e oferece "Lembrar-me em 3 dias"; ele aparece nas telas do MHM Rentiva, em Plugins e no painel do WordPress, em vez de em todas as páginas do admin.
- **Turco:** "Details" é "Ayrıntı" em todos os lugares, como no Lite, o título do painel de filtros do diretório de fornecedores diz "Filtre" e o botão de aplicar do extrato do fornecedor diz "Filtrele".

## O que verificar após atualizar

- **Ordem de atualização:** primeiro o MHM Rentiva (Lite) 6.4.0, depois o Pro 6.5.0. Ambos precisam do WordPress 7.0 ou mais recente (antes era o 6.7).
- **Comissão:** as linhas gravadas antes desta atualização não são corrigidas; revise os ganhos anteriores dos fornecedores levando isso em conta.
- **Contrato de fornecedor:** se "Exigir contrato de fornecedor" estiver ativado, leia o texto que os candidatos agora veem, especialmente se o seu estava vazio.
- **Solicitações de privacidade:** avise seus clientes de que os botões de Minha conta agora enviam um e-mail de confirmação.
- **Configurações do Marketplace de fornecedores:** as duas configurações de cancelamento estão ocultas, mas seus valores salvos continuam valendo.

---

**Onde obter.** O Pro 6.5.0 está disponível no mesmo lugar de antes, para quem tem licença, em wpalemi.com. Atualize primeiro o [MHM Rentiva para a versão 6.4.0](/blog/rentiva-v6.4.0-release). O changelog completo acompanha o plugin nos dois idiomas.
