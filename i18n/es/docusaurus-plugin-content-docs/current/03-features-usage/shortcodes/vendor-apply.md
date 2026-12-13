---
title: "Formulario de solicitud de vendedor"
description: "Guía de uso y referencia técnica del módulo Formulario de solicitud de vendedor."
sidebar_position: 24
---
![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Función Pro
Esta página documenta una función del complemento **MHM Rentiva Pro**. No forma parte de la edición gratuita
Lite de WordPress.org y requiere tener Pro instalado junto con Lite, además de una licencia válida.
Consulta [Ediciones: Lite frente a Pro](/docs/) para ver la división completa, o consigue Pro en [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Propósito
Esta página describe el módulo Formulario de solicitud de vendedor como referencia estándar, y abarca tanto los aspectos técnicos como los operativos.
:::

# 🚗 Formulario de solicitud de vendedor

## Contenido
- Uso
- Características
- Notas para desarrolladores

El módulo Formulario de solicitud de vendedor está diseñado para gestionar y presentar a los visitantes los procesos de alta de **vendedor** en la plataforma MHM Rentiva.

## Uso

:::tip IMAGEN PRÓXIMAMENTE
Aquí se añadirá una captura de pantalla que muestre el aspecto en el frontend (de cara al visitante) de este módulo.
:::

Para añadir este módulo a cualquier página o entrada, usa el siguiente shortcode:

```shortcode
[rentiva_vendor_apply]
```

También puedes insertarlo visualmente desde el editor de bloques Gutenberg seleccionando **"MHM Rentiva → Formulario de solicitud de vendedor"**.

### Parámetros

Los siguientes parámetros están disponibles en el shortcode:

| Parámetro | Valor predeterminado | Descripción |
| :--- | :--- | :--- |
| - | - | Este shortcode no admite parámetros. |


## Características

### 📱 Diseño adaptable
- **Móvil:** diseño de una sola columna.
- **Tableta (menos de 782px):** vista optimizada.
- **Escritorio:** vista completa con el número de columnas o el ancho configurados.

### 🚀 Orientado al rendimiento
- **Caché inteligente:** el sistema optimiza y almacena en caché las consultas a la base de datos.
- **Carga condicional:** los recursos estáticos solo se cargan en las páginas donde se usa el módulo.

### 📜 Acuerdo de vendedor

Cuando **Exigir acuerdo de vendedor** está activado (**Ajustes → Mercado de vendedores → Acuerdo de vendedor**), el formulario muestra el texto del acuerdo y una casilla de consentimiento obligatoria; la solicitud no se puede enviar sin marcarla. Si el texto está vacío, se muestra en su lugar una plantilla integrada. Es un punto de partida, no asesoramiento legal: revísala y adáptala a tu negocio y a la legislación local. El texto admite `# Heading`, `**bold**`, `- list item` y `---`. Consulta [Alta de vendedores](/docs/vendor/onboarding).

### 📝 Secciones y estados del formulario

El formulario tiene las secciones **Información personal** (el nombre y el correo electrónico se toman de la cuenta; se piden el teléfono y la ciudad), **Información financiera** (**Nombre del titular de la cuenta**, **IBAN** y, de forma opcional, **Oficina de Hacienda** y **Número de identificación fiscal**), **Acerca de ti** (**Biografía breve**), **Documentos obligatorios** y, cuando el acuerdo está activado, **Acuerdo de vendedor**. El IBAN se comprueba al enviar el formulario. El mismo formulario se abre en la pestaña **Hazte vendedor** de Mi cuenta.

Lo que ve un visitante en lugar del formulario: una invitación a iniciar sesión (si no ha iniciado sesión); *Tu solicitud está en revisión.* tras enviarla; *Ya eres vendedor en este sitio.* con **Ir al panel de vendedor**; *Tu cuenta de vendedor está suspendida.*; un aviso de que las nuevas solicitudes están cerradas; y, para una cuenta que hayas cancelado y bloqueado, *Esta cuenta no puede solicitar ser vendedor.* con **Explorar vehículos** y **Escribir a la administración**. Consulta [Alta de vendedores](/docs/vendor/onboarding).

## Notas para desarrolladores

- **Estructura HTML:** todos los contenedores empiezan con la clase `.mhm-rentiva-vendor-apply-wrapper`.
- **Personalización:** las variables CSS (`--mhm-color-primary`, etc.) se heredan del archivo global `css-variables.css`.

## Resumen de la sección
- La página Formulario de solicitud de vendedor se ha adaptado a la estructura estándar de la documentación, con encabezados de referencia coherentes.

## Registro de cambios
| Fecha | Versión | Nota |
|---|---|---|
| 01.12.2026 | Pro 6.7.0 | Se documentan las secciones del formulario y los estados que ve un visitante. |
| 18.11.2026 | Pro 6.5.0 | Se documenta el acuerdo de vendedor mostrado en el formulario, con la plantilla integrada para un texto vacío. |
| 23.04.2026 | 4.27.2 | Se añade la traducción al inglés. |
| 19.03.2026 | 4.21.0-docs | Página ordenada alfabéticamente y marcador de imagen añadido. |
