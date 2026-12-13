---
id: transfer-settings
title: "Ajustes de transferencia (configuración global)"
sidebar_label: "Ajustes de transferencia"
sidebar_position: 8
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Función Pro
Esta página documenta una funcionalidad del complemento **MHM Rentiva Pro**. No forma parte de la edición gratuita
Lite de WordPress.org y requiere tener Pro instalado junto a Lite, además de una licencia válida.
Consulta [Ediciones — Lite frente a Pro](/docs/) para ver la división completa, o consigue Pro en [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Propósito
Esta página describe la clase `TransferSettings`, que define el comportamiento global del módulo de transferencias (reglas de pago, porcentajes de anticipo, tipos de ubicación personalizados y reglas de recogida en el aeropuerto).
:::

# ⚙️ Ajustes de transferencia

`TransferSettings` es la clase central que define las reglas financieras y estructurales de las operaciones de transferencia. Está totalmente integrada con la arquitectura moderna `SettingsHelper` y `SettingsCore` de MHM Rentiva.

---

## 🏗️ Grupos de ajustes y campos

La clase gestiona los siguientes ajustes en el panel de administración bajo el ID `mhmrentiva_transfer_section`:

### 1. Comportamiento del pago (tipo de pago)
Determina el modelo de pago que usa el cliente al hacer una reserva de transferencia:
- **Pago completo obligatorio:** el importe completo se cobra en el momento de la reserva.
- **Anticipo (porcentaje):** solo se cobra un porcentaje especificado (anticipo). Un vehículo con su propio porcentaje de anticipo usa ese porcentaje en su lugar.

### 2. Porcentaje de anticipo
El porcentaje que se aplica cuando el modelo de pago está configurado como "Porcentaje".
- **Predeterminado:** 20 %
- **Rango:** 1 % – 100 % (validación `number_field` con seguridad de tipos).

### 3. Tipos de ubicación personalizados
Tipos introducidos manualmente para cubrir necesidades operativas, además de los tipos de ubicación predeterminados (Aeropuerto, Hotel, etc.).
- **Formato:** se introducen mediante un `textarea_field`, una categoría por línea.
- **Ejemplo:** `Stadium`, `Exhibition Center`, `Yacht Marina`.

### 4. Recogida en el aeropuerto
Una segunda sección, `mhmrentiva_transfer_airport_section`, contiene las reglas para las transferencias que empiezan en una ubicación del tipo `airport`. Un tipo personalizado llamado "Aeropuerto" no cuenta; solo cuenta la clave integrada.
- `mhmrentiva_transfer_free_wait_min`: minutos de espera gratuitos después de la hora de aterrizaje. Valor predeterminado 60, limitado a 0–240 (`WaitPolicy::MAX_FREE_MIN`).
- `mhmrentiva_transfer_wait_fee`: un importe por cada 15 minutos en la moneda del sitio, que se muestra a título informativo y se paga al conductor. Vacío por defecto. Se lee con `CurrencyHelper::to_amount()` (así, "12,5" equivale a 12.5), y un valor que no sea mayor que 0 o que sea mayor que 100000 se guarda vacío.
- `mhmrentiva_transfer_ask_flight`: si se muestra el campo opcional del número de vuelo. Activado por defecto.

`WaitPolicy::current()` lee estos valores en tiempo real. `WaitPolicy::for_booking( $id )` devuelve los valores con los que se creó una reserva (`_mhmrentiva_free_wait_min`, `_mhmrentiva_wait_fee`, `_mhmrentiva_wait_fee_currency`), de modo que un cambio posterior en los ajustes no reescribe lo que se le mostró a un cliente existente.

---

## 🛠️ Integración técnica

### Registro
Los campos de ajustes se registran con seguridad de tipos mediante `SettingsHelper`:

```php
SettingsHelper::select_field(
    $page_slug,
    'mhmrentiva_transfer_deposit_type',
    __( 'Payment Type', 'mhm-rentiva' ),
    $options,
    $description,
    self::SECTION_TRANSFER
);
```

### Métodos de acceso
Hay métodos estáticos disponibles para acceder de forma segura a estos ajustes desde otras partes del código:
- `TransferSettings::get_deposit_type()`
- `TransferSettings::get_deposit_rate()`
- `WaitPolicy::current()`, `WaitPolicy::for_booking( $booking_id )` y `WaitPolicy::ask_flight()` para los valores del aeropuerto

---

## 🛡️ Reglas de validación

- **Saneamiento:** los valores de cadena se filtran mediante `sanitize_text_field`; los valores de área de texto, mediante `sanitize_textarea_field`.
- **Validación:** los campos numéricos se convierten a enteros mediante `absint` y no pueden superar los valores mínimo/máximo especificados.

## Resumen de la sección
- Todas las reglas globales del módulo de transferencias se gestionan mediante esta clase.
- Los ajustes se presentan como una sección integrada en la página de ajustes generales de MHM Rentiva.
- `TransferBookingHandler` hace referencia directa a las reglas de pago.

## Registro de cambios
| Fecha | Versión | Nota |
|---|---|---|
| 01.12.2026 | Pro 6.7.0 | Se añaden los ajustes de recogida en el aeropuerto; se corrige el rango del porcentaje de anticipo a 1–100. |
| 23.04.2026 | 4.27.2 | Se añade la traducción al inglés. |
| 19.03.2026 | 4.21.2 | Se actualiza la clase TransferSettings para reflejar los modelos de pago y los tipos de ubicación. |
