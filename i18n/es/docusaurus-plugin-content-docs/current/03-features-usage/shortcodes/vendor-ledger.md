---
title: "Libro de cuentas del vendedor"
description: "Guía de uso y referencia técnica del shortcode del libro de cuentas financiero del lado del vendedor: historial de transacciones paginado con filtros."
sidebar_position: 29
---
![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Función Pro
Esta página documenta una función del complemento **MHM Rentiva Pro**. No forma parte de la edición
Lite gratuita de WordPress.org y requiere tener Pro instalado junto a Lite, además de una licencia válida.
Consulta [Ediciones: Lite frente a Pro](/docs/) para ver la división completa, o consigue Pro en [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Propósito
Esta página documenta el shortcode `[rentiva_vendor_ledger]`, el libro de cuentas financiero del lado del vendedor que muestra todas las transacciones (abonos de comisión por reservas, reembolsos, pagos al proveedor) de la cuenta del vendedor actual. No está pensado para colocarse en páginas públicas; el panel del vendedor tiene su propia pestaña **Ganancias y pagos**.
:::

# 📊 Libro de cuentas del vendedor (transacciones financieras)

## Contenido
- Qué es este shortcode
- Autenticación y control de rol
- Tipos de transacción mostrados
- Uso en el frontend (filtros por URL)
- Paginación
- Estados vacíos
- Dónde encaja en el panel del vendedor

## Qué es este shortcode

`[rentiva_vendor_ledger]` muestra el historial de transacciones financieras del vendedor (abonos obtenidos por cada reserva, reembolsos revertidos y pagos al proveedor desembolsados), respaldado por el servicio central `Ledger`. Cada fila muestra el tipo de transacción, la reserva relacionada (cuando corresponde), el importe (con el formato de la configuración de moneda de WooCommerce) y la fecha y hora. La columna **Estado** se muestra en el idioma del sitio.

Este es el **registro transparente** que hay detrás de la cifra de ganancias del vendedor en el escritorio. Cuando un cliente reserva y paga uno de los vehículos del vendedor, se registra aquí automáticamente un abono; el abono siempre va al vendedor propietario del vehículo. Cuando el administrador procesa un pago al proveedor, se registra aquí el cargo correspondiente. Cuando se reembolsa una reserva, se escribe un asiento inverso contra el vendedor cuyo abono se revierte, de modo que el libro de cuentas nunca queda descuadrado. El reembolso de un pedido que nunca se pagó no escribe nada hasta que el pedido se paga (entonces se escriben juntos el abono y el reembolso), y los vehículos propios del sitio no escriben ninguna fila.

## Autenticación y control de rol

El shortcode realiza dos comprobaciones:

1. `is_user_logged_in()`: los visitantes anónimos reciben una cadena vacía.
2. El usuario actual debe tener el rol `rentiva_vendor`: los usuarios que no son vendedores ven el aviso «Acceso denegado. Solo los vendedores pueden ver el libro de cuentas.».

El control de Pro se **hereda de la página**: lo habitual es colocarlo en una página para vendedores, que requiere la función Pro `vendor_marketplace`.

## Tipos de transacción mostrados

| Tipo | Origen | Dirección |
| :--- | :--- | :--- |
| Comisión por reserva | Se escribe por cada pedido pagado de la reserva (anticipo, importe restante, cambio de precio) cuando el pedido está en Procesando (contra reembolso: Completado), a favor del propietario del vehículo alquilado. Un abono cuyo pedido deja de estar pagado queda **En espera** y no cuenta en ningún sitio hasta que lo liberes | Abono (+) |
| Reembolso | Se escribe cuando se reembolsa el pedido, contra el abono que revierte | Cargo (−) |
| Pago al proveedor | El envío de pagos al proveedor del administrador escribe mediante `Ledger::debit()` | Cargo (−) |
| Ajuste manual | Asientos manuales del libro de cuentas hechos por el administrador (poco frecuentes) | Cualquiera |

El saldo acumulado que se muestra en el escritorio del vendedor es `SUM(credits) - SUM(debits)` sobre el libro de cuentas del vendedor.

## Uso en el frontend

```shortcode
[rentiva_vendor_ledger]
```

No tiene atributos: el shortcode lee los filtros de la cadena de consulta de la URL, lo que permite compartir, guardar en marcadores o enlazar cualquier combinación de filtros desde un control de paginación del vendedor:

| Parámetro de consulta | Propósito |
| :--- | :--- |
| `paged` | Número de página (en el servidor, 1 por defecto) |
| Otros argumentos de filtro | Tipo, intervalo de fechas, ID de reserva; se gestionan dentro de `Ledger::query()` |

El shortcode valida cada parámetro de consulta mediante los helpers específicos `get_query_int()` / `get_query_string()`; el docblock indica «complex shortcode wrappers limiting inputs securely via GET processing».

## Paginación

En el servidor. El tamaño de página por defecto es de **15 entradas** por página; `?paged=N` avanza. El control de paginación de la parte inferior de la cuadrícula mantiene los filtros de URL activos, de modo que al ir a la página 2 se conserva el intervalo de fechas o el filtro de tipo que el usuario había aplicado en la página 1.

## Estados vacíos

| Estado | Resultado |
| :--- | :--- |
| Vendedor sin transacciones todavía | Marcador «Aún no hay transacciones» (p. ej., un vendedor recién dado de alta) |
| El filtro excluye todas las filas | «Ninguna transacción coincide con estos filtros» con un enlace «Quitar filtros» |
| Usuario que no es vendedor | Aviso «Acceso denegado. Solo los vendedores pueden ver el libro de cuentas.» |
| Usuario sin sesión iniciada | Cadena vacía (en silencio) |

## Dónde encaja en el panel del vendedor

El panel del vendedor ya no construye su pantalla de dinero a partir de este shortcode: su pestaña **Ganancias y pagos** tiene tarjetas de saldo, un formulario de solicitud de pago al proveedor, el historial de pagos al proveedor con comprobantes y los movimientos de la cuenta, descritos en [Gestión de vendedores](/docs/vendor/vendor-management#vendor-panel). `[rentiva_vendor_ledger]` sigue disponible como una simple lista de transacciones para una página de vendedor personalizada.

El equivalente del lado del cliente para el historial de transacciones es `[rentiva_payment_history]` ([referencia](./payment-history)), que muestra los pagos del cliente en lugar de las ganancias del vendedor.

## Arquitectura relacionada

- **Servicio `Ledger`** (`MHMRentiva\Core\Financial\Ledger`): la única fuente de verdad para las transacciones de los vendedores. Todas las escrituras en el libro de cuentas pasan por esta clase, para que el saldo acumulado nunca se desvíe.
- **`CommissionBridge`**: escucha los eventos de pago, finalización y reembolso de WooCommerce y escribe el abono y los asientos de reembolso en sentido inverso, de modo que el registro de auditoría sigue siendo bidireccional.

## Ver también

- [Shortcode de reservas del vendedor](./vendor-bookings): bandeja de reservas del lado del vendedor
- [Shortcode del historial de pagos del cliente](./payment-history): su equivalente del lado del cliente
- [Alta de vendedores](/docs/vendor/onboarding): guía operativa
- [Documentación del libro de pagos al proveedor](/docs/vendor/payouts-ledger): flujo de pagos al proveedor del lado del administrador + modelo contable


## Registro de cambios
| Fecha | Versión | Nota |
|---|---|---|
| 02.12.2026 | Pro 6.7.1 | La columna Estado está traducida. |
| 01.12.2026 | Pro 6.7.0 | Comisión escrita por cada pedido pagado al pasar a Procesando; abonos retenidos; el shortcode ya no forma parte del panel del vendedor. |
| 18.11.2026 | Pro 6.5.0 | El abono va al propietario del vehículo alquilado; los reembolsos siguen al abono original; orígenes corregidos. |