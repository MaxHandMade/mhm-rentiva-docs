---
id: api-key-manager
title: "Gerenciamento de chaves de API (API Key Manager)"
sidebar_label: "API Key Manager"
sidebar_position: 30
---

![Versão](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Documentação](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Atualizado](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Finalidade
`APIKeyManager` é a central de gerenciamento de chaves que permite que o MHM Rentiva se comunique com segurança com o mundo externo. Esta página explica o ciclo de vida das chaves e os padrões de segurança que as regem.
:::

# 🔑 Gerenciamento de chaves de API

As chaves de API são identidades digitais que permitem que softwares de terceiros (aplicativos móveis, sistemas ERP, softwares de contabilidade etc.) acessem os dados do MHM Rentiva.

---

## 🏗️ 1. Função e arquitetura do componente

A classe `APIKeyManager` trabalha em conjunto com `AuthHelper` para realizar as seguintes tarefas:
- **Exclusividade:** garante que cada chave seja única em todo o sistema.
- **Atribuição de permissões:** atribui permissões `read_only` ou `read_write` às chaves.
- **Monitoramento:** registra qual chave foi usada, quando e a partir de qual IP, por meio de `AdvancedLogger`.

---

## 🔄 2. Ciclo de vida da chave

### Geração
- As chaves são geradas a partir de sequências aleatórias criptograficamente seguras (`wp_generate_password`).
- A versão com hash da chave gerada é armazenada no banco de dados.

### Ativação e uso
- A chave fica ativa no momento em que é gerada.
- Ela é enviada pelo cabeçalho `X-Rentiva-API-Key` durante as requisições.

### Rotação
- **Política de segurança:** recomenda-se fazer a rotação das chaves a cada 90 dias.
- **Período de carência:** quando uma nova chave é gerada, a antiga pode continuar funcionando por 24 horas "até ser invalidada" (dependendo da configuração).

---

## 🛡️ 3. Regras de segurança e privacidade

- **Registro em log proibido:** o valor em texto puro das chaves de API nunca deve ser gravado em arquivos de log (`debug.log`).
- **Segurança do banco de dados:** as chaves são armazenadas no banco de dados com hash `MD5` ou `SHA-256` (conforme os padrões do WP).
- **Restrição de IP:** determinadas chaves de API podem ser restritas para aceitar requisições somente de endereços IP definidos.

---

## 🛠️ 4. Recomendações operacionais

1. **Separação de ambientes:** use sempre chaves diferentes para os ambientes de homologação e de produção.
2. **Privilégio mínimo:** se uma integração apenas lê dados, nunca atribua a ela a permissão `read_write`.
3. **Revogação imediata:** em caso de suspeita de vazamento, a chave correspondente deve ser revogada com um único clique no painel administrativo.

## Resumo da seção
- `APIKeyManager` é o coração de toda a segurança REST.
- As chaves nunca são armazenadas nem compartilhadas em texto puro.
- A rotação periódica e a restrição de IP são consideradas boas práticas.

## Histórico de alterações
| Data | Versão | Observação |
|---|---|---|
| 23.04.2026 | 4.27.2 | Tradução para o inglês adicionada. |
| 19.03.2026 | 4.21.2 | Adicionados detalhes sobre o ciclo de vida da chave, o período de carência e a restrição de IP. |
