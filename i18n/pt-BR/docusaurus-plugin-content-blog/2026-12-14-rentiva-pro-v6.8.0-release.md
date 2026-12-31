---
slug: rentiva-pro-v6.8.0-release
title: "MHM Rentiva Pro 6.8.0 — Veículos de fornecedores nos documentos de aluguel e registros mantidos durante o período de retenção"
authors: [maxhandmade]
tags: [release, rentiva, pro, vendor, documents, privacy]
date: 2026-12-14T12:30
---

A versão 6.8.0 funciona com os documentos de aluguel e o período de retenção do MHM Rentiva 6.6.0. Os documentos do veículo de um fornecedor indicam o seu site como a plataforma intermediária e trazem o fornecedor como proprietário do veículo, e a exclusão de dados pessoais, o esvaziamento da lixeira e a limpeza automática de contas mantêm o que pertence a uma reserva durante o período de retenção que você definir. **Atualize primeiro o MHM Rentiva (Lite) para 6.6.0 e depois o Pro:** junto com um Lite mais antigo, o Pro 6.8.0 se desativa e exibe um aviso. O Pro não executa nenhuma etapa de banco de dados nesta atualização. Sites licenciados veem uma linha "6.8.0 está disponível" abaixo de MHM Rentiva Pro na tela de Plugins; baixe o ZIP na sua conta wpalemi.com e envie-o.

<!--truncate-->

## Veículos de fornecedores nos documentos de aluguel

Quando um veículo reservado pertence a um fornecedor, os documentos dele — o contrato de aluguel e os registros de retirada e devolução — continuam trazendo os dados comerciais do seu site, agora sob o título **Plataforma intermediária**, e acrescentam uma linha **Proprietário do veículo** com os dados do fornecedor: o nome do titular da conta (ou o nome de exibição), a cidade e a repartição fiscal com um número fiscal de 10 dígitos. Um número de 11 dígitos é um número de identidade pessoal e nunca entra no documento do locatário. Cada item é uma linha simples de no máximo 120 caracteres, fixada quando o documento é selado. Os dados são declarados pelo próprio fornecedor e não são verificados.

A equipe vê um aviso na caixa **Documentos** da reserva: "Este veículo pertence a um fornecedor. Os dados comerciais nos documentos dele são os do próprio site." Sites sem fornecedores não percebem nenhuma mudança, e isso continua funcionando após o fim de uma licença. Consulte [Gerenciamento de fornecedores](/docs/vendor/vendor-management) e [Documentos de aluguel](/docs/features-usage/rental-documents).

## Mantidos durante o período de retenção que você definir

- **A exclusão de dados pessoais** mantém as conversas de mensagens de uma reserva durante o período de retenção e as informa como mantidas: "N conversas de mensagens são mantidas até o fim do período de retenção da reserva correspondente." Uma nova solicitação após o período as exclui. Uma conversa cuja reserva não pode ser verificada também não é excluída, e isso é informado.
- **O esvaziamento automático da lixeira do WordPress** mantém uma conversa enviada para a lixeira cuja reserva esteja dentro do período de retenção; ela é removida quando o período termina. Excluí-la permanentemente de forma manual continua funcionando.
- **A limpeza automática de contas** não exclui nem anonimiza uma conta cuja reserva esteja dentro do período de retenção ou cujas reservas não possam ser lidas.

Consulte [Mensagens](/docs/features-usage/messages) e [Privacidade e dados pessoais](/docs/features-usage/privacy-personal-data).

## Nome

Os textos exibidos ao usuário trazem o nome completo do produto, MHM Rentiva: avisos de licença, telas de fornecedores e a função de fornecedor. Uma função de fornecedor criada como "Rentiva Vendor" é renomeada uma única vez.

---

**Onde obter.** O MHM Rentiva Pro está disponível na sua conta [wpalemi.com](https://wpalemi.com). A atualização anterior está nas [notas de versão do Pro 6.7.2](/blog/rentiva-pro-v6.7.2-release).
