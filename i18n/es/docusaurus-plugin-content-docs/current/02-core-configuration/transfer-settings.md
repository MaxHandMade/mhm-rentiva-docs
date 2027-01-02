---
id: transfer-settings
title: "Ajustes de transferencias"
sidebar_label: "Ajustes de transferencias"
sidebar_position: 4
slug: /core-configuration/transfer-settings
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Función Pro
Esta página documenta una función del complemento **MHM Rentiva Pro**. No forma parte de la edición gratuita
Lite de WordPress.org y requiere tener Pro instalado junto a Lite, además de una licencia válida.
Consulta [Ediciones — Lite frente a Pro](/docs/) para ver la división completa, o consigue Pro en [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

La pestaña Ajustes de transferencias es donde configuras el pago, los porcentajes de anticipo, los tipos de ubicación personalizados y las reglas de recogida en el aeropuerto para los servicios de transferencia VIP. Accede a ella desde la pestaña **MHM Rentiva > Ajustes > Ajustes de transferencias**.

---

## 🛠️ Herramientas de acceso rápido

En la esquina superior derecha de la página aparecen dos botones de acceso directo:

- **Gestionar ubicaciones:** Abre la pestaña **Ubicaciones** de la pantalla Ubicaciones, donde defines aeropuertos, hoteles o zonas personalizadas.
- **Gestionar rutas:** Abre la pestaña **Rutas** de la misma pantalla, donde defines los precios de las transferencias y los trayectos entre ubicaciones.

---

## 💳 Configuración de transferencias

Reglas que determinan cómo pagan los clientes las reservas de transferencias:

- **Tipo de pago:**
    - **Pago completo obligatorio:** El importe total se cobra en el momento de la reserva.
    - **Anticipo (porcentaje):** Solo se cobra en línea un porcentaje definido; el resto se paga más tarde. Un vehículo con su propio porcentaje de anticipo usa ese porcentaje en lugar de este ajuste.
    - **Pago en el vehículo** (desde Pro 6.10.0): no se paga nada en el sitio. El visitante envía una solicitud, tú la apruebas y el pasajero paga en el vehículo. Se aplica a tus propios vehículos; los traslados con el vehículo de un vendedor se pagan como antes. Necesita MHM Rentiva 6.10.0.
- **Porcentaje de anticipo (%):** Si el tipo de pago es un anticipo, este es el porcentaje que se cobra en línea cuando el vehículo no tiene un porcentaje de anticipo propio (de 1 a 100, 20 por defecto).
- **Tipos de ubicación personalizados:** Introduce nombres para categorías personalizadas además de los tipos estándar (Aeropuerto, Hotel, Puerto / Crucero, Estación de tren / autobús, Centro de la ciudad, Hospital / Clínica), por ejemplo, Estadio o Recinto ferial. Introduce uno por línea. Se añaden a la lista **Tipo** cuando creas una ubicación en **MHM Rentiva > Ubicaciones**.
- **Pedir la dirección** (desde Pro 6.10.0): muestra un campo de dirección opcional para cada extremo del traslado que no sea un aeropuerto, como el hotel o la casa donde se recoge o se deja al pasajero. Activado por defecto. La dirección se muestra en la pantalla de la reserva y en la lista de traslados.
- **Sugerencias de direcciones (clave API de Geoapify)** (desde Pro 6.10.0): sugiere direcciones mientras el pasajero escribe. Introduce tu propia clave de Geoapify, un servicio de mapas con un plan gratuito. El texto escrito llega a Geoapify a través de tu sitio: el navegador del visitante nunca recibe la clave y Geoapify nunca recibe la dirección IP del visitante. Déjalo vacío para no tener sugerencias.

---

## ✈️ Recogida en el aeropuerto

Estos ajustes se aplican a las transferencias que empiezan en una ubicación del tipo **Aeropuerto**. Consulta [Transferencia VIP](../03-features-usage/vip-transfer.md#airport-pickup) para ver cómo funcionan.

- **Tiempo de espera gratuito (minutos):** Cuánto tiempo espera el conductor sin coste tras la hora de aterrizaje. 0 significa que no hay espera gratuita (60 por defecto, 240 como máximo).
- **Tarifa de espera tras el tiempo gratuito:** Un importe por cada 15 minutos en la moneda del sitio, que se muestra solo a título informativo y se paga al conductor; el sitio no lo cobra. Déjalo vacío para ocultar la línea de la tarifa. Se puede usar la coma como separador decimal ("12,5").
- **Solicitar el número de vuelo:** Muestra al cliente un campo opcional para el número de vuelo (activado por defecto).

Los cambios solo se aplican a las reservas nuevas.

---

### 🖼️ IMAGEN: PANEL DE AJUSTES DE TRANSFERENCIAS
*(Pestaña Ajustes > Ajustes de transferencias: campos de pago, tipo de ubicación personalizado y recogida en el aeropuerto)*

---

## 💡 Enlaces relacionados
Para sacar el máximo partido al sistema de transferencias, consulta la siguiente documentación:
- [Gestión de ubicaciones](../03-features-usage/locations.md)
- [Rutas y precios de transferencias](../03-features-usage/transfer-routes.md)
- [Transferencia VIP](../03-features-usage/vip-transfer.md)

---

### Resumen de la sección
- Usa **Tipo de pago** para definir tu estrategia de cobro (completo/parcial).
- Usa **Tipos de ubicación personalizados** para ampliar la lista de tipos de ubicación.
- Usa la sección **Recogida en el aeropuerto** para establecer el margen de espera gratuito y la pregunta sobre el número de vuelo.
- Usa los botones de **acceso rápido** para ir a las pestañas Ubicaciones y Rutas.

### Registro de cambios
| Fecha | Versión | Nota |
| :--- | :--- | :--- |
| 02.01.2027 | Pro 6.10.0 | Se añaden Pago en el vehículo, Pedir la dirección y las sugerencias de direcciones. |
| 01.12.2026 | Pro 6.7.0 | Se añade la sección Recogida en el aeropuerto; los botones de acceso rápido abren las pestañas de la pantalla Ubicaciones; los tipos de pago coinciden con el plugin. |
| 23.04.2026 | 4.27.2 | Se añade la traducción al inglés. |
| 19.03.2026 | 4.21.2 | Documentación de Ajustes de transferencias actualizada a partir de una captura de pantalla del panel y del análisis del código. |
