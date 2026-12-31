---
slug: rentiva-pro-v6.7.2-release
title: "MHM Rentiva Pro 6.7.2 — Comissões de fornecedores registradas enquanto a licença está expirada, reservas pagas mantidas com o fornecedor e correções em e-mails e relatórios"
authors: [maxhandmade]
tags: [release, rentiva, pro, vendor, security, reports]
date: 2026-12-03T12:30
---

A versão 6.7.2 mantém completa a conta de um fornecedor. As comissões são registradas enquanto a licença está expirada ou em renovação, uma reserva paga permanece com o seu fornecedor e um pedido com pagamento na entrega que volta para Processando retém a sua comissão. Os e-mails salvos do Pro exibem os valores das tags como texto, e o relatório de clientes conta todos os clientes. **Atualize primeiro o MHM Rentiva (Lite) para a 6.5.2 e depois o Pro:** junto com uma versão mais antiga do Lite, o Pro 6.7.2 se desativa sozinho e exibe um aviso. O Pro não executa nenhuma etapa no banco de dados nesta atualização. Sites licenciados veem a linha "6.7.2 está disponível" abaixo de MHM Rentiva Pro na tela Plugins; baixe o ZIP na sua conta wpalemi.com e envie-o.

<!--truncate-->

## Comissões de fornecedores

- **Registradas enquanto a licença está expirada.** Enquanto o Pro estiver ativo, créditos, reembolsos e retenções são gravados mesmo quando a licença expirou ou está em renovação, de modo que os ganhos de um fornecedor estejam completos quando você renovar. Realizar os repasses (solicitações de repasse, extratos, quitação de saldo, o painel do fornecedor) ainda exige a licença. Pedidos pagos enquanto o Pro está desativado não são registrados.
- **O valor restante continua online** no veículo de um fornecedor enquanto a licença está expirada, assim como com uma licença.
- **Uma reserva paga permanece com o seu fornecedor.** Uma reserva com dinheiro comprometido pode ser movida para outros veículos do mesmo fornecedor, mas não para o veículo de outro fornecedor: "Uma reserva paga não pode ser movida para o veículo de outro fornecedor. Cancele-a e crie uma nova reserva." Requer o MHM Rentiva 6.5.2.
- **Pagamento na entrega que volta para Processando.** Um pedido movido de Concluído de volta para Processando retém a comissão do fornecedor, com uma nota no pedido para liberá-la somente após o recebimento do pagamento. Concluir o pedido novamente a libera.
- **Painel do fornecedor:** uma comissão pendente é liberada 7 dias após o pagamento; antes, o painel informava que ela era liberada quando o aluguel terminava.

## Segurança

- **Os corpos de e-mail salvos do Pro** (e-mails de fornecedor, de mensagem, de repasse e de veículo) exibem valores de tags, como o nome de um cliente ou uma mensagem, como texto. Requer o MHM Rentiva 6.5.2.

## Fornecedores, relatórios e a página de licença

- **Avatares de fornecedores:** o avatar com iniciais é um arquivo real em `uploads/mhm-rentiva-avatars/`. O avatar no cabeçalho de um fornecedor conectado não mostra mais uma imagem quebrada, e os dados estruturados da vitrine do fornecedor não trazem mais um endereço `data:` como imagem.
- **Relatório de clientes:** em um site com mais de 100 clientes, os totais, os grupos e as contagens de novos / que alugaram novamente abrangem todos os clientes do período. A lista mostra os primeiros 50.
- **Página de licença:** abrir **Desativar neste site** não comprime mais o texto do cartão de transferência; a confirmação é aberta abaixo dele.

## Para desenvolvedores

- **Filtrar** `mhmrentiva_pro_unpaid_processing_methods( array $methods, WC_Order $order )`: métodos de pagamento para os quais **Processando** significa que o dinheiro ainda não foi recebido (padrão `cod`). Eles seguem as regras de pagamento na entrega acima.
- **Removido:** o atributo `hide_nav` não utilizado de `[rentiva_vendor_bookings]`. As páginas que o definem são exibidas como antes.

---

**Onde obter.** O MHM Rentiva Pro está disponível na sua conta [wpalemi.com](https://wpalemi.com). A atualização anterior está nas [notas de versão do Pro 6.7.1](/blog/rentiva-pro-v6.7.1-release).
