---
title: "Perfil público do fornecedor"
description: "Guia de uso e referência técnica do módulo Perfil Público do Fornecedor — shortcode, bloco do Gutenberg e widget do Elementor."
sidebar_position: 26
---
![Versão](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Atualizado](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Recurso Pro
Esta página documenta um recurso do complemento **MHM Rentiva Pro**. Ele não faz parte da edição gratuita
Lite no WordPress.org e exige o Pro instalado junto com o Lite, além de uma licença válida.
Consulte [Edições — Lite vs Pro](/docs/) para ver a divisão completa ou adquira o Pro em [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Objetivo
Esta página documenta o módulo Perfil Público do Fornecedor — a página de confiança pública em que os clientes chegam antes de fazer uma reserva com um fornecedor. Abrange o uso operacional, a referência completa de atributos, o comportamento de schema/SEO e os pontos de extensão para desenvolvedores.

Introduzido na [v4.37.0](/blog/rentiva-v4.37.0-release); conexão do filtro do selo + fallback dos metadados de avaliação adicionados na [v4.37.1](/blog/rentiva-v4.37.1-release); refinamentos de UX (avatar, miniaturas dos veículos, detecção de SEO, breakpoint mobile) na [v4.37.2](/blog/rentiva-v4.37.2-release); correção de colisão na edição do slug pelo administrador na [v4.38.1](/blog/rentiva-v4.38.1-release).
:::

# 👤 Perfil público do fornecedor

## Conteúdo
- O que é este módulo
- Estrutura de URL (`/vendor/{slug}/` EN, `/bayi/{slug}/` TR)
- Fluxo de trabalho do administrador — slug, avatar, elegibilidade ao selo
- Uso no front-end (shortcode / bloco do Gutenberg / widget do Elementor)
- Referência de atributos (12 atributos)
- JSON-LD Schema.org `LocalBusiness` + detecção de plugin de SEO
- Pontos de extensão para desenvolvedores (6 hooks de filtro)
- Comportamento no Lite vs Pro
- Estados vazios

O módulo Perfil Público do Fornecedor oferece a cada fornecedor aprovado uma página de confiança dedicada, em um URL limpo e fácil de compartilhar. Os visitantes podem conferir a identidade do fornecedor, o status do selo, um resumo da frota, as avaliações recentes e a localização antes de reservar — eliminando a lacuna de confiança entre "vejo um veículo de que gosto" e "estou disposto a enviar meus dados para essa pessoa".

## O que é este módulo

Uma **superfície de conversão para o marketplace**, não um painel administrativo. O formulário de cadastro de fornecedor (`[rentiva_vendor_apply]`) cuida da integração; a página Painel do Fornecedor (MHM Rentiva Pro 6.2.0+) cuida das operações. O Perfil Público do Fornecedor é a visualização pública, somente leitura, que o cliente vê ao clicar em "ver fornecedor" no card de um veículo ou ao chegar por uma busca/compartilhamento.

Três superfícies de renderização compartilham um único renderizador canônico (contrato de Paridade de Renderização):

| Superfície | Identificador |
| :--- | :--- |
| Shortcode | `[rentiva_vendor_profile]` |
| Bloco do Gutenberg | `mhm-rentiva/vendor-profile` (intitulado "MHM Vendor Profile") |
| Widget do Elementor | `mhmrentiva_vendor_profile` (intitulado "MHM Vendor Profile") |

O bloco e o widget delegam ao shortcode via `do_shortcode()`. O que o shortcode renderizar, o bloco e o widget renderizam de forma idêntica — sem caminho de código duplicado.

Além da inserção manual, o módulo registra uma **regra de reescrita** que exibe automaticamente um wrapper de página inteira em `/{base}/{slug}/`. Assim que um fornecedor tiver um slug atribuído (manual ou gerado automaticamente), a página fica acessível sem que você precise criar uma página do WordPress para ela.

## Estrutura de URL

O segmento base é traduzível:

| Localidade | URL |
| :--- | :--- |
| EN (padrão) | `/vendor/{slug}/` |
| TR | `/bayi/{slug}/` (tradução `.po` de `_x('vendor', 'URL slug', ...)`) |
| Personalizado | Substitua com o filtro `mhmrentiva_vendor_profile_url_base` |

O slug é sempre ASCII (latino) — `sanitize_title(remove_accents($display_name))`. Os diacríticos do turco no nome de exibição (por exemplo, "Akif Ötömötiv Şirketi") são convertidos para ASCII (`akif-otomotiv-sirketi`), para que o URL seja seguro em qualquer navegador, cliente de e-mail e destino de compartilhamento legado.

Alterações de slug geram um **redirecionamento 301** permanente a partir do URL antigo — o slug anterior é adicionado a um metadado de histórico limitado a 10 entradas, e `VendorProfileRewrite::handle_request()` identifica os slugs antigos e redireciona para o atual.

## Fluxo de trabalho do administrador

### 1. Slug e avatar — perfil de usuário do fornecedor

Acesse **Usuários → Editar usuário** para o fornecedor. Três novos campos aparecem em "Configurações de fornecedor do MHM Rentiva":

- **Filial/local padrão** — operacional, sem relação com o perfil público.
- **Avatar do fornecedor** — envio personalizado pela biblioteca de mídia do WP. Quando vazio, o perfil público recorre ao Gravatar (correspondente ao e-mail) e, por fim, a um avatar SVG determinístico com as iniciais derivadas do nome de exibição (armazenado como arquivo em `uploads/mhm-rentiva-avatars/`; se não for possível gravar nos uploads, é usado o avatar padrão do WordPress) (assim, cada fornecedor recebe uma arte de identidade distinta, independente do tema e sem o "mystery man").
- **Slug do URL do perfil público** — defina manualmente ou deixe em branco para geração automática a partir do nome de exibição. Alterá-lo cria automaticamente um redirecionamento 301 a partir do URL antigo.

O salvamento é direcionado por `VendorSlugManager::change_slug()` (desde a [v4.38.1](/blog/rentiva-v4.38.1-release)), de modo que sufixos de colisão (`-2`, `-3`, ...) são aplicados automaticamente quando dois fornecedores enviam o mesmo slug bruto.

### 2. Elegibilidade ao selo — automatizada

O selo "✓ Fornecedor verificado" é totalmente baseado em limites. Um fornecedor é verificado quando **as três** condições são atendidas:

| Limite | Padrão | Chave da configuração |
| :--- | :--- | :--- |
| Idade da conta (dias desde a aprovação) | 180 | `vendor_badge_min_age_days` |
| Pontuação de confiabilidade (0-100) | 80 | `vendor_badge_min_score` |
| Reservas concluídas (total) | 10 | `vendor_badge_min_completed_bookings` |

Ajuste-os em **MHM Rentiva → Configurações → Marketplace de fornecedores** (ou substitua por fornecedor com o filtro `mhmrentiva_vendor_badge_eligibility`; consulte Pontos de extensão para desenvolvedores).

Fornecedores que ainda não atingiram os três limites recebem a etiqueta "Yeni Bayi" — um enquadramento positivo para contas novas, sem sinal negativo em nenhuma direção.

### 3. Bio, cidade — copiadas da integração

A seção "Sobre" lê de `_mhmrentiva_vendor_bio` (coletado durante a integração). A linha do hero "📍 Cidade · Membro AAAA" lê de `_mhmrentiva_vendor_city` e `_mhmrentiva_vendor_approved_at`. Os fornecedores podem atualizar ambos pelo painel a qualquer momento — as alterações invalidam automaticamente o cache transient de 1 hora.

## Uso no front-end

### Inserção manual (página ou post)

Na maioria das instalações, a regra de reescrita faz o trabalho: o slug do fornecedor é suficiente, e nenhuma página precisa ser criada. Mas você também pode inserir o shortcode em qualquer lugar:

```shortcode
[rentiva_vendor_profile slug="akif-otomotiv"]
```

Exemplo configurado:

```shortcode
[rentiva_vendor_profile
    slug="akif-otomotiv"
    show_badge="yes"
    show_about="yes"
    show_vehicles="yes"
    max_vehicles="6"
    vehicle_sort="rating-newest"
    show_reviews="yes"
    max_reviews="10"
    show_location="no"]
```

Quando `slug` está vazio E a página é roteada pela regra de reescrita, o slug é lido automaticamente da query var `mhmrentiva_vendor_slug`.

### Bloco do Gutenberg

Adicione o bloco **MHM Vendor Profile** pelo insersor (categoria: Widgets). Os controles do Inspector expõem todos os atributos do shortcode por meio de painéis do Inspector.

### Widget do Elementor

Adicione o widget **MHM Vendor Profile** pelo painel do Elementor (categoria: MHM Rentiva). Os controles de paridade automática correspondem aos atributos do shortcode; os controles padrão de estilo do wrapper do Elementor (margem, preenchimento, cor, tipografia) envolvem o HTML renderizado.

## Referência de atributos

Os 12 atributos aceitam a forma canônica em snake_case (usada pelo shortcode) e um alias em camelCase (usado pelo bloco / widget). O CAM (Canonical Attribute Mapper) do plugin normaliza ambos para a mesma forma interna.

| Atributo | Padrão | Tipo | Finalidade |
| :--- | :--- | :--- | :--- |
| `slug` | vazio | string | Slug do fornecedor. Vazio + página roteada pela reescrita lê da query var. |
| `show_badge` | `yes` | bool | Mostra a etiqueta "✓ Fornecedor verificado" / "Yeni Bayi" no hero. |
| `show_rating` | `yes` | bool | Mostra a barra de avaliação agregada (★★★★½ 4.6) e o número de avaliações no hero. |
| `show_about` | `yes` | bool | Renderiza a seção Sobre (oculta se `_mhmrentiva_vendor_bio` estiver vazio). |
| `show_vehicles` | `yes` | bool | Renderiza a seção de grade de veículos ativos. |
| `max_vehicles` | `6` | int (1-50) | Número máximo de cards de veículos renderizados. Limitado ao intervalo. |
| `vehicle_sort` | `rating-newest` | enum | Ordem de classificação da grade de veículos. Atualmente um único modo (avaliação DESC, depois `post_date` DESC). |
| `show_reviews` | `yes` | bool | Renderiza a seção de avaliações recentes. |
| `max_reviews` | `10` | int (1-50) | Número máximo de avaliações renderizadas. Cada avaliação tem um link para o veículo de origem. |
| `show_location` | `yes` | bool | Renderiza a seção dedicada de Localização (a cidade). |
| `empty_vehicles_message` | vazio | string | Substitui o texto "No momento, este fornecedor não está anunciando nenhum veículo.". |
| `empty_reviews_message` | vazio | string | Substitui o texto "Nenhuma avaliação ainda.". |
| `class` | vazio | string | Classe(s) CSS extra(s) no wrapper. Aceita vários tokens; cada um é sanitizado individualmente. |

### Contrato de privacidade

As seguintes chaves de user_meta **nunca** são renderizadas no perfil público, mesmo com combinações extremas de atributos:

- `_mhmrentiva_vendor_phone` — coletado na integração do fornecedor, mantido apenas para administradores (contra coleta automatizada para spam).
- `_mhmrentiva_vendor_iban` — financeiro.
- `_mhmrentiva_vendor_account_holder` — financeiro.
- `_mhmrentiva_vendor_tax_number` — financeiro.

A classe `VendorProfileProvider` permite exatamente os campos que alimentam o array de renderização; campos sensíveis não são lidos. O docblock do filtro `mhmrentiva_vendor_profile_data` alerta que injetar valores sensíveis por esse filtro os vazaria para o transient de 1 hora — mantenha os callbacks do filtro somente leitura.

## JSON-LD Schema.org `LocalBusiness` + detecção de plugin de SEO

O módulo emite um bloco `<script type="application/ld+json">` com um schema `LocalBusiness` em `<head>` para cada página de perfil de fornecedor ativo. Campos preenchidos:

- `@type: LocalBusiness`
- `name` (nome de exibição, codificado em hexadecimal contra injeção de `</script>` — flag JSON_HEX_TAG)
- `url` (URL canônico do perfil)
- `address.addressLocality` (cidade do fornecedor, quando definida)
- `aggregateRating` (média ponderada no nível do fornecedor + número de avaliações, quando existe ≥1 avaliação)
- `image` (o avatar do fornecedor, quando definido, como endereço de arquivo; nunca um endereço `data:`)

A codificação JSON usa `JSON_HEX_TAG | JSON_UNESCAPED_UNICODE | JSON_UNESCAPED_SLASHES` — caracteres turcos preservados (`Ö` literal), injeções hostis de `</script>` codificadas em hexadecimal.

O título da página (`{vendor name} — {site name}`) e a meta description (bio do fornecedor, cortada em 155 caracteres no limite de uma palavra) são emitidos **somente quando nenhum plugin de SEO está ativo**. A detecção abrange Yoast SEO, Rank Math, AIOSEO, SEOPress, The SEO Framework e SmartCrawl; se algum deles estiver ativo, nossa emissão de título/descrição fica inativa (o Google proíbe metadados duplicados, e esses plugins têm interfaces de configuração mais completas).

A saída JSON-LD Schema.org também cede ao filtro de tag canônica do plugin de SEO via `wpseo_canonical` (Yoast) e `rank_math/frontend/canonical` (Rank Math) com prioridade `PHP_INT_MAX - 10`, para que o URL canônico permaneça consistente.

## O que o perfil mostra (6.7.0)

- **Hero:** foto, nome, etiqueta (**Fornecedor verificado** / **Novo fornecedor**), avaliação, cidade, *Membro desde (ano)*, **Ver veículos** e, com mensagens licenciadas, **Fazer uma pergunta**. A pergunta vai para o fornecedor e permanece neste site (ou vai para a equipe do site, com o nome do fornecedor adicionado, quando as perguntas de clientes estão direcionadas ao site em **Configurações > Mensagens**). Saiba mais em [Mensagens](../messages.md).
- **Veículos (N):** todos os veículos ativos do fornecedor, incluindo os que ainda ninguém avaliou. Os primeiros `max_vehicles` são exibidos; **Mostrar mais veículos (N)** adiciona 24 a cada vez.
- **Avaliações recentes:** o nome de quem avaliou é encurtado para o primeiro nome e uma inicial, como na página do veículo.
- **Localização:** a cidade (a seção vem ativada por padrão).
- Telefone, IBAN e dados fiscais nunca são exibidos. O fornecedor altera a foto, o endereço público, a cidade e o texto Sobre em **Meu perfil** no painel do fornecedor; consulte [Gerenciamento de fornecedores](/docs/vendor/vendor-management#vendor-panel).

## Pontos de extensão para desenvolvedores

### `mhmrentiva_vendor_profile_url_base`

Substitui o segmento base do URL. Útil quando você quer um slug personalizado como `/dealers/` ou `/firmalar/`, independentemente da localidade.

```php
add_filter('mhmrentiva_vendor_profile_url_base', function ($base) {
    return 'firmalar';
});
```

O monitor de mudança de localidade detectará o novo valor e atualizará as regras de reescrita automaticamente.

### `mhmrentiva_vendor_profile_data`

Filtra o array completo de dados de renderização (identidade, estado do selo, lista de veículos, agregado de avaliações, dados do schema) antes de o template ser executado. Use-o para injetar campos extras que um template parcial personalizado lê, ou para ocultar campos por página.

```php
add_filter('mhmrentiva_vendor_profile_data', function (array $data) {
    $data['custom_extra_text'] = 'Member of Antalya Tourism Association';
    return $data;
});
```

**Somente leitura por convenção.** Injetar valores sensíveis aqui os vazaria para o cache transient de 1 hora.

### `mhmrentiva_vendor_badge_eligibility`

Substitui o resultado do selo por fornecedor. Uso típico: ignorar os limites para fornecedores "em destaque" ou revogar temporariamente o selo de um fornecedor sob análise.

```php
add_filter('mhmrentiva_vendor_badge_eligibility', function (bool $eligible, int $vendor_id, array $context) {
    if (in_array($vendor_id, get_option('featured_vendor_ids', []), true)) {
        return true;
    }
    return $eligible;
}, 10, 3);
```

`$context` contém `age_days`, `score`, `completed_bookings`.

### `mhmrentiva_vendor_completed_bookings_count`

Substitui a contagem total de reservas concluídas usada por `VendorBadgeEligibility`. O callback padrão delega a `ReliabilityScoreCalculator::count_completed_bookings()`. Substitua-o para uma estratégia de contagem personalizada (por exemplo, contar apenas determinadas categorias de produto).

### `mhmrentiva_vendor_profile_view_all_url`

Filtra o destino do link "Ver todos os veículos →" na seção de veículos. Quando vazio, o link fica oculto — útil para instalações que ainda não têm uma página de resultados de busca.

### `mhmrentiva_vendor_profile_seo_disable`

Interruptor global para a emissão do título + meta description. Retorna `false` por padrão; defina como `true` para desativar por completo (normalmente porque seu tema trata os metadados do fornecedor à sua própria maneira).

```php
add_filter('mhmrentiva_vendor_profile_seo_disable', '__return_true');
```

## Comportamento no Lite vs Pro

O Perfil Público do Fornecedor é um **recurso exclusivo do Pro** — ele exige a flag `vendor_marketplace`. Usuários do Lite veem:

- A regra de reescrita é registrada, mas `template_redirect` retorna um 404 no Lite (`Mode::canUseVendorMarketplace()` retorna false).
- O uso manual do shortcode em uma página retorna uma string vazia.
- O bloco e o widget do Elementor não renderizam nada (delegam ao shortcode).

Os avisos de upgrade ficam em `/pricing` e no shortcode existente `[mhmrentiva_pricing_table]`.

## Estados vazios

| Estado | Renderização |
| :--- | :--- |
| Fornecedor não encontrado / suspenso / sem slug | 404 do WordPress (cabeçalho de status 404, template 404 do tema) |
| 0 veículos ativos | "No momento, este fornecedor não está anunciando nenhum veículo." (substituível via `empty_vehicles_message`) |
| 0 avaliações | "Nenhuma avaliação ainda." (substituível via `empty_reviews_message`) |
| 0 veículos + 0 avaliações (novo fornecedor) | Os dois estados vazios são renderizados. O hero continua sendo exibido. A etiqueta "Yeni Bayi" adiciona contexto. |

## Veja também

- [Notas de versão da v4.37.0](/blog/rentiva-v4.37.0-release) — introdução original do recurso
- [Notas de versão da v4.37.1](/blog/rentiva-v4.37.1-release) — hotfix da conexão do selo + fallback dos metadados de avaliação
- [Notas de versão da v4.37.2](/blog/rentiva-v4.37.2-release) — refinamentos de UX (avatar, miniaturas dos veículos, detecção de SEO, breakpoint mobile)
- [Notas de versão da v4.38.1](/blog/rentiva-v4.38.1-release) — correção de colisão na edição do slug pelo administrador
- [Shortcode do diretório de fornecedores](./vendor-directory) — a página de catálogo que lista todos os fornecedores ativos
- [Shortcode do formulário de cadastro de fornecedor](./vendor-apply) — o formulário de integração
- [Cadastro de fornecedores](/docs/vendor/onboarding) — guia operacional para aprovação de fornecedores
