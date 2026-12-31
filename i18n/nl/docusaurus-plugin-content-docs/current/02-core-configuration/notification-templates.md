---
id: notification-templates
title: "Meldingstemplates"
sidebar_label: "Meldingstemplates"
sidebar_position: 9
slug: /core-configuration/notification-templates
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

Het tabblad Meldingstemplates is de centrale plek waar je alle e-mailcontent (HTML) die naar klanten en beheerders wordt verzonden kunt aanpassen, testen en herstellen — inclusief terugkeren naar het "Gold Standard"-ontwerp. Je opent het via **MHM Rentiva > Instellingen > Meldingstemplates**. Als een veld leeg is, gebruikt het systeem de Gold Standard-lay-out.

---

## 🛠️ Beheertools

Rechtsboven op de pagina staan twee belangrijke knoppen:
- **E-mailinstellingen:** Geeft snel toegang tot algemene instellingen zoals de afzendernaam en de kleur.
- **Gold Standard terugzetten:** Gebruik je om fouten in templates te herstellen of terug te keren naar het oorspronkelijke professionele ontwerp.

---

## 📂 Templatecategorieën

Meldingen zijn gegroepeerd onder tabbladen:

### 1. Boekingsmeldingen
Basisberichten over het huurproces van de klant. Elk bericht heeft een eigen schakelaar **Ingeschakeld** (waar van toepassing), **Onderwerp** en **Content (HTML)**:
- **E-mail nieuwe boeking:** Wordt naar de klant verzonden wanneer een boeking wordt aangemaakt. Het standaardonderwerp is "Boeking ontvangen: #…" — de boeking is ontvangen, nog niet bevestigd; de bevestiging bereikt de klant via de status-e-mail wanneer de betaling binnenkomt.
- **E-mail statuswijziging boeking:** Statusupdates zoals Bevestigd of In afwachting.
- **E-mailmelding voor beheerder:** De melding die naar jou wordt verzonden wanneer er een nieuwe boeking binnenkomt (je kiest zelf het ontvangstadres).
- **E-mail automatische annulering:** Wordt verzonden wanneer de betalingstermijn verloopt.
- **E-mail handmatige annulering:** Wordt verzonden wanneer medewerkers een boeking annuleren.
- **Annulerings-e-mail aan jou:** de kopie van een annulerings-e-mail die naar de beheerder gaat heeft een eigen tekst, voor jou geschreven in plaats van de formulering voor de klant.
- **Eén melding per annulering** (sinds 6.6.1): wanneer een boeking wordt geannuleerd via de annuleringsflow van MHM Rentiva (een annulering via Mijn account, het aanbetalingsscherm of de beoordeling van de terugbetaling), ontvang je alleen de annuleringsmelding en niet ook **Statuswijziging (beheerder)**. Een statuswijziging vanuit het bewerkingsscherm, een automatische annulering en een geannuleerde WooCommerce-bestelling sturen nog steeds **Statuswijziging (beheerder)**.
- **E-mail ophaalherinnering:** Wordt kort voor het ophalen verzonden; vermeldt het ophalen en het inleveren.
- **Welkomstmail voor klant:** Wordt verzonden na de eerste boeking van de klant.
- **E-mails restbetaling:** vier e-mails aan de klant voor de online betaling van het restbedrag (zie [Restbetaling](./payments.md#remaining-payment)). Elke e-mail heeft alleen een schakelaar **Ingeschakeld**; de tekst ervan bewerk je hier niet.
  - **Herinnering betaling restbedrag (klant):** wordt 24 uur voordat de betaling verschuldigd is verzonden.
  - **Geannuleerd: restbedrag niet ontvangen (klant):** wordt verzonden wanneer een onbetaald restbedrag de boeking annuleert.
  - **Boeking gewijzigd: restbedrag (klant):** wordt verzonden wanneer een wijziging door je team de betalingstermijn verschuift; de boeking wordt niet automatisch geannuleerd.
  - **Betaling ontvangen na annulering (klant):** wordt verzonden wanneer er een betaling binnenkomt nadat de boeking is geannuleerd.
  De betaallink zelf wordt verzonden met **Betaallink restbedrag (klant)** wanneer je bij een boeking op **Betaallink verzenden** klikt.
- **E-mails huurdocumenten** (sinds 6.6.0): drie e-mails aan de klant met een boekingsdocument, die worden verzonden wanneer je de huurder het document geeft vanuit het vak **Documenten** of **Overdracht en inleveren** van de boeking (zie [Huurdocumenten](../03-features-usage/rental-documents.md)):
  - **Kopie huurovereenkomst (klant):** de kopie van de overeenkomst die de huurder heeft geaccepteerd.
  - **Overdrachtsrapport voertuig (klant):** het verslag van de staat van het voertuig bij de overdracht.
  - **Registratie inlevering voertuig (klant):** het verslag van de staat van het voertuig bij het inleveren.
- **E-mails huuraanvraag** (sinds 6.9.0): drie e-mails aan de klant voor [Betalen bij ophalen](./payments.md#pay-at-pickup). Ze staan in de lijst zolang die betaalmethode is gekozen, en je kunt het onderwerp en de tekst ervan bewerken. Aanvragen die nog openstaan wanneer je een andere betaalmethode kiest, krijgen ze nog steeds.
  - **Huuraanvraag ontvangen (klant):** wordt verzonden in plaats van de e-mail voor een nieuwe boeking wanneer een klant een aanvraag verstuurt.
  - **Huuraanvraag goedgekeurd (klant):** wordt verzonden wanneer je de aanvraag goedkeurt.
  - **Huuraanvraag afgewezen (klant):** wordt verzonden wanneer je de aanvraag afwijst of niet op tijd beantwoordt.

Het onderwerp en de content die je in deze velden ziet, zijn precies wat er wordt verzonden. Als je het instellingenscherm hebt opgeslagen met een eerder standaardonderwerp, wordt het nieuwe standaardonderwerp getoond en gebruikt; een onderwerp dat je zelf hebt geschreven blijft behouden.

### 2. E-mails terugbetaling
Templates specifiek voor terugbetalingsprocessen:
- **Terugbetalingsmail klant:** Het terugbetaalde bedrag, het boekingsnummer en hoe het geld de klant bereikt.
- **Terugbetalingsmail beheerder:** Informatie die naar de beheerder wordt verzonden voor de boekhouding en de operationele opvolging.

Wanneer een terugbetaling handmatig wordt terugbetaald (bankoverschrijving, contant), ontvangt de klant de e-mail van MHM Rentiva "de terugbetaling wordt handmatig aan je overgemaakt" in plaats van de WooCommerce-e-mail "je bestelling is terugbetaald". Als de e-mail van MHM Rentiva is uitgeschakeld of de boeking geen geldig adres heeft, wordt de e-mail van WooCommerce zoals voorheen verzonden. Voor een terugbetaling die de betalingsgateway zelf terugstort, blijft de WooCommerce-e-mail ongewijzigd. Wanneer je de persoonlijke overhandiging van een terugbetaling bevestigt, krijgt de klant een tweede e-mail: "…je terugbetaling is aan je overgemaakt", met de referentie van de overdracht als je die hebt ingevuld.

### 3. Bericht- en aanbiedersmeldingen (Pro)
> Deze tabbladen verschijnen wanneer **MHM Rentiva Pro** actief is.

- **Berichtmeldingen:** Melding van een nieuw bericht aan medewerkers, de antwoord-e-mail aan de klant en de automatische ontvangstbevestiging.
- **Aanbiedermeldingen:** E-mails voor de aanbiedersmarktplaats. Het onderdeel **Boekingsmeldingen** (**Nieuwe reservering (aanbieder)** en **Reserveringsstatus gewijzigd (aanbieder)**) accepteert deze placeholders: `{{customer.name}}`, `{{vehicle.title}}`, `{{booking.display_id}}`, `{{booking.pickup_date}}`, `{{booking.return_date}}`, `{{booking.total_price}}`, `{{booking.service_type_label}}` (het type dienst, **Autoverhuur** of **Transfer**), `{{booking.payment_status_label}}` en `{{status_change.new_status_label}}`. Een tekst die je zelf schrijft heeft geen tabel met de transferroute; de standaardtemplate toont er een voor transfers.
- Een statuswijziging die de aanbieder zelf heeft doorgevoerd, wordt niet naar de aanbieder teruggemaild. Een wijziging die het systeem doorvoert (de annulering van een verlopen boeking, een afronding) bereikt de aanbieder altijd.
- Templates voor **Aanbiedersaccount** (bewerk ze met **Onderwerp** en **Content (HTML)**; ze hebben geen schakelaar **Ingeschakeld**): **Aanbieder goedgekeurd**, **Aanbieder afgewezen**, **Aanbieder geschorst**, **Waarschuwing van de site** (alleen naar de aanbieder verzonden, wanneer de site de aanbieder waarschuwt), **Aanbiedersstatus ingetrokken** (één keer verzonden wanneer de site de aanbiedersstatus intrekt en het account blokkeert), **Bankgegevens opgeslagen door de site** (verzonden naar een aanbieder van wie de status is ingetrokken, telkens wanneer de site diens bankgegevens opslaat), **Aanmelding ontvangen** en **Nieuwe aanmelding (beheerder)**.
- **Transfer-e-mails (Pro).** Deze worden verzonden door de transferflow. Ze hebben geen schakelaar **Ingeschakeld** en hun tekst bewerk je niet op deze pagina: **Overlap door vluchtvertraging (aanbieder)** en **Overlap door vluchtvertraging (beheerder)** (een gemelde vluchtvertraging loopt door in de volgende boeking van het voertuig), **Voertuigwijziging (klant)** (vraagt de klant naar het vervangende voertuig), **Voertuigwijziging (aanbieder en beheerder)** (het antwoord van de klant, of de bevestiging van het team) en **Klant bellen (aanbieder en beheerder)** (minder dan twee uur tot de overdracht en de klant heeft niet ingestemd).

### 4. E-mailvoorbeeld
Zie hieronder.

---

## 🔍 E-mailvoorbeeld en testen

Gebruik het tabblad **E-mailvoorbeeld** om de actuele staat van templates te controleren:
- **Live voorbeeld:** Toont hoe de e-mail in de inbox van de klant verschijnt.
- **Test verzenden:** Selecteer een specifieke template en verzend een "Test-e-mail" naar een willekeurig adres om de bezorging te controleren.

---

## 🎨 Vakken en knoppen in templates

Templatecontent kan vakken (`div`), links in knopstijl (de klasse `cta-button`) en kleine lettertjes gebruiken. Ze behouden hun klasse en stijl in de e-mail, zodat een knop of informatievak wordt weergegeven zoals ontworpen in plaats van als gewone link. Scripts, event handlers en scriptadressen worden nog steeds verwijderd. Ontwikkelaars kunnen de toegestane HTML uitbreiden met de filter `mhmrentiva_email_layout_allowed_html` (zie [Hooks en filters](../04-developer/core/hooks-and-filters.md)).

---

## 🏷️ Beschikbare dynamische tags (placeholders)

Voeg de volgende codes tussen `{}`-haakjes toe aan de templatecontent om gegevens automatisch te laten invullen. De taglijst staat ook boven elk tabblad. De volledige lijst staat op de pagina [E-mails en meldingen](./emails.md):
- `{booking_id}`: Boekingsnummer.
- `{vehicle_title}`: Naam van het voertuig.
- `{pickup_date}` / `{dropoff_date}`: Datums.
- `{pickup_time}` / `{return_time}`: Tijden.
- `{pickup_datetime}` / `{return_datetime}`: Datum en tijd samen (alleen de datum als er geen tijd is opgeslagen).
- `{total_price}`: Totaalbedrag.
- `{contact_name}` / `{salutation_name}`: Naam van de klant; de tweede is bedoeld voor begroetingen en toont "gewaardeerde klant" als er geen naam is.
- `{site_name}`: De naam van je site.
- Alleen in de drie e-mails voor huuraanvragen: `{request_reference}` (het boekingsnummer, met de naam van het voertuig wanneer er meerdere samen zijn aangevraagd), `{request_deadline}` (het laatste moment om te antwoorden), `{request_due_label}` en `{request_due}` (het label en het bedrag dat bij het ophalen betaald moet worden), en `{request_note_received}`, `{request_note_approved}`, `{request_note_declined}` (een zin die op de betaling volgt, bijvoorbeeld "Je hoeft nu niets te betalen.").

**Waarden worden als tekst weergegeven.** Wat een tag in de tekst van de e-mail plaatst (de naam van een klant, de titel van een voertuig, een bericht) wordt als tekst weergegeven, niet als HTML, zodat een link of opmaak die in een naam is getypt geen link in de e-mail wordt. Tags waarvan de naam eindigt op `url` (bijvoorbeeld `{my_account_url}`) worden opgeschoond als linkadres. De onderwerpregel blijft ongewijzigd. De opgeslagen e-mailteksten van MHM Rentiva Pro (e-mails voor aanbieders, berichten, uitbetalingen en voertuigen) werken vanaf Pro 6.7.2 op dezelfde manier.

**Termijn voor bankoverschrijving.** Zolang automatisch annuleren is ingeschakeld, eindigt de boekingse-mail aan de klant voor een bestelling met bankoverschrijving met het tijdstip waarop de overschrijving uiterlijk moet zijn gedaan. Dit wordt na de tekst toegevoegd, zodat een bewerkte tekst het behoudt (zie [Betalingen](./payments.md)).

![Boekingse-mail met de termijn voor bankoverschrijving](/img/docs/screens/email-transfer-deadline.webp)

*Boekingse-mail voor een bankoverschrijving, eindigend met "Maak je overschrijving uiterlijk over op"*

---

## ✉️ Een e-mail naar een klant sturen vanuit een boeking

In het bewerkingsscherm van een boeking kun je in het vak **E-mail naar klant verzenden** een type kiezen — Boekingsbevestiging, Boekingsherinnering, Boekingsannulering of Aangepast bericht. Het onderwerp en de tekst worden hier vanuit de template ingevuld en je kunt ze vóór het verzenden aanpassen. Een ongewijzigde template wordt precies zo verzonden als de automatische e-mail; als je het onderwerp wijzigt, wordt dat de titel van de e-mail. Als verzenden is uitgeschakeld of de testmodus aanstaat, meldt het vak dat; als de klant meldingen heeft uitgeschakeld, wordt er een opmerking toegevoegd. Het verzenden wordt vastgelegd in de boekingsgeschiedenis.

---

![Instellingen > tabblad Meldingstemplates](/img/docs/screens/settings-email-templates.webp)

*Instellingen > tabblad Meldingstemplates, lijst met templates en voorbeeldtool*

---

### Samenvatting van de sectie
- Begin met een professioneel e-mailontwerp met de **Gold Standard**.
- Personaliseer berichten met **dynamische tags**.
- Gebruik de **voorbeeldtool** om fouten te herstellen vóór het publiceren.

### Wijzigingslog
| Datum | Versie | Opmerking |
| :--- | :--- | :--- |
| 29.12.2026 | 6.9.0 | Drie e-mails voor een huuraanvraag en de bijbehorende tags. |
| 15.12.2026 | 6.6.1 | Een annulering via de annuleringsflow van MHM Rentiva stuurt de beheerder één melding in plaats van twee. |
| 14.12.2026 | 6.6.0 | Drie e-mails voor huurdocumenten toegevoegd: Kopie huurovereenkomst, Overdrachtsrapport voertuig en Inleverrapport voertuig (klant). |
| 03.12.2026 | 6.5.2 / Pro 6.7.2 | Tagwaarden als tekst weergegeven; termijn voor bankoverschrijving aan het einde van de boekingse-mail. |
| 02.12.2026 | 6.5.1 | De kopie van de annulerings-e-mail voor de beheerder heeft een eigen tekst. |
| 01.12.2026 | 6.5.0 | Vier e-mails voor restbetaling, vakken en knoppen in templates en de lijst met placeholders voor aanbieders toegevoegd. |
| 18.11.2026 | 6.4.0 | Templatetypes, datum-en-tijdtags, `{salutation_name}`, onderwerp nieuwe boeking "Boeking ontvangen", e-mails voor handmatige terugbetalingen en het vak "E-mail naar klant verzenden" gedocumenteerd. |
| 23.04.2026 | 4.27.2 | Engelse vertaling toegevoegd. |
| 19.03.2026 | 4.21.2 | Documentatie voor Meldingstemplates aangemaakt met 4 tabbladen en details over de voorbeeldtool. |
