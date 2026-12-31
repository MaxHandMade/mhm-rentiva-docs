---
slug: rentiva-pro-v6.4.0-release
title: "MHM Rentiva Pro 6.4.0 — Transfers rekenen de aanbetaling die je instelt, de transferwinkelwagen wordt op de server geprijsd en veilige editorvoorbeelden"
authors: [maxhandmade]
tags: [release, rentiva, pro, transfer, payments, elementor, security]
date: 2026-10-24T06:30
---

6.4.0 zorgt ervoor dat transfers rekenen wat je instellingen zeggen. De transferwinkelwagen prijst nu elke transfer op de server en rekent de aanbetaling die is ingesteld onder Instellingen > Transfer; voorheen nam hij de prijs van de browser over en werd altijd het volledige bedrag gerekend. Pro-widgets tonen veilige voorbeelden in de editors, en Pro-e-mails krijgen vertaalde namen en de sitetaal. Bij de update wordt geen databasestap uitgevoerd. **Werk eerst MHM Rentiva (Lite) bij naar 6.3.0 en daarna Pro.** Naast MHM Rentiva 6.2.1 of ouder schakelt Pro 6.4.0 zijn functies uit totdat MHM Rentiva is bijgewerkt, dus voer de twee updates direct na elkaar uit.

<!--truncate-->

:::caution Controleer je transferaanbetalingen
Transfers rekenen nu de aanbetaling die je instelt onder **Instellingen > Transfer** in plaats van het volledige bedrag. **Het eigen aanbetalingspercentage van een voertuig gaat voor:** een voertuig met een eigen percentage (de oude standaardwaarde schreef 10 weg) rekent die aanbetaling ook bij transfers, zelfs wanneer de transferinstelling "Volledige betaling vereist" is. Maak het aanbetalingsveld van het voertuig leeg om het de transferinstelling te laten volgen. **De commissie van de aanbieder wordt berekend over het online gerekende bedrag**, dus bij zo'n transfer wordt die over de aanbetaling berekend; een restbedrag dat offline wordt geïnd, levert geen commissieregistratie op.
:::

## Transfers rekenen wat je instellingen zeggen

- **De aanbetalingsinstelling voor transfers wordt toegepast.** Wat er ook was gekozen onder Instellingen > Transfer ("Betalingstype" / "Aanbetalingspercentage (%)"), transfers werden altijd volledig gerekend. De winkelwagen rekent nu de aanbetaling die je instelt.
- **Het eigen aanbetalingspercentage van een voertuig overschrijft de transferinstelling**, net als bij verhuur — zie het kader hierboven.
- **Voertuigen van aanbieders** krijgen geen vaste aanbetaling van 20% meer; ze volgen de sitebrede instelling.
- Op Instellingen > Transfer begint het veld voor het aanbetalingspercentage bij 1 (kies "Volledige betaling vereist" voor geen aanbetaling), en het scherm legt uit dat het eigen percentage van een voertuig voorgaat.
- Aangepaste locatietypes die op het tabblad Transfer zijn opgeslagen, worden nu toegepast; een oudere opgeslagen waarde verbergt ze niet langer.

## Een transferwinkelwagen die op de server wordt geprijsd

- **Elke transfer wordt op de server geprijsd.** Een door de browser verzonden prijs wordt genegeerd.
- **Een voertuig dat de transferzoekopdracht niet voor die route aanbiedt, kan niet worden toegevoegd** — niet aangeboden voor transfer, bezet, route niet toegewezen of te klein.
- **Het voertuigformulier voor aanbieders accepteert geen aanbetalingswaarde meer die het niet toont.** Een aanbieder kon er handmatig een meesturen en zo zowel de aanbetaling als de commissiegrondslag verlagen.
- **Regels in winkelwagen en bestelling tonen "VIP Transfer: A ➝ B"** in de blokwinkelwagen, de miniwinkelwagen en de opgeslagen bestelling, in plaats van de algemene boekingsnaam. Elke extra dienst wordt één keer met zijn prijs vermeld, de extra rij "Totaal extra diensten" is verdwenen, de rij met de inleverdatum is in elke sitetaal verborgen, en de rij "Duur" bij bestellingen heet nu "Geschatte duur", net als in de winkelwagen.

## Elementor en de editors

