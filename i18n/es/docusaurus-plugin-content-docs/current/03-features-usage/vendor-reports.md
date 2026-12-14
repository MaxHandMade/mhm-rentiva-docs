---
id: vendor-reports
title: "Informes y recursos de vendedores"
sidebar_label: "Informes de vendedores"
sidebar_position: 12
slug: /features-usage/vendor-reports
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Función Pro
Esta página documenta una funcionalidad del complemento **MHM Rentiva Pro**. No forma parte de la edición gratuita
Lite de WordPress.org y requiere tener Pro instalado junto a Lite, además de una licencia válida.
Consulta [Ediciones — Lite frente a Pro](/docs/) para ver la división completa, o consigue Pro en [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info SPA de React (desde la v4.40.0)
La página de administración de Informes de vendedores se migró a una **SPA de React** en la v4.40.0 (Faz 6). Los datos se obtienen mediante endpoints REST `/wp-json/mhm-rentiva/v1/vendor-reports/*`. Componentes: `VendorReportsPage`, `FilterBar`, `ReportTable`, `DetailView`, `ActionForm`, `StatusBadge`. Los mensajes flash usan el patrón `window.mhmRentivaVendorReports.flash` (PHP `enqueue_assets()` lee `$_GET['updated']`/`$_GET['error']` antes de que `history.replaceState` elimine los parámetros).
:::

El sistema de informes de vendedores ofrece a los vendedores un canal estructurado para trasladar incidencias al administrador de la plataforma y recurrir acciones automáticas (como las penalizaciones por retirada). Una tabla personalizada, un modal compartido, una página de administración: cinco contextos distintos lo activan. **Requiere una licencia Pro.**

Introducido en la [v4.35.0](/blog/rentiva-v4.35.0-release).

---

## ¿Qué es un informe de vendedor?

Un informe de vendedor es un mensaje estructurado de un vendedor dirigido a ti, el administrador. **No** es un mensaje visible para el cliente ni **tampoco** una reseña pública. El sistema admite cinco contextos:

| Contexto | Se usa para | Dónde lo inicia el vendedor (panel del vendedor) |
| :--- | :--- | :--- |
| `booking` | Incidencias con clientes (no presentación, daños, disputa), o una reserva que el vendedor no puede atender | **Informar de un problema** en una fila de reserva y en la página **Detalles** de la reserva |
| `mhmrentiva_vehicle` | Un cambio en un anuncio que el panel no permite editar (categoría, precio, fotos), o un problema con un anuncio pausado | **Informar de un problema** en una fila de anuncio, y en una fila pausada del historial de **Puntuación de confianza** |
| `vehicle_action` | Motivo indicado al retirar o pausar: suspende la penalización | La ventana que se abre cuando el vendedor hace clic en **Retirar** o **Pausar** |
| `penalty` | Recurrir una penalización ya cobrada | **Recurrir la penalización** en el historial de **Puntuación de confianza** |
| `general` | Un mensaje libre para ti | **Escribir al administrador** en **Puntuación de confianza** y **Mi perfil** |

Los cinco comparten una misma estructura de datos (una fila en `wp_mhmrentiva_vendor_reports`) y la misma pantalla de administración. Un vendedor solo puede informar sobre su propio anuncio, una reserva de su propio vehículo o una penalización asignada a él.

---

## Flujo del vendedor: enviar un informe

### Desde una reserva
1. El vendedor abre **Reservas** en el panel del vendedor.
2. Cada fila tiene **Informar de un problema** (la página **Detalles** de la reserva también lo tiene).
3. Se abre una ventana con un título y una descripción (al menos 20 caracteres).
4. Al enviarlo, el informe se guarda como `open` y se te envía un correo electrónico.

### Retirar o pausar un anuncio
Por defecto, retirar un anuncio cuesta puntos de confianza y registra una penalización en el libro de cuentas: un porcentaje de los ingresos mensuales medios del vendedor que aumenta con el número de retiradas en los últimos 12 meses (por defecto 10 %, 25 % y 50 %, en **Ajustes > Mercado de vendedores > Ajustes de penalización por retirada**). El vendedor puede explicar el motivo:

1. En **Mis anuncios**, el vendedor hace clic en **Retirar** (o **Pausar**).
2. La ventana muestra el coste: las retiradas hasta la fecha, la penalización, la puntuación de confianza antes y después, y el periodo de espera antes de volver a publicar.
3. El motivo es opcional. **Vacío:** el vendedor acepta la penalización. **Al menos 20 caracteres:** es un recurso, se guarda como informe `vehicle_action` y la penalización queda a la espera de tu decisión.
4. En ambos casos, el anuncio se retira (o se pausa) de inmediato.
5. Mientras el recurso esté abierto o en revisión, la penalización queda en suspenso. Si lo rechazas, se cobra la penalización; si lo aceptas, la penalización se anula y la retirada no cuenta.

Si un vendedor vuelve a retirar un anuncio mientras hay un recurso abierto, el nuevo motivo se añade al mismo informe; los importes se suman y tu decisión los cubre todos. La decisión se toma una sola vez: un informe cerrado no puede reabrirse. Un anuncio que el vendedor no puede retirar no tiene recurso. **Pausar** cuesta puntos de confianza pero no dinero, así que no hay ninguna penalización que recurrir.

### Recurrir una penalización cobrada
En **Puntuación de confianza > Historial de puntuación y penalizaciones**, una penalización cobrada tiene **Recurrir la penalización**. El vendedor escribe el motivo y el informe se guarda como `penalty`. A continuación, la fila muestra el estado del recurso (**Abrir**, **En revisión**, **Resuelto**, **Rechazado**). Un recurso aceptado devuelve la penalización y el historial muestra *Recurso estimado*.

### Contactar con el administrador
**Escribir al administrador** (en **Puntuación de confianza** y **Mi perfil**) abre la ventana con el contexto `general` para un mensaje libre: sugerencias, preguntas sobre la cuenta o cualquier cosa que no encaje en los otros cuatro. Para conversar con el sitio, el vendedor también puede usar **Mensajes > Escribir a la administración**.

---

## Flujo del administrador: resolver un informe

### Página de listado

**MHM Rentiva > Informes de vendedores** abre un listado paginado filtrado por estado (por defecto: `open`) y contexto. Columnas:

- ID del informe
- Nombre del vendedor + ID
- Etiqueta de contexto (Reserva / Vehículo / Acción sobre vehículo / Recurso de penalización / General)
- Título (enlace al detalle)
- Etiqueta de estado
- Fecha de creación
- Botón de acción (Abrir detalle)

### Página de detalle

Al hacer clic en un informe se abre la vista de detalle con:

- Título del informe (encabezado)
- Estado, vendedor, contexto (con enlace a context_id si procede)
- Fecha y hora de envío
- Descripción completa en un bloque con estilo
- Nota del administrador existente (si la hay)
- Formulario de acción (solo para informes no finalizados):
  - Área de texto opcional para la nota del administrador
  - Tres botones de envío: **Marcar como resuelto**, **Rechazar**, **Marcar como en revisión**

### Efectos secundarios de la resolución

| Contexto | "Marcar como resuelto" | "Rechazar" |
| :--- | :--- | :--- |
| `booking` | Actualización de estado + correo electrónico al vendedor | Igual |
| `mhmrentiva_vehicle` | Igual | Igual |
| `vehicle_action` | La retirada no cuenta y la penalización retenida se anula | Se cobra la penalización retenida: la puntuación baja y se registra el cargo en el libro de cuentas |
| `penalty` | La penalización se anula (un asiento compensatorio en el libro de cuentas) y el historial muestra *Recurso estimado* | La penalización se mantiene; el recurso se cierra |
| `general` | Actualización de estado + correo electrónico | Igual |

Ambas resoluciones envían al vendedor un correo electrónico (plantilla `vendor_report_resolved`) con la nota del administrador y el nuevo estado.

### Marcar como en revisión

Establece `status=in_review`. La suspensión de la penalización sigue activa (in_review cuenta como "abierto" para el callback del filtro). No se envía correo al vendedor: es un indicador interno para la clasificación.

---

## El filtro de penalización: `mhmrentiva_before_apply_penalty`

Dos puntos de enganche de filtro envuelven la deducción de puntuación y el asiento en el libro de cuentas. Los plugins o temas pueden engancharse a este filtro para introducir motivos de suspensión adicionales, más allá de los informes de vendedores:

```php
/**
 * @param bool   $apply      Whether to apply the penalty. Default true.
 * @param int    $vehicle_id Vehicle post ID.
 * @param int    $vendor_id  Vendor user ID.
 * @param string $reason     Penalty reason ('withdrawal').
 * @param float  $penalty    Pre-calculated penalty amount.
 */
add_filter('mhmrentiva_before_apply_penalty', function ($apply, $vehicle_id, $vendor_id, $reason, $penalty) {
    if ($reason === 'withdrawal' && my_holiday_freeze_active()) {
        return false; // suspend penalties during a platform-wide freeze
    }
    return $apply;
}, 20, 5);
```

El propio `PenaltySuspensionHook` del plugin se registra con prioridad 10. Cualquier callback del filtro que devuelva `false` bloquea la penalización en esa ejecución del hook; un informe vendor_action abierto es solo uno de los varios motivos posibles.

---

## Base de datos

Nueva tabla personalizada `{prefix}mhmrentiva_vendor_reports`:

| Columna | Tipo | Notas |
| :--- | :--- | :--- |
| `id` | BIGINT UNSIGNED AUTO_INCREMENT | Clave primaria |
| `vendor_id` | BIGINT UNSIGNED | Indexada |
| `context_type` | VARCHAR(20) | `booking` / `mhmrentiva_vehicle` / `vehicle_action` / `penalty` / `general` |
| `context_id` | VARCHAR(64) | ID entero, UUID del libro de cuentas o NULL |
| `title` | VARCHAR(255) | |
| `description` | LONGTEXT | Mínimo de 20 caracteres aplicado en la capa de servicio |
| `status` | VARCHAR(20) | `open` / `in_review` / `resolved` / `rejected` |
| `admin_note` | LONGTEXT | NULL hasta la primera acción del administrador |
| `admin_user_id` | BIGINT UNSIGNED | NULL hasta la primera acción del administrador |
| `created_at` | DATETIME | |
| `updated_at` | DATETIME | |
| `resolved_at` | DATETIME | Se establece cuando el estado pasa a uno final (resolved/rejected) |

Índices: `vendor_id`, `context_type`, `context_id`, `status`, compuesto `(vendor_id, status)`, compuesto `(context_type, context_id, status)` (la ruta crítica de búsqueda de informes abiertos), `created_at`.

Clase de migración: `src/Core/Database/Migrations/VendorReportsMigration.php`. Registrada en `DatabaseMigrator::run_migrations()`. `DatabaseMigrator::CURRENT_VERSION` se incrementó de 3.5.0 a 3.6.0 para activar la migración en instalaciones existentes.

---

## Lite frente a Pro

Todo el sistema de informes de vendedores está condicionado por `Mode::canUseVendorMarketplace()`. En los planes Lite:

- El submenú de administración **Informes de vendedores** no se registra.
- El manejador AJAX devuelve 403.
- El modal compartido no se encola.
- El callback del filtro de penalización sigue registrado, pero siempre devuelve `apply` sin cambios (no hay informes abiertos porque los vendedores no pueden presentar ninguno).

En la práctica, los vendedores de Lite retiran vehículos a la manera antigua: penalización directa, sin registro del motivo ni vía de recurso. La actualización a Pro desbloquea el sistema completo.

Para probarlo en local, activa una licencia real en el sitio local: desde la 5.0.0 no hay ninguna constante ni ajuste que desbloquee Pro sin un token de licencia verificado.

---

## Puntos de extensión para desarrolladores

| Hook / Clase | Finalidad |
| :--- | :--- |
| `mhmrentiva_before_apply_penalty` | Filtro: condiciona la deducción de puntuación y el asiento en el libro de cuentas. Firma de 5 argumentos. |
| `mhmrentiva_vendor_report_created` | Acción: se ejecuta después de guardar un informe. El subsistema de correo electrónico la escucha. 3 argumentos. |
| `mhmrentiva_vendor_report_resolved` | Acción: se ejecuta después de que el estado pase a uno final. 3 argumentos (report_id, vendor_id, new_status). |
| `VendorReportRepository` | API pública: `create()`, `find()`, `update_status()`, `find_by_vendor()`, `has_open_report_for()`, `reset_has_open_cache()` |
| `VendorReportService` | API pública: `create_report()`, `resolve_report()`, `reject_report()` |

---

## Componentes de React (v4.40.0+)

| Componente | Finalidad |
| :--- | :--- |
| `VendorReportsPage` | Raíz: orquestación de la vista de listado + vista de detalle |
| `FilterBar` | Controles de filtro por estado y contexto |
| `ReportTable` | Listado de informes paginado y filtrable |
| `DetailView` | Detalle completo del informe con información del vendedor y descripción |
| `ActionForm` | Formulario Resolver / Rechazar / Marcar como en revisión con nota del administrador |
| `StatusBadge` | Etiqueta de estado con código de colores (open / in_review / resolved / rejected) |

**Endpoints REST:**
- `GET /wp-json/mhm-rentiva/v1/vendor-reports`: listado paginado, filtrable por estado y contexto
- `GET /wp-json/mhm-rentiva/v1/vendor-reports/{id}`: detalle de un informe

Todos los endpoints requieren la capacidad `manage_options`.

---

### Registro de cambios

| Fecha | Versión | Nota |
| :--- | :--- | :--- |
| 15.12.2026 | Pro 6.8.1 | Los recuentos antes de un sustantivo (días, reservas, vehículos) y el mensaje de longitud mínima usan singular y plural en todos los idiomas incluidos. |
| 01.12.2026 | Pro 6.7.0 | Parte del vendedor reescrita para el panel del vendedor rediseñado: dónde se inicia cada informe, la ventana de retirada y pausa, los recursos, las decisiones aceptadas y rechazadas. |
| 06.05.2026 | 4.40.0 | Migración completa a SPA de React. VendorReportsPage, FilterBar, ReportTable, DetailView, ActionForm, StatusBadge. Patrón de indicador flash mediante `window.mhmRentivaVendorReports.flash`. |
| 23.04.2026 | 4.27.2 | Documentación sincronizada con la versión actual del plugin. |
| 05.04.2026 | 4.35.0 | Versión inicial: se introduce el sistema de informes de vendedores. 5 contextos (booking, vehicle, vehicle_action, penalty, general), filtro de suspensión de penalizaciones, tabla personalizada en la base de datos. |

---

## Consulta también

- [Notas de la versión v4.35.0](/blog/rentiva-v4.35.0-release): presentación de la función
- [Ciclo de vida del vehículo](./vehicle-lifecycle): flujo de pausa/retirada/caducidad con el que se integra el contexto `vehicle_action`
- [Solicitud de vendedor](./shortcodes/vendor-apply): cómo se unen los vendedores al mercado en primer lugar
