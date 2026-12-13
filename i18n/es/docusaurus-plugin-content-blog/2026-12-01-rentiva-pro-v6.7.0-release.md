---
slug: rentiva-pro-v6.7.0-release
title: "MHM Rentiva Pro 6.7.0 — Un panel de vendedor reconstruido con mensajería, nuevas pantallas de Informes, Exportación y Ubicaciones, y archivos de hoja de cálculo que no pueden ejecutar fórmulas"
authors: [maxhandmade]
tags: [release, rentiva, pro, vendor, messages, reports, export, transfer, security]
date: 2026-12-01T12:30
---

La versión 6.7.0 reconstruye las herramientas con las que trabajan vendedores y administradores. El panel de vendedor tiene una nueva estructura con resumen, anuncios, reservas, ganancias, puntuación de confianza, perfil y mensajes; clientes y vendedores se escriben entre sí desde Mi cuenta y el panel de vendedor, y los administradores pueden advertir, suspender o vetar a un vendedor. Informes, Exportación, Ubicaciones y Solicitudes de pago al proveedor son nuevas pantallas de administración, y la pantalla de licencia se ha rediseñado. Todos los archivos CSV y XLS que genera Pro escapan ahora las fórmulas de hoja de cálculo, y la pantalla de Exportación requiere el permiso de gestionar opciones. En un vehículo de un vendedor, el importe restante se paga en línea antes de que termine la cancelación gratuita, y la comisión del vendedor se registra para cada pedido pagado. **Actualiza primero MHM Rentiva (Lite) a la 6.5.0 y después Pro:** junto a una versión Lite anterior, Pro 6.7.0 se desactiva a sí mismo y muestra un aviso. Pro no ejecuta ningún paso en la base de datos en esta actualización. Los sitios con licencia ven una línea «6.7.0 está disponible» bajo MHM Rentiva Pro en la pantalla Plugins; descarga el ZIP desde tu cuenta de wpalemi.com y súbelo.

<!--truncate-->

:::caution Las preguntas de los clientes sobre el vehículo de un vendedor ahora llegan a ese vendedor
Tras actualizar, la pregunta de un cliente sobre el vehículo de un vendedor llega al vendedor. Para seguir recibiéndolas tú, establece Ajustes > Mensajes > Preguntas de clientes en el sitio. Sin el marketplace de vendedores, todo sigue llegando al sitio.
:::

:::caution Las cifras de los informes para el mismo periodo pueden diferir de la 6.6.0
Varios cálculos de los informes eran incorrectos y se han corregido (consulta Informes más abajo), por lo que el mismo periodo puede mostrar cifras distintas a las de antes.
:::

:::caution La pantalla de Exportación requiere el permiso «gestionar opciones»
Un rol que solo tiene el permiso «exportar» ahora recibe un rechazo (403) en la pantalla de Exportación, en sus descargas y en sus rutas REST.
:::

## Seguridad

- **Todos los archivos CSV y XLS que genera Pro** (exportaciones, archivos de informes, el CSV de pagos al proveedor) escapan las fórmulas de hoja de cálculo, también tras un separador o un salto de línea en configuraciones regionales que usan ; como separador, como el turco y el alemán.
- **La pantalla de Exportación, sus descargas y sus rutas REST requieren el permiso «gestionar opciones»** (consulta el recuadro anterior).
- **El tipo de la foto de perfil de un vendedor se lee del propio archivo,** no de lo que informa el navegador, y la ciudad, la ubicación y la ruta de un anuncio también se limitan en el servidor a la ciudad del vendedor.

## Mensajes entre clientes y vendedores

