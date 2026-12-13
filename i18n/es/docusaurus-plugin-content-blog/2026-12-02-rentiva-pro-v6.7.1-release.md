---
slug: rentiva-pro-v6.7.1-release
title: "MHM Rentiva Pro 6.7.1 — Una dirección de perfil para los vendedores aprobados, el vendedor en las tarjetas de vehículo y extractos de pago que muestran los reembolsos en su propia línea"
authors: [maxhandmade]
tags: [release, rentiva, pro, vendor, payouts, license]
date: 2026-12-02T12:30
---

6.7.1 es una actualización pequeña para el marketplace de vendedores. Un vendedor que apruebas recibe ahora su dirección de perfil, de modo que su tarjeta del directorio enlaza con su página, y un vendedor aprobado conserva el rol de vendedor cuando guardas su perfil de usuario. Las tarjetas de vehículos de alquiler muestran al vendedor, y el extracto de pago lista los reembolsos a clientes en una línea propia. **Actualiza primero MHM Rentiva (Lite) a la 6.5.1 y después Pro:** junto a una versión anterior de Lite, Pro 6.7.1 se desactiva con un aviso. Pro no ejecuta ningún paso de base de datos en esta actualización. Los sitios con licencia ven una línea «6.7.1 está disponible» bajo MHM Rentiva Pro en la pantalla de Plugins; descarga el ZIP desde tu cuenta de wpalemi.com y súbelo.

<!--truncate-->

## Vendedores

- **Aprobar a un vendedor le da su dirección de perfil,** de modo que la tarjeta del vendedor en el directorio enlaza con su página.
- **Un vendedor aprobado o reactivado conserva el rol de vendedor** cuando un administrador guarda su perfil de usuario.
- **Las tarjetas de vehículos de alquiler muestran al vendedor:** una etiqueta **Concesionario**, el nombre del vendedor como enlace y su valoración.
- **Libro mayor del vendedor:** la columna **Estado** está traducida.
- **Pantalla de solicitud de vendedor:** **Acuerdo aceptado** muestra la hora en la zona horaria del sitio.
- **El aviso «No se están registrando las comisiones de los vendedores»** se oculta en un sitio sin vendedores.

## Extractos de pago

- **Los reembolsos a clientes son una línea aparte, «Reembolsos del periodo»,** y ya no cuentan como penalizaciones. Los extractos anteriores muestran cada reembolso una sola vez. Los totales no cambian.

## Ubicaciones

- **Ubicaciones > Último traslado** muestra la fecha de la última reserva de traslado.

## Licencia

- **La comprobación del sitio durante la activación** responde únicamente con el hash del sitio. La constante `MHM_RENTIVA_LICENSE_PING_SECRET` ya no se lee, así que puedes quitarla de `wp-config.php`.

## Editores

- **Mensajes:** la opción **Ocultar navegación** se quita de los editores. No tenía efecto, y las páginas existentes no cambian.
