---
id: transfer-settings
title: "Transferinstellingen"
sidebar_label: "Transferinstellingen"
sidebar_position: 4
slug: /core-configuration/transfer-settings
---

![Versie](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Bijgewerkt](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Pro-functie
Deze pagina beschrijft een functie van de **MHM Rentiva Pro**-add-on. Deze maakt geen deel uit van de gratis
Lite-editie op WordPress.org en vereist dat Pro naast Lite is geïnstalleerd, plus een geldige licentie.
Zie [Edities — Lite vs Pro](/docs/) voor de volledige verdeling, of haal Pro op [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

In het tabblad Transferinstellingen configureer je de betaling, aanbetalingspercentages, aangepaste locatietypes en regels voor ophalen op de luchthaven voor VIP-transferdiensten. Je opent het via het tabblad **MHM Rentiva > Instellingen > Transferinstellingen**.

---

## 🛠️ Snelle toegang

Rechtsboven op de pagina staan twee snelkoppelingsknoppen:

- **Locaties beheren:** Opent het tabblad **Locaties** van het scherm Locaties, waar je luchthavens, hotels of aangepaste zones definieert.
- **Routes beheren:** Opent het tabblad **Routes** van hetzelfde scherm, waar je transferprijzen en verbindingen tussen locaties definieert.

---

## 💳 Transferconfiguratie

Regels die bepalen hoe klanten betalen voor transferboekingen:

- **Betalingstype:**
    - **Volledige betaling vereist:** Het volledige bedrag wordt geïnd op het moment van boeken.
    - **Aanbetaling (percentage):** Alleen een vastgesteld percentage wordt online geïnd; de rest wordt later betaald. Een voertuig met een eigen aanbetalingspercentage gebruikt dat percentage in plaats van deze instelling.
    - **Betalen in het voertuig** (sinds Pro 6.10.0): er wordt niets op de site betaald. De bezoeker stuurt een aanvraag, jij keurt die goed en de passagier betaalt in het voertuig. Het geldt voor je eigen voertuigen; transfers met het voertuig van een aanbieder worden betaald zoals voorheen. Vereist MHM Rentiva 6.10.0.
- **Aanbetalingspercentage (%):** Als het betalingstype een aanbetaling is, is dit het percentage dat online wordt geïnd wanneer het voertuig geen eigen aanbetalingspercentage heeft (1 tot 100, standaard 20).
- **Aangepaste locatietypes:** Voer namen in voor aangepaste categorieën naast de standaardtypes (Luchthaven, Hotel, Haven / Cruise, Trein- / busstation, Stadscentrum, Ziekenhuis / Kliniek), bijvoorbeeld Stadion of Expositiecentrum. Voer er één per regel in. Ze worden toegevoegd aan de lijst **Type** wanneer je een locatie aanmaakt onder **MHM Rentiva > Locaties**.
- **Om het adres vragen** (sinds Pro 6.10.0): toont een optioneel adresveld voor elk uiteinde van de transfer dat geen luchthaven is, zoals het hotel of de woning waar de passagier wordt opgehaald of afgezet. Standaard ingeschakeld. Het adres wordt getoond op het boekingsscherm en in de transferlijst.
- **Adressuggesties (Geoapify API-sleutel)** (sinds Pro 6.10.0): stelt adressen voor terwijl de passagier typt. Voer je eigen sleutel in van Geoapify, een kaartdienst met een gratis abonnement. De getypte tekst gaat via je site naar Geoapify: de browser van de bezoeker krijgt de sleutel nooit, en Geoapify krijgt nooit het IP-adres van de bezoeker. Laat het leeg als je geen suggesties wilt.

---

## ✈️ Ophalen op luchthaven

Deze instellingen gelden voor transfers die beginnen op een locatie van het type **Luchthaven**. Zie [VIP-transfer](../03-features-usage/vip-transfer.md#airport-pickup) voor hoe ze werken.

- **Gratis wachttijd (minuten):** Hoelang de chauffeur kosteloos wacht na de landingstijd. 0 betekent geen gratis wachttijd (standaard 60, maximaal 240).
- **Wachtkosten na de gratis tijd:** Een bedrag per 15 minuten in de valuta van de site, alleen ter informatie getoond en aan de chauffeur betaald; de site int het niet. Laat het leeg om de regel met kosten te verbergen. Een komma werkt als decimaalteken ("12,5").
- **Vraag naar het vluchtnummer:** Toont de klant een optioneel veld voor het vluchtnummer (standaard ingeschakeld).

Wijzigingen gelden alleen voor nieuwe boekingen.

---

### 🖼️ AFBEELDING: PANEEL TRANSFERINSTELLINGEN
*(Tabblad Instellingen > Transferinstellingen: velden voor betaling, aangepast locatietype en ophalen op luchthaven)*

---

## 💡 Gerelateerde links
Zie de volgende documentatie om het transfersysteem volledig te benutten:
- [Locatiebeheer](../03-features-usage/locations.md)
- [Transferroutes & prijzen](../03-features-usage/transfer-routes.md)
- [VIP-transfer](../03-features-usage/vip-transfer.md)

---

### Samenvatting van de sectie
- Gebruik **Betalingstype** om je incassostrategie te bepalen (volledig/gedeeltelijk).
- Gebruik **Aangepaste locatietypes** om de lijst met locatietypes uit te breiden.
- Gebruik de sectie **Ophalen op luchthaven** om de gratis wachttijd en de vraag naar het vluchtnummer in te stellen.
- Gebruik de knoppen voor **snelle toegang** om naar de tabbladen Locaties en Routes te gaan.

### Wijzigingslog
| Datum | Versie | Opmerking |
| :--- | :--- | :--- |
| 02.01.2027 | Pro 6.10.0 | Betalen in het voertuig, Om het adres vragen en Adressuggesties toegevoegd. |
| 01.12.2026 | Pro 6.7.0 | Sectie Ophalen op luchthaven toegevoegd; knoppen voor snelle toegang openen de tabbladen van het scherm Locaties; betalingstypes komen overeen met de plugin. |
| 23.04.2026 | 4.27.2 | Engelse vertaling toegevoegd. |
| 19.03.2026 | 4.21.2 | Documentatie van Transferinstellingen bijgewerkt op basis van een schermafbeelding van het paneel en code-analyse. |
