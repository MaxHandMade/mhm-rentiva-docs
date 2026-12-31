---
id: controller-audit
title: "Controllerarchitectuur en bedrijfslogica"
sidebar_label: "Controller-audit"
sidebar_position: 20
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Doel
MHM Rentiva streeft ernaar bedrijfslogica over te dragen aan serviceklassen om het antipatroon "Fat Controller" te voorkomen. Deze pagina is een technisch auditrapport van de huidige controllers.
:::

# 🧬 Architectuur van de controller- en servicelaag

De architectuur van de plugin is gebaseerd op het principe dat controllers alleen verzoeken ontvangen, autorisatiecontroles uitvoeren en het werk overdragen aan de relevante serviceklassen.

---

## 🏗️ 1. Ontwerppatronen voor controllers

Alle `*Controller.php`-klassen moeten deze regels volgen:
- **Alleen presentatie:** mogen geen gegevensberekeningen uitvoeren.
- **Validatie:** moeten de invoergegevens van het verzoek valideren.
- **Autorisatie:** moeten capability-controles uitvoeren via `current_user_can` of `SecurityHelper`.

---

## 📊 2. Rapport AJAX-controllers

### A. AnalyticsController (Thin Controller)
- **Bestand:** `src/Core/Dashboard/AnalyticsController.php`
- **Rol:** verwerkt statistiekverzoeken.
- **Bedrijfslogica:** omzet, bezetting en grafiekgegevens bevinden zich volledig in `AnalyticsService`.
- **Resultaat:** ✅ **Voldoet aan de standaarden.**

### B. PayoutAjaxController (Thin Controller)
- **Bestand:** `src/Core/Financial/PayoutAjaxController.php`
- **Rol:** start uitbetalingsaanvragen.
- **Bedrijfslogica:** de klassen `PayoutService` en `AtomicPayoutService` (transactie) voeren de bewerking uit.
- **Resultaat:** ✅ **Voldoet aan de standaarden.**

---

## 🌐 3. Rapport REST-controllers

### A. HealthController (auditstatus)
- **Bestand:** `src/Api/REST/HealthController.php`
- **Observatie:** sommige databasequery's voor de gezondheidscontrole staan direct in de controller.
- **Aanbeveling:** het is gepland om deze logica te verplaatsen naar een `SystemHealthService`-klasse.
- **Resultaat:** ⚠️ **Verbetering in afwachting.**

### B. PayoutCallbackController (transactiecontroller)
- **Bestand:** `src/Api/REST/PayoutCallbackController.php`
- **Rol:** verwerkt betalingscallbacks met het bijbehorende bewijs.
- **Beveiliging:** verificatie van de HMAC-handtekening wordt centraal afgehandeld via `AuthHelper`.
- **Resultaat:** ✅ **Voldoet aan de standaarden.**

---

## 🛠️ 4. Architectuurstandaarden en aanbevelingen

De volgende methoden worden gebruikt om foutafhandeling te standaardiseren:
1. **`ErrorHandler::format_error()`:** alle foutantwoorden worden via deze methode gestandaardiseerd.
2. **DTO-klassen:** bij het retourneren van grote JSON-payloads worden DTO-klassen gebruikt in plaats van arrays om een datacontract te garanderen.
3. **`Sanitizer::*`:** alle binnenkomende variabelen worden via de sanitatielaag verwerkt in plaats van als ruwe gegevens.

## Samenvatting van de sectie
- Controllers worden "Thin" gehouden.
- Bedrijfslogica is gecentraliseerd in "Dienst"-klassen.
- API-beveiliging wordt geleverd door `AuthHelper` en `SecurityHelper`.

## Wijzigingslog
| Datum | Versie | Opmerking |
|---|---|---|
| 23.04.2026 | 4.27.2 | Engelse vertaling toegevoegd. |
| 19.03.2026 | 4.21.2 | Auditrapport van controllers en ontwerppatronen toegevoegd. |
