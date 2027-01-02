---
id: installation
title: "Instalación y primeros pasos"
sidebar_label: "Instalación"
sidebar_position: 2
slug: /getting-started/installation
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

MHM Rentiva es un plugin profesional diseñado para convertir tu sitio WordPress en una potente plataforma de alquiler de vehículos. Esta guía te acompaña en la instalación del plugin desde cero y en los pasos de configuración inicial.

:::tip Vídeo tutorial
Haz clic en el recuadro del vídeo de abajo para ver una guía de instalación paso a paso.
<div className="video-placeholder" style={{ border: '2px dashed #0f766e', padding: '40px', textAlign: 'center', borderRadius: '8px', background: '#f0fdfa', marginBottom: '20px' }}>
  <p><strong>🎥 Vídeo tutorial próximamente</strong></p>
  <small>Estará disponible aquí en cuanto se publique en nuestro canal oficial de YouTube.</small>
</div>
:::

---

## 1. Requisitos del sistema

Para un funcionamiento estable, tu servidor y tu instalación de WordPress deben cumplir los siguientes requisitos mínimos:

| Requisito | Versión mínima | Notas |
| :-- | :-- | :-- |
| **WordPress** | 7.0+ | Probado hasta WordPress 7.2. Se recomienda la última versión estable. |
| **PHP** | 8.2+ | Necesario por seguridad y rendimiento. |
| **WooCommerce** | Activo, versión actual | **Obligatorio** para todos los flujos de pago en el frontend. El plugin no se activará sin él. |
| **MHM Rentiva Pro** (opcional) | MHM Rentiva 6.7.0+ | Pro 6.9.0 necesita MHM Rentiva 6.7.0 o posterior; con una versión anterior de MHM Rentiva, Pro se desactiva automáticamente y muestra un aviso en la administración. |
| **Certificado SSL** | HTTPS | Necesario para que funcionen las pasarelas de pago (Stripe, iyzico, etc.). |
| **Estructura de enlaces permanentes** | Nombre de la entrada | Se recomienda `%postname%` para el SEO y el enrutamiento. |

---

## 2. Instalación paso a paso

