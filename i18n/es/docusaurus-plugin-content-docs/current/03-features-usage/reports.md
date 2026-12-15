---
id: reports
title: "Informes"
sidebar_position: 11
slug: /features-usage/reports
---
![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Función Pro
Esta página documenta una función del complemento **MHM Rentiva Pro**. No forma parte de la edición
gratuita Lite de WordPress.org y requiere tener Pro instalado junto a Lite, además de una licencia válida.
Consulta [Ediciones: Lite frente a Pro](/docs/) para ver la división completa, o consigue Pro en [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

Informes convierte tus reservas en cifras y gráficos. Ábrelo desde **MHM Rentiva > Informes**. Tiene cinco pestañas (Resumen, Ingresos, Reservas, Vehículos, Clientes) y un único control de **Periodo** que se aplica a todas ellas.

:::caution Diferencia Lite / Pro
La pantalla **Informes** viene con MHM Rentiva Pro y se abre cuando tu licencia incluye la función de informes avanzados. Lite no tiene pantalla de Informes; el escritorio de Lite tiene sus propias tarjetas de estadísticas, su gráfico de ingresos y sus próximas operaciones.
:::

:::info Las cifras pueden diferir de las de la 6.6.0
Ahora varias cifras se calculan de otra forma (consulta [Cómo se calcula cada cifra](#how-figures-are-computed)). Para el mismo periodo, el promedio diario, la ocupación media, los días alquilados, los ingresos por vehículo y los clientes nuevos pueden diferir de lo que mostraba la 6.6.0. Las cifras nuevas son las correctas.
:::

---

## El periodo

El control de **Periodo** está junto a las pestañas. Elige **Últimos 7 días**, **Últimos 30 días**, **Últimos 90 días**, **Este año** o **Rango personalizado…** (elige **Desde** y **Hasta** y, después, **Aplicar**). La pantalla se abre con los últimos 90 días.

- Un periodo es una serie de días naturales de tu sitio, **con el primer y el último día incluidos**.
- La pestaña y el periodo elegidos se guardan en la dirección de la página, así que puedes guardar una vista en marcadores o compartir su enlace.
- La primera tarjeta de la mayoría de las pestañas muestra la variación respecto al **periodo anterior**: el periodo de la misma duración inmediatamente anterior. Si nada contó como ingreso en ese periodo anterior, la tarjeta indica que no hay nada con qué comparar en lugar de mostrar un porcentaje.
- Si no se hizo ninguna reserva en el periodo, el Resumen lo indica, te dice cuándo se hizo la primera reserva y ofrece **Volver a los últimos 90 días**.

## Las pestañas

- **Resumen:** tarjetas de Ingresos, Reservas (con el número de completadas y canceladas), Ocupación media y Clientes; ingresos mensuales, estado de las reservas, los cinco vehículos que más ingresan e ingresos por método de pago. Los enlaces llevan al informe completo de cada parte.
- **Ingresos:** tarjetas de Ingresos totales, Promedio diario, Por reserva y Cancelado. Un gráfico de ingresos que puedes agrupar por **Día**, **Semana** o **Mes**, los ingresos por método de pago (con la cuota de cada método) y una tabla de ingresos cancelados por día.
- **Reservas:** tarjetas de Reservas, Tasa de cancelación, Alquiler medio y Pendiente de aprobación; reservas por estado (cada recuento abre las reservas con ese estado), por día de la semana y por hora del día.
- **Vehículos:** tarjetas de Vehículos, Ocupación media, Ingresos por vehículo con ingresos y El que más ingresa; una tabla de vehículos que se puede ordenar y en la que se puede buscar (filtro por categoría; reservas, días alquilados, ocupación, ingresos) y una tabla por categoría.
- **Clientes:** tarjetas de Clientes, Alquilaron de nuevo, Gasto medio y Clientes nuevos; los clientes que más gastan, dos grupos por gasto y un resumen Nuevos / Alquilaron de nuevo. La pantalla muestra solo los nombres de los clientes: las direcciones de correo electrónico ya no se envían al navegador y la ruta REST de Informes no las devuelve.

![Informes, pestaña Resumen](/img/docs/screens/reports-overview.webp)

*Informes > Resumen: control de periodo, tarjetas de resumen y gráficos*

![Informes, pestaña Ingresos](/img/docs/screens/reports-revenue.webp)

*Informes > Ingresos: media diaria, ingreso por reserva, ingresos cancelados y tabla por método de pago*

### Gráficos y tablas

Cada gráfico tiene un resumen en texto para lectores de pantalla, y **Mostrar como tabla**, debajo de él, abre las mismas cifras en forma de tabla.

![Informes, pestaña Vehículos](/img/docs/screens/reports-vehicles-table.webp)

*Informes > Vehículos: tabla de vehículos con reservas, días alquilados, ocupación e ingresos*

---

## Cómo se calcula cada cifra {#how-figures-are-computed}

Definiciones breves, tal como las calcula ahora el plugin.

**Qué cuenta como ingreso:** el precio total de las reservas con el estado **Confirmado** o **Completado**. Las reservas canceladas, reembolsadas, pendientes y no pagadas no son ingresos. Los ingresos se asignan al día en que **se hizo la reserva**, no al día de recogida.

| Cifra | Definición |
| :--- | :--- |
| **Ingresos totales** | La suma de las reservas con ingresos hechas en el periodo. |
| **Promedio diario** | Los ingresos totales divididos entre **todos los días del periodo**, incluidos los días sin ingresos. (La 6.6.0 dividía solo entre los días con ingresos). |
| **Por reserva** | Los ingresos totales divididos entre el número de reservas con ingresos. |
| **Cancelado** | El precio de las reservas canceladas hechas en el periodo. No se cuenta como ingreso. |
| **Método de pago** | El método registrado en la reserva. Una reserva confirmada sin una vía de pago registrada aparece como **No registrado**. |
| **Reservas** | Las reservas **hechas** en el periodo, sea cual sea su estado. |
| **Tasa de cancelación** | Las reservas canceladas divididas entre todas las reservas hechas en el periodo. |
| **Alquiler medio** | La duración media, en días, desde la recogida hasta la devolución. |
| **Pendiente de aprobación** | Las reservas en estado Pendiente: a la espera de tu confirmación. |
| **Días alquilados** (por vehículo) | Los días del periodo durante los que una reserva pendiente, confirmada, en curso o completada ocupa el vehículo. La estancia se recorta al periodo y cuenta cada día iniciado, así que **se cuenta el último día del periodo**. Las reservas canceladas y reembolsadas no ocupan ningún vehículo. |
| **Ocupación** (por vehículo) | Los días alquilados divididos entre los días del periodo. |
| **Ocupación media** | La ocupación media de **todos los vehículos publicados**, incluidos los que no se alquilaron nunca en el periodo. (La 6.6.0 los excluía). |
| **Ingresos por vehículo** | Los ingresos de las reservas hechas en el periodo para ese vehículo. El total abarca todos los vehículos; ya no se detiene en 20. |
| **Ingresos por vehículo con ingresos** | Los ingresos por vehículo divididos entre el número de vehículos que generaron algún ingreso en el periodo. |
| **El que más ingresa** | El vehículo con más ingresos en el periodo. |
| **Clientes** | Los clientes, contados por dirección de correo electrónico, con una reserva con ingresos hecha en el periodo. |
| **Alquilaron de nuevo** | La proporción de esos clientes que hicieron **más de una** reserva con ingresos en el periodo. |
| **Gasto medio** | El gasto total dividido entre el número de clientes. Las reservas canceladas no son gasto. |
| **Clientes nuevos** | Los clientes cuya **primera** reserva con ingresos de la historia cae en el periodo. (La 6.6.0 también contaba a los clientes recurrentes). Un mismo cliente puede ser nuevo y haber alquilado de nuevo. |
| **Grupos por gasto** | **Gasto alto**: gastaron 5.000 o más en el periodo; **Habitual**: gastaron desde 1.000 hasta 5.000. Los importes están en tu moneda y, por ahora, son fijos. |

:::note Pestaña Clientes
Los totales, los grupos y los recuentos de nuevos / repiten abarcan a todos los clientes del periodo (antes de Pro 6.7.2, solo los 100 que más gastaron). La lista muestra los 50 primeros.
:::

:::info Eliminado
La cifra de «distribución regional» siempre estaba vacía. Ya no se muestra y se elimina de los datos del informe en la 7.0.
:::

---

<div style={{ border: '1px solid #e5e7eb', padding: '20px', borderRadius: '8px', background: '#f9fafb', marginBottom: '20px' }}>
  <strong>IMAGEN: PANELES DE INFORMES Y ANALÍTICA</strong><br/>
  <em>mhm-rentiva-reports-all-tabs</em>
</div>

---

### Resumen de la sección
- Un único control de **Periodo** controla todas las pestañas; la primera tarjeta de la mayoría de las pestañas compara con el periodo anterior.
- Los ingresos son las reservas en estado Confirmado y Completado, asignadas al día en que se hicieron.
- Los gráficos tienen un resumen para lectores de pantalla y una versión en tabla.

## Para desarrolladores

La pantalla es una página de React. Sus datos proceden de `GET /wp-json/mhm-rentiva/v1/reports` (parámetros `tab`, `start_date`, `end_date`; `manage_options` es obligatorio). El bloque `kpis` de cada pestaña contiene el valor de cada tarjeta y la misma cifra para el periodo `previous` (`null` cuando no hay nada con qué comparar). La ruta no devuelve las direcciones de correo electrónico de los clientes.

---

### Registro de cambios
| Fecha | Versión | Nota |
| :--- | :--- | :--- |
| 15.12.2026 | Pro 6.8.1 | Los recuentos antes de un sustantivo (días, reservas, vehículos) y el mensaje de longitud mínima usan singular y plural en todos los idiomas incluidos. |
| 03.12.2026 | Pro 6.7.2 | Las cifras de la pestaña Clientes abarcan a todos los clientes del periodo. |
| 01.12.2026 | Pro 6.7.0 | Informes reconstruido: un único control de periodo, comparación con el periodo anterior, gráficos con versión en tabla. Documentada la definición de cada cifra; corregidos el promedio diario, la ocupación media, el último día, el total de ingresos por vehículo y los clientes nuevos. |
| 09.11.2026 | 6.3.1 | Corrección: la nota Lite / Pro ahora dice lo correcto: la pantalla Informes es un módulo Pro; el gráfico de ingresos y las próximas operaciones del escritorio están en Lite. |
| 12.05.2026 | 4.49.0 | Corrección para móvil del apilado vertical del filtro de fechas (punto de corte de 782px). |
| 11.05.2026 | 4.48.0 | Diseño para móvil de la cuadrícula de estadísticas en 2 columnas. |
| 06.05.2026 | 4.37.x | Migración completa a SPA de React con Chart.js. Eliminados 9 archivos PHP/JS heredados. ReportsRestController + 5 componentes de pestaña. |
| 23.04.2026 | 4.27.2 | Documentación sincronizada con la versión actual del plugin. |
| 27.03.2026 | 4.23.0 | Documentados la restricción Lite/Pro (gráfico de ingresos + próximas operaciones), el diseño en cuadrícula 2x2 del widget de estadísticas, las correcciones de zona horaria (`wp_date`), el conjunto de datos de cancelaciones y la corrección del prefijo de la clave de caché. |
| 19.03.2026 | 4.21.2 | Página de Informes actualizada según la interfaz real con 5 pestañas y todos los detalles de los gráficos. |
| 26.02.2026 | 4.21.0 | Versión inicial creada. |