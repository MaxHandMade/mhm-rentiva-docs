---
id: database
title: "Arquitetura do banco de dados"
sidebar_label: "Banco de dados"
sidebar_position: 1
---

![Versão](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Documentação](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Atualizado](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Objetivo
Esta página explica a arquitetura híbrida de banco de dados do MHM Rentiva (núcleo do WP + tabelas personalizadas nativas), os esquemas das tabelas e os padrões de integridade de dados.
:::

# 🗄️ Arquitetura do banco de dados

O MHM Rentiva usa uma arquitetura híbrida que combina o sistema de **metadados de posts/usuários do WordPress** com **tabelas personalizadas de alto desempenho** para atender aos seus requisitos de desempenho e integridade de dados.

## 📊 Tabelas personalizadas

Para registros financeiros e operações SaaS, o plugin ignora as tabelas padrão do WordPress e usa diretamente as seguintes tabelas otimizadas para SQL:

| Nome da tabela | Finalidade | Colunas críticas |
| :--- | :--- | :--- |
| `wp_mhmrentiva_ledger` | Livro-razão financeiro imutável. | `transaction_uuid`, `amount`, `tenant_id` |
| `wp_mhmrentiva_commission_policy` | Registros versionados das políticas de comissão. | `version_hash`, `global_rate`, `effective_from` |
| `wp_mhmrentiva_tenants` | Registros e cotas multilocatário. | `tenant_id`, `status`, `subscription_plan` |
| `wp_mhmrentiva_usage_metrics` | Limites de uso do SaaS e acompanhamento de métricas. | `metric_type`, `metric_value`, `cycle_start` |

### 🏗️ Princípios de integridade de dados
- **Imutabilidade:** os registros da tabela `ledger` nunca são atualizados nem excluídos. As correções são feitas criando um novo lançamento de compensação.
- **Isolamento de locatários:** a coluna `tenant_id` está presente em todas as tabelas personalizadas. Os dados são isolados logicamente no nível do banco de dados.
- **Trilha de auditoria:** as políticas de comissão são assinadas com um `version_hash` (SHA-256) para criar uma trilha de auditoria financeira.

---

## 🔑 Padrões de chaves meta

Os dados operacionais (atributos do veículo, preferências do cliente etc.) são armazenados nas tabelas meta do WordPress usando a seguinte convenção de prefixo:
`_mhmrentiva_[category]_[field_name]`

| Categoria | Exemplo de chave |
| :--- | :--- |
| **Veículo** | `_mhmrentiva_vehicle_license_plate` |
| **Reserva** | `_mhmrentiva_booking_payout_status` |
| **Cliente** | `_mhmrentiva_customer_banned` |

---

## 🧬 Relacionamentos entre tabelas (ER)

```mermaid
erDiagram
    TENANTS ||--o{ LEDGER : "financial records"
    TENANTS ||--o{ USAGE_METRICS : "limit tracking"
    LEDGER ||--o{ COMMISSION_POLICY : "policy reference"
    WP_POSTS ||--o{ LEDGER : "booking source"
    
    TENANTS {
        bigint tenant_id UK
        string status
        string subscription_plan
    }
    LEDGER {
        string transaction_uuid UK
        bigint tenant_id FK
        decimal amount
        string type
    }
    COMMISSION_POLICY {
        string version_hash UK
        decimal global_rate
        datetime effective_from
    }
```

---

## Tabelas de traslado

Duas tabelas personalizadas são usadas pelo módulo de traslado:

| Nome da tabela | Finalidade | Colunas críticas |
| :--- | :--- | :--- |
| `wp_rentiva_transfer_locations` | Pontos de traslado (aeroporto, hotel, porto etc.) | `name`, `type`, `city`, `lat`, `lng` |
| `wp_rentiva_transfer_routes` | Definições de rotas entre dois locais | `origin_id`, `destination_id`, `base_price`, `min_price`, `max_price`, `distance_km` |

### Alterações do DatabaseMigrator v3.4.0
- Coluna `city` VARCHAR(100) adicionada à tabela `rentiva_transfer_locations` (para filtragem por cidade no marketplace de fornecedores).
- Coluna `max_price` DECIMAL(10,2) adicionada à tabela `rentiva_transfer_routes` (limite superior da faixa de preço do fornecedor).

---

## Manutenção e desenvolvimento

- **Migrações:** o esquema do banco de dados é definido em `src/Core/Database/Migrations/`. As classes `MultiTenantMigration` e `LedgerMigration` realizam atualizações seguras usando `dbDelta`.
- **Ferramenta de auditoria:** a consistência do banco de dados pode ser verificada com os comandos de CLI `wp mhm-rentiva audit`.

---

## Lista de tabelas do desinstalador

As seguintes tabelas são removidas quando o plugin é desinstalado:

| Tabela | Categoria |
|---|---|
| `wp_mhmrentiva_ledger` | Financeiro |
| `wp_mhmrentiva_commission_policy` | Financeiro |
| `wp_mhmrentiva_tenants` | SaaS |
| `wp_mhmrentiva_usage_metrics` | SaaS |
| `wp_mhmrentiva_notification_queue` | Sistema |
| `wp_mhmrentiva_payment_log` | Sistema |
| `wp_mhmrentiva_sessions` | Sistema |
| `wp_rentiva_transfer_locations` | Traslado |
| `wp_rentiva_transfer_routes` | Traslado |

As tabelas legadas `mhm_rentiva_transfer_*` também são removidas, se existirem.

## Resumo da seção
- Os dados financeiros críticos são gerenciados via SQL nas **Tabelas personalizadas**.
- As tabelas de traslado dão suporte ao marketplace de fornecedores com as colunas `city` e `max_price`.
- Os dados flexíveis são armazenados no sistema de **metadados do WP**.
- A estrutura **multilocatário** propaga o parâmetro `tenant_id` por todas as camadas.
- O desinstalador remove 9 tabelas personalizadas, além de eventuais tabelas legadas.

## Registro de alterações
| Data | Versão | Observação |
|---|---|---|
| 23.04.2026 | 4.27.2 | Tradução para o inglês adicionada. |
| 27.03.2026 | 4.23.0 | Adicionadas as tabelas de traslado (locais + rotas), as alterações do DatabaseMigrator v3.4.0 (city, max_price) e a lista de tabelas do desinstalador (9 tabelas + legadas). |
| 19.03.2026 | 4.23.0 | Documentação do banco de dados reescrita para a arquitetura SaaS e financeira. |
