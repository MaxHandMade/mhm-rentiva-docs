---
slug: rentiva-pro-v6.8.0-release
title: "MHM Rentiva Pro 6.8.0 — Voertuigen van aanbieders op huurdocumenten en gegevens die gedurende de bewaartermijn worden bewaard"
authors: [maxhandmade]
tags: [release, rentiva, pro, vendor, documents, privacy]
date: 2026-12-14T12:30
---

6.8.0 werkt samen met de huurdocumenten en de bewaartermijn van MHM Rentiva 6.6.0. Documenten voor het voertuig van een aanbieder noemen je site als bemiddelingsplatform en vermelden de aanbieder als voertuigeigenaar, en het wissen van persoonsgegevens, het legen van de prullenbak en het automatisch opschonen van accounts bewaren wat bij een boeking hoort gedurende de bewaartermijn die je instelt. **Werk eerst MHM Rentiva (Lite) bij naar 6.6.0 en daarna Pro:** naast een oudere Lite schakelt Pro 6.8.0 zichzelf uit met een melding. Pro voert bij deze update geen databasestap uit. Sites met een licentie zien op het scherm Plugins onder MHM Rentiva Pro een regel "6.8.0 is beschikbaar"; download het ZIP-bestand uit je wpalemi.com-account en upload het.

<!--truncate-->

## Voertuigen van aanbieders op huurdocumenten

Als een geboekt voertuig van een aanbieder is, dragen de documenten ervan — de huurovereenkomst en de verslagen van ophalen en inleveren — nog steeds de bedrijfsgegevens van je site, nu onder de kop **Bemiddelingsplatform**, en krijgen ze een regel **Voertuigeigenaar** met de gegevens van de aanbieder: de naam van de rekeninghouder (of de weergavenaam), de plaats, en het belastingkantoor met een belastingnummer van 10 cijfers. Een nummer van 11 cijfers is een persoonlijk identificatienummer en komt nooit in het document van de huurder terecht. Elk gegeven is één platte regel van maximaal 120 tekens, die wordt vastgelegd wanneer het document wordt verzegeld. De gegevens zijn de eigen verklaring van de aanbieder en worden niet gecontroleerd.

Medewerkers zien een melding in het vak **Documenten** van de boeking: "Dit voertuig is van een aanbieder. De bedrijfsgegevens op de documenten zijn die van de site zelf." Sites zonder aanbieders merken geen verschil, en het blijft werken nadat een licentie is verlopen. Zie [Beheer van aanbieders](/docs/vendor/vendor-management) en [Huurdocumenten](/docs/features-usage/rental-documents).

## Bewaard gedurende de bewaartermijn die je instelt

- **Het wissen van persoonsgegevens** bewaart de berichtgesprekken van een boeking die onder de bewaartermijn valt en meldt ze als bewaard: "N berichtgesprekken worden bewaard totdat de bewaartermijn van hun boeking afloopt." Een nieuw verzoek na de termijn wist ze. Een gesprek waarvan de boeking niet kan worden gecontroleerd, wordt ook niet gewist en wordt als zodanig gemeld.
- **Het automatisch legen van de prullenbak door WordPress** bewaart een verwijderd gesprek waarvan de boeking onder de bewaartermijn valt; het wordt verwijderd zodra de termijn afloopt. Handmatig permanent verwijderen werkt nog steeds.
- **Het automatisch opschonen van accounts** verwijdert of anonimiseert geen account waarvan een boeking onder de bewaartermijn valt, of waarvan de boekingen niet kunnen worden gelezen.

Zie [Berichten](/docs/features-usage/messages) en [Privacy en persoonsgegevens](/docs/features-usage/privacy-personal-data).

## Naam

Tekst die gebruikers zien, noemt het product voluit, MHM Rentiva: licentiemeldingen, schermen voor aanbieders en de aanbiedersrol. Een aanbiedersrol die is aangemaakt als "Rentiva Vendor" wordt eenmalig hernoemd.

---

**Waar je het krijgt.** MHM Rentiva Pro is beschikbaar via je [wpalemi.com](https://wpalemi.com)-account. De vorige update staat in de [release notes van Pro 6.7.2](/blog/rentiva-pro-v6.7.2-release).
