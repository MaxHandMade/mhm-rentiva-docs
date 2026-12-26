---
id: hooks-and-filters
title: "Hooks y filtros"
sidebar_label: "Hooks y filtros"
sidebar_position: 6
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Objetivo
Esta página recoge los puntos de extensión de MHM Rentiva (Lite) que usan los desarrolladores de complementos y temas en las pantallas de cara al cliente, los correos electrónicos y el flujo del pago restante. Están disponibles a partir de la versión 6.5.0; los hooks de documentos de reserva, conservación y pago marcados como «Desde la 6.6.0» más abajo son novedades de MHM Rentiva 6.6.0.
:::

---

## 🧩 Acciones

### `mhmrentiva_vehicle_booking_box_after`

Se ejecuta al final del cuadro de reserva de la página del vehículo, debajo de las garantías.

```php
do_action( 'mhmrentiva_vehicle_booking_box_after', int $vehicle_id );
```

Imprime tu propio bloque (por ejemplo, un enlace "Pregunta al propietario"). `$vehicle_id` es el ID de la entrada del vehículo.

### `mhmrentiva_booking_detail_notice`

Se ejecuta encima de la sección del vehículo en el detalle de la reserva de Mi cuenta. Un listener imprime un bloque de aviso completo (con su propio contenedor y marcado) o nada. Primero se recoge la salida, y el aviso solo obtiene su propia fila cuando se ha impreso algo, de modo que una página a la que nadie añade nada conserva su diseño.

```php
do_action( 'mhmrentiva_booking_detail_notice', int $booking_id );
```

Lo que se imprime se filtra con `wp_kses()` según la lista que devuelve el filtro `mhmrentiva_booking_detail_notice_allowed_html` que se describe más abajo.

### `mhmrentiva_booking_detail_rows`

Se ejecuta después de las filas de recogida y devolución del detalle de la reserva, dentro de la lista de filas. Un listener imprime filas completas.

```php
do_action( 'mhmrentiva_booking_detail_rows', int $booking_id );
// Each row: <div><dt>Label</dt><dd>Value</dd></div>
```

### `mhmrentiva_legal_doc_sealed`

Desde la 6.6.0. Se ejecuta después de sellar un documento legal (un contrato de alquiler, un acta de entrega o de devolución) en una reserva.

```php
do_action( 'mhmrentiva_legal_doc_sealed', int $booking_id, array $doc );
```

`$doc` es el sobre sellado.

### `mhmrentiva_agreement_frozen`

Desde la 6.6.0. Se ejecuta después de sellar en una reserva el contrato que aceptó el arrendatario.

```php
do_action( 'mhmrentiva_agreement_frozen', int $booking_id, array $doc );
```

`$doc` es el sobre `rental_agreement` sellado.

### `mhmrentiva_handover_sealed`

Desde la 6.6.0. Se ejecuta después de sellar un acta de entrega o de devolución, antes de entregarla al arrendatario.

```php
do_action( 'mhmrentiva_handover_sealed', int $booking_id, string $type, array $doc );
```

`$type` es `'handover_pickup'` o `'handover_return'`; `$doc` es el sobre sellado.

### `mhmrentiva_handover_delivered`

Desde la 6.6.0. Se ejecuta después de registrar una entrega de un acta de entrega o de devolución.

```php
do_action( 'mhmrentiva_handover_delivered', int $booking_id, string $type, array $row );
```

`$row` es la entrega: `method`, `at`, `to`, `delivered_to_renter`, `test_mode`, `mail_ok` y `handed_by`.

### `mhmrentiva_setup_finished`

Se ejecuta después de **Completar configuración** en el asistente, antes de enviar el navegador al escritorio. Desde la 6.8.0. Sin argumentos.

### `mhmrentiva_setup_skipped`

Se ejecuta después de **Omitir asistente**, antes de enviar el navegador al escritorio. Desde la 6.8.0. Sin argumentos.

---

## 🎚️ Filtros

### Mi cuenta

