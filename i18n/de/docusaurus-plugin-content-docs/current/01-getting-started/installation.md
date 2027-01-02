---
id: installation
title: "Installation & erste Schritte"
sidebar_label: "Installation"
sidebar_position: 2
slug: /getting-started/installation
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

MHM Rentiva ist ein professionelles Plugin, das deine WordPress-Website in eine leistungsstarke Plattform für die Fahrzeugvermietung verwandelt. Diese Anleitung führt dich durch die Installation des Plugins von Grund auf und durch die ersten Konfigurationsschritte.

:::tip Tutorial-Video
Klicke auf das Videofeld unten, um dir eine Schritt-für-Schritt-Anleitung zur Installation anzusehen.
<div className="video-placeholder" style={{ border: '2px dashed #0f766e', padding: '40px', textAlign: 'center', borderRadius: '8px', background: '#f0fdfa', marginBottom: '20px' }}>
  <p><strong>🎥 Tutorial-Video folgt in Kürze</strong></p>
  <small>Es wird hier verfügbar sein, sobald es auf unserem offiziellen YouTube-Kanal veröffentlicht wurde.</small>
</div>
:::

---

## 1. Systemanforderungen

Für einen stabilen Betrieb müssen dein Server und deine WordPress-Installation die folgenden Mindestanforderungen erfüllen:

| Anforderung | Mindestversion | Hinweise |
| :-- | :-- | :-- |
| **WordPress** | 7.0+ | Getestet bis WordPress 7.2. Die neueste stabile Version wird empfohlen. |
| **PHP** | 8.2+ | Erforderlich für Sicherheit und Leistung. |
| **WooCommerce** | Aktiv, aktuelle Version | **Erforderlich** für alle Zahlungsabläufe im Frontend. Ohne WooCommerce lässt sich das Plugin nicht aktivieren. |
| **MHM Rentiva Pro** (optional) | MHM Rentiva 6.7.0+ | Pro 6.9.0 benötigt MHM Rentiva 6.7.0 oder neuer; mit einer älteren MHM-Rentiva-Version deaktiviert sich Pro selbst und zeigt einen Admin-Hinweis an. |
| **SSL-Zertifikat** | HTTPS | Erforderlich, damit Zahlungs-Gateways (Stripe, iyzico usw.) funktionieren. |
| **Permalink-Struktur** | Beitragsname | `%postname%` wird für SEO und Routing empfohlen. |

---

## 2. Schritt-für-Schritt-Installation

