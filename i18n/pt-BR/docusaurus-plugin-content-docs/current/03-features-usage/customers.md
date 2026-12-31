---
id: customers
title: "Gerenciamento de clientes"
sidebar_label: "Clientes"
sidebar_position: 10
slug: /features-usage/customers
---
![Versão](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Atualizado](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info React SPA (desde a v4.39.0)
A página Clientes foi totalmente migrada para uma **React SPA** baseada na REST API na v4.39.0. Os arquivos legados `CustomersListTable.php`, `CustomersListPage.php`, `customers.js` e os arquivos CSS relacionados foram excluídos. Agora a página carrega instantaneamente, com busca em tempo real, colunas ordenáveis, um painel de detalhes deslizante e exclusão em massa — tudo sem recarregar a página.
:::

O gerenciamento de clientes é a seção central para construir uma base de clientes fiéis e acompanhar o histórico de reservas. Acesse o banco de dados completo de clientes em **MHM Rentiva > Clientes**.

---

## 📊 Análise de clientes (métricas principais)

No topo da página, quatro cartões mostram o crescimento e a atividade da sua base de clientes:

:::info Sem limite de clientes
A versão Lite não tem limite no número de clientes, por isso não há aviso de limite nesta tela.
:::

- **Total de clientes:** O número de todos os clientes no sistema.
- **Novos este mês:** O número de clientes que se cadastraram nos últimos 30 dias.
- **Clientes ativos:** Clientes com uma reserva nos últimos 90 dias.
- **Gasto médio:** O valor médio gasto por cliente.

---

![Lista de clientes com cartões de resumo](/img/docs/screens/customers.webp)

---

## 👥 Lista de clientes e resumo financeiro

A tabela de clientes permite que você meça o valor (LTV - Lifetime Value, valor do tempo de vida) que cada usuário traz para o seu negócio:

As colunas são **Cliente** (nome e e-mail), **Telefone**, **Reservas**, **Total gasto** e **Status** (VIP, Novo ou Ativo). Use o filtro **Todos / Ativos / Novos / VIP** acima da tabela para restringir a lista.

Em um celular, a página se ajusta à tela e a tabela rola lateralmente dentro da própria caixa, para que todas as colunas possam ser acessadas.

- **Reservas:** Número total de transações de aluguel/traslado concluídas pelo cliente.
- **Total gasto:** Receita total gerada por todas as transações do cliente (com o símbolo da moeda).

---

## ➕ Adicionar um novo cliente

A tela de cadastro manual de clientes foi simplificada para agilizar a operação. Clique em **"Adicionar cliente"** para abrir a tela **Adicionar novo cliente** (um link **Todos os clientes** no topo leva você de volta à lista) e informe os seguintes dados:

- **Nome do cliente:** (Obrigatório)
- **E-mail:** (Obrigatório) — o identificador único no sistema.
- **Telefone:** Para fins de comunicação.
- **Endereço:** Informações básicas de endereço para faturamento ou identificação do ponto de entrega.

---

## 🖱️ Painel deslizante de detalhes do cliente (v4.39.0+)

Clique em qualquer linha da tabela de clientes para abrir um **painel de detalhes deslizante** sem recarregar a página:

- **Nome, e-mail, telefone, endereço**
- **Data de cadastro**
- **Total de reservas** e **Total gasto**
- Datas da **primeira / última reserva**
- Links rápidos: **Editar cliente**, **Ver reservas**

As telas completas do cliente (**Detalhes do cliente**, **Editar cliente** e **Adicionar novo cliente**) começam com um link de retorno: **Todos os clientes** nas telas de detalhes e de adição, **Voltar para os detalhes do cliente** na tela de edição.

Pressione **Escape** ou clique fora do painel para fechá-lo.

O nome do cliente em uma linha abre o mesmo painel pelo teclado: coloque o foco nele com **Tab** e pressione **Enter** (desde a 6.6.1).

---

## 🔍 Busca em tempo real e ordenação de colunas (v4.39.0+)

- **Busca em tempo real:** debounce de 300 ms — sem recarregar a página.
- **Colunas ordenáveis:** **Cliente**, **Reservas** e **Total gasto**. Use o botão no cabeçalho da coluna: o primeiro clique ordena do maior para o menor (decrescente), e um segundo clique na mesma coluna inverte a ordem. A coluna ordenada é anunciada aos leitores de tela.
- **Selecionar tudo:** A caixa de seleção "selecionar todos" mostra uma marca tracejada (mista) quando apenas algumas linhas estão selecionadas, e as linhas selecionadas ficam com um tom azul-claro. Alterar a ordenação limpa a seleção.
- **Exclusão em massa:** Selecione as linhas pela caixa de seleção e clique em "Excluir selecionados". Uma confirmação do navegador evita exclusões acidentais.
- **Exportação CSV:** Baixa todos os clientes (paginados) ou apenas os IDs selecionados. A ação é processada no servidor via admin-post.php. **Reservas** e **Total gasto** são gravados como números, para que uma planilha possa somá-los. Qualquer texto que uma planilha possa executar como fórmula (que comece com =, +, - ou @, também após caracteres invisíveis, sinais de largura total ou após ;, ,, tabulação, | ou quebra de linha dentro da célula) recebe um ' na frente, para que seja aberto como texto simples. Por isso, uma aspa pode aparecer dentro de uma célula, por exemplo em uma lista de números de telefone.


---

## Componentes React (v4.39.0+)

| Componente | Finalidade |
| :--- | :--- |
| `StatsCards` | Quatro cartões de KPI com gradiente no topo da página |
| `SearchBar` | Campo de busca em tempo real com debounce |
| `FilterBar` | Controles de filtro por status / segmento |
| `CustomerTable` | Tabela paginada e ordenável |
| `CustomerPanel` | Painel de detalhes deslizante |
| `Pagination` | Controles de navegação entre páginas |

**Endpoints REST:**
- `GET /wp-json/mhm-rentiva/v1/customers` — paginação, busca, ordenação
- `GET /wp-json/mhm-rentiva/v1/customers/{id}` — detalhes
- `DELETE /wp-json/mhm-rentiva/v1/customers/bulk` — exclusão em massa

Todos os endpoints exigem a capacidade `manage_options`.

---

### Resumo da seção
- Acompanhe o crescimento de clientes com os **cartões de análise**.
- Identifique seus clientes VIP com a coluna **Total gasto**.
- Veja os detalhes do cliente instantaneamente com o **painel deslizante** (sem recarregar a página).
- Associe todas as reservas aos clientes por meio do **banco de dados central**.

### Registro de alterações
| Data | Versão | Observação |
| :--- | :--- | :--- |
| 15.12.2026 | 6.6.1 | As linhas de clientes abrem o painel de detalhes pelo teclado. |
| 01.12.2026 | 6.5.0 | O CSV de clientes escapa fórmulas após separadores e quebras de linha, com caracteres iniciais invisíveis e sinais de largura total; Reservas e Total gasto continuam como números. As telas de detalhes, edição e adição têm um link de retorno. Em um celular, a tabela de Clientes rola dentro da sua caixa. |
| 18.11.2026 | 6.4.0 | Documentadas a ordenação da tabela de clientes pelo cabeçalho da coluna com anúncio para leitores de tela, a marca mista de "selecionar todos" e as linhas selecionadas destacadas; cartões, colunas e filtro corrigidos conforme a tela atual. |
| 09.11.2026 | 6.3.1 | Correção: a caixa "Aviso de limite da Lite" foi removida. A versão Lite não tem limite de clientes e não mostra aviso de limite. |
| 11.05.2026 | 4.39.0 | Migração completa para React SPA. Busca em tempo real, colunas ordenáveis, painel deslizante, exclusão em massa, exportação CSV. Tabela de lista PHP legada + jQuery removidos. |
| 23.04.2026 | 4.27.2 | Documentação sincronizada com a versão atual do plugin. |
| 27.03.2026 | 4.23.0 | Documentada a posição do aviso da Lite (abaixo dos cartões de KPI). |
| 19.03.2026 | 4.21.2 | Lista de clientes, cartões de análise e formulário de cadastro atualizados conforme a interface real. |
| 26.02.2026 | 4.21.0 | Versão inicial criada. |
