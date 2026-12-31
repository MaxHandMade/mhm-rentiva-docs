---
slug: rentiva-pro-v6.4.0-release
title: "MHM Rentiva Pro 6.4.0 — Traslados cobram o sinal que você definiu, o carrinho de traslado tem preço calculado no servidor e pré-visualizações seguras nos editores"
authors: [maxhandmade]
tags: [release, rentiva, pro, transfer, payments, elementor, security]
date: 2026-10-24T06:30
---

A 6.4.0 faz com que os traslados cobrem o que as suas configurações determinam. O carrinho de traslado agora calcula o preço de cada traslado no servidor e cobra o sinal definido em Configurações > Traslado; antes, ele usava o preço enviado pelo navegador e sempre cobrava o valor integral. Os widgets Pro mostram pré-visualizações seguras nos editores, e os e-mails Pro passam a ter nomes traduzidos e a usar o idioma do site. Nenhuma etapa de banco de dados é executada na atualização. **Atualize primeiro o MHM Rentiva (Lite) para a 6.3.0 e depois o Pro.** Junto com o MHM Rentiva 6.2.1 ou anterior, o Pro 6.4.0 desativa os seus recursos até que o MHM Rentiva seja atualizado, então faça as duas atualizações uma logo após a outra.

<!--truncate-->

:::caution Verifique os sinais dos seus traslados
Os traslados agora cobram o sinal que você definiu em **Configurações > Traslado**, em vez do valor integral. **A taxa de sinal própria do veículo prevalece:** um veículo que armazena sua própria taxa (o padrão antigo gravava 10) também cobra esse sinal nos traslados, mesmo quando a configuração de traslado é "Pagamento integral obrigatório". Esvazie o campo de sinal do veículo para que ele siga a configuração de traslado. **A comissão do fornecedor é calculada sobre o valor cobrado on-line**, então, em um traslado desse tipo, ela é calculada sobre o sinal; um valor restante recebido off-line não gera nenhum registro de comissão.
:::

## Os traslados cobram o que as suas configurações determinam

- **A configuração de sinal do traslado é aplicada.** Independentemente do que fosse escolhido em Configurações > Traslado ("Tipo de pagamento" / "Taxa de sinal (%)"), os traslados eram cobrados integralmente. O carrinho agora cobra o sinal que você definiu.
- **A taxa de sinal própria do veículo substitui a configuração de traslado**, assim como acontece nos aluguéis — veja o quadro acima.
- **Os veículos de fornecedores** não recebem mais um sinal fixo de 20%; eles seguem a configuração geral do site.
- Em Configurações > Traslado, o campo de taxa de sinal começa em 1 (escolha "Pagamento integral obrigatório" para não cobrar sinal), e a tela explica que a taxa própria do veículo prevalece.
- Os tipos de local personalizados salvos na aba Traslado agora têm efeito; um valor antigo armazenado não os oculta mais.

## Um carrinho de traslado com preço calculado no servidor

- **O preço de cada traslado é calculado no servidor.** Um preço enviado pelo navegador é ignorado.
- **Um veículo que a busca de traslado não oferece para aquela rota não pode ser adicionado** — por não estar disponível para traslado, estar ocupado, não ter a rota atribuída ou ser pequeno demais.
- **O formulário de veículo do fornecedor não aceita mais um valor de sinal que ele não exibe.** Um fornecedor podia enviar esse valor manualmente e reduzir tanto o sinal quanto a base de cálculo da comissão.
- **As linhas do carrinho e do pedido mostram "Traslado VIP: A ➝ B"** no carrinho em bloco, no minicarrinho e no pedido salvo, em vez do nome genérico de reserva. Cada serviço adicional é listado uma única vez com seu preço, a linha extra "Total de serviços adicionais" foi removida, a linha da data de devolução fica oculta em todos os idiomas do site e a linha "Duração" nos pedidos agora é "Duração estimada", como no carrinho.

## Elementor e os editores

