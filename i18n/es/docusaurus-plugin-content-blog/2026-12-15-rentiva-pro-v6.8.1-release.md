---
slug: rentiva-pro-v6.8.1-release
title: "MHM Rentiva Pro 6.8.1 — Una anonimización de cuentas completa, nombres de estado en el libro del vendedor, la nota de la silla infantil y recuentos en singular y plural en los informes"
authors: [maxhandmade]
tags: [release, rentiva, pro, vendor, privacy, reports]
date: 2026-12-15T12:30
---

La 6.8.1 hace que la anonimización de cuentas de la limpieza automática sea completa y veraz, deja fuera de esa limpieza a los vendedores suspendidos o bloqueados, nombra cada estado del libro del vendedor, conserva las barras invertidas en la nota de la silla infantil y usa singular y plural en los recuentos de los informes. **Pro no ejecuta ningún paso de base de datos en esta actualización.** **Actualiza también MHM Rentiva (Lite) a la 6.6.1:** Pro 6.8.1 necesita MHM Rentiva 6.6.0 o posterior. Los sitios con licencia ven una línea «6.8.1 está disponible» bajo MHM Rentiva Pro en la pantalla de Plugins; descarga el ZIP desde tu cuenta de wpalemi.com y súbelo.

<!--truncate-->

## Anonimización de cuentas

- **Resultado veraz.** La limpieza ya no marca una cuenta como anonimizada cuando WordPress rechazó la actualización. Anota «User anonymization failed» y lo intenta de nuevo en la siguiente limpieza.
- **Completa.** Anonimizar una cuenta sustituye el nombre de usuario (`anonymous_<id>`), el correo (`anonymous_<id>@anonymized.invalid`) y el nombre visible («Anonymous User»). Borra el perfil (nombre, apellidos, apodo, descripción, sitio web), el teléfono y la dirección de MHM Rentiva, los campos de facturación y envío de WooCommerce y las tarjetas de pago guardadas, las contraseñas de aplicación, las sesiones y el carrito persistente, y cambia la contraseña. No se envía ningún mensaje de «tu correo ha cambiado» a la dirección anterior, y se conserva la opción «no me envíes correos».
- **Multisitio.** Solo se anonimiza una cuenta que pertenece únicamente a este sitio y no es superadministrador.
- **Las cuentas conservadas se anotan.** Una cuenta conservada por obligación legal se anota en el nivel de registro predeterminado («User retained…», una vez al día por usuario).
- **Los vendedores se quedan.** Una cuenta de vendedor suspendida o bloqueada, aunque su rol haya vuelto a cliente, no se elimina ni se anonimiza en la limpieza; el registro del vendedor está bajo conservación legal.

Consulta [Privacidad y datos personales](/docs/features-usage/privacy-personal-data).

## Vendedores, servicios adicionales e informes

- **Libro del vendedor.** Cada estado se muestra con su nombre traducido y su tono; una entrada retenida aparece como **En espera**.
- **Nota de la silla infantil.** La nota de un servicio adicional conserva las barras invertidas al guardarse.
- **Recuentos de los informes.** Los recuentos antes de un sustantivo (días, reservas, vehículos) y el mensaje de longitud mínima del informe del vendedor usan singular y plural en todos los idiomas incluidos.
- **Español.** «Transfer» (el servicio de transferencia de vehículo) ahora se lee «Traslado»; la redacción de la transferencia bancaria no cambia.

---

**Dónde conseguirlo.** MHM Rentiva Pro está disponible en tu cuenta de [wpalemi.com](https://wpalemi.com). La actualización anterior está en las [notas de la versión Pro 6.8.0](/blog/rentiva-pro-v6.8.0-release).