| Filtro | Valor y argumentos | Cuándo se ejecuta |
| :--- | :--- | :--- |
| `mhmrentiva_account_menu_counts` | `array<string,int> $counts`, `int $user_id`. Slug del menú => recuento. Un recuento de 0 no muestra nada. | Mientras se genera el menú de Mi cuenta en la parte pública. Lite cuenta por sí mismo las próximas reservas y los favoritos; usa este filtro para añadir un recuento a un elemento que registre tu extensión, por ejemplo "Mensajes (3)". |
| `mhmrentiva_account_rvs_screens` | `array<int,string> $screens`. Slugs de endpoints y etiquetas de shortcodes. | Cuando MHM Rentiva decide qué hojas de estilo necesita una pantalla de Mi cuenta. Indica las pantallas que tu extensión genera con la capa de cuenta rediseñada de MHM Rentiva, para que reciban los estilos nuevos en lugar de los antiguos. |
| `mhmrentiva_booking_detail_notice_allowed_html` | `array $allowed`, en formato `wp_kses()`. | Cuando se limpia la salida de `mhmrentiva_booking_detail_notice`. Devuelve las etiquetas y los atributos que necesita tu aviso. |
| `mhmrentiva_receipt_max_bytes` | `int $bytes`, por defecto `5242880` (5 MB). | Cuando un cliente sube un comprobante de transferencia. El límite nunca supera el límite de subida propio de WordPress. |
| `mhmrentiva_booking_shown_end` | `?int $end_ts`, `int $booking_id`. Una marca de tiempo Unix. | Cuando se muestra al cliente una fecha de devolución: Mi cuenta, el resumen imprimible y los correos electrónicos de la reserva. El calendario y la disponibilidad mantienen el final propio de la reserva. |

`mhmrentiva_booking_shown_end` puede sustituir el final, no ocultarlo: cualquier valor que no sea un entero positivo mantiene el final propio de la reserva. El detalle de la reserva y los correos electrónicos pasan el `_mhmrentiva_end_ts` de la reserva; la cronología pasa la fecha y la hora de devolución que lee de los datos de devolución. Si cambias el final, devuelve tu propio instante, no un desplazamiento de `$end_ts`, para que todas las pantallas muestren el mismo momento.

### Enlaces de respuesta

| Filtro | Valor y argumentos | Cuándo se ejecuta |
| :--- | :--- | :--- |
| `mhmrentiva_answer_page_handled` | `bool $handled`, por defecto `false`. | En una petición que lleva la variable de consulta `mhmrentiva_answer` (un enlace de respuesta sin inicio de sesión que envía un complemento). Devuelve `true` cuando tu complemento haya respondido a la petición. |

Cuando nada responde a un enlace así (el complemento está desactivado o su licencia ha caducado), el visitante recibe una sola frase sencilla, "Este enlace ya no es válido.", con el estado HTTP 410 y `Referrer-Policy: no-referrer`, en lugar de la página de inicio del sitio.

### Correos electrónicos

| Filtro | Valor y argumentos | Cuándo se ejecuta |
| :--- | :--- | :--- |
| `mhmrentiva_email_layout_allowed_html` | `array $allowed`. Por defecto: las etiquetas y los atributos de `wp_kses_allowed_html( 'post' )`. | Cuando se limpia el cuerpo de una plantilla de correo electrónico antes de envolverlo en el diseño. |

Las plantillas de correo electrónico se construyen con cajas (`div`), enlaces con aspecto de botón y letra pequeña, que necesitan `class` y `style`. La lista por defecto los conserva; se eliminan los scripts, los manejadores de eventos y las direcciones de scripts, y los valores de estilo pasan por el filtro de CSS seguro del núcleo. Un callback devuelve marcado del cuerpo del correo electrónico: nunca añadas etiquetas `script` ni atributos de manejadores de eventos.

### Pago restante

| Filtro | Valor y argumentos | Cuándo se ejecuta |
| :--- | :--- | :--- |
| `mhmrentiva_vehicle_remaining_policy` | `string $policy` (`'pickup'` o `'online'`), `int $vehicle_id`. | Cuando MHM Rentiva necesita la política de pago restante de un vehículo para una nueva reserva. El valor por defecto es el ajuste **Pago restante**. |
| `mhmrentiva_vehicle_owner_side` | `string $side` (`'site'` o `'vendor'`, por defecto `'site'`), `int $vehicle_id`. | Cuando MHM Rentiva necesita saber quién alquila un vehículo. Una reserva que ya se ha pagado se queda en su lado, por lo que no puede trasladarse a un vehículo del otro lado. |
| `mhmrentiva_booking_vehicle_move_refusal` | `string $refusal` (por defecto `''`), `int $booking_id`, `int $from_vehicle`, `int $to_vehicle`. | Cuando un administrador mueve una reserva con dinero comprometido (cobrado o con un pedido en curso) a otro vehículo del mismo lado. Devuelve un mensaje para rechazar el traslado: el vehículo se mantiene, el resto de Actualizar se guarda y se muestra el mensaje. MHM Rentiva Pro lo usa para mantener una reserva pagada con su vendedor. |

