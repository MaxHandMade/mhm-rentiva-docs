---
id: security-and-privacy-operations
title: "Operações de segurança e privacidade"
sidebar_label: "Segurança e privacidade"
sidebar_position: 4
---

![Versão](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Atualizado](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Recurso Pro
Esta página documenta um recurso do complemento **MHM Rentiva Pro**. Ele não faz parte da edição
Lite gratuita do WordPress.org e exige o Pro instalado junto com o Lite, além de uma licença válida.
Consulte [Edições — Lite vs Pro](/docs/) para ver a divisão completa ou adquira o Pro em [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Objetivo
Este guia aborda a proteção de dados na infraestrutura do MHM Rentiva, a conformidade com a GDPR/KVKK e os processos de resposta a incidentes.
:::

# 🔒 Operações de segurança e privacidade

O MHM Rentiva opera sob o princípio de "Segurança desde a concepção" (Security by Design), mantendo controle rigoroso sobre os dados desde o momento em que são coletados até o momento em que são destruídos.

---

## 🛡️ Camadas e ferramentas de segurança

### 🔑 Controle de acesso (`AuthHelper`)
Todo acesso administrativo e à API passa por `AuthHelper::verify_request()`.
- **Verificações de capacidade:** as ações operacionais podem ser restritas com a capacidade personalizada `rentiva_financial_manager` em vez de `manage_options`.
- **Rotação de chaves de API:** as chaves de API devem ser trocadas a cada 90 dias como precaução contra um possível comprometimento.

### 🛡️ Segurança de entrada (`SecurityHelper`)
Cada valor que entra no banco de dados passa pelos métodos `SecurityHelper::validate_*`:
- **Proteção contra XSS:** o conteúdo HTML é filtrado por meio de uma lista de permissões via `wp_kses`.
- **Proteção contra SQLi:** SQL bruto é proibido; todas as consultas são parametrizadas usando `$wpdb->prepare()`.

---

## ⚖️ Privacidade de dados (Privacidade e GDPR)

### 🧹 Anonimização de dados
Quando uma conta de usuário é excluída ou o prazo legal de retenção expira:
- `PrivacyManager::anonymize_user_data()` é acionado, mascarando nomes, endereços de e-mail e endereços IP como `deleted_u_{id}`.
- **Regra:** os registros financeiros de `Ledger` são anonimizados, mas não excluídos, para preservar a integridade contábil.

- **Prazo de retenção definido por você (Pro 6.8.0):** a limpeza automática de contas de clientes inativas não exclui nem anonimiza um cliente cuja reserva seja mantida pelo prazo de retenção que você definiu (incluindo reservas na lixeira) ou cujas reservas não possam ser lidas. Isso vale tanto para a exclusão quanto para a anonimização. A limpeza grava uma entrada de log por dia para cada cliente, no nível "info", portanto ela não aparece no nível de log padrão "error".

### 📅 Política de retenção de dados
- **Logs da web:** removidos automaticamente após 30 dias.
- **Logs de auditoria:** mantidos como somente leitura por 2 anos, conforme exigido por lei.

---

## 🚨 Protocolo de resposta a incidentes

Quando uma violação de dados ou anomalia é detectada:
1. **Isolamento:** os endereços IP afetados são bloqueados globalmente via `RateLimiter`.
2. **Snapshot:** o estado atual do banco de dados é copiado em backup para análise forense.
3. **Análise:** os registros de `AdvancedLogger` são verificados para determinar o escopo da violação.
4. **Notificação:** os usuários afetados e as autoridades são notificados dentro do prazo legal (72 horas para a GDPR).

---

## 🔄 Diagrama do fluxo de segurança

```mermaid
graph TD
    A[Request] --> B{AuthHelper?}
    B -- Denied --> C[403 Forbidden]
    B -- Approved --> D{SecurityHelper?}
    D -- Clean --> E[Process]
    D -- Malicious --> F[WAF Block & Log]
```

## Resumo da seção
- As operações de segurança seguem o princípio do "Menor privilégio".
- Os dados de `Ledger` são a parte mais sensível do sistema; a intervenção direta é proibida.
- A privacidade e a segurança são garantidas por meio de monitoramento contínuo.

## Histórico de alterações
| Data | Versão | Observação |
|---|---|---|
| 23.04.2026 | 4.27.2 | Tradução para o inglês adicionada. |
| 19.03.2026 | 4.21.2 | Página atualizada com o SecurityHelper e os protocolos de anonimização. |
