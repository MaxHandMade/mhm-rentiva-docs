---
title: "Lista de reservas do fornecedor"
description: "Guia de uso e referência técnica do shortcode da caixa de entrada de reservas do lado do fornecedor — lista todas as reservas feitas nos veículos do fornecedor atual."
sidebar_position: 28
---
![Versão](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Atualizado](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Recurso Pro
Esta página documenta um recurso do complemento **MHM Rentiva Pro**. Ele não faz parte da edição gratuita
Lite no WordPress.org e requer o Pro instalado junto com o Lite, além de uma licença válida.
Consulte [Edições — Lite vs Pro](/docs/) para ver a divisão completa ou adquira o Pro em [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Finalidade
Esta página documenta o shortcode `[rentiva_vendor_bookings]` — a caixa de entrada do lado do fornecedor que lista todas as reservas que os clientes fizeram nos veículos do fornecedor atual. Não se destina a páginas públicas; o painel do fornecedor tem sua própria aba de reservas.
:::

# 📥 Reservas do fornecedor (caixa de entrada do painel do fornecedor)

## Conteúdo
- O que é este shortcode
- Autenticação e restrição por função
- Uso no frontend
- Referência de atributos
- Estados vazios
- Onde isso se encaixa no painel do fornecedor

## O que é este shortcode

`[rentiva_vendor_bookings]` é um **widget de painel exclusivo para fornecedores**. O usuário conectado atual precisa ter a função `rentiva_vendor`; caso contrário, o shortcode retorna uma string vazia. A saída é uma lista de posts `mhmrentiva_booking` cujo `post_author` do veículo correspondente coincide com o usuário atual — em outras palavras, todas as reservas que um cliente fez em um carro que pertence a este fornecedor.

Esta **não** é a lista "minhas reservas" do lado do cliente (para isso existe o `[rentiva_my_bookings]`). O "minhas reservas" do cliente lê as reservas que o **usuário atual fez**; as reservas do fornecedor leem as reservas cujo inventário **pertence ao usuário atual**. Os dois são shortcodes separados de propósito, porque as consultas do lado do fornecedor também precisam exibir a identidade do cliente, enquanto as consultas do lado do cliente exibem o veículo e o fornecedor.

O painel do fornecedor não o utiliza mais (veja abaixo). Autores que criam uma página personalizada para fornecedores podem inserir este shortcode em uma página restrita ao Pro, conforme necessário.

## Autenticação e restrição por função

Duas camadas protegem a saída:

1. **Autenticação obrigatória.** `requires_auth = true` no registro — visitantes não conectados veem um aviso de "erro de autenticação" por meio do filtro `mhmrentiva_shortcode_auth_error` (padrão: "Acesse sua conta para ver este conteúdo.").
2. **Função obrigatória.** O handler é encerrado com `error => 'not_vendor'` quando o usuário atual não tem a função `rentiva_vendor`. O template não renderiza nada nesse caso.

A restrição Pro é **herdada da página** — um posicionamento típico é uma página para fornecedores, que requer o recurso Pro `vendor_marketplace`. Fornecedores do Lite nem sequer têm acesso à página do painel.

## Uso no frontend

```shortcode
[rentiva_vendor_bookings]
```

O shortcode lê apenas um atributo, `limit`:

```shortcode
[rentiva_vendor_bookings limit="10"]
```

O caminho da consulta:

1. Buscar todos os IDs de `mhmrentiva_vehicle` pertencentes ao fornecedor atual (`post_author = $user_id`, `post_status` em `[publish, pending]`).
2. Executar uma consulta `mhmrentiva_booking` que faz junção com esses IDs de veículos por meio do meta `_mhmrentiva_vehicle_id`.
3. Renderizar a lista resultante com a identidade do cliente, o veículo, as datas e o status.

A paginação é feita no servidor e lê `?paged=N` da requisição.

## Referência de atributos

| Atributo | Padrão | Tipo | Finalidade |
| :--- | :--- | :--- | :--- |
| `limit` | `10` | int | Número de reservas a renderizar por página. |

## Estados vazios

| Estado | Renderização |
| :--- | :--- |
| Fornecedor sem nenhum veículo próprio | Lista vazia com a dica "ainda não há inventário" |
| Fornecedor com veículos, mas sem nenhuma reserva | Lista vazia com a dica "ainda não há reservas" |
| Usuário que não é fornecedor | String vazia (silenciosa) |
| Usuário desconectado | Aviso de erro de autenticação (filtrado via `mhmrentiva_shortcode_auth_error`) |

## Onde isso se encaixa no painel do fornecedor

O painel do fornecedor não monta mais sua aba **Reservas** a partir deste shortcode: o painel tem sua própria aba de reservas (Todas, Próximas, Passadas, Canceladas e uma página de **Detalhes** para cada reserva), descrita em [Gerenciamento de fornecedores](/docs/vendor/vendor-management#vendor-panel). `[rentiva_vendor_bookings]` continua disponível como uma lista simples para uma página personalizada destinada a fornecedores conectados.

O equivalente do lado do cliente é o `[rentiva_my_bookings]` ([referência](./my-bookings)) — aquele consulta o meta `_mhmrentiva_customer_user_id`, este consulta o autor do veículo.

## Veja também

- [Shortcode do extrato do fornecedor](./vendor-ledger) — lista de transações financeiras do fornecedor
- [Formulário de candidatura de fornecedor](./vendor-apply) — integração
- [Perfil público do fornecedor](./vendor-profile) — a página pública de confiança
- [Shortcode "minhas reservas" do cliente](./my-bookings) — a contraparte do lado do cliente (caminho de consulta diferente)
- [Cadastro de fornecedores](/docs/vendor/onboarding) — guia operacional
