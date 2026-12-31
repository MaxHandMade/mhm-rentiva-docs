---
title: "Diretório de fornecedores"
description: "Guia de uso e referência técnica do módulo Diretório de fornecedores — catálogo público de fornecedores ativos com filtros por cidade, selo e avaliação."
sidebar_position: 27
---
![Versão](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Atualizado](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Recurso Pro
Esta página documenta um recurso do complemento **MHM Rentiva Pro**. Ele não faz parte da edição
Lite gratuita no WordPress.org e exige o Pro instalado junto com o Lite, além de uma licença válida.
Consulte [Edições — Lite vs Pro](/docs/) para ver a divisão completa ou adquira o Pro em [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Objetivo
Esta página documenta o módulo Diretório de fornecedores — o catálogo público, restrito ao Pro, em `/vendors/` (EN) / `/bayiler/` (TR), que lista todos os fornecedores ativos com filtros por cidade, selo e avaliação mínima. Aborda o uso operacional, a referência de atributos, schema/SEO e os pontos de extensão para desenvolvedores.

Introduzido na [v4.38.0](/blog/rentiva-v4.38.0-release); a paridade do ciclo de vida da contagem de veículos, a correção de tipagem estrita da paginação e as proteções de paridade de SEO/cache chegaram na [v4.38.1](/blog/rentiva-v4.38.1-release).
:::

# 🗂️ Diretório de fornecedores

## Conteúdo
- O que é este módulo
- Estrutura de URLs (`/vendors/` EN, `/bayiler/` TR)
- Uso no frontend (shortcode / bloco do Gutenberg / widget do Elementor)
- Interface de filtros (cidade, selo, avaliação mínima, ordenação)
- Paginação
- Referência de atributos (8 atributos)
- JSON-LD Schema.org `ItemList` + `BreadcrumbList`
- Estratégia de cache (transient de 30 minutos + invalidação por curinga de prefixo)
- Pontos de extensão para desenvolvedores (5 hooks de filtro + chave de desativação `seo_disable`)
- Bloqueio Pro em duas camadas
- Estados vazios

O Diretório de fornecedores fecha o ciclo de descoberta do marketplace. As páginas de perfil existem (introduzidas na [v4.37.0](/blog/rentiva-v4.37.0-release)), mas não podem ser alcançadas sem uma lista. O Diretório é essa lista — renderizada no servidor, compatível com navegação sem JS, com foco em SEO, no estilo do Dokan.

## O que é este módulo

Uma **superfície de descoberta de fornecedores**, paralela à forma como `[rentiva_vehicles_grid]` é uma superfície de descoberta de veículos. Normalmente os clientes não conhecem os nomes dos fornecedores de antemão; eles querem percorrer uma lista, filtrar por localização e clicar para abrir um perfil. O Diretório de fornecedores é essa lista, com uma estrutura que rastreadores e leitores de tela também entendem.

Três superfícies de renderização compartilham um único renderizador canônico (contrato de paridade de renderização):

| Superfície | Identificador |
| :--- | :--- |
| Shortcode | `[rentiva_vendor_directory]` |
| Bloco do Gutenberg | `mhm-rentiva/vendor-directory` (intitulado "MHM Vendor Directory") |
| Widget do Elementor | `mhmrentiva_vendor_directory` (intitulado "MHM Vendor Directory") |

O bloco e o widget delegam ao shortcode via `do_shortcode()`. Tudo o que o shortcode renderiza, o bloco e o widget renderizam de forma idêntica — sem caminho de código duplicado.

Além da inserção manual, o módulo registra uma **regra de reescrita** que serve automaticamente um wrapper de página inteira em `/{base}/` — nenhuma página do WordPress é necessária.

## Estrutura de URLs

O segmento base é traduzível:

| Idioma | URL |
| :--- | :--- |
| EN (padrão) | `/vendors/` |
| TR | `/bayiler/` (tradução `.po` de `_x('vendors', 'URL slug', ...)`) |
| Personalizado | Substitua com o filtro `mhmrentiva_vendor_directory_url_base` |

A base é irmã (mas separada) da base do Perfil do fornecedor — o Perfil é de um único fornecedor com um grupo de captura de slug (`/vendor/{slug}/`), o Diretório é somente a base (`/vendors/`).

O estado de filtro, ordenação e paginação é transportado na query string:

```
/vendors/?city=Istanbul&badge=verified&min_rating=4&sort=rating&paged=2
```

Cada combinação é uma URL única e indexável — os mecanismos de busca rastreiam toda a matriz de filtros.

## Uso no frontend

### Inserção manual (página ou post)

Insira o shortcode em qualquer página:

```shortcode
[rentiva_vendor_directory]
```

Isso renderiza o padrão — 12 fornecedores por página, ordenação por avaliação decrescente, todas as seções da interface visíveis.

Exemplo configurado:

```shortcode
[rentiva_vendor_directory
    per_page="12"
    default_sort="rating"
    show_filter_bar="yes"
    show_breadcrumb="yes"
    show_pagination="yes"
    empty_message="Şu an aktif bayi bulunmuyor."]
```

### Bloco do Gutenberg

Adicione o bloco **MHM Vendor Directory** pelo insersor (categoria: Widgets). Os controles do Inspetor expõem todos os atributos do shortcode por meio dos painéis do Inspetor.

### Widget do Elementor

Adicione o widget **MHM Vendor Directory** pelo painel do Elementor (categoria: MHM Rentiva). Controles com paridade automática correspondem aos atributos do shortcode.

## Interface de filtros

A barra de filtros padrão é uma linha horizontal com quatro menus suspensos `<select>` + um botão de envio "Aplicar" (`<form method="get">`). Cada controle é um elemento HTML nativo — o formulário funciona sem JavaScript. A camada JS (quando ativada) adiciona um envio automático opcional no evento `change` como aprimoramento progressivo.

| Controle | Parâmetro de consulta | Opções |
| :--- | :--- | :--- |
| Cidade | `city` | Todas as cidades (sedes dos fornecedores ∪ locais de retirada dos veículos, sem repetição) |
| Selo | `badge` | Todos os fornecedores / Somente verificados / Somente novos |
| Avaliação mínima | `min_rating` | Todas as avaliações / 3+ estrelas / 4+ estrelas / 5 estrelas |
| Ordenação | `sort` | Mais bem avaliados (padrão) / Mais recentes / A → Z |

No celular (≤600px), a barra de filtros se reduz a dois botões ("Filtrar (N)" + "Ordenar") que abrem uma folha em tela cheia por meio de um elemento nativo `<details>` — ainda sem exigir JS.

### Ordenação padrão: avaliação decrescente com desempate pelos mais recentes

A avaliação decrescente é o padrão porque mostra primeiro os fornecedores mais fortes. Fornecedores sem avaliações (ou com avaliações idênticas) são desempatados por `user_registered` decrescente — contas mais novas aparecem acima de contas mais antigas com a mesma avaliação, para que um marketplace recente não pareça estagnado.

## O que o diretório mostra

Cada cartão mostra a foto do fornecedor, o nome, a cidade e o número de veículos, a etiqueta **Fornecedor verificado** ou **Novo fornecedor**, a avaliação com o número de avaliações e **Ver perfil →**. Abaixo da grade, uma nota explica o selo: *o selo "Fornecedor verificado" é concedido a empresas que são fornecedoras há pelo menos N dias, têm uma pontuação de confiança de pelo menos N e pelo menos N aluguéis concluídos; as demais são exibidas como "Novo fornecedor"* (padrões: 180 dias, 80 e 10; defina-os em **Configurações > Marketplace de fornecedores**). Um fornecedor precisa de um endereço de perfil público para ter link; um sem ele é exibido como um cartão simples. O fornecedor recebe esse endereço quando você aprova a solicitação dele.

## Paginação

Paginação clássica por número de página (botões de anterior e próxima e *Página 1 / 3*) — parâmetro de consulta `?paged=N`, sem AJAX. O padrão é 12 por página (4 colunas × 3 linhas no desktop, 2 × 6 no tablet, 1 × 12 no celular). O seletor `.current` é delimitado em `.mhm-vendor-directory-pagination` para impedir que regras `.current` do tema sequestrem o estilo (verificado em testes de regressão desde a [v4.38.1](/blog/rentiva-v4.38.1-release)).

## Referência de atributos

Todos os 9 atributos aceitam a forma canônica em snake_case (usada pelo shortcode) e um alias em camelCase (usado pelo bloco / widget).

| Atributo | Padrão | Tipo | Finalidade |
| :--- | :--- | :--- | :--- |
| `per_page` | `12` | int (1-50) | Cartões por página. Limitado ao intervalo. |
| `default_sort` | `rating` | enum | Ordenação padrão quando `?sort=` está ausente. Opções: `rating`, `newest`, `alpha`. |
| `show_filter_bar` | `yes` | bool | Renderiza a barra de filtros acima da grade. |
| `show_breadcrumb` | `yes` | bool | Renderiza o breadcrumb `Anasayfa › Bayiler` do plugin (desativado automaticamente quando um plugin de SEO está ativo — veja Schema/SEO abaixo). |
| `show_pagination` | `yes` | bool | Renderiza a navegação por número de página na parte inferior da grade. |
| `show_heading` | `no` | bool | Renderiza o próprio título **Fornecedores** da página com um botão **Torne-se um fornecedor** ao lado (o botão leva ao formulário de solicitação e é exibido apenas para visitantes que podem se candidatar). A página automática `/vendors/` o ativa. |
| `empty_message` | vazio | string | Substitui o texto "No vendors matched these criteria." (ramo vazio do resultado do filtro). |
| `class` | vazio | string | Classe(s) CSS extra(s) no wrapper. Vários tokens são aceitos; cada um é sanitizado individualmente. |
| `id` | vazio | string | id DOM no elemento wrapper. Sanitizado via `sanitize_html_class()`. |

## JSON-LD Schema.org `ItemList` + `BreadcrumbList`

O módulo emite dois blocos `<script type="application/ld+json">` em `<head>` para a página do diretório:

- **`ItemList`** — lista ordenada de URLs de perfis de fornecedores (somente a página renderizada, não o conjunto completo de resultados, para manter o payload limitado).
- **`BreadcrumbList`** — a trilha `Home › Vendors`, espelhando o breadcrumb visível.

A codificação JSON usa `JSON_HEX_TAG | JSON_UNESCAPED_UNICODE | JSON_UNESCAPED_SLASHES` — caracteres turcos preservados, injeções hostis de `</script>` codificadas em hexadecimal.

### Detecção de plugins de SEO — cede automaticamente

Tanto a emissão de JSON-LD quanto o breadcrumb visual ficam **inativos quando qualquer plugin de SEO importante está ativo**. O conjunto verificado:

- Yoast SEO (constante `WPSEO_VERSION` ou classe `WPSEO_Frontend`)
- Rank Math (constante `RANK_MATH_VERSION` ou classe `RankMath`)
- All in One SEO (constante `AIOSEO_VERSION` ou classe `AIOSEO\Plugin\AIOSEO`)
- SEOPress (constante `SEOPRESS_VERSION`)
- The SEO Framework (constante `THE_SEO_FRAMEWORK_VERSION`)
- SmartCrawl (constante `SMARTCRAWL_VERSION` ou classe `Smartcrawl_Init`)

O Google penaliza schema duplicado, e esses plugins têm interfaces de configuração mais completas que a nossa, então cedemos a eles. A verificação é executada tanto no retorno antecipado de `register()` (desde a [v4.38.1](/blog/rentiva-v4.38.1-release)) quanto em cada callback, como segunda camada defensiva (caso um plugin de SEO seja carregado depois que nossa conexão for executada).

O título da página (padrão: `Vendors — {site name}`) e a meta description (padrão: `Discover all our vendors. {N} vendors · {M} vehicles`) seguem a mesma verificação — são emitidos somente quando nenhum plugin de SEO está ativo. Substitua qualquer um dos padrões via filtro (veja Pontos de extensão para desenvolvedores).

## Estratégia de cache

Cada combinação única de filtro + ordenação + página é armazenada em cache em um transient com TTL de 30 minutos:

```
mhmrentiva_vendor_dir_{md5(query_args)}
```

A invalidação é um **subconjunto do invalidador do Perfil do fornecedor** — somente campos que afetam a listagem do diretório disparam uma limpeza:

- Alteração do user_meta `_mhmrentiva_vendor_status` (ativo ↔ suspenso)
- Alteração do user_meta `_mhmrentiva_vendor_city` (menu suspenso de filtro + conjunto de resultados por cidade)
- Alteração do user_meta `_mhmrentiva_vendor_reliability_score` (grupos do filtro de selo)
- `save_post_mhmrentiva_vehicle` (adicionar/remover veículo altera vehicle_count + conjunto de cidades)
- `mhmrentiva_vehicle_lifecycle_changed` (ativo/retirado/pausado afeta a inclusão)
- `transition_comment_status` (a aprovação de avaliação altera o agregado de avaliações)
- `profile_update` (a alteração do nome de exibição afeta o rótulo do cartão + ordenação alfabética)

Alterações de biografia e envios de avatar **deliberadamente não invalidam o cache** — os cartões do diretório não renderizam esses campos, então uma limpeza nesse caso seria trabalho desperdiçado. O cache fica à frente de um `DELETE` SQL com curinga de prefixo (uma única consulta remove todas as variantes em cache de uma só vez).

Quando o status do ciclo de vida não muda de fato, o invalidador não faz nada (paridade com o no-op de status de comentário desde a [v4.38.1](/blog/rentiva-v4.38.1-release)) — salvar novamente veículos sem transições de ciclo de vida não anula o cache.

## Pontos de extensão para desenvolvedores

### `mhmrentiva_vendor_directory_url_base`

Substitui o segmento base da URL. Útil para slugs personalizados do marketplace.

```php
add_filter('mhmrentiva_vendor_directory_url_base', function ($base) {
    return 'firmalar';
});
```

O observador de mudança de idioma detecta o novo valor e limpa as regras de reescrita automaticamente.

### `mhmrentiva_vendor_directory_per_page`

Substitui o limite por página fora do shortcode. Permite definir uma política para todo o site sem editar cada instância de bloco/widget.

```php
add_filter('mhmrentiva_vendor_directory_per_page', function () {
    return 24;
});
```

### `mhmrentiva_vendor_directory_empty_message`

Filtra o texto de "nenhum fornecedor encontrado". Dois contextos:

- Resultado do filtro vazio (o usuário filtrou até zero correspondências)
- Zero em todo o site (nenhum fornecedor ativo em lugar nenhum)

Substitua com base no contexto:

```php
add_filter('mhmrentiva_vendor_directory_empty_message', function ($message, $context) {
    if ($context === 'site_wide_zero') {
        return 'Henüz kayıtlı bayimiz yok. Yakında!';
    }
    return $message;
}, 10, 2);
```

### `mhmrentiva_vendor_directory_page_title`

Substitui o título da página (padrão: `Vendors — {site name}`). Retornado por `VendorDirectorySeo::build_title()`. Inativo quando um plugin de SEO está ativo.

### `mhmrentiva_vendor_directory_meta_description`

Substitui a meta description. O filtro recebe três argumentos — texto padrão, contagem de fornecedores, contagem de veículos — para que você possa criar um texto sensível ao contexto.

```php
add_filter('mhmrentiva_vendor_directory_meta_description',
    function (string $default, int $vendor_count, int $vehicle_count): string {
        return sprintf(
            'Antalya rent-a-car marketplace — %d aktif bayi, %d araç.',
            $vendor_count,
            $vehicle_count
        );
    },
    10,
    3
);
```

### `mhmrentiva_vendor_directory_seo_disable`

Chave global de desativação tanto do JSON-LD do schema quanto da emissão de título/descrição. Retorna `false` por padrão; defina como `true` para desativar completamente (normalmente porque seu tema trata os metadados do diretório à sua própria maneira).

```php
add_filter('mhmrentiva_vendor_directory_seo_disable', '__return_true');
```

## Bloqueio Pro em duas camadas

O Diretório de fornecedores é um **recurso exclusivo do Pro** — ele exige a flag `vendor_marketplace`. Usuários do Lite encontram dois bloqueios:

1. **Bloqueio no momento do despacho** — o handler `template_redirect` retorna um 404 do WordPress para requisições `/{base}/` quando `Mode::canUseVendorMarketplace()` é falso. O usuário vê a página 404 do tema.
2. **Bloqueio no momento da renderização** — o uso manual do shortcode por usuários do Lite (bloco / widget / shortcode em uma página) retorna uma string vazia. Sem modal de upgrade, sem log de erro, sem HTML renderizado pela metade.

Os convites para upgrade ficam em `/pricing` e no shortcode existente `[mhmrentiva_pricing_table]`.

## Estados vazios

| Estado | Renderização |
| :--- | :--- |
| Resultado do filtro vazio (existem fornecedores ativos, os filtros excluem todos eles) | "Bu kriterlere uyan bayi bulunamadı." + link "Filtreleri Temizle" que retorna para `/{base}/` |
| Zero em todo o site (nenhum fornecedor ativo em lugar nenhum) | "Henüz kayıtlı bayimiz yok. Yakında!" — substituível via filtro |
| Usuário do Lite | 404 do WordPress (bloqueio de despacho) ou string vazia (inserção manual) |

## Veja também

- [Notas da versão v4.38.0](/blog/rentiva-v4.38.0-release) — introdução original do recurso
- [Notas da versão v4.38.1](/blog/rentiva-v4.38.1-release) — paridade do ciclo de vida da contagem de veículos, correção de tipagem estrita da paginação, proteções de paridade de SEO/cache
- [Shortcode do perfil público do fornecedor](./vendor-profile) — a página de destino para a qual cada cartão do diretório aponta
- [Shortcode do formulário de solicitação de fornecedor](./vendor-apply) — o formulário de cadastro
- [Cadastro de fornecedores](/docs/vendor/onboarding) — como os fornecedores entram no diretório, para começar
