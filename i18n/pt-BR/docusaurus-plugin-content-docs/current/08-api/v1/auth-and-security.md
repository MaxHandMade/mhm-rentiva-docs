---
id: auth-and-security
title: "Autenticação e segurança da API"
sidebar_label: "Autenticação e segurança"
sidebar_position: 20
---

![Versão](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Atualizado](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Objetivo
Explica os protocolos de segurança usados para garantir a integridade e a confidencialidade da troca de dados na camada de API do MHM Rentiva.
:::

# 🔐 Arquitetura de segurança da API

O sistema segue uma estratégia de verificação em várias camadas, tanto para requisições internas quanto externas.

---

## 🛡️ 1. Métodos de autenticação

### A. Proteção por Nonce (CSRF) (interna)
Usada para requisições AJAX internas e da Interactivity API.
- **Cabeçalho:** `X-WP-Nonce`
- **Verificação:** `check_ajax_referer()` ou `rest_cookie_check_errors()`.

### B. Chave de API (externa)
Gerenciada via `AuthHelper` para integrações externas.
- **Cabeçalho:** `X-Rentiva-API-Key`
- **Função:** a chave de API determina o nível de permissão (Leitura/Escrita) atribuído a essa chave.

### C. Verificação de assinatura HMAC (Webhook)
Uma etapa de segurança crítica para os retornos de chamada (callbacks) de pagamento.
- **Cabeçalho:** `X-Rentiva-Signature`
- **Lógica:** o hash gerado a partir do corpo JSON recebido e da chave secreta é comparado com o valor presente no cabeçalho.

---

## 🚦 2. Autorização

Após a autenticação, verifica-se se o usuário tem permissão para executar a operação:
- **`current_user_can('manage_options')`:** operações de nível de administrador.
- **`current_user_can('rentiva_vendor')`:** operações de nível de fornecedor.
- **`Mode::featureEnabled()`:** restrição de recursos com base no nível da licença.

---

## 🚀 3. Segurança e sanitização das requisições

### Validação de parâmetros
Todos os endpoints validam os dados por meio de um array `args`:
```php
'id' => [
    'validate_callback' => function($param) {
        return is_numeric($param);
    },
    'sanitize_callback' => 'absint',
]
```

### Limitação de taxa
Requisições excessivas do mesmo IP ou da mesma chave de API são bloqueadas pelo método `RateLimiter::check()`. Limite padrão: 60 requisições por minuto.

---

## 📦 4. Segurança no transporte de dados
- **HTTPS:** o HTTPS é obrigatório para todos os endpoints da API.
- **Segredos:** as chaves de API são armazenadas criptografadas no banco de dados.
- **Preflight (CORS):** somente requisições de origens permitidas são aceitas.

## Lista de verificação
1. Há verificação de Nonce em todas as requisições POST?
2. A verificação da chave de API é feita via `AuthHelper`?
3. Os valores sensíveis são mascarados nas respostas JSON?
4. O `RateLimiter` está ativo?

## Histórico de alterações
| Data | Versão | Observação |
|---|---|---|
| 23.04.2026 | 4.27.2 | Tradução para o inglês adicionada. |
| 19.03.2026 | 4.21.2 | Adicionados detalhes sobre Nonce, chave de API, HMAC e limitação de taxa. |
