---
id: onboarding
title: "Onboarding van aanbieders"
sidebar_label: "Onboarding"
sidebar_position: 2
---

![Versie](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Bijgewerkt](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Pro-functie
Deze pagina beschrijft een functie van de add-on **MHM Rentiva Pro**. Deze maakt geen deel uit van de gratis
Lite-editie op WordPress.org en vereist dat Pro naast Lite is geïnstalleerd, plus een geldige licentie.
Zie [Edities — Lite vs Pro](/docs/) voor de volledige verdeling, of haal Pro op [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Doel
Deze pagina geeft een technische uitleg van het onboardingproces voor aanbieders — van het aanvraagformulier tot goedkeuring door de beheerder, toewijzing van de rol en synchronisatie van gegevens.
:::

# 🚀 Onboardingproces voor aanbieders

De onboardingmodule van MHM Rentiva gebruikt een **goedkeuringsmechanisme in twee fasen** om een gecontroleerde marktplaatsstructuur te garanderen.

---

## 📝 1. Aanvraagformulier & shortcode

Aanvragen van aanbieders worden ingediend via een formulier dat wordt weergegeven door de shortcode `[rentiva_vendor_apply]`.

### Technische implementatie
- **Klasse:** `MHMRentiva\Admin\Frontend\Shortcodes\Vendor\VendorApply`
- **AJAX-handler:** Draait via de methode `handle_ajax()` op de action `mhmrentiva_vendor_apply`.
- **Beveiliging:** CSRF-bescherming wordt voor elke aanvraag geboden met `wp_create_nonce('mhmrentiva_vendor_apply_nonce')`.

### Verplichte velden
| Veld | Metasleutel | Type | Versleuteld |
|---|---|---|---|
| Volledige naam | `_vendor_full_name` | Tekst | Nee |
| Telefoon | `_vendor_phone` | Tekst | Nee |
| Stad / regio | `_vendor_city` | SelectWoo | Nee |
| **IBAN** | `_vendor_iban` | Tekst | **Ja (versleuteld)** |
| **Rekeninghouder** | `_vendor_account_holder` | Tekst | Nee |
| Identiteitsbewijs | `_vendor_doc_id` | Bestand | Nee |
| Rijbewijs | `_vendor_doc_license` | Bestand | Nee |
| Adresbewijs | `_vendor_doc_address` | Bestand | Nee |

### Optionele velden
| Veld | Metasleutel | Type | Opmerking |
|---|---|---|---|
| Belastingkantoor | `_vendor_tax_office` | Tekst | Toegevoegd in v4.23.1 |

:::info Formulierwijzigingen in v4.23.1
- **Servicegebieden:** De sectie met selectievakjes is verwijderd en vervangen door een informatieve opmerking.
- **Voertuigverzekering:** Verwijderd uit het aanvraagformulier en verplaatst naar het formulier voor het indienen van voertuigen (`[rentiva_vehicle_submit]`).
- **Stadsselectie:** Omgezet van een tekstinvoer (`<datalist>`) naar een `<select>` + WooCommerce SelectWoo-component (`CityHelper::render_select()`).
- **Rekeninghouder:** Nieuw verplicht veld — gegevens van de houder van de bankrekening.
- **Belastingkantoor:** Nieuw optioneel veld.
:::

### Aanbiedersovereenkomst (v4.61.0)

Je kunt aanvragers verplichten een **aanbiedersovereenkomst** te lezen en te accepteren voordat ze de aanvraag kunnen indienen.

- Schakel **Aanbiedersovereenkomst vereisen** in onder **Instellingen → Marktplaats voor aanbieders → Aanbiedersovereenkomst**. Het veld **Tekst van de overeenkomst** daaronder bevat de tekst die aan aanvragers wordt getoond.
- Als dit is ingeschakeld, toont het aanvraagformulier de overeenkomst en een **verplicht toestemmingsvakje** — het formulier kan pas worden ingediend als dit is aangevinkt. Dezelfde eis wordt ook **aan de serverkant** afgedwongen, zodat de controle niet kan worden omzeild door met het formulier te knoeien.
- De acceptatie wordt als bewijs (met een **tijdstempel**) bij de aanvraag opgeslagen en getoond in de details van de aanvraag, zodat je een registratie hebt van wie wanneer heeft geaccepteerd.
- **Lege tekst:** als je de overeenkomst inschakelt en de tekst leeg laat, zien aanvragers een ingebouwd sjabloon met acht secties: je voertuigen en advertenties, boekingen, commissie en uitbetalingen, annuleringen, schade, verzekering en aansprakelijkheid, persoonsgegevens, opschorting en beëindiging van de overeenkomst, en wijzigingen. Het sjabloon is een startpunt, geen juridisch advies: controleer het en pas het aan je bedrijf en de lokale wetgeving aan.
- **Opmaak:** de tekst accepteert lichte opmaak: `# Heading`, `**bold**`, `- list item` en `---` voor een lijn. Andere HTML wordt niet weergegeven.

---

## 🛡️ 2. Geschiktheidscontroles (`Eligibility`)

Voordat een gebruiker kan aanvragen, worden de volgende regels gecontroleerd via `VendorApplicationManager::can_apply()`:
1. De gebruiker mag nog niet de rol `rentiva_vendor` hebben.
2. Er mag geen bestaande aanvraag in behandeling zijn.
3. De controle `Mode::canUseVendorMarketplace()` moet bevestigen dat de licentie deze functie ondersteunt.

---

## 🔒 3. Gegevensopslag & beveiliging

Aanvragen worden opgeslagen als items van de CPT `mhmrentiva_vendor_app`.

### Versleuteling van IBAN en documenten
IBAN's en identiteitsdocumenten worden nooit als platte tekst in de database geschreven; ze worden versleuteld en aan hun record gekoppeld, en documenten worden in privéopslag bewaard. Je kunt ze beschermen met een eigen sleutel. Zie [Beveiliging & privacy](/docs/vendor/security-privacy).

---

## ⚙️ 4. Goedkeuring door beheerder & roltoewijzing

### Goedkeuringsflow (`Approve`)
Wanneer in het beheerpaneel op "Goedkeuren" wordt geklikt, voert `VendorOnboardingController::approve()` achtereenvolgens het volgende uit:
1. **Rolupgrade:** De gebruiker krijgt de rol `rentiva_vendor`.
2. **Metasynchronisatie:** Gegevens uit de aanvraagpost (`_vendor_*`) worden gekopieerd naar de user-metatabellen (`_mhmrentiva_vendor_*`). Vanaf v4.23.1 worden ook de velden `_vendor_account_holder` en `_vendor_tax_office` gesynchroniseerd.
3. **Logging:** De goedkeuringsdatum en de ID van de goedkeurende beheerder worden vastgelegd.
4. **Melding:** De hook `mhmrentiva_vendor_approved` wordt aangeroepen.

### Afwijzingsflow (`Reject`)
Wanneer de beheerder een aanvraag afwijst:
1. De status van de aanvraag wordt gewijzigd naar `trash`.
2. De reden van afwijzing wordt weggeschreven naar `_vendor_rejection_note`.
3. De hook `mhmrentiva_vendor_rejected` wordt aangeroepen.

---

## 📧 5. E-mailmeldingen

Alle statuswijzigingen in de levenscyclus van een aanbieder worden afgehandeld door de klasse `VendorNotifications`:
- **Aanmelding ontvangen:** De aanvrager krijgt een melding dat de aanvraag wordt beoordeeld.
- **Goedgekeurd:** Er wordt een welkomstbericht met toegangsgegevens voor het dashboard verzonden.
- **Afgewezen:** Er wordt een informatieve e-mail met de reden van afwijzing verzonden.

---

## 🚗 6. Proces voor het indienen van voertuigen (v4.23.0)

Nadat een aanbieder is goedgekeurd, kan hij voertuigen toevoegen via het formulier `[rentiva_vehicle_submit]`. Functies toegevoegd in v4.23.0:

### Locatie-/routeselectie gefilterd op stad
Transferlocaties en -routes worden gefilterd op basis van de metawaarde `_vendor_city` van de aanbieder. `LocationProvider::get_by_city()` wordt gebruikt om op stad te zoeken.

### Prijs per route
Aanbieders kunnen voor elke route hun eigen prijs instellen. Het door de beheerder ingestelde bereik `min_price` / `max_price` wordt afgedwongen. Metasleutel: `_mhmrentiva_transfer_route_prices` (JSON).

### Capaciteitsvelden
- **Passagierscapaciteit:** Maximaal aantal passagiers.
- **Bagagelimieten:** Capaciteit voor grote en kleine bagage.

### Kentekenbewijs uploaden
Aanbieders kunnen het kentekenbewijs van het voertuig via het formulier uploaden. Dit document wordt door de beheerder gecontroleerd ter verificatie.

### Verzekeringsdocument uploaden (v4.23.1)
Naast het kentekenbewijs kan een verzekeringsdocument worden geüpload. Metasleutel: `_mhmrentiva_vehicle_insurance_doc`. Dit veld is verplaatst van het aanvraagformulier naar het formulier voor het indienen van voertuigen — zodat per voertuig een apart verzekeringsdocument mogelijk is.

### Betaalde advertenties (v4.24.1)

Als het systeem voor betaalde advertenties door de beheerder is ingeschakeld, wordt het voertuig als **concept** opgeslagen wanneer de aanbieder het formulier indient, en wordt de aanbieder doorgestuurd naar de WooCommerce-betaalpagina. Zodra de betaling is voltooid, krijgt het voertuig automatisch de status "Wachtend op beoordeling". Zie [Systeem voor betaalde advertenties](/docs/vendor/vendor-management#-paid-listing-system-v4241) voor details.

### Bewerken & opnieuw beoordelen
Wanneer een aanbieder een kritiek veld wijzigt (merk, model, kenteken enz.), wordt het voertuig automatisch opnieuw in de wachtrij voor beoordeling geplaatst (`VendorVehicleReviewManager`). Kleine wijzigingen (prijs, beschrijving) worden direct gepubliceerd.

### Aanbiedersbadge
Voertuigen van aanbieders worden op voertuigkaarten gemarkeerd met een aanbiedersbadge.

---

### Wat de aanvrager ziet (6.7.0)
Het formulier (**Persoonlijke gegevens**, **Financiële gegevens**, **Over jou**, **Vereiste documenten** en, indien ingeschakeld, **Aanbiedersovereenkomst**) staat ook op het tabblad **Word aanbieder** van Mijn account. **Belastingnummer** (10 of 11 cijfers) en **Belastingkantoor** zijn optioneel; **Korte bio** wordt getoond op het openbare profiel. De IBAN wordt gecontroleerd wanneer het formulier wordt verzonden. Na het verzenden ziet de aanvrager *Je aanvraag wordt beoordeeld.* en krijgt hij het resultaat per e-mail. Een geschorste aanbieder ziet *Je aanbiedersaccount is geschorst.* Een goedgekeurde aanbieder ziet *Je bent al aanbieder op deze site.* met een knop **Naar het aanbiederspaneel**. Een account waarvan je de aanbiedersstatus hebt ingetrokken en dat je hebt geblokkeerd, ziet *Dit account kan geen aanvraag doen om aanbieder te worden.* met **Voertuigen bekijken** en **Schrijf naar het sitebeheer**.

### Het advertentieformulier in het aanbiederspaneel (6.7.0)
**+ Nieuwe advertentie** in het aanbiederspaneel opent het voertuigformulier binnen het paneel. De stad is die uit **Mijn profiel** en is alleen-lezen; de ophaallocatie wordt niet gevraagd voor voertuigen die alleen voor transfers zijn; kleur en kilometerstand zijn optioneel; cilinderinhoud wordt niet gevraagd voor een elektrisch voertuig. Foto's stapelen zich op naarmate de aanbieder ze toevoegt (de eerste is de hoofdfoto, elke foto kan worden verwijderd, een teller toont hoeveel van het minimum en maximum is gebruikt). Het kentekenbewijs en het verzekeringsdocument zijn alleen voor jou zichtbaar. Met advertentiekosten wordt de aanbieder na het verzenden naar de betaalpagina gebracht; anders gaat de advertentie ter beoordeling, en na goedkeuring blijft ze online gedurende de advertentieperiode.

## Samenvatting van de sectie
- Het onboardingproces is volledig op AJAX gebaseerd en vereist geen paginavernieuwing.
- Gevoelige financiële gegevens (IBAN) en identiteitsdocumenten worden versleuteld opgeslagen.
- Synchronisatie van rol en metagegevens verloopt als een atomaire bewerking.
- Het aanvraagformulier ondersteunt 3 documentuploads (identiteitsbewijs, rijbewijs, adresbewijs). Het verzekeringsdocument is in v4.23.1 verplaatst naar het formulier voor het indienen van voertuigen.
- Het formulier voor het indienen van voertuigen bevat locatie-/routeselectie gefilterd op stad, prijzen per route en het uploaden van een verzekeringsdocument.
- Stadsselectie gebruikt in alle formulieren de SelectWoo-component (v4.23.1).
- Als de functie voor betaalde advertenties is ingeschakeld, stuurt het indienen van het voertuigformulier door naar de WC-betaalpagina (v4.24.1).

## Wijzigingslog
| Datum | Versie | Opmerking |
|---|---|---|
| 01.12.2026 | Pro 6.7.0 | Aanvraagstatussen, het advertentieformulier binnen het aanbiederspaneel en de versleuteling van IBAN's en documenten bijgewerkt. |
| 18.11.2026 | Pro 6.5.0 | Ingebouwd overeenkomstsjabloon voor een lege tekst en de lichte opmaak gedocumenteerd. |
| 29.06.2026 | 4.61.0 | Controle op aanbiedersovereenkomst gedocumenteerd: verplicht toestemmingsvakje op het aanvraagformulier, afdwinging aan de serverkant en acceptatiebewijs met tijdstempel bij de aanvraag. |
| 23.04.2026 | 4.27.2 | Engelse vertaling toegevoegd. |
| 01.04.2026 | 4.24.1 | Betaalde advertenties: flow voertuig indienen → concept → WC-betaling → wachtend op beoordeling toegevoegd. |
| 28.03.2026 | 4.23.1 | Aanvraagformulier: Servicegebieden en Voertuigverzekering verwijderd. Rekeninghouder (verplicht) en Belastingkantoor (optioneel) toegevoegd. Stadsselectie omgezet naar SelectWoo. Verzekeringsdocument van het voertuig verplaatst naar het formulier voor het indienen van voertuigen. Metasynchronisatie bijgewerkt. |
| 27.03.2026 | 4.23.0 | Documentuploads (4 typen), proces voor het indienen van voertuigen, routeselectie gefilterd op stad, routeprijzen, capaciteitsvelden en mechanisme voor opnieuw beoordelen toegevoegd. |
| 19.03.2026 | 4.21.2 | Pagina bijgewerkt met details over HMAC-versleuteling en metasynchronisatie. |
