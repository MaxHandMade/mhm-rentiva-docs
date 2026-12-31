---
id: additional-services-usage
title: "Beheer van extra diensten"
sidebar_label: "Extra diensten"
sidebar_position: 9
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-usage_guide-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

Extra diensten is het beheergedeelte waar je producten definieert die extra waarde toevoegen aan boekingen voor voertuigverhuur (babyzitje, gps, allriskverzekering, havenbagage enz.). Je opent dit gedeelte via **MHM Rentiva > Extra diensten**.

Deze diensten worden opgeteld bij het boekingstotaal en verbeteren de operationele efficiëntie.

---

## 🧺 Een nieuwe extra dienst aanmaken

Bij het toevoegen van een product of dienst stel je de volgende parameters in:

- **Naam dienst:** de naam die de klant in de winkelwagen ziet (bijv. babyzitje).
- **Beschrijving:** gedetailleerde informatie over het product en de gebruiksvoorwaarden.
- **Prijsstelling:**
    - **Dagprijs:** wordt in rekening gebracht voor elke dag van de huur (bijv. $50 / dag).
    - **Vaste prijs:** wordt eenmaal per boeking in rekening gebracht (bijv. verzekeringspakket $500).
- **Verplichte dienst:** als dit is aangevinkt, kan de klant geen boeking afronden zonder deze dienst (bijv. standaardverzekering).
- **Maximaal aantal:** hoeveel eenheden er voor één voertuig kunnen worden geselecteerd (bijv. max. 2 babyzitjes). Dit geldt ook voor extra diensten bij een transfer: in de transferkiezer kan de klant er maximaal zoveel kiezen.

---

### 🖼️ AFBEELDING: BEHEER VAN EXTRA DIENSTEN
*(Lijst met extra diensten en prijsinstellingen)*

---

## 🚘 Voertuigcompatibiliteit (toewijzing)

Niet elke dienst is geschikt voor elk voertuig.
- **Voertuigspecifiek:** je kunt een bagagedienst voor 8–9 personen uitsluitend voor de groep "Minibus" definiëren.
- **Globale toewijzing:** sommige diensten (bijv. internationale uitreisvergunning) worden automatisch op de hele vloot toegepast.

---

## 🛒 Selectie door de klant en winkelwagenbeheer

De klant ziet deze diensten als lijst op de detailpagina van het voertuig of bij de afrekenstap.
- **Realtime berekening:** wanneer een extra dienst wordt geselecteerd, wordt het totaalbedrag direct via Ajax bijgewerkt.
- **Overzicht:** de geselecteerde extra diensten worden afzonderlijk vermeld, zowel in de e-mail aan de klant als in het boekingsrecord in het beheerpaneel.

---

---

## 🆕 v4.36.0 — Context en prijstype

Vanaf v4.36.0 heeft elke extra dienst twee nieuwe velden op het bewerkscherm:

### Context (`mhmrentiva_addon_context`-taxonomie)

Een metabox met keuzerondjes in het zijpaneel met drie opties:

| Context | Betekenis |
| :--- | :--- |
| **Alleen verhuur** | Alleen getoond in het boekingsproces voor verhuur |
| **Alleen transfer** | Alleen getoond in het boekingsproces voor transfers (modale kiezer) |
| **Beide** | Getoond in beide processen |

(Pro) Onder het vak **Contexten** heeft het bewerkscherm van de extra dienst ook de optie **Kinderzitje: bij een transfer met kinderen standaard aangevinkt**. Als deze aanstaat, is de extra dienst bij een transfer met kinderen standaard aangevinkt en kan de klant het vinkje weghalen. **Opmerking voor de klant** is de tekst die erbij wordt getoond; laat dit leeg om de standaardopmerking over kinderzitjes te tonen.

- **Standaard:** `Rental only` (bestaande extra diensten worden bij de upgrade automatisch hiernaar gemigreerd)
- **Waar de klant het ziet:**
    - Verhuur: bestaande selectievakjes op het boekingsformulier. Op een telefoon blijft bij een extra dienst met een aantal (bijvoorbeeld een kinderzitje) de naam op één regel staan, en verschuift de aantalkiezer naar een tweede regel als de rij smal is.
    - Transfer: een hint "+ N extra diensten beschikbaar" boven de knop "Toevoegen aan winkelwagen" op elke kaart met zoekresultaten; een klik op de knop opent een modale kiezer

De **Opmerking voor de klant** bij het kinderzitje behoudt backslashes bij het opslaan, bijvoorbeeld `Isofix\Group 1` blijft zoals getypt (sinds Pro 6.8.1).

