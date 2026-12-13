---
title: "Mensajes de la cuenta"
description: "Guía de uso y referencia técnica del módulo Mensajes de la cuenta."
sidebar_position: 4
---
![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Función Pro
Esta página documenta una funcionalidad del complemento **MHM Rentiva Pro**. No forma parte de la edición gratuita
Lite de WordPress.org y requiere tener Pro instalado junto a Lite, además de una licencia válida.
Consulta [Ediciones — Lite frente a Pro](/docs/) para ver la división completa, o consigue Pro en [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Propósito
Esta página describe el módulo Mensajes de la cuenta: la pantalla en la que un cliente que ha iniciado sesión lee y escribe conversaciones. Es la pestaña **Mensajes** de Mi cuenta y también puede colocarse en cualquier página.
:::

# 🚗 Mensajes de la cuenta

## Contenido
- Uso
- Lo que ve el cliente
- Características
- Notas para desarrolladores

El módulo Mensajes de la cuenta muestra a un cliente sus conversaciones con los vendedores a los que ha preguntado y con la administración del sitio. Los administradores leen las mismas conversaciones en **MHM Rentiva > Mensajes**; consulta [Sistema de mensajería](../messages.md).

## Uso

:::tip IMAGEN PRÓXIMAMENTE
Aquí se añadirá una captura de pantalla que muestre el aspecto en la parte pública (la que ve el cliente) de este módulo.
:::

Para añadir este módulo a cualquier página o entrada, usa el siguiente shortcode:

```shortcode
[rentiva_messages]
```

También puedes insertarlo visualmente desde el editor de bloques de Gutenberg seleccionando **"MHM Rentiva → Account Messages"**, o con el widget de Elementor **Mis mensajes**. A un visitante que no ha iniciado sesión se le pide que inicie sesión primero.

### Parámetros

Los siguientes parámetros están disponibles dentro del shortcode:

| Parámetro | Valor predeterminado | Descripción |
| :--- | :--- | :--- |
| `hide_nav` | `0` | `1` oculta la navegación de Mi cuenta encima de los mensajes. |
| `show_thread_preview` | `0` | `1` muestra las primeras palabras del último mensaje debajo de cada asunto. |
| `class` | `(empty)` | Añade tu propia clase CSS al módulo. |

La opción **Ocultar navegación** ya no se ofrece en los editores. Con WooCommerce activo (MHM Rentiva lo requiere) nunca tuvo efecto, así que las páginas que aún la conservan se muestran igual.

## Lo que ve el cliente

- **La lista y la conversación** se muestran una junto a otra; en un móvil el cliente ve una cada vez. Cada fila muestra con quién es la conversación, el asunto, cuánto tiempo hace que tuvo actividad y una etiqueta (por ejemplo **Respuesta nueva**, **Esperando respuesta**, **Respondido** o **Cerrado**). Los filtros **Todos**, **Vendedores** y **Administración del sitio** acotan la lista.
- **Mensaje nuevo:** el cliente elige **Para** entre sus reservas (una reserva de un vehículo de un vendedor va al vendedor; una de los vehículos propios del sitio, a la administración del sitio) o un tema general. Solo se pide una **Categoría** para un tema general. Una pregunta desde el perfil de un vendedor o desde la página de un vehículo abre un formulario más corto, **Pregunta para** el vendedor o la administración del sitio, con una lista opcional **¿Qué vehículo?**.
- **Dentro de una conversación** el cliente puede responder, **Denunciar a la administración** (una nota breve que solo lee la administración del sitio) y cerrar la conversación. En una conversación cerrada ya no se puede escribir.
- **Los números de teléfono, direcciones de correo electrónico y enlaces** que escribe la otra parte permanecen ocultos hasta que el cliente tiene una reserva confirmada con ese vendedor; una pequeña etiqueta como "teléfono oculto" indica dónde se ha eliminado algo.
- **Límites:** un mensaje tiene como máximo 2.000 caracteres, y un cliente puede abrir 5 conversaciones nuevas y enviar 30 mensajes por hora. Una segunda pregunta sobre el mismo vehículo o la misma reserva se añade a la conversación abierta. Cada cuadro de texto muestra su límite ("Hasta 2.000 caracteres.").

## Características

### 📱 Diseño adaptable
- **Móvil:** Diseño de una sola columna.
- **Tableta (menos de 782px):** Vista optimizada.
- **Escritorio:** Lista y conversación una junto a otra.

### 🚀 Orientado al rendimiento
- **Sin caché:** la pantalla muestra las conversaciones de una persona, por lo que se genera en el servidor en cada visita y nunca se guarda como HTML en caché.
- **Carga condicional:** Los recursos estáticos solo se ponen en cola en las páginas donde se usa el módulo.

## Notas para desarrolladores

- **Estructura HTML:** El elemento raíz del módulo tiene la clase `.rvs-msgs`.
- **Personalización:** Las variables CSS (`--mhm-color-primary`, etc.) se heredan del archivo global `css-variables.css`.
- **REST:** la pantalla del cliente ya no usa rutas REST; se eliminaron las antiguas rutas `/customer/messages*`. Consulta [REST de mensajería](../../08-api/v1/messages-rest-endpoints.md).
- **Hook:** `mhmrentiva_message_reported` se dispara cuando un cliente o un vendedor denuncia una conversación. Sus argumentos son el ID de la conversación y la parte que la denunció.

## Resumen de la sección
- Mensajes de la cuenta es la pantalla de mensajes propia del cliente: lista, conversación, mensaje nuevo y denuncia.
- Los datos de contacto permanecen ocultos hasta que se confirma una reserva, y los límites protegen a los vendedores de avalanchas de mensajes.

## Registro de cambios
| Fecha | Versión | Nota |
|---|---|---|
| 02.12.2026 | Pro 6.7.1 | Ocultar navegación se quita de los editores (no tenía efecto). |
| 01.12.2026 | Pro 6.7.0 | Pantalla reconstruida: lista y conversación una junto a otra, formularios de mensaje nuevo y de pregunta al vendedor, denuncia, límites. Documentados los parámetros `hide_nav` y `show_thread_preview`. |
| 23.04.2026 | 4.27.2 | Añadida la traducción al inglés. |
| 19.03.2026 | 4.21.0-docs | Página ordenada alfabéticamente y marcador de posición de imagen añadido. |
