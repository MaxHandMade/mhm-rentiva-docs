---
id: security-privacy
title: "Arquitectura de seguridad y privacidad de vendedores"
sidebar_label: "Seguridad y privacidad"
sidebar_position: 30
---

![Versión](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Actualizado](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Función Pro
Esta página documenta una función del complemento **MHM Rentiva Pro**. No forma parte de la edición gratuita
Lite de WordPress.org y requiere tener Pro instalado junto con Lite, además de una licencia válida.
Consulta [Ediciones — Lite vs Pro](/docs/) para ver la división completa, o consigue Pro en [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Propósito
MHM Rentiva utiliza una arquitectura de seguridad multicapa (defensa en profundidad) para proteger los datos financieros y la información personal de los vendedores. Esta página explica los métodos de cifrado, el aislamiento de datos y los mecanismos de registro de auditoría.
:::

# 🛡️ Capas de seguridad y privacidad

Los datos de los vendedores están protegidos por cuatro capas principales, desde el nivel de la base de datos hasta la interfaz de la aplicación.

---

## 🔒 1. Cifrado de datos financieros (IBAN y documentos)

Los IBAN y los documentos de identidad de los vendedores nunca se almacenan como texto sin cifrar.

- **Cifrado:** cifrado autenticado moderno (XChaCha20-Poly1305). Cada valor está vinculado a su propietario y a su campo, por lo que no puede copiarse a otro registro y seguir abriéndose. Los IBAN almacenados por MHM Rentiva antes de la versión 6.3.0 se convirtieron al actualizar; si alguno no se pudo convertir, aparece en un aviso y el vendedor lo vuelve a introducir en **Mi perfil** (tú lo apruebas).
- **Clave:** por defecto se deriva de las claves de WordPress (salts). Puedes añadir una clave propia: define `MHM_RENTIVA_SENSITIVE_KEY` en `wp-config.php` (un valor de 32 bytes codificado en base64). Mientras no haya ninguna definida, la página Gestión de vendedores muestra un aviso con una línea lista para usar. Añádela una sola vez, encima de «That's all, stop editing!», y no cambies las claves de WordPress en la misma edición. **Entendido, no volver a mostrar esto** oculta el aviso para ti cuando tus salts están en `wp-config.php`; la recomendación sigue disponible en **Herramientas > Salud del sitio**.
- **Conserva la línea.** Los datos guardados con la clave no se pueden leer sin ella. Si la clave falta o es distinta, verás un aviso de error y no se podrán leer los IBAN ni los documentos; volver a poner el valor anterior lo soluciona, mientras que definir una clave nueva no recupera nada. Traslada la línea junto con las claves de WordPress cuando migres el sitio.
- **La visualización queda registrada.** El IBAN aparece enmascarado en todas partes; **Mostrar** en la página del vendedor o en la ventana de aprobación lo revela, y cada revelación, cada apertura de documento, cada decisión sobre un IBAN, cada decisión sobre un pago al proveedor y cada cambio de comisión se anota en un registro de auditoría con el administrador y la hora.
- Los **Documentos** se guardan en un almacenamiento privado, no en la biblioteca de medios pública.

:::warning Claves
Si solo dependes de las claves de WordPress, cambiarlas en `wp-config.php` hace que los IBAN y documentos existentes sean ilegibles. Haz una copia de seguridad de las claves o define `MHM_RENTIVA_SENSITIVE_KEY`.
:::

---

## 🚦 2. Aprobación de cambios en campos de alta criticidad

Un vendedor no puede cambiar el IBAN por su cuenta; se aplica un **proceso de aprobación del administrador**.

### Flujo de cambio de IBAN
1. **Solicitud:** en el panel del vendedor (**Mi perfil > Cuenta de cobro**), el vendedor introduce el nuevo IBAN y solicita un código.
2. **Código:** se envía por correo electrónico un código de 6 dígitos a la dirección de la cuenta (válido durante 15 minutos, de un solo uso). El vendedor lo introduce para enviar la solicitud. Si la dirección de correo electrónico de la cuenta se ha cambiado en las últimas 72 horas, no se acepta ninguna solicitud.
3. **Espera:** el nuevo IBAN se guarda cifrado como solicitud pendiente; los pagos al proveedor siguen yendo al IBAN registrado. Tanto tú como el vendedor recibís un correo electrónico.
4. **Decisión:** en **Gestión de vendedores > Solicitudes de IBAN** la apruebas o la rechazas. El vendedor recibe el resultado por correo electrónico.

**Restablecer el IBAN** en la página del vendedor elimina el IBAN (el vendedor recibe un correo electrónico) y el vendedor introduce uno nuevo de la misma forma. En el caso de una cuenta cancelada, eres tú quien introduce los datos bancarios.

## 📁 3. Aislamiento de datos y medios

Los vendedores no pueden acceder a los datos ni a los archivos multimedia de otros usuarios.

- **Aislamiento de medios:** el filtro `ajax_query_attachments_args` limita a los vendedores a ver solo las imágenes que han subido ellos mismos.
- **Aislamiento del panel:** la clase `VendorOwnershipEnforcer` añade automáticamente un filtro `post_author` a todas las consultas a la base de datos, lo que impide el acceso no autorizado.

---

## 📝 4. Registro de auditoría

Todos los eventos de seguridad críticos se registran mediante `AdvancedLogger`.

| Evento | Contenido | Nivel |
|---|---|---|
| Cambio de IBAN | «El vendedor #X ha solicitado un cambio de IBAN.» | `INFO` |
| Intento de inicio de sesión | Intentos fallidos de inicio de sesión en el panel del vendedor. | `WARNING` |
| Aprobación de pago al proveedor | «El administrador #Y ha aprobado un pago al proveedor para el vendedor #X.» | `CRITICAL` |

Los registros pueden supervisarse desde la sección **Registros del sistema** del panel de administración y se eliminan automáticamente según el ajuste `mhmrentiva_log_retention_days`.

---

## 🧾 5a. Datos del vendedor en los documentos de reserva

Desde MHM Rentiva Pro 6.8.0. Un documento de reserva entregado a un arrendatario (contrato de alquiler, actas de entrega y devolución) para el vehículo de un vendedor imprime una línea **Propietario del vehículo**. Solo estos datos del perfil del vendedor llegan a ella, y solo como texto sin formato, una línea cada uno, de 120 caracteres como máximo:

- el nombre del titular de la cuenta (el nombre visible si no lo hay) y la ciudad;
- la oficina tributaria y un número fiscal de **10 dígitos**. Un número de 11 dígitos es un número de identidad personal y nunca se imprime.

El IBAN, la dirección de correo electrónico, el número de teléfono y los documentos subidos nunca se imprimen. Los datos son una declaración del propio vendedor y no se verifican. Se copian en el documento cuando se sella, de modo que la copia del arrendatario, la impresión y la exportación de datos personales los llevan tal como eran entonces, y el documento se conserva durante el plazo de conservación que has fijado como cualquier otro. La línea se añade incluso cuando la licencia ha caducado. Consulta [Documentos de alquiler](../03-features-usage/rental-documents.md).

---

## ⚙️ 5. Resumen técnico de seguridad

| Mecanismo | Tipo de protección | Detalle |
|---|---|---|
| **Nonce (CSRF)** | Seguridad de formularios | Token único para cada operación AJAX y de formulario. |
| **Capacidad** | Autorización | Se bloquea el acceso fuera del rol `rentiva_vendor`. |
| **Enmascaramiento** | Privacidad | En la interfaz solo se muestran los 4 últimos dígitos de los IBAN. |

## Resumen de la sección
- Los IBAN y los documentos de identidad se almacenan cifrados, opcionalmente con una clave propia en `wp-config.php`.
- Los cambios críticos están sujetos a la aprobación del administrador.
- El aislamiento multicapa mantiene separados los datos de cada vendedor.

## Registro de cambios
| Fecha | Versión | Nota |
|---|---|---|
| 13.12.2026 | Pro 6.8.0 | Se documentan los datos del vendedor impresos en los documentos de reserva del vehículo de un vendedor. |
| 01.12.2026 | Pro 6.7.0 | Documentados el cifrado, la `MHM_RENTIVA_SENSITIVE_KEY` opcional, el cambio de IBAN por parte del vendedor con un código enviado por correo electrónico y el registro de auditoría. |
| 23.04.2026 | 4.27.2 | Añadida la traducción al inglés. |
| 19.03.2026 | 4.21.2 | Añadidos detalles sobre el cifrado de datos, el flujo de aprobación de IBAN y el aislamiento de medios. |
