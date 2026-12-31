---
id: layout-import-pipeline
title: "Pipeline de importação de layouts"
sidebar_label: "Pipeline de layouts"
sidebar_position: 3
---

![Versão](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Atualizado](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Objetivo
Esta página explica como os manifestos de design (JSON) são importados para o sistema, as etapas de validação e o processo de importação atômica.
:::

# 🏗️ Pipeline de importação de layouts

O MHM Rentiva usa um sistema de design independente do tema. Esse sistema funciona processando arquivos JSON chamados **Manifestos de layout**. O processo passa por um pipeline de validação em várias camadas para evitar que um design com defeito quebre o sistema.

## 🛠️ Componentes principais

O sistema é coordenado pelas seguintes classes:

| Componente | Função |
| :--- | :--- |
| `BlueprintValidator` | Verifica a correção estrutural e lógica do arquivo JSON do manifesto. |
| `AtomicImporter` | Aplica as alterações dentro de uma única transação de banco de dados. |
| `ContractRules` | Define regras rígidas que o design deve seguir (por exemplo, a proibição de classes Tailwind). |
| `LayoutRollbackService` | Reverte o sistema para o design estável anterior em caso de erro. |

---

## 🔄 Fluxo de trabalho (sequência do pipeline)

Quando um arquivo de design é enviado, ele passa pelas seguintes etapas:

```mermaid
graph TD
    A[Load JSON Manifest] --> B{BlueprintValidator}
    B -- Invalid --> C[Report Error & Stop]
    B -- Valid --> D{ContractRules Check}
    D -- Forbidden Pattern Found --> E[Security Rejection]
    D -- Clean --> F[Start AtomicImporter]
    F --> G[Update Site Settings & Tokens]
    G --> H[Build Page Compositions]
    H --> I[Success: New Design Live]
```

---

## 🛡️ Regras de segurança e validação

### 1. Validação estrutural (`BlueprintValidator`)
As seguintes chaves raiz devem estar presentes no arquivo de manifesto:
- `version`: versão do manifesto (v1.x suportada).
- `pages`: designs de páginas e definições de slug.
- `tokens`: variáveis de cor, tipografia e espaçamento.
- `components`: lista dos componentes usados.

### 2. Verificação de padrões proibidos (`ContractRules`)
A arquitetura atual proíbe o uso de classes **Tailwind CSS** ou de definições pesadas de estilo inline dentro dos manifestos, para evitar vazamento de CSS e problemas de desempenho. Quando o `BlueprintValidator` detecta esses padrões, ele interrompe a operação automaticamente.

---

## 💾 Operações atômicas e rollback

A operação de importação funciona segundo o princípio **atômico** (tudo ou nada).
- Se ocorrer um erro na página 9 de um manifesto de 10 páginas, as 8 páginas já atualizadas também são revertidas ao estado anterior.
- Isso é gerenciado pelo `LayoutRollbackService` e preserva a integridade do banco de dados.

---

## 🛠️ Notas para desenvolvedores

- **Versão do manifesto:** atualmente, apenas designs baseados em `1.0.0` são suportados.
- **Cache:** após uma importação bem-sucedida, o Object Cache da plataforma (Redis/Memcached) é limpo automaticamente.
- **Log:** todas as operações de importação podem ser acompanhadas pelo `AdvancedLogger` por meio do canal `layout_ingestion`.

## Resumo da seção
- O pipeline opera segundo o princípio **"Validar primeiro, depois gravar"**.
- Os erros de design são detectados no momento da importação, não em tempo de execução.
- Em caso de falha, o sistema reverte automaticamente para a versão estável anterior.

## Registro de alterações
| Data | Versão | Nota |
|---|---|---|
| 23.04.2026 | 4.27.2 | Tradução para o inglês adicionada. |
| 19.03.2026 | 4.21.2 | Página normalizada para a arquitetura v1.9 e as regras atuais do validador. |
