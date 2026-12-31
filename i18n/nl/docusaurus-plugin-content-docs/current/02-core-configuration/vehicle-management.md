---
id: vehicle-management
title: "Voertuigbeheer (instellingen)"
sidebar_label: "Voertuigbeheer"
sidebar_position: 2
slug: /core-configuration/vehicle-management
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

Het tabblad Voertuigbeheer bevat de boekingsregels van je vloot: hoe lang, hoe vroeg en waar een voertuig gehuurd kan worden. Je opent het via **MHM Rentiva > Instellingen > Voertuigbeheer**.

---

## 💰 Prijzen staan in de prijskalender

Sinds 6.7.0 heeft dit tabblad geen prijsvelden meer. De basisprijsvermenigvuldiger, de vermenigvuldigers per weekdag (de vroegere weekendvermenigvuldiger), seizoenen en speciale periodes staan op één pagina: [Prijskalender](../03-features-usage/pricing-calendar.md). Je oude waarden zijn door de update daarheen verplaatst; de prijzen zijn niet veranderd.

Belastingen komen uit WooCommerce (**WooCommerce > Instellingen > Belasting**).

---

## 📅 Instellingen voor voertuigbeschikbaarheid

Hier stel je de regels in die bepalen hoe lang en onder welke voorwaarden klanten voertuigen kunnen huren.

- **Minimale / maximale huurduur:** Het minimale en maximale aantal dagen dat voertuigen gehuurd kunnen worden (standaard: 1 – 30 dagen). De regel wordt gecontroleerd in het boekingsformulier, in de winkelwagen en bij het afrekenen, bij handmatige boekingen en wanneer je een boeking bewerkt. Medewerkers kunnen een uitzondering maken, zie [Boekingen](../03-features-usage/bookings.md).
- **Dagen vooruit boeken:** Hoe ver vanaf vandaag klanten vooruit een boeking kunnen maken (bijv. 365 dagen).
- **Boeken op dezelfde dag toestaan:** Als dit is aangevinkt, kunnen klanten een boekingsaanvraag voor de huidige dag maken (spoedverhuur).
- **Standaard verhuurlocatie (fallback):** Als er geen specifieke locatie is ingesteld voor een voertuig of de eigenaar van het voertuig (aanbieder), gebruikt het systeem deze 'fallback'-locatie.

**Dagen vooruit boeken** en **Boeken op dezelfde dag toestaan** worden sinds 6.8.0 door de server gecontroleerd, niet alleen door de kalender: in het boekingsformulier, de prijs, de beschikbaarheidsantwoorden (inclusief REST), het zoeken, en in de winkelwagen en bij het afrekenen. Een huur die in de winkelwagen heeft gewacht tot de datum niet meer is toegestaan, wordt met een melding verwijderd. Een boeking die al op tijd is gemaakt en haar datums nog vasthoudt, kan nog steeds betaald worden. Transfers worden hierdoor niet beïnvloed.

Een boeking die je medewerkers invoeren op het boekingsscherm is **niet** beperkt. Een sitebeheerder die het openbare boekingsformulier gebruikt, is net zo beperkt als elke bezoeker.

---

### Samenvatting van de sectie
- Stel prijzen in via de [Prijskalender](../03-features-usage/pricing-calendar.md).
- Gebruik **Beschikbaarheidslimieten** om je operationele grenzen (min./max. dagen) te bepalen.

### Wijzigingslog
| Datum | Versie | Opmerking |
| :--- | :--- | :--- |
| 27.12.2026 | 6.8.0 | Regels voor boeken op dezelfde dag en vooruit boeken worden op elk klantpad door de server gecontroleerd. |
| 23.12.2026 | 6.7.0 | Prijsvelden verplaatst naar de prijskalender; de limieten voor huurdagen worden op elk pad gecontroleerd. |
| 23.04.2026 | 4.27.2 | Engelse vertaling toegevoegd. |
| 19.03.2026 | 4.21.2 | Documentatie Voertuigbeheer (instellingen) gemaakt op basis van een schermafbeelding van het paneel en code-analyse. |
