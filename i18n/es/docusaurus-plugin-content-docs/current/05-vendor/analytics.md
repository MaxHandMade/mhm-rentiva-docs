---
id: analytics
title: "Analítica del vendedor"
sidebar_label: "Analítica"
sidebar_position: 20
---

![Versión](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Actualizado](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Función Pro
Esta página documenta una funcionalidad del complemento **MHM Rentiva Pro**. No forma parte de la edición gratuita
Lite de WordPress.org y requiere tener Pro instalado junto a Lite, además de una licencia válida.
Consulta [Ediciones — Lite vs Pro](/docs/) para ver la división completa, o consigue Pro en [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Propósito
MHM Rentiva ofrece a los vendedores inteligencia de negocio (Business Intelligence) en tiempo real. Este documento explica los cálculos de las tarjetas KPI, el análisis de tendencias y las estrategias de agregación de datos a nivel de base de datos.
:::

# 📊 Sistema de analítica e informes

La **única fuente de verdad** para la analítica financiera es la tabla Ledger (libro contable). La analítica operativa se calcula de forma dinámica en función de los estados de las reservas.

---

## 🏗️ 1. Estrategia de agregación de datos (`AnalyticsService`)

`AnalyticsService` trabaja sobre la tabla Ledger utilizando los filtros `status = 'cleared'` y `vendor_id`.

### Métricas financieras
- **Ingresos netos:** la suma de las entradas `commission_credit` (positivas) y `commission_refund` (negativas) dentro de un intervalo de fechas determinado.
- **Valor medio de reserva (ABV):** los ingresos netos totales divididos entre el número de valores `booking_id` distintos.

### Métricas operativas
- **Tasa de ocupación:** `(Rented Days / Total Available Days) * 100`.
- **Tasa de cancelación:** `(Cancelled Bookings / Total Requests) * 100`.

---

## 📉 2. Análisis de crecimiento y tendencias

El sistema calcula las tasas de crecimiento comparando el intervalo de fechas seleccionado con el periodo equivalente anterior.

### Modelo de cálculo
`Growth = ((Current Period - Previous Period) / Previous Period) * 100`

**Detalles técnicos:**
- **Ventana reflejada:** si se seleccionan los últimos 7 días, se utilizan como referencia los 7 días anteriores (sin solapamiento).
- **Protección contra la división entre cero:** si los ingresos del periodo anterior son 0, la tasa de crecimiento devuelve `NULL` en lugar de `0%`. En la interfaz se muestra como «—».

---

## 📈 3. Estructura de datos de los minigráficos (sparklines)

El método `get_sparkline_data()` se utiliza para los gráficos de tendencias del escritorio.

- **Relleno de huecos:** las fechas sin actividad que la base de datos devuelve vacías se rellenan automáticamente con `0.0` en el lado de PHP.
- **Normalización UTC:** todas las agrupaciones por fecha usan la función `DATE()` de MySQL sobre UTC para evitar desfases de zona horaria.

---

## ⚡ 4. Rendimiento y caché (`MetricCacheManager`)

Los datos de analítica implican consultas SQL costosas, por lo que se utiliza un mecanismo de caché de varias capas.

| Capa | Duración | Invalidación |
|---|---|---|
| **Transients** | 15 minutos | Nueva reserva, confirmación de pago o cambio de estado. |
| **Caché de objetos** | Por sesión | Sin nuevas consultas al cambiar de pestaña en el escritorio. |
| **Omisión** | — | La caché se desactiva en las búsquedas con intervalos de fechas personalizados. |

---

## ⚙️ 5. Referencia técnica de la API

### Cálculo de ingresos
```php
// AnalyticsService::get_revenue_period($vendor_id, $from_ts, $to_ts)
// PostgreSQL/MySQL compatible UTC normalization.
```

### Rendimiento por vehículo
```php
// AnalyticsService::get_vehicle_performance($vehicle_id, $from_ts, $to_ts)
// Returns occupancy and revenue report for a specific vehicle.
```

## Resumen de la sección
- Solo las entradas del libro contable `cleared` se usan como base para los informes financieros; los créditos que están `pending` o `held` (el pedido dejó de estar pagado) no se contabilizan.
- Las tasas de crecimiento se calculan mediante un algoritmo de desplazamiento temporal lineal.
- `MetricCacheManager` minimiza la carga de la base de datos.

## Registro de cambios
| Fecha | Versión | Nota |
|---|---|---|
| 23.04.2026 | 4.27.2 | Se añadió la traducción al inglés. |
| 19.03.2026 | 4.21.2 | Se documentaron la analítica basada en el libro contable y las fórmulas de crecimiento. |
