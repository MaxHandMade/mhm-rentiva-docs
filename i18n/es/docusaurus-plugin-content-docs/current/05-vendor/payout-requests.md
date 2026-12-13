---
id: payout-requests
title: "Solicitudes de pago"
sidebar_label: "Solicitudes de pago"
sidebar_position: 1
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Función Pro
Esta página documenta una funcionalidad del complemento **MHM Rentiva Pro**. No forma parte de la edición gratuita
Lite de WordPress.org y requiere Pro instalado junto a Lite, además de una licencia válida.
Consulta [Ediciones — Lite vs Pro](/docs/) para ver la división completa, u obtén Pro en [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

Cuando el mercado de vendedores está activo, el pago a los vendedores de lo que han ganado se gestiona en la pantalla **MHM Rentiva > Solicitudes de pago**.

:::info MHM Rentiva no mueve dinero
Tú envías el pago desde tu propio banco al IBAN que aparece en la solicitud. Aprobar una solicitud en MHM Rentiva solo registra que has pagado: el vendedor recibe el recibo por correo electrónico y el importe sale de su saldo.
:::

---

## 📅 Flujo de las solicitudes de pago

1. **Solicitud:** el vendedor pide un pago en el panel de vendedor (**Ganancias y pagos > Solicitar un pago**). El importe debe alcanzar el importe mínimo de pago y el vendedor necesita tener un IBAN registrado. Un vendedor solo puede tener una solicitud abierta a la vez. Un administrador también puede abrir una: cuando un vendedor se cancela y se bloquea, todo el saldo restante pasa a una única solicitud, sin mínimo (se marca como **Solicitud de cierre**).
2. **Revisión:** ves las solicitudes en espera en la pantalla.
3. **Pago:** envías el importe desde tu banco.
4. **Aprobación:** apruebas la solicitud e introduces el número de transferencia del banco. Se emite el recibo y la solicitud pasa a **Pagado**.

### La pantalla
- **Tarjetas:** **Solicitudes en espera**, **Total en espera**, **Pagado este mes** y **La que más espera**.
- **Pestañas:** **En espera**, **Pagado**, **Rechazado**, **Fallido** y **Todos**, con una búsqueda por vendedor y **Descargar como CSV**.
- **Tabla:** solicitud, vendedor, importe, saldo disponible, IBAN, fecha, estado y los botones **Aprobar** y **Rechazar**. Una solicitud sin IBAN indica *Sin IBAN* y enlaza a la página del vendedor, donde puedes obtener los datos bancarios.
- **Aprobar:** la ventana muestra el vendedor, el importe y el IBAN (la consulta del IBAN queda registrada). Marcas *He enviado el importe a este IBAN desde mi propio banco* y puedes añadir la **Referencia bancaria**, que se imprime en el recibo. **Aprobar y enviar el recibo** lo finaliza. Selecciona varias filas y usa **Aprobar seleccionadas** para aprobarlas a la vez.
- **Rechazar:** es obligatorio indicar un **Motivo del rechazo**. El importe se queda en el saldo del vendedor; el vendedor recibe el motivo por correo electrónico y lo ve en el panel.
- **Pagos congelados:** mientras **Ajustes > Mercado de vendedores > Pagos a vendedores > Congelar todos los pagos a vendedores** esté activado, no se puede aprobar nada y la pantalla lo indica. El **Importe mínimo de pago** está en la misma sección.

## 🏧 Parámetros de cálculo de las ganancias

El sistema tiene en cuenta los siguientes elementos:
- **Tarifa total del alquiler:** el importe neto del alquiler del vehículo.
- **Comisión de la plataforma:** la parte que retiene el administrador.
- **Ingresos adicionales:** ingresos extra por servicios como seguro, silla infantil, etc.

<div style={{ border: '1px solid #e5e7eb', padding: '20px', borderRadius: '8px', background: '#f9fafb', marginBottom: '20px' }}>
  <strong>📸 Imagen próximamente: lista de solicitudes de pago</strong><br/>
  <em>Aquí aparecerá la pantalla de gestión de pagos de MHM Rentiva.</em>
</div>

---

## 📄 Extractos de pago (v4.61.0)

Cuando apruebas un pago, el sistema genera automáticamente un **extracto de pago** (_hakediş makbuzu_) para el periodo que cubre ese pago. El extracto tiene una **numeración secuencial** (p. ej., `MKB-2026-0001`) y se congela como un **registro inmutable** en el momento de la aprobación: nunca se reescribe después, por lo que siempre refleja las cifras tal como eran cuando se pagó al vendedor.

El extracto enumera todos los movimientos contables del periodo —ganancias y posibles penalizaciones— con los totales del periodo y el importe pagado. El vendedor recibe automáticamente un **correo electrónico** con un enlace para verlo e imprimirlo desde su panel.

### Dónde encontrarlo

- **Administrador:** el número del extracto y un enlace **Ver** aparecen en la pantalla **Solicitudes de pago**, junto al pago aprobado.
- **Vendedor:** el extracto aparece en las solicitudes de pago del vendedor (**Recibo**), y el correo electrónico enlaza directamente a él (se abre desde la propia sesión del vendedor en el panel).

### Desglose de la comisión

Cada línea de ganancia del extracto muestra el desglose completo, para que el vendedor vea exactamente cómo se ha calculado su importe neto:

| Columna | Significado |
| :--- | :--- |
| **Bruto** | El importe total de la reserva antes de la comisión. |
| **Comisión** | El porcentaje de la plataforma y el importe deducido (p. ej., `%20 · 400.00`). |
| **Neto** | Lo que el vendedor ha ganado realmente (Bruto − Comisión). |

Una fila **"Comisión total deducida"** del periodo suma la comisión de todas las ganancias del extracto. Las líneas de penalización y reembolso muestran "—" en Bruto/Comisión (no llevan comisión). Los extractos emitidos **antes de la v4.61.0** no se registraron con este detalle y solo muestran el importe neto.

**Reembolsos del periodo.** Los reembolsos a clientes aparecen en una línea aparte, **Reembolsos del periodo**, y no cuentan como penalizaciones. Un extracto anterior muestra cada reembolso una sola vez. Los totales no cambian.

### Imagen de marca del extracto

El extracto lleva la identidad de tu empresa. En **Ajustes → Mercado de vendedores → Extracto de pago** puedes configurar:

- Nombre de la empresa, dirección, delegación de Hacienda y número de identificación fiscal, teléfono y correo electrónico
- Un **logotipo** de la empresa
- Una **nota al pie** personalizada (p. ej., un aviso legal)

La imagen de marca se aplica **al visualizar el extracto**, por lo que cualquier cambio en estos ajustes se refleja de inmediato en todos los extractos, incluidos los ya emitidos.

---

## 🛠️ Infraestructura técnica

Todos los registros de ganancias se almacenan de forma atómica en la tabla `mhmrentiva_ledger`. Un reembolso se registra como un cargo contra el vendedor cuyo abono revierte. Los extractos se guardan como una instantánea inmutable en el registro del pago aprobado y se generan bajo demanda.

---

### Resumen de la sección
- **Pago** es el sistema que gestiona las ganancias de los vendedores.
- El **seguimiento del saldo** se actualiza automáticamente después de cada reserva.
- Las **solicitudes** se completan con la aprobación del administrador.

### Registro de cambios
| Fecha | Versión | Nota |
| :--- | :--- | :--- |
| 02.12.2026 | Pro 6.7.1 | Los reembolsos a clientes son una línea aparte, Reembolsos del periodo, en el extracto. |
| 01.12.2026 | Pro 6.7.0 | Documentada la pantalla Solicitudes de pago: tú envías el pago, apruebas con la referencia bancaria o rechazas con un motivo, aprobación masiva, CSV, solicitudes de cierre, una solicitud abierta por vendedor. |
| 29.06.2026 | 4.61.0 | Documentados los extractos de pago (numerados, imprimibles), el desglose de la comisión y la imagen de marca del extracto. |
| 23.04.2026 | 4.27.2 | Añadida la traducción al inglés. |
| 18.03.2026 | 4.21.2 | Creado el nuevo documento. |
