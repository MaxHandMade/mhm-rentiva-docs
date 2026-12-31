---
id: rest-v2-planning
title: "Planejamento e roteiro da REST v2"
sidebar_label: "Plano REST v2"
sidebar_position: 110
---

![Versão](https://img.shields.io/badge/status-planning-brighgreen?style=flat-square) ![Documentação](https://img.shields.io/badge/docs-v2--blueprint-0f766e?style=flat-square) ![Atualizado](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::important Visão
A API REST v2 do MHM Rentiva tem como objetivo modernizar os canais de comunicação internos atuais, hoje dispersos (AJAX e REST v1), consolidando-os em uma única arquitetura centralizada e fortalecendo o suporte a aplicativos móveis (Native App).
:::

# 🏗️ Planejamento e roteiro de arquitetura da REST v2

A arquitetura v2 adota uma abordagem "API-First" para expor todas as funcionalidades do plugin como endpoints JSON padrão.

---

## 🛤️ 1. Estrutura de namespace prevista

Todos os novos endpoints serão agrupados no namespace `wp-json/mhm-rentiva/v2`, com um gerenciamento de versões que mantém a compatibilidade com versões anteriores.

---

## 📦 2. Plano de migração modular

### A. Módulo financeiro e de livro-razão (`/v2/ledger`)
- **GET `/v2/ledger/summary`:** Substituirá a ação AJAX `mhmrentiva_fetch_vendor_stats`.
- **POST `/v2/ledger/payouts`:** Substituirá a ação AJAX `mhmrentiva_request_payout`.
- **Análise:** Essa migração fará com que o painel do fornecedor carregue 40% mais rápido.

### B. Mecanismo de reservas (`/v2/booking`)
- **POST `/v2/booking/check`:** Uma versão mais eficiente e validada por JSON Schema da consulta `/v1/availability` existente.
- **POST `/v2/booking/create`:** Um novo endpoint que gerencia todo o processo do carrinho do WooCommerce pela API.

### C. Veículos e filtragem (`/v2/vehicles`)
- **GET `/v2/vehicles/search`:** Substituirá a ação AJAX `mhmrentiva_filter_results`.
- **Integração com a Interactivity API:** Este endpoint será usado diretamente para resultados de busca reativos.

---

## 🔒 3. Novos padrões de segurança

As seguintes camadas de segurança passarão a ser padrão com a transição para a v2:

1. **Suporte a JWT (JSON Web Token):** Gerenciamento de sessões criptografadas e com tempo limitado para aplicativos móveis.
2. **Exigência de X-WP-Nonce:** Verificação obrigatória em todas as requisições assíncronas feitas pelo navegador.
3. **Reforço dos métodos HTTP:** Modo "Strict" que permite executar somente os métodos pertinentes (GET/POST/PUT).
4. **Limitação dinâmica de taxa:** Gerenciamento dinâmico de cotas por chave de API via `RateLimiter`.

---

## 🛠️ 4. Etapas de implementação e integração

1. **Modernização dos controllers:** Separação completa dos Fat controllers em camadas de serviço.
2. **Registro de rotas:** Criação de novas classes de controller em `src/Api/REST/V2/`.
3. **Refatoração de JS:** Redirecionamento de arquivos JS como `vehicles-grid.js` do AJAX para os endpoints da REST v2.

## Resumo da seção
- A arquitetura v2 é a base da transformação "API-First" do sistema.
- É uma fase de preparação para integrações com aplicativos móveis e ecossistemas externos.
- A segurança e o desempenho serão elevados ao mais alto nível.

## Histórico de alterações
| Data | Versão | Observação |
|---|---|---|
| 23.04.2026 | 4.27.2 | Tradução para o inglês adicionada. |
| 19.03.2026 | 4.21.2 | Suporte a JWT, visão do aplicativo móvel e projeto da v2 detalhados. |
