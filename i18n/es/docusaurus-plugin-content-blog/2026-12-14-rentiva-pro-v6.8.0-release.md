---
slug: rentiva-pro-v6.8.0-release
title: "MHM Rentiva Pro 6.8.0 — Vehículos de vendedores en los documentos de alquiler y registros conservados durante el plazo de conservación"
authors: [maxhandmade]
tags: [release, rentiva, pro, vendor, documents, privacy]
date: 2026-12-14T12:30
---

La 6.8.0 funciona con los documentos de alquiler y el plazo de conservación de MHM Rentiva 6.6.0. Los documentos de un vehículo de un vendedor nombran a tu sitio como plataforma intermediaria y llevan al vendedor como propietario del vehículo, y el borrado de datos personales, el vaciado de la papelera y la limpieza automática de cuentas conservan lo que pertenece a una reserva durante el plazo de conservación que has fijado. **Actualiza primero MHM Rentiva (Lite) a la 6.6.0 y después Pro:** junto a una Lite anterior, Pro 6.8.0 se desactiva con un aviso. Pro no ejecuta ningún paso de base de datos en esta actualización. Los sitios con licencia ven una línea «6.8.0 está disponible» bajo MHM Rentiva Pro en la pantalla de Plugins; descarga el ZIP desde tu cuenta de wpalemi.com y súbelo.

<!--truncate-->

## Vehículos de vendedores en los documentos de alquiler

Cuando un vehículo reservado pertenece a un vendedor, sus documentos (el contrato de alquiler y las actas de entrega y devolución) siguen llevando los datos de empresa de tu sitio, ahora bajo el encabezado **Plataforma intermediaria**, y añaden una línea **Propietario del vehículo** con los datos del vendedor: el nombre del titular de la cuenta (o el nombre visible), la ciudad, y la oficina tributaria con un número fiscal de 10 dígitos. Un número de 11 dígitos es un número de identidad personal y nunca entra en el documento del arrendatario. Cada elemento es una línea de texto sencilla de como máximo 120 caracteres, fijada cuando se sella el documento. Los datos son una declaración del propio vendedor y no se verifican.

El personal ve un aviso en la caja **Documentos** de la reserva: «Este vehículo pertenece a un proveedor. Los datos de empresa de sus documentos son los del propio sitio.» Los sitios sin vendedores no ven ningún cambio, y sigue funcionando cuando termina una licencia. Consulta [Gestión de vendedores](/docs/vendor/vendor-management) y [Documentos de alquiler](/docs/features-usage/rental-documents).

## Conservado durante el plazo de conservación que has fijado

- **El borrado de datos personales** conserva las conversaciones de una reserva que está dentro del plazo de conservación y las indica como conservadas: «N conversaciones se conservan hasta que termine el plazo de conservación de su reserva.» Una solicitud nueva después del plazo las borra. Una conversación cuya reserva no se puede comprobar tampoco se borra, y se indica como tal.
- **El vaciado automático de la papelera de WordPress** conserva una conversación en la papelera cuya reserva está dentro del plazo de conservación; se elimina cuando el plazo termina. Borrarla permanentemente a mano sigue funcionando.
- **La limpieza automática de cuentas** no elimina ni anonimiza una cuenta cuya reserva está dentro del plazo de conservación o cuyas reservas no se pueden leer.

Consulta [Mensajes](/docs/features-usage/messages) y [Privacidad y datos personales](/docs/features-usage/privacy-personal-data).

## Nombre

Los textos visibles para el usuario nombran el producto completo, MHM Rentiva: avisos de licencia, pantallas de vendedores y el rol de vendedor. Un rol de vendedor creado como «Rentiva Vendor» se renombra una vez.

---

**Dónde conseguirlo.** MHM Rentiva Pro está disponible en tu cuenta de [wpalemi.com](https://wpalemi.com). La actualización anterior está en las [notas de la versión Pro 6.7.2](/blog/rentiva-pro-v6.7.2-release).
