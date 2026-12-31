---
id: availability-rest
title: "Verificação de disponibilidade (REST de disponibilidade)"
sidebar_label: "REST de disponibilidade"
sidebar_position: 40
---

![Versão](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Atualizado](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Finalidade
Este endpoint verifica se um veículo específico está disponível para aluguel dentro de um intervalo de datas e horários selecionado e calcula o preço atual.
:::

# 🚗 Endpoint de verificação de disponibilidade

A verificação de disponibilidade é a primeira e mais crítica etapa do processo de reserva. Ela retorna resultados em tempo real usando as classes `Util::has_overlap()` e `PricingEngine`.

---

## 📍 Detalhes do endpoint
- **URL:** `/wp-json/mhm-rentiva/v1/availability`
- **Método:** `POST`
- **Permissão:** Pública (se não for uma interface de administrador/fornecedor)

---

## 📥 Parâmetros da requisição (corpo JSON)

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `vehicle_id` | `int` | Sim | O ID do veículo a ser verificado. |
| `pickup_date` | `string` | Sim | Data de retirada (`YYYY-MM-DD`). |
| `pickup_time` | `string` | Sim | Horário de retirada (`HH:MM`). |
| `return_date` | `string` | Sim | Data de devolução (`YYYY-MM-DD`). |
| `return_time` | `string` | Sim | Horário de devolução (`HH:MM`). |
| `location_id` | `int` | Não | Local de entrega (pode afetar o preço). |

---

## 📤 Exemplo de resposta bem-sucedida

```json
{
  "success": true,
  "data": {
    "available": true,
    "pricing": {
      "base_price": 1200.00,
      "service_fee": 150.00,
      "total_price": 1350.00,
      "currency": "TRY"
    },
    "duration": {
      "days": 3,
      "hours": 0
    }
  }
}
```

---

## 🛡️ Segurança e validação
1. **Ordem das datas:** A data de devolução não pode ser anterior à data de retirada.
2. **Verificação de horário:** O horário de retirada deve respeitar as regras de duração mínima da reserva.
3. **`RateLimiter`:** Várias consultas do mesmo IP em menos de um segundo são limitadas automaticamente.
4. **Sanitização:** Todos os dados de entrada são sanitizados por meio de `Sanitizer::absint()` e `sanitize_text_field()`.

---

## ❌ Estados de erro

| Código | Mensagem | Motivo |
|---|---|---|
| **400** | `INVALID_DATE_RANGE` | As datas de retirada/devolução são ilógicas. |
| **404** | `VEHICLE_NOT_FOUND` | Nenhum veículo encontrado com o ID especificado. |
| **409** | `VEHICLE_NOT_AVAILABLE` | O veículo já está reservado para as datas especificadas. |
| **429** | `TOO_MANY_REQUESTS` | Limite de requisições excedido. |

## 📅 Regras de datas (desde a 6.8.0)

`/availability` e `/availability/with-alternatives` aplicam as configurações de reserva no mesmo dia e de reserva antecipada. Uma requisição recusada responde com HTTP **400**, `"ok": false`, uma `message` para o cliente e um destes valores em `code`:

| `code` | Motivo |
|---|---|
| `past_pickup` | O horário de retirada já passou. `/availability` também recusa isso desde a 6.8.0. |
| `pickup_date_refused` | A data de retirada não é oferecida: mesmo dia enquanto essa opção está desativada, ou além dos dias de reserva antecipada. |

## Resumo da seção
- O endpoint `availability` fornece informações tanto de disponibilidade quanto de preço.
- `Util::has_overlap()` detecta conflitos em segundos.
- Usado para atualizações reativas em calendários e formulários de reserva no front-end.

## Registro de alterações
| Data | Versão | Observação |
|---|---|---|
| 27.12.2026 | 6.8.0 | Nova recusa `pickup_date_refused`; `/availability` também recusa uma retirada no passado (`past_pickup`). |
| 23.04.2026 | 4.27.2 | Tradução para o inglês adicionada. |
| 19.03.2026 | 4.21.2 | Esquema JSON de requisição/resposta e códigos de erro detalhados. |
