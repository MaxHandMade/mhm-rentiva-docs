---
id: list-table-overview
title: "Standaarden voor lijsttabellen (AbstractListTable)"
sidebar_label: "Notities lijsttabellen"
sidebar_position: 4
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Doel
Deze pagina beschrijft de klasse `AbstractListTable` — de basis van alle tabellen in het beheerpaneel van MHM Rentiva — en de standaarden voor het weergeven van gegevens die deze klasse afdwingt.
:::

# 📋 Standaarden voor lijsttabellen

MHM Rentiva gebruikt een **abstracte** laag die de ingebouwde klasse `WP_List_Table` van WordPress moderniseert en dubbele code voorkomt.

---

## 🏗️ Architectuur van AbstractListTable

`AbstractListTable` beheert centraal de gemeenschappelijke behoeften van alle subtabellen (Betalingen, Klanten, Berichten, enz.):
- **Automatische paginering:** beheer van limit en offset via `set_pagination_args`.
- **Sorteren:** automatische toepassing van ASC/DESC-logica per kolom.
- **Zoeken:** globale zoekintegratie via de parameter `s`.
- **Beveiliging (nonce):** automatische nonce-verificatie voor bulkacties.

---

## 🛠️ Een lijsttabel maken

Om een nieuwe tabel aan het systeem toe te voegen, breid je de klasse `AbstractListTable` uit en implementeer je de volgende methoden:

| Methode | Verantwoordelijkheid |
| :--- | :--- |
| `get_singular_name()` | Enkelvoudige naam (bijv. `payout`). |
| `get_plural_name()` | Meervoudige naam (bijv. `payouts`). |
| `get_data_query_args()` | Argumenten voor het ophalen van gegevens (compatibel met `WP_Query`). |
| `get_total_count()` | Totaal aantal records (voor paginering). |
| `process_bulk_action()` | Logica voor bulkacties (Goedkeuren, Verwijderen, enz.). |

---

## 🔄 Verloop van de gegevensvoorbereiding

```mermaid
graph TD
    A[prepare_items] --> B[handle_bulk_actions]
    B --> C[get_pagenum & per_page]
    C --> D[get_paginated_data]
    D --> E[apply_sorting & apply_custom_filters]
    E --> F[WP_Query]
    F --> G[populate items array]
```

---

## 🧩 Ingebouwde hulpmethoden

Subklassen kunnen ingebouwde methoden gebruiken in plaats van complexe HTML-structuren:
- **`render_status_badge()`:** zet statuscodes om in gekleurde badges.
- **`format_price()`:** formatteert valuta en scheidingstekens voor duizendtallen.
- **`render_row_actions()`:** genereert snelle actielinks zoals Bewerken/Verwijderen.
- **`create_view_link()`:** biedt een veilige link naar de detailpagina van een item.

## 🛡️ Beveiligingsprotocol

- **Afdwingen van nonces:** alle bulkacties worden geverifieerd via `mhmrentiva_listtable_nonce`.
- **Doorverwijzingen:** na bulkacties wordt `wp_safe_redirect` gebruikt om fouten door het "opnieuw verzenden van formulieren" te voorkomen.
- **Opschonen:** alle filterparameters die de tabel binnenkomen, worden door `sanitize_text_field_safe` gehaald.

## Samenvatting van deze sectie
- Nieuwe tabellen moeten altijd de klasse `AbstractListTable` gebruiken.
- De logica voor het ophalen van gegevens moet worden ingekapseld in `get_data_query_args`.
- `safe_output` of escapingfuncties van WordPress zijn verplicht in alle uitvoerlagen.

## Wijzigingslog
| Datum | Versie | Opmerking |
|---|---|---|
| 23.04.2026 | 4.27.2 | Engelse vertaling toegevoegd. |
| 19.03.2026 | 4.21.2 | Pagina volledig herschreven om de centrale architectuur van AbstractListTable weer te geven. |
