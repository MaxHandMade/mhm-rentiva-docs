---
id: commission-rates
title: "Commissiepercentages instellen"
sidebar_label: "Commissiepercentages"
sidebar_position: 11
slug: /vendor/commission-rates
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Pro-functie
Deze pagina beschrijft een functie van de add-on **MHM Rentiva Pro**. Deze maakt geen deel uit van de gratis
Lite-editie op WordPress.org en vereist dat Pro naast Lite is geïnstalleerd, plus een geldige licentie.
Zie [Edities — Lite vs Pro](/docs/) voor de volledige verdeling, of haal Pro op [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Doel
Dit document legt uit hoe MHM Rentiva bepaalt **welk commissiepercentage** van toepassing is op een bepaalde boeking, en waar elk van de vier configuratieschermen in wp-admin te vinden is. Voor hoe de resulterende `commission_credit`-grootboekregel wordt aangemaakt, vrijgegeven en uitbetaald, zie [Uitbetalingen & grootboek](/docs/vendor/payouts-ledger).
:::

# 💰 Commissiepercentages instellen

De commissie wordt voor elke betaalde bestelling van een boeking (aanbetaling, restbedrag, prijswijziging) geboekt wanneer de bestelling **In behandeling** is; bij rembours wordt deze geboekt wanneer de bestelling **Afgerond** is. Zie [Aanbiederbeheer](/docs/vendor/vendor-management#commission-and-the-remainder).

Elke betaalde boeking van een voertuig van een aanbieder levert een commissiecreditering op voor de aanbieder die eigenaar is van dat voertuig, ongeacht wie de boeking heeft aangemaakt. Voertuigen die van de site zelf zijn en niet van een aanbieder, leveren niets op. Het **percentage** dat voor die berekening wordt gebruikt, wordt bepaald via een hiërarchie van 4 lagen — de meest specifieke laag met een waarde wint, en elke laag die leeg is gelaten valt gewoon door naar de volgende.

---

## 🏗️ 1. De percentagehiërarchie

| Prioriteit | Laag | Waar ingesteld | Geldt voor |
|---|---|---|---|
| 1 (hoogste) | **Voertuigoverschrijving** | Geen scherm; alleen een eerder op het voertuig opgeslagen percentage | Eén voertuig |
| 2 | **Aanbiederoverschrijving** | Aanbiederbeheer → pagina van de aanbieder → kaart Commissie → veld **Percentage aanbieder** | Alle boekingen van één aanbieder (tenzij een voertuigoverschrijving van toepassing is) |
| 3 | **Volumekortingsniveau** | Aanbiederbeheer → tab Commissie → "Volumekortingsniveaus" | Aanbieders van wie de vrijgegeven omzet over de afgelopen 30 dagen een drempel overschrijdt |
| 4 (laagste) | **Globaal percentage** | Aanbiederbeheer → tab Commissie → huidig percentage | De standaard voor het hele platform; altijd gedefinieerd |

:::tip Hoe "leeg" werkt
Als je het veld Voertuigoverschrijving of Aanbiederoverschrijving leeg laat, betekent dat **niet** "0% commissie" — het betekent "hier geen overschrijving, controleer de volgende laag." Een letterlijke `0` is een echte, bewuste overschrijving (0% commissie voor dat voertuig/die aanbieder).

De waarschuwing "Vendor commissions are not being recorded: no platform commission rate is set." wordt verborgen op een site zonder aanbieders.
:::

---

## 🚗 2. Overschrijving op voertuigniveau

In deze release is er geen scherm waarmee je een percentage per voertuig instelt. Een percentage dat eerder op een voertuig is opgeslagen, wordt nog steeds gerespecteerd en wint van elke andere laag; een voertuig zonder zo'n percentage valt door naar het percentage op aanbiederniveau. Wil je een percentage voor één aanbieder afspreken, gebruik dan de overschrijving op aanbiederniveau hieronder.

---

## 🧑‍💼 3. Overschrijving op aanbiederniveau

**Locatie:** Aanbiederbeheer → **Actieve aanbieders** → **Details** → kaart **Commissie** → veld **Percentage aanbieder**.

Stel een percentage in om een vast commissiepercentage toe te passen op alle boekingen van die aanbieder (elk voertuig zonder eigen overschrijving). Laat het leeg om terug te vallen op het volumekortingsniveau van de aanbieder of op het globale percentage.

Gebruik dit voor individueel onderhandelde contracten met aanbieders, zonder dat je elk voertuig dat ze aanbieden hoeft aan te passen.

---

## 📉 4. Volumekortingsniveaus

**Locatie:** Aanbiederbeheer → tab **Commissie** → sectie **Volumekortingsniveaus**.

Aanbieders zonder handmatige overschrijving krijgen automatisch korting op het globale percentage zodra hun **netto vrijgegeven omzet** over de afgelopen 30 dagen een drempel overschrijdt. Er zijn altijd precies **3 niveaus** — de drempels en kortingsbedragen (in procentpunten) zijn aan te passen, maar niveaus kunnen niet worden toegevoegd of verwijderd.

| Standaardniveau | Omzetdrempel 30 dagen | Korting |
|---|---|---|
| 1 | 30.000 | −6 punten |
| 2 | 15.000 | −4 punten |
| 3 | 5.000 | −2 punten |

Voorbeeld: met de bovenstaande standaardwaarden krijgt een aanbieder met een vrijgegeven omzet van 18.000 over de afgelopen 30 dagen de korting van niveau 2 (−4 punten) op het globale percentage.

---

## 🌐 5. Globaal percentage

**Locatie:** Aanbiederbeheer → tab **Commissie** → bovenste sectie.

Het standaardpercentage voor het hele platform. Dit is de enige laag die altijd een waarde heeft — het is de ondergrens waarop elke boeking terugvalt wanneer er geen voertuigoverschrijving, aanbiederoverschrijving of niveaukorting van toepassing is. Als je het wijzigt, wordt er een nieuwe versie van het percentagebeleid aangemaakt; bestaande, al gecrediteerde boekingen behouden het percentage waarmee ze oorspronkelijk zijn berekend (zie [Uitbetalingen & grootboek](/docs/vendor/payouts-ledger) voor hoe momentopnamen van percentages eerdere transacties beschermen tegen latere wijzigingen).

---

## 📐 6. Uitgewerkt voorbeeld

Er wordt een boeking vastgelegd voor een voertuig waarvan de aanbieder geen overschrijving op aanbiederniveau heeft, maar het voertuig zelf heeft een overschrijving van `4%`:

1. **Voertuigoverschrijving** → `4%` is aanwezig → **dit percentage wordt gebruikt**, er wordt geen lagere laag gecontroleerd.

Als hetzelfde voertuig geen overschrijving had, maar de aanbieder een overschrijving van `10%`:

2. **Voertuigoverschrijving** → leeg → doorvallen.
3. **Aanbiederoverschrijving** → `10%` is aanwezig → **dit percentage wordt gebruikt**.

Als noch het voertuig noch de aanbieder een overschrijving had, en de vrijgegeven omzet van de aanbieder over 30 dagen 20.000 is (boven de drempel van 15.000):

4. **Voertuigoverschrijving** → leeg → doorvallen.
5. **Aanbiederoverschrijving** → leeg → doorvallen.
6. **Volumekortingsniveau** → komt overeen met niveau 2 → het globale percentage min 4 punten wordt gebruikt.

---

## Samenvatting van deze sectie
- De hiërarchie levert altijd een waarde op — een leeg veld betekent "controleer de volgende laag", nooit "0%".
- Overschrijvingen op **voertuig**- en **aanbieder**niveau zijn bedoeld voor eenmalige, onderhandelde afspraken.
- **Niveaus** belonen aanbieders met een hoog volume automatisch, zonder handmatig werk per aanbieder.
- Het **globale percentage** is de permanente terugvaloptie en de enige laag die nooit leeg kan zijn.

## Wijzigingslog
| Datum | Versie | Opmerking |
| :--- | :--- | :--- |
| 02.12.2026 | Pro 6.7.1 | De waarschuwing over niet-geboekte commissies voor aanbieders wordt verborgen op een site zonder aanbieders. |
| 01.12.2026 | Pro 6.7.0 | Commissie wordt per betaalde bestelling geboekt wanneer de bestelling In behandeling is (rembours: Afgerond). Het veld voor het percentage van de aanbieder staat op de kaart Commissie van de aanbieder; er is geen scherm om een percentage per voertuig in te stellen. |
| 18.11.2026 | Pro 6.5.0 | De creditering gaat naar de aanbieder die eigenaar is van het geboekte voertuig; de eigen voertuigen van de site leveren geen commissie op. |
| 07.07.2026 | Niet uitgebracht | Eerste versie — beschrijft de beheerschermen voor Voertuigoverschrijving, Aanbiederoverschrijving en Volumekortingsniveau. |
