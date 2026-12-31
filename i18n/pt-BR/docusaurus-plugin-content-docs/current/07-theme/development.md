---
id: development
title: "Guia técnico e pipeline de CI/CD"
sidebar_label: "Técnico e desenvolvimento"
slug: /theme/development
---
![Versão](https://img.shields.io/badge/version-v0.3.0-blue?style=flat-square) ![PHP](https://img.shields.io/badge/PHP-8.1+-777bb4?style=flat-square) ![CI](https://img.shields.io/badge/CI-GitHub_Actions-success?style=flat-square) ![Atualizado](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Objetivo
Este guia aborda o fluxo de trabalho de desenvolvimento, a compilação de assets e a infraestrutura de testes e o pipeline de CI/CD do tema.
:::

## Fluxo de trabalho de desenvolvimento

O `mhm-rentiva-theme` foi projetado para desempenho e conformidade rigorosa com os Padrões de Codificação do WordPress (WPCS).

### Gerenciamento de assets — 6 arquivos CSS

Os arquivos estáticos ficam armazenados no diretório `/assets`. A partir da v0.3.0, a pilha de CSS é composta por 6 arquivos:

| # | Arquivo | Finalidade |
|---|-------|------|
| 1 | `header.css` | Navegação superior, sobreposição da navegação mobile (tema escuro `#101922`). |
| 2 | `3-layout.css` | Layout da página, modo `content-wide`, max-width: `var(--wp--style--global--content-size, 1280px)`. `@layer layout` **REMOVIDO**. |
| 3 | `components.css` | Componentes de interface reutilizáveis, como cards, botões e badges. |
| 4 | `utilities.css` | Classes auxiliares (espaçamento, visibilidade, tipografia). |
| 5 | `plugin-pages.css` | Sobrescritas de estilo específicas das páginas do plugin. |
| 6 | `elementor-compat.css` | Camada de compatibilidade com o Elementor. |

- `/assets/js`: JS vanilla leve (por exemplo, `header.js` para o menu mobile).

:::caution Nota sobre a arquitetura CSS
O `@layer layout` usado anteriormente em `3-layout.css` **foi removido na v0.3.0**. Além disso, `white-space: nowrap` foi adicionado à classe `rv-trust-value` (correção do card de estatísticas para valores acima de 10.000).
:::

#### Lógica de carregamento

Todos os assets são carregados via `mhmrentiva_theme_enqueue_header_assets()` dentro de `functions.php`:

```php
wp_enqueue_style( 'mhm-theme-plugin-pages', $css_uri . 'plugin-pages.css', array(), $ver );
wp_enqueue_script( 'mhm-theme-header', $js_uri . 'header.js', array(), $ver, true );
```

### Gerenciamento de dependências

O tema usa o **Composer** para as dependências de desenvolvimento (PHPUnit, PHPCS) e o **npm/npx** para a minificação de assets (quando aplicável).

- **Instalar dependências**: `composer install`

---

## Infraestrutura de testes

O tema inclui uma suíte de testes PHPUnit abrangente localizada em `/tests`.

### Principais suítes de testes

| Suíte de testes | Arquivo | Responsabilidade |
|------------|------|----------------|
| **Estrutura do tema** | `ThemeStructureTest.php` | Garante que `templates/`, `parts/` e `theme.json` existam. |
| **Verificação de assets** | `AssetEnqueueTest.php` | Valida o enfileiramento correto de CSS e JS. |
| **Padrões** | `PatternRegistrationTest.php` | Verifica a categoria `rentiva` e os padrões essenciais. |
| **Templates** | `ThemeTemplatesSemanticTest.php`| Garante que templates importantes, como `single-vehicle.html`, estejam corretos. |

### Executando os testes localmente

Use a configuração `phpunit.xml.dist` incluída:

```bash
vendor/bin/phpunit
```

---

## Pipeline de CI/CD

O tema usa o GitHub Actions (`.github/workflows/ci.yml`) para verificações automatizadas de qualidade.

### Etapas do fluxo de trabalho

1. **PHP Lint**: verifica erros de sintaxe em todas as versões.
2. **Padrões de codificação PHP (PHPCS)**: valida a conformidade com `WordPress-Core` e `WordPress-Extra`.
3. **Testes unitários**: executa a suíte PHPUnit completa em um ambiente WordPress headless.
4. **Verificação de build**: verifica a validade do schema de `theme.json`.

### Configuração do fluxo de trabalho

```yaml
# Examples from .github/workflows/ci.yml
name: CI
on: [push, pull_request]
jobs:
  phpcs:
    runs-on: ubuntu-latest
    steps:
      - name: PHPCS Check
        run: vendor/bin/phpcs --standard=phpcs.xml.dist .
```

---

## Padrões de codificação

O tema segue estas regras rigorosas (conforme definido em `phpcs.xml.dist`):
- `declare(strict_types=1);` obrigatório em todos os arquivos PHP.
- Nenhum uso direto de `extract()`.
- Uso das tags `@since` e `@return` nos docblocks.
- Prefixo `mhmrentiva_theme_` em todas as funções.

---

## DemoSeeder e WP-CLI

### Correções de bugs do DemoSeeder (v0.3.0)
7 bugs foram corrigidos no DemoSeeder na v0.3.0. O mais importante: o método `add_booking_review()` agora funciona de forma totalmente compatível com o shortcode de depoimentos. O shortcode de depoimentos lê do post meta `mhmrentiva_booking` (`_mhmrentiva_customer_review`), **não** dos comentários do WP.

### Criação de páginas via WP-CLI
Para evitar problemas de escape de `!` no bash ao criar páginas do WordPress via WP-CLI, é usado o método heredoc `wp eval-file -`:

```bash
wp eval-file - <<'PHPEOF'
<?php
// Page creation code here
wp_insert_post([
    'post_title'   => 'Vehicles',
    'post_name'    => 'vehicles',
    'post_content' => '<!-- wp:shortcode -->[rentiva_vehicles_grid]<!-- /wp:shortcode -->',
    'post_status'  => 'publish',
    'post_type'    => 'page',
]);
PHPEOF
```

## Registro de alterações
| Data | Versão | Observação |
|-------|-------|-----|
| 23.04.2026 | v0.3.0 | Tradução para o inglês aplicada às seções com idiomas misturados. |
| 27.03.2026 | v0.3.0 | Adicionados detalhes da pilha de CSS (6 arquivos), correções do DemoSeeder e o método WP-CLI. |
| 09.03.2026 | 4.21.0-docs | Criados o guia de desenvolvimento e a documentação de CI/CD. |
