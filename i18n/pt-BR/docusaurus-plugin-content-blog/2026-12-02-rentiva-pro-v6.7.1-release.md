---
slug: rentiva-pro-v6.7.1-release
title: "MHM Rentiva Pro 6.7.1 — Endereço de perfil para fornecedores aprovados, fornecedores nos cards de veículos e extratos de repasse que listam reembolsos em linha própria"
authors: [maxhandmade]
tags: [release, rentiva, pro, vendor, payouts, license]
date: 2026-12-02T12:30
---

6.7.1 é uma pequena atualização para o marketplace de fornecedores. Um fornecedor que você aprova agora recebe o endereço do seu perfil, de modo que o card dele no diretório leva à página dele, e um fornecedor aprovado mantém a função de fornecedor quando você salva o perfil de usuário dele. Os cards de veículos de aluguel mostram o fornecedor, e o extrato de repasse lista os reembolsos de clientes em uma linha própria. **Atualize primeiro o MHM Rentiva (Lite) para 6.5.1, depois o Pro:** junto com um Lite mais antigo, o Pro 6.7.1 se desativa com um aviso. O Pro não executa nenhuma etapa de banco de dados nesta atualização. Sites licenciados veem a linha "6.7.1 está disponível" abaixo do MHM Rentiva Pro na tela de Plugins; baixe o ZIP da sua conta em wpalemi.com e envie-o.

<!--truncate-->

## Fornecedores

- **Aprovar um fornecedor lhe dá o endereço do perfil,** de modo que o card do fornecedor no diretório leva à página dele.
- **Um fornecedor aprovado ou com suspensão removida mantém a função de fornecedor** quando um administrador salva o perfil de usuário dele.
- **Os cards de veículos de aluguel mostram o fornecedor:** uma etiqueta **Revendedor**, o nome do fornecedor como link e a avaliação.
- **Livro-razão do fornecedor:** a coluna **Status** está traduzida.
- **Tela de candidatura de fornecedor:** **Contrato aceito** mostra o horário no fuso horário do site.
- **O aviso "As comissões de fornecedores não estão sendo registradas"** fica oculto em um site sem fornecedores.

## Extratos de repasse

- **Os reembolsos de clientes são uma linha separada "Reembolsos do período",** e não são mais contados como penalidades. Os extratos anteriores mostram cada reembolso uma única vez. Os totais não mudam.

## Locais

- **Locais > Último transfer** mostra a data da última reserva de traslado.

## Licença

- **A verificação do site durante a ativação** responde apenas com o hash do site. A constante `MHM_RENTIVA_LICENSE_PING_SECRET` não é mais lida, então você pode removê-la de `wp-config.php`.

## Editores

- **Mensagens:** a opção **Ocultar navegação** foi removida dos editores. Ela não tinha efeito, e as páginas existentes não mudam.
