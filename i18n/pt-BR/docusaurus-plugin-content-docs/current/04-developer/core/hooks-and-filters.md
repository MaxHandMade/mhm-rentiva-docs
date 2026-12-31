---
id: hooks-and-filters
title: "Hooks e filtros"
sidebar_label: "Hooks e filtros"
sidebar_position: 6
---

![Versão](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Atualizado](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Objetivo
Esta página lista os pontos de extensão do MHM Rentiva (Lite) que desenvolvedores de complementos e de temas usam nas telas voltadas ao cliente, nos e-mails e no fluxo de pagamento restante. Eles estão disponíveis a partir da versão 6.5.0; os hooks de documentos de reserva, de retenção e de pagamento marcados abaixo com "Desde 6.6.0" são novos no MHM Rentiva 6.6.0.
:::

---

## 🧩 Actions

### `mhmrentiva_vehicle_booking_box_after`

Disparada no final da caixa de reserva da página do veículo, abaixo das garantias.

```php
do_action( 'mhmrentiva_vehicle_booking_box_after', int $vehicle_id );
```

Imprima seu próprio bloco (por exemplo, um link "Pergunte ao proprietário"). `$vehicle_id` é o ID do post do veículo.

### `mhmrentiva_booking_detail_notice`

Disparada acima da seção do veículo no detalhe da reserva em Minha conta. Um listener imprime um bloco de aviso completo (com seu próprio wrapper e marcação) ou nada. A saída é coletada primeiro, e o aviso só ganha sua própria linha quando algo foi impresso; assim, uma página à qual ninguém adiciona nada mantém seu layout.

```php
do_action( 'mhmrentiva_booking_detail_notice', int $booking_id );
```

O que é impresso é filtrado com `wp_kses()` de acordo com a lista retornada pelo filtro `mhmrentiva_booking_detail_notice_allowed_html` abaixo.

### `mhmrentiva_booking_detail_rows`

Disparada após as linhas de retirada e devolução do detalhe da reserva, dentro da lista de linhas. Um listener imprime linhas completas.

```php
do_action( 'mhmrentiva_booking_detail_rows', int $booking_id );
// Each row: <div><dt>Label</dt><dd>Value</dd></div>
```

### `mhmrentiva_legal_doc_sealed`

Desde 6.6.0. Disparada depois que um documento legal (um contrato de aluguel, um registro de entrega ou de devolução) foi selado em uma reserva.

```php
do_action( 'mhmrentiva_legal_doc_sealed', int $booking_id, array $doc );
```

`$doc` é o envelope selado.

### `mhmrentiva_agreement_frozen`

Desde 6.6.0. Disparada depois que o contrato aceito pelo locatário foi selado em uma reserva.

```php
do_action( 'mhmrentiva_agreement_frozen', int $booking_id, array $doc );
```

`$doc` é o envelope `rental_agreement` selado.

### `mhmrentiva_handover_sealed`

Desde 6.6.0. Disparada depois que um registro de entrega ou de devolução foi selado, antes de ser entregue ao locatário.

```php
do_action( 'mhmrentiva_handover_sealed', int $booking_id, string $type, array $doc );
```

`$type` é `'handover_pickup'` ou `'handover_return'`; `$doc` é o envelope selado.

### `mhmrentiva_handover_delivered`

Desde 6.6.0. Disparada depois que o envio de um registro de entrega ou de devolução foi registrado.

```php
do_action( 'mhmrentiva_handover_delivered', int $booking_id, string $type, array $row );
```

`$row` é o envio: `method`, `at`, `to`, `delivered_to_renter`, `test_mode`, `mail_ok` e `handed_by`.

### `mhmrentiva_setup_finished`

Disparada após **Concluir configuração** no assistente de configuração, antes de o navegador ser enviado ao painel. Desde 6.8.0. Sem argumentos.

### `mhmrentiva_setup_skipped`

Disparada após **Pular assistente**, antes de o navegador ser enviado ao painel. Desde 6.8.0. Sem argumentos.

---

## 🎚️ Filtros

### Minha conta

| Filtro | Valor e argumentos | Quando é executado |
| :--- | :--- | :--- |
| `mhmrentiva_account_menu_counts` | `array<string,int> $counts`, `int $user_id`. Slug do menu => contagem. Uma contagem igual a 0 não mostra nada. | Enquanto o menu Minha conta é desenhado no front-end. O Lite conta as próximas reservas e os favoritos por conta própria; use este filtro para adicionar uma contagem a um item que sua extensão registra, por exemplo "Mensagens (3)". |
| `mhmrentiva_account_rvs_screens` | `array<int,string> $screens`. Slugs de endpoints e tags de shortcodes. | Quando o MHM Rentiva decide de quais folhas de estilo uma tela de Minha conta precisa. Indique as telas que sua extensão desenha com a camada de conta redesenhada do MHM Rentiva, para que recebam os novos estilos em vez dos antigos. |
| `mhmrentiva_booking_detail_notice_allowed_html` | `array $allowed`, no formato `wp_kses()`. | Quando a saída de `mhmrentiva_booking_detail_notice` é limpa. Retorne as tags e os atributos de que seu aviso precisa. |
| `mhmrentiva_receipt_max_bytes` | `int $bytes`, padrão `5242880` (5 MB). | Quando um cliente envia um comprovante de pagamento de transferência bancária. O limite nunca ultrapassa o limite de upload do próprio WordPress. |
| `mhmrentiva_booking_shown_end` | `?int $end_ts`, `int $booking_id`. Um timestamp Unix. | Quando uma data de devolução é mostrada ao cliente: Minha conta, o resumo para impressão e os e-mails da reserva. O calendário e a disponibilidade mantêm o término da própria reserva. |

`mhmrentiva_booking_shown_end` pode substituir o término, não ocultá-lo: qualquer valor que não seja um inteiro positivo mantém o término da própria reserva. O detalhe da reserva e os e-mails passam o `_mhmrentiva_end_ts` da reserva; a linha do tempo passa a data e a hora de devolução que lê dos dados de devolução. Se você mover o término, retorne seu próprio instante, e não um deslocamento de `$end_ts`, para que todas as telas mostrem o mesmo momento.

### Links de resposta

| Filtro | Valor e argumentos | Quando é executado |
| :--- | :--- | :--- |
| `mhmrentiva_answer_page_handled` | `bool $handled`, padrão `false`. | Em uma requisição que traz a variável de consulta `mhmrentiva_answer` (um link de resposta sem login enviado por um complemento). Retorne `true` quando seu complemento tiver respondido à requisição. |

Quando nada responde a esse link (o complemento está desativado, sua licença expirou), o visitante recebe uma única frase simples, "Este link não é mais válido.", com status HTTP 410 e `Referrer-Policy: no-referrer`, em vez da página inicial do site.

### E-mails

| Filtro | Valor e argumentos | Quando é executado |
| :--- | :--- | :--- |
| `mhmrentiva_email_layout_allowed_html` | `array $allowed`. Padrão: as tags e os atributos de `wp_kses_allowed_html( 'post' )`. | Quando o corpo de um modelo de e-mail é limpo antes de ser envolvido no layout. |

Os modelos de e-mail são montados com caixas (`div`), links com estilo de botão e letras miúdas, que precisam de `class` e `style`. A lista padrão os mantém; scripts, manipuladores de eventos e endereços de scripts são removidos, e os valores de estilo passam pelo filtro de CSS seguro do core. Um callback retorna marcação de corpo de e-mail: nunca adicione tags `script` nem atributos de manipuladores de eventos.

### Pagamento restante

| Filtro | Valor e argumentos | Quando é executado |
| :--- | :--- | :--- |
| `mhmrentiva_vehicle_remaining_policy` | `string $policy` (`'pickup'` ou `'online'`), `int $vehicle_id`. | Quando o MHM Rentiva precisa da política de pagamento restante de um veículo para uma nova reserva. O padrão é a configuração **Pagamento restante**. |
| `mhmrentiva_vehicle_owner_side` | `string $side` (`'site'` ou `'vendor'`, padrão `'site'`), `int $vehicle_id`. | Quando o MHM Rentiva precisa saber quem aluga um veículo. Uma reserva que já foi paga permanece do seu lado, portanto não pode ser movida para um veículo do outro lado. |
| `mhmrentiva_booking_vehicle_move_refusal` | `string $refusal` (padrão `''`), `int $booking_id`, `int $from_vehicle`, `int $to_vehicle`. | Quando um administrador move uma reserva com dinheiro comprometido (recebido ou com um pedido em andamento) para outro veículo do mesmo lado. Retorne uma mensagem para recusar a mudança: o veículo permanece, o restante da atualização é salvo e a mensagem é exibida. O MHM Rentiva Pro usa este filtro para manter uma reserva paga com seu fornecedor. |

Uma reserva registra a política sob a qual foi criada; assim, uma alteração posterior da configuração (ou desses filtros) nunca reinterpreta uma reserva existente. O MHM Rentiva Pro usa os dois filtros: o veículo de um fornecedor recebe o valor restante on-line e fica do lado do fornecedor.

### Comissão do fornecedor (MHM Rentiva Pro)

| Filtro | Valor e argumentos | Quando é executado |
| :--- | :--- | :--- |
| `mhmrentiva_pro_unpaid_processing_methods` | `string[] $methods` (padrão `['cod']`), `WC_Order $order`. | Quando o Pro decide se um pedido em **Processando** está pago. Para esses métodos de pagamento, Processando significa que o dinheiro ainda não foi recebido: a comissão é registrada em **Concluído**, e um pedido que volta de Concluído para Processando retém sua comissão. |

### Bloqueio da reserva

| Filtro | Valor e argumentos | Quando é executado |
| :--- | :--- | :--- |
| `mhmrentiva_booking_lock_wait` | `int $seconds` (padrão 10), `int $booking_id`. | Antes que uma decisão sobre uma reserva aguarde o bloqueio da reserva (um cancelamento, um reembolso ou a quitação de um pagamento restante). O valor é mantido entre 1 e 50 segundos. |

Se o bloqueio não puder ser obtido a tempo, a reserva é informada como ocupada.

### Preços e dias de aluguel

| Filtro | Valor e argumentos | Quando é executado |
| :--- | :--- | :--- |
| `mhmrentiva_pricing_rule_for_date` | `array $rule`, `int $vehicle_id`, `string $date`, `array $context`. Desde 6.7.0. | Quando a regra de um dia é escolhida no calendário de preços. Consulte [Calendário de preços](../../03-features-usage/pricing-calendar.md). |
| `mhmrentiva_min_rental_days` | `int $min`, `int $vehicle_id`, `int $start_ts`, `int $end_ts`, `array $context`. Desde 6.7.0. | Quando o mínimo de dias de aluguel é verificado, em todos os fluxos de reserva. Nunca abaixo de 1. |

### Cards de veículos

| Filtro | Valor e argumentos | Quando é executado |
| :--- | :--- | :--- |
| `mhmrentiva_vehicle_card_dealer_line` | `string $html`, `int $vehicle_id`. Vazio por padrão. | Enquanto um card de veículo para aluguel é desenhado, nos dois modelos de card. A marcação é impressa abaixo do título do veículo depois de passar por `wp_kses_post()`. |

### Dados da empresa e perfis de país

| Filtro | Valor e argumentos | Quando é executado |
| :--- | :--- | :--- |
| `mhmrentiva_business_identity` | `array $identity`, `int $booking_id`. Desde 6.6.0. Chaves: `legal_name`, `address`, `tax_id`, `registry_id`, `phone`, `email`, `incident_contact`, `extra` (array), `source`, `warnings` (string[]). | Quando os dados da empresa contidos nos documentos de uma reserva são lidos, antes de um documento ser selado. Um `source` diferente de `'site'` coloca o título "Plataforma intermediária" no bloco; `extra['vendor_note']` (texto simples) é impresso como os dados do proprietário do veículo. O MHM Rentiva Pro usa este filtro para o veículo de um fornecedor. |
| `mhmrentiva_country_profiles` | `array<string,CountryProfile> $profiles`, indexado pelo `id()` do perfil. Desde 6.6.0. | Quando os perfis de país disponíveis são coletados. Uma entrada que não seja um `CountryProfile`, ou que esteja sob uma chave diferente do seu próprio `id()`, é descartada. O seletor **Perfil de país** só aparece quando há um perfil registrado. |

Um `CountryProfile` implementa `id()`, `label()`, `recommended()`, `fields()` e `register()`.

### Documentos e registros da reserva

| Filtro | Valor e argumentos | Quando é executado |
| :--- | :--- | :--- |
| `mhmrentiva_legal_doc_render` | `string $html`, `string $doc_type`, `array $doc`, `string $context` (`'email'` ou `'print'`). Desde 6.6.0. | Quando o HTML de um documento é montado. O resultado passa por `wp_kses_post()`. |
| `mhmrentiva_legal_doc_type_labels` | `array<string,string> $labels`, tipo de documento => nome. Desde 6.6.0. | Quando o nome de um tipo de documento é necessário. |
| `mhmrentiva_legal_doc_export_payload` | `array $payload`, `array $doc`. Desde 6.6.0. | Quando um documento entra na exportação de dados pessoais. `$payload` é o conteúdo do documento sem a equipe e os condutores adicionais. |
| `mhmrentiva_handover_validate` | `WP_Error $errors` (vazio inicialmente), `string $type`, `array $payload`, `int $booking_id`. Desde 6.6.0. | Antes de um registro de entrega ou de devolução ser selado. Adicione um erro por item faltante, com a mensagem nomeando o item; o membro da equipe pode continuar informando uma justificativa por escrito. |
| `mhmrentiva_handover_notice` | `string $text` (texto simples), `string $key`, `int $booking_id`. Desde 6.6.0. | Quando uma observação da caixa **Entrega e devolução** é exibida. `$key` é `'no_agreement'`, `'no_pickup_doc'`, `'contactless_not_electronic'` ou `'found_items'`. |

Os tipos de documento são `rental_agreement`, `agreement_addendum`, `handover_pickup` e `handover_return`.

### Bloqueio de retenção

| Filtro | Valor e argumentos | Quando é executado |
| :--- | :--- | :--- |
| `mhmrentiva_legal_lock_allows_delete` | `bool $allows` (padrão `false`), `int $booking_id`, `string $until` (o primeiro dia em que a reserva deixa de ser mantida). Desde 6.6.0. | Quando uma reserva dentro do período de retenção que você definiu está prestes a ser enviada para a lixeira, excluída ou anonimizada. Retorne `true` para liberá-la antes da data, por exemplo, a partir da sua própria ferramenta de limpeza. |

### Aviso de pagamento antecipado e prazo da transferência bancária

| Filtro | Valor e argumentos | Quando é executado |
| :--- | :--- | :--- |
| `mhmrentiva_prepayment_notice_text` | `string $text` (texto simples, com o valor preenchido), `array $context`: `surface` (`'checkout'` ou `'order_pay'`), `amount`, `currency` e, em order-pay, `order_id`. Desde 6.6.0. | Quando o texto do aviso de pagamento antecipado é montado. |
| `mhmrentiva_transfer_payment_methods` | `string[] $methods`, IDs de gateways do WooCommerce, padrão `array( 'bacs' )`. Desde 6.6.0. | Quando são definidos os métodos de pagamento que recebem o **Prazo para pagamento por transferência bancária (minutos)**. |

### Assistente de configuração

| Filtro | Valor e argumentos | Quando é executado |
| :--- | :--- | :--- |
| `mhmrentiva_setup_steps` | `array $steps`, indexado pelo id da etapa, `int $api_version` (`SetupSteps::API_VERSION`, 1). Desde 6.8.0. | Quando as etapas do assistente de configuração são lidas. Um tema pode colocar suas próprias etapas no lugar das do plugin. |

Cada etapa contém `label`, `render` (callable), `is_complete` (callable), `capability` e, opcionalmente, `save` (o manipulador `admin_post_*` do formulário da etapa) e `enqueue` (assets, apenas enquanto a etapa está aberta). O id deve ser o que `sanitize_key()` deixa e não pode ser um número. Uma etapa sem rótulo, capacidade, `render` chamável ou `is_complete` chamável é descartada. Se nada válido restar, as etapas do próprio plugin são usadas.

---

## 🚙 Veículos de exemplo (para pacotes de temas) {#sample-vehicles-api}

Desde 6.8.0. As classes estão em `MHMRentiva\Admin\Vehicle\Samples`.

**`SampleVehicles::create( array $record, array $image_ids )`** cria um veículo de exemplo publicado e retorna seu ID ou um `WP_Error`. Chaves de `$record`: `token` (ID da execução), `key` e `title` (ambas obrigatórias), `content`, `excerpt`, `category`, `brand`, `model`, `year`, `price`, `seats`, `transmission`, `fuel`, `features`, `featured`. A primeira imagem é a capa; as demais formam a galeria.

- Uma segunda chamada com o mesmo `key` retorna o veículo existente e **não usa as imagens que você passar**. Verifique se o veículo existe antes de enviar as imagens.
- O veículo é marcado com a meta key em `SampleVehicles::META` (`_mhmrentiva_sample`). Não marque veículos de nenhuma outra forma.
- `SampleVehicles::is_sample( $vehicle_id )` e `SampleVehicles::count()` informam o que existe no site.

**`SampleGate::refuses( $vehicle_id )`** é verdadeiro quando o usuário atual não pode alugar o veículo por ele ser um exemplo. Somente usuários com `manage_options` podem. **`SampleGate::message()`** retorna a frase exibida aos visitantes. Consulte-o sempre que o seu próprio código permitir que um visitante alugue.

**REST** (administradores, `manage_options`):

| Método e rota | O que faz |
| :--- | :--- |
| `GET /wp-json/mhm-rentiva/v1/sample-vehicles` | Retorna `groups` (`deletable`, `changed`, `booked`), `count` e `own` (veículos que você adicionou). |
| `DELETE /wp-json/mhm-rentiva/v1/sample-vehicles` | Exclui os exemplos não modificados, além dos modificados listados em `also` (array de IDs). No máximo 5 por requisição; chame novamente enquanto `remaining` for maior que 0. Também retorna `deleted`, `kept`, `failed`, `kept_media` e a nova lista. |

---

## 📐 Mudanças importantes

- **Substituições no tema.** Estes modelos foram alterados: `templates/partials/vehicle-details/booking-card.php`, `templates/partials/rvs/account-booking-detail.php`, `templates/partials/rvs/breakdown.php`, `templates/partials/rvs/checkout-bank-transfer.php` e `templates/account/booking-detail.php`. Um tema que substitui algum deles mantém sua cópia antiga, sem as linhas de pagamento restante e os novos hooks: atualize a substituição.
- **Reembolsos.** `Payment\Refunds\Service::process()` e `processFullRefund()` podem retornar um `WP_Error` quando a reserva está ocupada.
- **Removido.** `RemainingPaymentHandler::is_stamped()`. As subpáginas de Clientes não imprimem mais os wrappers `mhm-customer-view-wrap`, `mhm-customer-edit-wrap` e `rv-cust-detail-page`.
- **Cache de página.** Limpe o cache de página após a atualização, para que as páginas armazenadas em cache pela 6.4.x recebam a nova marcação do card de reserva e de Minha conta.

---

### Resumo da seção
- As actions e os filtros acima são os pontos de extensão suportados do card de reserva, do detalhe da reserva, do menu Minha conta, do layout de e-mail, do pagamento restante, dos documentos da reserva, do bloqueio de retenção e do aviso de pagamento antecipado.
- A saída impressa por meio de `mhmrentiva_booking_detail_notice` e os corpos de e-mail são filtrados; amplie as listas com os filtros `*_allowed_html` correspondentes.

### Registro de alterações
| Data | Versão | Observação |
| :--- | :--- | :--- |
| 27.12.2026 | 6.8.0 | Filtro e actions do assistente de configuração; classes de veículos de exemplo e rota REST. |
| 23.12.2026 | 6.7.0 | Novos filtros `mhmrentiva_pricing_rule_for_date` e `mhmrentiva_min_rental_days`. |
| 14.12.2026 | 6.6.0 | Novas actions `mhmrentiva_legal_doc_sealed`, `mhmrentiva_agreement_frozen`, `mhmrentiva_handover_sealed` e `mhmrentiva_handover_delivered`; novos filtros `mhmrentiva_business_identity`, `mhmrentiva_country_profiles`, `mhmrentiva_legal_doc_render`, `mhmrentiva_legal_doc_type_labels`, `mhmrentiva_legal_doc_export_payload`, `mhmrentiva_handover_validate`, `mhmrentiva_handover_notice`, `mhmrentiva_legal_lock_allows_delete`, `mhmrentiva_prepayment_notice_text` e `mhmrentiva_transfer_payment_methods`. |
| 03.12.2026 | 6.5.2 / Pro 6.7.2 | Novos filtros `mhmrentiva_booking_vehicle_move_refusal`, `mhmrentiva_receipt_max_bytes` e `mhmrentiva_pro_unpaid_processing_methods`. |
| 02.12.2026 | 6.5.1 | Novo filtro `mhmrentiva_vehicle_card_dealer_line`. |
| 01.12.2026 | 6.5.0 | Página criada com os hooks da caixa de reserva, do detalhe da reserva, de Minha conta, do link de resposta, do layout de e-mail, do pagamento restante e do bloqueio da reserva. |
