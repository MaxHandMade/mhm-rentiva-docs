---
slug: rentiva-pro-v6.3.0-release
title: "MHM Rentiva Pro 6.3.0 — IBAN's en documenten van aanbieders versleuteld opgeslagen, berichten opnieuw opgebouwd als gesprekken en alle instellingen voor aanbieders op één plek"
authors: [maxhandmade]
tags: [release, rentiva, pro, vendor, security, messages, admin]
date: 2026-10-11T06:30
---

6.3.0 beschermt wat aanbieders aanleveren: IBAN's, identiteitsdocumenten en voertuigdocumenten worden versleuteld en buiten de mediabibliotheek gehouden. Berichten zijn opnieuw opgebouwd als gesprekken, en Aanbiederbeheer krijgt een detailpagina per aanbieder en één plek voor alle instellingen voor aanbieders. **Werk eerst MHM Rentiva (Lite) bij naar 6.2.0 en daarna Pro.** MHM Rentiva Pro 6.1.0 of ouder stopt met een fout op het aanbiederspaneel naast MHM Rentiva 6.2.0, dus voer de twee updates direct na elkaar uit.

<!--truncate-->

## IBAN's en documenten van aanbieders worden versleuteld opgeslagen

- **IBAN's en identiteitsdocumenten** (ID, rijbewijs, adresbewijs) worden versleuteld en buiten de mediabibliotheek opgeslagen. Documenten worden alleen als JPG, PNG of PDF geaccepteerd en worden gecontroleerd op type en grootte. Beheerders maken een IBAN zichtbaar met Tonen / Kopiëren / Verbergen en openen documenten via routes die vastleggen wie ze heeft bekeken; uitbetalingsoverzichten tonen een gemaskeerde IBAN.
- **Kentekenbewijzen en verzekeringsdocumenten van voertuigen** verdwijnen ook uit de openbare mediabibliotheek. Het bewerkscherm van een voertuig heeft een vak Voertuigdocumenten met een vastgelegde viewer, en de beheerder krijgt een e-mail wanneer een aanbieder een document vernieuwt.
- **Bij de update worden bestaande IBAN's en documenten omgezet, en de oude documentbijlagen worden uit de mediabibliotheek verwijderd zodra ze zijn gekopieerd** naar de versleutelde opslag. Galerij- of omslagitems die naar zo'n bestand verwezen, worden verwijderd.

**Aanbevolen:** zonder verdere configuratie komen de encryptiesleutels uit de WordPress-sleutels in `wp-config.php`, dus als je die sleutels wijzigt, worden opgeslagen IBAN's en documenten onleesbaar. Definieer `MHM_RENTIVA_SENSITIVE_KEY` in `wp-config.php` om de gegevens een eigen sleutel te geven — een beheerdersmelding raadt dit aan, legt uit waar het moet staan en toont een kant-en-klare `define()`-regel met een nieuwe sleutel.

:::caution Bekende beperking
Een aanbieder van wie de IBAN na de update niet kon worden gelezen — bijvoorbeeld omdat de WordPress-sleutels in `wp-config.php` zijn gewijzigd nadat de aanbieder was goedgekeurd — **kan geen uitbetaling aanvragen totdat de IBAN opnieuw is ingevoerd, en 6.3.0 heeft geen formulier om deze in te voeren.** De beheerdersmelding noemt elke betreffende aanbieder bij naam en linkt ernaar.
:::

## Berichten, opnieuw opgebouwd als gesprekken

Een gesprek bestaat uit één eerste bericht plus de antwoorden daarop. Er is een nieuwe inbox en gespreksweergave voor beheerders — prioriteit, laatste activiteit, klant, status en gekoppelde boeking — met zijkaarten die inklappen en hun status onthouden. Klanten zien alleen hun eigen gesprekken, als platte tekst. De e-mailregels zijn duidelijk: een statusmail alleen bij een enkele wijziging door een beheerder, precies één e-mail per antwoord van een beheerder, geen bij bulkacties of de update, en een automatisch antwoord alleen bij een nieuw gesprek. Berichten hebben hun eigen rechten. Bestaande berichten worden eenmalig omgezet bij de update, zonder e-mail te versturen. E-mailmeldingen voor berichten kunnen nu echt worden uitgeschakeld.