- **Los clientes (Mi cuenta) y los vendedores (panel de vendedor) tienen mensajes:** la lista y la conversación una al lado de la otra, un mensaje nuevo, una pregunta a un vendedor, denunciar al sitio y un correo electrónico al recibir un mensaje nuevo. Bajo el cuadro de reserva de la página de un vehículo, una línea indica quién responde, y «Preguntar por este vehículo» abre el formulario de pregunta.
- **Límites:** un cliente puede abrir 5 conversaciones nuevas y enviar 30 mensajes por hora, cada uno de hasta 2000 caracteres. Una segunda pregunta sobre el mismo vehículo o la misma reserva se une a la conversación abierta. Antes de una reserva, los números de teléfono, las direcciones de correo electrónico y los enlaces de los mensajes se ocultan.
- **La pantalla de administración Mensajes tiene seis bandejas:** Todos, Vehículos propios, Preguntas generales, Conversaciones con vendedores, Denunciados y 24 horas sin respuesta. Se envía un correo electrónico de recordatorio para las conversaciones que llevan 24 horas sin respuesta.
- **Las conversaciones ya no se incluyen en el archivo de exportación de WordPress** (Herramientas > Exportar). Las conversaciones de un cliente eliminado se pueden encontrar desde una solicitud de privacidad mediante su última dirección de correo electrónico.

## Un panel de vendedor reconstruido

- **Una nueva estructura:** el título de la página es el nombre de la sección, el nombre y la valoración del vendedor aparecen encima, el menú es una fila de pestañas sobre el contenido (como en Mi cuenta), «+ Nuevo anuncio» abre el formulario dentro del panel y «Salir» aparece a su lado.
- **El resumen, los anuncios y las reservas se han rediseñado:** tarjetas de saldo, una lista de tareas pendientes, horas de recogida y devolución, una página de detalles de la reserva y «notificar un problema». Nuevas pantallas muestran la puntuación de confianza, Mi perfil (foto, dirección pública, teléfono, ciudad, información) y un archivo de reservas (Todas, Próximas, Pasadas, Canceladas).
- **Un nuevo IBAN para pagos al proveedor, de forma segura:** un vendedor solicita otro IBAN desde Mi perfil; se envía por correo electrónico un código de 6 dígitos, el propietario del sitio lo aprueba y, hasta entonces, los pagos al proveedor siguen yendo al IBAN registrado.
- **Las páginas del directorio de vendedores, del perfil y de solicitud se han rediseñado** y se sitúan entre la cabecera y el pie del tema en los temas de bloques. El perfil de un vendedor muestra todos los vehículos activos (antes se omitían los vehículos que nadie había valorado), y la pestaña Hazte vendedor de Mi cuenta es tan ancha como las demás pestañas.
- **Corregido en el panel:** la ventana de denuncia y apelación nunca se abría; tras una retirada rechazada, una apelación podía quedar abierta y seguir registrando una penalización; la misma penalización podía reembolsarse dos veces; una denuncia aceptada dejaba el anuncio excusado de forma permanente; un vendedor podía denunciar el anuncio, la reserva o la penalización de otro vendedor, o quedarse con la antigua dirección de perfil de otro vendedor. La tabla de reservas ya no corta sus botones, la página de detalles de la reserva tiene sus estilos y el formato de importes de la tienda, los movimientos del libro de cuentas muestran nombres legibles, no se dibuja ningún formulario de pago al proveedor para una solicitud que sería rechazada, los mensajes del formulario de nuevo anuncio se pueden traducir, una segunda foto ya no elimina la primera y una cilindrada vacía ya no se muestra como «0».

## Pagos al proveedor y cuentas de vendedor

- **La pantalla Solicitudes de pago al proveedor.** Las solicitudes se aprueban una a una con el número de transferencia del banco, que se imprime en el justificante, o se rechazan indicando un motivo; la gestión de vendedores incluye «Restablecer el IBAN». El vendedor ve el enlace al justificante y el motivo del rechazo, y un vendedor solo puede tener una solicitud de pago al proveedor abierta a la vez.
- **Advierte a un vendedor** desde una conversación o desde la página del vendedor: el vendedor recibe un correo electrónico y ve la advertencia en el panel, y las advertencias cuentan durante doce meses para sugerir una suspensión. Suspender solo funciona con un vendedor activo y levantar la suspensión solo con uno suspendido; en caso contrario, la solicitud se rechaza (409).
- **Cancela y veta una cuenta de vendedor:** los anuncios se retiran, las conversaciones abiertas se cierran, el saldo restante pasa a una única solicitud de pago al proveedor y el vendedor recibe un correo electrónico. Una pestaña Vetados muestra estas cuentas, un vendedor vetado no puede volver a solicitar el alta y Herramientas > Exportar datos personales incluye las advertencias y el registro del veto.
- **Corregido:** el ajuste «congelar todos los pagos a vendedores» ahora detiene los pagos al proveedor, una solicitud de pago al proveedor se puede rechazar, una solicitud pendiente muestra la fecha correcta y se envía una plantilla de correo electrónico que nunca se enviaba.

