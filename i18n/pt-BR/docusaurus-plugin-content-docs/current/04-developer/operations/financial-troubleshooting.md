---
id: financial-troubleshooting
title: "Solução de problemas financeiros e matriz de erros"
sidebar_label: "Problemas financeiros"
sidebar_position: 2
---

![Versão](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Atualizado](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Objetivo
Esta página é um guia para diagnosticar erros técnicos nos módulos financeiros e resolvê-los rapidamente.
:::

# 🔍 Solução de problemas financeiros

Erros financeiros normalmente têm origem em interrupções de rede, permissões ausentes ou inconsistências de dados.

---

## 🛠️ Matriz de códigos de erro e soluções

| Código de erro | Significado | Primeira ação |
|---|---|---|
| `401 Unauthorized` | Erro de HMAC / assinatura | Verifique se a chave API Secret corresponde e confira o horário do servidor (NTP). |
| `403 Forbidden` | Bloqueio de governança | Verifique via `GovernanceService` se o fornecedor está em estado `Freeze`. |
| `409 Invalid State` | Conflito de status | Verifique se o callback do webhook está chegando apenas para repasses com status `Processing` ou `Approved`. |
| `429 Too Many Requests` | Limite de requisições excedido | Limpe os registros de `WebhookRateLimiter` ou flexibilize os limites. |
| `Atomic Failure` | Rollback do banco de dados | A conexão pode ter caído durante a transação. Confirme que não há entradas duplicadas em `Ledger`. |

---

## 🚩 Cenários comuns e diagnóstico

### 1. O saldo esperado está incorreto (divergência de saldo)
Se o painel do fornecedor não corresponder às tabelas do Ledger:
- **Diagnóstico:** Pesquise na tabela `mhmrentiva_ledger` com um filtro `source_type`.
- **Solução:** Acione `Ledger::calculate_net_balance()` de forma assíncrona para forçar uma recontagem no banco de dados.

### 2. O repasse permanece "Aprovado" (sem callback)
Se um pagamento aprovado não passar para o status "Confirmado":
- **Diagnóstico:** Analise os registros de `WebhookLog` para encontrar o erro de notificação do banco.
- **Solução:** Acione novamente o webhook manualmente (via cURL com simulação de assinatura).

### 3. Lançamento duplicado
Se dois registros do Ledger foram criados com o mesmo ID de transação:
- **Diagnóstico:** Execute o script `ForensicHardeningTest` para esse usuário.
- **Solução:** Neutralize o segundo registro com `record_reversal()`. **Nunca exclua manualmente.**

---

## 📄 Procedimento de análise de logs

Monitore os seguintes canais de log para localizar a origem de um problema:
- **WP Debug Log:** Para erros de PHP e avisos de `Util`.
- **Logs do Stitch / API:** Para validar o conteúdo do payload do webhook.
- **Logs de auditoria:** Para negações de permissão registradas por `GovernanceService`.

## Resumo da seção
- A maioria dos erros tem origem em problemas de **HMAC** ou **NTP** (sincronização de horário).
- Para inconsistências no Ledger, a referência são sempre as linhas do banco de dados (WPDB).
- Os logs são evidências forenses do problema e não devem ser excluídos.

## Registro de alterações
| Data | Versão | Nota |
|---|---|---|
| 23.04.2026 | 4.27.2 | Tradução para o inglês adicionada. |
| 19.03.2026 | 4.21.2 | Matriz de erros e problemas de saldo assíncrono adicionados. |
