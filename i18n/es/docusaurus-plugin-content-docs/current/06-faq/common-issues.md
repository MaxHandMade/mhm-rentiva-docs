---
id: common-issues
title: "Problemas comunes y soluciones"
sidebar_label: "Problemas comunes"
sidebar_position: 10
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Propósito
Esta página recoge los problemas técnicos y operativos más comunes con los que pueden encontrarse los usuarios y administradores de MHM Rentiva, junto con pasos rápidos para resolverlos.
:::

# 🛠️ Problemas comunes y soluciones

Los temas siguientes están organizados en torno a los escenarios que aparecen con más frecuencia en las solicitudes de soporte.

---

## 📅 1. Problemas de reservas y calendario

### ¿Se crea una reserva pero no aparece en el calendario?
- **Motivo:** El calendario muestra las reservas con estado `pending`, `confirmed`, `in_progress` o `completed`. Una reserva cancelada, reembolsada o de cliente no presentado, o que está en la papelera, no se muestra.
- **Solución:** Comprueba el estado en la lista de reservas. Si la reserva debe ocupar el calendario, reábrela o restáurala.

### ¿Aparece el error «Las fechas seleccionadas no están disponibles»?
- **Motivo:** Hay otra reserva confirmada en esas fechas o el vehículo está en modo «Mantenimiento».
- **Solución:** Revisa las restricciones personalizadas en `Vehicle Settings > Availability` o examina los conflictos de `Util::has_overlap()`.

### ¿Los visitantes ven «Ahora mismo no se pueden calcular los precios. Inténtalo de nuevo.»?
- **Motivo:** No se ha podido leer el calendario de precios. En lugar de un precio incorrecto, no se muestra ningún precio y no se reserva nada.
- **Solución:** Suele ser un problema breve de la base de datos que se resuelve solo. Si continúa, abre **MHM Rentiva > Calendario de precios**, revisa los valores y guarda los cambios; al guardar se repara el calendario. Consulta [Calendario de precios](../03-features-usage/pricing-calendar.md).

