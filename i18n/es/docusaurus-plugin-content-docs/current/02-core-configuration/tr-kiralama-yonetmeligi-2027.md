---
id: tr-rental-regulation-2027
title: Reglamento turco de alquiler de vehículos (2027) y MHM Rentiva
sidebar_label: Reglamento turco 2027
sidebar_position: 17
slug: /core-configuration/tr-rental-regulation-2027
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::caution Aviso
MHM Rentiva es un software. Estas herramientas ofrecen campos, ajustes y documentos para sus obligaciones bajo el "Motorlu Kara Taşıtlarının Kiralanması Hakkında Yönetmelik" turco (Reglamento sobre el alquiler de vehículos terrestres a motor, Boletín Oficial 33341, en vigor el 1/1/2027). Las obligaciones siguen siendo suyas. MHM Rentiva no garantiza la conformidad legal y no ofrece asesoramiento jurídico. Las plantillas y los textos de ejemplo son un punto de partida; hágalos revisar por su abogado.
:::

Qué registra MHM Rentiva 6.6.0 para empresas de alquiler en Turquía. Todo está desactivado o vacío por defecto; actualizar no cambia nada hasta que usted lo active.

- **Datos de la empresa** (Ajustes > Gestión de reservas): razón social, dirección, números fiscal y de registro mercantil, contactos; los documentos de la reserva nombran la empresa con ellos.
- **Aviso de pago anticipado (kapora):** texto o casilla opcional antes de confirmar el pedido; cada visualización se guarda en la reserva.
- **Sello del contrato:** el texto aceptado por el cliente se sella con una huella; la copia se envía por correo o se entrega impresa; los cambios posteriores se añaden como anexo.
- **Actas de entrega y devolución:** se emiten desde la reserva, por correo o impresas; las correcciones abren una nueva versión.
- **Bloqueo de conservación:** con un periodo superior a 0 años, las reservas con documentos o pagadas se conservan íntegras hasta que termine el periodo que usted fijó. Un administrador puede levantar el bloqueo indicando un motivo, que queda registrado.
- **Vehículos de proveedores (Pro):** los documentos nombran el sitio como "Aracı platform" y al proveedor como "Araç sahibi" (declaración del propio proveedor, no verificada).
- **Perfil de país Türkiye (complemento gratuito aparte, MHM Türkiye Rental Pack):** añade una pestaña Türkiye con los datos del certificado y del registro para los documentos, compara seis ajustes con los valores sugeridos y aplica solo los que usted marque, y enumera los datos que faltan en las actas de entrega y devolución sin bloquearlas. Requiere MHM Rentiva 6.6.0 o posterior. Descárguelo en su [página de versiones de GitHub](https://github.com/MaxHandMade/mhm-turkiye-rental-pack/releases/latest).
- No incluido: la opción de firma manuscrita y los números de permiso de conducir.

La guía completa está disponible en turco: [guía en turco](https://maxhandmade.github.io/mhm-rentiva-docs/tr/docs/core-configuration/tr-rental-regulation-2027).