Una reserva registra la política con la que se creó, de modo que un cambio posterior del ajuste (o de estos filtros) nunca reinterpreta una reserva existente. MHM Rentiva Pro usa ambos filtros: el vehículo de un vendedor cobra el importe restante en línea y se sitúa en el lado del vendedor.

### Comisión del vendedor (MHM Rentiva Pro)

| Filtro | Valor y argumentos | Cuándo se ejecuta |
| :--- | :--- | :--- |
| `mhmrentiva_pro_unpaid_processing_methods` | `string[] $methods` (por defecto `['cod']`), `WC_Order $order`. | Cuando Pro decide si un pedido en **Procesando** está pagado. Con estos métodos de pago, Procesando significa que el dinero aún no se ha cobrado: la comisión se registra en **Completado**, y un pedido devuelto de Completado a Procesando retiene su comisión. |

### Bloqueo de reserva

| Filtro | Valor y argumentos | Cuándo se ejecuta |
| :--- | :--- | :--- |
| `mhmrentiva_booking_lock_wait` | `int $seconds` (por defecto 10), `int $booking_id`. | Antes de que una decisión sobre una reserva espere al bloqueo de la reserva (una cancelación, un reembolso o la liquidación de un pago restante). El valor se mantiene entre 1 y 50 segundos. |

Si no se puede obtener el bloqueo a tiempo, la reserva se notifica como ocupada.

### Precios y días de alquiler

| Filtro | Valor y argumentos | Cuándo se ejecuta |
| :--- | :--- | :--- |
| `mhmrentiva_pricing_rule_for_date` | `array $rule`, `int $vehicle_id`, `string $date`, `array $context`. Desde 6.7.0. | Cuando se elige la regla de un día en el calendario de precios. Consulta [Calendario de precios](../../03-features-usage/pricing-calendar.md). |
| `mhmrentiva_min_rental_days` | `int $min`, `int $vehicle_id`, `int $start_ts`, `int $end_ts`, `array $context`. Desde 6.7.0. | Cuando se comprueban los días mínimos de alquiler, en todas las vías de reserva. Nunca menos de 1. |

### Tarjetas de vehículo

| Filtro | Valor y argumentos | Cuándo se ejecuta |
| :--- | :--- | :--- |
| `mhmrentiva_vehicle_card_dealer_line` | `string $html`, `int $vehicle_id`. Vacío de forma predeterminada. | Mientras se dibuja una tarjeta de vehículo de alquiler, en las dos plantillas de tarjeta. El marcado se imprime bajo el título del vehículo después de pasar por `wp_kses_post()`. |

### Datos de la empresa y perfiles de país

| Filtro | Valor y argumentos | Cuándo se ejecuta |
| :--- | :--- | :--- |
| `mhmrentiva_business_identity` | `array $identity`, `int $booking_id`. Desde la 6.6.0. Claves: `legal_name`, `address`, `tax_id`, `registry_id`, `phone`, `email`, `incident_contact`, `extra` (array), `source`, `warnings` (string[]). | Cuando se leen los datos de empresa que llevan los documentos de una reserva, antes de sellar un documento. Un `source` distinto de `'site'` encabeza el bloque con «Plataforma intermediaria»; `extra['vendor_note']` (texto sin formato) se imprime como los datos del propietario del vehículo. MHM Rentiva Pro lo usa para el vehículo de un vendedor. |
| `mhmrentiva_country_profiles` | `array<string,CountryProfile> $profiles`, indexado por el `id()` del perfil. Desde la 6.6.0. | Cuando se reúnen los perfiles de país disponibles. Se omite una entrada que no sea un `CountryProfile` o que esté bajo una clave distinta de su propio `id()`. El selector **Perfil de país** solo aparece cuando hay un perfil registrado. |

Un `CountryProfile` implementa `id()`, `label()`, `recommended()`, `fields()` y `register()`.

### Documentos y registros de reserva

