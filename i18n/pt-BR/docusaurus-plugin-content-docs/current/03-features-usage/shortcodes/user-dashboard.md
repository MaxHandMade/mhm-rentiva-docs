---
title: "Painel da conta principal (descontinuado)"
description: "O shortcode, o bloco e o widget do Elementor do painel do cliente foram descontinuados no MHM Rentiva 6.2.0; os clientes usam a página Minha conta."
sidebar_position: 13
---
![Versão](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Documentação](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Atualizado](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::warning Descontinuado na 6.2.0
O painel do cliente separado foi descontinuado. A página inicial do cliente é a página **Minha conta** (a página de conta do WooCommerce), onde reservas, favoritos e pagamentos são listados. Remova `[rentiva_user_dashboard]`, o bloco correspondente ou o widget do Elementor das suas páginas.
:::

# 🚗 Painel da conta principal (descontinuado)

## Conteúdo
- O que o shortcode mostra agora
- Para onde os clientes vão em vez disso
- Notas para desenvolvedores

## O que o shortcode mostra agora

O shortcode continua registrado, então uma página que o contenha não quebra:

```shortcode
[rentiva_user_dashboard]
```

Desde o MHM Rentiva 6.2.0, o shortcode, o bloco **Master Account Dashboard** e o widget do Elementor não exibem mais um painel:

| Quem visualiza a página | O que vê |
| :--- | :--- |
| Cliente conectado | Uma linha informando que a conta mudou de lugar e um link **Ir para minha conta** para a página Minha conta. |
| Visitante (não conectado) | A mesma linha e o mesmo link **Ir para minha conta** que um cliente. |
| Administrador | A mesma linha e o mesmo link, além de um aviso de que este painel está obsoleto e deve ser removido da página. Apenas administradores veem o aviso. |

- O bloco e o widget do Elementor ficam ocultos nos editores, portanto não podem mais ser adicionados a novas páginas.
- **MHM Rentiva > Páginas de shortcode** não oferece mais a criação desta página.
- Em uma página com o slug `panel`, visitantes e usuários conectados que não são administradores são redirecionados para Minha conta; os administradores ainda podem abri-la.
- O shortcode não aceita parâmetros.
- **Visitantes que não estão conectados** agora veem a mesma linha "Sua conta mudou de lugar" e o mesmo link **Ir para minha conta** que os clientes (antes eles viam uma página vazia). Somente a própria página `/panel/` do plugin redireciona o visitante: ela o leva para a página Minha conta, onde fica o formulário de login.

## Para onde os clientes vão em vez disso

Use a página **Minha conta**. Suas seções estão documentadas aqui:

- [Minhas reservas](./my-bookings)
- [Meus favoritos](./my-favorites)
- [Histórico de pagamentos](./payment-history)

## Notas para desenvolvedores

- **Estrutura HTML:** O aviso fica dentro de `.mhm-rentiva-retired-dashboard`; o aviso do administrador é `.mhm-rentiva-retired-dashboard__admin`.
- **Filtro:** `mhmrentiva_retired_dashboard_notice` filtra a marcação exibida (`$html`, `$role` = `customer` ou `admin`).
- **Removidos na 6.2.0:** as classes do painel do cliente (`CustomerDashboard`, `DashboardConfig`, `DashboardContext`, `DashboardDataProvider`, `DashboardNavigation`) e os hooks `mhmrentiva_dashboard_*`. Veja a [publicação de lançamento da 6.2.0](/blog/rentiva-v6.2.0-release).

## Registro de alterações
| Data | Versão | Nota |
|---|---|---|
| 18.11.2026 | 6.4.0 | Os visitantes agora veem a linha "a conta mudou de lugar" em vez de uma página em branco. |
| 11.10.2026 | 6.2.0 | Página reescrita: o painel do cliente foi descontinuado; os clientes usam Minha conta. |
| 23.04.2026 | 4.27.2 | Tradução para o inglês adicionada. |
| 19.03.2026 | 4.21.0-docs | Página organizada em ordem alfabética e espaço reservado para imagem adicionado. |
