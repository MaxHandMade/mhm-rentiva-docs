---
id: license-management
title: "Gestión de licencias"
sidebar_label: "Gestión de licencias"
sidebar_position: 8
slug: /core-configuration/license
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

MHM Rentiva (Lite) es gratuito y no necesita clave de licencia. **MHM Rentiva Pro** es un plugin complementario independiente, y sus funciones (Transferencia VIP, Mensajería, Informes avanzados, el marketplace de vendedores y más) necesitan una clave de licencia válida. Con Pro instalado, gestiona tu clave desde el menú **MHM Rentiva > Licencia**.

---

## 💻 Entornos locales y de pruebas

**Se necesita una clave de licencia válida en todos los entornos**, incluidos los sitios locales y de pruebas (staging).

Las versiones anteriores desbloqueaban Pro automáticamente en los hosts que terminaban en `.dev`, `.local`, `.test`, `.staging` o `.localhost` («Modo desarrollador»). Esto se eliminó en la **5.0.0**: `.dev` es un dominio real que cualquiera puede registrar, así que un sitio en producción podía acabar con funciones de pago desbloqueadas por accidente. Ahora una función solo se concede mediante un token de licencia firmado que se verifica correctamente; no existe ninguna constante, opción o filtro que la active sin él.

Para trabajar en una copia local o de pruebas, activa allí tu licencia como lo harías en cualquier otro sitio. Si necesitas la clave en más de un sitio a la vez, desactívala primero en el sitio con el que hayas terminado (consulta más abajo).

---

## 🔁 La comprobación del sitio durante la activación

Al activar una clave, el servidor de licencias consulta de vuelta a tu sitio para confirmar que la solicitud procede realmente de él. El sitio responde únicamente con su hash del sitio. La constante `MHM_RENTIVA_LICENSE_PING_SECRET` ya no se lee, así que puedes quitarla de `wp-config.php`; dejarla allí no hace nada.

---

## 🟢 Estado y activación de la licencia

**MHM Rentiva > Licencia** es una única pantalla que siempre muestra el estado de tu licencia, desde la primera activación hasta una clave caducada. Nunca muestra la clave completa: la clave aparece enmascarada y no vuelve a mostrarse completa después de activarla.

La pantalla muestra uno de estos estados:

