---
title: "Lista de reservas del vendedor"
description: "Guía de uso y referencia técnica del shortcode de bandeja de reservas del lado del vendedor: muestra todas las reservas realizadas sobre los vehículos del vendedor actual."
sidebar_position: 28
---
![Versión](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Actualizado](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Función Pro
Esta página documenta una funcionalidad del complemento **MHM Rentiva Pro**. No forma parte de la edición gratuita
Lite de WordPress.org y requiere tener Pro instalado junto a Lite, además de una licencia válida.
Consulta [Ediciones: Lite frente a Pro](/docs/) para ver la división completa, o consigue Pro en [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Propósito
Esta página documenta el shortcode `[rentiva_vendor_bookings]`: la bandeja de entrada del lado del vendedor que muestra todas las reservas que los clientes han hecho sobre los vehículos del vendedor actual. No está pensado para colocarse en páginas públicas; el panel del vendedor tiene su propia pestaña de reservas.
:::

# 📥 Reservas del vendedor (bandeja del panel del vendedor)

## Contenido
- Qué es este shortcode
- Autenticación y control por rol
- Uso en el frontend
- Referencia de atributos
- Estados vacíos
- Dónde encaja en el panel del vendedor

## Qué es este shortcode

`[rentiva_vendor_bookings]` es un **widget de panel exclusivo para vendedores**. El usuario que ha iniciado sesión debe tener el rol `rentiva_vendor`; de lo contrario, el shortcode devuelve una cadena vacía. La salida es una lista de entradas `mhmrentiva_booking` cuyo vehículo asociado tiene un `post_author` que coincide con el usuario actual; dicho de otro modo, todas las reservas que un cliente ha hecho sobre un coche propiedad de este vendedor.

**No** es la lista de «mis reservas» del lado del cliente (para eso está `[rentiva_my_bookings]`). «Mis reservas» del cliente lee las reservas que **ha hecho el usuario actual**; las reservas del vendedor leen las reservas de **los vehículos que son propiedad del usuario actual**. Son shortcodes separados a propósito, porque las consultas del lado del vendedor también tienen que mostrar la identidad del cliente, mientras que las del lado del cliente muestran el vehículo y el vendedor.

El panel del vendedor ya no lo utiliza (ver más abajo). Si estás creando una página de vendedor personalizada, puedes insertar este shortcode en una página restringida a Pro según lo necesites.

## Autenticación y control por rol

Dos capas protegen la salida:

1. **Requiere autenticación.** `requires_auth = true` en el registro: los visitantes que no han iniciado sesión ven un aviso de «error de autenticación» a través del filtro `mhmrentiva_shortcode_auth_error` (por defecto: «Accede para ver este contenido.»).
2. **Requiere rol.** El controlador sale con `error => 'not_vendor'` cuando el usuario actual no tiene el rol `rentiva_vendor`. La plantilla no muestra nada en ese caso.

El control de Pro se **hereda de la página**: lo habitual es colocarlo en una página para vendedores, que requiere la función Pro `vendor_marketplace`. Los vendedores de Lite no tienen acceso a la página del panel de entrada.

## Uso en el frontend

```shortcode
[rentiva_vendor_bookings]
```

El shortcode solo lee un atributo, `limit`:

```shortcode
[rentiva_vendor_bookings limit="10"]
```

El flujo de la consulta:

1. Obtiene todos los ID de `mhmrentiva_vehicle` propiedad del vendedor actual (`post_author = $user_id`, `post_status` en `[publish, pending]`).
2. Ejecuta una consulta `mhmrentiva_booking` que se une a esos ID de vehículo mediante el meta `_mhmrentiva_vehicle_id`.
3. Muestra la lista resultante con la identidad del cliente, el vehículo, las fechas y el estado.

La paginación se realiza en el servidor y lee `?paged=N` de la petición.

## Referencia de atributos

| Atributo | Por defecto | Tipo | Propósito |
| :--- | :--- | :--- | :--- |
| `limit` | `10` | int | Número de reservas que se muestran por página. |

## Estados vacíos

| Estado | Resultado |
| :--- | :--- |
| Vendedor sin vehículos propios | Lista vacía con la indicación «todavía no hay inventario» |
| Vendedor con vehículos pero sin reservas | Lista vacía con la indicación «todavía no hay reservas» |
| Usuario que no es vendedor | Cadena vacía (sin aviso) |
| Usuario sin sesión iniciada | Aviso de error de autenticación (filtrado mediante `mhmrentiva_shortcode_auth_error`) |

## Dónde encaja en el panel del vendedor

El panel del vendedor ya no genera su pestaña **Reservas** a partir de este shortcode: el panel tiene su propia pestaña de reservas (Todas, Próximas, Pasadas, Canceladas y una página de **Detalles** por cada reserva), descrita en [Gestión de vendedores](/docs/vendor/vendor-management#vendor-panel). `[rentiva_vendor_bookings]` sigue disponible como lista sencilla para una página personalizada destinada a vendedores con sesión iniciada.

El equivalente del lado del cliente es `[rentiva_my_bookings]` ([referencia](./my-bookings)): ese trabaja sobre el meta `_mhmrentiva_customer_user_id`, mientras que este trabaja sobre el autor del vehículo.

## Ver también

- [Shortcode del libro de cuentas del vendedor](./vendor-ledger): lista de transacciones financieras del vendedor
- [Formulario de solicitud de vendedor](./vendor-apply): alta de vendedores
- [Perfil público del vendedor](./vendor-profile): la página pública de confianza
- [Shortcode de «mis reservas» del cliente](./my-bookings): el equivalente del lado del cliente (con otro flujo de consulta)
- [Alta de vendedores](/docs/vendor/onboarding): guía operativa
