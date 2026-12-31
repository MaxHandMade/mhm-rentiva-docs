---
id: integration-settings
title: "Configurações de integração (REST API)"
sidebar_label: "Configurações de integração"
sidebar_position: 13
slug: /core-configuration/integration-settings
---

![Versão](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Atualizado](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

A aba Configurações de integração é a seção em que você gerencia a infraestrutura da REST API que permite ao MHM Rentiva se comunicar com aplicativos externos (apps para celular, sites de terceiros etc.). Acesse-a em **MHM Rentiva > Configurações > Configurações de integração**.

---

## ⚡ Configuração da REST API

Parâmetros essenciais da API para manter o desempenho e a segurança do sistema:

### 1. Limitação de taxa
- **Limitação de taxa da API:** restringe a frequência de requisições para impedir uso malicioso.
- **Limite de requisições autenticadas:** número máximo de requisições por minuto para usuários autenticados (ex.: 60).
- **Limite de solicitações públicas:** número máximo de requisições por minuto para visitantes anônimos (ex.: 10).

### 2. Configurações de token
- **Expiração do token (horas):** o período de validade das chaves de API emitidas (ex.: 24 horas).
- **Renovação de token:** permite substituir tokens antigos por novos, mantendo a continuidade da sessão.

### 3. Configurações de segurança
- **Exigir HTTPS:** impõe a criptografia SSL em toda a comunicação da API.
- **Filtro de User-Agent:** bloqueia bots e ferramentas de scraping como `curl` e `wget`.
- **Lista de IPs permitidos:** restringe o acesso apenas a endereços IP específicos (lista separada por vírgulas).

### 4. Cache da API
- Armazena as respostas da API por um período definido (em segundos) para reduzir a carga no banco de dados.

---

## 🔑 Tokens de acesso seguro à API

Crie aqui chaves de acesso personalizadas para permitir que aplicativos externos acessem seus dados:

- **ID do cliente:** um nome que identifica para qual aplicativo é a chave (ex.: "App Android").
- **Nível de permissão:**
    - **READ:** pode apenas listar dados.
    - **WRITE:** pode criar ou atualizar reservas.
    - **ADMIN:** acesso total.

---

### 🖼️ IMAGEM: PAINEL DE GERENCIAMENTO DA API
*(Configurações > aba Configurações de integração, área de limitação de taxa e gerenciamento de chaves de API)*

---

## 📚 Referência de endpoints para desenvolvedores

Esta seção lista todos os endpoints de API oferecidos pelo plugin. Para cada endpoint, são fornecidas as seguintes informações:

- **Método:** GET, POST etc.
- **Endpoint:** endereço da API (ex.: `mhm-rentiva/v1/vehicles`).
- **Namespace:** padrão `mhm-rentiva/v1`.

:::note Diagnóstico avançado
Durante o desenvolvimento, ative o "Registro de erros" para acompanhar os erros da API em detalhes. Por segurança, mantenha essa opção desativada em sites em produção.
:::

---

### Resumo da seção
- Use a **Segurança da API** para proteger seus dados contra acesso externo não autorizado.
- Use os **Tokens de acesso** para conectar seus próprios aplicativos para celular ao plugin.
- Use a **Lista de endpoints** como uma referência técnica pronta para seus desenvolvedores.

### Histórico de alterações
| Data | Versão | Observação |
| :--- | :--- | :--- |
| 23.04.2026 | 4.27.2 | Tradução para o inglês adicionada. |
| 19.03.2026 | 4.21.2 | Documentação das Configurações de integração (REST API) criada com detalhes completos de segurança e gerenciamento de chaves. |
