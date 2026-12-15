---
id: customers
title: "Gestión de clientes"
sidebar_label: "Clientes"
sidebar_position: 10
slug: /features-usage/customers
---
![Versión](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Documentación](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Actualizado](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info SPA de React (desde v4.39.0)
En la v4.39.0, la página de clientes se migró por completo a una **SPA de React** basada en la API REST. Se eliminaron los antiguos `CustomersListTable.php`, `CustomersListPage.php` y `customers.js`, así como los archivos CSS relacionados. Ahora la página carga al instante y ofrece búsqueda en vivo, columnas ordenables, un panel de detalles deslizante y borrado masivo, todo ello sin recargar la página.
:::

La gestión de clientes es la sección central para crear una base de clientes fieles y hacer un seguimiento de su historial de reservas. Accede a la base de datos completa de clientes desde **MHM Rentiva > Clientes**.

---

## 📊 Analíticas de clientes (métricas principales)

En la parte superior de la página, cuatro tarjetas muestran el crecimiento y la actividad de tu base de clientes:

:::info Sin límite de clientes
La versión Lite no tiene límite en el número de clientes, por lo que en esta pantalla no aparece ningún aviso de límite.
:::

- **Total de clientes:** El número de todos los clientes del sistema.
- **Nuevos este mes:** El número de clientes que se han registrado en los últimos 30 días.
- **Clientes activos:** Clientes con alguna reserva en los últimos 90 días.
- **Gasto medio:** El importe medio gastado por cliente.

---

![Lista de clientes con tarjetas de resumen](/img/docs/screens/customers.webp)

---

## 👥 Lista de clientes y resumen financiero

La tabla de clientes te permite medir el valor (LTV, valor del ciclo de vida del cliente) que cada usuario aporta a tu negocio:

Las columnas son **Cliente** (nombre y correo electrónico), **Teléfono**, **Reservas**, **Total gastado** y **Estado** (VIP, Nuevo o Activo). Usa el filtro **Todos / Activos / Nuevos / VIP** situado encima de la tabla para acotar la lista.

En un móvil, la página se ajusta a la pantalla y la tabla se desplaza lateralmente dentro de su propio recuadro, de modo que se puede acceder a todas las columnas.

- **Reservas:** Número total de operaciones de alquiler/transferencia completadas por el cliente.
- **Total gastado:** Ingresos totales generados por todas las operaciones del cliente (con el símbolo de la moneda).

---

## ➕ Añadir un nuevo cliente

La pantalla de registro manual de clientes está simplificada para agilizar el trabajo. Haz clic en **"Añadir cliente"** para abrir la pantalla **Añadir nuevo cliente** (un enlace **Todos los clientes** en la parte superior te devuelve a la lista) e introduce los siguientes datos:

- **Nombre del cliente:** (obligatorio)
- **Correo electrónico:** (obligatorio) — el identificador único en el sistema.
- **Teléfono:** Para fines de comunicación.
- **Dirección:** Información básica de la dirección para la facturación o para identificar el punto de entrega.

---

## 🖱️ Panel deslizante de detalles del cliente (v4.39.0+)

Haz clic en cualquier fila de la tabla de clientes para abrir un **panel de detalles deslizante** sin recargar la página:

- **Nombre, correo electrónico, teléfono, dirección**
- **Fecha de registro**
- **Total de reservas** y **Total gastado**
- Fechas de la **primera / última reserva**
- Enlaces rápidos: **Editar cliente**, **Ver reservas**

Las pantallas completas del cliente (**Datos del cliente**, **Editar cliente** y **Añadir nuevo cliente**) empiezan con un enlace de vuelta: **Todos los clientes** en las pantallas de detalles y de añadir, y **Volver a los detalles del cliente** en la pantalla de edición.

Pulsa **Escape** o haz clic fuera del panel para cerrarlo.

El nombre del cliente de una fila abre el mismo panel con el teclado: enfócalo con **Tab** y pulsa **Intro** (desde la 6.6.1).

---

## 🔍 Búsqueda en vivo y ordenación de columnas (v4.39.0+)

- **Búsqueda en vivo:** retardo (debounce) de 300 ms, sin recargar la página.
- **Columnas ordenables:** **Cliente**, **Reservas** y **Total gastado**. Usa el botón de la cabecera de la columna: el primer clic ordena de mayor a menor (descendente) y un segundo clic en la misma columna invierte el orden. La columna ordenada se anuncia a los lectores de pantalla.
- **Seleccionar todo:** La casilla de seleccionar todo muestra una marca de guion (mixta) cuando solo hay algunas filas seleccionadas, y las filas seleccionadas se resaltan en azul claro. Al cambiar el orden se borra la selección.
- **Borrado masivo:** Selecciona filas mediante la casilla y haz clic en "Borrar seleccionados". Una confirmación del navegador evita borrados accidentales.
- **Exportación CSV:** Descarga todos los clientes (por páginas) o solo los ID seleccionados. La acción se procesa en el servidor mediante admin-post.php. **Reservas** y **Total gastado** se escriben como números, para que una hoja de cálculo pueda sumarlos. Cualquier texto que una hoja de cálculo pudiera ejecutar como fórmula (empieza por =, +, - o @, también tras caracteres invisibles, signos de ancho completo, o tras un ;, ,, tabulador, | o salto de línea dentro de la celda) lleva delante un ', para que se abra como texto sin formato. Por tanto, puede aparecer una comilla dentro de una celda, por ejemplo en una lista de números de teléfono.


---

## Componentes de React (v4.39.0+)

| Componente | Finalidad |
| :--- | :--- |
| `StatsCards` | Cuatro tarjetas de KPI con degradado en la parte superior de la página |
| `SearchBar` | Campo de búsqueda en vivo con retardo (debounce) |
| `FilterBar` | Controles de filtro por estado / segmento |
| `CustomerTable` | Tabla paginada y ordenable |
| `CustomerPanel` | Panel de detalles deslizante |
| `Pagination` | Controles de navegación entre páginas |

**Endpoints REST:**
- `GET /wp-json/mhm-rentiva/v1/customers` — paginación, búsqueda, ordenación
- `GET /wp-json/mhm-rentiva/v1/customers/{id}` — detalles
- `DELETE /wp-json/mhm-rentiva/v1/customers/bulk` — borrado masivo

Todos los endpoints requieren la capacidad `manage_options`.

---

### Resumen de la sección
- Supervisa el crecimiento de clientes con las **tarjetas de analíticas**.
- Identifica a tus clientes VIP con la columna **Total gastado**.
- Consulta al instante los detalles del cliente con el **panel deslizante** (sin recargar la página).
- Asocia todas las reservas con los clientes mediante la **base de datos central**.

### Registro de cambios
| Fecha | Versión | Nota |
| :--- | :--- | :--- |
| 15.12.2026 | 6.6.1 | Las filas de clientes abren el panel de detalle con el teclado. |
| 01.12.2026 | 6.5.0 | El CSV de clientes neutraliza las fórmulas tras separadores y saltos de línea, con caracteres iniciales invisibles y signos de ancho completo; Reservas y Total gastado se mantienen como números. Las pantallas de detalles, edición y añadir tienen un enlace de vuelta. En un móvil, la tabla de clientes se desplaza dentro de su recuadro. |
| 18.11.2026 | 6.4.0 | Documentada la ordenación de la tabla de clientes desde la cabecera de la columna con anuncio para lectores de pantalla, la marca mixta de seleccionar todo y el resaltado de las filas seleccionadas; tarjetas, columnas y filtro corregidos según la pantalla actual. |
| 09.11.2026 | 6.3.1 | Corrección: se eliminó el recuadro "Aviso de límite de Lite". La versión Lite no tiene límite de clientes y no muestra ningún aviso de límite. |
| 11.05.2026 | 4.39.0 | Migración completa a SPA de React. Búsqueda en vivo, columnas ordenables, panel deslizante, borrado masivo, exportación CSV. Se eliminaron la antigua tabla de lista en PHP y jQuery. |
| 23.04.2026 | 4.27.2 | Documentación sincronizada con la versión actual del plugin. |
| 27.03.2026 | 4.23.0 | Documentada la posición del aviso de Lite (debajo de las tarjetas de KPI). |
| 19.03.2026 | 4.21.2 | Lista de clientes, tarjetas de analíticas y formulario de registro actualizados según la interfaz real. |
| 26.02.2026 | 4.21.0 | Versión inicial creada. |
