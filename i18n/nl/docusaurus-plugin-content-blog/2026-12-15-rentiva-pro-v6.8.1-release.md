---
slug: rentiva-pro-v6.8.1-release
title: "MHM Rentiva Pro 6.8.1 — Volledige anonimisering van accounts, statusnamen in het aanbiedersgrootboek, de notitie bij het kinderzitje en meervoudsvormen in rapporttellingen"
authors: [maxhandmade]
tags: [release, rentiva, pro, vendor, privacy, reports]
date: 2026-12-15T12:30
---

6.8.1 maakt de anonimisering van accounts bij het automatisch opschonen van accounts volledig en eerlijk, houdt geschorste of geblokkeerde aanbieders buiten die opschoning, geeft elke status in het aanbiedersgrootboek een naam, behoudt backslashes in de notitie bij het kinderzitje en gebruikt enkelvouds- en meervoudsvormen in rapporttellingen. **Pro voert bij deze update geen databasestap uit.** **Werk MHM Rentiva (Lite) tegelijk bij naar 6.6.1:** Pro 6.8.1 vereist MHM Rentiva 6.6.0 of hoger. Sites met een licentie zien op het scherm Plugins onder MHM Rentiva Pro een regel "6.8.1 is beschikbaar"; download de ZIP via je wpalemi.com-account en upload deze.

<!--truncate-->

## Anonimisering van accounts

- **Eerlijk resultaat.** De opschoning markeert een account niet langer als geanonimiseerd wanneer WordPress de update heeft geweigerd. Er wordt "User anonymization failed" gelogd en bij de volgende opschoning wordt het opnieuw geprobeerd.
- **Volledig.** Bij het anonimiseren van een account worden de gebruikersnaam (`anonymous_<id>`), het e-mailadres (`anonymous_<id>@anonymized.invalid`) en de weergavenaam ("Anonymous User") vervangen. Het profiel (voor- en achternaam, bijnaam, beschrijving, website), het telefoonnummer en adres van MHM Rentiva, de factuur- en verzendvelden van WooCommerce en opgeslagen betaalkaarten, applicatiewachtwoorden, sessies en de permanente winkelwagen worden gewist, en het wachtwoord wordt gewijzigd. Er gaat geen bericht "je e-mailadres is gewijzigd" naar het oude adres, en een keuze "stuur mij geen e-mail" blijft behouden.
- **Multisite.** Alleen een account dat uitsluitend bij deze site hoort en geen superbeheerder is, wordt geanonimiseerd.
- **Behouden accounts worden gelogd.** Een account dat vanwege wettelijke bewaarplicht wordt behouden, wordt op het standaardlogniveau gelogd ("User retained…", één keer per dag per gebruiker).
- **Aanbieders blijven.** Een geschorst of geblokkeerde aanbiedersaccount, ook als de rol is teruggezet naar klant, wordt door de opschoning niet verwijderd en niet geanonimiseerd; voor het aanbiedersrecord geldt een wettelijke bewaarplicht.

Zie [Privacy en persoonsgegevens](/docs/features-usage/privacy-personal-data).

## Aanbieders, extra diensten en rapporten

- **Aanbiedersgrootboek.** Elke status wordt getoond met de vertaalde naam en kleur; een vastgehouden boeking toont **In de wacht**.
- **Notitie bij het kinderzitje.** De notitie van een extra dienst behoudt backslashes bij het opslaan.
- **Rapporttellingen.** Tellingen vóór een zelfstandig naamwoord (dagen, boekingen, voertuigen) en het bericht over de minimale lengte in het aanbiedersrapport gebruiken in elke meegeleverde taal enkelvouds- en meervoudsvormen.
- **Spaans.** "Transfer" (de transferdienst voor voertuigen) luidt nu "Traslado"; de formulering voor bankoverschrijving is ongewijzigd.

---

**Waar je het krijgt.** MHM Rentiva Pro is beschikbaar via je [wpalemi.com](https://wpalemi.com)-account. De vorige update staat in de [release notes van Pro 6.8.0](/blog/rentiva-pro-v6.8.0-release).