## Dinero en las reservas de vendedores

- **En un vehículo de un vendedor, el importe restante siempre se paga en línea antes de que termine la cancelación gratuita;** el ajuste Pago restante de Lite se aplica a los vehículos propios del sitio. Una transferencia de un vendedor reservada demasiado tarde para un anticipo se paga en su totalidad. La página de reserva del panel de vendedor muestra en qué situación está el importe restante (vence en una fecha, transferencia bancaria pendiente, en espera, sin pagar, pagado) en lugar de «A pagar en la recogida».
- **La comisión del vendedor se registra para cada pedido pagado** de una reserva (anticipo, importe restante, cambio de precio) cuando el pedido está en Procesando, en lugar de solo cuando está Completado; el pago contra reembolso se sigue registrando en Completado.
- **Un pedido pagado que sale de su estado de pagado sin un reembolso completo** tiene su comisión retenida fuera del saldo del vendedor, de las cifras pendientes y de los pagos al proveedor, y un aviso de administración ofrece liberarla o reembolsar el pedido en WooCommerce.
- **Una reserva con un pago realizado o en curso no se puede intercambiar** entre los vehículos del sitio y los vehículos de vendedores; dentro del mismo lado mantiene sus condiciones.
- **Los vendedores reciben un correo electrónico** cuando se hace una reserva de su vehículo o cambia su estado, también cuando el cambio se ejecuta durante la propia visita del vendedor a la página en sitios con `ALTERNATE_WP_CRON`. El correo electrónico solo incluye el nombre del cliente, el número de reserva visible y la moneda de la tienda, ya no indica «Estado del pago: Desconocido», y un cuerpo guardado en el editor de plantillas ya no fija como texto estático el importe, el estado del pago ni «Alquiler de coches».

## Informes

- **La pantalla de Informes se ha reconstruido:** un único control de periodo para todas las pestañas, una comparación con el periodo anterior y gráficos con un resumen para lectores de pantalla y una versión en tabla.
- **Cálculos corregidos:** los ingresos medios diarios se dividían solo entre los días con ingresos; la ocupación media ignoraba los vehículos nunca alquilados; el último día del periodo no se contaba como alquilado; el total de ingresos por vehículo se detenía en 20 vehículos; «cliente nuevo» contaba clientes recurrentes; un método de pago no registrado mostraba «Unknown» sin traducir.

## Exportación

- **La pantalla de Exportación se ha reconstruido** con las pestañas Reservas, Vehículos y Registros de la aplicación, filtros, una vista previa, un cuadro de archivo y un historial. Las fechas del CSV están en la hora del sitio en lugar de GMT; los archivos de reservas añaden el vehículo, las horas de recogida y devolución y los lugares de la transferencia; las cabeceras del CSV siguen el idioma del sitio. El historial conserva las últimas 50 exportaciones en lugar de una semana. Un administrador con licencia tiene un acceso directo a Exportación en la lista de reservas.
- **Corregido:** los archivos JSON de vehículos ya no incluyen campos de los registros de la aplicación, las exportaciones JSON ya no se cortan en 50 filas, el recuento de la vista previa coincide con el archivo y una exportación sin registros no descarga nada y lo indica.
- **Obsoleto:** en las exportaciones JSON, las antiguas claves de fecha y de contacto se mantienen junto a las nuevas claves `created` y `customer_*`, y se eliminarán en la 7.0. La cifra vacía del informe «distribución regional» también se eliminará en la 7.0.

## Ubicaciones, rutas y transferencias VIP

