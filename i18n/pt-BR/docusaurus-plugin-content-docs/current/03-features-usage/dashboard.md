---
id: dashboard
title: "Painel"
sidebar_label: "Painel"
sidebar_position: 2
slug: /features-usage/dashboard
---

![Versão](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-usage_guide-0f766e?style=flat-square) ![Atualizado](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

O Painel mostra o seu negócio em um relance: números de reservas, o que ainda está em aberto, os próximos sete dias e atalhos rápidos. Acesse-o em **MHM Rentiva > Painel**. O título da página é "Painel", com o subtítulo "MHM Rentiva · Visão geral".

![Painel do MHM Rentiva](/img/docs/screens/dashboard.webp)

Os avisos administrativos aparecem abaixo do título da página, como em todas as telas do MHM Rentiva. Os avisos do próprio WordPress sobre atualizações, manutenção e versão do PHP também aparecem aqui (eles ficavam ocultos antes da 6.6.0). Quando um pagamento online do valor restante exige uma decisão (uma dívida não paga após a retirada, uma retenção que expirou, um pagamento que chegou após um cancelamento etc.), um aviso aqui informa a quantidade de reservas e leva até elas; consulte [Pagamento restante](../02-core-configuration/payments.md#remaining-payment). No celular, tabelas largas como **Reservas recentes** rolam dentro da própria caixa em vez de alargar a página.

---

## 📊 Cartões de resumo

Quatro cartões ficam no topo. Eles mostram números de todo o período, com o número deste mês e a variação em relação ao mês anterior:

- **Total de reservas:** todas as reservas, exceto as canceladas e reembolsadas, com a contagem deste mês.
- **Valor das reservas:** o preço das reservas confirmadas, em andamento e concluídas. É o valor reservado, não o dinheiro recebido; o que ainda está em aberto aparece na caixa **Pagamentos**.
- **Veículos ativos:** os veículos atualmente ativos, em relação ao total.
- **Alugados este mês:** o número de clientes diferentes que fizeram uma reserva este mês (reservas canceladas e reembolsadas não são contadas).

:::info Alterado na 6.4.0
Reservas canceladas e reembolsadas não são mais contadas em **Total de reservas**, na contagem deste mês nem em **Alugados este mês**; elas aparecem na caixa **Status das reservas**. O cartão "Receita total" agora é **Valor das reservas**, e o seletor "Últimos 30 dias", que não funcionava, no canto superior direito foi removido.
:::

---

## 📈 Gráficos e listas

- **Valor das novas reservas (últimos 7 dias):** um gráfico de barras com o valor reservado por dia nos últimos sete dias, com o total em **Esta semana**. Os dias são contados pela data em que a reserva foi criada, não pela data do aluguel. Os números no eixo do gráfico seguem o idioma do painel administrativo.
- **Reservas recentes:** as reservas mais recentes, das criadas por último para as mais antigas, com as colunas Veículo, Cliente, Data, Valor e Status, e paginação **← Anterior / Próxima →**.
- **Próximas operações:** aluguéis (veículo, placa, datas de retirada → devolução, cliente e status) e traslados (Pro) que começam nos próximos 7 dias ("Nenhuma operação nos próximos 7 dias." quando não há nenhum).
- **Status das reservas:** o número de reservas em cada status, incluindo as canceladas e reembolsadas.
- **Pagamentos:** dois números.
  - **Pagamento pendente:** o que as reservas ainda devem, contado da mesma forma que a coluna **Pagamento** da lista de reservas mostra: o saldo restante após um sinal, reservas que não foram pagas de forma alguma (incluindo reservas offline) e reservas aguardando pagamento. Reservas canceladas, reembolsadas e totalmente pagas não devem nada.
  - **Sinal (retido):** os sinais de reservas confirmadas e em andamento que foram pagas com sinal.

---

## ⚡ Ações rápidas

Atalhos para **Adicionar nova reserva**, **Todas as reservas**, **Adicionar novo veículo**, **Todos os veículos**, **Configurações**, **Clientes** e **Serviços adicionais** (desde a 6.6.0, este último abre a tela de serviços adicionais). O MHM Rentiva Pro adiciona atalhos para as próprias telas (Relatórios, Fornecedores, Mensagens, Exportar); cada um aparece somente quando a sua licença inclui esse recurso.

---

## Lite e Pro

Todas as caixas do painel funcionam no Lite. Nenhuma caixa é exclusiva do Pro.

---

### Resumo da seção
- Os cartões e caixas contam o que foi **reservado**; **Pagamento pendente** mostra o que ainda está em aberto.
- Reservas canceladas e reembolsadas ficam fora dos totais e aparecem em **Status das reservas**.
- O painel é a primeira tela que você vê após instalar o plugin.

### Registro de alterações
| Data | Versão | Observação |
| :--- | :--- | :--- |
| 14.12.2026 | 6.6.0 | Avisos de atualização, manutenção e PHP do WordPress aparecem nas telas do plugin; o atalho Serviços adicionais abre a tela de serviços adicionais. |
| 02.12.2026 | 6.5.1 | O eixo numérico do gráfico segue o idioma do painel administrativo. |
| 01.12.2026 | 6.5.0 | Avisos abaixo do título, avisos de pagamento restante, layout para celular. |
| 18.11.2026 | 6.4.0 | Painel reescrito para a tela atual: cartão Valor das reservas, reservas canceladas não são mais contadas, Pagamento pendente inclui saldos de sinal e reservas offline não pagas, reservas criadas mais recentemente primeiro, seletor "Últimos 30 dias" removido. |
| 09.11.2026 | 6.3.1 | Correção: o Gráfico de receita e as Próximas operações não são exclusivos do Pro; todos os widgets do painel funcionam no Lite. Os atalhos de ações rápidas do Pro foram documentados. |
| 10.05.2026 | 4.36.0 | Migração completa para SPA em React. Widgets PHP legados removidos. |
| 19.03.2026 | 4.6.3 | Guia do painel atualizado com métricas reais da interface. |
