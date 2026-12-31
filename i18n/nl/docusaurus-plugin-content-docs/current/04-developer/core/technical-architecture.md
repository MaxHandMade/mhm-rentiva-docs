---
id: technical-architecture
title: "Modulearchitectuur van MHM Rentiva"
sidebar_label: "Modulearchitectuur"
sidebar_position: 4
---

![Versie](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Bijgewerkt](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Doel
Dit document brengt de verantwoordelijkheidsgrenzen, de gegevensstroom en de afhankelijkheidshiërarchie tussen de services van de modules van MHM Rentiva samen als technische referentie.
:::

# 🧱 Modulearchitectuur van MHM Rentiva

MHM Rentiva is gebouwd volgens een **"Modular Monolith"**-aanpak. Elke module is ontworpen als een zelfstandige "Dienst" of "Manager", maar het hele systeem wordt gecoördineerd via de rootklasse `MHMRentiva\Plugin` (Service Graph).

## 🚀 Service Graph en bootstrap

Voor prestaties en voorspelbaarheid volgt de plugin een strikte initialisatievolgorde voor services. De methode `Plugin::initialize_services()` beheert deze hiërarchie.

### 📊 Hiërarchie tussen modules

```mermaid
graph TD
    A[Plugin::bootstrap] --> B[Core Services]
    B --> C[Post Types & Taxonomy]
    C --> D[Admin Services]
    C --> E[Frontend Services]
    D --> F[Financial Services]
    E --> G[Booking & Layout]
    F --> H[Vendor & Payout]
```

---

## 📂 Modulecategorieën en verantwoordelijkheden

| Categorie | Namespace | Verantwoordelijkheid |
| :--- | :--- | :--- |
| **Core** | `MHMRentiva\Core` | Database (migraties), beveiliging (governance), licentiecontroles (licensing). |
| **Admin** | `MHMRentiva\Admin` | Beheerinterfaces, lijsttabellen (ListTables), instellingenpagina's. |
| **Financial** | `MHMRentiva\Core\Financial` | Grootboekboekingen, commissiebeleid, beheer van uitbetalingen. |
| **Lay-out** | `MHMRentiva\Layout` | Manifestvalidatie, atomaire import, beheer van design tokens. |
| **API** | `MHMRentiva\Api` | REST API-endpoints, webhookhandlers en JSON-uitvoer. |

---

## 🛠️ Architecturale kernprincipes

### 1. Singleton en statische toegang
Kernklassen (bijv. `Plugin.php`) gebruiken het Singleton-patroon. Dit voorkomt dat services meer dan één keer per request worden geïnitialiseerd, wat het geheugengebruik optimaliseert.

### 2. Dependency injection (losse koppeling)
Modules zijn niet strak aan elkaar gekoppeld. Of een module wel of niet draait, wordt dynamisch bepaald via `is_class_available()`-controles en de licentiepoort.

### 3. Event-driven architectuur (hooks)
Het systeem is uitbreidbaar via het `add_action`- en `add_filter`-ecosysteem van WordPress. Wanneer bijvoorbeeld een boeking is voltooid (`mhmrentiva_booking_completed`), worden de financiële records (Ledger) automatisch getriggerd.

---

## 🛡️ Beveiliging en compliance

Elke module moet deze beveiligingsprotocollen volgen:
- **Sanitization:** Alle invoer wordt opgeschoond via hulpklassen zoals `Sanitizer::text_field_safe()`.
- **Nonce & capability:** `current_user_can()`- en `check_admin_referer()`-controles zijn standaard voor elk request aan de beheerkant.
- **Auditlogs:** Elke kritieke financiële of architecturale bewerking wordt vastgelegd via `AdvancedLogger`.

## Samenvatting van de sectie
- Het systeem is gebouwd op een servicegebaseerde graaf (Service Graph).
- De **Core**-module is het fundament onderaan dat het hele systeem ondersteunt.
- Communicatie tussen modules verloopt via hooks (event-driven) of centrale service-aanroepen.

## Wijzigingslog
| Datum | Versie | Opmerking |
|---|---|---|
| 23.04.2026 | 4.27.2 | Documentatie vertaald naar het Engels. |
| 19.03.2026 | 4.21.2 | Pagina bijgewerkt met details over Service Graph en Modular Monolith. |
