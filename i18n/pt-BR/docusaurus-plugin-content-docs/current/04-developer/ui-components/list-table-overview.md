---
id: list-table-overview
title: "Padrões de tabelas de listagem (AbstractListTable)"
sidebar_label: "Notas sobre tabelas de listagem"
sidebar_position: 4
---

![Versão](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Atualizado](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Objetivo
Esta página descreve a classe `AbstractListTable` — a base de todas as tabelas do painel administrativo do MHM Rentiva — e os padrões de listagem de dados que ela impõe.
:::

# 📋 Padrões de tabelas de listagem

O MHM Rentiva usa uma camada **Abstract** que moderniza a classe nativa `WP_List_Table` do WordPress e elimina a duplicação de código.

---

## 🏗️ Arquitetura do AbstractListTable

A `AbstractListTable` gerencia de forma centralizada as necessidades comuns de todas as subtabelas (Pagamentos, Clientes, Mensagens etc.):
- **Paginação automática:** gerenciamento de limite e deslocamento (offset) via `set_pagination_args`.
- **Ordenação:** aplicação automática da lógica ASC/DESC baseada em colunas.
- **Pesquisa:** integração de pesquisa global via o parâmetro `s`.
- **Segurança (Nonce):** verificação automática de nonce para ações em massa.

---

## 🛠️ Como criar uma tabela de listagem

Para adicionar uma nova tabela ao sistema, estenda a classe `AbstractListTable` e implemente os seguintes métodos:

| Método | Responsabilidade |
| :--- | :--- |
| `get_singular_name()` | Nome no singular (ex.: `payout`). |
| `get_plural_name()` | Nome no plural (ex.: `payouts`). |
| `get_data_query_args()` | Argumentos de recuperação de dados (compatíveis com `WP_Query`). |
| `get_total_count()` | Contagem total de registros (para a paginação). |
| `process_bulk_action()` | Lógica das ações em massa (Aprovar, Excluir etc.). |

---

## 🔄 Fluxo de preparação dos dados

```mermaid
graph TD
    A[prepare_items] --> B[handle_bulk_actions]
    B --> C[get_pagenum & per_page]
    C --> D[get_paginated_data]
    D --> E[apply_sorting & apply_custom_filters]
    E --> F[WP_Query]
    F --> G[populate items array]
```

---

## 🧩 Métodos auxiliares integrados

As subclasses podem usar métodos integrados em vez de estruturas HTML complexas:
- **`render_status_badge()`:** converte códigos de status em selos coloridos.
- **`format_price()`:** formata a moeda e os separadores de milhar.
- **`render_row_actions()`:** gera links de ação rápida, como Editar/Excluir.
- **`create_view_link()`:** fornece um link seguro para a página de detalhes de um item.

## 🛡️ Protocolo de segurança

- **Exigência de nonce:** todas as ações em massa são verificadas via `mhmrentiva_listtable_nonce`.
- **Redirecionamentos:** `wp_safe_redirect` é usado após as ações em massa para evitar erros de "Reenvio de formulário".
- **Sanitização:** todos os parâmetros de filtro que chegam à tabela passam por `sanitize_text_field_safe`.

## Resumo da seção
- Novas tabelas devem sempre usar a classe `AbstractListTable`.
- A lógica de recuperação de dados deve ser encapsulada em `get_data_query_args`.
- `safe_output` ou as funções de escape do WordPress são obrigatórias em todas as camadas de saída.

## Histórico de alterações
| Data | Versão | Observação |
|---|---|---|
| 23.04.2026 | 4.27.2 | Tradução para o inglês adicionada. |
| 19.03.2026 | 4.21.2 | Página reescrita do zero para refletir a arquitetura central do AbstractListTable. |
