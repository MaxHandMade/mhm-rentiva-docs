---
id: developer-reading-order
title: "Roteiro do Guia do Desenvolvedor"
sidebar_label: "Ordem de leitura"
sidebar_position: 1
slug: /developer/reading-order
hide_table_of_contents: true
---

import Link from '@docusaurus/Link';

![Versão](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Atualizado](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

# 💻 Roteiro do Guia do Desenvolvedor

Para entender a arquitetura técnica do MHM Rentiva e desenvolver sobre o plugin, recomendamos seguir a ordem de leitura abaixo.

:::tip INÍCIO TÉCNICO
Foi criado um percurso de aprendizado hierárquico, que começa pela estrutura central do plugin e se estende até o motor financeiro e as camadas de API.
:::

---

<div className="row">
  <div className="col col--6 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #0f766e' }}>
      <h3 className="cardTitle">⚙️ 1. Núcleo e arquitetura</h3>
      <p className="cardDescription">Componentes centrais, como a estrutura de módulos, a arquitetura de traslado e o Layout Pipeline.</p>
      <Link className="button button--secondary button--block" to="/docs/developer/core/framework-architecture">Estrutura central</Link>
    </div>
  </div>
  <div className="col col--6 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #3578e5' }}>
      <h3 className="cardTitle">🌐 2. API e comunicação</h3>
      <p className="cardDescription">Endpoints REST v1/v2, segurança de webhooks e a hierarquia de serviços.</p>
      <Link className="button button--secondary button--block" to="/docs/api/overview">Guia da API</Link>
    </div>
  </div>
</div>

<div className="row">
  <div className="col col--6 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #e5ad24' }}>
      <h3 className="cardTitle">💰 3. Motor financeiro</h3>
      <p className="cardDescription">Modelo de livro-razão (Ledger), políticas de comissão, gestão de repasses e integridade criptográfica da auditoria.</p>
      <Link className="button button--secondary button--block" to="/docs/developer/financial/governance-controls">Arquitetura financeira</Link>
    </div>
  </div>
  <div className="col col--6 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #df3c29' }}>
      <h3 className="cardTitle">🧪 4. Testes e operações</h3>
      <p className="cardDescription">Estratégias de testes unitários, simulações de webhook e checklists de entrada em produção (Go-Live).</p>
      <Link className="button button--secondary button--block" to="/docs/api/controller-audit">Guia de testes</Link>
    </div>
  </div>
</div>

---

## 🔝 Principais referências técnicas
Outros documentos consultados com frequência pelos desenvolvedores:

- 📑 [Tipos de post personalizados](/docs/developer/post-types)
- 🎨 [Componentes de interface e painel](/docs/developer/ui-components/dashboard-widgets)
- 🔒 [Padrões de segurança e privacidade](/docs/vendor/security-privacy)

---

### Resumo da seção
- A documentação técnica está ordenada pela cadeia de dependências.
- Na primeira fase, recomendamos as seções **Núcleo + API**; na segunda fase, **Finanças + Testes**.

## Registro de alterações
| Data | Versão | Observação |
|---|---|---|
| 23.04.2026 | 4.27.2 | Tradução para o inglês adicionada. |
| 21.03.2026 | 4.21.3 | Links quebrados (Arquitetura financeira, Guia de testes) atualizados para as rotas corretas. |
| 19.03.2026 | 4.21.2 | Roteiro do Guia do Desenvolvedor criado com design de cartões premium. |
