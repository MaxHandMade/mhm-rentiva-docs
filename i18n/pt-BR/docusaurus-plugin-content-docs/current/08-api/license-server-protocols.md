---
id: license-server-protocols
title: "Servidor de licenças e protocolos de segurança"
sidebar_label: "Protocolos de licença"
sidebar_position: 105
---

![Versão](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-security_hardened-0f766e?style=flat-square) ![Atualizado](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Objetivo
O MHM Rentiva gerencia os processos de validação e ativação de licença com o servidor de licenças externo (`https://api.maxhandmade.com/v1`) por meio de um protocolo assíncrono de alta segurança.
:::

# 🛡️ Servidor de licenças e protocolos de segurança

O sistema exige assinatura **HMAC-SHA256** e criptografia de dados para impedir a manipulação de chaves de licença e ataques Man-in-the-Middle.

---

## 🏗️ 1. Arquitetura de comunicação

O plugin gerencia todas as operações de licença por meio do serviço `LicenseManager`.

| Critério | Detalhe técnico |
| :--- | :--- |
| **Método de assinatura** | HMAC-SHA256 (Hash-based Message Authentication Code) |
| **Criptografia** | O fluxo de dados é criptografado via `TLS 1.2/1.3` (HTTPS). |
| **Verificação** | Verificação de assinatura bidirecional usando um segredo HMAC compartilhado. |
| **Chave de API** | `MHMRENTIVA_LICENSE_API_KEY` é usada para a identificação do servidor. |

---

## ✍️ 2. Geração de assinatura

Uma assinatura é gerada dinamicamente para cada requisição e enviada pelo cabeçalho `X-MHM-SIGNATURE`.

### A. Estrutura canônica da mensagem
Antes da assinatura, os seguintes dados são concatenados para formar a mensagem bruta:
1. **Método HTTP:** (ex.: `POST`)
2. **Caminho canônico:** (ex.: `/v1/licenses/validate`)
3. **Timestamp:** (ex.: `1709825400`)
4. **Corpo bruto:** O conjunto de dados enviado em formato JSON.

### B. Exemplo de código PHP de assinatura
```php
$message   = "POST" . "/v1/licenses/validate" . "1709825400" . $raw_body;
$signature = hash_hmac('sha256', $message, $hmac_secret);
```

---

## 📡 3. Cabeçalhos de segurança HTTP

Cabeçalhos personalizados usados para garantir a segurança das requisições:

- **`X-MHM-API-KEY`:** Chave de API de licença de identificação.
- **`X-MHM-TIMESTAMP`:** Timestamp da requisição (tolerância de +/- 300 segundos).
- **`X-MHM-SIGNATURE`:** Assinatura digital gerada com `HMAC-SHA256`.
- **`X-MHM-SITE-HASH`:** A identidade única do site, criptografada de forma unidirecional.
- **`X-Environment`:** Modo (`production`, `staging`, `development`).

---

## ⏳ 4. Tratamento de erros e período de carência

Quando a conexão com o servidor é perdida, o plugin não é desativado imediatamente:

1. **Período de carência de 7 dias:** Se o site estava ativo anteriormente e se passaram menos de 7 dias desde a última verificação bem-sucedida, o plugin mantém o status "Ativo" mesmo que ocorra um erro de conexão.
2. **Auditoria do modo offline:** Funções críticas (ex.: aceitar pagamentos) não são restringidas durante esse período, mas, se uma verificação válida não puder ser realizada até o fim do 7º dia, os recursos Pro são desativados.
3. **Verificação SSL:** A verificação do certificado SSL é obrigatória em ambientes de produção.

## Resumo da seção
- O protocolo de licença protege a propriedade intelectual do plugin e a integridade dos dados do usuário.
- O HMAC-SHA256 garante que as requisições não foram adulteradas (integridade).
- O mecanismo de período de carência garante que interrupções do servidor não afetem a experiência do usuário.

## Histórico de alterações
| Data | Versão | Observação |
|---|---|---|
| 23.04.2026 | 4.27.2 | Tradução para o inglês adicionada. |
| 19.03.2026 | 4.21.2 | Arquitetura de assinatura HMAC, período de carência e regras do modo offline detalhados. |