| Filtro | Valor y argumentos | Cuándo se ejecuta |
| :--- | :--- | :--- |
| `mhmrentiva_legal_doc_render` | `string $html`, `string $doc_type`, `array $doc`, `string $context` (`'email'` o `'print'`). Desde la 6.6.0. | Cuando se construye el HTML de un documento. El resultado pasa por `wp_kses_post()`. |
| `mhmrentiva_legal_doc_type_labels` | `array<string,string> $labels`, tipo de documento => nombre. Desde la 6.6.0. | Cuando se necesita el nombre de un tipo de documento. |
| `mhmrentiva_legal_doc_export_payload` | `array $payload`, `array $doc`. Desde la 6.6.0. | Cuando un documento entra en la exportación de datos personales. `$payload` es el contenido del documento sin el personal ni los conductores adicionales. |
| `mhmrentiva_handover_validate` | `WP_Error $errors` (vacío al principio), `string $type`, `array $payload`, `int $booking_id`. Desde la 6.6.0. | Antes de sellar un acta de entrega o de devolución. Añade un error por cada elemento que falte, con un mensaje que nombre el elemento; el miembro del personal puede continuar con un motivo escrito. |
| `mhmrentiva_handover_notice` | `string $text` (texto sin formato), `string $key`, `int $booking_id`. Desde la 6.6.0. | Cuando se muestra una nota de la caja **Entrega y devolución**. `$key` es `'no_agreement'`, `'no_pickup_doc'`, `'contactless_not_electronic'` o `'found_items'`. |

Los tipos de documento son `rental_agreement`, `agreement_addendum`, `handover_pickup` y `handover_return`.

### Bloqueo de conservación

| Filtro | Valor y argumentos | Cuándo se ejecuta |
| :--- | :--- | :--- |
| `mhmrentiva_legal_lock_allows_delete` | `bool $allows` (por defecto `false`), `int $booking_id`, `string $until` (el primer día en que la reserva ya no se conserva). Desde la 6.6.0. | Cuando una reserva dentro del plazo de conservación que has fijado está a punto de moverse a la papelera, eliminarse o anonimizarse. Devuelve `true` para dejarla ir antes de su fecha, por ejemplo desde tu propia herramienta de limpieza. |

### Aviso de pago anticipado y plazo de la transferencia bancaria

| Filtro | Valor y argumentos | Cuándo se ejecuta |
| :--- | :--- | :--- |
| `mhmrentiva_prepayment_notice_text` | `string $text` (texto sin formato, con el importe ya incluido), `array $context`: `surface` (`'checkout'` o `'order_pay'`), `amount`, `currency` y, en order-pay, `order_id`. Desde la 6.6.0. | Cuando se construye el texto del aviso de pago anticipado. |
| `mhmrentiva_transfer_payment_methods` | `string[] $methods`, ID de pasarelas de WooCommerce, por defecto `array( 'bacs' )`. Desde la 6.6.0. | Cuando se deciden los métodos de pago que reciben el **Plazo de pago por transferencia bancaria (minutos)**. |

### Asistente de configuración

| Filtro | Valor y argumentos | Cuándo se ejecuta |
| :--- | :--- | :--- |
| `mhmrentiva_setup_steps` | `array $steps` (la clave es el ID del paso), `int $api_version` (`SetupSteps::API_VERSION`, 1). Desde la 6.8.0. | Al leer los pasos del asistente de configuración. Un tema puede poner sus propios pasos en lugar de los del plugin. |

Cada paso tiene `label`, `render` (callable), `is_complete` (callable), `capability` y, opcionalmente, `save` (el manejador `admin_post_*` del formulario del paso) y `enqueue` (recursos, solo mientras el paso está abierto). El ID debe ser lo que deja `sanitize_key()` y no puede ser un número. Un paso sin etiqueta, sin capability o sin `render` o `is_complete` invocables se omite. Si no queda ninguno válido, se usan los del plugin.

---

## 🚙 Vehículos de ejemplo (para paquetes de tema) {#sample-vehicles-api}

Desde la 6.8.0. Las clases están en `MHMRentiva\Admin\Vehicle\Samples`.

**`SampleVehicles::create( array $record, array $image_ids )`** crea un vehículo de ejemplo publicado y devuelve su ID o un `WP_Error`. Claves de `$record`: `token` (ID de la ejecución), `key` y `title` (ambas obligatorias), `content`, `excerpt`, `category`, `brand`, `model`, `year`, `price`, `seats`, `transmission`, `fuel`, `features`, `featured`. La primera imagen es la portada y el resto, la galería.

- Una segunda llamada con la misma `key` devuelve el vehículo existente y **no toma las fotos que pases**. Comprueba que el vehículo exista antes de subirlas.
- El vehículo se marca con la clave meta de `SampleVehicles::META` (`_mhmrentiva_sample`). No marques vehículos de otra forma.
- `SampleVehicles::is_sample( $vehicle_id )` y `SampleVehicles::count()` dicen qué hay en el sitio.

