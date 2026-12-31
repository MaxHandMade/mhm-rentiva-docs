---
id: addon-settings
title: "Arquitetura da classe AddonSettings (UI)"
sidebar_label: "Configurações de serviços adicionais (técnico)"
sidebar_position: 1
---

![Versão](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Atualizado](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Finalidade
Esta página explica como as configurações de "Serviços adicionais" (add-ons) do MHM Rentiva são definidas no painel administrativo e descreve a arquitetura técnica da classe `AddonSettings`.
:::

# 🛠️ Classe AddonSettings

`AddonSettings` é um grupo de configurações construído sobre a WP Settings API que gerencia o comportamento global dos serviços adicionais.

---

## 🏗️ Arquitetura

A classe se integra com `SettingsCore` e `SettingsHelper` usando uma estrutura modular:
- **Namespace:** `MHMRentiva\Admin\Settings\Groups`
- **Métodos:** o registro (`register`), a definição de valores padrão (`get_default_settings`) e o acesso (`show_prices_in_calendar`, `get_display_order`) são todos tratados por métodos estáticos.

---

## 📝 Registro e definições de campos

O método `register()` adiciona uma nova seção e campos de configuração ao WordPress:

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

## 📋 Campos de configuração disponíveis

| Chave da opção | Tipo de UI | Padrão | Descrição |
| :--- | :--- | :--- | :--- |
| `show_prices_in_calendar` | **Caixa de seleção** | `1` (True) | Define se os preços dos serviços adicionais são exibidos no calendário. |
| `display_order` | **Selecionar** | `menu_order` | Critério de ordenação dos serviços adicionais (título, preço, data). |

---

## 🛡️ Acesso aos dados (acessores estáticos)

Os desenvolvedores devem usar os métodos acessores com tipagem segura em vez de `get_option` diretamente:

```php
// Show add-on prices in the calendar?
if ( AddonSettings::show_prices_in_calendar() ) {
    // Logic
}
```

## Resumo da seção
- `AddonSettings` é uma camada de modernização sobre a WP Settings API.
- Todas as configurações são obtidas de forma atômica via `SettingsCore::get()`.
- Para referências de design visual, consulte os recursos em `/website/static/img/docs/ui-components/`.

## Histórico de alterações
| Data | Versão | Observação |
|---|---|---|
| 23.04.2026 | 4.27.2 | Tradução para o inglês adicionada. |
| 19.03.2026 | 4.21.2 | Página atualizada para refletir a estrutura moderna do SettingsHelper e a modularidade. |
