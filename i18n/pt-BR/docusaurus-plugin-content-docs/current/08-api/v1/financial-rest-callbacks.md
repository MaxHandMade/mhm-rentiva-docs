---
id: financial-rest-callbacks
title: "API de callback de pagamento (callback de repasse)"
sidebar_label: "API de callback de repasse"
sidebar_position: 50
---

![Versão](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Documentação](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Atualizado](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Finalidade
Este endpoint é usado para receber com segurança os resultados de repasses de processadores de pagamento externos (bancos, instituições de pagamento) e atualizar os registros do Ledger de acordo.
:::

# 🧾 API de callback de pagamento

A API de callback de repasse é a etapa final do ciclo financeiro. Ela atualiza o estado financeiro do sistema com base nos sinais de "Sucesso" ou "Falha" recebidos do mundo externo.

---

## 📍 Detalhes do endpoint
- **URL:** `/wp-json/mhm-rentiva/v1/payouts/{id}/callback`
- **Método:** `POST`
- **Verificação:** HMAC SHA-256 (obrigatória)

---

## 🛡️ 1. Segurança e verificação (HMAC)

Para evitar notificações forjadas, toda requisição deve incluir os seguintes cabeçalhos:
- **`X-MHM-Timestamp`:** carimbo de data/hora UTC do momento em que a requisição foi feita. Se a diferença em relação ao horário do servidor ultrapassar 300 segundos, a requisição é rejeitada.
- **`X-MHM-Signature`:** o valor de hash `HMAC SHA-256` gerado usando o payload da requisição e a chave secreta.

---

## 📥 Corpo da requisição (payload)

```json
{
  "status": "confirmed",
  "external_reference": "TRX_998877",
  "reason": "" 
}
```

- **`status`:** `confirmed` (sucesso) ou `failed` (falha).
- **`external_reference`:** o número de referência da transação da instituição de pagamento.
- **`reason`:** o motivo da rejeição em caso de falha.

---

## ⚙️ 2. Regras de negócio e atualização do Ledger

O sistema executa operações atômicas no Ledger com base no status recebido:

| Status | Operação | Descrição |
|---|---|---|
| **confirmed** | Atualização de status | O registro de repasse é marcado como `completed`. Nenhuma nova linha é adicionada ao Ledger (o saldo já havia sido deduzido). |
| **failed** | `payout_reversal` | Como o pagamento falhou, o saldo deduzido anteriormente é devolvido ao fornecedor. Um lançamento de estorno é adicionado ao Ledger. |
| **Requisição duplicada** | Idempotência | Se o `payout_id` em questão já estiver em um status final, nenhuma ação é realizada e `200 OK` é retornado. |

---

## 🚦 3. Tratamento de erros
- **401 Unauthorized:** a verificação da assinatura falhou.
- **404 Not Found:** ID de repasse inválido.
- **429 Too Many Requests:** limite de taxa (20 requisições/minuto) excedido.

## Resumo da seção
- A API de callback usa verificação HMAC para garantir a integridade dos dados financeiros.
- Um mecanismo automático de devolução de saldo (`reversal`) é executado no status `failed`.
- Todas as operações são registradas como trilha de auditoria via `AdvancedLogger`.

## Histórico de alterações
| Data | Versão | Nota |
|---|---|---|
| 23.04.2026 | 4.27.2 | Tradução para o inglês adicionada. |
| 19.03.2026 | 4.21.2 | Detalhes da verificação HMAC e lógica de estorno adicionados. |
