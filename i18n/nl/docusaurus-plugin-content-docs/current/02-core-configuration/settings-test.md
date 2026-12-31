---
id: settings-test
title: "Instellingentest (diagnostische test)"
sidebar_label: "Instellingentest"
sidebar_position: 16
slug: /core-configuration/settings-test
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

Het tabblad Instellingentest is een diagnostisch hulpmiddel dat automatisch controleert of alle onderdelen van de plugin (database, e-mail, bestandssysteem, WooCommerce-integratie enz.) correct zijn geconfigureerd. Je opent het via **MHM Rentiva > Instellingen > Instellingentest**.

Het zorgt ervoor dat je systeem aan alle vereisten voldoet nadat je de plugin hebt geïnstalleerd of wijzigingen aan de server hebt aangebracht.

---

## 🩺 Uitgebreide testcategorieën

Het systeem voert een grondige scan uit onder de volgende hoofdonderdelen:

- **E-mailinfrastructuur:** SMTP-verbinding, naam van de e-mailafzender, beschikbaarheid van sjablonen en de bezorgbaarheid van testberichten.
- **Rechten van het bestandssysteem:** controleert of CSS-, JS- en logbestanden naar de daarvoor bestemde mappen kunnen worden geschreven (bijv. `/uploads/mhm-rentiva/`).
- **Beveiligingsconfiguratie:** geldigheid van de authenticatiesleutels en of mechanismen voor IP-beperking en bescherming tegen brute-force-aanvallen actief zijn.
- **WooCommerce-integratie:** controleert of betaalmethoden, belastingregels en productsynchronisatie volledig compatibel zijn met de plugin.
- **Interne systeemstatus:** geschiktheid van de SQL-modus voor de prestaties, PHP-versie en de juistheid van de basisinstellingen van WordPress (tijdzone enz.).

---

### 🛡️ Resultaten van het diagnoserapport

De betekenis van elke rij in het rapportscherm:

| Pictogram | Status | Beschrijving |
| :---: | :--- | :--- |
| ✅ | **GESLAAGD** | Het betreffende systeemonderdeel voldoet aan alle vereisten en werkt zonder problemen. |
| ❌ | **MISLUKT** | Een kritieke configuratiefout (bijv. ontbrekende schrijfrechten voor bestanden). Moet worden opgelost. |
| ⚠️ | **WAARSCHUWING** | Het systeem werkt, maar een verbetering van de prestaties of configuratie wordt aanbevolen. |

---

### 🖼️ AFBEELDING: RAPPORT INSTELLINGENTEST
*(Instellingen > tabblad Instellingentest — lijst met diagnoseresultaten en overzichtsscherm van het rapport)*

---

### Samenvatting van dit onderdeel
- Voer deze test na elke configuratiewijziging uit voor **snelle probleemoplossing**.
- Deel de resultaten op deze pagina met ons team voordat je een **ondersteuningsverzoek** indient, zodat de diagnose sneller verloopt.
- Zorg voor een **veilige installatie**, zodat je klanten tijdens het boekingsproces geen fouten tegenkomen.

### Wijzigingslogboek
| Datum | Versie | Opmerking |
| :--- | :--- | :--- |
| 23.04.2026 | 4.27.2 | Engelse vertaling toegevoegd. |
| 19.03.2026 | 4.21.2 | Documentatie voor Instellingentest (diagnose) als zelfstandige pagina aangemaakt. |
