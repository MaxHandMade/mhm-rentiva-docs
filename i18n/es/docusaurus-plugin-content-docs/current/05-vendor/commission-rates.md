---
id: commission-rates
title: "Configuración de la tasa de comisión"
sidebar_label: "Tasas de comisión"
sidebar_position: 11
slug: /vendor/commission-rates
---

![Versión](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Actualizado](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Función Pro
Esta página documenta una funcionalidad del complemento **MHM Rentiva Pro**. No forma parte de la edición
Lite gratuita de WordPress.org y requiere tener Pro instalado junto a Lite, además de una licencia válida.
Consulta [Ediciones: Lite frente a Pro](/docs/) para ver la división completa, o consigue Pro en [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Propósito
Este documento explica cómo decide MHM Rentiva **qué tasa de comisión** se aplica a una reserva determinada y dónde se encuentra cada una de las cuatro pantallas de configuración en wp-admin. Para saber cómo se crea, se liquida y se paga la entrada del libro contable `commission_credit` resultante, consulta [Pagos y libro contable](/docs/vendor/payouts-ledger).
:::

# 💰 Configuración de la tasa de comisión

La comisión se registra por cada pedido pagado de una reserva (anticipo, resto, cambio de precio) cuando el pedido está **En proceso**; el pago contra reembolso se registra cuando el pedido está **Completado**. Consulta [Gestión de vendedores](/docs/vendor/vendor-management#commission-and-the-remainder).

Cada reserva pagada de un vehículo de un vendedor genera un crédito de comisión para el vendedor propietario de ese vehículo, independientemente de quién haya abierto la reserva. Los vehículos que pertenecen al propio sitio, y no a un vendedor, no generan ninguno. La **tasa** utilizada para ese cálculo se determina mediante una jerarquía de 4 niveles: gana el nivel más específico que tenga un valor, y cualquier nivel que se deje vacío simplemente pasa al siguiente.

---

## 🏗️ 1. La jerarquía de tasas

| Prioridad | Nivel | Dónde se configura | Se aplica a |
|---|---|---|---|
| 1 (la más alta) | **Anulación por vehículo** | Ninguna pantalla; solo una tasa guardada anteriormente en el vehículo | Un único vehículo |
| 2 | **Anulación por vendedor** | Gestión de vendedores → página del vendedor → tarjeta Comisión → campo **Tasa del vendedor** | Todas las reservas de un vendedor (salvo que se aplique una anulación por vehículo) |
| 3 | **Nivel de descuento por volumen** | Gestión de vendedores → pestaña Comisión → «Niveles de descuento por volumen» | Vendedores cuyos ingresos liquidados de los últimos 30 días superan un umbral |
| 4 (la más baja) | **Tasa global** | Gestión de vendedores → pestaña Comisión → tasa actual | El valor predeterminado de toda la plataforma; siempre está definido |

:::tip Cómo funciona «vacío»
Dejar en blanco el campo de anulación por vehículo o por vendedor **no** significa «0 % de comisión», sino «aquí no hay anulación, consulta el siguiente nivel». Un `0` literal es una anulación real y deliberada (0 % de comisión para ese vehículo/vendedor).

El aviso «No se están registrando las comisiones de los vendedores: no se ha establecido ninguna tasa de comisión de la plataforma.» se oculta en un sitio sin vendedores.
:::

---

## 🚗 2. Anulación a nivel de vehículo

En esta versión ninguna pantalla permite configurar una tasa por vehículo. Una tasa guardada anteriormente en un vehículo se sigue respetando y prevalece sobre todos los demás niveles; un vehículo sin ella pasa a la tasa a nivel de vendedor. Para negociar una tasa con un vendedor, usa la anulación a nivel de vendedor que se describe a continuación.

---

## 🧑‍💼 3. Anulación a nivel de vendedor

**Ubicación:** Gestión de vendedores → **Vendedores activos** → **Detalles** → tarjeta **Comisión** → campo **Tasa del vendedor**.

Establece un porcentaje para aplicar una tasa de comisión fija a todas las reservas de ese vendedor (cualquier vehículo sin anulación propia). Déjalo vacío para recurrir al nivel de descuento por volumen del vendedor o a la tasa global.

Úsalo para contratos de vendedor negociados individualmente, sin necesidad de modificar cada vehículo que publique.

---

## 📉 4. Niveles de descuento por volumen

**Ubicación:** Gestión de vendedores → pestaña **Comisión** → sección **Niveles de descuento por volumen**.

Los vendedores sin anulación manual reciben automáticamente un descuento sobre la tasa global cuando sus **ingresos netos liquidados** de los últimos 30 días superan un umbral. Siempre hay exactamente **3 niveles**: los umbrales y los importes de descuento (en puntos porcentuales) se pueden editar, pero no se pueden añadir ni eliminar niveles.

| Nivel predeterminado | Umbral de ingresos de 30 días | Descuento |
|---|---|---|
| 1 | 30.000 | −6 puntos |
| 2 | 15.000 | −4 puntos |
| 3 | 5.000 | −2 puntos |

Ejemplo: con los valores predeterminados anteriores, un vendedor cuyos ingresos liquidados de los últimos 30 días sean de 18.000 recibe el descuento del nivel 2 (−4 puntos) sobre la tasa global.

---

## 🌐 5. Tasa global

**Ubicación:** Gestión de vendedores → pestaña **Comisión** → sección superior.

La tasa predeterminada de toda la plataforma. Es el único nivel que siempre tiene un valor: es la base a la que recurre toda reserva cuando no se aplica ninguna anulación por vehículo, anulación por vendedor ni descuento por nivel. Al cambiarla se crea una nueva versión de la política de tasas; las reservas existentes ya acreditadas conservan la tasa con la que se calcularon originalmente (consulta [Pagos y libro contable](/docs/vendor/payouts-ledger) para saber cómo las instantáneas de tasas protegen las transacciones anteriores frente a cambios posteriores de tasa).

---

## 📐 6. Ejemplo práctico

Se registra una reserva de un vehículo cuyo vendedor no tiene anulación a nivel de vendedor, pero el propio vehículo tiene configurada una anulación de `4%`:

1. **Anulación por vehículo** → `4%` está presente → **se usa esta tasa**, no se consulta ningún nivel inferior.

Si ese mismo vehículo no tuviera anulación, pero el vendedor tuviera una anulación de `10%`:

2. **Anulación por vehículo** → vacía → pasa al siguiente.
3. **Anulación por vendedor** → `10%` está presente → **se usa esta tasa**.

Si ni el vehículo ni el vendedor tuvieran anulación, y los ingresos liquidados de 30 días del vendedor fueran de 20.000 (superando el nivel de 15.000):

4. **Anulación por vehículo** → vacía → pasa al siguiente.
5. **Anulación por vendedor** → vacía → pasa al siguiente.
6. **Nivel de descuento por volumen** → coincide con el nivel 2 → se usa la tasa global menos 4 puntos.

---

## Resumen de la sección
- La jerarquía siempre da como resultado un valor: un campo vacío significa «consulta el siguiente nivel», nunca «0 %».
- Las anulaciones por **vehículo** y por **vendedor** son para acuerdos puntuales negociados.
- Los **niveles** recompensan automáticamente a los vendedores de gran volumen, sin trabajo manual por vendedor.
- La **tasa global** es el recurso permanente y el único nivel que nunca puede estar vacío.

## Registro de cambios
| Fecha | Versión | Nota |
| :--- | :--- | :--- |
| 02.12.2026 | Pro 6.7.1 | El aviso de comisiones de vendedores sin registrar se oculta en un sitio sin vendedores. |
| 01.12.2026 | Pro 6.7.0 | La comisión se registra por cada pedido pagado cuando el pedido está En proceso (contra reembolso: Completado). El campo de tasa del vendedor está en la tarjeta Comisión del vendedor; ninguna pantalla configura una tasa por vehículo. |
| 18.11.2026 | Pro 6.5.0 | El crédito va al vendedor propietario del vehículo reservado; los vehículos propios del sitio no registran comisión. |
| 07.07.2026 | Sin publicar | Versión inicial: documenta las pantallas de administración de anulación por vehículo, anulación por vendedor y nivel de descuento por volumen. |
