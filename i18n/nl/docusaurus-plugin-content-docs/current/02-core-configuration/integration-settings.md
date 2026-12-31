---
id: integration-settings
title: "Integratie-instellingen (REST API)"
sidebar_label: "Integratie-instellingen"
sidebar_position: 13
slug: /core-configuration/integration-settings
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

Het tabblad Integratie-instellingen is het onderdeel waar je de REST API-infrastructuur beheert waarmee MHM Rentiva communiceert met externe applicaties (mobiele apps, websites van derden, enz.). Je opent het via **MHM Rentiva > Instellingen > Integratie-instellingen**.

---

## ⚡ REST API-configuratie

Essentiële API-parameters voor het behoud van systeemprestaties en beveiliging:

### 1. Rate limiting
- **API-rate limiting:** Beperkt de frequentie van verzoeken om kwaadwillend gebruik te voorkomen.
- **Limiet voor geauthenticeerde verzoeken:** Maximaal aantal verzoeken per minuut voor geauthenticeerde gebruikers (bijv. 60).
- **Openbare aanvraaglimiet:** Maximaal aantal verzoeken per minuut voor anonieme bezoekers (bijv. 10).

### 2. Tokeninstellingen
- **Geldigheidsduur token (uren):** De geldigheidsperiode van uitgegeven API-sleutels (bijv. 24 uur).
- **Token vernieuwen:** Hiermee kunnen oude tokens worden vervangen door nieuwe, zodat de sessie behouden blijft.

### 3. Beveiligingsinstellingen
- **HTTPS vereisen:** Dwingt SSL-versleuteling af voor alle API-communicatie.
- **User-Agent-filter:** Blokkeert bots en scrapingtools zoals `curl` en `wget`.
- **IP-whitelist:** Beperkt de toegang tot uitsluitend specifieke IP-adressen (door komma's gescheiden lijst).

### 4. API-caching
- Slaat API-antwoorden gedurende een ingestelde periode (in seconden) op om de databasebelasting te verminderen.

---

## 🔑 Beveiligde API-toegangstokens

Maak hier aangepaste toegangssleutels aan zodat externe applicaties toegang krijgen tot je gegevens:

- **Client-ID:** Een naam die aangeeft voor welke applicatie de sleutel bedoeld is (bijv. "Android-app").
- **Rechtenniveau:**
    - **READ:** Kan alleen gegevens weergeven.
    - **WRITE:** Kan boekingen aanmaken of bijwerken.
    - **ADMIN:** Volledige toegang.

---

### 🖼️ AFBEELDING: API-BEHEERPANEEL
*(Instellingen > tabblad Integratie-instellingen, gedeelte voor rate limiting en beheer van API-sleutels)*

---

## 📚 Endpoint-referentie voor ontwikkelaars

Dit gedeelte toont alle API-endpoints die de plugin aanbiedt. Voor elk endpoint wordt de volgende informatie gegeven:

- **Methode:** GET, POST, enz.
- **Endpoint:** API-adres (bijv. `mhm-rentiva/v1/vehicles`).
- **Namespace:** Standaard `mhm-rentiva/v1`.

:::note Geavanceerde diagnose
Schakel tijdens de ontwikkeling "Foutregistratie" in om API-fouten gedetailleerd te volgen. Houd dit om veiligheidsredenen uitgeschakeld op live sites.
:::

---

### Samenvatting van dit gedeelte
- Gebruik **API-beveiliging** om je gegevens te beschermen tegen ongeautoriseerde externe toegang.
- Gebruik **Toegangstokens** om je eigen mobiele applicaties met de plugin te verbinden.
- Gebruik de **Endpointlijst** als kant-en-klare technische referentie voor je ontwikkelaars.

### Wijzigingslogboek
| Datum | Versie | Opmerking |
| :--- | :--- | :--- |
| 23.04.2026 | 4.27.2 | Engelse vertaling toegevoegd. |
| 19.03.2026 | 4.21.2 | Documentatie van Integratie-instellingen (REST API) aangemaakt met volledige details over beveiliging en sleutelbeheer. |