### Prijstype (`_mhmrentiva_addon_pricing_type`-postmeta)

Een keuzeveld in de hoofdmetabox met drie opties:

| Type | Berekening | Geldig in |
| :--- | :--- | :--- |
| **Per boeking (vast)** | `mhmrentiva_addon_price` (vast bedrag) | Beide contexten |
| **Per dag** | `addon_price × rental_days` | Verhuur |
| **Per passagier** | `addon_price × (adults + children)` | Transfer |

- **Standaard:** `Per booking (fixed)` (bestaande extra diensten worden automatisch gemigreerd)
- **Dynamische beheerinterface:** wanneer je het keuzerondje Context wijzigt, schakelt het keuzeveld Prijstype incompatibele opties uit met het achtervoegsel `(incompatible with context)`. Dit wordt door JS aangestuurd; opslaan is niet nodig om het voorbeeld te zien.
- **Controle aan serverzijde:** als via het omzeilen van JS toch een ongeldige combinatie wordt opgeslagen (bijv. `Rental only` + `Per passenger`), zet de server het prijstype terug naar `Per booking` en toont een beheermelding.

### Voorbeeld van de transfermodal

Wanneer een klant bij een transferzoekresultaat op "Toevoegen aan winkelwagen" klikt en er minstens één extra dienst met transfercontext bestaat:

```
┌─ Modal ──────────────────────────────────┐
│ Add-ons for your VIP transfer            │
│ İstanbul Havalimanı ➝ Taksim Ofis        │
├──────────────────────────────────────────┤
│ ☑ Welcome Banner (required)  +30 ₺       │
│ ☐ Child Seat                  +25 ₺      │
│ ☐ VIP Assistant   +15 ₺ × 3 yolcu = 45 ₺ │
├──────────────────────────────────────────┤
│ Vehicle 280 ₺ + add-ons 95 ₺ = 375 ₺     │
│           [ Cancel ]   [ Add to cart ]   │
└──────────────────────────────────────────┘
```

- Verplichte extra diensten verschijnen bovenaan, vooraf aangevinkt en vergrendeld.
- Het totaal wordt live bijgewerkt terwijl de klant selectievakjes aan- en uitvinkt.
- "Annuleren" sluit af zonder iets te versturen; "Toevoegen aan winkelwagen" verstuurt de selectie samen met de bestaande transfergegevens.
- Als er geen extra diensten met transfercontext zijn ingesteld, wordt de modal niet getoond en blijft het bestaande gedrag van direct toevoegen ongewijzigd.

### Migratie

Bij de eerste `init` na de upgrade naar v4.36.0 wordt aan elk verouderd `vehicle_addon`-record automatisch toegewezen:
- `addon_context = rental`
- `_mhmrentiva_addon_pricing_type = per_booking`

Dit is **idempotent**: een handmatige aanpassing door de beheerder (context wijzigen naar `transfer` of prijstype naar `per_day`) wordt bij volgende opstarts nooit overschreven. De migratie wordt beveiligd door een interne optievlag.

### Geen limiet op extra diensten

Lite heeft **geen limiet op het aantal extra diensten**. Publiceer er zoveel als je nodig hebt; Pro verandert hier niets aan.

---

### Samenvatting van dit gedeelte
- Bied uitgebreide serviceopties aan om **extra inkomstenbronnen** te creëren.
- Dek je kosten met **prijsstrategieën** (per dag / vast / per boeking / per passagier).
- Gebruik **voertuigspecifieke presentatie** en **contextgerichte weergave** om de juiste extra diensten in het juiste proces te tonen.
- Transferklanten zien een overzichtelijke **modale kiezer** met live totalen die rekening houden met vermenigvuldigers.

### Wijzigingslogboek
| Datum | Versie | Opmerking |
| :--- | :--- | :--- |
| 15.12.2026 | Pro 6.8.1 | De opmerking bij het kinderzitje behoudt backslashes bij het opslaan. |
| 01.12.2026 | 6.5.0 | Telefoonweergave van een extra dienst met een aantal. |
| 09.11.2026 | 6.3.1 | Correctie: de opmerking "Lite is beperkt tot 4 gepubliceerde extra diensten" is verwijderd. Lite heeft geen limiet op extra diensten. |
| 29.04.2026 | 4.36.0 | `mhmrentiva_addon_context`-taxonomie (verhuur / transfer / beide) en `_mhmrentiva_addon_pricing_type` (per_booking / per_day / per_passenger) toegevoegd. Modale transferkiezer met live totaal. Idempotente datamigratie. |
| 19.03.2026 | 4.21.2 | Gebruikshandleiding voor extra diensten aangemaakt. |