- **Ubicaciones y Rutas de transferencia son una sola pantalla con dos pestañas;** la antigua entrada de menú Rutas de transferencia ha desaparecido y su dirección abre la pestaña Rutas. Una ruta puede añadir su trayecto de vuelta, muestra una vista previa del precio por km y lista sus vehículos.
- **Corregido:** se podía eliminar una ubicación o ruta que todavía usaban anuncios, vehículos, vendedores o reservas pasadas, y estos perdían el nombre del lugar; ahora Eliminar está desactivado y el servidor lo rechaza. Se rechazan una segunda ruta entre los mismos dos lugares y una ruta que empieza donde termina. Una ruta guardada con el precio vacío ya no se muestra como gratuita.
- **La barra de búsqueda de transferencias VIP, los resultados, el cuadro de diálogo de servicios adicionales y las rutas populares se han rediseñado,** con un ajuste de silla infantil y una línea del vendedor. Un servicio adicional de transferencia se puede contratar más de una vez, hasta su propio máximo.
- **Las transferencias al aeropuerto incluyen un número de vuelo y un margen de espera gratuito.** Un retraso de vuelo notificado desplaza la recogida dentro de la reserva, avisa al administrador y al vendedor, advierte de solapamientos y se muestra en un cuadro del escritorio. Cuando un retraso se solapa con la siguiente reserva del mismo vehículo, un administrador o el vendedor puede asignar a esa reserva otro vehículo de la misma categoría o superior, y el cliente lo aprueba o rechaza desde un enlace enviado por correo electrónico.

## Pantalla de licencia, traducciones y aspecto de la administración

- **La pantalla de licencia se ha rediseñado,** con la clave mostrada enmascarada, diez estados claros (ninguna, activa, a punto de caducar, periodo de gracia, caducada y más) y un diseño que se adapta a un móvil. Ya no muestra una clave caducada como «Edición Lite activa» y, tras el periodo de gracia, indica que el sitio ha estado sin conexión demasiado tiempo en lugar de «0 días más».
- **Las traducciones al alemán, español, francés, italiano y portugués de Brasil se incluyen con Pro,** junto al turco.
- **Las pantallas de administración de Pro comparten el aspecto de administración de MHM Rentiva:** tarjetas de 4 px, insignias de estado redondeadas, un espaciado uniforme entre bloques y avisos bajo el título de la página. En un móvil, las tablas anchas se desplazan dentro de su cuadro y los importes de Informes ya no se desbordan. En temas con una columna de contenido estrecha, la pantalla Mensajes del panel de vendedor muestra la lista o la conversación en lugar de comprimir la conversación a una palabra por línea.
- **Además:** el consejo de asignar a los IBAN y a los documentos de identidad una clave de cifrado propia se puede ocultar («Entendido, no volver a mostrar esto») y permanece en Herramientas > Salud del sitio. El texto que escribe una persona (marca del anuncio, notas, mensajes, denuncias, motivos de rechazo, justificantes, el texto de Información) conserva «%10» y las barras invertidas; el texto guardado anteriormente no se restaura. Tras una importación de WordPress, la administración ya no muestra un aviso que remite a una página «Transfer Import» que nunca existió, y la pantalla de Licencia en alemán ya no dice «noch» dos veces.

## Para desarrolladores y propietarios de sitios

- **Eliminado:** las rutas REST `/customer/messages*` y `/customer/bookings`. Las ubicaciones y rutas de la administración usan nuevas rutas REST `admin/places`; los antiguos gestores de formularios se mantienen en esta versión.
- **Nuevo filtro** `mhmrentiva_pro_unpaid_processing_methods` que lista los métodos de pago cuya comisión espera al estado Completado (pago contra reembolso, por defecto). Las filas del libro de cuentas pueden tener el nuevo estado `held`, que no cuenta en ningún saldo ni pago al proveedor.
- **Al actualizar:** el historial de exportaciones pasa de su caché de una semana a una opción almacenada en la primera lectura, las cachés de los informes se regeneran en la primera visualización y en la siguiente carga de página se programa una tarea horaria de recordatorio para las conversaciones sin respuesta.
