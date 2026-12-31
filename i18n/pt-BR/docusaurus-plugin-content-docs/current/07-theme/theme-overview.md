---
id: theme-overview
title: "Compatibilidade com temas e padrões visuais"
sidebar_label: "Visão geral"
sidebar_position: 1
hide_table_of_contents: true
---

import Link from '@docusaurus/Link';

![Versão](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Tema](https://img.shields.io/badge/theme-v0.3.0-0f766e?style=flat-square) ![Atualizado](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

# 🎨 Padrões de tema e visuais

O MHM Rentiva oferece compatibilidade total com temas de blocos modernos do WordPress (FSE) e com temas clássicos. Acesse aqui as diretrizes de design completas para manter a consistência visual.

:::tip GUIA DE DESIGN
Use os cartões abaixo para explorar a arquitetura do tema, a hierarquia de templates e as opções de personalização de estilo.
:::

---

<div className="row">
  <div className="col col--6 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #0f766e' }}>
      <h3 className="cardTitle">🏗️ Arquitetura do tema</h3>
      <p className="cardDescription">O impacto do plugin no tema, as políticas de carregamento de CSS/JS e a integração com o Asset Manager.</p>
      <Link className="button button--secondary button--block" to="/docs/theme/introduction">Visão geral da arquitetura</Link>
    </div>
  </div>
  <div className="col col--6 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #3578e5' }}>
      <h3 className="cardTitle">📦 Templates e padrões</h3>
      <p className="cardDescription">Como usar Block Patterns, templates da página individual de veículo e visualizações em lista.</p>
      <Link className="button button--secondary button--block" to="/docs/theme/templates-patterns">Guia de templates</Link>
    </div>
  </div>
</div>

<div className="row">
  <div className="col col--6 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #e5ad24' }}>
      <h3 className="cardTitle">🛠️ Suporte a theme.json</h3>
      <p className="cardDescription">Paletas de cores globais, configurações de tipografia e parâmetros de estilo específicos do tema para o plugin.</p>
      <Link className="button button--secondary button--block" to="/docs/theme/theme-json">Regras de estilo</Link>
    </div>
  </div>
  <div className="col col--6 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #df3c29' }}>
      <h3 className="cardTitle">💻 Desenvolvimento de temas</h3>
      <p className="cardDescription">Hooks e mecanismos de substituição para desenvolvedores que desejam criar um tema personalizado.</p>
      <Link className="button button--secondary button--block" to="/docs/theme/development">Detalhes de desenvolvimento</Link>
    </div>
  </div>
</div>

---

### Principais dados do tema v0.3.0

| Métrica | Valor |
|---|---|
| **Versão do tema** | v0.3.0 |
| **Templates (templates/)** | 10 no total (front-page, page, single-vehicle, archive-vehicle, page-account, 404, archive, index, search, single) |
| **Padrões (patterns/)** | 31 no total (nas categorias homepage, rentiva e 404) |
| **Arquivos CSS** | 6 no total: `header.css`, `3-layout.css`, `components.css`, `utilities.css`, `plugin-pages.css`, `elementor-compat.css` |
| **Páginas do WordPress** | 10+ páginas (com slugs localizados) |

### Notas de arquitetura
- O tema é construído sobre a arquitetura **FSE (Full Site Editing)**.
- **Sobreposição da navegação mobile:** tema escuro (`#101922`), `backdrop-filter` movido para o pseudoelemento `::before` (correção do containing block).
- **header.html:** atributo `style` alinhado com o comentário de bloco do WP (correção da validação de blocos).
- **3-layout.css:** `@layer layout` REMOVIDO; `white-space: nowrap` adicionado para `rv-trust-value` (correção do cartão de estatísticas 10.000+).
- **Largura da página:** usa `content-wide` em vez de `content-narrow`; a largura máxima de `3-layout.css` é sincronizada com `theme.json` por meio de `var(--wp--style--global--content-size, 1280px)`.
- Todos os componentes visuais são gerenciados de forma centralizada por meio de `AssetManager`.

## Registro de alterações
| Data | Versão | Observação |
|---|---|---|
| 23.04.2026 | 4.27.2 | Tradução para o inglês adicionada. |
| 27.03.2026 | 4.23.0 | Detalhes do tema v0.3.0 adicionados: 31 padrões, 10 templates, 6 arquivos CSS, notas de arquitetura. |
| 19.03.2026 | 4.21.2 | Página de visão geral com design de cartões premium criada para a categoria de temas. |
