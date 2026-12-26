---
id: vehicles
title: "Gestión de vehículos"
sidebar_label: "Lista de vehículos"
sidebar_position: 3
slug: /features-usage/vehicles
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

Los vehículos son los componentes fundamentales del sistema MHM Rentiva. **MHM Rentiva > Vehículos** es la pantalla principal de gestión, donde se listan todos los vehículos de tu flota, se hace el seguimiento de sus estados y se dan de alta vehículos nuevos.

---

## Lista de vehículos y acciones rápidas

La lista de vehículos ofrece una visión general de tu flota. Encima de ella hay cuatro tarjetas: **Total de vehículos** (con cuántos están reservados este mes), **Activos hoy** (vehículos que están actualmente en manos de clientes), **Ocupación de este mes** y **Valor de las reservas este mes** (comparado con el mes anterior). El selector **Lista / Tarjetas / Calendario** cambia la forma en que se muestra la flota.

- **Columnas de la lista:** Vehículo (foto, título y, debajo, matrícula, categoría y nombre del autor), Ubicación (solo cuando la función Ubicaciones está activa), Características (plazas, transmisión y combustible), Precio/día, Esta semana (una franja de disponibilidad de 7 días), Disponible, Ciclo de vida y Destacado. En **Esta semana**, los días libres y los días reservados se dibujan del mismo tamaño. En pantallas anchas (1700 px o más), la columna **Disponible** se ajusta a su contenido, lo que deja espacio para **Ciclo de vida**.
- **Edición rápida:** usa la acción de fila **«Edición rápida»** para actualizar la matrícula, el precio, la disponibilidad y los demás campos rápidos sin recargar la página.
- **Filtrado:** filtra los vehículos por categoría, estado de disponibilidad, ubicación (cuando está activa) o estado del ciclo de vida (Activo, En pausa, Caducado, Retirado o Archivado).
- **Vista de calendario:** los vehículos se ordenan por su próxima recogida (reservas pendientes o confirmadas, traslados incluidos), la más cercana primero, en todas las páginas; después van los vehículos sin nada próximo, por nombre.
- **Valor de las reservas:** la tarjeta «Valor de las reservas este mes» suma el precio de las reservas confirmadas, en curso y completadas de este mes. Es el importe reservado, no el dinero cobrado, y no se cuentan las reservas canceladas ni reembolsadas.

![Lista de vehículos con tarjetas de resumen y etiquetas de categoría](/img/docs/screens/vehicles-list.webp)

## Etiquetas de estado y de ejemplo

