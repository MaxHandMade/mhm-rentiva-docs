---
id: addon-settings
title: "Architettura della classe AddonSettings (UI)"
sidebar_label: "Impostazioni servizi aggiuntivi (tecnico)"
sidebar_position: 1
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Scopo
Questa pagina spiega come si configurano nel pannello di amministrazione le impostazioni dei "Servizi aggiuntivi" (Add-on) di MHM Rentiva e descrive l'architettura tecnica della classe `AddonSettings`.
:::

# 🛠️ Classe AddonSettings

`AddonSettings` è un gruppo di impostazioni basato sulla WP Settings API che gestisce il comportamento globale dei servizi aggiuntivi.

---

## 🏗️ Architettura

La classe si integra con `SettingsCore` e `SettingsHelper` tramite una struttura modulare:
- **Namespace:** `MHMRentiva\Admin\Settings\Groups`
- **Metodi:** registrazione (`register`), definizione dei valori predefiniti (`get_default_settings`) e accesso (`show_prices_in_calendar`, `get_display_order`) sono tutti gestiti tramite metodi statici.

---

## 📝 Registrazione e definizione dei campi

Il metodo `register()` aggiunge a WordPress una nuova sezione e i relativi campi di impostazione:

```php
public static function register(): void {
    $page_slug = SettingsCore::PAGE;

    add_settings_section(
        self::SECTION_ID,
        __( 'Additional Services Settings', 'mhm-rentiva' ),
        array( self::class, 'render_section_description' ),
        $page_slug
    );

    // Field registration via SettingsHelper
    SettingsHelper::checkbox_field($page_slug, 'mhmrentiva_addon_show_prices_in_calendar', ...);
    SettingsHelper::select_field($page_slug, 'mhmrentiva_addon_display_order', ...);
}
```

---

## 📋 Campi di impostazione disponibili

| Chiave opzione | Tipo UI | Predefinito | Descrizione |
| :--- | :--- | :--- | :--- |
| `show_prices_in_calendar` | **Checkbox** | `1` (True) | Indica se i prezzi dei servizi aggiuntivi vengono mostrati nel calendario. |
| `display_order` | **Seleziona** | `menu_order` | Criterio di ordinamento dei servizi aggiuntivi (Titolo, Prezzo, Data). |

---

## 🛡️ Accesso ai dati (accessor statici)

Gli sviluppatori dovrebbero usare i metodi accessor type-safe invece di `get_option` diretto:

```php
// Show add-on prices in the calendar?
if ( AddonSettings::show_prices_in_calendar() ) {
    // Logic
}
```

## Riepilogo della sezione
- `AddonSettings` è un livello di modernizzazione basato sulla WP Settings API.
- Tutte le impostazioni vengono recuperate in modo atomico tramite `SettingsCore::get()`.
- Per i riferimenti di design visivo, consulta le risorse in `/website/static/img/docs/ui-components/`.

## Registro delle modifiche
| Data | Versione | Nota |
|---|---|---|
| 23.04.2026 | 4.27.2 | Aggiunta la traduzione inglese. |
| 19.03.2026 | 4.21.2 | Pagina aggiornata per riflettere il moderno SettingsHelper e la struttura modulare. |
