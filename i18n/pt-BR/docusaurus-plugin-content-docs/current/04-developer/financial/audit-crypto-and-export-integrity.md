---
id: audit-crypto-and-export-integrity
title: "Criptografia de auditoria e integridade de exportação"
sidebar_label: "Criptografia e integridade"
sidebar_position: 2
---

![Versão](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Atualizado](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Recurso Pro
Esta página documenta um recurso do complemento **MHM Rentiva Pro**. Ele não faz parte da edição gratuita
Lite no WordPress.org e exige o Pro instalado junto com o Lite, além de uma licença válida.
Consulte [Edições — Lite vs Pro](/docs/) para ver a divisão completa ou adquira o Pro em [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Objetivo
Esta página descreve os modelos de assinatura digital, gerenciamento de chaves e integridade de dados (Hash-Chain) usados nos processos de auditoria financeira.
:::

# 🔐 Criptografia de auditoria e integridade

O MHM Rentiva usa padrões criptográficos de nível militar para garantir que relatórios financeiros e dados exportados não foram adulterados.

## 🛠️ Componentes técnicos

A camada de segurança criptográfica é gerenciada pelos seguintes serviços:

| Serviço | Responsabilidade | Algoritmo |
| :--- | :--- | :--- |
| `ExportSignatureService` | Assina os arquivos exportados (CSV/JSON). | **Ed25519** (Destacada) |
| `KeyPairManager` | Gerencia os pares de chaves do sistema (Privada/Pública). | Baseado em **Libsodium** |
| `HashChainService` | Encadeia os eventos financeiros em uma sequência vinculada. | **SHA-256** |

---

## ⚡ Modelo Hash-Chain (cadeia de integridade)

Cada transação financeira é registrada fazendo referência ao valor de hash da transação anterior. Essa estrutura garante que, se uma única linha do banco de dados for alterada, a cadeia se rompe e a manipulação é detectada imediatamente.

```mermaid
graph LR
    subgraph "Hash Chain Workflow"
    A[Transaction 1 <br/> Hash: 0000...] --> B[Transaction 2 <br/> Prev: Hash1 <br/> Hash: ABC...]
    B --> C[Transaction 3 <br/> Prev: Hash2 <br/> Hash: XYZ...]
    C --> D[Action: Chain Verification]
    end
```

---

## 🖋️ Fluxo de assinatura de arquivos (Ed25519)

Quando um relatório de auditoria (Audit Export) é gerado, o seguinte processo é executado:

1.  **Preparação do payload:** os dados são produzidos em CSV ou JSON.
2.  **Geração do hash hexadecimal:** o conteúdo do arquivo passa por hash usando `SHA-256` (File Hash).
3.  **Assinatura digital:** esse resumo é assinado com a `Private Key` ativa do sistema, usando o algoritmo Ed25519.
4.  **Chave de verificação:** a `Key ID` é incluída no pacote de exportação junto com a assinatura.

:::important Verificação
Somente a `Public Key` é necessária para verificar a assinatura. Isso permite que o auditor que recebe os dados comprove que eles se originaram do sistema MHM Rentiva e não foram alterados durante a transmissão.
:::

---

## 🔑 Gerenciamento de chaves

- **Geração silenciosa:** as chaves são geradas na primeira instalação ou manualmente via `KeyPairManager`.
- **Armazenamento seguro:** a `Private Key` é armazenada criptografada no banco de dados ou pode ser lida de uma variável de ambiente (Env).
- **Rotação:** recomenda-se a rotação periódica das chaves; as chaves antigas devem ser movidas para o status "Arquivo".

## Resumo da seção
- O sistema usa **Ed25519** para assinaturas seguras e de alto desempenho.
- A estrutura **Hash-Chain** torna impossível a manipulação retroativa dos dados.
- Os dados financeiros ficam protegidos tanto no banco de dados quanto durante a exportação.

## Histórico de alterações
| Data | Versão | Observação |
|---|---|---|
| 23.04.2026 | 4.27.2 | Tradução para o inglês adicionada. |
| 19.03.2026 | 4.21.2 | Página atualizada com detalhes da arquitetura Ed25519 e Hash-Chain. |
