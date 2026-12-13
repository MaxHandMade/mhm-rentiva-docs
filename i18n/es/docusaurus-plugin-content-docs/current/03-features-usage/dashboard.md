---
id: dashboard
title: "Escritorio"
sidebar_label: "Escritorio"
sidebar_position: 2
slug: /features-usage/dashboard
---

![Versión](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Documentación](https://img.shields.io/badge/docs-usage_guide-0f766e?style=flat-square) ![Actualizado](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

El Escritorio muestra tu negocio de un vistazo: cifras de reservas, lo que aún se adeuda, los próximos siete días y accesos rápidos. Accede a él desde **MHM Rentiva > Escritorio**. El título de la página es «Escritorio» con el subtítulo «MHM Rentiva · Resumen».

![Escritorio de MHM Rentiva](/img/docs/screens/dashboard.webp)

Los avisos de administración aparecen bajo el título de la página, como en todas las pantallas de MHM Rentiva. Los avisos propios de WordPress sobre actualizaciones, mantenimiento y versión de PHP también se muestran aquí (antes de la 6.6.0 estaban ocultos). Cuando un pago restante en línea requiere una decisión (una deuda impagada tras la recogida, una retención que ha caducado, un pago que llegó después de una cancelación, etc.), un aviso aquí cuenta las reservas y enlaza a ellas; consulta [Pago restante](../02-core-configuration/payments.md#remaining-payment). En un móvil, las tablas anchas como **Reservas recientes** se desplazan dentro de su propio cuadro en lugar de ensanchar la página.

---

## 📊 Tarjetas de resumen

En la parte superior hay cuatro tarjetas. Muestran cifras históricas junto con la cifra de este mes y la variación respecto al mes anterior:

- **Total de reservas:** todas las reservas excepto las canceladas y reembolsadas, con el recuento de este mes.
- **Valor de las reservas:** el precio de las reservas confirmadas, en curso y completadas. Es el importe reservado, no el dinero cobrado; lo que aún se adeuda aparece en el cuadro **Pagos**.
- **Vehículos activos:** los vehículos actualmente activos, sobre tu total.
- **Alquileres de este mes:** el número de clientes distintos que han hecho una reserva este mes (no se cuentan las reservas canceladas ni reembolsadas).

:::info Cambiado en 6.4.0
Las reservas canceladas y reembolsadas ya no se cuentan en **Total de reservas**, en el recuento de este mes ni en **Alquileres de este mes**; aparecen en el cuadro **Estados de las reservas**. La tarjeta «Ingresos totales» es ahora **Valor de las reservas**, y se ha eliminado el selector «Últimos 30 días» de la esquina superior derecha, que no funcionaba.
:::

---

## 📈 Gráficos y listas

- **Valor de nuevas reservas (últimos 7 días):** un gráfico de barras con el importe reservado por día durante los últimos siete días, con el total bajo **Esta semana**. Los días se cuentan por la fecha de creación de la reserva, no por la fecha del alquiler. Los números del eje del gráfico siguen el idioma del administrador.
- **Reservas recientes:** las últimas reservas, de la más reciente a la más antigua según su creación, con las columnas Vehículo, Cliente, Fecha, Importe y Estado, y paginación **← Anterior / Siguiente →**.
- **Próximas operaciones:** alquileres (vehículo, matrícula, fechas de recogida → devolución, cliente y estado) y transferencias (Pro) que empiezan en los próximos 7 días («No hay operaciones previstas para los próximos 7 días.» cuando no hay ninguna).
- **Estados de las reservas:** el número de reservas en cada estado, incluidas las canceladas y reembolsadas.
- **Pagos:** dos cifras.
  - **Pago pendiente:** lo que las reservas aún adeudan, calculado igual que lo muestra la columna **Pago** de la lista de reservas: el saldo restante tras un anticipo, las reservas que no se han pagado en absoluto (incluidas las reservas sin conexión) y las reservas en espera de pago. Las reservas canceladas, reembolsadas y pagadas por completo no adeudan nada.
  - **Anticipo (retenido):** anticipos de reservas confirmadas y en curso que se cobraron como anticipo.

---

## ⚡ Acciones rápidas

Accesos directos a **Añadir nueva reserva**, **Todas las reservas**, **Añadir nuevo vehículo**, **Todos los vehículos**, **Ajustes**, **Clientes** y **Servicios adicionales** (desde la 6.6.0, este último abre la pantalla de servicios adicionales). MHM Rentiva Pro añade accesos directos a sus propias pantallas (Informes, Vendedores, Mensajes, Exportar); cada uno aparece solo cuando tu licencia incluye esa funcionalidad.

---

## Lite y Pro

Todos los cuadros del escritorio funcionan en Lite. Ningún cuadro está reservado para Pro.

---

### Resumen de la sección
- Las tarjetas y los cuadros cuentan lo que se ha **reservado**; **Pago pendiente** muestra lo que aún se adeuda.
- Las reservas canceladas y reembolsadas se excluyen de los totales y se muestran en **Estados de las reservas**.
- El escritorio es la primera pantalla que ves tras instalar el plugin.

### Registro de cambios
| Fecha | Versión | Nota |
| :--- | :--- | :--- |
| 14.12.2026 | 6.6.0 | Los avisos de actualización, mantenimiento y PHP de WordPress se muestran en las pantallas del plugin; el acceso directo a Servicios adicionales abre la pantalla de servicios adicionales. |
| 02.12.2026 | 6.5.1 | El eje numérico del gráfico sigue el idioma del administrador. |
| 01.12.2026 | 6.5.0 | Avisos bajo el título, avisos de pago restante, diseño para móvil. |
| 18.11.2026 | 6.4.0 | Escritorio reescrito para la pantalla actual: tarjeta Valor de las reservas, las reservas canceladas ya no se cuentan, Pago pendiente incluye saldos de anticipos y reservas sin conexión impagadas, primero las reservas creadas más recientemente, eliminado el selector «Últimos 30 días». |
| 09.11.2026 | 6.3.1 | Corrección: el gráfico de ingresos y Próximas operaciones no son exclusivos de Pro; todos los widgets del escritorio funcionan en Lite. Se indican los accesos rápidos de Pro. |
| 10.05.2026 | 4.36.0 | Migración completa a SPA con React. Eliminados los widgets PHP antiguos. |
| 19.03.2026 | 4.6.3 | Guía del escritorio actualizada con métricas reales de la interfaz. |
