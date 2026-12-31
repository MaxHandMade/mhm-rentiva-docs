---
id: transfer-admin-panels
title: "Painéis administrativos de traslado (UI e dashboards)"
sidebar_label: "Painéis de traslado"
sidebar_position: 7
---

![Versão](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Atualizado](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Recurso Pro
Esta página documenta um recurso do complemento **MHM Rentiva Pro**. Ele não faz parte da edição
Lite gratuita no WordPress.org e exige o Pro instalado junto com o Lite, além de uma licença válida.
Veja [Edições — Lite vs Pro](/docs/) para a divisão completa ou adquira o Pro em [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Finalidade
Esta página descreve a arquitetura técnica e as regras de entrada de dados das interfaces administrativas que gerenciam as operações de traslado de veículos do MHM Rentiva (Aeroporto VIP, Intermunicipal etc.).
:::

# 🛣️ Painéis administrativos de traslado

O módulo de traslado funciona com uma estrutura de rede baseada em locais, diferente do aluguel de veículos padrão. A classe `TransferAdmin` controla a única tela em que essa rede é gerenciada: **MHM Rentiva > Locais**, com uma aba **Locais** e uma aba **Rotas**. Para a visão do proprietário do site, veja [Gerenciamento de locais](../../03-features-usage/locations.md) e [Rotas de traslado](../../03-features-usage/transfer-routes.md).

---

## 🏗️ Componentes da arquitetura

- **Página:** `TransferAdmin::PAGE` (`mhm-rentiva-transfer-locations`). A página PHP exibe apenas o título, o marcador de avisos e uma raiz React. A tela é o ponto de entrada React `transfer-places` (`src-react/admin/transfer-places`).
- **Abas:** A aba (`tab=routes`) e o filtro de local das rotas (`location=<id>`) ficam na URL, então recarregar a página, usar um favorito ou Voltar/Avançar leva você de volta ao mesmo lugar. `TransferAdmin::screen_url( $tab )` monta o endereço.
- **Dados:** A tela lê e grava por meio do controlador REST `Places\PlacesRestController`; veja [REST de locais](../../08-api/v1/locations-rest.md). As mesmas regras e o mesmo armazenamento sustentam as rotas REST e os antigos manipuladores de formulário: `Places\PlaceRules` (regras de entrada), `Places\PlaceStore` (salvar e excluir), `Places\PlaceUsage` (o que usa um registro), `Places\PlaceView` (o que a tela lê).
- **Endereço antigo:** A página `mhm-rentiva-transfer-routes` não está mais no menu. Ela continua registrada, e `TransferAdmin::redirect_old_routes_page()` a redireciona para a aba Rotas. Apenas a aba é mantida; um link antigo com `action=edit&id=` abre a aba simples.

---

## 📊 Cartões

Cada aba mostra três cartões acima da sua lista.

- **Aba Locais:** o número de locais (com a contagem dos abertos para aluguel e para traslados), o número de rotas e a reserva de traslado mais recente.
- **Aba Rotas:** o número de rotas (com a contagem das que estão em destaque), as rotas que têm veículos (com a contagem de veículos) e as rotas com preço por quilômetro (com a contagem das de preço fixo).

---

## Tipos de local

`TransferAdmin::get_location_types()` retorna os tipos integrados mais os personalizados de **Configurações de traslado** e os passa pelo filtro `mhmrentiva_location_types`:
- **airport**, **hotel**, **port**, **station**, **city_center**, **hospital**.

### Campos do formulário de local

| Campo | Tipo | Descrição |
|---|---|---|
| `name` | VARCHAR(255) | Nome do local |
| `city` | VARCHAR(100) | Cidade, escolhida na lista de cidades; os fornecedores veem apenas os locais da sua cidade |
| `type` | VARCHAR(50) | Uma das chaves de tipo acima |
| `priority` | INT | Ordem nas listas, menores primeiro |
| `allow_rental` | TINYINT | Aberto para buscas de aluguel de carros |
| `allow_transfer` | TINYINT | Aberto para buscas de traslado |

---

## Campos do formulário de rota e de preços

| Campo | Tipo | Descrição |
|---|---|---|
| `origin_id` | BIGINT | Local de partida (deve permitir traslados) |
| `destination_id` | BIGINT | Local de chegada (deve permitir traslados) |
| `distance_km` | FLOAT | Distância (km), maior que zero |
| `duration_min` | INT | Duração estimada (min), maior que zero |
| `pricing_method` | ENUM | `fixed` ou `calculated` (por quilômetro) |
| `base_price` | DECIMAL(10,2) | O preço, ou o preço por km. Obrigatório: um valor vazio é recusado |
| `min_price` | DECIMAL(10,2) | Menor preço do fornecedor (o menor preço total em uma rota por km) |
| `max_price` | DECIMAL(10,2) | Maior preço do fornecedor, 0 para nenhum |
| `is_featured` | TINYINT | Exibida primeiro na seção de rotas populares |

No marketplace de fornecedores, os fornecedores definem seus próprios preços dentro da faixa `min_price`/`max_price`.

### Regras em `PlaceRules`

- A partida e a chegada devem ser diferentes; uma segunda rota com a mesma partida e chegada é recusada (o caminho de volta é uma rota separada).
- `max_price` não pode ser menor que `min_price` nem, em uma rota de preço fixo, menor que `base_price`.
- Uma nova rota pode incluir `with_reverse`: a direção oposta é criada com a mesma distância, duração e preços. Ambas são validadas primeiro; se qualquer uma for recusada, nenhuma é gravada.

### Proteção contra exclusão

`PlaceStore::delete_location()` e `delete_route()` recusam com um erro 409 `in_use` enquanto algo estiver usando o registro. Um local é usado por uma extremidade de rota, pelo local de aluguel de um veículo (`_mhmrentiva_location_id`), pelos locais de traslado de um veículo (`_mhmrentiva_transfer_locations`), por um local de fornecedor (`_mhmrentiva_vendor_location_id`), por uma reserva de traslado de qualquer data (`_mhmrentiva_transfer_origin_id` / `_destination_id`) ou pela configuração `mhmrentiva_default_rental_location`. Uma rota é usada por todos os veículos que a listam (`_mhmrentiva_transfer_routes`) ou que definem preço para ela (`_mhmrentiva_transfer_route_prices`). A tela desativa **Excluir** com base nessas mesmas contagens.

---

## Meta box de veículo do fornecedor (`VehicleTransferMetaBox.php`)

Ao editar o veículo de um fornecedor no painel administrativo, `VehicleTransferMetaBox` exibe as informações de cidade do fornecedor. Isso permite que o administrador veja a quais rotas de qual cidade o fornecedor tem acesso.

---

## Salvamento de dados e segurança

As rotas REST da tela exigem `manage_options` e um nonce REST. Os antigos manipuladores `admin_post` continuam registrados por mais uma versão, para formulários salvos nos favoritos e externos; eles mantêm suas verificações de capacidade e de nonce e chamam o mesmo `PlaceStore`:

```php
add_action('admin_post_mhmrentiva_save_route', array(self::class, 'handle_save_route'));
add_action('admin_post_mhmrentiva_delete_route', array(self::class, 'handle_delete_route'));
```

Salvar ou excluir um local limpa o cache `LocationProvider`, e uma alteração de rota limpa o cache `TransferRouteProvider`.

---

## 📦 Compatibilidade retroativa do banco de dados (DB Fallback)

As tabelas de traslado funcionam com o prefixo moderno `rentiva_`. `PlaceTables` também detecta tabelas legadas `mhm_rentiva_transfer_*` de sites mais antigos e usa o nome atual quando ambas existem.

## Resumo da seção
- A administração de traslados é uma única tela React com uma aba **Locais** e uma aba **Rotas**.
- A tela se comunica com `Places\PlacesRestController`; as regras ficam em `PlaceRules` e `PlaceStore`.
- Um registro em uso não pode ser excluído, nem na tela nem no servidor.
- Os campos **min_price/max_price** definem a faixa de preço do fornecedor.
- `VehicleTransferMetaBox` mostra as informações de cidade ao editar um veículo de fornecedor.

## Registro de alterações
| Data | Versão | Nota |
|---|---|---|
| 01.12.2026 | Pro 6.7.0 | Locais e Rotas de traslado passaram a ser uma única tela React com duas abas sobre rotas REST; proteção contra exclusão e regras de rota adicionadas; a antiga página Rotas de traslado redireciona para a aba Rotas. |
| 23.04.2026 | 4.27.2 | Tradução para o inglês adicionada. |
| 27.03.2026 | 4.23.0 | Campo de cidade adicionado ao formulário de local, campo max_price adicionado ao formulário de rota, informações de cidade do fornecedor adicionadas ao VehicleTransferMetaBox. |
| 19.03.2026 | 4.21.2 | Página atualizada para refletir os cartões de estatísticas do TransferAdmin e a estrutura moderna de locais. |
