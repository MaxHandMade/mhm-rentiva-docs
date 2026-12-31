---
slug: rentiva-pro-v6.9.0-release
title: "MHM Rentiva Pro 6.9.0 — Periodeprijzen voor één voertuig en minimum aantal dagen per periode"
authors: [maxhandmade]
tags: [release, rentiva, pro, pricing]
date: 2026-12-23T12:30
---

6.9.0 bouwt voort op de prijskalender van MHM Rentiva 6.7.0: één voertuig kan een eigen prijs hebben in een seizoen of speciale periode, en een periode kan een minimum aantal huurdagen vereisen. **Werk eerst MHM Rentiva (Lite) bij naar 6.7.0, daarna Pro:** naast een oudere Lite schakelt Pro 6.9.0 zichzelf uit met een melding. Pro voert bij deze update geen databasestap uit. Sites met een licentie zien op het scherm Plugins onder MHM Rentiva Pro een regel "6.9.0 is beschikbaar"; download de ZIP via je wpalemi.com-account en upload deze.

<!--truncate-->

## Periodeprijzen voor één voertuig

Het bewerkingsscherm van een voertuig heeft een nieuw vak **Periodeprijzen**. Voor elk seizoen en elke komende speciale periode volgt het voertuig de algemene regel, heeft het een eigen vermenigvuldiger (0,1 tot 100) of een vaste dagprijs. **Eén dag** toont het resultaat terwijl je typt.

![Vak Periodeprijzen van een voertuig: vaste dagprijs in de zomer en een eigen vermenigvuldiger met Kerstmis](/img/docs/screens/pricing-calendar-vehicle-periods-en.webp)

Voorbeeld: een voertuig kost 1.950 per dag en heeft een vaste zomerprijs van 2.800. Vijf dagen in juli kosten 14.000. De weekdagvermenigvuldiger is niet van toepassing op een vaste prijs, en het voertuig heeft een eigen dagprijs nodig.

## Minimum aantal dagen van een periode

De formulieren voor seizoenen en speciale periodes hebben een veld **Minimum aantal dagen**. Een huur met ten minste één berekende dag in de periode moet minimaal zoveel dagen duren; raakt deze meer dan één periode, dan geldt het hoogste aantal. Met 3 dagen voor de zomer wordt een huur van twee dagen in juli geweigerd.

Beide gelden alleen zolang seizoensprijzen in de kalender zijn ingeschakeld. Zie [Pro: minimum aantal dagen en periodeprijzen per voertuig](/docs/features-usage/pricing-calendar#pro).

## Voertuigen wisselen

Een wissel wordt geweigerd als het nieuwe voertuig niet voldoet aan het minimum of maximum aantal huurdagen waaraan het oude wel voldeed. De melding verwijst naar het bewerkingsscherm van de boeking, waar medewerkers buiten de regels om kunnen opslaan. Transfers zijn uitgezonderd.

---

**Waar je het krijgt.** MHM Rentiva Pro is beschikbaar via je [wpalemi.com](https://wpalemi.com)-account. De vorige update staat in de [release notes van Pro 6.8.1](/blog/rentiva-pro-v6.8.1-release).
