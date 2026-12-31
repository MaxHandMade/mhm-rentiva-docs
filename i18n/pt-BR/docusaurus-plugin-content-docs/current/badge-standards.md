---
id: badge-standards
title: "Padrões e guia de uso de badges"
sidebar_label: "Padrões de badges"
sidebar_position: 120
---

![Versão](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-standard_v2-0f766e?style=flat-square) ![Atualizado](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Objetivo
Este guia define os padrões, os códigos de cores e as regras de uso dos badges visuais utilizados nas páginas de documentação do MHM Rentiva.
:::

# 🏷️ Padrões e guia de uso de badges

Badges baseados em `Shields.io` são usados para visualizar rapidamente a atualidade e o nível técnico de cada página de documentação.

---

## 🔝 1. Formato atual dos badges (v4.27.2)

A sequência padrão que deve aparecer no topo de cada página:

```markdown
![Versão](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Atualizado](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)
```

---

## 🏛️ 2. Componentes dos badges

### Badge de versão
- **Cor:** Azul (`blue`)
- **Formato:** `version-{plugin_version}`
- **Uso:** Indica com qual versão principal do plugin esta página é compatível.

### Badges de segurança e conformidade
- **Cor:** Verde (`green`) ou Verde-escuro (`0f766e`)
- **Valores:**
  - `WPCS Compliant`: Em conformidade com os WordPress Coding Standards.
  - `Security Hardened`: Reforço de segurança aplicado.
  - `SQL Safe`: Protegido contra SQL Injection.

### Badge de atualização
- **Cor:** Laranja (`orange`)
- **Formato:** `last updated-DD.MM.YYYY`
- **Uso:** Mostra quando a página foi revisada ou atualizada pela última vez.

---

## 🎨 3. Parâmetros de estilo

Todos os badges devem usar os seguintes parâmetros para manter a consistência visual:
- **`style=flat-square`**: Proporciona uma aparência moderna, com bordas retas.
- **`logo=...`**: Logotipos de marcas podem ser adicionados quando necessário.

---

## 📏 4. Regras de uso

1. **Posição:** Os badges devem ser colocados logo após o frontmatter YAML e antes do título principal (`#`).
2. **Ordem:** A ordem padrão é: **Versão** → **Tipo de documento / Segurança** → **Última atualização**.
3. **Espaçamento:** Deixe um único espaço entre os badges.
4. **Precisão:** A data de atualização deve sempre refletir a data em que a alteração foi feita.

---

## 📝 5. Exemplo

```markdown
---
id: sample-page
title: Sample Page
---
![Versão](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Atualizado](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

# Sample Title
Content goes here...
```

## Resumo da seção
- O uso consistente de badges confere à documentação uma aparência profissional.
- Todas as páginas foram normalizadas para o novo formato a partir da v4.21.2.

## Registro de alterações
| Data | Versão | Observação |
|---|---|---|
| 23.04.2026 | 4.27.2 | Tradução para o inglês adicionada. |
| 19.03.2026 | 4.21.2 | Padrões da v4.21.2 e novos códigos de cores adicionados. |
