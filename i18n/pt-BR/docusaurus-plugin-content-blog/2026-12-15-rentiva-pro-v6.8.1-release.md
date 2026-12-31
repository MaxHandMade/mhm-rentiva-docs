---
slug: rentiva-pro-v6.8.1-release
title: "MHM Rentiva Pro 6.8.1 — Anonimização completa de contas, nomes dos status do livro-razão de fornecedores, a observação da cadeirinha infantil e contagens no plural nos relatórios"
authors: [maxhandmade]
tags: [release, rentiva, pro, vendor, privacy, reports]
date: 2026-12-15T12:30
---

A versão 6.8.1 torna completa e confiável a anonimização de contas da limpeza automática de contas, mantém fornecedores suspensos ou banidos fora dessa limpeza, dá nome a cada status do livro-razão de fornecedores, preserva as barras invertidas na observação da cadeirinha infantil e usa formas no singular e no plural nas contagens dos relatórios. **O Pro não executa nenhuma etapa no banco de dados nesta atualização.** **Atualize o MHM Rentiva (Lite) para a 6.6.1 junto com ele:** o Pro 6.8.1 exige o MHM Rentiva 6.6.0 ou posterior. Sites licenciados veem uma linha "6.8.1 está disponível" abaixo do MHM Rentiva Pro na tela Plugins; baixe o ZIP na sua conta wpalemi.com e envie-o.

<!--truncate-->

## Anonimização de contas

- **Resultado confiável.** A limpeza não marca mais uma conta como anonimizada quando o WordPress recusou a atualização. Ela registra "User anonymization failed" e tenta novamente na próxima limpeza.
- **Completa.** Anonimizar uma conta substitui o login (`anonymous_<id>`), o e-mail (`anonymous_<id>@anonymized.invalid`) e o nome de exibição ("Anonymous User"). Ela limpa o perfil (nome e sobrenome, apelido, descrição, site), o telefone e o endereço do MHM Rentiva, os campos de cobrança e entrega do WooCommerce e os cartões de pagamento salvos, as senhas de aplicativo, as sessões e o carrinho persistente, e altera a senha. Nenhuma mensagem de "seu e-mail foi alterado" é enviada ao endereço antigo, e a opção "não me envie e-mails" é mantida.
- **Multisite.** Somente uma conta que pertence exclusivamente a este site e não é de um superadministrador é anonimizada.
- **Contas mantidas são registradas.** Uma conta mantida por retenção legal é registrada no nível de log padrão ("User retained…", uma vez por dia por usuário).
- **Fornecedores permanecem.** A conta de um fornecedor suspenso ou banido, mesmo que sua função tenha voltado a ser cliente, não é excluída nem anonimizada pela limpeza; o registro do fornecedor está sob retenção legal.

Consulte [Privacidade e dados pessoais](/docs/features-usage/privacy-personal-data).

## Fornecedores, serviços adicionais e relatórios

- **Livro-razão de fornecedores.** Cada status é exibido com seu nome traduzido e sua cor; um lançamento retido aparece como **Em espera**.
- **Observação da cadeirinha infantil.** A observação de um serviço adicional preserva as barras invertidas ao ser salva.
- **Contagens nos relatórios.** As contagens antes de um substantivo (dias, reservas, veículos) e a mensagem de duração mínima do relatório de fornecedores usam formas no singular e no plural em todos os idiomas incluídos.
- **Espanhol.** "Transfer" (o serviço de traslado de veículos) agora aparece como "Traslado"; os textos sobre transferência bancária não mudaram.

---

**Onde obter.** O MHM Rentiva Pro está disponível na sua conta [wpalemi.com](https://wpalemi.com). A atualização anterior está nas [notas de versão do Pro 6.8.0](/blog/rentiva-pro-v6.8.0-release).