**`SampleGate::refuses( $vehicle_id )`** es verdadero cuando el usuario actual no puede alquilar el vehículo porque es un ejemplo. Solo pueden los usuarios con `manage_options`. **`SampleGate::message()`** devuelve la frase que ven los visitantes. Pregúntalo en cualquier punto donde tu código deje alquilar a un visitante.

**REST** (administradores, `manage_options`):

| Método y ruta | Qué hace |
| :--- | :--- |
| `GET /wp-json/mhm-rentiva/v1/sample-vehicles` | Devuelve `groups` (`deletable`, `changed`, `booked`), `count` y `own` (los vehículos que añadiste). |
| `DELETE /wp-json/mhm-rentiva/v1/sample-vehicles` | Elimina los ejemplos sin tocar y los cambiados que figuren en `also` (matriz de ID). Como máximo 5 por petición; vuelve a llamar mientras `remaining` sea mayor que 0. Devuelve además `deleted`, `kept`, `failed`, `kept_media` y la lista nueva. |

---

## 📐 Cambios que debes conocer

- **Sobrescrituras del tema.** Estas plantillas han cambiado: `templates/partials/vehicle-details/booking-card.php`, `templates/partials/rvs/account-booking-detail.php`, `templates/partials/rvs/breakdown.php`, `templates/partials/rvs/checkout-bank-transfer.php` y `templates/account/booking-detail.php`. Un tema que sobrescriba alguna conserva su copia antigua, sin las líneas del pago restante ni los nuevos hooks: actualiza la sobrescritura.
- **Reembolsos.** `Payment\Refunds\Service::process()` y `processFullRefund()` pueden devolver un `WP_Error` cuando la reserva está ocupada.
- **Eliminado.** `RemainingPaymentHandler::is_stamped()`. Las subpáginas de Clientes ya no imprimen los contenedores `mhm-customer-view-wrap`, `mhm-customer-edit-wrap` y `rv-cust-detail-page`.
- **Caché de páginas.** Vacía la caché de páginas después de actualizar, para que las páginas almacenadas en caché por la 6.4.x recojan la nueva tarjeta de reserva y el nuevo marcado de Mi cuenta.

---

### Resumen de la sección
- Las acciones y los filtros anteriores son los puntos de extensión admitidos de la tarjeta de reserva, el detalle de la reserva, el menú de Mi cuenta, el diseño de los correos electrónicos, el pago restante, los documentos de reserva, el bloqueo de conservación y el aviso de pago anticipado.
- La salida impresa mediante `mhmrentiva_booking_detail_notice` y los cuerpos de los correos electrónicos se filtran; amplía las listas con los filtros `*_allowed_html` correspondientes.

### Registro de cambios
| Fecha | Versión | Nota |
| :--- | :--- | :--- |
| 27.12.2026 | 6.8.0 | Filtro y acciones del asistente; clases y ruta REST de vehículos de ejemplo. |
| 23.12.2026 | 6.7.0 | Nuevos filtros `mhmrentiva_pricing_rule_for_date` y `mhmrentiva_min_rental_days`. |
| 14.12.2026 | 6.6.0 | Nuevas acciones `mhmrentiva_legal_doc_sealed`, `mhmrentiva_agreement_frozen`, `mhmrentiva_handover_sealed` y `mhmrentiva_handover_delivered`; nuevos filtros `mhmrentiva_business_identity`, `mhmrentiva_country_profiles`, `mhmrentiva_legal_doc_render`, `mhmrentiva_legal_doc_type_labels`, `mhmrentiva_legal_doc_export_payload`, `mhmrentiva_handover_validate`, `mhmrentiva_handover_notice`, `mhmrentiva_legal_lock_allows_delete`, `mhmrentiva_prepayment_notice_text` y `mhmrentiva_transfer_payment_methods`. |
| 03.12.2026 | 6.5.2 / Pro 6.7.2 | Nuevos filtros `mhmrentiva_booking_vehicle_move_refusal`, `mhmrentiva_receipt_max_bytes` y `mhmrentiva_pro_unpaid_processing_methods`. |
| 02.12.2026 | 6.5.1 | Nuevo filtro `mhmrentiva_vehicle_card_dealer_line`. |
| 01.12.2026 | 6.5.0 | Página creada con los hooks del cuadro de reserva, el detalle de la reserva, Mi cuenta, el enlace de respuesta, el diseño de los correos electrónicos, el pago restante y el bloqueo de reserva. |
