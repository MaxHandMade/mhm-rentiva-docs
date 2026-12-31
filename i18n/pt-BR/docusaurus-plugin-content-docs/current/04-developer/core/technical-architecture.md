---
id: technical-architecture
title: "Arquitetura de módulos do MHM Rentiva"
sidebar_label: "Arquitetura de módulos"
sidebar_position: 4
---

![Versão](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Atualizado](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Objetivo
Este documento reúne, como referência técnica, os limites de responsabilidade, o fluxo de dados e a hierarquia de dependências entre serviços dos módulos do MHM Rentiva.
:::

# 🧱 Arquitetura de módulos do MHM Rentiva

O MHM Rentiva é construído com uma abordagem de **"Monólito Modular"** (Modular Monolith). Cada módulo é projetado como um "Serviço" ou "Gerenciador" autossuficiente, mas todo o sistema é coordenado pela classe raiz `MHMRentiva\Plugin` (Service Graph).

## 🚀 Service Graph e inicialização (bootstrap)

Para garantir desempenho e previsibilidade, o plugin segue uma ordem rigorosa de inicialização dos serviços. O método `Plugin::initialize_services()` gerencia essa hierarquia.

### 📊 Hierarquia entre módulos

```mermaid
graph TD
    A[Plugin::bootstrap] --> B[Core Services]
    B --> C[Post Types & Taxonomy]
    C --> D[Admin Services]
    C --> E[Frontend Services]
    D --> F[Financial Services]
    E --> G[Booking & Layout]
    F --> H[Vendor & Payout]
```

---

## 📂 Categorias de módulos e responsabilidades

| Categoria | Namespace | Responsabilidade |
| :--- | :--- | :--- |
| **Core** | `MHMRentiva\Core` | Banco de dados (Migrations), Segurança (Governance), Verificações de licença (Licensing). |
| **Admin** | `MHMRentiva\Admin` | Interfaces administrativas, Tabelas de listagem (ListTables), Páginas de configurações. |
| **Financeiro** | `MHMRentiva\Core\Financial` | Lançamentos no livro-razão (Ledger), Políticas de comissão, Gerenciamento de repasses. |
| **Apresentação** | `MHMRentiva\Layout` | Validação de manifesto, Importação atômica, Gerenciamento de design tokens. |
| **API** | `MHMRentiva\Api` | Endpoints da API REST, Manipuladores de webhook e saídas JSON. |

---

## 🛠️ Princípios arquiteturais fundamentais

### 1. Singleton e acesso estático
As classes principais (por exemplo, `Plugin.php`) usam o padrão Singleton. Isso impede que os serviços sejam inicializados mais de uma vez por requisição, otimizando o uso de memória.

### 2. Injeção de dependências (baixo acoplamento)
Os módulos não são fortemente acoplados entre si. Se um módulo é executado ou não é determinado dinamicamente por meio de verificações de `is_class_available()` e da verificação de licença.

### 3. Arquitetura orientada a eventos (hooks)
O sistema é extensível por meio do ecossistema de `add_action` e `add_filter` do WordPress. Por exemplo, quando uma reserva é concluída (`mhmrentiva_booking_completed`), os registros financeiros (Ledger) são acionados automaticamente.

---

## 🛡️ Segurança e conformidade

Todo módulo deve seguir estes protocolos de segurança:
- **Sanitização:** Toda entrada é limpa por meio de classes auxiliares como `Sanitizer::text_field_safe()`.
- **Nonce e capacidade:** As verificações de `current_user_can()` e `check_admin_referer()` são padrão em toda requisição do lado administrativo.
- **Logs de auditoria:** Toda operação financeira ou arquitetural crítica é registrada via `AdvancedLogger`.

## Resumo da seção
- O sistema é construído sobre um grafo baseado em serviços (Service Graph).
- O módulo **Core** é a base, na camada inferior, que sustenta todo o sistema.
- A comunicação entre módulos ocorre por meio de hooks (orientada a eventos) ou de chamadas a serviços centrais.

## Registro de alterações
| Data | Versão | Observação |
|---|---|---|
| 23.04.2026 | 4.27.2 | Documentação traduzida para o inglês. |
| 19.03.2026 | 4.21.2 | Página atualizada com detalhes sobre Service Graph e Monólito Modular. |
