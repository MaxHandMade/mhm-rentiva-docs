---
id: dashboard-widgets
title: "Arquitetura dos widgets do painel (UI e análises)"
sidebar_label: "Widgets do painel"
sidebar_position: 2
---

![Versão](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Documentação](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Atualizado](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Objetivo
Esta página descreve a arquitetura dos cartões de KPI, widgets e componentes de análise usados tanto no painel administrativo do WordPress quanto nos painéis de usuário no frontend.
:::

# Arquitetura dos widgets do painel

Na documentação do MHM Rentiva, "Widget" se refere a blocos de interface independentes que exibem dados visualmente e oferecem interações. Esses blocos operam em duas camadas principais: **Frontend (Elementor)** e **Admin (tabelas de listagem personalizadas)**.

---

## 1. Camada de widgets do frontend (Elementor)

Todos os componentes visuais dos painéis do frontend (Cliente/Fornecedor) são gerenciados pela classe `ElementorIntegration`.

### Widgets principais de KPI
Todos os cartões de KPI buscam seus dados de forma assíncrona via `TrendService`:
- **Widget Minhas reservas:** mostra a contagem de reservas ativas e as tendências de crescimento.
- **Widget Histórico de pagamentos:** apresenta os ganhos e o histórico de pagamentos do fornecedor em forma de tabela.
- **Widget Minhas mensagens:** reflete em tempo real a contagem de mensagens não lidas.

---

## 2. Camada de widgets do admin

Os widgets do painel administrativo são gerenciados pelas classes `DashboardPage.php`, `Reports.php`, `Messages.php` e `RevenueReport.php`.

### Widget de estatísticas (Stats)
- **Design:** layout em grade 2×2 com ícones e cores via CSS inline.
- **Cache:** prefixo da chave de cache `mhmrentiva_dashboard_stats` (corrigido na v4.23.0; prefixo incorreto anterior: `mhm_dashboard_stats`).
- **Arquivo:** `Reports.php`

### Gráfico de receita
- **Formato de data:** datas localizadas via `date_i18n(get_option('date_format'))`.
- **Conjunto de dados de cancelamentos:** as reservas canceladas são exibidas separadamente com uma linha tracejada vermelha.
- **Fuso horário:** usa `wp_date('Y-m-01')` em vez de `gmdate('Y-m-01')` (para as datas de receita mensal).
- **Arquivos:** `RevenueReport.php` + `reports-charts.js`

### Próximas operações
- **Exibição de horário:** `start_date + start_time` são combinados e exibidos (o bug anterior de 00:00 foi corrigido).
- **ID exibido:** o ID do pedido do WC é exibido via `mhmrentiva_get_display_id()` com um link clicável.
- **Arquivo:** `Reports.php`

### Reservas recentes
- **Exibição de ID:** compatibilidade com o ID do pedido do WC via `mhmrentiva_get_display_id()`.
- **Arquivos:** `recent-bookings.php` + `transfer-widget.php`

### Widget de mensagens
- **Design:** CSS inline autocontido, selo de mensagens não lidas, iniciais no avatar e formato "há X tempo".
- **Arquivo:** `Messages.php`

### Pop-up do calendário
- **Exibição de horário:** campos `_mhmrentiva_start_time`/`_mhmrentiva_end_time` via `get_post_meta()` (em vez de SQL JOIN).
- **Arquivo:** `BookingColumns.php`

### Tabela de listagem de repasses (`PayoutListTable.php`)
A tabela central para operações financeiras, contendo:
- **Colunas de análise:** saldo atual, valor solicitado e status da transação.
- **Ações em massa:** aprovação em massa de pagamentos pendentes com um clique.
- **Compatibilidade bancária:** atualiza em tempo real os status das transações (Confirmada / Falhou) a partir da camada Processor.

---

## 3. Controle de acesso aos widgets Lite / Pro

Nenhum widget do painel administrativo é reservado ao Pro:

| Widget | Acesso | Proteção |
|---|---|---|
| Widget de estatísticas | Lite + Pro | — |
| Reservas recentes | Lite + Pro | — |
| Gráfico de receita | Lite + Pro | — |
| Próximas operações | Lite + Pro | — |
| Ações rápidas do Pro (Relatórios, Fornecedores, Mensagens, Exportar) | Pro | cada uma vinculada ao seu próprio recurso de licença, via o filtro `mhmrentiva_dashboard_quick_actions` |

---

## 4. Fuso horário e tratamento de datas

A partir da v4.23.0, todos os widgets do painel usam o fuso horário do WordPress:

| Anterior (incorreto) | Atual (correto) | Descrição |
|---|---|---|
| `time()` | `current_time('timestamp')` | Cálculos de contagem regressiva |
| `strtotime('today')` | `strtotime(wp_date('Y-m-d'))` | Início do dia |
| `gmdate('Y-m-01')` | `wp_date('Y-m-01')` | Datas de receita mensal |

**Arquivos:** `DashboardPage.php`, `upcoming-operations.php`, `Reports.php`

---

## 5. Sincronização de status

Chamadas `update_post_meta` não disparam o hook `save_post`. Hooks adicionais foram incluídos para garantir que o painel reflita o status corretamente:
- `updated_post_meta` — quando um meta existente é alterado
- `added_post_meta` — quando um novo meta é adicionado

**Arquivo:** `DashboardPage.php`

---

## 6. Integração com o WooCommerce

- **Imagem do veículo no e-mail:** o filtro `woocommerce_order_item_thumbnail` adiciona uma imagem do veículo aos e-mails de pedidos do WC.
- **Arquivo:** `WooCommerceBridge.php`

---

## 7. Fluxo de dados e desempenho

Os widgets usam uma camada de **cache Tier-1** para minimizar a carga no banco de dados:

```mermaid
graph TD
    A[Widget Render] --> B{Cache Hit?}
    B -- Yes --> C[Fast Render]
    B -- No --> D[TrendService::get_trend]
    D --> E[WP_Query / Ledger Sum]
    E --> F[Save to Cache - 1 Hour]
    F --> C
```

---

## 8. Regras de segurança

- **Isolamento de dados:** um fornecedor só pode ver os próprios dados (correspondência de `post_author`).
- **Verificação de capacidade:** o botão de aprovação em massa em `PayoutListTable` só fica visível para usuários com a capacidade `mhmrentiva_approve_payout`.
- **Segurança com nonce:** todas as requisições AJAX feitas pelos widgets do Elementor são verificadas com a chave de nonce `mhmrentiva_elementor`.

## Resumo da seção
- Os widgets do frontend são baseados no **Elementor** e usam `TrendService`.
- Os widgets do admin são gerenciados pelas classes `DashboardPage`, `Reports`, `Messages` e `RevenueReport`.
- O Gráfico de receita e as Próximas operações funcionam no Lite; o Pro apenas adiciona atalhos de ações rápidas para as próprias telas.
- Todos os widgets usam o fuso horário do WordPress (`current_time`, `wp_date`).
- Prefixo da chave de cache: `mhmrentiva_dashboard_stats`.

## Histórico de alterações
| Data | Versão | Observação |
|---|---|---|
| 09.11.2026 | 6.3.1 | Correção: o Gráfico de receita e as Próximas operações não são exclusivos do Pro; a linha do widget de Mensagens, que não podia ser verificada, foi removida e as ações rápidas do Pro foram adicionadas. |
| 23.04.2026 | 4.27.2 | Tradução para o inglês adicionada. |
| 27.03.2026 | 4.23.0 | 12 correções de widgets do painel documentadas: fuso horário, sincronização de status, horário do calendário, compatibilidade de ID, imagem no e-mail do WC, design das mensagens, gráfico de receita, cache de estatísticas, restrição Lite/Pro. |
| 19.03.2026 | 4.21.2 | Página atualizada para refletir a integração com o Elementor e a estrutura de KPI do TrendService. |
