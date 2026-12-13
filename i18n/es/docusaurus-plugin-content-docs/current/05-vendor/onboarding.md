---
id: onboarding
title: "Incorporación de vendedores"
sidebar_label: "Incorporación"
sidebar_position: 2
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Función Pro
Esta página documenta una funcionalidad del complemento **MHM Rentiva Pro**. No forma parte de la edición gratuita
Lite de WordPress.org y requiere tener Pro instalado junto a Lite, además de una licencia válida.
Consulta [Ediciones — Lite frente a Pro](/docs/) para ver la división completa, o consigue Pro en [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Propósito
Esta página ofrece una explicación técnica del proceso de incorporación de vendedores: desde el formulario de solicitud hasta la aprobación del administrador, la asignación de roles y la sincronización de datos.
:::

# 🚀 Proceso de incorporación de vendedores

El módulo de incorporación de MHM Rentiva utiliza un **mecanismo de aprobación en dos fases** para garantizar una estructura de Marketplace controlada.

---

## 📝 1. Formulario de solicitud y shortcode

Las solicitudes de vendedor se envían a través de un formulario generado por el shortcode `[rentiva_vendor_apply]`.

### Implementación técnica
- **Clase:** `MHMRentiva\Admin\Frontend\Shortcodes\Vendor\VendorApply`
- **Gestor AJAX:** Se ejecuta mediante el método `handle_ajax()` en la acción `mhmrentiva_vendor_apply`.
- **Seguridad:** La protección CSRF se proporciona mediante `wp_create_nonce('mhmrentiva_vendor_apply_nonce')` en cada solicitud.

### Campos obligatorios
| Campo | Clave meta | Tipo | Cifrado |
|---|---|---|---|
| Nombre completo | `_vendor_full_name` | Texto | No |
| Teléfono | `_vendor_phone` | Texto | No |
| Ciudad / Región | `_vendor_city` | SelectWoo | No |
| **IBAN** | `_vendor_iban` | Texto | **Sí (cifrado)** |
| **Titular de la cuenta** | `_vendor_account_holder` | Texto | No |
| Documento de identidad | `_vendor_doc_id` | Archivo | No |
| Permiso de conducir | `_vendor_doc_license` | Archivo | No |
| Justificante de domicilio | `_vendor_doc_address` | Archivo | No |

### Campos opcionales
| Campo | Clave meta | Tipo | Nota |
|---|---|---|---|
| Oficina de Hacienda | `_vendor_tax_office` | Texto | Añadido en v4.23.1 |

:::info Cambios del formulario en v4.23.1
- **Zonas de servicio:** Se eliminó la sección de casillas de verificación y se sustituyó por una nota informativa.
- **Seguro del vehículo:** Se eliminó del formulario de solicitud y se trasladó al formulario de envío de vehículos (`[rentiva_vehicle_submit]`).
- **Selección de ciudad:** Se convirtió de un campo de texto (`<datalist>`) a un componente `<select>` + SelectWoo de WooCommerce (`CityHelper::render_select()`).
- **Titular de la cuenta:** Nuevo campo obligatorio: información del titular de la cuenta bancaria.
- **Oficina de Hacienda:** Nuevo campo opcional.
:::

### Acuerdo de vendedor (v4.61.0)

Puedes exigir que los solicitantes lean y acepten un **acuerdo de vendedor** antes de poder enviar la solicitud.

- Activa **Exigir acuerdo de vendedor** en **Ajustes → Mercado de vendedores → Acuerdo de vendedor**. El campo **Texto del acuerdo** que aparece debajo contiene el texto que se muestra a los solicitantes.
- Cuando está activado, el formulario de solicitud muestra el acuerdo y una **casilla de consentimiento obligatoria**: el formulario no puede enviarse hasta que se marque. El mismo requisito se aplica **en el servidor**, por lo que no es posible saltarse este control manipulando el formulario.
- La aceptación se guarda como prueba (con una **marca de tiempo**) en la solicitud y se muestra en el detalle de la solicitud, de modo que tienes un registro de quién la aceptó y cuándo.
- **Texto vacío:** si activas el acuerdo y dejas el texto vacío, los solicitantes ven una plantilla integrada con ocho secciones: tus vehículos y anuncios, reservas, comisión y liquidaciones, cancelaciones, daños, seguro y responsabilidad, datos personales, suspensión y finalización del acuerdo, y cambios. La plantilla es un punto de partida, no asesoramiento jurídico: revísala y adáptala a tu negocio y a la legislación local.
- **Formato:** el texto admite un formato ligero: `# Heading`, `**bold**`, `- list item` y `---` para una línea. No se muestra ningún otro HTML.

---

## 🛡️ 2. Comprobaciones de elegibilidad (`Eligibility`)

Antes de que un usuario pueda presentar una solicitud, se comprueban las siguientes reglas mediante `VendorApplicationManager::can_apply()`:
1. El usuario no debe tener ya el rol `rentiva_vendor`.
2. No debe existir ninguna solicitud pendiente.
3. La comprobación `Mode::canUseVendorMarketplace()` debe confirmar que la licencia admite esta función.

---

## 🔒 3. Almacenamiento de datos y seguridad

Las solicitudes se almacenan como entradas del CPT `mhmrentiva_vendor_app`.

### Cifrado del IBAN y de los documentos
Los IBAN y los documentos de identidad nunca se escriben en la base de datos como texto plano; se cifran y se vinculan a su registro, y los documentos se guardan en un almacenamiento privado. Puedes protegerlos con una clave propia. Consulta [Seguridad y privacidad](/docs/vendor/security-privacy).

---

## ⚙️ 4. Aprobación del administrador y asignación de roles

### Flujo de aprobación (`Approve`)
Cuando se hace clic en "Aprobar" en el panel de administración, `VendorOnboardingController::approve()` realiza lo siguiente en orden:
1. **Cambio de rol:** Se asigna al usuario el rol `rentiva_vendor`.
2. **Sincronización de metadatos:** Los datos de la entrada de la solicitud (`_vendor_*`) se copian a las tablas de metadatos del usuario (`_mhmrentiva_vendor_*`). Desde la v4.23.1, también se sincronizan los campos `_vendor_account_holder` y `_vendor_tax_office`.
3. **Registro:** Se registran la fecha de aprobación y el ID del administrador que la aprobó.
4. **Notificación:** Se activa el hook `mhmrentiva_vendor_approved`.

### Flujo de rechazo (`Reject`)
Cuando el administrador rechaza una solicitud:
1. El estado de la solicitud pasa a `trash`.
2. El motivo del rechazo se escribe en `_vendor_rejection_note`.
3. Se activa el hook `mhmrentiva_vendor_rejected`.

---

## 📧 5. Notificaciones por correo electrónico

Todos los cambios de estado del ciclo de vida del vendedor los gestiona la clase `VendorNotifications`:
- **Solicitud recibida:** Se notifica al solicitante que su solicitud está en revisión.
- **Aprobada:** Se envía un mensaje de bienvenida y los datos de acceso al panel.
- **Rechazada:** Se envía un correo informativo con el motivo del rechazo.

---

## 🚗 6. Proceso de envío de vehículos (v4.23.0)

Una vez aprobado, el vendedor puede añadir vehículos mediante el formulario `[rentiva_vehicle_submit]`. Funciones añadidas en la v4.23.0:

### Selección de ubicación/ruta filtrada por ciudad
Las ubicaciones y rutas de transferencia se filtran según el valor meta `_vendor_city` del vendedor. Se utiliza `LocationProvider::get_by_city()` para consultar por ciudad.

### Precio por ruta
Los vendedores pueden fijar su propio precio para cada ruta. Se aplica el rango `min_price` / `max_price` definido por el administrador. Clave meta: `_mhmrentiva_transfer_route_prices` (JSON).

### Campos de capacidad
- **Capacidad de pasajeros:** Número máximo de pasajeros.
- **Límites de equipaje:** Capacidad de equipaje grande y pequeño.

### Subida del permiso de circulación
Los vendedores pueden subir el permiso de circulación del vehículo a través del formulario. El administrador revisa este documento para verificarlo.

### Subida del documento del seguro del vehículo (v4.23.1)
Además del permiso de circulación, se puede subir un documento del seguro. Clave meta: `_mhmrentiva_vehicle_insurance_doc`. Este campo se trasladó del formulario de solicitud al formulario de envío de vehículos, lo que permite un documento de seguro distinto para cada vehículo.

### Control de anuncios de pago (v4.24.1)

Si el administrador ha activado el sistema de anuncios de pago, el vehículo se guarda como **borrador** cuando el vendedor envía el formulario, y se redirige al vendedor a la página de pago de WooCommerce. Una vez completado el pago, el vehículo pasa automáticamente al estado "Pendiente de revisión". Consulta [Sistema de anuncios de pago](/docs/vendor/vendor-management#-paid-listing-system-v4241) para más detalles.

### Edición y nueva revisión
Cuando un vendedor modifica un campo crítico (marca, modelo, matrícula, etc.), el vehículo vuelve a ponerse automáticamente en cola de revisión (`VendorVehicleReviewManager`). Los cambios menores (precio, descripción) se publican de inmediato.

### Insignia de vendedor
Los vehículos de vendedores se marcan con una insignia de vendedor en las tarjetas de vehículos.

---

### Lo que ve el solicitante (6.7.0)
El formulario (**Información personal**, **Información financiera**, **Acerca de ti**, **Documentos obligatorios** y, cuando está activado, **Acuerdo de vendedor**) también está en la pestaña **Hazte vendedor** de Mi cuenta. **Número de identificación fiscal** (10 u 11 dígitos) y **Oficina de Hacienda** son opcionales; **Biografía breve** se muestra en el perfil público. El IBAN se comprueba al enviar el formulario. Tras el envío, el solicitante ve *Tu solicitud está en revisión.* y recibe el resultado por correo electrónico. Un vendedor suspendido ve *Tu cuenta de vendedor está suspendida.* Un vendedor aprobado ve *Ya eres vendedor en este sitio.* con un botón **Ir al panel de vendedor**. Una cuenta cuyo estado de vendedor hayas cancelado y bloqueado ve *Esta cuenta no puede solicitar hacerse vendedor.* con **Explorar vehículos** y **Escribir a la administración**.

### El formulario de anuncios en el panel de vendedor (6.7.0)
**+ Nuevo anuncio** en el panel de vendedor abre el formulario del vehículo dentro del propio panel. La ciudad es la indicada en **Mi perfil** y es de solo lectura; no se pide el lugar de recogida para vehículos solo de transferencia; el color y el kilometraje son opcionales; no se pide la cilindrada para un vehículo eléctrico. Las fotos se van acumulando a medida que el vendedor las añade (la primera es la foto principal, cada una puede eliminarse y un contador muestra cuántas se han usado respecto al mínimo y al máximo). Los documentos del permiso de circulación y del seguro solo los ves tú. Con una tarifa de anuncio, el vendedor pasa a la página de pago tras el envío; de lo contrario, el anuncio pasa a revisión y, una vez aprobado, permanece publicado durante el periodo del anuncio.

## Resumen de la sección
- El proceso de incorporación está totalmente basado en AJAX y no requiere recargar la página.
- Los datos financieros sensibles (IBAN) y los documentos de identidad se almacenan cifrados.
- La sincronización de roles y metadatos se ejecuta como una operación atómica.
- El formulario de solicitud admite la subida de 3 documentos (identidad, permiso de conducir, justificante de domicilio). El documento del seguro se trasladó al formulario de envío de vehículos en la v4.23.1.
- El formulario de envío de vehículos incluye selección de ubicación/ruta filtrada por ciudad, precio por ruta y subida del documento del seguro.
- La selección de ciudad utiliza el componente SelectWoo en todos los formularios (v4.23.1).
- Si la función de anuncios de pago está activada, el envío del formulario del vehículo redirige a la página de pago de WC (v4.24.1).

## Registro de cambios
| Fecha | Versión | Nota |
|---|---|---|
| 01.12.2026 | Pro 6.7.0 | Actualizados los estados de la solicitud, el formulario de anuncios dentro del panel de vendedor y el cifrado de los IBAN y documentos. |
| 18.11.2026 | Pro 6.5.0 | Documentadas la plantilla de acuerdo integrada para un texto vacío y el formato ligero. |
| 29.06.2026 | 4.61.0 | Documentado el control del acuerdo de vendedor: casilla de consentimiento obligatoria en el formulario de solicitud, aplicación en el servidor y prueba de aceptación con marca de tiempo en la solicitud. |
| 23.04.2026 | 4.27.2 | Añadida la traducción al inglés. |
| 01.04.2026 | 4.24.1 | Control de anuncios de pago: añadido el flujo envío del vehículo → borrador → pago en WC → pendiente de revisión. |
| 28.03.2026 | 4.23.1 | Formulario de solicitud: eliminados Zonas de servicio y Seguro del vehículo. Añadidos Titular de la cuenta (obligatorio) y Oficina de Hacienda (opcional). Selección de ciudad convertida a SelectWoo. Documento del seguro del vehículo trasladado al formulario de envío de vehículos. Sincronización de metadatos actualizada. |
| 27.03.2026 | 4.23.0 | Añadidos la subida de documentos (4 tipos), el proceso de envío de vehículos, la selección de rutas filtrada por ciudad, el precio por ruta, los campos de capacidad y el mecanismo de nueva revisión. |
| 19.03.2026 | 4.21.2 | Página actualizada con detalles sobre el cifrado HMAC y la sincronización de metadatos. |
