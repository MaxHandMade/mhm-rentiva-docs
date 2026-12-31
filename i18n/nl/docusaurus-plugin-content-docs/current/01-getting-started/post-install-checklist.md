---
id: post-install-checklist
title: "Checklist na installatie"
sidebar_label: "Checklist"
sidebar_position: 4
---

![Versie](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Documentatie](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Bijgewerkt](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

Nadat je de installatiestappen en de installatiewizard hebt doorlopen, volg je de onderstaande checklist om te controleren of je site volledig werkt. Deze checklist is de laatste controle voordat je echte boekingen gaat accepteren.

---

### 🛠️ Configuratiecontrole
- [ ] **Instellingen opgeslagen:** Alle tabbladen op de pagina `MHM Rentiva > Settings` zijn gecontroleerd en opgeslagen.
- [ ] **Valuta:** De valuta en het valutasymbool worden correct weergegeven op het tabblad `General Settings`.
- [ ] **Datum en tijd:** De tijdzone van je site (`Settings > General`) komt overeen met de locatie van je bedrijf.
- [ ] **Licentie:** Je hebt gecontroleerd dat je sleutel "Actief" toont op de pagina `License`.

### 📄 Pagina's en shortcodes
- [ ] **Paginatoewijzingen:** Elke functie (zoeken, overzicht, detail, afrekenen, Mijn account) is onder `Settings > Shortcode Pages` aan de juiste pagina toegewezen.
- [ ] **Weergavetest:** Deze gegenereerde pagina's openen netjes en zonder fouten aan de voorkant.
- [ ] **Menu-integratie:** Het klantendashboard (Mijn account) en de zoekpagina zijn aan het hoofdmenu toegevoegd.

### 💰 Betaling en financiën
- [ ] **Betaalgateways:** WooCommerce-betaalmethoden (Stripe, PayPal, bankoverschrijving, enz.) zijn geactiveerd.
- [ ] **Testbetaling:** Er is minstens één geslaagde boekingsbetaling uitgevoerd in de sandbox-/testmodus.
- [ ] **Prijsberekening:** Dagprijzen van voertuigen en extra diensten worden correct weergegeven in de winkelwagen.

### 📧 Meldingssysteem
- [ ] **Test-e-mail:** Er is een test-e-mail verzonden via `Settings > Email Templates`.
- [ ] **SMTP-verificatie:** E-mails komen bij de ontvangers aan zonder in de spammap te belanden (SMTP wordt aanbevolen).
- [ ] **Beheerdersmeldingen:** Er wordt een e-mailmelding naar de beheerder verstuurd wanneer er een nieuwe boeking binnenkomt.

### 🚗 Voertuig- en voorraadbeheer
- [ ] **Voorbeeldvoertuig:** Er is minstens één voertuig met echte kenmerken aan het systeem toegevoegd.
- [ ] **Categorieën:** Voertuigen zijn per klasse gegroepeerd (Economy, SUV, VIP, enz.).
- [ ] **Kalendercontrole:** De beschikbaarheidskalender van het voertuig wordt na een boeking correct bijgewerkt.

---

## Technische verificatie (voor ontwikkelaars)

Als je een technisch probleem tegenkomt, controleer dan het volgende:

1. **Permalinks:** Ga naar `Settings > Permalinks` en klik op "Wijzigingen opslaan" om de rewrite rules te vernieuwen (`flush_rewrite_rules`).
2. **WooCommerce-synchronisatie:** Gebruik de logs van `WooCommerceBridge` om te controleren of MHM Rentiva gegevens naar de WooCommerce-winkelwagen stuurt.
3. **Databasecontrole:** Je kunt actieve sessiegegevens via phpMyAdmin controleren in de tabel `wp_mhmrentiva_sessions`.

---

### Samenvatting van deze sectie
- De checklist bestaat uit **5 hoofdcategorieën**.
- Het is cruciaal om een testbetaling uit te voeren **voordat je live gaat**.
- **Het vernieuwen van de permalinks** lost veel paginagerelateerde fouten op.

### Wijzigingslogboek
| Datum | Versie | Opmerking |
| :--- | :--- | :--- |
| 23.04.2026 | 4.27.2 | Engelse vertaling toegevoegd. |
| 18.03.2026 | 4.21.2 | Structuur van de checklist vernieuwd met moderne pictogrammen en categorieën. |
| 26.02.2026 | 4.21.0 | Eerste versie aangemaakt. |
