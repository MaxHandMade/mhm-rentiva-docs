---
id: rate-limits-and-errors
title: "Tratamento de erros e limitação de taxa da API"
sidebar_label: "Limite de taxa e códigos de erro"
sidebar_position: 90
---

![Versão](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Atualizado](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Finalidade
Um conjunto de regras usado para garantir a continuidade dos serviços da API do MHM Rentiva e para reportar estados de erro em uma linguagem padronizada.
:::

# 🚦 Tratamento de erros e limitação de taxa da API

O sistema usa as classes `RateLimiter` e `ErrorHandler` tanto para bloquear ataques maliciosos (força bruta, DoS) quanto para retornar mensagens de erro consistentes aos clientes.

---

## 🛑 1. Limitação de taxa

Os limites de taxa são aplicados por chave de API (v1) ou por endereço IP (pública).

| Camada | Limite (requisições/minuto) | Resultado ao exceder |
|---|---|---|
| **API pública** | 30 | HTTP 429 |
| **Autenticada (chave de API)** | 60 | HTTP 429 |
| **Admin/interna** | 120 | HTTP 429 |

**Proteções:**
- **`RateLimiter::check()`:** Aplica o limite de requisições dentro de janelas de tempo definidas (janela deslizante).
- **Registro de logs:** As violações de limite são registradas via `AdvancedLogger` no nível `SECURITY_WARNING`.

---

## ❌ 2. Códigos de erro padrão

Todas as respostas da API usam códigos de status HTTP padrão e códigos de erro personalizados da aplicação.

| Código HTTP | Código da aplicação | Descrição |
|---|---|---|
| **400** | `INVALID_PARAMS` | Parâmetro ausente ou com formato incorreto. |
| **401** | `AUTH_REQUIRED` | Cabeçalho de autenticação ausente ou inválido. |
| **403** | `PERMISSION_DENIED` | O usuário ou a chave não tem permissão para esta operação. |
| **404** | `RESOURCE_NOT_FOUND` | Nenhum registro encontrado com o ID especificado. |
| **409** | `STATE_CONFLICT` | A operação é incompatível com o estado atual do recurso (por exemplo, reservar um veículo indisponível). |
| **429** | `RATE_LIMIT_EXCEEDED` | Limite de requisições por minuto excedido. |
| **500** | `INTERNAL_ERROR` | Ocorreu um erro inesperado no servidor. |

---

## 🛠️ 3. Registro de logs e ID de correlação

O sistema gera um **ID de correlação** (por exemplo, `req_abc123`) junto com cada resposta de erro:
- **Dica para desenvolvedores:** Detalhes técnicos do erro (stack trace etc.) nunca são retornados no corpo do erro. Em vez disso, é retornado um ID que ajuda a localizar a entrada correspondente nos logs.
- **`ErrorHandler::format_error()`:** Captura, registra e entrega de forma centralizada todos os erros aos clientes em um formato JSON seguro.

---

## 📤 4. Exemplo de resposta de erro

```json
{
  "success": false,
  "error": {
    "code": "PERMISSION_DENIED",
    "message": "Bu işlem için 'rentiva_vendor' yetkisi gereklidir.",
    "correlation_id": "err_1773849524"
  }
}
```

## Resumo da seção
- `RateLimiter` protege o sistema; `ErrorHandler` padroniza a comunicação.
- Os erros nunca são retornados como erros PHP brutos, mas sim como JSON formatado.
- O ID de correlação facilita o rastreamento de erros em produção.

## Registro de alterações
| Data | Versão | Observação |
|---|---|---|
| 23.04.2026 | 4.27.2 | Tradução para o inglês adicionada. |
| 19.03.2026 | 4.21.2 | Adicionados detalhes sobre camadas de limite de taxa, códigos de erro da aplicação e ID de correlação. |
