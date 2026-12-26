---
id: vehicle-management
title: "Gestión de vehículos (Ajustes)"
sidebar_label: "Gestión de vehículos"
sidebar_position: 2
slug: /core-configuration/vehicle-management
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

La pestaña Gestión de vehículos reúne las reglas de reserva de tu flota: durante cuánto tiempo, con cuánta antelación y dónde se puede alquilar un vehículo. Accede a ella desde **MHM Rentiva > Ajustes > Gestión de vehículos**.

---

## 💰 Los precios están en el calendario de precios

Desde la versión 6.7.0 esta pestaña no tiene campos de precio. El multiplicador del precio base, los multiplicadores de los días de la semana (el antiguo multiplicador de fin de semana), las temporadas y los periodos especiales están en una sola página: [Calendario de precios](../03-features-usage/pricing-calendar.md). La actualización trasladó allí tus valores anteriores; los precios no han cambiado.

Los impuestos vienen de WooCommerce (**WooCommerce > Ajustes > Impuestos**).

---

## 📅 Ajustes de disponibilidad de vehículos

Aquí se definen las reglas que determinan durante cuánto tiempo y en qué condiciones los clientes pueden alquilar vehículos.

- **Duración mínima / máxima del alquiler:** el número mínimo y máximo de días que se pueden alquilar los vehículos (por defecto: 1 – 30 días). La regla se comprueba en el formulario de reserva, en el carrito y en el pago, en las reservas manuales y al editar una reserva. El personal puede hacer una excepción, consulta [Reservas](../03-features-usage/bookings.md).
- **Antelación máxima de reserva (días):** con cuánta antelación, desde hoy, pueden reservar los clientes (por ejemplo, 365 días).
- **Permitir reservas para el mismo día:** si se marca, los clientes pueden crear una solicitud de reserva para el día en curso (alquiler urgente).
- **Ubicación de alquiler predeterminada (alternativa):** si no se ha definido una ubicación específica para un vehículo o para el propietario del vehículo (vendedor), el sistema usa esta ubicación «alternativa».

Desde la 6.8.0, **Antelación máxima de reserva (días)** y **Permitir reservas para el mismo día** se comprueban también en el servidor, no solo en el calendario: en el formulario de reserva, en el precio, en las respuestas de disponibilidad (REST incluido), en la búsqueda, en el carrito y en el pago. Un alquiler que ha esperado en el carrito hasta que su fecha ya no se admite se quita con un mensaje. Una reserva hecha a tiempo y que aún retiene sus fechas se puede seguir pagando. Los traslados no se ven afectados.

Una reserva que tu personal introduce en la pantalla de reservas **no** tiene ese límite. Un administrador que usa el formulario público tiene el mismo límite que cualquier visitante.

---

### Resumen de la sección
- Define los precios en el [Calendario de precios](../03-features-usage/pricing-calendar.md).
- Usa los **límites de disponibilidad** para definir tus límites operativos (días mín./máx.).

### Registro de cambios
| Fecha | Versión | Nota |
| :--- | :--- | :--- |
| 27.12.2026 | 6.8.0 | Las reglas de reserva el mismo día y con antelación se comprueban en el servidor en todas las vías del cliente. |
| 23.12.2026 | 6.7.0 | Los campos de precio pasan al calendario de precios; los límites de días se comprueban en todas las vías. |
| 23.04.2026 | 4.27.2 | Se ha añadido la traducción al inglés. |
| 19.03.2026 | 4.21.2 | Se ha creado la documentación de Gestión de vehículos (Ajustes) a partir de una captura de pantalla del panel y del análisis del código. |
