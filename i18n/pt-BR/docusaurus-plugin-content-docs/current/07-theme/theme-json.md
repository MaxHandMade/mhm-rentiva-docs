---
id: theme-json
title: "Configuração do tema (theme.json)"
sidebar_label: "theme.json"
slug: /theme/theme-json
---
![Versão](https://img.shields.io/badge/version-v0.3.0-blue?style=flat-square) ![Documentação](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Atualizado](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Finalidade
`theme.json` é o centro de configuração de estilos, definições e comportamentos globais. Ele define a paleta de cores, a hierarquia tipográfica, as escalas de espaçamento e os estilos globais dos blocos.
:::

## Configurações globais

### 🎨 Paleta de cores

O tema usa um sistema de cores abrangente e harmonizado:

| Slug | Cor | Nome | Uso |
|------|-------|------|-------|
| `base` | `#FFFFFF` | Base | Fundo global. |
| `surface` | `#F7F7F7` | Surface | Fundo de seções e cartões. |
| `contrast` | `#222222` | Contrast | Texto principal e títulos. |
| `accent` | `#0066FF` | Accent | Links, estados ativos e ações principais. |
| `cta` | `#FF5A5F` | CTA | Botões de chamada para ação (por exemplo, Reservar agora). |
| `success` | `#00A699` | Success | Repasses, rótulos de status confirmado. |
| `warning` | `#FFB400` | Warning | Alterações de IBAN pendentes ou alertas. |

### 🔡 Hierarquia tipográfica

Fontes integradas: **Plus Jakarta Sans** (principal) e **Inter** (secundária).

| Escala (slug) | Tamanho | Nome |
|--------------|------|------|
| `display` | `clamp(3rem, 6vw, 4.5rem)` | Cabeçalhos de alto impacto da página inicial. |
| `xx-large` | `clamp(2rem, 4vw, 3rem)` | Títulos principais das páginas. |
| `medium` | `1rem` | Texto padrão do corpo. |
| `small` | `0.875rem` | Links do rodapé e rótulos de metadados. |

### 📏 Sistema de espaçamento

O tema usa etapas de espaçamento proporcionais de `3xs` a `3xl`:

```json
{
  "slug": "xs",
  "size": "0.75rem",
  "name": "XS"
},
{
  "slug": "m",
  "size": "1.5rem",
  "name": "M"
}
```

---

## Estilos globais

### Elementos principais

`theme.json` impõe estilos globais para garantir que os componentes gerados pelo plugin herdem a estética correta do tema:

```json
"styles": {
  "typography": {
    "fontFamily": "var(--wp--preset--font-family--jakarta)",
    "lineHeight": "1.65"
  },
  "elements": {
    "button": {
      "border": { "radius": "9999px" },
      "color": { "background": "var(--wp--preset--color--accent)" }
    }
  }
}
```

### Restrições de layout

- **Tamanho do conteúdo**: `1280px` (largura padrão).
- **Tamanho amplo**: `1440px` (para seções de largura total ou com alinhamento amplo).

:::info Alteração na v0.3.0
O template `page.html` agora usa `content-wide` em vez de `content-narrow`. O valor `max-width` em `3-layout.css` foi sincronizado com `theme.json` por meio de `var(--wp--style--global--content-size, 1280px)`. Isso significa que alterar o tamanho do conteúdo no editor do tema também atualiza automaticamente as páginas do plugin.
:::

---

## Por que esta arquitetura é importante

Ao centralizar todos os tokens de design em `theme.json`, o plugin `mhm-rentiva` pode referenciar essas variáveis diretamente em seu CSS:

```css
/* Inheriting global theme colors in plugin components */
.mhm-payout-card {
    background-color: var(--wp--preset--color--surface);
    border-color: var(--wp--preset--color--accent-subtle);
}
```

**Esse "acoplamento forte"** garante que qualquer alteração global de cor no editor do tema seja propagada automaticamente para:
- O widget de reserva
- Os cartões de análise do fornecedor
- A grade de resultados de busca
- A interface de gerenciamento de repasses

---

## Registro de alterações
| Data | Versão | Observação |
|-------|-------|-----|
| 23.04.2026 | v0.3.0 | Tradução para o inglês aplicada às seções em turco. |
| 27.03.2026 | v0.3.0 | Layout `content-wide` e sincronização de variáveis CSS documentados. |
| 09.03.2026 | 4.21.0-docs | Documentação de configuração do tema criada. |
