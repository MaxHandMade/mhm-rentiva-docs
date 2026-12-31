---
id: message-settings
title: "Berichtinstellingen"
sidebar_label: "Berichtinstellingen"
sidebar_position: 10
slug: /core-configuration/message-settings
---

![Versie](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Bijgewerkt](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Pro-functie
Deze pagina beschrijft een functie van de **MHM Rentiva Pro**-add-on. Deze maakt geen deel uit van de gratis
Lite-editie op WordPress.org en vereist dat Pro naast Lite is geïnstalleerd, plus een geldige licentie.
Zie [Edities — Lite vs Pro](/docs/) voor de volledige verdeling, of koop Pro op [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

In het tabblad Berichtinstellingen configureer je het interne chatsysteem tussen klanten en medewerkers, de meldingsvoorkeuren en de workflowcategorieën. Je opent het via **MHM Rentiva > Instellingen > Berichtinstellingen**. Het scherm **MHM Rentiva > Berichten** heeft ook een link **Berichtinstellingen**; die pagina heeft de tabbladen **E-mail**, **Categorieën**, **Statussen** en **Vragen van klanten**, en slaat op in dezelfde instellingen.

:::important Pro-functie
Het berichtensysteem is beschikbaar als onderdeel van het Premium-pakket. Je licentie moet deze functie ondersteunen om de instellingen actief te maken.
:::

---

## 🛠️ Beheertools

- **Gesprekken resetten:** Wist alle berichtgeschiedenis permanent uit de database (gebruikt voor operationele opschoning).
- **Deze tab resetten:** Zet de berichtinstellingen terug naar de standaard fabriekswaarden.

---

## 📂 Tabbladen met instellingen

Het berichtensysteem wordt geconfigureerd onder vier hoofdkoppen:

### 1. Meldingen
- **E-mail beheer:** Het doeladres voor waarschuwingen aan medewerkers (als dit leeg blijft, wordt het algemene beheerders-e-mailadres gebruikt).
- **Naam afzender:** De afzendernaam die wordt getoond in e-mailmeldingen over berichten (als dit leeg blijft, wordt de sitenaam gebruikt).
- **Medewerkers waarschuwen bij nieuwe klantberichten:** Stuurt medewerkers een e-mailwaarschuwing wanneer er een nieuw bericht van een klant binnenkomt.
- **Klanten informeren bij antwoorden van medewerkers:** Stuurt de klant een e-mail wanneer een medewerker op een bericht antwoordt.

### 2. Systeemregels
- **Zichtbaarheid dashboard:** Schakelt de berichtenwidget in op het WordPress-dashboard.
- **Capaciteit widget:** Bepaalt hoeveel recente berichten op het dashboard worden weergegeven (standaard: 5, van 1 tot 20).
- **Automatisch antwoord:** Stuurt de klant een automatische ontvangstbevestiging per e-mail wanneer die een bericht verstuurt (standaard uit).

### 3. Categorieën
Hiermee kun je berichten indelen op onderwerp. De standaardcategorieën zijn:
- Algemeen, Boeking, Betaling, Technische ondersteuning, Klacht, Suggestie.
- *Je kunt categorieën hernoemen of verwijderen en nieuwe toevoegen met **Categorie toevoegen**.*

### 4. Workflowstatussen
Worden gebruikt om de levenscyclus van berichten te volgen:
- In behandeling, Beantwoord, Gesloten.
- *De drie statussen liggen vast; je kunt wel aanpassen hoe elke status wordt weergegeven. Urgentie stel je in met de berichtprioriteit (Normaal, Hoog, Urgent), niet met een status.*

:::note Berichten via het contactformulier
Berichten die via het contactformulier van de website worden verstuurd, staan in een aparte lijst (**MHM Rentiva > Contactberichten**) met een eigen spambescherming; zie [Contactformulier](../03-features-usage/shortcodes/contact.md).
:::

---

## Vragen van klanten {#customer-questions}

Deze instelling bepaalt wie de vraag van een klant over het voertuig of profiel van een aanbieder ontvangt. Je vindt haar op het tabblad **Vragen van klanten** van **MHM Rentiva > Berichten > Berichtinstellingen**.

- **Naar de aanbieder van het voertuig** (standaard): de vraag gaat naar die aanbieder; jij ziet elk gesprek en kunt erin schrijven. Vragen over de eigen voertuigen van de site en algemene vragen komen nog steeds bij jou terecht.
- **Naar het sitebeheer:** elke vraag komt bij jou terecht. Gesprekken die al met een aanbieder lopen, gaan gewoon door.

Zonder de marktplaats voor aanbieders gaat elke vraag naar het sitebeheer, en dat staat ook op het tabblad. Wanneer een site die al berichten gebruikte wordt bijgewerkt, meldt een melding je eenmalig dat vragen nu naar de aanbieder gaan. Als je dit tabblad opslaat of **Negeren** kiest, verdwijnt de melding. De link **Wijzigen** boven de lijst op het scherm Berichten opent dit tabblad.

Zie [Berichtensysteem](../03-features-usage/messages.md#who-gets-a-customers-question) voor wat er daarna gebeurt.

---

### 🖼️ AFBEELDING: PANEEL BERICHTINSTELLINGEN
*(Instellingen > tabblad Berichtinstellingen, gedeelte voor beheer van categorieën en meldingen)*

---

### Samenvatting van de sectie
- Gebruik **Meldingen** om zo snel mogelijk te kunnen reageren op vragen van klanten.
- Gebruik **Categorieën** om binnenkomende verzoeken naar de juiste afdelingen te leiden (Verkoop, Ondersteuning, enz.).
- Gebruik **Workflow** om ervoor te zorgen dat geen enkel klantverzoek onbeantwoord blijft.

### Wijzigingslogboek
| Datum | Versie | Opmerking |
| :--- | :--- | :--- |
| 01.12.2026 | Pro 6.7.0 | Nieuwe instelling **Vragen van klanten**: vragen over het voertuig van een aanbieder gaan standaard naar de aanbieder. |
| 18.11.2026 | 6.5.0 | Veldnamen, categorieën en de vaste workflowstatussen gecorrigeerd zodat ze overeenkomen met het scherm; verwijzing naar Contactberichten en spambescherming toegevoegd. |
| 23.04.2026 | 4.27.2 | Engelse vertaling toegevoegd. |
| 19.03.2026 | 4.21.2 | Documentatie over Berichtinstellingen aangemaakt met 4 subtabbladen en details over categoriebeheer. |