1. **Activa tu licencia** (todavía sin clave): pega la clave del correo electrónico de tu compra en **Clave de licencia** y pulsa **Activar licencia**. La clave se guarda en este sitio.
2. **Licencia activa:** la etiqueta indica **Actualizaciones activas**, y la tarjeta muestra lo que está activo en este sitio, la **Clave** enmascarada, la **Última comprobación** y, en **Suscripción**, un botón **Gestionar suscripción**.
3. **Licencia a punto de caducar:** se muestra cuando quedan 30 días o menos. Indica la fecha de finalización y los días restantes (la etiqueta se vuelve roja cuando quedan 7 días o menos) y ofrece **Gestionar suscripción** y una explicación de cómo funciona la renovación. Pro sigue activo hasta el final.
4. **Periodo de gracia sin conexión:** no se puede contactar con el servidor de licencias, pero la última comprobación se hizo hace menos de siete días. Las funciones Pro siguen activas durante los días restantes y no cambia nada si la conexión se recupera a tiempo.
5. **Servidor de licencias sin respuesta durante 7 días:** tras el periodo de gracia, la tarjeta indica que no se ha podido contactar con el servidor durante 7 días, por lo que las funciones Pro se pausan mientras los alquileres siguen funcionando. Revisa la conexión del sitio y pulsa **Comprobar ahora**. La activación se conserva; las funciones vuelven con la siguiente comprobación correcta.
6. **No se ha podido verificar:** la clave está guardada, pero no se puede verificar en este sitio. Las funciones Pro y las actualizaciones están desactivadas por ahora. La tarjeta indica los pasos: pulsa **Comprobar ahora**; si has cambiado la dirección del sitio o has copiado el sitio, desactiva la licencia en este sitio y vuelve a activarla; si sigue ocurriendo, pulsa **Contactar con soporte**.
7. **Licencia caducada** o **Licencia no activa:** la fecha de finalización ha pasado (o la clave ha sido rechazada). Se ofrecen **Renovar licencia** y un campo **Nueva clave de licencia**. Los alquileres siguen funcionando; solo se detienen las funciones Pro, las actualizaciones y el soporte. Mientras Pro está activo, las comisiones de los vendedores se siguen registrando, así que las ganancias del vendedor están completas cuando renuevas; los pagos esperan a la licencia (consulta [Gestión de vendedores](/docs/vendor/vendor-management#commission-and-the-remainder)).

Cuando podrían aplicarse dos estados, la pantalla elige el primero que encaje en este orden: gracia sin conexión, sin conexión tras el periodo de gracia, no se ha podido verificar, caducada, no activa, a punto de caducar, activa. **Comprobar ahora** vuelve a consultar al servidor de licencias al instante.

**Mover la licencia a otro sitio:** una licencia funciona en un solo sitio. **Desactivar en este sitio** (tras confirmar con **Sí, desactivar**) la libera, para que puedas activar la clave en otro sitio. De lo contrario, el nuevo sitio puede responder que la licencia tiene demasiadas activaciones. La confirmación se abre debajo del texto de la tarjeta.

---
## 💎 Qué incluye Lite y qué añade Pro

Lite **no tiene límites de vehículos, reservas, clientes ni servicios adicionales, ni temporizadores de funciones, ni pantallas bloqueadas**. Pro no amplía ningún límite de Lite; añade sus propios módulos. Cada módulo Pro solo se habilita cuando tu licencia lo incluye.

| Área | Incluido en Lite | Añade con Pro |
| :--- | :--- | :--- |
| **Vehículos, reservas, clientes, servicios adicionales** | Tantos como necesites, sin límites | Nada adicional (no hay ningún límite que ampliar) |
| **Galería del vehículo** | Hasta el número de imágenes definido en los ajustes (50 por vehículo de forma predeterminada) | Nada adicional |
| **Escritorio** | Tarjetas de estadísticas, gráfico de ingresos, reservas recientes, próximas operaciones, resúmenes de estado y de pagos | Nada adicional |
| **Informes** | Solo las métricas del escritorio | La pantalla **Informes**: informes de ingresos, reservas y clientes |
| **Exportar** | Lista de clientes en CSV | **Exportación ampliada**: reservas, vehículos y registros en CSV o JSON, con filtros |
| **Correo electrónico** | 14 plantillas editables (reserva, estado, cancelación, recordatorio, reembolso, bienvenida, comprobante sin conexión, pago restante) | Plantillas adicionales para los módulos propios de Pro (vendedores, anuncios, pagos a proveedores, mensajes) |
| **Mensajería** | Formulario de contacto y la pantalla de mensajes de contacto | **Mensajes**: conversaciones entre cliente y administrador, también en Mi cuenta del cliente |
| **Marketplace de vendedores y pagos a proveedores** | — | Solicitudes de vendedores, panel de vendedor, comisiones, pagos a proveedores e informes de vendedores |
| **Transferencia VIP** | — | Ubicaciones, rutas, búsqueda y reserva de transferencias (se habilita con cualquier licencia Pro activa) |
| **Privacidad / RGPD** | Exportación y borrado de datos personales en las herramientas de privacidad de WordPress (reservas, mensajes de contacto, registro de correos electrónicos, datos de la cuenta, registro de la aplicación) y el texto de la guía de la política | La tarjeta de consentimiento y las solicitudes de datos en Mi cuenta, la exportación y el borrado de los mensajes, los datos de vendedores y los registros de consentimiento de Pro, y la limpieza por conservación de datos (consulta [Privacidad y datos personales](../03-features-usage/privacy-personal-data.md)) |

---

## ⏰ Recordatorio de renovación y problemas de conexión (Pro)

- **Recordatorio de renovación:** En los últimos 14 días antes de que caduque la licencia, un aviso indica la **fecha de caducidad** e incluye un botón **Gestionar licencia** que abre la página de la licencia. Solo se muestra en las pantallas de MHM Rentiva, en **Plugins** y en el escritorio de WordPress, no en todas las páginas de administración. **Recordármelo dentro de 3 días** lo oculta para ti durante tres días; el botón solo se ofrece mientras queden al menos cuatro días, y el último día el recordatorio se muestra siempre.
- **Problemas con el servidor de licencias:** Si no se puede contactar con el servidor de licencias, este responde con un fallo temporal (HTTP 5xx) o un límite de peticiones (HTTP 429), o la respuesta no procede del propio servidor (por ejemplo, una página de portal cautivo), Pro no se desactiva: sigue funcionando hasta **siete días** después de la última comprobación de licencia correcta y muestra un aviso de **Advertencia de conexión**.
- **Más de siete días:** Si la licencia sigue sin poder verificarse después de siete días, Pro **pausa** sus funciones y muestra un aviso con un botón **Comprobar ahora**; la pantalla de la licencia indica que no se ha podido contactar con el servidor durante 7 días. La activación se conserva: las funciones vuelven por sí solas con la siguiente comprobación correcta (la comprobación programada se ejecuta cada seis horas; **Comprobar ahora** comprueba al instante), así que no necesitas volver a activarla.
- **Un rechazo real:** Cualquier rechazo del servidor de licencias (por ejemplo, una licencia no válida, revocada o desconocida) sigue desactivando Pro.

:::info Cambiado en Pro 6.5.0
El recordatorio de renovación indica la fecha de caducidad, enlaza a la página de la licencia y ya no aparece en todas las páginas de administración.
:::

:::info Cambiado en Pro 6.5.1
Cuando la licencia no puede verificarse durante más de siete días, Pro se pausa en lugar de eliminar la activación del sitio, y se reactiva por sí solo con la siguiente comprobación correcta.
:::

---

### Resumen de la sección
- Lite funciona sin licencia y no tiene límites; una clave de licencia solo desbloquea los módulos de MHM Rentiva Pro.
- Tu licencia se activa o se desactiva en un solo paso desde el menú **MHM Rentiva > Licencia**.
- Se necesita una licencia válida en todas partes, incluidos los sitios locales y de pruebas; desde la 5.0.0 no existe ningún entorno que desbloquee Pro sin ella.
- Antes de cambiar de dominio, libera siempre la licencia antigua con el botón **Desactivar**.

### Registro de cambios
| Fecha | Versión | Nota |
| :--- | :--- | :--- |
| 03.12.2026 | Pro 6.7.2 | Las comisiones de vendedores se registran con la licencia caducada; la confirmación de desactivación aparece bajo el texto de la tarjeta de traslado. |
| 02.12.2026 | Pro 6.7.1 | La comprobación del sitio al activar responde solo con el hash del sitio; la constante PING_SECRET ya no se lee. |
| 01.12.2026 | Pro 6.7.0 | Rediseño de la pantalla de la licencia: clave enmascarada, una tarjeta por estado en un orden fijo, un mensaje claro tras el periodo de gracia sin conexión y un diseño que se adapta al móvil. |
| 19.11.2026 | Pro 6.5.1 | Documentada la pausa tras siete días sin una licencia verificada y la recuperación sin volver a activar. |
| 18.11.2026 | 6.4.0 / Pro 6.5.0 | Documentados el recordatorio de renovación, el margen de siete días durante problemas con el servidor de licencias y la división de Privacidad / RGPD entre Lite y Pro. |
| 09.11.2026 | 6.3.1 | Corrección: Lite no tiene límites de vehículos, reservas, clientes ni servicios adicionales desde la 5.2.0. La antigua tabla «Lite (Límite) / Pro (Ilimitado)» se ha sustituido por lo que incluye Lite y lo que añade Pro, verificado con el código del plugin. Se han eliminado «API REST completa» y «Notificaciones por correo electrónico» como elementos exclusivos de Pro. |
| 23.04.2026 | 4.27.2 | Añadida la traducción al inglés. |
| 27.03.2026 | 4.23.0 | Actualizados los límites de Lite (vehículos: 3→5, clientes: 3→10, galería: 3→5). Separadas las funciones exclusivas de Pro: Vendedores y pagos a proveedores, RGPD, Notificaciones por correo electrónico. |
| 19.03.2026 | 4.21.2 | Guía de gestión de licencias modernizada con imágenes y notas técnicas. |
| 26.02.2026 | 4.21.0 | Creada la versión inicial. |
