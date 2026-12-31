---
slug: rentiva-pro-v6.9.1-release
title: "MHM Rentiva Pro 6.9.1 — Relatórios prontos para o pagamento na retirada e textos que mantêm suas quebras de linha"
authors: [maxhandmade]
tags: [release, rentiva, pro, reports]
date: 2026-12-29T12:00
---


A versão 6.9.1 prepara o Pro para o tipo de pagamento **Pagamento na retirada** do [MHM Rentiva 6.9.0](/blog/rentiva-v6.9.0-release). **Atualize o Pro antes de ativar esse tipo de pagamento.** O Pro 6.9.1 requer o MHM Rentiva 6.7.0 ou posterior, então você pode atualizar os dois em qualquer ordem. Nenhuma etapa de banco de dados é executada. Sites licenciados veem uma linha "6.9.1 está disponível" abaixo de MHM Rentiva Pro na tela de Plugins; baixe o ZIP da sua conta em wpalemi.com e envie-o.

<!--truncate-->

## A receita é contabilizada quando o dinheiro entra

Os relatórios, os números de clientes e a atividade de um fornecedor contabilizam uma reserva paga na retirada **assim que o pagamento dela é marcado**, e não quando a solicitação é aprovada. As demais reservas são contabilizadas como antes.

A configuração **Pagamento na retirada** agora também informa que os veículos de fornecedores e os traslados são pagos normalmente. Consulte [Pagamento na retirada](/docs/core-configuration/payments#pay-at-pickup).

## Seus textos mantêm as quebras de linha

O contrato do fornecedor, o endereço da empresa nos extratos e o rodapé dos extratos não perdem mais as quebras de linha quando todas as configurações são salvas juntas, por exemplo pelo assistente de configuração. Se um texto já tiver virado uma única linha longa, adicione as quebras de linha novamente e salve.

## PHP 8.2

O Pro agora requer PHP 8.2 ou mais recente, assim como o próprio MHM Rentiva desde a versão 6.7.1.

---

**Onde obter.** O MHM Rentiva Pro está disponível na sua conta em [wpalemi.com](https://wpalemi.com). A atualização anterior está nas [notas de versão do Pro 6.9.0](/blog/rentiva-pro-v6.9.0-release).
