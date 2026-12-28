---
slug: rentiva-pro-v6.9.1-release
title: "MHM Rentiva Pro 6.9.1 — Informes listos para el pago en la recogida y textos que conservan sus líneas"
authors: [maxhandmade]
tags: [release, rentiva, pro, reports]
date: 2026-12-29T12:00
---


La 6.9.1 prepara Pro para el tipo de pago **Pago en la recogida** de [MHM Rentiva 6.9.0](/blog/rentiva-v6.9.0-release). **Actualiza Pro antes de activar ese tipo de pago.** Pro 6.9.1 necesita MHM Rentiva 6.7.0 o posterior, así que puedes actualizar los dos en cualquier orden. No se ejecuta ningún paso de base de datos. Los sitios con licencia ven en la pantalla Plugins, debajo de MHM Rentiva Pro, que la 6.9.1 está disponible; descarga el ZIP desde tu cuenta de wpalemi.com y súbelo.

<!--truncate-->

## El ingreso cuenta cuando el dinero ha llegado

Los informes, los importes de los clientes y la actividad de un vendedor cuentan una reserva que se paga en la recogida **cuando se marca su pago**, no cuando se aprueba la solicitud. Las demás reservas cuentan como antes.

El ajuste **Pago en la recogida** indica ahora también que los vehículos de vendedores y los traslados se pagan como siempre. Consulta [Pago en la recogida](/docs/core-configuration/payments#pay-at-pickup).

## Tus textos conservan sus líneas

El acuerdo de vendedor, la dirección de la empresa en los extractos y el pie del extracto ya no pierden sus saltos de línea cuando se guardan todos los ajustes a la vez, por ejemplo con el asistente de configuración. Si un texto ya se convirtió en una sola línea larga, añade de nuevo los saltos y guarda.

## PHP 8.2

Pro pide ahora PHP 8.2 o posterior, igual que MHM Rentiva desde la 6.7.1.

---

**Dónde conseguirlo.** MHM Rentiva Pro está disponible en tu cuenta de [wpalemi.com](https://wpalemi.com). La actualización anterior está en las [notas de la versión Pro 6.9.0](/blog/rentiva-pro-v6.9.0-release).
