---
id: security-privacy
title: "Sicherheits- und Datenschutzarchitektur für Anbieter"
sidebar_label: "Sicherheit & Datenschutz"
sidebar_position: 30
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Pro-Funktion
Diese Seite beschreibt eine Funktion des Add-ons **MHM Rentiva Pro**. Sie ist nicht Teil der kostenlosen
Lite-Edition auf WordPress.org und erfordert Pro, installiert neben Lite, sowie eine gültige Lizenz.
Siehe [Editionen – Lite vs. Pro](/docs/) für die vollständige Aufteilung oder hol dir Pro unter [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Zweck
MHM Rentiva nutzt eine mehrschichtige Sicherheitsarchitektur (Defense-in-Depth), um die Finanzdaten und persönlichen Informationen der Anbieter zu schützen. Diese Seite erklärt Verschlüsselungsmethoden, Datenisolierung und Mechanismen des Audit-Trails.
:::

# 🛡️ Sicherheits- und Datenschutzebenen

Anbieterdaten werden durch vier Hauptebenen geschützt, von der Datenbankebene bis zur Anwendungsoberfläche.

---

## 🔒 1. Verschlüsselung von Finanzdaten (IBAN und Dokumente)

Die IBANs und Ausweisdokumente der Anbieter werden niemals im Klartext gespeichert.

- **Verschlüsselungsverfahren:** moderne authentifizierte Verschlüsselung (XChaCha20-Poly1305). Ein Wert ist an seinen Inhaber und sein Feld gebunden, sodass er nicht in einen anderen Datensatz kopiert und dort noch entschlüsselt werden kann. IBANs, die MHM Rentiva vor 6.3.0 gespeichert hat, wurden beim Update umgewandelt; eine IBAN, die nicht umgewandelt werden konnte, wird in einem Hinweis aufgeführt, und der Anbieter gibt sie unter **Mein Profil** erneut ein (du genehmigst sie).
- **Schlüssel:** standardmäßig aus den WordPress-Schlüsseln (Salts) abgeleitet. Du kannst einen eigenen Schlüssel hinzufügen: Definiere `MHM_RENTIVA_SENSITIVE_KEY` in `wp-config.php` (ein base64-kodierter 32-Byte-Wert). Solange keiner gesetzt ist, zeigt die Seite „Anbieterverwaltung“ einen Hinweis mit einer fertigen Zeile an. Füge sie einmalig oberhalb von „That's all, stop editing!“ ein und ändere bei derselben Bearbeitung nicht die WordPress-Schlüssel. **Verstanden, nicht mehr anzeigen** blendet den Hinweis für dich aus, wenn deine Salts in `wp-config.php` liegen; die Empfehlung bleibt unter **Werkzeuge > Website-Zustand** erhalten.
- **Behalte die Zeile.** Mit dem Schlüssel gespeicherte Daten können ohne ihn nicht gelesen werden. Fehlt der Schlüssel oder ist er anders, siehst du einen Fehlerhinweis, und IBANs und Dokumente können nicht gelesen werden; das Wiederherstellen des vorherigen Werts behebt das Problem, das Definieren eines neuen Schlüssels stellt nichts wieder her. Verschiebe die Zeile zusammen mit den WordPress-Schlüsseln, wenn du die Website umziehst.
- **Das Anzeigen wird protokolliert.** Die IBAN ist überall maskiert; **Anzeigen** auf der Seite des Anbieters oder im Genehmigungsfenster macht sie sichtbar, und jedes Anzeigen, jedes Öffnen eines Dokuments, jede IBAN-Entscheidung, jede Auszahlungsentscheidung und jede Provisionsänderung wird mit dem Administrator und dem Zeitpunkt in ein Audit-Log geschrieben.
- **Dokumente** werden in einem privaten Speicher abgelegt, nicht in der öffentlichen Mediathek.

:::warning Schlüssel
Wenn du dich nur auf die WordPress-Schlüssel verlässt, macht eine Änderung in `wp-config.php` vorhandene IBANs und Dokumente unlesbar. Sichere die Schlüssel oder definiere `MHM_RENTIVA_SENSITIVE_KEY`.
:::

---

## 🚦 2. Genehmigung von Änderungen an hochkritischen Feldern

Ein Anbieter kann die IBAN nicht selbst ändern; es gilt ein **Genehmigungsprozess durch den Administrator**.

### Ablauf einer IBAN-Änderung
1. **Anfrage:** Im Anbieterbereich (**Mein Profil > Auszahlungskonto**) gibt der Anbieter die neue IBAN ein und fordert einen Code an.
2. **Code:** Ein 6-stelliger Code wird an die E-Mail-Adresse des Kontos gesendet (15 Minuten gültig, einmal verwendbar). Der Anbieter gibt ihn ein, um die Anfrage abzusenden. Wurde die E-Mail-Adresse des Kontos in den letzten 72 Stunden geändert, wird keine Anfrage angenommen.
3. **Wartezeit:** Die neue IBAN wird verschlüsselt als ausstehende Anfrage gespeichert; Auszahlungen gehen weiterhin an die hinterlegte IBAN. Du und der Anbieter erhaltet eine E-Mail.
4. **Entscheidung:** Unter **Anbieterverwaltung > IBAN-Anfragen** genehmigst oder lehnst du sie ab. Der Anbieter erhält das Ergebnis per E-Mail.

**IBAN zurücksetzen** auf der Seite des Anbieters entfernt die IBAN (der Anbieter erhält eine E-Mail), und der Anbieter gibt auf demselben Weg eine neue ein. Bei einem gekündigten Konto gibst du die Bankdaten selbst ein.

## 📁 3. Daten- und Medienisolierung

Anbieter können nicht auf die Daten oder Mediendateien anderer Benutzer zugreifen.

- **Medienisolierung:** Der Filter `ajax_query_attachments_args` beschränkt Anbieter darauf, nur die Bilder zu sehen, die sie selbst hochgeladen haben.
- **Dashboard-Isolierung:** Die Klasse `VendorOwnershipEnforcer` fügt allen Datenbankabfragen automatisch einen `post_author`-Filter hinzu und verhindert so unbefugten Zugriff.

---

## 📝 4. Audit-Trail

Alle kritischen Sicherheitsereignisse werden über `AdvancedLogger` protokolliert.

| Ereignis | Inhalt | Stufe |
|---|---|---|
| IBAN-Änderung | „Anbieter #X hat eine IBAN-Änderung angefordert.“ | `INFO` |
| Anmeldeversuch | Fehlgeschlagene Anmeldeversuche im Anbieter-Dashboard. | `WARNING` |
| Auszahlungsgenehmigung | „Admin #Y hat eine Auszahlung für Anbieter #X genehmigt.“ | `CRITICAL` |

Protokolle können im Bereich **System-Logs** des Admin-Bereichs überwacht werden und werden basierend auf der Einstellung `mhmrentiva_log_retention_days` automatisch gelöscht.

---

## 🧾 5a. Anbieterangaben auf Buchungsdokumenten

Seit MHM Rentiva Pro 6.8.0. Ein Buchungsdokument, das einem Mieter übergeben wird (Mietvertrag, Übergabe- und Rückgabeprotokolle), druckt für das Fahrzeug eines Anbieters eine Zeile **Fahrzeugeigentümer**. Nur diese Angaben des Anbieterprofils gelangen hinein, und nur als einfacher Text, je eine Zeile, höchstens 120 Zeichen:

- der Name des Kontoinhabers (der Anzeigename, falls es keinen gibt) und die Stadt;
- das Finanzamt und eine **10-stellige** Steuernummer. Eine 11-stellige Nummer ist eine persönliche Ausweisnummer und wird nie gedruckt.

IBAN, E-Mail-Adresse, Telefonnummer und hochgeladene Dokumente werden nie gedruckt. Die Angaben sind die eigene Erklärung des Anbieters und werden nicht überprüft. Sie werden beim Versiegeln in das Dokument kopiert, sodass die Kopie des Mieters, der Ausdruck und der Export personenbezogener Daten sie so tragen, wie sie damals waren, und das Dokument wird wie jedes andere unter der von dir festgelegten Aufbewahrungsfrist aufbewahrt. Die Zeile wird auch hinzugefügt, wenn die Lizenz abgelaufen ist. Siehe [Mietdokumente](../03-features-usage/rental-documents.md).

---

## ⚙️ 5. Technische Sicherheitsübersicht

| Mechanismus | Schutzart | Detail |
|---|---|---|
| **Nonce (CSRF)** | Formularsicherheit | Eindeutiges Token für jede AJAX- und Formularaktion. |
| **Capability** | Autorisierung | Zugriff außerhalb der Rolle `rentiva_vendor` wird blockiert. |
| **Maskierung** | Datenschutz | In der Oberfläche werden nur die letzten 4 Ziffern der IBAN angezeigt. |

## Zusammenfassung des Abschnitts
- IBANs und Ausweisdokumente werden verschlüsselt gespeichert, optional mit einem eigenen Schlüssel in `wp-config.php`.
- Kritische Änderungen unterliegen der Genehmigung durch den Administrator.
- Mehrschichtige Isolierung hält die Daten der Anbieter voneinander getrennt.

## Änderungsprotokoll
| Datum | Version | Hinweis |
|---|---|---|
| 13.12.2026 | Pro 6.8.0 | Auf den Buchungsdokumenten des Fahrzeugs eines Anbieters gedruckte Anbieterangaben dokumentiert. |
| 01.12.2026 | Pro 6.7.0 | Verschlüsselung, optionales `MHM_RENTIVA_SENSITIVE_KEY`, anbieterseitige IBAN-Änderung mit per E-Mail gesendetem Code und Audit-Log dokumentiert. |
| 23.04.2026 | 4.27.2 | Englische Übersetzung hinzugefügt. |
| 19.03.2026 | 4.21.2 | Details zu Datenverschlüsselung, IBAN-Genehmigungsablauf und Medienisolierung hinzugefügt. |
