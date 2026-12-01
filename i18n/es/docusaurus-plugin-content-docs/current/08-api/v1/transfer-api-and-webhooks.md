---
id: transfer-api-and-webhooks
title: "Servicios de transferencia y flujos de webhooks"
sidebar_label: "API de transferencias y webhooks"
sidebar_position: 100
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Propósito
Esta página explica la estructura de operaciones asíncronas del módulo de transferencias, el proceso de añadir al carrito y el tráfico de comunicación mediante webhooks con servicios externos.
:::

# 🛣️ Servicios de transferencia y flujos de webhooks

A diferencia del módulo de alquiler, el módulo de transferencias incluye precios de punto a punto y cálculos de rutas personalizadas. Estos procesos se gestionan de forma híbrida mediante AJAX y la API REST.

---

## 🛒 1. Flujo de reserva de transferencias (frontend)

Las interacciones del lado del cliente se ejecutan mediante AJAX para lograr un alto rendimiento:

- **Acción:** `rentiva_transfer_add_to_cart`
- **Seguridad:** Se requiere la verificación de `rentiva_transfer_nonce`.
- **Modelo de datos:** Se añade al carrito de WooCommerce con una etiqueta `booking_type=transfer`.
- **Flujo de trabajo:** El tipo de vehículo seleccionado, el número de pasajeros y la información de la ruta se validan mediante `TransferPricingEngine` antes de reflejarse en el carrito.
- **Servicios adicionales:** `selected_addons` enumera los ID de los servicios adicionales elegidos y `addon_qty` asigna a cada ID de servicio adicional su cantidad. La cantidad se limita a la **Cantidad máxima** del servicio adicional; un servicio adicional opcional solicitado 0 veces se descarta, y una solicitud sin cantidades recibe una unidad de cada uno. La línea del carrito y del pedido muestra «Nombre × 2» cuando se elige más de una unidad.
- **Número de vuelo:** `flight_number` solo se lee cuando el lugar de recogida es un aeropuerto y la opción **Pedir el número de vuelo** está activada. Se guarda en la reserva en mayúsculas, con espacios simples y con un máximo de 16 caracteres.

---

## 📡 2. Mecanismo de webhooks y callbacks

La comunicación con los proveedores de pago externos y los socios de transferencias se gestiona mediante endpoints REST.

### Callback de pagos al proveedor y de reservas
- **Ruta:** `/mhm-rentiva/v1/payouts/{id}/callback`
- **Verificación:** Comprobación de firma basada en `HMAC-SHA256`.
- **Flujo:** Tras recibir una señal «Correcto» del servicio de pago, `TransferService` confirma la reserva y envía notificaciones a las partes implicadas (cliente/vendedor).

---

## 🏥 3. Comprobación del estado del sistema (endpoint de estado)

Proporciona observabilidad externa (monitorización) del sistema.

- **URL:** `/wp-json/mhm-rentiva/v1/health`
- **Casos de uso:** Monitorización de disponibilidad, pruebas de humo y comprobaciones de actividad tras CI/CD.
- **Datos devueltos:** Estado de las tablas de la base de datos, permisos de escritura del directorio `/tmp` y compatibilidad de la versión de PHP.

---

## 🛡️ 4. Seguridad y limitación de solicitudes

- **Límite general:** 30 solicitudes por minuto para los endpoints de búsqueda de transferencias.
- **Límite de callbacks:** Se aplican límites personalizados por identidad del PSP, no por IP.
- **Idempotencia:** Las solicitudes repetidas con el mismo ID de notificación no se procesan, pero se devuelve `200 OK`.

## Resumen de la sección
- El módulo de transferencias usa conjuntamente las capas AJAX (frontend) y REST (backend/externa).
- Todas las interacciones financieras están sujetas a una verificación basada en firma (`HMAC`).
- El endpoint `Health` permite monitorizar en tiempo real el estado operativo del sistema.

## Registro de cambios
| Fecha | Versión | Nota |
|---|---|---|
| 01.12.2026 | Pro 6.7.0 | Se han añadido a la solicitud de añadir al carrito las cantidades de servicios adicionales (`addon_qty`) y el número de vuelo. |
| 23.04.2026 | 4.27.2 | Se ha añadido la traducción al inglés. |
| 19.03.2026 | 4.21.2 | Se han añadido la integración de TransferPricingEngine, los detalles del endpoint de estado y el flujo de verificación HMAC. |