## Aanbiederbeheer

- **Een detailpagina per aanbieder:** cijfers, contactgegevens (plaats bewerkbaar), betaling en belasting met de gelogde IBAN-weergave, de goedgekeurde aanvraag en de bijbehorende documenten, betrouwbaarheid en badge, de geldende commissie en waar die vandaan komt, boekingen en beoordelingen van de voertuigen van de aanbieder, en schorsen / opnieuw activeren.
- **Aanbiederbeheer opent op Actieve aanbieders**, met per aanbieder e-mail, plaats, aantal voertuigen, geldende commissie en beoordeling, een strook met tellers en een kaart "Omzet per plaats". Acties voor goedkeuren, afwijzen, IBAN en schorsen worden binnen de pagina bevestigd in plaats van in een pop-up van de browser. Een aanvraag wordt geweigerd tenzij de drie documenten zijn bijgevoegd.
- **Alle instellingen voor aanbieders verhuizen naar Plugin-instellingen > Marktplaats voor aanbieders**, en Aanbiederbeheer verliest het tabblad Instellingen. Een nieuwe schakelaar "Nieuwe aanvragen van aanbieders accepteren" staat standaard aan. De instellingen voor advertentiekosten worden nu ook echt opgeslagen. De acht losse aanbiedersopties worden bij de update daarheen verplaatst.
- Op het scherm **Klanten** van MHM Rentiva krijgen aanbieders een badge "Aanbieder" of "Geschorste aanbieder", en het scherm **Boekingen** krijgt een filter en kolom voor de aanbieder.

## Oplossingen

- **Een nieuwe installatie zonder opgeslagen commissiepercentage zorgt er niet langer voor dat WooCommerce-betalingen, -voltooiingen en -terugbetalingen vastlopen.** De commissie wordt aangehouden met een bestelnotitie en later vastgelegd tegen het percentage dat dan wordt opgeslagen; een beheerdersmelding toont hoeveel er worden aangehouden.
- Eén openstaande aanvraag van een aanbieder maakt het dashboard van alle andere ingelogde klanten niet langer leeg.
- E-mails aan aanbieders (13 sjablonen en het uitbetalingsoverzicht) linken naar het juiste onderdeel van het Aanbiederspaneel in plaats van aanbieders terug te sturen naar Mijn account.
- Klant-, voertuig- en omzetrapporten tellen alleen voltooide en bevestigde boekingen, en gelijktijdige wijzigingen van het globale percentage overschrijven elkaar niet meer.
- Alle zes Elementor-widgets van Pro passen de instellingen toe die erin zijn opgeslagen, en instellingen die wel werden opgeslagen maar genegeerd, worden nu toegepast — bijvoorbeeld de indeling "Verticaal" van Transfer zoeken en het filter op type vertrekpunt van Populaire routes, dat nu je opgeslagen locatietypen toont. Instellingen die nooit iets deden, zijn verwijderd uit het blok Berichten, Transferresultaten, Transfer zoeken en Populaire routes.

## Voor ontwikkelaars

Verwijderd: de action `mhmrentiva_message_read`, het filter `mhmrentiva_account_vendor_panel`, de oude formulierhandlers voor berichten en methoden zoals `Message::mark_as_read()`, `VendorApplicationManager::encrypt_iban()` / `decrypt_iban()`, en de REST-routes `GET/POST /vendors/settings`. `mhmrentiva_message_status_changed` geeft nu de id van het eerste bericht van het gesprek en `array( 'actor' => … )` door. **Opgeslagen IBAN's krijgen een ander formaat:** code die de IBAN-meta rechtstreeks leest, werkt niet meer. Bij de update worden eenmalig vijf databasestappen uitgevoerd.

---

**Waar je het krijgt.** Pro 6.3.0 is op GitHub gepubliceerd als `v6.3.0` en wordt aangeboden via de download van MHM Rentiva Pro op wpalemi.com. Werk eerst [MHM Rentiva bij naar 6.2.0](/blog/rentiva-v6.2.0-release). De volledige changelog wordt in beide talen met de plugin meegeleverd.