### ¿Se rechaza una reserva por el número de días?
- **Motivo:** El alquiler es más corto o más largo que los límites de **Ajustes > Gestión de vehículos**, o más corto que los días mínimos de un periodo del calendario de precios (Pro).
- **Solución:** Cambia los límites, o introduce tú la reserva y marca **Guardar fuera de las reglas de alquiler**. Consulta [Límites de días de alquiler](../03-features-usage/bookings.md#rental-day-limits).

---

## 💳 2. Pagos e integración con WooCommerce

### ¿El pago se ha realizado correctamente pero el estado de la reserva no ha cambiado?
- **Motivo:** La señal del webhook de WooCommerce o del IPN (Instant Payment Notification) no llega a MHM Rentiva.
- **Solución:**
    1. Revisa los registros de errores en WooCommerce > Estado > Registros.
    2. Usa `Order > Actions > Re-send Payment Notification` para activarlo manualmente.
    3. Verifica las correspondencias de estados en la clase `WooCommerceBridge`.

### ¿Aparece el error «No hay métodos de pago disponibles» en la página de pago?
- **Motivo:** La moneda definida para el vehículo no coincide con la moneda aceptada por el método de pago.
- **Solución:** Revisa los ajustes de `CurrencyHelper` y las restricciones de los métodos de pago de WooCommerce.

### ¿Falta la opción de anticipo, se rechaza un cupón o se ha cancelado una reserva por un importe restante sin pagar?
- **Motivo:** **Pago restante** está configurado como **En línea** en **Ajustes > Gestión de reservas**. El anticipo solo se ofrece cuando hay tiempo para pagar el resto, una reserva pagada en línea se paga por separado sin cupones y un importe restante sin pagar cancela la reserva al llegar el plazo límite.
- **Solución:** Consulta [Pago restante: preguntas frecuentes](./payment-troubleshooting.md#remaining-payment-faq).

---

## 👤 3. Problemas de vendedores

### ¿No puedes acceder al panel del vendedor (error 403)?
- **Motivo:** Al usuario no se le ha asignado el rol `rentiva_vendor` o la cuenta está en estado «Suspendido».
- **Solución:** Activa la cuenta desde el perfil del usuario y verifica el rol.

### ¿El saldo del vendedor muestra 0?
- **Motivo:** La reserva todavía no ha pasado al estado `completed` o la entrada del libro de cuentas (Ledger) todavía no se ha `cleared`.
- **Solución:** Revisa la sección «Ciclo de ganancias» en la documentación de `Payouts & Ledger`.

---

## ⚡ 4. Problemas de rendimiento e interfaz

### ¿Los cambios no se reflejan en la parte pública?
- **Motivo:** Caché de página agresiva (WP Rocket, LiteSpeed, etc.) o caché del navegador.
- **Solución:**
    1. Vacía la caché («Cache Flush») desde los ajustes de MHM Rentiva.
    2. Prueba a usar el parámetro `cache="false"` en los shortcodes.

### ¿En un sitio con Polylang o WPML los visitantes ven nombres en otro idioma?
- **Desde la 6.4.0:** el mensaje de disponibilidad de la página del vehículo y los nombres de combustible, transmisión y categoría de la barra lateral de búsqueda aparecen en el idioma de cada visitante. Las cachés compartidas de MHM Rentiva no almacenan texto; los nombres de las categorías se leen de los términos de tu plugin de traducción.
- **Solución si un idioma sigue mostrando nombres incorrectos:** traduce las categorías de vehículos en tu plugin de traducción y vacía la caché de página.

### ¿Cómo configuro un sitio en más de un idioma? {#multilingual-site}
Desde la 6.10.0, los enlaces, las direcciones de los vehículos, el menú de idiomas y hreflang llevan a la página en el idioma del visitante. Se ha probado con Polylang.
1. **Páginas:** crea cada página de MHM Rentiva una vez por idioma y enlaza las páginas como traducciones entre sí en tu plugin de idiomas.
2. **Vehículos:** no los traduzcas. Mantén una sola copia de cada vehículo; se muestra en todos los idiomas. Si tu plugin de idiomas mantiene una copia para cada idioma, cada copia tiene su propio calendario y el mismo vehículo puede alquilarse dos veces. MHM Rentiva te avisa de ello.
3. **Carrito, finalizar compra y Mi cuenta:** estas páginas pertenecen a WooCommerce, así que las asigna el complemento para WooCommerce de tu plugin de idiomas. Solo con Polylang gratuito, la página de finalizar compra aparece en el idioma principal.
4. **Páginas de vendedores (Pro):** el directorio de vendedores y cada página de vendedor tienen una dirección en cada idioma. La palabra de la dirección es la misma en todos los idiomas.

### ¿No funcionan el mapa o los servicios de ubicación?
- **Motivo:** Clave de la API de Google Maps no válida o HTTP referer restringido.
- **Solución:** Prueba la clave desde MHM Rentiva > Ajustes > pestaña API.

---

## 📝 Lista de comprobación para la resolución de problemas
Si el problema continúa, sigue estos pasos:
1. Activa el modo `WP_DEBUG`.
2. Revisa los registros de `AdvancedLogger` (registros del sistema).
3. Desactiva temporalmente los demás plugins para comprobar si hay conflictos entre plugins.

## Registro de cambios
| Fecha | Versión | Nota |
|---|---|---|
| 02.01.2027 | 6.10.0 | Configurar un sitio multilingüe. |
| 23.12.2026 | 6.7.0 | Precios que no se pueden calcular y reservas rechazadas por el número de días. |
| 01.12.2026 | 6.5.0 | Se ha añadido la pregunta sobre el pago restante. |
| 18.11.2026 | 6.4.0 | Se ha añadido la nota sobre multilingüismo (Polylang/WPML). |
| 23.04.2026 | 4.27.2 | Se ha añadido la traducción al inglés. |
| 19.03.2026 | 4.21.2 | Se han añadido elementos detallados de resolución de problemas para reservas, pagos y vendedores. |
