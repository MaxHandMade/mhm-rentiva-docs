---
id: comments
title: "Beoordelingen en waarderingen (Instellingen)"
sidebar_label: "Beoordelingen"
sidebar_position: 7
slug: /core-configuration/comments
---

![Versie](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Documentatie](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Bijgewerkt](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

Het tabblad Beoordelingen is de centrale plek voor het beheren van klantfeedback, waarderingen en spambeveiliging na een huurervaring met een voertuig. Je opent het via **MHM Rentiva > Instellingen > Beoordelingen**.

---

## ⚙️ Algemene configuratie

Hier stel je de basisregels voor het beoordelingssysteem in:

- **Beoordelingen automatisch goedkeuren:** Als dit is aangevinkt, worden beoordelingen direct gepubliceerd zonder moderatie door de beheerder.
- **Inloggen vereist:** Beperkt het indienen van beoordelingen tot ingelogde gebruikers.
- **Gastbeoordelingen toestaan:** Hiermee kunnen niet-geregistreerde gebruikers een beoordeling indienen met hun naam en e-mailadres.

---

## 🎨 Weergave-instellingen

Weergavevoorkeuren aan de voorkant:

- **Beoordelingen per pagina:** Hoeveel beoordelingen er op één pagina worden getoond (bijv. 10).
- **Waarderingen weergeven:** Schakelt het sterrenwaarderingssysteem in of uit.
- **Avatars weergeven:** Toont profielfoto's van gebruikers (Gravatar).
- **Bewerken en verwijderen:** Hiermee kunnen gebruikers hun eigen beoordelingen binnen een opgegeven tijdsperiode (minuten) bewerken of verwijderen.

---

## 🛡️ Spam en beveiliging

Beschermt het systeem tegen schadelijke inhoud en bots:

- **Spambeveiliging:** Schakelt het slimme filtersysteem in.
- **Rate limiting inschakelen:** Voorkomt dat één gebruiker in korte tijd te veel beoordelingen indient (bijv. een limiet van 1 beoordeling per minuut).
- **Geblokkeerde woorden:** Een zwarte lijst met woorden die inhoud automatisch blokkeren als ze in een beoordeling voorkomen. Voeg items toe, gescheiden door komma's (bijv. spam, casino, viagra).

---

### 🖼️ AFBEELDING: INSTELLINGENPANEEL BEOORDELINGEN
*(Tabblad Instellingen > Beoordelingen, instellingengroepen in accordeonstructuur)*

---

## ⚡ Cache en prestaties

Wordt gebruikt om de databasebelasting op drukbezochte sites te verminderen:

- **Beoordelingscache inschakelen:** Slaat lijsten met beoordelingen op in het tijdelijke geheugen.
- **Cacheduur (minuten):** Hoe lang de lijsten actueel blijven (bijv. 5 min).

---

### Samenvatting van de sectie
- Gebruik het **goedkeuringsproces** om de kwaliteit van de inhoud te bewaken.
- Gebruik **spamfilters** om het feedbackgedeelte schoon te houden.
- Gebruik het **waarderingssysteem** om andere klanten sociaal bewijs te bieden.

### Wijzigingslog
| Datum | Versie | Opmerking |
| :--- | :--- | :--- |
| 23.04.2026 | 4.27.2 | Engelse vertaling toegevoegd. |
| 19.03.2026 | 4.21.2 | Documentatie voor Beoordelingen (Instellingen) aangemaakt op basis van een schermafbeelding van het paneel en code-analyse. |
