---
id: introduction
title: "Introdução ao tema"
sidebar_label: "Introdução"
slug: /theme/introduction
---
![Versão](https://img.shields.io/badge/version-1.0.0-blue?style=flat-square) ![FSE](https://img.shields.io/badge/FSE-Full_Site_Editing-success?style=flat-square) ![Atualizado](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Objetivo
O `mhm-rentiva-theme` é um tema moderno e de alto desempenho para **Edição Completa do Site (FSE)**, projetado especificamente para complementar o conjunto de plugins `mhm-rentiva`. Ele oferece uma linguagem de design unificada e integrada tanto para o conteúdo estático quanto para os recursos dinâmicos de aluguel.
:::

## Visão geral

Diferentemente dos temas WordPress tradicionais, o `mhm-rentiva-theme` aproveita os recursos mais recentes do WordPress baseados em blocos. Isso significa que cada parte do site — do cabeçalho e rodapé às listagens de veículos e ao painel do fornecedor — pode ser personalizada diretamente no Editor do site.

### Por que é a "combinação perfeita"

O tema e o plugin são desenvolvidos em conjunto para garantir:
1. **Linguagem de design unificada**: uso consistente de tipografia (Plus Jakarta Sans) e paletas de cores.
2. **Layouts otimizados**: padrões de blocos pré-desenhados para cenários comuns de aluguel (busca no Hero, detalhes do veículo, grade de resultados).
3. **Desempenho**: lógica PHP mínima, com base em blocos padrão do Gutenberg e em um sistema leve de utilitários CSS.
4. **Reatividade**: suporte integrado aos componentes do plugin baseados em AJAX (Painel, Repasses, Busca).

---

## Stack técnica

- **Núcleo**: WordPress Block API (Gutenberg).
- **Estilização**: `theme.json` para estilos globais + utilitários de CSS atômico para microajustes.
- **Tipografia**: `Plus Jakarta Sans` para títulos e `Inter` para o texto do corpo.
- **Ícones**: `Material Symbols Outlined` (Google Fonts).
- **Modelos FSE**: modelos baseados em HTML para tipos de post padrão e personalizados (por exemplo, `single-vehicle`, `archive-vehicle`).

---

## Hierarquia visual (estrutura de blocos)

As páginas principais seguem uma estrutura modular de blocos:

### Página de detalhes do veículo (`single-vehicle.html`)
```text
┌──────────────────────────────────────────┐
│              [Header Part]               │
├──────────────────────────────────────────┤
│         [Vehicle Images Slider]          │
├───────────────────┬──────────────────────┤
│                   │                      │
│ [Vehicle Specs]   │  [Booking Widget]    │
│ [Description]     │  (Sticky in Sidebar) │
│ [Features List]   │                      │
│                   │                      │
├───────────────────┴──────────────────────┤
│        [Similar Vehicles Pattern]        │
├──────────────────────────────────────────┤
│              [Footer Part]               │
└──────────────────────────────────────────┘
```

---

## Diretórios principais

- `/templates`: estrutura HTML para páginas e posts.
- `/parts`: partes reutilizáveis do site, como `header` e `footer`.
- `/patterns`: conjuntos de blocos complexos (por exemplo, Hero da página inicial, Grade de serviços).
- `/assets`: componentes CSS específicos do tema e JavaScript para a interatividade da interface.

---

## Registro de alterações
| Data | Versão | Observação |
|------|---------|------|
| 2026-03-09 | 1.0.0-docs | Documentação inicial de introdução ao tema. |