- **Os widgets do Elementor Resultados de traslado (11 configurações) e Minhas mensagens (1 configuração)** têm uma seção "Configurações adicionais" com as mesmas configurações dos seus blocos. Os padrões correspondem à saída atual, então as páginas salvas continuam com a mesma aparência.
- **Pré-visualizações seguras.** Nos editores do Elementor e de blocos, Resultados de traslado, Perfil do fornecedor, Minhas mensagens, Busca de traslado, Rotas populares e Diretório de fornecedores são renderizados dentro do mesmo quadro de pré-visualização dos widgets do MHM Rentiva. Até que você escolha os locais de busca ou um fornecedor, eles mostram traslados de exemplo, um fornecedor de exemplo e conversas de mensagens de exemplo com um aviso; locais escolhidos executam uma busca real e um fornecedor escolhido mostra o respectivo perfil. Suas próprias mensagens nunca aparecem e os formulários ficam inativos. O Perfil do fornecedor explica quando nenhum fornecedor é encontrado, em vez de mostrar uma caixa vazia.
- **Os blocos Pro estão traduzidos** e ficam na categoria "MHM Rentiva" junto com os blocos do MHM Rentiva. O prefixo "MHM " foi removido dos nomes dos widgets e blocos Pro, e dois títulos de blocos mudaram: "Mensagens" agora é "Minhas mensagens" e "Rotas de traslado populares" agora é "Rotas populares".

## E-mails

- **A pré-visualização de e-mails lista todos os 31 modelos Pro pelo nome traduzido** (antes eles apareciam como "Vendor approved", "Payout approved" e assim por diante, em inglês), cada um preenchido com dados de exemplo de fornecedor, repasse, comissão, relatório e mensagem, em vez de lacunas vazias.
- **Os e-mails Pro usam o idioma do site**, assim como os do MHM Rentiva, mesmo enquanto um administrador com outro idioma de perfil estiver trabalhando.

## Correções

- A exportação de dados pessoais voltou a incluir os veículos favoritos do cliente.
- As mensagens de erro na tela Minhas mensagens exibem seu texto; quatro delas estavam vazias.
- Resultados de traslado não exibe mais um resultado em cache desatualizado quando as configurações mudam duas vezes no mesmo segundo, e sua configuração `columns` tem um mínimo de 1, então 0 ou um valor não numérico não gera mais uma grade vazia.
- A unidade de duração do traslado ("min") está traduzida.
- **Turco:** "Deposit Rate (%)" agora aparece como "Kapora oranı", "Full Payment Required" aparece como "Tam ödeme gerekli", as strings de e-mail dizem "etkin" e os termos de retirada / devolução passaram a usar "Teslim alma / Dönüş".

:::caution Limitação conhecida (inalterada desde a 6.3.0)
Um fornecedor cujo IBAN não pôde ser lido após a atualização para a 6.3.0 não pode solicitar um repasse até que o IBAN seja informado novamente, e a 6.4.0 ainda não tem um formulário para informá-lo. O aviso do administrador lista cada um desses fornecedores.
:::

## Para desenvolvedores

Requer o MHM Rentiva 6.3.0 (antes era 6.2.0). Removidos: uma antiga página de configurações de traslado que nenhum menu ou link acessava, seu manipulador de salvamento e a action `admin_post_mhmrentiva_save_transfer_settings`. O carrinho de traslado lê apenas as chaves `mhmrentiva_transfer_deposit_*` da aba Traslado, e não mais `rentiva_transfer_deposit_*`. O Pro usa os hooks `mhmrentiva_cart_item_name`, `mhmrentiva_email_template_labels`, `mhmrentiva_email_preview_context` e `mhmrentiva_parity_labels` do MHM Rentiva. Os filtros `_html` de Diretório de fornecedores, Perfil do fornecedor e Rotas populares agora também recebem as saídas vazias antecipadas, com atributos normalizados.

---

**Onde obter.** O Pro 6.4.0 está publicado no GitHub como `v6.4.0` e é distribuído por meio do download do MHM Rentiva Pro em wpalemi.com. Atualize primeiro o [MHM Rentiva para a 6.3.0](/blog/rentiva-v6.3.0-release). O changelog completo acompanha o plugin nos dois idiomas.
