---
id: testing-checklists
title: "Testchecklists"
sidebar_label: "Testchecklists"
sidebar_position: 3
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Doel
Deze pagina bevat de cruciale checklists die moeten worden doorlopen wanneer een nieuwe functie is ontwikkeld of voordat een release wordt gepubliceerd.
:::

# ✅ Testchecklists

Naast de geautomatiseerde tests moeten de volgende checklists handmatig of semi-automatisch worden doorlopen om de integriteit van het systeem te waarborgen.

---

## 🛠️ Ontwikkelproces (lokale controles)

Dit is de laatste laag voordat de code naar de stagingomgeving wordt gestuurd:
- [ ] **Strikte typering:** Bevatten alle nieuwe PHP-bestanden `declare(strict_types=1);`?
- [ ] **Sanitization:** Zijn alle `$_POST`- en `$_GET`-waarden gesanitized?
- [ ] **Escaping:** Is alle HTML-uitvoer gefilterd met `esc_html` of `wp_kses`?
- [ ] **i18n:** Zijn alle strings die gebruikers te zien krijgen gemarkeerd met het tekstdomein `mhm-rentiva`?

---

## 💰 Financiële tests en scenariotests

Bij wijzigingen die de financiële laag raken, moeten de volgende scenario's worden gecontroleerd:
- [ ] **Integriteit van het grootboek:** Wordt het saldo na de transactie correct weergegeven in `Ledger`?
- [ ] **Dubbele goedkeuring:** Werkt het Maker-Checker-principe? (Blokkering bij goedkeuring van eigen transacties.)
- [ ] **CSV-export:** Kan de betalingslijst worden geëxporteerd in een Excel-compatibel formaat (UTF-8 BOM)?
- [ ] **Negatieve flow:** Worden fouten zoals onvoldoende saldo of een ongeldige datum afgevangen?

---

## 🚀 Checklist vóór de release

Stappen die moeten worden afgerond vóór minor/major releases:
- [ ] **Migratiecontrole:** Zijn de SQL-migraties (up/down) klaar voor nieuwe tabellen of kolommen?
- [ ] **Cache legen:** Zijn oude transients gewist via `CacheManager`?
- [ ] **Shortcode-audit:** Worden alle frontend-shortcodes (`[rentiva_...]`) correct weergegeven?
- [ ] **Rate limit:** Is rate limiting actief op de API-endpoints?

---

## 📱 Kwaliteitscontrole UI/UX

- [ ] **Responsive design:** Worden Elementor-widgets correct weergegeven op mobiel en tablet?
- [ ] **Datumkiezer:** Werkt de kalenderkiezer in alle browsers (Chrome, Safari, Firefox)?
- [ ] **Fout-UI:** Helpen de foutmeldingen in formulieren de gebruiker op de juiste manier verder?

## Samenvatting van deze sectie
- Checklists waarborgen de operationele kwaliteit van het systeem.
- Het afronden van de financiële punten is **niet optioneel**.
- Elke afgeronde checklist wordt gedocumenteerd in de `Sprint Report`.

## Wijzigingslog
| Datum | Versie | Opmerking |
|---|---|---|
| 23.04.2026 | 4.27.2 | Engelse vertaling toegevoegd. |
| 19.03.2026 | 4.21.2 | Pagina bijgewerkt met punten voor technische schuld en financiële stresstests. |
