---
slug: rentiva-pro-v6.3.0-release
title: "MHM Rentiva Pro 6.3.0 — IBANs e documentos de fornecedores criptografados em repouso, mensagens reconstruídas como conversas e todas as configurações de fornecedores em um só lugar"
authors: [maxhandmade]
tags: [release, rentiva, pro, vendor, security, messages, admin]
date: 2026-10-11T06:30
---

A versão 6.3.0 protege o que os fornecedores entregam: IBANs, documentos de identidade e documentos de veículos são criptografados e mantidos fora da biblioteca de mídia. As mensagens são reconstruídas como conversas, e a Gestão de fornecedores ganha uma página de detalhes do fornecedor e um único lugar para todas as configurações de fornecedores. **Atualize primeiro o MHM Rentiva (Lite) para 6.2.0 e depois o Pro.** O MHM Rentiva Pro 6.1.0 ou anterior para com um erro no painel do fornecedor ao lado do MHM Rentiva 6.2.0, então faça as duas atualizações uma logo após a outra.

<!--truncate-->

## IBANs e documentos de fornecedores são criptografados em repouso

- **IBANs e documentos de identidade** (RG, carteira de motorista, comprovante de endereço) são criptografados e armazenados fora da biblioteca de mídia. Os documentos são aceitos somente em JPG, PNG ou PDF e têm o tipo e o tamanho verificados. Os administradores revelam um IBAN com Mostrar / Copiar / Ocultar e abrem documentos por rotas que registram quem os visualizou; os extratos de repasse mostram um IBAN mascarado.
- **Documentos de registro e de seguro do veículo** também saem da biblioteca de mídia pública. A tela de edição do veículo tem uma caixa Documentos do veículo com registro de quem visualizou, e o administrador recebe um e-mail quando um fornecedor renova um documento.
- **Na atualização, os IBANs e documentos existentes são convertidos, e os anexos de documentos antigos são excluídos da biblioteca de mídia depois de copiados** para o armazenamento criptografado. As entradas de galeria ou de capa que apontavam para esse arquivo são removidas.

**Recomendado:** sem configuração adicional, as chaves de criptografia vêm das chaves do WordPress em `wp-config.php`, de modo que alterar essas chaves torna ilegíveis os IBANs e documentos armazenados. Defina `MHM_RENTIVA_SENSITIVE_KEY` em `wp-config.php` para dar aos dados uma chave própria — um aviso no painel administrativo recomenda isso, explica onde colocá-la e exibe uma linha `define()` pronta com uma chave nova.

:::caution Limitação conhecida
Um fornecedor cujo IBAN não pôde ser lido após a atualização — por exemplo, porque as chaves do WordPress em `wp-config.php` foram alteradas depois que o fornecedor foi aprovado — **não pode solicitar um repasse até que o IBAN seja informado novamente, e a versão 6.3.0 não tem formulário para informá-lo.** O aviso administrativo nomeia cada um desses fornecedores e traz um link para ele.
:::

## Mensagens, reconstruídas como conversas

Uma conversa é uma primeira mensagem mais suas respostas. Há uma nova caixa de entrada administrativa e uma visualização de conversa — prioridade, última atividade, cliente, status e reserva relacionada — com cartões laterais que se recolhem e lembram seu estado. Os clientes veem somente as próprias conversas, em texto simples. As regras de e-mail são claras: um e-mail de status somente para uma alteração individual feita por um administrador, exatamente um e-mail por resposta de administrador, nenhum para ações em massa ou para a atualização, e uma resposta automática somente para uma nova conversa. As mensagens têm permissões próprias. As mensagens existentes são convertidas uma única vez, na atualização, sem enviar e-mail. As notificações por e-mail de mensagens agora podem realmente ser desativadas.

## Gestão de fornecedores

- **Uma página de detalhes do fornecedor:** números, contato (cidade editável), pagamento e impostos com a revelação auditada do IBAN, a solicitação aprovada e seus documentos, confiabilidade e selo, a comissão efetiva e sua origem, reservas e avaliações dos veículos do fornecedor, e suspender / reativar.
- **A Gestão de fornecedores abre em Fornecedores ativos**, com e-mail, cidade, quantidade de veículos, comissão efetiva e avaliação de cada fornecedor, uma faixa de contadores e um cartão "Receita por cidade". As ações de aprovar, rejeitar, IBAN e suspender são confirmadas dentro da própria página, em vez de uma janela pop-up do navegador. Uma solicitação é recusada se seus três documentos não estiverem anexados.
- **Todas as configurações de fornecedores passam para Configurações do plugin > Marketplace de fornecedores**, e a Gestão de fornecedores perde sua aba Configurações. Uma nova opção "Aceitar novas solicitações de fornecedores" vem ativada por padrão. As configurações da taxa de anúncio agora são realmente salvas. As oito opções avulsas de fornecedores são movidas para lá na atualização.
- Na tela **Clientes** do MHM Rentiva, os fornecedores exibem um selo "Fornecedor" ou "Fornecedor suspenso", e a tela **Reservas** ganha um filtro e uma coluna de Fornecedor.

## Correções

- **Uma instalação nova sem taxa de comissão salva não quebra mais pagamentos, conclusões e reembolsos do WooCommerce.** A comissão fica retida com uma nota no pedido e é registrada com a taxa salva posteriormente; um aviso administrativo mostra quantas estão retidas.
- Uma solicitação de fornecedor pendente não esvazia mais o painel de todos os outros clientes conectados.
- Os e-mails para fornecedores (13 modelos e o extrato de repasse) levam à seção correspondente do Painel do fornecedor em vez de mandar os fornecedores de volta para Minha conta.
- Os relatórios de clientes, veículos e receita contam somente reservas concluídas e confirmadas, e alterações simultâneas na taxa global não se sobrescrevem mais.
- Todos os seis widgets Elementor do Pro aplicam as configurações salvas neles, e configurações que eram salvas mas ignoradas agora são aplicadas — por exemplo, o layout "Vertical" da Busca de traslados e o filtro de tipo de origem das Rotas populares, que agora lista os tipos de local que você cadastrou. Configurações que nunca tiveram efeito foram removidas do bloco Mensagens, de Resultados de traslados, da Busca de traslados e das Rotas populares.

## Para desenvolvedores

Removidos: a action `mhmrentiva_message_read`, o filtro `mhmrentiva_account_vendor_panel`, os antigos manipuladores de formulário de mensagens e métodos como `Message::mark_as_read()`, `VendorApplicationManager::encrypt_iban()` / `decrypt_iban()`, e as rotas REST `GET/POST /vendors/settings`. `mhmrentiva_message_status_changed` agora passa o id da primeira mensagem da conversa e `array( 'actor' => … )`. **Os IBANs armazenados mudam de formato:** códigos que leem diretamente o meta do IBAN deixam de funcionar. Cinco etapas de banco de dados são executadas uma vez na atualização.

---

**Onde obter.** O Pro 6.3.0 é publicado no GitHub como `v6.3.0` e distribuído pelo download do MHM Rentiva Pro em wpalemi.com. Atualize primeiro o [MHM Rentiva para 6.2.0](/blog/rentiva-v6.2.0-release). O changelog completo acompanha o plugin nos dois idiomas.