MHM Rentiva ist im [Plugin-Verzeichnis von WordPress.org](https://wordpress.org/plugins/mhm-rentiva/) veröffentlicht, daher ist der übliche Weg der, den WordPress selbst anbietet. Die beiden anderen Methoden dienen dazu, einen **bestimmten Build** statt der aktuellen Version zu installieren.

### Methode A: Aus dem WordPress.org-Verzeichnis (empfohlen)
1. Gehe in deinem WordPress-Dashboard zu **Plugins > Neu hinzufügen**.
2. Suche nach **MHM Rentiva**.
3. Klicke auf **Jetzt installieren** und, sobald der Vorgang abgeschlossen ist, auf **Aktivieren**.

Ab jetzt hält WordPress das Plugin auf dem neuesten Stand, genauso wie jedes andere Plugin aus dem Verzeichnis – du musst nichts mehr manuell herunterladen.

---

![Suchergebnisse unter Plugins > Neu hinzufügen mit MHM Rentiva](/img/docs/screens/plugin-search.webp)

*Screenshot der Suchergebnisse unter Plugins > Neu hinzufügen, in denen MHM Rentiva aufgeführt ist*

---

### Methode B: Hochladen einer ZIP-Datei
Nutze diese Methode, wenn du einen bestimmten Build brauchst – zum Beispiel eine Version von der [GitHub-Releases-Seite](https://github.com/MaxHandMade/mhm-rentiva/releases) – und nicht die Version, die aktuell im Verzeichnis liegt.

1. Gehe zu **Plugins > Neu hinzufügen** und klicke auf die Schaltfläche **Plugin hochladen**.
2. Wähle die ZIP-Datei aus und klicke auf **Jetzt installieren**.
3. Sobald der Vorgang abgeschlossen ist, klicke auf **Plugin aktivieren**.

---

![Plugins-Seite nach der Aktivierung von MHM Rentiva](/img/docs/screens/plugin-activated.webp)

*Die Seite mit der Schaltfläche „Plugin aktivieren“ nach einem erfolgreichen Upload*

---

### Methode C: Per FTP/SFTP
1. Entpacke die ZIP-Datei des Plugins in einen Ordner auf deinem Computer.
2. Verbinde dich mit einem FTP-Client (z. B. FileZilla) mit deinem Server.
3. Lade den entpackten Ordner in das Verzeichnis `/wp-content/plugins/` hoch.
4. Aktiviere das Plugin in deinem WordPress-Dashboard.

---

## 3. Automatische Aktionen nach der Installation

Bei der Aktivierung des Plugins laufen im Hintergrund automatisch die folgenden Aktionen ab:

1. **Datenbanktabellen:** Funktionstabellen wie `payment_log`, `sessions` und `transfer_routes` werden angelegt.
2. **CPT-Registrierung:** Die benutzerdefinierten Inhaltstypen `mhmrentiva_vehicle`, `mhmrentiva_booking` und `mhmrentiva_addon` sowie die zugehörigen Taxonomien werden registriert.
3. **Kundenrolle:** Eine benutzerdefinierte Benutzerrolle namens `mhmrentiva_customer` wird hinzugefügt.
4. **Rewrite-Regeln:** Die Permalinks für Fahrzeugseiten werden automatisch aktualisiert.

---

## 4. Einrichtungsassistent

Wenn du das Plugin zum ersten Mal aktivierst, leitet dich das System automatisch zum **Einrichtungsassistenten** weiter. Dieser Assistent:
- Prüft deinen Server (PHP, WordPress, WooCommerce, HTTPS, WP-Cron, E-Mail-Zustellung).
- Erstellt automatisch die benötigten Seiten (Buchungsformular, Suche, Suchergebnisse, Fahrzeugdetails, Fahrzeugliste, Kontaktformular).
- Legt die Absenderdaten für E-Mails sowie die grundlegenden Standardwerte für Anzeige und Miettage fest.

:::info Manueller Aufruf
Falls sich der Assistent nicht automatisch öffnet, kannst du ihn im WordPress-Adminmenü manuell über **MHM Rentiva > Einrichtungsassistent** starten.
:::

**Sprachen:** MHM Rentiva wird vollständig übersetzt auf Türkisch, Deutsch, Spanisch, Französisch, Italienisch, brasilianischem Portugiesisch, Niederländisch, Polnisch und Russisch ausgeliefert (Oberfläche, Hinweise und E-Mails). Es richtet sich nach der **Sprache der Website**, die in WordPress unter **Einstellungen > Allgemein** eingestellt ist; jede andere Sprache kann übersetzt werden.

---

## Technische Details (für Entwickler)

Bei der Aktivierung verwendet das Plugin `register_activation_hook`, um die Funktion `mhmrentiva_single_site_activation()` auszulösen. Diese Funktion hält das Datenbankschema über die Klasse `DatabaseMigrator` auf dem neuesten Stand.

Wenn `WP_DEBUG` während der Entwicklung aktiviert ist, erscheinen Installationsfehler in den PHP-Logs oder in den Fehlerhinweisen oben auf der Seite.

---

## Aktualisierung

WordPress aktualisiert MHM Rentiva wie jedes Plugin aus dem Verzeichnis. Wenn du zusätzlich **MHM Rentiva Pro** nutzt, aktualisiere zuerst MHM Rentiva (Lite) und danach Pro.

:::info Aktualisierung auf 6.10.0
Wenn du MHM Rentiva Pro nutzt, aktualisiere **zuerst Pro auf 6.10.0** und danach MHM Rentiva. Kommst du von 6.7.x oder neuer, führt MHM Rentiva selbst keinen Datenbankschritt aus; Pro führt zwei aus und behält deine Daten. Leere danach deinen Seiten-Cache. Auf einer bestehenden Website bleibt **Buchung auf einer Seite** ausgeschaltet, und deine Zahlungsfristen bleiben, wie sie sind.
:::

:::info Geändert in 6.4.0
MHM Rentiva erfordert jetzt WordPress 7.0 oder neuer (bisher 6.7). **Leere nach dem Update deinen Seiten-Cache** (bei deinem Hoster, LiteSpeed Cache, WP Rocket usw.): Eine von 6.3.x zwischengespeicherte Seite behält das alte Markup von Buchungsformular und Kalender, und die neuen Skripte laufen darauf nicht. Der eigene kurzlebige Cache von MHM Rentiva aktualisiert sich von selbst.
:::

:::info Update auf 6.7.1
MHM Rentiva erfordert jetzt PHP 8.2 oder neuer (bisher 8.1). Auf einem Server mit PHP 8.1 zeigt WordPress das Update an, installiert es aber nicht, und die Website behält ihre aktuelle Version; bitte deinen Hoster, auf eine neuere PHP-Version umzustellen (8.3 ist eine gute Wahl). Beim Update von 6.7.0 läuft kein Datenbankschritt, und Pro 6.9.0 funktioniert unverändert mit dieser Version. Beim Update von 6.6.x oder älter gilt zusätzlich der Hinweis zu 6.7.0 weiter unten.
:::

:::info Update auf 6.7.0
Bei diesem Update läuft ein Datenbankschritt: Er übernimmt deine Saison- und Wochenendeinstellungen in den neuen [Preiskalender](../03-features-usage/pricing-calendar.md). Wenn du MHM Rentiva Pro nutzt, aktualisiere zuerst MHM Rentiva auf 6.7.0 oder neuer und danach Pro auf 6.9.0: Pro 6.9.0 erfordert MHM Rentiva 6.7.0 oder neuer; neben einer älteren Version schaltet es seine Funktionen ab und zeigt einen Admin-Hinweis an.
:::

:::info Update auf 6.6.1
Bei diesem Update läuft kein Datenbankschritt. Wenn du MHM Rentiva Pro nutzt, aktualisiere auch Pro auf 6.8.1: Pro 6.8.1 benötigt MHM Rentiva 6.6.0 oder neuer, und beide sollten zusammen aktualisiert werden.
:::

:::info Aktualisierung auf 6.6.0
Bei diesem Update läuft kein Datenbankschritt. Wenn du MHM Rentiva Pro nutzt, aktualisiere zuerst MHM Rentiva auf 6.6.0 und danach Pro auf 6.8.0: Pro 6.8.0 benötigt MHM Rentiva 6.6.0 oder neuer und schaltet neben einer älteren MHM-Rentiva-Version seine Funktionen ab und zeigt einen Admin-Hinweis an. Jede neue Einstellung beginnt leer oder ausgeschaltet, deine Website verhält sich also wie bisher, bis du sie einschaltest.
:::

:::info Aktualisierung auf 6.5.2
Bei diesem Update läuft kein Datenbankschritt. Wenn du MHM Rentiva Pro nutzt, aktualisiere zuerst MHM Rentiva auf 6.5.2 und danach Pro auf 6.7.2: Pro 6.7.2 benötigt MHM Rentiva 6.5.2 oder neuer und schaltet neben einer älteren MHM-Rentiva-Version seine Funktionen ab und zeigt einen Admin-Hinweis an. Aktualisiere beide am selben Tag: Die eigenen E-Mails von Pro geben Platzhalterwerte erst ab Pro 6.7.2 als Text aus.
:::

:::info Aktualisierung auf 6.5.1
Bei diesem Update läuft kein Datenbankschritt. Wenn du MHM Rentiva Pro nutzt, aktualisiere zuerst MHM Rentiva auf 6.5.1 und danach Pro auf 6.7.1: Pro 6.7.1 benötigt MHM Rentiva 6.5.1 oder neuer, schaltet seine Funktionen neben einer älteren MHM-Rentiva-Version ab und zeigt einen Hinweis im Admin-Bereich.
:::

:::info Aktualisierung auf 6.5.0
Bei diesem Update wird kein Datenbankschritt ausgeführt. **Leere danach deinen Seiten-Cache**, damit von 6.4.x zwischengespeicherte Seiten das neue Markup der Buchungskarte und von Mein Konto übernehmen. Wenn du MHM Rentiva Pro nutzt, aktualisiere Pro nach Lite 6.5.0 auf 6.7.0: Pro 6.7.0 erfordert MHM Rentiva 6.5.0 oder neuer und schaltet neben einer älteren Lite-Version seine Funktionen ab und zeigt den Hinweis „MHM Rentiva Pro requires MHM Rentiva 6.5.0 or newer. Version X is active, so Pro features are switched off until MHM Rentiva is updated.“ an. Pro 6.6.0 funktioniert mit Lite 6.5.0 weiter, bis du es aktualisierst.
:::

---

### Zusammenfassung des Abschnitts
- **WordPress 7.0+**, **PHP 8.2+** und **WooCommerce** sind erforderlich.
- Der **Einrichtungsassistent** muss nach der Installation abgeschlossen werden.
- Die Datenbanktabellen werden bei der Aktivierung automatisch angelegt.

### Änderungsprotokoll
| Datum | Version | Hinweis |
| :--- | :--- | :--- |
| 02.01.2027 | 6.10.0 | Update-Hinweis für 6.10.0; Niederländisch, Polnisch und Russisch zu den mitgelieferten Sprachen hinzugefügt. |
| 24.12.2026 | 6.7.1 | Mindestversion von PHP auf 8.2 angehoben; Update-Hinweise für 6.7.1 und 6.7.0; MHM Rentiva Pro 6.9.0 benötigt MHM Rentiva 6.7.0 oder neuer. |
| 15.12.2026 | 6.6.1 | Update-Hinweis für 6.6.1; MHM Rentiva Pro 6.8.1 benötigt MHM Rentiva 6.6.0 oder neuer und sollte zusammen damit aktualisiert werden. |
| 14.12.2026 | 6.6.0 | Getestet bis WordPress 7.2; Update-Hinweis zu 6.6.0; MHM Rentiva Pro 6.8.0 benötigt MHM Rentiva 6.6.0 oder neuer. |
| 03.12.2026 | 6.5.2 | Update-Hinweis zu 6.5.2; Pro 6.7.2 benötigt MHM Rentiva 6.5.2 oder neuer. |
| 02.12.2026 | 6.5.1 | Update-Hinweis zu 6.5.1; Pro 6.7.1 benötigt MHM Rentiva 6.5.1 oder neuer. |
| 18.11.2026 | 6.4.0 | Mindestversion von WordPress auf 7.0 angehoben; Pro-Anforderung und Update-Hinweise (Seiten-Cache) ergänzt; Beschreibung des Assistenten aktualisiert. |
| 01.12.2026 | 6.5.0 | Update-Hinweise für 6.5.0 und die Anforderung von Pro 6.7.0; mitgelieferte Sprachen. |
| 23.08.2026 | 6.0.7 | Die Installation beginnt jetzt im WordPress.org-Verzeichnis; Bezeichner nach der Aktivierung für die Umbenennungen in 6.0.0 aktualisiert. |
| 23.04.2026 | 4.27.2 | Dokumentation mit der aktuellen Plugin-Version synchronisiert. |
| 18.03.2026 | 4.21.2 | Überarbeitetes Design und erweiterte Inhalte. |
| 26.02.2026 | 4.21.0 | Erste Version erstellt. |
