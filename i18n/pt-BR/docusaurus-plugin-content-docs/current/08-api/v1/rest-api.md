---
id: rest-api-v1
title: "Visão geral da REST API v1"
sidebar_label: "REST API"
sidebar_position: 10
---

![Versão](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Documentação](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Atualizado](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Objetivo
A REST API v1 do MHM Rentiva fornece endpoints essenciais para integração com sistemas externos, suporte a aplicativos móveis e operações assíncronas. Todos os endpoints são servidos sob o namespace `wp-json/mhm-rentiva/v1`.
:::

# 🌐 Estrutura da REST API v1

A camada de API v1 oferece acesso a dados seguro e rápido, mantendo a compatibilidade com versões anteriores.

---

## 🔑 1. Autenticação e segurança

O acesso aos endpoints da API é feito por três métodos diferentes, dependendo do tipo de operação:

| Método | Caso de uso | Detalhes |
|---|---|---|
| **Público** | Locais, disponibilidade | Nenhuma autenticação é necessária para dados de acesso público. |
| **Nonce** | Interações AJAX/web | É necessária a verificação do cabeçalho/parâmetro `_wpnonce`. |
| **Chave de API** | Integrações com serviços externos | Autenticação via `X-Rentiva-API-Key` ou Bearer Token. |

---

## 🚀 2. Endpoints principais

### A. Saúde do sistema (`/health`)
- **Método:** `GET`
- **Função:** Verifica a existência das tabelas do banco de dados, a versão do plugin e o status da licença.
- **Resposta:** `{"status": "ok", "version": "4.21.2"}`

### B. Serviços de localização (`/locations`)
- **Método:** `GET`
- **Função:** Retorna os locais ativos definidos para os módulos de reserva e traslado.
- **Parâmetros:** `?type=airport`, `?city=istanbul`

### C. Disponibilidade e preços (`/availability`)
- **Método:** `POST`
- **Função:** Verifica a disponibilidade para datas específicas e um ID de veículo, e calcula o preço líquido por meio do Pricing Engine.
- **Entrada:** `vehicle_id`, `pickup_date`, `return_date`

---

## 🛡️ 3. Camada de segurança (AuthHelper)

`AuthHelper` é acionado em todas as operações de "escrita" (POST/PUT/DELETE):
- **Limitação de taxa:** Limite de requisições por minuto para cada chave de API.
- **Verificação HMAC:** Garante a integridade dos dados nos callbacks de webhook.

---

## 📊 4. Formato de resposta e de erro

O sistema retorna respostas JSON padrão:

```json
{
  "success": true,
  "data": { ... },
  "message": "İşlem başarılı."
}
```

Em caso de erro:
```json
{
  "success": false,
  "error_code": "INVALID_PARAMS",
  "message": "Eksik parametre gönderildi."
}
```

---

## ⚛️ 5. Endpoints do React SPA do admin (v4.36.0+)

A partir da v4.36.0, todas as principais páginas do admin foram migradas para React SPAs. Cada página é sustentada por um controlador REST dedicado. Todos os endpoints exigem a capacidade `manage_options`.

### Painel (v4.36.0)

| Método | Endpoint | Descrição |
| :--- | :--- | :--- |
| `GET` | `/dashboard/stats` | Cards de KPI: total de reservas, receita, veículos ativos, clientes |
| `GET` | `/dashboard/recent-bookings` | Widget paginado de reservas recentes |
| `GET` | `/dashboard/recent-transfers` | Visão geral dos próximos traslados |

### Relatórios (v4.37.x)

| Método | Endpoint | Descrição |
| :--- | :--- | :--- |
| `GET` | `/reports/overview` | Estatísticas resumidas entre abas |
| `GET` | `/reports/revenue` | Dados do gráfico de barras de receita + lista detalhada diária |
| `GET` | `/reports/bookings` | Distribuição de status das reservas |
| `GET` | `/reports/vehicles` | KPIs de desempenho dos veículos + principais veículos |
| `GET` | `/reports/customers` | Gráfico do ciclo de vida do cliente + métricas resumidas |

Todos os endpoints de relatório aceitam `?start_date=YYYY-MM-DD&end_date=YYYY-MM-DD` para filtragem por intervalo de datas.

### Clientes (v4.39.0)

| Método | Endpoint | Descrição |
| :--- | :--- | :--- |
| `GET` | `/customers` | Lista paginada — suporta `?search=`, `?sort_by=`, `?sort_order=`, `?page=` |
| `GET` | `/customers/{id}` | Detalhes de um único cliente (número de reservas, total gasto, primeira/última reserva) |
| `DELETE` | `/customers/bulk` | Exclusão em massa — aceita um array `ids[]` no corpo da requisição |

### Mensagens (v4.40.0)

| Método | Endpoint | Descrição |
| :--- | :--- | :--- |
| `GET` | `/messages` | Caixa de entrada paginada — filtrável por status, prioridade e categoria |
| `GET` | `/messages/{id}` | Visualização da conversa de uma única mensagem |
| `POST` | `/messages/{id}/reply` | Enviar uma resposta em uma conversa |
| `POST` | `/messages/{id}/status` | Atualizar o status da mensagem (pending/replied/closed) |

### Relatórios de fornecedores (v4.40.0)

| Método | Endpoint | Descrição |
| :--- | :--- | :--- |
| `GET` | `/vendor-reports` | Lista paginada — filtrável por status e tipo de contexto |
| `GET` | `/vendor-reports/{id}` | Detalhes de um único relatório com descrição completa e trilha de auditoria |
| `POST` | `/vendor-reports/{id}/resolve` | Marcar como resolvido (aciona a liberação ou a aplicação da penalidade, dependendo do contexto) |
| `POST` | `/vendor-reports/{id}/reject` | Rejeitar relatório (aciona a penalidade adiada para o contexto vehicle_action) |

### Gerenciamento de fornecedores (v4.40.0)

| Método | Endpoint | Descrição |
| :--- | :--- | :--- |
| `GET` | `/vendor-management/applications` | Solicitações de fornecedores pendentes |
| `GET` | `/vendor-management/vendors` | Lista de fornecedores ativos com busca/filtro |
| `GET` | `/vendor-management/{id}` | Detalhes do fornecedor (IBAN mascarado, documentos, estatísticas) |
| `POST` | `/vendor-management/{id}/approve` | Aprovar uma solicitação pendente |
| `POST` | `/vendor-management/{id}/reject` | Rejeitar uma solicitação pendente |
| `POST` | `/vendor-management/{id}/suspend` | Suspender um fornecedor ativo |
| `POST` | `/vendor-management/{id}/unsuspend` | Remover a suspensão de um fornecedor (v4.43.0) |
| `GET` | `/vendor-management/{id}/audit-log` | Log de auditoria de comissões + penalidades (v4.43.0) |

### Exportação (v4.52.0)

| Método | Endpoint | Descrição |
| :--- | :--- | :--- |
| `GET` | `/admin/export/history` | Log de exportação paginado — baseado em transients, máximo de 50 entradas, TTL de 1 semana |
| `DELETE` | `/admin/export/{id}` | Remover uma entrada específica do histórico de exportação |
| `POST` | `/admin/export/preview` | Contagem total de registros + amostra de 5 linhas para o tipo de post e os filtros de data selecionados |

---

## Resumo da seção
- A API v1 é servida sob `mhm-rentiva/v1`.
- O método de autenticação varia de acordo com a criticidade da operação.
- Todas as operações são auditadas por meio dos componentes centrais `AuthHelper` e `ErrorHandler`.
- Todos os endpoints do React SPA do admin (v4.36.0+) exigem a capacidade `manage_options`.

## Changelog
| Data | Versão | Observação |
| :--- | :--- | :--- |
| 12.05.2026 | 4.52.0 | Controlador REST de exportação: `/admin/export/history`, `/admin/export/{id}`, `/admin/export/preview`. |
| 07.05.2026 | 4.43.0 | Endpoints `/vendor-management/{id}/unsuspend` + `/vendor-management/{id}/audit-log` adicionados. |
| 06.05.2026 | 4.40.0 | Controladores REST de mensagens, relatórios de fornecedores e gerenciamento de fornecedores adicionados (12 novos endpoints). |
| 10.04.2026 | 4.39.0 | Controlador REST de clientes: `GET /customers`, `/customers/{id}`, `DELETE /customers/bulk`. |
| 05.04.2026 | 4.37.x | Controlador REST de relatórios: 5 endpoints de abas com filtro de intervalo de datas. |
| 10.05.2026 | 4.36.0 | Controlador REST do painel: /dashboard/stats, /dashboard/recent-bookings, /dashboard/recent-transfers. |
| 23.04.2026 | 4.27.2 | Tradução para o inglês adicionada. |
| 19.03.2026 | 4.21.2 | Arquitetura da API v1 e camadas de segurança atualizadas. |
