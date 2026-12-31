---
id: controller-audit
title: "Arquitetura de controladores e lógica de negócio"
sidebar_label: "Auditoria de controladores"
sidebar_position: 20
---

![Versão](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Atualizado](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Objetivo
O MHM Rentiva busca delegar a lógica de negócio a classes de serviço para evitar o antipadrão "Fat Controller". Esta página é um relatório de auditoria técnica dos controladores atuais.
:::

# 🧬 Arquitetura da camada de controladores e serviços

A arquitetura do plugin se baseia no princípio de que os controladores apenas recebem requisições, realizam verificações de autorização e delegam o trabalho às classes de serviço correspondentes.

---

## 🏗️ 1. Padrões de design de controladores

Todas as classes `*Controller.php` devem seguir estas regras:
- **Apenas apresentação:** não devem realizar cálculos de dados.
- **Validação:** devem validar os dados de entrada da requisição.
- **Autorização:** devem realizar verificações de capacidade por meio de `current_user_can` ou `SecurityHelper`.

---

## 📊 2. Relatório dos controladores AJAX

### A. AnalyticsController (Thin Controller)
- **Arquivo:** `src/Core/Dashboard/AnalyticsController.php`
- **Função:** trata as requisições de estatísticas.
- **Lógica de negócio:** os dados de receita, ocupação e gráficos ficam inteiramente em `AnalyticsService`.
- **Resultado:** ✅ **Em conformidade com os padrões.**

### B. PayoutAjaxController (Thin Controller)
- **Arquivo:** `src/Core/Financial/PayoutAjaxController.php`
- **Função:** inicia as solicitações de repasse.
- **Lógica de negócio:** as classes `PayoutService` e `AtomicPayoutService` (Transaction) executam a operação.
- **Resultado:** ✅ **Em conformidade com os padrões.**

---

## 🌐 3. Relatório dos controladores REST

### A. HealthController (status da auditoria)
- **Arquivo:** `src/Api/REST/HealthController.php`
- **Observação:** algumas consultas de integridade do banco de dados estão localizadas diretamente dentro do controlador.
- **Recomendação:** está prevista a migração dessa lógica para uma classe `SystemHealthService`.
- **Resultado:** ⚠️ **Melhoria pendente.**

### B. PayoutCallbackController (controlador de transações)
- **Arquivo:** `src/Api/REST/PayoutCallbackController.php`
- **Função:** processa os callbacks de pagamento com suas evidências.
- **Segurança:** a verificação de assinatura HMAC é tratada de forma centralizada por meio de `AuthHelper`.
- **Resultado:** ✅ **Em conformidade com os padrões.**

---

## 🛠️ 4. Padrões e recomendações de arquitetura

Os seguintes métodos são usados para padronizar o tratamento de erros:
1. **`ErrorHandler::format_error()`:** todas as respostas de erro são padronizadas por meio deste método.
2. **Classes DTO:** ao retornar payloads JSON grandes, são usadas classes DTO em vez de arrays para garantir um contrato de dados.
3. **`Sanitizer::*`:** todas as variáveis recebidas são processadas pela camada de sanitização, em vez de serem tratadas como dados brutos.

## Resumo da seção
- Os controladores são mantidos "enxutos" (Thin).
- A lógica de negócio é centralizada em classes de "Serviço".
- A segurança da API é fornecida por `AuthHelper` e `SecurityHelper`.

## Registro de alterações
| Data | Versão | Observação |
|---|---|---|
| 23.04.2026 | 4.27.2 | Tradução para o inglês adicionada. |
| 19.03.2026 | 4.21.2 | Relatório de auditoria de controladores e padrões de design adicionados. |
