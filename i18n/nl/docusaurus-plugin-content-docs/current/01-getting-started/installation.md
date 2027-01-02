---
id: installation
title: "Installatie & aan de slag"
sidebar_label: "Installatie"
sidebar_position: 2
slug: /getting-started/installation
---

![Versie](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Documentatie](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Bijgewerkt](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

MHM Rentiva is een professionele plugin die je WordPress-site omtovert tot een krachtig platform voor voertuigverhuur. Deze handleiding leidt je door de installatie van de plugin vanaf nul en de eerste configuratiestappen.

:::tip Instructievideo
Klik op het videovak hieronder om een stapsgewijze uitleg van de installatie te bekijken.
<div className="video-placeholder" style={{ border: '2px dashed #0f766e', padding: '40px', textAlign: 'center', borderRadius: '8px', background: '#f0fdfa', marginBottom: '20px' }}>
  <p><strong>🎥 Instructievideo binnenkort beschikbaar</strong></p>
  <small>Zodra de video op ons officiële YouTube-kanaal is gepubliceerd, is hij hier te bekijken.</small>
</div>
:::

---

## 1. Systeemvereisten

Voor een stabiele werking moeten je server en je WordPress-installatie aan de volgende minimale vereisten voldoen:

| Vereiste | Minimale versie | Opmerkingen |
| :-- | :-- | :-- |
| **WordPress** | 7.0+ | Getest tot en met WordPress 7.2. De nieuwste stabiele release wordt aanbevolen. |
| **PHP** | 8.2+ | Vereist voor veiligheid en prestaties. |
| **WooCommerce** | Actief, actuele release | **Vereist** voor alle betaalprocessen aan de frontend. Zonder WooCommerce wordt de plugin niet geactiveerd. |
| **MHM Rentiva Pro** (optioneel) | MHM Rentiva 6.7.0+ | Pro 6.9.0 heeft MHM Rentiva 6.7.0 of nieuwer nodig; met een oudere MHM Rentiva schakelt Pro zichzelf uit en toont het een beheermelding. |
| **SSL-certificaat** | HTTPS | Vereist om betaalgateways (Stripe, iyzico, enz.) te laten werken. |
| **Permalinkstructuur** | Berichtnaam | `%postname%` wordt aanbevolen voor SEO en routing. |

---

## 2. Stapsgewijze installatie

MHM Rentiva is gepubliceerd in de [WordPress.org plugin-directory](https://wordpress.org/plugins/mhm-rentiva/), dus de gebruikelijke route is de route die WordPress zelf biedt. De andere twee methoden zijn bedoeld om een **specifieke build** te installeren in plaats van de actuele release.

### Methode A: Vanuit de WordPress.org-directory (aanbevolen)
1. Ga in je WordPress-dashboard naar **Plugins > Nieuwe toevoegen**.
2. Zoek naar **MHM Rentiva**.
3. Klik op **Nu installeren** en klik, zodra het proces is voltooid, op **Activeren**.

Vanaf dat moment houdt WordPress de plugin up-to-date op dezelfde manier als elke andere plugin uit de directory — je hoeft niets meer handmatig te downloaden.

---

![Zoekresultaten van Plugins > Nieuwe toevoegen met MHM Rentiva in de lijst](/img/docs/screens/plugin-search.webp)

*Schermafbeelding van de zoekresultaten van Plugins > Nieuwe toevoegen met MHM Rentiva in de lijst*

---

### Methode B: Een ZIP-bestand uploaden
Gebruik deze methode als je een bepaalde build nodig hebt — bijvoorbeeld een versie van de [GitHub-releasepagina](https://github.com/MaxHandMade/mhm-rentiva/releases) — in plaats van de versie die nu in de directory staat.

1. Ga naar **Plugins > Nieuwe toevoegen** en klik op de knop **Plugin uploaden**.
2. Kies het ZIP-bestand en klik op **Nu installeren**.
3. Klik, zodra het proces is voltooid, op **Plugin activeren**.

---

![Pluginscherm na het activeren van MHM Rentiva](/img/docs/screens/plugin-activated.webp)

*Het scherm met de knop "Plugin activeren" na een geslaagde upload*

---

### Methode C: Via FTP/SFTP
1. Pak het ZIP-bestand van de plugin uit in een map op je computer.
2. Maak verbinding met je server via een FTP-client (zoals FileZilla).
3. Upload de uitgepakte map naar de map `/wp-content/plugins/`.
4. Activeer de plugin vanuit je WordPress-dashboard.

---

## 3. Automatische acties na de installatie

Wanneer de plugin wordt geactiveerd, worden de volgende acties automatisch op de achtergrond uitgevoerd:

1. **Databasetabellen:** Functionele tabellen zoals `payment_log`, `sessions` en `transfer_routes` worden aangemaakt.
2. **CPT-registratie:** De custom post types `mhmrentiva_vehicle`, `mhmrentiva_booking` en `mhmrentiva_addon` en de bijbehorende taxonomieën worden geregistreerd.
3. **Klantrol:** Er wordt een aangepaste gebruikersrol met de naam `mhmrentiva_customer` toegevoegd.
4. **Rewrite rules:** Permalinks voor voertuigpagina's worden automatisch vernieuwd.

---

## 4. Eerste Setup wizard

Wanneer je de plugin voor het eerst activeert, stuurt het systeem je automatisch door naar de **Setup wizard**. Deze wizard:
- Controleert je server (PHP, WordPress, WooCommerce, HTTPS, WP-Cron, e-mailbezorging).
- Maakt automatisch de vereiste pagina's aan (boekingsformulier, zoeken, zoekresultaten, voertuigdetails, voertuigenlijst, contactformulier).
- Stelt de afzendergegevens voor e-mails en de basisstandaarden voor weergave en huurdagen in.

:::info Handmatig openen
Als de wizard niet automatisch opent, kun je hem handmatig starten via **MHM Rentiva > Setup wizard** in het WordPress-beheermenu.
:::

**Talen:** MHM Rentiva wordt volledig vertaald geleverd in het Turks, Duits, Spaans, Frans, Italiaans, Braziliaans Portugees, Nederlands, Pools en Russisch (interface, meldingen en e-mails). De plugin volgt de **Taal van site** die is ingesteld onder **Instellingen > Algemeen** in WordPress; elke andere taal kan worden vertaald.

---

## Technische details (voor ontwikkelaars)

Tijdens de activering gebruikt de plugin `register_activation_hook` om de functie `mhmrentiva_single_site_activation()` aan te roepen. Die functie houdt het databaseschema up-to-date via de klasse `DatabaseMigrator`.

Als `WP_DEBUG` tijdens de ontwikkeling is ingeschakeld, verschijnen installatiefouten in de PHP-logs of in de foutmeldingsvakken bovenaan het scherm.

---

## Bijwerken

WordPress werkt MHM Rentiva bij zoals elke plugin uit de directory. Gebruik je ook **MHM Rentiva Pro**, werk dan eerst MHM Rentiva (Lite) bij en daarna Pro.

:::info Bijwerken naar 6.10.0
Gebruik je MHM Rentiva Pro, werk dan **eerst Pro bij naar 6.10.0** en daarna MHM Rentiva. Kom je van 6.7.x of nieuwer, dan voert MHM Rentiva zelf geen databasestap uit; Pro voert er twee uit en behoudt je gegevens. Leeg daarna je paginacache. Op een bestaande site blijft **Boeken op één pagina** uit en blijven je betalingstermijnen zoals ze zijn.
:::

:::info Gewijzigd in 6.4.0
MHM Rentiva vereist nu WordPress 7.0 of nieuwer (dat was 6.7). **Leeg na het bijwerken je paginacache** (van je host, LiteSpeed Cache, WP Rocket enzovoort): een pagina die door 6.3.x in de cache is gezet, behoudt de oude markup van het boekingsformulier en de kalender, en de nieuwe scripts werken daar niet op. De eigen kortlevende cache van MHM Rentiva vernieuwt zichzelf.
:::

:::info Bijwerken naar 6.7.1
MHM Rentiva vereist nu PHP 8.2 of nieuwer (dat was 8.1). Op een server met PHP 8.1 toont WordPress de update wel, maar installeert hij hem niet, en houdt de site zijn huidige versie; vraag je host om over te stappen op een nieuwere PHP-versie (8.3 is een goede keuze). Kom je van 6.7.0, dan wordt er geen databasestap uitgevoerd en werkt Pro 6.9.0 zonder meer met deze versie. Kom je van 6.6.x of ouder, dan geldt ook de opmerking voor 6.7.0 hieronder.
:::

:::info Bijwerken naar 6.7.0
Deze update voert één databasestap uit: je seizoens- en weekendinstellingen worden verplaatst naar de nieuwe [prijskalender](../03-features-usage/pricing-calendar.md). Gebruik je MHM Rentiva Pro, werk dan eerst MHM Rentiva bij naar 6.7.0 of nieuwer en daarna Pro naar 6.9.0: Pro 6.9.0 vereist MHM Rentiva 6.7.0 of nieuwer en schakelt naast een oudere MHM Rentiva zijn functies uit en toont een beheermelding.
:::

:::info Bijwerken naar 6.6.1
Bij deze update wordt geen databasestap uitgevoerd. Gebruik je MHM Rentiva Pro, werk Pro dan ook bij naar 6.8.1: Pro 6.8.1 heeft MHM Rentiva 6.6.0 of nieuwer nodig, en de twee zijn bedoeld om samen te worden bijgewerkt.
:::

:::info Bijwerken naar 6.6.0
Bij deze update wordt geen databasestap uitgevoerd. Gebruik je MHM Rentiva Pro, werk dan eerst MHM Rentiva bij naar 6.6.0 en daarna Pro naar 6.8.0: Pro 6.8.0 vereist MHM Rentiva 6.6.0 of nieuwer en schakelt naast een oudere MHM Rentiva zijn functies uit en toont een beheermelding. Elke nieuwe instelling begint leeg of uitgeschakeld, zodat je site zich gedraagt zoals voorheen totdat je hem inschakelt.
:::

:::info Bijwerken naar 6.5.2
Bij deze update wordt geen databasestap uitgevoerd. Gebruik je MHM Rentiva Pro, werk dan eerst MHM Rentiva bij naar 6.5.2 en daarna Pro naar 6.7.2: Pro 6.7.2 vereist MHM Rentiva 6.5.2 of nieuwer en schakelt naast een oudere MHM Rentiva zijn functies uit en toont een beheermelding. Werk beide op dezelfde dag bij: de eigen e-mails van Pro tonen placeholderwaarden pas vanaf Pro 6.7.2 als tekst.
:::

:::info Bijwerken naar 6.5.1
Bij deze update wordt geen databasestap uitgevoerd. Gebruik je MHM Rentiva Pro, werk dan eerst MHM Rentiva bij naar 6.5.1 en daarna Pro naar 6.7.1: Pro 6.7.1 vereist MHM Rentiva 6.5.1 of nieuwer en schakelt naast een oudere MHM Rentiva zijn functies uit en toont een beheermelding.
:::

:::info Bijwerken naar 6.5.0
Bij deze update wordt geen databasestap uitgevoerd. **Leeg daarna je paginacache**, zodat pagina's die door 6.4.x in de cache zijn gezet de nieuwe markup van de boekingskaart en Mijn account overnemen. Gebruik je MHM Rentiva Pro, werk Pro dan na Lite 6.5.0 bij naar 6.7.0: Pro 6.7.0 vereist MHM Rentiva 6.5.0 of nieuwer en schakelt naast een oudere Lite zijn functies uit en toont de melding "MHM Rentiva Pro vereist MHM Rentiva 6.5.0 of nieuwer. Versie X is actief, dus Pro-functies zijn uitgeschakeld totdat MHM Rentiva is bijgewerkt." Pro 6.6.0 blijft met Lite 6.5.0 werken totdat je hem bijwerkt.
:::

---

### Samenvatting van deze sectie
- **WordPress 7.0+**, **PHP 8.2+** en **WooCommerce** zijn vereist.
- De **Setup wizard** moet na de installatie worden doorlopen.
- Databasetabellen worden bij activering automatisch aangemaakt.

### Wijzigingslog
| Datum | Versie | Opmerking |
| :--- | :--- | :--- |
| 02.01.2027 | 6.10.0 | Opmerking over het bijwerken naar 6.10.0; Nederlands, Pools en Russisch toegevoegd aan de meegeleverde talen. |
| 24.12.2026 | 6.7.1 | Minimale PHP-versie verhoogd naar 8.2; updateopmerkingen voor 6.7.1 en 6.7.0; MHM Rentiva Pro 6.9.0 heeft MHM Rentiva 6.7.0 of nieuwer nodig. |
| 15.12.2026 | 6.6.1 | Updateopmerking voor 6.6.1; MHM Rentiva Pro 6.8.1 heeft MHM Rentiva 6.6.0 of nieuwer nodig en is bedoeld om samen daarmee te worden bijgewerkt. |
| 14.12.2026 | 6.6.0 | Getest tot en met WordPress 7.2; updateopmerking voor 6.6.0; MHM Rentiva Pro 6.8.0 heeft MHM Rentiva 6.6.0 of nieuwer nodig. |
| 03.12.2026 | 6.5.2 | Updateopmerking voor 6.5.2; Pro 6.7.2 heeft MHM Rentiva 6.5.2 of nieuwer nodig. |
| 02.12.2026 | 6.5.1 | Updateopmerking voor 6.5.1; Pro 6.7.1 heeft MHM Rentiva 6.5.1 of nieuwer nodig. |
| 18.11.2026 | 6.4.0 | Minimale WordPress-versie verhoogd naar 7.0; Pro-vereiste en updateopmerkingen (paginacache) toegevoegd; beschrijving van de wizard bijgewerkt. |
| 01.12.2026 | 6.5.0 | Updateopmerkingen voor 6.5.0 en de vereiste voor Pro 6.7.0; meegeleverde talen. |
| 23.08.2026 | 6.0.7 | De installatie begint nu bij de WordPress.org-directory; identifiers na activering bijgewerkt voor de hernoemingen in 6.0.0. |
| 23.04.2026 | 4.27.2 | Documentatie gesynchroniseerd met de actuele pluginrelease. |
| 18.03.2026 | 4.21.2 | Ontwerpherziening en uitgebreide inhoud. |
| 26.02.2026 | 4.21.0 | Eerste versie aangemaakt. |