- **Estado:** un vehículo sin publicar muestra en la lista su estado junto al nombre, por ejemplo **Borrador**.
- **Ejemplo:** un vehículo añadido como muestra por un paquete de tema lleva la etiqueta **Ejemplo**. Mientras haya ejemplos en el sitio, un aviso encima de la lista indica cuántos hay y que los visitantes no pueden alquilarlos. Su enlace **Eliminar los ejemplos** abre la pantalla de eliminación: consulta [Vehículos de ejemplo](./setup-wizard.md#sample-vehicles).

---

## Añadir y editar vehículos

La pantalla de edición del vehículo tiene un enlace **«← Vehículos»** y el nombre del vehículo bajo el título de la página. La columna principal contiene, de arriba abajo, las cajas **Galería del vehículo**, **Detalles del vehículo** y **Fechas bloqueadas**. La columna lateral contiene **Publicar**, **Destacado**, **Categorías de vehículos** e **Imagen del vehículo**, seguidas de las cajas (Pro) **Estado del ciclo de vida**, **Documentos del vehículo** y **Ajustes de traslados (módulo VIP)**. Si arrastras las cajas para colocarlas en tu propio orden, ese orden se conserva.

Al añadir un vehículo nuevo o editar uno existente, se recomienda rellenar todos los campos de la caja **«Detalles del vehículo»**. Los campos que aparecen en ella se configuran en **Ajustes del vehículo** (consulta [Ajustes del vehículo](./vehicle-settings.md)).

Puedes arrastrar los detalles, las características y el equipamiento para ordenarlos como quieras; el orden se guarda con **Actualizar**, de forma independiente para cada vehículo.

### 1. Datos técnicos básicos
- **Disponibilidad:** si el vehículo está activo o inactivo en el sistema.
- **Ubicación:** a qué oficina o región del vendedor pertenece el vehículo.
- **Precio y finanzas:** tarifa de alquiler diaria e importe del anticipo.
- **Datos de identificación:** matrícula, marca, modelo y año del modelo.
- **Capacidad:** número de plazas y número de puertas.
- **Mecánica:** tipo de transmisión (automática/manual), tipo de combustible (gasolina, diésel, híbrido, eléctrico, GLP, GNC o hidrógeno) y cilindrada del motor.

---

## Características y equipamiento

Para cada vehículo hay dos listas de verificación principales que los clientes pueden usar para filtrar:

### Características del vehículo
Aire acondicionado, dirección asistida, ABS, airbags, cierre centralizado, elevalunas/retrovisores eléctricos, faros antiniebla, control de crucero, Bluetooth, navegador, techo solar y asientos calefactados.

### Equipamiento del vehículo
Rueda de repuesto, botiquín de primeros auxilios, extintor, triángulo de emergencia, funda para el coche, silla infantil, localizador GPS, cámara de salpicadero y kit de limpieza.

---

## Ajustes de traslados (módulo VIP) (Pro)

> La caja de ajustes de transferencia forma parte de **MHM Rentiva Pro**.

MHM Rentiva Pro admite operaciones de transferencia VIP además de los alquileres estándar. Configura los siguientes ajustes en la caja **Ajustes de traslados (módulo VIP)** de la columna lateral del vehículo:

- **Tipo de servicio:** solo alquiler, solo transferencia o ambos.
- **Capacidad de pasajeros:** número máximo de pasajeros.
- **Límites de equipaje:** capacidad máxima de equipaje grande y pequeño (para el cálculo por puntos).
- **Multiplicador de precio:** asigna un multiplicador de precio específico para determinados vehículos (p. ej., 1,2x para vehículos VIP).

---

## Gestión de la galería y las imágenes

- **Imagen del vehículo:** la foto de perfil principal que se muestra en los resultados de búsqueda.
- **Galería del vehículo:** hasta 50 fotos de forma predeterminada, que muestran los detalles interiores y exteriores del vehículo. La caja de la galería indica el límite real (desde la 6.6.0; antes decía 10).

---

## Documentos del vehículo (v4.23.1)

El formulario de envío de vehículos (`[rentiva_vehicle_submit]`) contiene dos campos para subir documentos:

### Documento de matriculación del vehículo
El vendedor sube el documento de matriculación del vehículo a través del formulario. El administrador lo revisa para verificarlo.

### Documento del seguro del vehículo
Añadido en la v4.23.1. Esta sección, que aparece justo después del documento de matriculación, permite subir el documento del seguro del vehículo.

- **Clave meta:** `_mhmrentiva_vehicle_insurance_doc`
- **Procesamiento:** lo gestiona el controlador AJAX `VehicleSubmit.php` y se guarda en la biblioteca de medios de WordPress.
- **Historial:** este campo estaba antes en el formulario de solicitud de vendedor. En la v4.23.1 se trasladó al formulario de envío de vehículos para poder subir un documento del seguro por cada vehículo.

---

## Fechas bloqueadas

Usa la caja **Fechas bloqueadas** para cerrar un vehículo en fechas concretas. Haz clic en los días del calendario para cerrarlos (en un ordenador, el calendario muestra este mes y el siguiente uno al lado del otro; en una pantalla estrecha muestra un solo mes); los días cerrados se muestran en rojo y una insignia indica **«N días bloqueados»**. Cada día cerrado aparece en **Días bloqueados** con una nota opcional (**«Añadir nota… (opcional)»**), y **Quitar todo** vuelve a abrir todos los días de este vehículo. Los cambios se guardan con **Actualizar**.

- **Aplicar a todos los vehículos:** sustituye los días cerrados de todos los demás vehículos publicados por los días cerrados de este vehículo.
- **Quitar de todos los vehículos:** quita solo los días cerrados de este vehículo de todos los demás vehículos publicados; sus otros días cerrados se mantienen.

(Pro) Los días cerrados por la penalización por cancelación de un vendedor no se copian ni se quitan con estos botones; se liberan solos al cabo de 30 días. Las fechas que hayas cerrado manualmente se conservan.

Ambos botones actúan sobre toda la flota, por lo que solo están disponibles para los usuarios que pueden editar contenido de otras personas (administradores).

Las notas pueden contener cualquier carácter, incluidas letras turcas y comillas.

### Bloqueo rápido desde el calendario mensual de reservas (v4.61.0)

También puedes bloquear o abrir un solo día directamente desde el **calendario mensual de reservas**, sin abrir el vehículo para editarlo:

- **Haz clic en un día libre** para cerrarlo a nuevas reservas.
- **Haz clic en un día bloqueado** para volver a abrirlo.

Los días que ya tienen una reserva no cambian: conservan su ventana emergente de reserva y no se pueden bloquear de esta forma.

---

## Precios por periodo (Pro) {#period-prices}

Con MHM Rentiva Pro 6.9.0, la pantalla de edición del vehículo tiene la caja **Precios por periodo**. Muestra las temporadas y los periodos especiales del [calendario de precios](./pricing-calendar.md). Para cada uno elige **Usar la regla general**, **Otro multiplicador** o **Precio diario fijo** para este vehículo y guarda con **Actualizar**. Al precio fijo no se le aplica el multiplicador del día de la semana, y el vehículo necesita su propio precio diario.

Ejemplo: un vehículo cuesta 1950 al día y tiene un precio fijo de verano de 2800. Cinco días en julio cuestan 14 000. Consulta [Pro: días mínimos y precios por periodo de cada vehículo](./pricing-calendar.md#pro).

---

## Mover un vehículo a la papelera y restaurarlo

Puedes mover un vehículo a la papelera desde la acción de fila, la acción en lote o la pantalla de edición. Un vehículo que aún tiene reservas próximas no se rechaza: las reservas conservan el vehículo, pero los clientes ya no pueden abrir la página del vehículo. Por eso, cuando mueves un vehículo así a la papelera, la lista de vehículos muestra un aviso con el número de reservas próximas, un enlace a cada reserva (las cinco primeras y después «y N más») y un botón **Restaurar vehículo**.

**Restaurar vehículo** (y **Restaurar** en la papelera) devuelve el vehículo al estado que tenía antes de moverlo a la papelera, de modo que un vehículo publicado vuelve a estar publicado y su página vuelve a abrirse.

---

## Ámbito de AssetManager en la administración

Desde la v4.22.0, `AssetManager::enqueue_admin_assets()` solo se ejecuta en las páginas de administración de MHM Rentiva (protegido por `is_rentiva_admin_page()`). En la v4.22.1 también se añadieron a la protección los tipos de contenido `mhmrentiva_vehicle`, `mhmrentiva_booking` y `mhmrentiva_addon`. Así se garantiza que las variables CSS (`css-variables.css`) se carguen correctamente y que las tarjetas de KPI no se rompan.

---

### Resumen de la sección
- Los vehículos se guardan como un **CPT** (tipo de contenido personalizado) y cada vehículo tiene su propio conjunto de campos meta.
- Gana rapidez operativa con la **Edición rápida**.
- Gestiona las capacidades de transferencia y los multiplicadores de precio con el **módulo VIP**.
- **Fechas bloqueadas** usa ahora una carga JSON para la función «Aplicar a todos».

### Registro de cambios
| Fecha | Versión | Nota |
| :--- | :--- | :--- |
| 27.12.2026 | 6.8.0 | Estado junto al nombre del vehículo; etiqueta y aviso de ejemplo. |
| 23.12.2026 | 6.7.0 / Pro 6.9.0 | Caja **Precios por periodo** (Pro). |
| 02.12.2026 | 6.5.1 | La vista de calendario ordena los vehículos por su próxima recogida. |
| 14.12.2026 | 6.6.0 | La caja de la galería indica el límite real de 50 imágenes. |
| 01.12.2026 | 6.5.0 | El calendario de Fechas bloqueadas muestra dos meses en un ordenador; notas sobre las columnas de la lista de vehículos. |
| 18.11.2026 | 6.4.0 | Documentadas las tarjetas y columnas de la lista de vehículos, el nuevo diseño de la pantalla de edición del vehículo, la caja Fechas bloqueadas y el aviso de papelera con Restaurar vehículo. |
| 29.06.2026 | 4.61.0 | Documentados la columna «Añadido por» (vendedor/operador) de la lista de vehículos y el bloqueo rápido de días desde el calendario mensual de reservas. |
| 23.04.2026 | 4.27.2 | Documentación sincronizada con la versión actual del plugin. |
| 28.03.2026 | 4.23.1 | Añadida la sección para subir el documento del seguro del vehículo. La selección de ciudad se ha convertido a SelectWoo. |
| 27.03.2026 | 4.23.0 | Documentadas la corrección de «Aplicar a todos» en Fechas bloqueadas y la protección de AssetManager en la administración. |
| 19.03.2026 | 4.21.2 | Detalles del vehículo, características, equipamiento y módulo VIP actualizados según la interfaz real. |
| 26.02.2026 | 4.21.0 | Creada la versión inicial. |
