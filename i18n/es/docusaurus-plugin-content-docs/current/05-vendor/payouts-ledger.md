---
id: payouts-ledger
title: "Pagos a proveedores y libro mayor"
sidebar_label: "Pagos y libro mayor"
sidebar_position: 10
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Función Pro
Esta página documenta una funcionalidad del complemento **MHM Rentiva Pro**. No forma parte de la edición
Lite gratuita de WordPress.org y requiere tener Pro instalado junto con Lite, además de una licencia válida.
Consulta [Ediciones — Lite frente a Pro](/docs/) para ver la división completa, o consigue Pro en [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Propósito
MHM Rentiva utiliza un motor financiero llamado «Model B», inmutable y siempre auditable. Este documento explica cómo se calculan las ganancias de los vendedores y cómo se gestionan de forma atómica los procesos de pago al proveedor.
:::

# 💳 Motor financiero y ciclo de pagos al proveedor

El sistema calcula los saldos de los vendedores mediante un libro mayor de solo anexado (append-only) en lugar de un campo de saldo dinámico.

---

## 🏗️ 1. Estructura del libro mayor Model B

El libro mayor es la única fuente de verdad para todos los datos financieros del sistema.

### Principio de inmutabilidad
- **Prohibido actualizar o eliminar:** ninguna fila del libro mayor puede actualizarse ni eliminarse.
- **Asientos de corrección:** una transacción errónea solo puede corregirse mediante un asiento de reversión.
- **Aislamiento SaaS:** cada asiento está asociado a un `tenant_id`.

### Tipos de asiento
| Tipo | Dirección | Descripción |
|---|---|---|
| `commission_credit` | `+` | Ganancias de un pedido pagado de una reserva, registradas cuando el pedido está en Procesando (contra reembolso: Completado). |
| `payout_debit` | `−` | Reducción del saldo por una solicitud de pago al proveedor aprobada. |
| `refund` | `−` | Reembolso de una reserva cancelada. |

### A quién se abona y cómo funcionan los reembolsos

- **El abono es para el propietario del vehículo.** El abono de la comisión se registra a favor del vendedor propietario del vehículo alquilado, independientemente de quién haya creado la reserva (un cliente en el proceso de pago o un administrador que la introduce manualmente). El importe **Pendiente (en compensación)** y **Reservas, últimos 30 días** del panel del vendedor cuentan las reservas de los vehículos de ese vendedor.
- **Tu propia flota no registra ninguna fila.** Un vehículo que pertenece al sitio y no a un vendedor no genera ninguna fila en el libro mayor.
- **Un reembolso revierte el abono al que corresponde.** El reembolso se descuenta al vendedor cuyo abono revierte, con el porcentaje de comisión de ese abono, aunque el vehículo haya cambiado de propietario después.
- **Sin abono no hay cargo.** Un reembolso de un pedido que nunca se pagó (por ejemplo, una transferencia bancaria reembolsada mientras aún se estaba procesando) no registra nada y no se carga nada al vendedor. Si el pedido se paga más tarde, el abono y el reembolso se registran juntos, con el porcentaje de comisión del abono; un pedido por transferencia bancaria reembolsado íntegramente antes de pagarse no deja nada en la cuenta del vendedor.
- **La insignia del perfil del vendedor** se actualiza cuando se completa un alquiler.
- **Licencia caducada:** mientras Pro está activo, el libro se sigue escribiendo aunque la licencia haya caducado o se esté renovando. Los pagos esperan a la licencia.

### Estado del abono

| Estado | Significado |
|---|---|
| `pending` | Recién registrado. Se muestra como **Pendiente (en compensación)** en el panel del vendedor; todavía no es pagable. |
| `cleared` | Una tarea que se ejecuta cada hora compensa un abono 7 días después de registrarse. Solo los abonos compensados cuentan en el **Saldo disponible**. |
| `held` | El pedido dejó de estar pagado sin un reembolso completo. No lo cuenta ningún saldo, cifra pendiente, total de ganancias ni pago al proveedor; el panel del vendedor muestra **En espera**. Puedes liberarlo tú, o reembolsar el pedido en WooCommerce (un reembolso completo lo libera por sí solo). Un pedido contra reembolso devuelto de Completado a Procesando cuenta como no pagado. |

Consulta [Gestión de vendedores](/docs/vendor/vendor-management#commission-and-the-remainder) para saber cuándo se registra un abono y cómo funciona el aviso.

:::info Cambio en Pro 6.5.0
Antes de la 6.5.0, la comisión podía abonarse al cliente que hizo la reserva, y un reembolso de un vehículo propio del sitio podía cargarse al cliente. Las filas registradas antes de la actualización no se corrigen.
:::

En el panel del vendedor, cada entrada del libro muestra su estado con un nombre traducido y un tono, no con la palabra inglesa en bruto: una entrada retenida aparece como **En espera** (desde Pro 6.8.1).

---

## ⚛️ 2. Proceso atómico de pago al proveedor (`AtomicPayoutService`)

Las aprobaciones de pagos al proveedor se realizan dentro de una **transacción** a nivel de base de datos. Así se garantiza que todo el proceso se revierta si falla cualquier paso.

### Pasos del proceso:
1. **Comprobación previa:** verificación del saldo y del estado (fuera de la transacción).
2. **START TRANSACTION:** se inicia el bloqueo de la base de datos.
3. **Protección de concurrencia:** `post_status` se vuelve a leer de la base de datos (prevención de condiciones de carrera).
4. **Escritura en el libro mayor:** se crea el asiento `payout_pending_debit`.
5. **Actualización del CPT:** la entrada del pago al proveedor pasa al estado `publish`.
6. **COMMIT:** si todo va bien, se guardan todas las operaciones.

---

## 🛡️ 3. Capas de prevención del doble gasto

Existen cuatro capas de protección frente al riesgo de doble gasto:

| Capa | Mecanismo | Nivel |
|---|---|---|
| **L1: Aplicación** | Comprobación de `vendor_has_pending_payout()`. | PHP / AJAX |
| **L2: Saldo** | Validación de `Ledger::get_balance() >= amount`. | Lógica de dominio |
| **L3: Transacción** | Bloqueo de fila de InnoDB y protección de estado concurrente. | Base de datos |
| **L4: Idempotencia** | UUID único en formato `payout_{id}`. | Clave única de la base de datos |

---

## ⚙️ 4. Referencia técnica de la API

### Consulta del saldo
```php
// Returns the sum of entries with 'cleared' and 'reserved' statuses only.
$balance = Ledger::get_balance($vendor_id);
```

### Crear una solicitud de pago al proveedor
```php
// PayoutService::request_payout()
// 1. Minimum limit (mhmrentiva_min_payout_amount) is checked.
// 2. Presence of a pending request is verified.
// 3. mhmrentiva_payout post is created.
```

---

## 📧 5. Notificaciones y hooks

| Hook | Disparador | Destinatario |
|---|---|---|
| `mhmrentiva_payout_approved` | Cuando el pago al proveedor se aprueba de forma atómica. | Vendedor |
| `mhmrentiva_payout_rejected` | Cuando el administrador rechaza el pago al proveedor. | Vendedor |

## Resumen de la sección
- La tabla del libro mayor utiliza una arquitectura `APPEND-ONLY`.
- `AtomicPayoutService` garantiza la coherencia de la base de datos mediante transacciones.
- La prevención del doble gasto (idempotencia) se aplica a nivel de UUID.

## Registro de cambios
| Fecha | Versión | Nota |
|---|---|---|
| 15.12.2026 | Pro 6.8.1 | El libro del vendedor muestra cada estado con su nombre traducido; una entrada retenida aparece como **En espera**. |
| 03.12.2026 | Pro 6.7.2 | El libro se sigue escribiendo con la licencia caducada; un pedido contra reembolso devuelto a Procesando se retiene. |
| 01.12.2026 | Pro 6.7.0 | Abono registrado por cada pedido pagado al pasar a Procesando; documentado el estado `held`. |
| 18.11.2026 | Pro 6.5.0 | Documentado: comisión abonada al propietario del vehículo, reembolsos contra el abono original y ninguna fila para la flota propia del sitio. |
| 23.04.2026 | 4.27.2 | Añadida la traducción al inglés. |
| 19.03.2026 | 4.21.2 | Añadidos detalles del motor Model B, las transacciones atómicas y el aislamiento SaaS. |
