---
id: financial-image-backlog
title: "Backlog de imagens financeiras (recursos)"
sidebar_label: "Backlog de imagens financeiras"
sidebar_position: 10
---

![Versão](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Atualizado](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Recurso Pro
Esta página documenta um recurso do complemento **MHM Rentiva Pro**. Ele não faz parte da edição gratuita
Lite no WordPress.org e requer o Pro instalado junto com o Lite, além de uma licença válida.
Consulte [Edições — Lite vs Pro](/docs/) para ver a divisão completa ou adquira o Pro em [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Objetivo
Esta página acompanha o status atual dos diagramas, desenhos técnicos e recursos de mídia usados na documentação financeira.
:::

# 🖼️ Backlog de imagens financeiras

O sistema de documentação agora usa **Diagramas Mermaid dinâmicos** e ícones **SVG estáticos** em uma abordagem híbrida. A lista abaixo mostra qual página técnica depende de qual recurso visual.

## 📊 Inventário de diagramas e imagens

| Código | Caminho do arquivo / Tipo | Status | Referência da página |
| :--- | :--- | :--- | :--- |
| **FIN-MERMAID-OVERVIEW** | `Mermaid Code` | ✅ Atual | Visão geral financeira |
| **FIN-IMG-LEDGER-001** | `ledger-001.svg` | 🔄 Revisão pendente | Modelo de livro-razão |
| **FIN-MERMAID-POLICY** | `Mermaid Code` | ✅ Atual | Comissão e política |
| **FIN-MERMAID-GOV** | `Mermaid Code` | ✅ Atual | Controles de governança |
| **FIN-IMG-ANALYTICS-001** | `analytics-001.svg`| ✅ Atual | Métricas de análise |
| **FIN-IMG-DB-001** | `db-001.svg` | ⚠️ Ausente (V4.21) | Arquitetura do banco de dados |
| **FIN-MERMAID-SIG** | `Mermaid Code` | ✅ Atual | Criptografia e integridade da auditoria |

---

## 🛠️ Padrões visuais

1. **Uso do Mermaid:** o Mermaid deve sempre ser preferido para fluxos de arquitetura e diagramas de sequência. Isso permite que os diagramas sejam atualizados facilmente sempre que a documentação for atualizada.
2. **Formato SVG:** os arquivos SVG em `/static/img/docs/financial/` são usados para esquemas fixos e relacionamentos entre tabelas.
3. **Convenção de nomenclatura:** siga rigorosamente o formato `fin-fin-img-{category}-{index}.svg`.

---

## 📅 Próximas adições (TODO)

- [ ] **Mapa da jornada do repasse:** diagrama de sequência mostrando a jornada da solicitação de repasse, do usuário final até o banco.
- [ ] **Visualizador da cadeia de hashes criptográficos:** ilustração técnica mostrando como a cadeia SHA-256 se interliga.
- [ ] **Diagrama do fluxo de impostos:** diagrama de distribuição dos itens de linha de impostos (IVA, retenção na fonte) ao longo do livro-razão.

## Resumo da seção
- O backlog de imagens é a lista de verificação central para recursos dinâmicos e estáticos.
- Todos os diagramas Mermaid recém-adicionados devem ser registrados nesta lista.

## Registro de alterações
| Data | Versão | Observação |
|---|---|---|
| 23.04.2026 | 4.27.2 | Tradução para o inglês adicionada. |
| 19.03.2026 | 4.21.2 | Backlog de imagens modernizado para refletir a migração para o Mermaid e a nova estrutura de recursos. |
| 26.02.2026 | 4.21.0-docs | Página normalizada para o padrão de modelo único. |
