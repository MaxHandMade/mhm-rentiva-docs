---
id: pricing-calendar
title: "Calendario de precios"
sidebar_label: "Calendario de precios"
sidebar_position: 5.5
slug: /features-usage/pricing-calendar
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

El calendario de precios decide cuánto cuesta un vehículo cada día. Las temporadas, las fechas puntuales y los recargos por día de la semana se configuran en una sola página, y una vista previa muestra el resultado antes de guardar. Ábrelo en **MHM Rentiva > Calendario de precios**.

Forma parte de MHM Rentiva desde la versión 6.7.0. Dos de sus opciones, los días mínimos por periodo y los precios por periodo de cada vehículo, necesitan [MHM Rentiva Pro](#pro).

La pantalla con cuatro temporadas y dos periodos especiales. La vista previa muestra qué regla fija el precio de cada día (haz clic en la imagen para ampliarla):

[![Pantalla del calendario de precios: vista previa de doce meses, consulta de un día, temporadas, periodos especiales y multiplicadores por día de la semana](/img/docs/screens/pricing-calendar-es.webp)](/img/docs/screens/pricing-calendar-es.webp)

---

## Cómo se calcula el precio de un día

Cada día del alquiler se calcula por separado y después se suman los días:

1. El precio diario del vehículo × el **Multiplicador del precio base**.
2. × el multiplicador del **periodo especial** en el que cae el día; si no hay, el de su **temporada**; sin ninguno de los dos, 1,00.
3. × el multiplicador del **día de la semana**.

**Ejemplo.** Un vehículo cuesta 100 € al día, el verano tiene 1,30 y el sábado 1,20. Un sábado de julio cuesta 100 × 1,30 × 1,20 = **156 €**. Si ese sábado cae además en un periodo especial con 1,50, el periodo especial sustituye a la temporada: 100 × 1,50 × 1,20 = 180 €.

En un alquiler que pasa de una temporada a otra, cada día se paga según su propia regla. El anticipo y el importe restante se calculan a partir de ese total.

---

## Temporadas

Las temporadas se repiten cada año y empiezan y terminan el día que elijas. Haz clic en **Añadir temporada**, indica un nombre, un inicio, un fin (el último día está incluido) y un multiplicador, y pulsa **Aplicar cambios**.

- Una temporada puede pasar de un año a otro, por ejemplo del 1 de diciembre al 28 de febrero.
- Las temporadas no pueden solaparse.
- Los días sin temporada, los vehículos se alquilan a su precio diario.

La lista de temporadas:

![Tabla de temporadas: primavera, verano, otoño e invierno con fechas, multiplicador, efecto y días mínimos](/img/docs/screens/pricing-calendar-seasons-es.webp)

El formulario de una temporada. **Días mínimos** necesita Pro:

![Formulario de la temporada Verano: nombre, inicio, fin, multiplicador y días mínimos](/img/docs/screens/pricing-calendar-season-form-es.webp)

## Periodos especiales

Un periodo especial tiene fechas únicas: un festivo, una feria, Nochevieja. Esos días sustituye a la temporada; el multiplicador del día de la semana se sigue aplicando encima. Los periodos especiales no pueden solaparse entre sí. Un periodo ya terminado queda en la lista como **Pasado** y no afecta a ningún precio.

## Días de la semana y multiplicador del precio base

- **Días de la semana:** un multiplicador para cada día. 1,00 significa sin cambios. El antiguo multiplicador de fin de semana está ahora en el sábado y el domingo.
- **Multiplicador del precio base:** se aplica primero y a todos los vehículos. 1,00 deja los precios como están; 1,10 los sube todos un 10 %.

## Activar o desactivar los precios de temporada

**Aplicar precios de temporadas y periodos especiales** activa o desactiva las temporadas y los periodos especiales sin borrarlos. El multiplicador base y los de los días de la semana se aplican siempre.

---

## Comprueba antes de guardar

- La **Vista previa** muestra doce meses y qué regla fija el precio de cada día, incluidos los cambios que aún no has guardado.
- **Consultar un día** muestra el cálculo de una fecha con un precio diario de ejemplo.
- Tus clientes no ven nada hasta que pulses **Guardar cambios**. Si hay un formulario de periodo abierto, aplícalo o cancélalo antes.
- Si otra persona ha guardado el calendario mientras trabajabas, tu guardado se rechaza, de modo que nadie pisa los cambios del otro. **Descartar y volver a cargar** abre su versión.

Aquí se consulta el 17 de julio de 2027, sábado: 1.000 × verano 1,30 × sábado 1,20 = 1.560.

![Vista previa de doce meses con un color por temporada y Consultar un día: el 17 de julio de 2027 cuesta 1.560](/img/docs/screens/pricing-calendar-preview-es.webp)

---

## Qué ven los clientes

- Las tarjetas de vehículos sin fechas muestran el precio base. Una búsqueda con fechas, el formulario de reserva y el carrito muestran el precio real de esos días.
- Un vehículo que ya está en el carrito sigue el calendario actual. Si su total ha cambiado, la página de pago muestra el nuevo total y pide al cliente que lo confirme de nuevo.
- Por la caché del plugin, las páginas pueden mostrar un precio antiguo hasta cinco minutos después de guardar. Una caché de página propia puede conservarlo más tiempo; vacíala tras un cambio de precios.
- **Las reservas existentes conservan su precio.** Una reserva solo se recalcula si cambias su vehículo, sus fechas o sus servicios.

Ejemplo: un vehículo que cuesta 1.950 ₺ al día, alquilado del jueves 15 al lunes 19 de julio. Cuatro días al precio de verano (× 1,30) suman 10.140 ₺; el sábado y el domingo (× 1,20) añaden 1.014 ₺ en la línea **Diferencia por día**. La captura usa liras turcas; tu web muestra tu propia moneda:

![Resumen del formulario de reserva: alquiler de 4 días, diferencia por día, total y anticipo](/img/docs/screens/pricing-calendar-customer-price-es.webp)

---

## Pro: días mínimos y precios por periodo de cada vehículo {#pro}

Estas dos opciones necesitan MHM Rentiva Pro 6.9.0 con MHM Rentiva 6.7.0.

**Días mínimos de un periodo.** Los formularios de temporada y de periodo especial tienen el campo **Días mínimos**. Se aplica en cuanto un solo día facturado del alquiler cae en el periodo. Si el alquiler toca varios periodos, vale el mínimo más alto. Déjalo vacío para usar el mínimo general de los ajustes. Ejemplo: con 3 días para el verano, un alquiler de dos días en julio se rechaza.

Lo que ve el cliente si el verano exige 3 días como mínimo y elige dos:

![El formulario de reserva rechaza un alquiler de dos días en julio: el periodo mínimo es de 3 días](/img/docs/screens/pricing-calendar-min-days-es.webp)

**Precios por periodo de un vehículo.** Edita un vehículo y busca el cuadro **Precios por periodo**. Para cada periodo elige:

| Opción | Qué hace |
| --- | --- |
| **Usar la regla general** | El multiplicador del calendario de precios. |
| **Otro multiplicador** | Un multiplicador solo para este vehículo, de 0,1 a 100. |
| **Precio diario fijo** | Este precio por día. No se aplica el multiplicador del día de la semana. El vehículo debe tener su propio precio diario. |

Ejemplo: un vehículo cuesta 95 € al día y tiene un precio fijo de verano de 140 €. Cinco días de julio cuestan 700 €.

El cuadro con un precio fijo para el verano y otro multiplicador para Navidad. **Un día** muestra el resultado mientras escribes:

![Cuadro Precios por periodo de un vehículo: precio diario fijo en verano y otro multiplicador en Navidad](/img/docs/screens/pricing-calendar-vehicle-periods-es.webp)

Al borrar un periodo se eliminan también sus filas en los vehículos. Mientras los precios de temporada están desactivados, no se aplica ninguna de las dos opciones.

---

## Después de actualizar desde 6.6

Tus antiguos ajustes de temporadas y fin de semana pasan al calendario automáticamente y los precios no cambian. Conviene conocer dos casos:

- Si tu servidor y tu sitio usan zonas horarias distintas, los primeros o últimos días de un mes podían calcularse antes con el mes equivocado. El calendario usa la propia fecha de la reserva, así que esos días pueden tener ahora otro precio, el correcto. Un aviso te lo indica si afecta a tu sitio.
- Si un desarrollador había guardado un multiplicador base fuera de 0,1 a 100, se ajusta al límite más cercano.

Si vuelves a 6.6, cambias allí los ajustes de temporada y actualizas de nuevo, se conserva el calendario de la primera actualización.

---

## Si no se pueden calcular los precios

| Mensaje | Qué hacer |
| --- | --- |
| «No se puede leer el calendario de precios, por lo que no se pueden calcular los precios y las reservas están detenidas.» | Abre el calendario de precios, revisa los valores, vuelve a introducir tus temporadas y guarda. Al guardar se repara el calendario. |
| «No se ha encontrado el calendario de precios, por lo que se aplican los precios estándar.» | Abre el calendario de precios y guárdalo una vez. |
| «Ahora mismo no se pueden calcular los precios. Inténtalo de nuevo.» (lo ven los clientes) | Suele ser un problema breve de la base de datos. Si continúa, busca los dos mensajes anteriores en la administración. |

---

## Para desarrolladores

- Filtro `mhmrentiva_pricing_rule_for_date` ( $rule, $vehicle_id, $date, $context ): cambia la regla de un día para un vehículo.
- Filtro `mhmrentiva_min_rental_days` ( $min, $vehicle_id, $start_ts, $end_ts, $context ): cambia el número mínimo de días.
- REST, solo administradores: `GET` y `PUT mhm-rentiva/v1/pricing-calendar`, y `POST mhm-rentiva/v1/pricing-calendar/preview`.

### Registro de cambios
| Fecha | Versión | Nota |
| :--- | :--- | :--- |
| 23.12.2026 | 6.7.0 / Pro 6.9.0 | Página creada. |