MHM Rentiva está publicado en el [directorio de plugins de WordPress.org](https://wordpress.org/plugins/mhm-rentiva/), así que la vía habitual es la que ofrece el propio WordPress. Los otros dos métodos sirven para instalar una **versión concreta** en lugar de la versión actual.

### Método A: Desde el directorio de WordPress.org (recomendado)
1. Desde tu escritorio de WordPress, ve a **Plugins > Añadir nuevo**.
2. Busca **MHM Rentiva**.
3. Haz clic en **Instalar ahora** y, cuando termine el proceso, haz clic en **Activar**.

A partir de aquí, WordPress mantiene el plugin actualizado igual que cualquier otro plugin del directorio; no necesitas volver a descargar nada a mano.

---

![Resultados de búsqueda en Plugins > Añadir nuevo con MHM Rentiva en la lista](/img/docs/screens/plugin-search.webp)

*Captura de pantalla de los resultados de búsqueda en Plugins > Añadir nuevo con MHM Rentiva en la lista*

---

### Método B: Subir un archivo ZIP
Usa este método cuando necesites una versión concreta (por ejemplo, una versión de la [página de versiones de GitHub](https://github.com/MaxHandMade/mhm-rentiva/releases)) en lugar de la que está actualmente en el directorio.

1. Ve a **Plugins > Añadir nuevo** y haz clic en el botón **Subir plugin**.
2. Elige el archivo ZIP y haz clic en **Instalar ahora**.
3. Cuando termine el proceso, haz clic en **Activar plugin**.

---

![Pantalla de plugins tras activar MHM Rentiva](/img/docs/screens/plugin-activated.webp)

*La pantalla que muestra el botón «Activar plugin» tras una subida correcta*

---

### Método C: Mediante FTP/SFTP
1. Descomprime el archivo ZIP del plugin en una carpeta de tu ordenador.
2. Conéctate a tu servidor con un cliente FTP (como FileZilla).
3. Sube la carpeta descomprimida al directorio `/wp-content/plugins/`.
4. Activa el plugin desde tu escritorio de WordPress.

---

## 3. Acciones automáticas tras la instalación

Al activar el plugin, se ejecutan automáticamente en segundo plano las siguientes acciones:

1. **Tablas de la base de datos:** Se crean tablas funcionales como `payment_log`, `sessions` y `transfer_routes`.
2. **Registro de CPT:** Se registran los tipos de contenido personalizados `mhmrentiva_vehicle`, `mhmrentiva_booking` y `mhmrentiva_addon` y sus taxonomías relacionadas.
3. **Rol de cliente:** Se añade un rol de usuario personalizado llamado `mhmrentiva_customer`.
4. **Reglas de reescritura:** Los enlaces permanentes se actualizan automáticamente para las páginas de vehículos.

---

## 4. Asistente de configuración inicial

La primera vez que activas el plugin, el sistema te redirige automáticamente al **Asistente de configuración**. Este asistente:
- Comprueba tu servidor (PHP, WordPress, WooCommerce, HTTPS, WP-Cron, envío de correos electrónicos).
- Crea automáticamente las páginas necesarias (Formulario de reserva, Búsqueda, Resultados de búsqueda, Detalles del vehículo, Lista de vehículos, Formulario de contacto).
- Establece los datos del remitente de los correos electrónicos y los valores predeterminados básicos de visualización y de días de alquiler.

:::info Acceso manual
Si el asistente no se abre automáticamente, puedes iniciarlo manualmente desde **MHM Rentiva > Asistente de configuración** en el menú de administración de WordPress.
:::

**Idiomas:** MHM Rentiva incluye traducciones completas al turco, alemán, español, francés, italiano, portugués de Brasil, neerlandés, polaco y ruso (interfaz, avisos y correos electrónicos). Sigue el **Idioma del sitio** configurado en **Ajustes > General** de WordPress; cualquier otro idioma se puede traducir.

---

## Detalles técnicos (para desarrolladores)

Durante la activación, el plugin usa `register_activation_hook` para ejecutar la función `mhmrentiva_single_site_activation()`. Esa función mantiene actualizado el esquema de la base de datos mediante la clase `DatabaseMigrator`.

Cuando `WP_DEBUG` está activado durante el desarrollo, los errores de instalación aparecerán en los registros de PHP o en los recuadros de aviso de error en la parte superior de la pantalla.

---

## Actualización

WordPress actualiza MHM Rentiva como cualquier plugin del directorio. Si también usas **MHM Rentiva Pro**, actualiza primero MHM Rentiva (Lite) y después Pro.

:::info Actualización a la 6.10.0
Si usas MHM Rentiva Pro, actualiza **primero Pro a la 6.10.0** y después MHM Rentiva. Si vienes de la 6.7.x o una posterior, MHM Rentiva no ejecuta ningún paso de base de datos; Pro ejecuta dos y conserva tus datos. Vacía después la caché de páginas. En un sitio existente, **Reserva en una sola página** sigue desactivada y tus plazos de pago no cambian.
:::

:::info Cambios en la 6.4.0
MHM Rentiva ahora requiere WordPress 7.0 o posterior (antes era la 6.7). Después de actualizar, **vacía la caché de páginas** (la de tu proveedor de alojamiento, LiteSpeed Cache, WP Rocket, etc.): una página almacenada en caché con la 6.3.x conserva el marcado antiguo del formulario de reserva y del calendario, y los nuevos scripts no se ejecutarán en ella. La caché de corta duración propia de MHM Rentiva se actualiza sola.
:::

:::info Actualización a la 6.7.1
MHM Rentiva ahora requiere PHP 8.2 o posterior (antes era la 8.1). En un servidor con PHP 8.1, WordPress muestra la actualización, pero no la instala, y el sitio conserva su versión actual; pide a tu proveedor de alojamiento que cambie a una versión más reciente de PHP (la 8.3 es una buena opción). Si actualizas desde la 6.7.0, no se ejecuta ningún paso de base de datos y Pro 6.9.0 funciona tal cual con esta versión. Si actualizas desde la 6.6.x o una anterior, también se aplica la nota de la 6.7.0 que aparece más abajo.
:::

:::info Actualización a la 6.7.0
Esta actualización ejecuta un paso de base de datos: traslada tus ajustes de temporadas y fines de semana al nuevo [calendario de precios](../03-features-usage/pricing-calendar.md). Si usas MHM Rentiva Pro, actualiza primero MHM Rentiva a la 6.7.0 o posterior y después Pro a la 6.9.0: Pro 6.9.0 requiere MHM Rentiva 6.7.0 o posterior y, con una versión anterior, desactiva sus funciones y muestra un aviso en la administración.
:::

:::info Actualización a la 6.6.1
Esta actualización no ejecuta ningún paso de base de datos. Si usas MHM Rentiva Pro, actualiza también Pro a la 6.8.1: Pro 6.8.1 necesita MHM Rentiva 6.6.0 o posterior, y conviene actualizar ambos a la vez.
:::

:::info Actualización a la 6.6.0
Esta actualización no ejecuta ningún paso de base de datos. Si usas MHM Rentiva Pro, actualiza primero MHM Rentiva a la 6.6.0 y después Pro a la 6.8.0: Pro 6.8.0 necesita MHM Rentiva 6.6.0 o posterior y, junto a una versión anterior de MHM Rentiva, desactiva sus funciones y muestra un aviso en la administración. Todos los ajustes nuevos empiezan vacíos o desactivados, así que tu sitio se comporta como antes hasta que los actives.
:::

:::info Actualizar a la 6.5.2
Esta actualización no ejecuta ningún paso de base de datos. Si usas MHM Rentiva Pro, actualiza primero MHM Rentiva a la 6.5.2 y después Pro a la 6.7.2: Pro 6.7.2 necesita MHM Rentiva 6.5.2 o posterior y, junto a una versión anterior de MHM Rentiva, desactiva sus funciones y muestra un aviso en la administración. Actualiza ambos el mismo día: los correos propios de Pro imprimen los valores de los marcadores como texto solo a partir de Pro 6.7.2.
:::

:::info Actualizar a la 6.5.1
Esta actualización no ejecuta ningún paso de base de datos. Si usas MHM Rentiva Pro, actualiza primero MHM Rentiva a la 6.5.1 y después Pro a la 6.7.1: Pro 6.7.1 necesita MHM Rentiva 6.5.1 o posterior y, junto a una versión anterior de MHM Rentiva, desactiva sus funciones y muestra un aviso en el administrador.
:::

:::info Actualizar a la 6.5.0
Esta actualización no ejecuta ningún paso en la base de datos. **Vacía la caché de páginas** después, para que las páginas almacenadas en caché con la 6.4.x carguen el nuevo marcado de la tarjeta de reserva y de Mi cuenta. Si usas MHM Rentiva Pro, actualiza Pro a la 6.7.0 después de Lite 6.5.0: Pro 6.7.0 requiere MHM Rentiva 6.5.0 o posterior y, junto a una versión de Lite anterior, desactiva sus funciones y muestra el aviso «MHM Rentiva Pro requiere MHM Rentiva 6.5.0 o posterior. La versión X está activa, por lo que las funciones Pro están desactivadas hasta que se actualice MHM Rentiva.». Pro 6.6.0 sigue funcionando con Lite 6.5.0 hasta que lo actualices.
:::

---

### Resumen de la sección
- Se requieren **WordPress 7.0+**, **PHP 8.2+** y **WooCommerce**.
- Hay que completar el **Asistente de configuración** después de la instalación.
- Las tablas de la base de datos se crean automáticamente al activar el plugin.

### Registro de cambios
| Fecha | Versión | Nota |
| :--- | :--- | :--- |
| 02.01.2027 | 6.10.0 | Nota de actualización a la 6.10.0; se añaden el neerlandés, el polaco y el ruso a los idiomas incluidos. |
| 24.12.2026 | 6.7.1 | La versión mínima de PHP pasa a ser la 8.2; notas de actualización de la 6.7.1 y la 6.7.0; MHM Rentiva Pro 6.9.0 necesita MHM Rentiva 6.7.0 o posterior. |
| 15.12.2026 | 6.6.1 | Nota de actualización de la 6.6.1; MHM Rentiva Pro 6.8.1 necesita MHM Rentiva 6.6.0 o posterior y conviene actualizarlo a la vez. |
| 14.12.2026 | 6.6.0 | Probado hasta WordPress 7.2; nota de actualización de la 6.6.0; MHM Rentiva Pro 6.8.0 necesita MHM Rentiva 6.6.0 o posterior. |
| 03.12.2026 | 6.5.2 | Nota de actualización de la 6.5.2; Pro 6.7.2 necesita MHM Rentiva 6.5.2 o posterior. |
| 02.12.2026 | 6.5.1 | Nota de actualización de la 6.5.1; Pro 6.7.1 necesita MHM Rentiva 6.5.1 o posterior. |
| 18.11.2026 | 6.4.0 | Versión mínima de WordPress elevada a la 7.0; añadidos el requisito de Pro y las notas de actualización (caché de páginas); actualizada la descripción del asistente. |
| 01.12.2026 | 6.5.0 | Notas de actualización para la 6.5.0 y el requisito de Pro 6.7.0; idiomas incluidos. |
| 23.08.2026 | 6.0.7 | La instalación ahora empieza en el directorio de WordPress.org; identificadores posteriores a la activación actualizados por los cambios de nombre de la 6.0.0. |
| 23.04.2026 | 4.27.2 | Documentación sincronizada con la versión actual del plugin. |
| 18.03.2026 | 4.21.2 | Revisión del diseño y contenido ampliado. |
| 26.02.2026 | 4.21.0 | Creación de la versión inicial. |
