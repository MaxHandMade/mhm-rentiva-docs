---
slug: rentiva-pro-v6.7.2-release
title: "MHM Rentiva Pro 6.7.2 — Comisiones de vendedores registradas con la licencia caducada, reservas pagadas que se quedan con su vendedor y correcciones de correos e informes"
authors: [maxhandmade]
tags: [release, rentiva, pro, vendor, security, reports]
date: 2026-12-03T12:30
---

La 6.7.2 mantiene completa la cuenta de un vendedor. Las comisiones se registran mientras la licencia está caducada o se está renovando, una reserva pagada se queda con su vendedor y un pedido contra reembolso devuelto a Procesando retiene su comisión. Los correos guardados de Pro imprimen los valores de las etiquetas como texto, y el informe de clientes cuenta a todos los clientes. **Actualiza primero MHM Rentiva (Lite) a la 6.5.2 y después Pro:** junto a una Lite anterior, Pro 6.7.2 se desactiva con un aviso. Pro no ejecuta ningún paso de base de datos en esta actualización. Los sitios con licencia ven una línea «6.7.2 está disponible» bajo MHM Rentiva Pro en la pantalla de Plugins; descarga el ZIP desde tu cuenta de wpalemi.com y súbelo.

<!--truncate-->

## Comisiones de vendedores

- **Registradas con la licencia caducada.** Mientras Pro está activo, los abonos, reembolsos y retenciones se registran aunque la licencia haya caducado o se esté renovando, así que las ganancias del vendedor están completas cuando renuevas. Los pagos (solicitudes de pago, extractos, liberación del saldo, el panel del vendedor) siguen necesitando la licencia. Los pedidos pagados mientras Pro está desactivado no se registran.
- **El resto sigue en línea** en el vehículo de un vendedor mientras la licencia está caducada, igual que con licencia.
- **Una reserva pagada se queda con su vendedor.** Una reserva con dinero comprometido puede moverse a los demás vehículos del mismo vendedor, no al vehículo de otro vendedor: «Una reserva pagada no se puede mover al vehículo de otro vendedor. Cancélala y crea una reserva nueva.». Requiere MHM Rentiva 6.5.2.
- **Contra reembolso devuelto a Procesando.** Un pedido que pasa de Completado a Procesando retiene la comisión del vendedor, con una nota del pedido para liberarla solo cuando se reciba el pago. Al completar de nuevo el pedido se libera.
- **Panel del vendedor:** una comisión pendiente se libera 7 días después del pago; el panel decía que se liberaba al terminar el alquiler.

## Seguridad

- **Los cuerpos de correo guardados de Pro** (correos de vendedores, mensajes, pagos y vehículos) imprimen como texto los valores de las etiquetas, como el nombre de un cliente o un mensaje. Requiere MHM Rentiva 6.5.2.

## Vendedores, informes y la página de licencia

- **Avatares de vendedores:** el avatar de iniciales es un archivo real en `uploads/mhm-rentiva-avatars/`. El avatar de la cabecera de un vendedor con sesión iniciada ya no aparece como imagen rota, y los datos estructurados de la tienda del vendedor ya no llevan una dirección `data:` como imagen.
- **Informe de clientes:** en un sitio con más de 100 clientes, los totales, los grupos y los recuentos de nuevos / repiten abarcan a todos los clientes del periodo. La lista muestra los 50 primeros.
- **Página de licencia:** al abrir **Desactivar en este sitio** el texto de la tarjeta de traslado ya no se estrecha; la confirmación se abre debajo.

## Para desarrolladores

- **Filtro** `mhmrentiva_pro_unpaid_processing_methods( array $methods, WC_Order $order )`: métodos de pago con los que **Procesando** significa que el dinero aún no se ha cobrado (por defecto `cod`). Siguen las reglas de contra reembolso descritas arriba.
- **Eliminado:** el atributo `hide_nav` sin uso de `[rentiva_vendor_bookings]`. Las páginas que lo usan se muestran como antes.

---

**Dónde conseguirlo.** MHM Rentiva Pro está disponible en tu cuenta de [wpalemi.com](https://wpalemi.com). La actualización anterior está en las [notas de la versión Pro 6.7.1](/blog/rentiva-pro-v6.7.1-release).
