---
id: export
title: "Exportar"
sidebar_position: 13
slug: /features-usage/export
---
![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Función Pro
Esta página documenta una funcionalidad del complemento **MHM Rentiva Pro**. No forma parte de la edición gratuita
Lite de WordPress.org y requiere tener Pro instalado junto a Lite, además de una licencia válida.
Consulta [Ediciones — Lite frente a Pro](/docs/) para ver la división completa, o consigue Pro en [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

La pantalla de exportación guarda tus datos de alquiler en un archivo para análisis, contabilidad o copia de seguridad. Ábrela desde **MHM Rentiva > Exportar**, o desde el botón **Exportar** situado en la parte superior derecha de la lista de reservas.

:::info Quién puede exportar
Solo los usuarios con el permiso **manage options** (administradores) pueden abrir la pantalla, descargar un archivo o usar sus rutas REST. Un rol que solo tenga el permiso «export» de WordPress se rechaza con un error 403.
:::

---

## Elige qué exportar

Tres pestañas, cada una con el número de registros que contiene:

1. **Reservas:** los registros de reservas con los datos del cliente, del vehículo y del pago.
2. **Vehículos:** el inventario de vehículos, sus especificaciones y precios.
3. **Registros de la aplicación:** los registros del log de la aplicación.

La pestaña que elijas se conserva en la dirección de la página.

![Pantalla Exportar](/img/docs/screens/export-screen.webp)

*Exportar: pestañas, filtros, vista previa, cuadro de archivo e historial*

---

## Filtros

El cuadro **Qué reservas / Qué vehículos / Qué registros** acota el archivo. Un filtro vacío incluye todos los registros.

| Pestaña | Filtros |
| :--- | :--- |
| **Reservas** | **Creado en** (Cualquier fecha, Hoy, Ayer, Últimos 7 días, Últimos 30 días, Este mes, Mes pasado, Este año, Año pasado, o Rango personalizado con fecha de inicio y de fin), **Estado de la reserva**, **Estado del pago**, **Método de pago** |
| **Vehículos** | **Categoría**, **Estado de publicación** (Publicado o Cualquier estado), **Propietario** (Todos los propietarios, Este sitio o Vendedores) |
| **Registros de la aplicación** | **Creado en** |

El filtro de fecha se aplica al día en que se creó el registro, en la zona horaria de tu sitio. Una fecha de inicio posterior a la fecha de fin se rechaza antes de enviar nada. En un móvil, el cuadro de filtros se puede plegar.

## Vista previa

**Vista previa** muestra cuántos registros coinciden y una muestra de cinco filas (la muestra de reservas no incluye datos de contacto). Al cambiar cualquier filtro se borra la vista previa, para que nunca aparezca un recuento antiguo junto a filtros nuevos.

Si no coincide nada, la pantalla te lo indica (en las reservas también te dice cuándo se hizo la primera reserva confirmada) y el botón de descarga muestra **Nada que descargar**. Nunca se descarga un archivo vacío; si aun así envías una selección vacía, vuelves a la pantalla con un aviso.

## El cuadro del archivo

- **Formato:** **CSV** (se abre en Excel, Numbers y Google Sheets) o **JSON** (para trasladar los datos a otro sistema).
- **Columnas del archivo:** la lista de columnas que tendrá el archivo.
- **Descargar:** el botón muestra cuántos registros contiene el archivo, una vez que tienes una vista previa.

### Archivos CSV

- UTF-8 con marca de orden de bytes, para que Excel lea correctamente las letras acentuadas.
- **Los encabezados están en el idioma del sitio.** Las fechas y horas están en la **hora de tu sitio**, escritas como `2026-11-30 14:30`. Los importes tienen dos decimales; los ID y los importes siguen siendo números.
- Los archivos de reservas contienen: ID, Creado, Estado, Estado del pago, Pasarela, Vehículo, Recogida, Devolución, Lugar de recogida, Lugar de devolución, Ubicación del vehículo (hoy), Total, Importe pagado, Moneda, Nombre del cliente, Correo electrónico del cliente y Teléfono del cliente. Los **lugares** de recogida y devolución solo se rellenan en las reservas de transferencia. **Ubicación del vehículo (hoy)** es la ubicación de alquiler del vehículo hoy, no en el momento de la reserva, y está vacía en las transferencias.
- **Escape de fórmulas:** a una celda que una hoja de cálculo podría ejecutar como fórmula (empieza por `=`, `+`, `-` o `@`, con o sin caracteres invisibles delante) se le antepone un `'`, para que se abra como texto sin formato. La misma comprobación se aplica después de un `;`, `,`, tabulador, `|` o salto de línea dentro de una celda, porque las hojas de cálculo en algunos idiomas (como el turco y el alemán) dividen un archivo CSV en `;`. Esto se aplica a todos los archivos CSV y XLS que genera Pro: exportaciones, archivos de informes y el CSV de pagos a proveedores.

### Archivos JSON

- Los nombres de los campos están en inglés y son fijos. Las fechas siguen ISO 8601 con el desfase horario de tu sitio; los números son números.
- Una exportación JSON no se corta en 50 filas, y su número de registros coincide con la vista previa.

:::caution Claves JSON obsoletas, eliminadas en la 7.0
Los archivos JSON de reservas y de registros siguen incluyendo la antigua clave `date` (y, en las reservas, el antiguo bloque `contact`) junto a las nuevas claves `created` y `customer_name`, `customer_email`, `customer_phone`. Las claves antiguas se eliminan en la 7.0; lee las nuevas.
:::

---

## Historial

Cada archivo que descargas se añade a la tabla **Historial**: su fecha, el tipo de registro, el formato, el número de filas y el usuario. La tabla conserva las **últimas 50** exportaciones. **Borrar** elimina una entrada solo del historial; el archivo en sí no se borra.

---

## Para desarrolladores

Rutas bajo `/wp-json/mhm-rentiva/v1/admin/export/` (todas requieren `manage_options`):

- `GET history` devuelve el historial.
- `DELETE {id}` elimina una entrada del historial.
- `POST preview` devuelve el número de registros y una muestra de cinco filas para el tipo y los filtros seleccionados.

El archivo en sí se obtiene con un POST de formulario normal a `admin-post.php` (acción `mhmrentiva_export`) con un nonce.

---

### Resumen de la sección
- Exporta Reservas, Vehículos o Registros de la aplicación en CSV o JSON, con filtros y vista previa.
- Solo los administradores (manage options) pueden exportar; todos los archivos de hoja de cálculo escapan las fórmulas.
- Las selecciones vacías no descargan nada; el historial conserva las últimas 50 exportaciones.

### Registro de cambios
| Fecha | Versión | Nota |
| :--- | :--- | :--- |
| 01.12.2026 | Pro 6.7.0 | Exportación reconstruida: pestañas Reservas, Vehículos y Registros de la aplicación, filtros, vista previa, cuadro del archivo, historial de las últimas 50 exportaciones. Se requiere el permiso manage options. Fechas del CSV en la hora del sitio, nuevas columnas de reservas, encabezados en el idioma del sitio, correcciones en JSON, escape de fórmulas en todos los archivos CSV y XLS. Botón Exportar en la lista de reservas. |
| 12.05.2026 | 4.52.0 | Migración completa a React SPA. Vista previa de registros en directo, historial de exportaciones respaldado por REST con borrado por entrada, se mantiene la descarga CSV mediante admin-post.php. Se eliminaron unas 780 líneas de renderizado PHP heredado. |
| 23.04.2026 | 4.27.2 | Documentación sincronizada con la versión actual del plugin. |
| 26.03.2026 | 4.23.0 | Corregidos 4 errores críticos de exportación (post_type, número de registros, borrado del historial, error de tipo en PHP 8). |
| 19.03.2026 | 4.21.2 | Módulos de exportación, opciones de filtro e historial de exportaciones explicados según la interfaz real. |
| 26.02.2026 | 4.21.0 | Versión inicial creada. |