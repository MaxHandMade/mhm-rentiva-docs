---
id: templates-patterns
title: "Templates personalizados e padrões de blocos"
sidebar_label: "Templates e padrões"
slug: /theme/templates-patterns
---
![Versão](https://img.shields.io/badge/version-v0.3.0-blue?style=flat-square) ![FSE](https://img.shields.io/badge/FSE-Full_Site_Editing-success?style=flat-square) ![Atualizado](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Objetivo
Esta página documenta os templates de blocos e os padrões que definem a apresentação visual das listagens de aluguel, dos resultados de pesquisa e das interfaces de gerenciamento de fornecedores.
:::

## Templates principais (`/templates`) — 10 no total

Estes templates HTML definem o layout estrutural básico para tipos de post e visualizações específicos:

| Template | Arquivo | Descrição |
|--------|-------|----------|
| **Página inicial** | `front-page.html` | Layout da página inicial do site. |
| **Página geral** | `page.html` | Layout `content-wide` para páginas padrão do WordPress. |
| **Veículo individual** | `single-vehicle.html` | Layout da página de listagem de um único veículo. |
| **Arquivo de veículos** | `archive-vehicle.html` | Resultados de pesquisa e arquivo geral de veículos. |
| **Página da conta** | `page-account.html` | Estrutura unificada para o Painel do fornecedor. |
| **Página 404** | `404.html` | Página de erro personalizada para conteúdo não encontrado. |
| **Arquivo geral** | `archive.html` | Template de arquivo padrão. |
| **Índice principal** | `index.html` | Template de fallback padrão do WordPress. |
| **Pesquisar** | `search.html` | Página de resultados de pesquisa do WordPress. |
| **Post individual** | `single.html` | Template padrão de post do blog. |

### Layout do arquivo de veículos (`archive-vehicle.html`)
```text
┌──────────────────────────────────────────┐
│              [Header Part]               │
├──────────────────────────────────────────┤
│           [Search Hero Pattern]          │
├───────────────────┬──────────────────────┤
│                   │                      │
│   [Filter Block]  │    [Results Grid]    │
│   (Collapsible on │    (3-column card)   │
│    Mobile)        │                      │
│                   │                      │
├───────────────────┴──────────────────────┤
│              [Footer Part]               │
└──────────────────────────────────────────┘
```

---

## Padrões de blocos (`/patterns`) — 31 no total

Os padrões de blocos são conjuntos de blocos do Gutenberg pré-configurados, registrados na categoria `rentiva`. A v0.3.0 chega a 31 padrões:

### Padrões da página inicial

| Padrão | Arquivo | Descrição |
|-------|-------|----------|
| **Hero** | `homepage-hero.php` | Seção hero da página inicial. |
| **Hero de pesquisa** | `rentiva-search-hero.php` | Pesquisa em destaque com campos de local/data. |
| **Faixa de confiança** | `homepage-trust-strip.php` | Logotipos de marcas confiáveis. |
| **Como funciona** | `homepage-how-it-works.php` | Guia de uso passo a passo. |
| **Serviços adicionais** | `homepage-services.php` | Seção de apresentação dos serviços. |
| **Grade de informações** | `homepage-info-grid.php` | Grade de cartões de informações. |
| **Veículos em destaque** | `homepage-featured-vehicles.php` | Seção de vitrine de veículos na página inicial. |
| **CTA de reserva** | `homepage-booking-cta.php` | Chamada para ação de reserva. |
| **Depoimentos** | `homepage-testimonials.php` | Seção de avaliações de clientes. |

### Padrões de página

| Padrão | Arquivo | Descrição |
|-------|-------|----------|
| **Sobre nós** | `rentiva-about-page.php` | Conteúdo da página Sobre. |
| **Contato** | `rentiva-contact-page.php` | Formulário da página de contato. |
| **Perguntas frequentes** | `rentiva-faq-page.php` | Perguntas frequentes. |
| **Privacidade** | `rentiva-privacy-page.php` | Política de privacidade. |
| **Termos** | `rentiva-terms-page.php` | Termos de uso. |
| **Cadastro de fornecedor** | `rentiva-vendor-apply-page.php` | Página de inscrição de fornecedores. |

### Padrões de componentes

| Padrão | Arquivo | Descrição |
|-------|-------|----------|
| **Estrutura da conta** | `rentiva-account-shell.php` | Contêiner principal do painel do fornecedor. |
| **Detalhes do veículo** | `rentiva-vehicle-details.php` | Grade de informações de um único veículo. |
| **Grade de veículos** | `rentiva-vehicles-grid-section.php` | Grade de cartões de veículos. |
| **Veículos em destaque** | `rentiva-featured-vehicles-section.php` | Seção de veículos em destaque. |
| **Comparação de veículos** | `rentiva-vehicle-comparison-page.php` | Página de comparação de veículos. |
| **Avaliações de veículos** | `rentiva-vehicle-reviews.php` | Avaliações com notas dos veículos. |
| **Resultados da pesquisa** | `rentiva-search-results.php` | Layout dos resultados de pesquisa. |
| **Pesquisa de traslados** | `rentiva-transfer-search.php` / `rentiva-transfer-search-page.php` | Formulário e página de pesquisa de traslados. |
| **Resultados de traslado** | `rentiva-transfer-results.php` / `rentiva-transfer-results-page.php` | Layout dos resultados de traslado. |
| **Marcas** | `rentiva-brands.php` | Seção de marcas de veículos. |
| **CTA principal** | `rentiva-primary-cta.php` | Chamada para ação geral. |
| **CTA de reserva** | `rentiva-booking-cta.php` | Chamada para ação de reserva. |
| **Equipes confiáveis** | `rentiva-trusted-teams.php` | Parceiros comerciais confiáveis. |
| **Conteúdo 404** | `404-content.php` | Conteúdo da página 404. |

---

## Implementação do design responsivo

O tema usa uma abordagem de "Tipografia e espaçamento fluidos":

```json
/* theme.json - Fluid Header font size example */
"fontSizes": [
  {
    "slug": "xx-large",
    "size": "clamp(2rem, 4vw, 3rem)",
    "name": "XX Large"
  }
]
```

**Sistema de grade mobile-first**:
- Todos os padrões são criados com **CSS Grid** ou **Flexbox**.
- O padrão Grade de resultados usa `repeat(auto-fill, minmax(300px, 1fr))` para ajuste automático de colunas.

---

## Como personalizar os templates

Como este é um tema FSE, os templates podem ser substituídos no Editor do site do WordPress:
1. Acesse **Aparência → Editor → Modelos**.
2. Selecione o template (por exemplo, `Single Vehicle`).
3. Adicione, remova ou reordene os blocos conforme necessário.
4. **Publicar**: suas alterações são salvas no banco de dados, mantendo os arquivos do tema intactos.

### Substituição via tema filho (opcional)
Se preferir a personalização baseada em arquivos, você pode criar um tema filho e colocar seus templates HTML na mesma estrutura de pastas.

---

## Registro de alterações
| Data | Versão | Observação |
|-------|-------|-----|
| 23.04.2026 | v0.3.0 | Tradução para o inglês aplicada às seções em turco. |
| 27.03.2026 | v0.3.0 | Lista completa de templates (10) e padrões (31) atualizada. |
| 09.03.2026 | 1.0.0-docs | Documentação de templates e padrões criada. |
