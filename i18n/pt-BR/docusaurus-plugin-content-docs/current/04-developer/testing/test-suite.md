---
id: test-suite
title: "Suíte de testes e infraestrutura"
sidebar_label: "Ferramentas de teste"
sidebar_position: 2
---

![Versão](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Atualizado](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Objetivo
Esta página explica aos desenvolvedores o ecossistema de testes do MHM Rentiva — configuração do PHPUnit, matriz de CI, wrappers do Docker e a estrutura personalizada do Listener.
:::

# Arquitetura da suíte de testes

O MHM Rentiva usa uma infraestrutura **PHPUnit 9.6** personalizada para o WordPress. Essa infraestrutura é reforçada com ferramentas próprias que garantem tanto a velocidade dos testes quanto a qualidade da limpeza do banco de dados.

---

## Linha de base atual dos testes

| Versão | Testes | Asserções | Ignorados | Data |
|---|---|---|---|---|
| **v4.63.0** (atual) | **1.366** | **4.060** | 26 | 02.07.2026 |
| v4.60.0 | 1.350 | — | — | 23.06.2026 |
| v4.58.2 | 1.237 | 3.736 | 15 | 22.05.2026 |
| v4.58.1 | 1.231 | 3.726 | 15 | 21.05.2026 |
| v4.58.0 | 1.215 | — | — | 15.05.2026 |
| v4.39.0 | 1.115 | 3.425 | — | 10.05.2026 |
| v4.38.2 | 1.070 | 3.332 | 7 | 09.05.2026 |
| v4.37.0 | 982 | 3.162 | — | 05.05.2026 |
| v4.27.0 | 728 | — | 6 | 23.04.2026 |
| v4.26.5 | 720 | 2.601 | 6 | 15.04.2026 |
| v4.23.0 | 567 | 2.036 | 4 | 26.03.2026 |
| v4.20.0 (linha de base inicial fixada) | 268 | 1.379 | — | — |

> **Observação sobre os testes ignorados:** Os 26 testes ignorados são testes de integração dependentes do WooCommerce (`WP_Ajax_UnitTestCase`) que são pulados em ambientes onde o WooCommerce não é inicializado no banco de dados de testes do PHPUnit — uma lacuna conhecida do ambiente, não um defeito. A correção desses caminhos de código é verificada separadamente por meio de reprodução ao vivo com `wp eval` e smoke tests no navegador. As falhas de linha de base por cota de ambiente do `saas_block` documentadas anteriormente não se aplicam mais — essa camada de orquestração foi removida na v4.60.0.

---

## Categorias de testes

### Testes de renderização de shortcodes
13 arquivos de teste de renderização de shortcodes validam a saída de todos os shortcodes. Esses testes cobrem o pipeline CAM de ponta a ponta: `AllowlistRegistry` -> `CanonicalAttributeMapper` -> shortcode `render()`.

### Testes do SettingsSanitizer
4 arquivos de teste do SettingsSanitizer testam a sanitização e a validação dos valores das configurações.

### Testes do AllowlistRegistry
São verificadas 199 chaves de atributo únicas, 19 entradas de TAG_MAPPING e a consistência dos valores de enum.

### Testes do KeyNormalizer
27 testes, 32 asserções — conversão camelCase/snake_case, resolução de aliases e casos extremos.

---

## Matriz de CI

O pipeline de CI é executado na seguinte matriz:

| | PHP 8.2 | PHP 8.3 | PHP 8.4 | PHP 8.5 |
|---|---|---|---|---|
| **WP 7.0 + WooCommerce 11.1** | PHPUnit | | | |
| **WP mais recente + WooCommerce 11.4** | PHPUnit | PHPUnit + PHPCS | PHPUnit | PHPUnit |

- **Total:** 10 jobs paralelos do PHPUnit; cada célula é executada uma vez como site único e uma vez como multisite
- **Gate do PHPCS:** É executado via `composer phpcs` no PHP 8.3 e é um gate obrigatório
- O merge não é permitido até que todos os jobs sejam aprovados
- Dois jobs semanais fora da matriz testam a versão de desenvolvimento do WordPress e avisam quando o WooCommerce ou o Elementor tem uma versão mais recente do que a fixada

---

## Componentes principais

### 1. Configuração do PHPUnit (`phpunit.xml`)
O processo de testes inicializa o ambiente de testes do WordPress via `tests/bootstrap.php`.
- **Cobertura:** Acompanha o diretório `./src/` com meta de 100% de cobertura.
- **Multisite:** Definido como `0` (false) por padrão.

### 2. MHM Test Listener (`MHM_Test_Listener`)
Um listener personalizado que aplica a estratégia "Hybrid Reset".
- **Objetivo:** Limpa automaticamente as tabelas temporárias (com prefixo `wptests_`) criadas durante execuções de testes isoladas (`MHM_TEST_IS_ISOLATED`).
- **Segurança:** Exclui apenas tabelas que correspondem a um padrão controlado (`DROP TABLE IF EXISTS`).

---

## Uso do Docker e da CLI

Os testes são executados dentro de um contêiner **Docker** isolado, independentemente do sistema operacional do host (Windows/macOS/Linux).

```bash
# Run all tests
npm run test

# Run only a specific group
docker exec -it mhm-container vendor/bin/phpunit --group financial

# PHPCS check (CI gate)
composer phpcs
```

---

## Relatório de cobertura de código

O sistema impõe regras rígidas de cobertura para os módulos financeiros críticos e os módulos principais.
- **Relatório HTML:** Gerado no diretório `build/coverage`.
- **Módulos críticos:** Os módulos `src/Core/Financial` e `src/Core/Security` são sempre auditados.

---

## Fixtures de teste

Os dados de teste ficam no diretório `tests/fixtures`.
- **Idempotência:** Como o banco de dados é limpo antes de cada suíte de testes, os testes são independentes entre si.
- **Isolamento:** Graças a `MHM_Test_Listener`, os dados não entram em conflito durante execuções de testes em paralelo.

## Resumo da seção
- A infraestrutura de testes é construída sobre o **PHPUnit 9.6**.
- **1.366 testes, 4.060 asserções, 26 ignorados** (linha de base da v4.63.0; os testes ignorados são uma lacuna conhecida do ambiente WooCommerce-no-PHPUnit, não defeitos).
- Matriz de CI: **10 jobs do PHPUnit** (PHP 8.2/8.3/8.4/8.5 no WordPress mais recente, PHP 8.2 nas versões mais antigas suportadas; site único e multisite) + gate do PHPCS.
- A poluição do banco de dados é evitada com a estratégia **Hybrid Reset**.
- Durante o desenvolvimento, `npm run test` é o principal comando de validação.

## Registro de alterações
| Data | Versão | Observação |
|---|---|---|
| 24.12.2026 | 6.7.1 | Matriz de CI atualizada: PHP 8.2 a 8.5, versões mais antigas suportadas do WordPress e do WooCommerce. |
| 02.07.2026 | 4.63.0 | Tabela de linha de base atualizada (linha atual v4.63.0 — 1.366 / 4.060 / 26). Observação desatualizada sobre `saas_block` removida (essa camada de orquestração foi removida na v4.60.0); substituída por uma observação precisa sobre o motivo dos 26 testes ignorados (lacuna do ambiente WooCommerce-no-PHPUnit). Linha do marco v4.60.0 adicionada. |
| 22.05.2026 | 4.58.2 | Tabela de linha de base atualizada (linha atual v4.58.2 — 1.237 / 3.736 / 15). Registradas 7 falhas de linha de base documentadas por cota de ambiente do `saas_block` (fora do escopo). Marcos recentes adicionados entre a v4.23.0 e a v4.58.2. |
| 23.04.2026 | 4.27.2 | Tradução para o inglês adicionada. |
| 27.03.2026 | 4.23.0 | Linha de base de testes v4.23.0 (567/2036/4), matriz de CI (6 jobs + PHPCS) e categorias de testes (renderização de shortcodes, sanitizer, allowlist, key normalizer) adicionadas. |
| 19.03.2026 | 4.21.2 | Documentação do PHPUnit 9.6 e do MHM_Test_Listener adicionada. |
