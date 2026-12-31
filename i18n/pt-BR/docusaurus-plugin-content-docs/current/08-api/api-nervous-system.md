---
id: api-nervous-system
title: "Sistema Nervoso (Comunicação Interna)"
sidebar_label: "Sistema Nervoso"
sidebar_position: 10
---

![Versão](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Documentação](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Atualizado](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Finalidade
O MHM Rentiva usa uma arquitetura de comunicação em três camadas ("Sistema Nervoso") para gerenciar as interações dos usuários e sincronizar dados entre os módulos: **AJAX**, **REST API (v1)** e **Interactivity API**.
:::

# 🧠 Sistema Nervoso: canais de comunicação

A arquitetura de comunicação interna do plugin é otimizada para alto desempenho e baixa latência.

---

## ⚡ 1. Camada AJAX (admin-ajax.php)

O canal principal usado no painel do fornecedor e nas interações com formulários no front-end.

| Hook (Action) | Controller responsável | Função |
| :--- | :--- | :--- |
| `mhmrentiva_fetch_vendor_stats` | `AnalyticsController` | Busca os dados de KPI e Sparkline do painel. |
| `mhmrentiva_request_payout` | `PayoutAjaxController` | Inicia solicitações de repasse de forma atômica. |
| `mhmrentiva_filter_results` | `SearchResults` | Filtra a lista de veículos sem recarregar a página. |
| `mhmrentiva_approve_iban` | `VendorOnboardingController` | Aprova alterações de IBAN pelo painel administrativo. |

---

## 🌐 2. REST API v1 (mhm-rentiva/v1)

A arquitetura que se comunica com serviços externos (provedores de pagamento, aplicativos móveis) e lida com configurações complexas.

### Endpoints principais:
- **`/locations`:** Fornece dados de localização geográfica para os módulos de Traslado e Reserva.
- **`/health`:** Audita as tabelas do banco de dados, o status da licença e o ambiente PHP.
- **`/payouts/{id}/callback`:** Usa verificação HMAC para rejeitar solicitações não assinadas vindas de sistemas de pagamento.
- **`/availability`:** Realiza verificações de disponibilidade no calendário em tempo real e o cálculo de preços por meio do Pricing Engine.

---

## 🧪 3. Interactivity API (WP 6.5+)

Usada em interfaces reativas e baseadas em blocos, de acordo com os novos padrões do WordPress.

- **`mhmLive.endpoint`:** Usado para refletir no front-end, em tempo real, uma mudança de estado no servidor (por exemplo, o contador de Favoritos).
- **Filtragem:** Fornece carregamento assíncrono de dados usando `data-wp-context`.
- **Microinterações:** As animações de botões e o feedback de validação de formulários usam esta camada.

---

## 🛡️ 4. Segurança e verificação

As seguintes camadas de segurança são obrigatórias em todos os canais de comunicação:
- **Nonce (CSRF):** Verificação do campo `_wpnonce` em cada solicitação AJAX.
- **Capability:** Controle de acesso baseado em funções por meio de `current_user_can`.
- **AuthHelper:** Verificação baseada em chave de API para acesso externo.

## Resumo da seção
- O AJAX é otimizado para as interações no painel do usuário.
- A REST API v1 é a porta de entrada para a integridade do sistema e para o mundo externo.
- A Interactivity API oferece métodos reativos para uma experiência de usuário moderna e fluida.

## Registro de alterações
| Data | Versão | Observação |
|---|---|---|
| 23.04.2026 | 4.27.2 | Tradução para o inglês adicionada. |
| 19.03.2026 | 4.21.2 | Adicionados detalhes da Interactivity API e da auditoria AJAX. |