- **De Elementor-widgets Transfer Results (11 instellingen) en Mijn berichten (1 instelling)** hebben een sectie "Aanvullende instellingen" met dezelfde instellingen als hun blokken. De standaardwaarden komen overeen met de huidige uitvoer, dus opgeslagen pagina's zien er hetzelfde uit.
- **Veilige voorbeelden.** In de Elementor- en blokeditor worden Transfer Results, Vendor Profile, Mijn berichten, Transfer Search, Populaire routes en Vendor Directory weergegeven in hetzelfde voorbeeldkader als de widgets van MHM Rentiva. Totdat je zoeklocaties of een aanbieder kiest, tonen ze voorbeeldtransfers, een voorbeeldaanbieder en voorbeeldberichtgesprekken met een opmerking; gekozen locaties voeren een echte zoekopdracht uit en een gekozen aanbieder toont dat profiel. Je eigen berichten verschijnen nooit en de formulieren zijn inactief. Vendor Profile legt uit wanneer er geen aanbieder is gevonden, in plaats van een leeg vak te tonen.
- **Pro-blokken zijn vertaald** en staan in de categorie "MHM Rentiva" samen met de blokken van MHM Rentiva. Het voorvoegsel "MHM " is verwijderd uit de namen van Pro-widgets en -blokken, en twee bloktitels zijn gewijzigd: "Berichten" heet nu "Mijn berichten" en "Populaire transferroutes" heet nu "Populaire routes".

## E-mails

- **Het e-mailvoorbeeld toont alle 31 Pro-sjablonen met hun vertaalde naam** (ze toonden "Vendor approved", "Payout approved" enzovoort in het Engels), elk gevuld met voorbeeldgegevens voor aanbieder, uitbetaling, commissie, rapport en bericht in plaats van lege plekken.
- **Pro-e-mails gebruiken de sitetaal**, samen met die van MHM Rentiva, zelfs terwijl een beheerder met een andere profieltaal aan het werk is.

## Oplossingen

- De export van persoonsgegevens bevat weer de favoriete voertuigen van de klant.
- Foutmeldingen op het scherm Mijn berichten tonen hun tekst; vier ervan waren leeg.
- Transfer Results levert geen verouderd gecachet resultaat meer wanneer instellingen twee keer binnen dezelfde seconde wijzigen, en de instelling `columns` heeft een minimum van 1, zodat 0 of een niet-numerieke waarde niet langer een leeg raster oplevert.
- De eenheid voor de transferduur ("min") is vertaald.
- **Turks:** "Deposit Rate (%)" luidt nu "Kapora oranı", "Full Payment Required" luidt "Tam ödeme gerekli", e-mailteksten zeggen "etkin", en de bewoording voor ophalen / inleveren is verschoven naar "Teslim alma / Dönüş".

:::caution Bekende beperking (ongewijzigd sinds 6.3.0)
Een aanbieder van wie de IBAN na de update naar 6.3.0 niet kon worden gelezen, kan geen uitbetaling aanvragen totdat de IBAN opnieuw is ingevoerd, en 6.4.0 heeft nog steeds geen formulier om deze in te voeren. De beheerdersmelding vermeldt elke betreffende aanbieder.
:::

## Voor ontwikkelaars

Vereist MHM Rentiva 6.3.0 (verhoogd van 6.2.0). Verwijderd: een oude pagina met transferinstellingen die via geen enkel menu of link bereikbaar was, de bijbehorende opslaghandler en de action `admin_post_mhmrentiva_save_transfer_settings`. De transferwinkelwagen leest alleen de `mhmrentiva_transfer_deposit_*`-sleutels van het tabblad Transfer, niet langer `rentiva_transfer_deposit_*`. Pro haakt in op `mhmrentiva_cart_item_name`, `mhmrentiva_email_template_labels`, `mhmrentiva_email_preview_context` en `mhmrentiva_parity_labels` van MHM Rentiva. De `_html`-filters van Vendor Directory, Vendor Profile en Populaire routes ontvangen nu ook de vroege lege uitvoer, met genormaliseerde attributen.

---

**Waar je het krijgt.** Pro 6.4.0 is op GitHub gepubliceerd als `v6.4.0` en wordt aangeboden via de download van MHM Rentiva Pro op wpalemi.com. Werk eerst [MHM Rentiva bij naar 6.3.0](/blog/rentiva-v6.3.0-release). Het volledige wijzigingslogboek wordt in beide talen met de plugin meegeleverd.
