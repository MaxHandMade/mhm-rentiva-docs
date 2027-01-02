---
slug: rentiva-pro-v6.10.0-release
title: "MHM Rentiva Pro 6.10.0 — Traslados pagados en el vehículo y páginas de vendedores en todos los idiomas"
authors: [maxhandmade]
tags: [release, rentiva, pro, transfer, multilingual]
date: 2027-01-02T16:00
---


Con la 6.10.0 un traslado se puede pagar en el vehículo, y se pregunta dónde se recoge al pasajero. Las páginas de vendedores responden en todos los idiomas de un sitio multilingüe. **Actualiza primero Pro y después [MHM Rentiva 6.10.0](/blog/rentiva-v6.10.0-release).** Pro 6.10.0 necesita MHM Rentiva 6.7.0 o posterior; la parte de idiomas, el pago en el vehículo y los reembolsos de un pedido compartido necesitan MHM Rentiva 6.10.0. Dos pasos de base de datos se ejecutan solos y conservan tus datos. Los sitios con licencia ven en la pantalla Plugins, debajo de MHM Rentiva Pro, que la 6.10.0 está disponible; descarga el ZIP desde tu cuenta de wpalemi.com y súbelo.

<!--truncate-->

## Traslados

- **Pago en el vehículo:** un nuevo tipo de pago para los traslados con tus propios vehículos. El visitante envía una solicitud, tú la apruebas y el pasajero paga en el vehículo. Está desactivado hasta que lo eliges; los vehículos de vendedores se pagan como antes.
- **La dirección del pasajero:** un traslado pide la dirección en cada extremo que no sea un aeropuerto. La ves en la pantalla de la reserva y en la lista de traslados.
- **Sugerencias de direcciones:** con tu propia clave de Geoapify, se sugieren direcciones mientras el pasajero escribe. El navegador del visitante nunca recibe la clave y Geoapify nunca recibe la dirección IP del visitante.
- **Una búsqueda que ofrece lo que se puede contratar:** sin horas pasadas ni vehículos en mantenimiento, y solo lugares unidos por una ruta. En un sitio con muchos vehículos responde en una fracción de segundo.
- **El equipaje en palabras claras:** las tarjetas dicen cuántas maletas grandes y pequeñas caben. Los pasajeros, el equipaje y el número de vuelo aparecen en el carrito, en el pedido y en sus correos.

Consulta [Ajustes de transferencias](/docs/core-configuration/transfer-settings).

## Vendedores e idiomas

- El directorio de vendedores y las páginas de vendedores tienen una dirección en cada idioma, y el menú de idiomas lleva al mismo vendedor.
- Dentro del menú de un plugin de idiomas, Pro parecía desactivado, porque la licencia tomaba el idioma de la dirección por otro sitio. Está corregido, y los sitios con licencia hoy la conservan.
- Pro se distribuye ahora en nueve idiomas además del inglés: el neerlandés, el polaco y el ruso son nuevos.

## Reservas

- Un cambio de vehículo, un retraso de vuelo o una venta guardados en el mismo momento ya no pueden poner dos reservas en un mismo vehículo.
- Cuando una reserva cancelada comparte su pedido con la reserva de otro vendedor, su parte no se reembolsa por sí sola; decides tú.
- Una ubicación puede tener una dirección, un número de teléfono, un horario y una posición en el mapa para los visitantes. Consulta [Ubicaciones](/docs/features-usage/locations).

---

**Dónde conseguirlo.** MHM Rentiva Pro está disponible en tu cuenta de [wpalemi.com](https://wpalemi.com). La actualización anterior está en las [notas de la versión Pro 6.9.1](/blog/rentiva-pro-v6.9.1-release).
