---
id: onboarding
title: "Anbieter-Onboarding"
sidebar_label: "Onboarding"
sidebar_position: 2
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Pro-Funktion
Diese Seite dokumentiert eine Funktion des Add-ons **MHM Rentiva Pro**. Sie ist nicht Teil der kostenlosen
Lite-Edition auf WordPress.org und erfordert, dass Pro zusätzlich zu Lite installiert ist und eine gültige Lizenz vorliegt.
Siehe [Editionen – Lite vs. Pro](/docs/) für die vollständige Aufteilung oder hol dir Pro unter [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Zweck
Diese Seite erklärt technisch den Onboarding-Prozess für Anbieter – vom Bewerbungsformular über die Freigabe durch den Admin und die Rollenzuweisung bis zur Datensynchronisierung.
:::

# 🚀 Onboarding-Prozess für Anbieter

Das Onboarding-Modul von MHM Rentiva nutzt einen **zweistufigen Freigabemechanismus**, um eine kontrollierte Marktplatz-Struktur zu gewährleisten.

---

## 📝 1. Bewerbungsformular & Shortcode

Anbieterbewerbungen werden über ein Formular eingereicht, das vom Shortcode `[rentiva_vendor_apply]` ausgegeben wird.

### Technische Umsetzung
- **Klasse:** `MHMRentiva\Admin\Frontend\Shortcodes\Vendor\VendorApply`
- **AJAX-Handler:** Läuft über die Methode `handle_ajax()` bei der Action `mhmrentiva_vendor_apply`.
- **Sicherheit:** Der CSRF-Schutz wird für jede Bewerbung mit `wp_create_nonce('mhmrentiva_vendor_apply_nonce')` umgesetzt.

### Pflichtfelder
| Feld | Meta-Schlüssel | Typ | Verschlüsselt |
|---|---|---|---|
| Vollständiger Name | `_vendor_full_name` | Text | Nein |
| Telefon | `_vendor_phone` | Text | Nein |
| Stadt / Region | `_vendor_city` | SelectWoo | Nein |
| **IBAN** | `_vendor_iban` | Text | **Ja (verschlüsselt)** |
| **Kontoinhaber** | `_vendor_account_holder` | Text | Nein |
| Ausweisdokument | `_vendor_doc_id` | Datei | Nein |
| Führerschein | `_vendor_doc_license` | Datei | Nein |
| Adressnachweis | `_vendor_doc_address` | Datei | Nein |

### Optionale Felder
| Feld | Meta-Schlüssel | Typ | Hinweis |
|---|---|---|---|
| Finanzamt | `_vendor_tax_office` | Text | In v4.23.1 hinzugefügt |

:::info Formularänderungen in v4.23.1
- **Servicegebiete:** Der Checkbox-Bereich wurde entfernt und durch einen Informationshinweis ersetzt.
- **Fahrzeugversicherung:** Aus dem Bewerbungsformular entfernt und in das Formular zum Einreichen von Fahrzeugen verschoben (`[rentiva_vehicle_submit]`).
- **Stadtauswahl:** Von einem Texteingabefeld (`<datalist>`) auf ein `<select>` + WooCommerce-SelectWoo-Komponente (`CityHelper::render_select()`) umgestellt.
- **Kontoinhaber:** Neues Pflichtfeld – Angaben zum Inhaber des Bankkontos.
- **Finanzamt:** Neues optionales Feld.
:::

### Anbietervereinbarung (v4.61.0)

Du kannst verlangen, dass Bewerber eine **Anbietervereinbarung** lesen und akzeptieren, bevor sie die Bewerbung absenden können.

- Aktiviere **Anbietervertrag erforderlich** unter **Einstellungen → Anbieter-Marktplatz → Anbietervereinbarung**. Das darunterliegende Feld **Vertragstext** enthält den Text, der Bewerbern angezeigt wird.
- Wenn die Option aktiviert ist, zeigt das Bewerbungsformular die Vereinbarung und eine **verpflichtende Einwilligungs-Checkbox** an – das Formular kann erst abgesendet werden, wenn sie angehakt ist. Dieselbe Anforderung wird auch **serverseitig** durchgesetzt, sodass die Sperre nicht durch Manipulation des Formulars umgangen werden kann.
- Die Zustimmung wird als Nachweis (mit **Zeitstempel**) bei der Bewerbung gespeichert und in den Bewerbungsdetails angezeigt. So hast du einen Beleg darüber, wer wann zugestimmt hat.
- **Leerer Text:** Wenn du die Vereinbarung aktivierst und den Text leer lässt, sehen Bewerber eine integrierte Vorlage mit acht Abschnitten: deine Fahrzeuge und Inserate, Buchungen, Provision und Auszahlungen, Stornierungen, Schäden, Versicherung und Haftung, personenbezogene Daten, Sperrung und Beendigung der Vereinbarung sowie Änderungen. Die Vorlage ist ein Ausgangspunkt und keine Rechtsberatung: Prüfe sie und passe sie an dein Unternehmen und das geltende Recht vor Ort an.
- **Formatierung:** Der Text unterstützt einfache Formatierungen: `# Heading`, `**bold**`, `- list item` und `---` für eine Linie. Anderes HTML wird nicht ausgegeben.

---

## 🛡️ 2. Berechtigungsprüfungen (`Eligibility`)

Bevor sich ein Benutzer bewerben kann, werden über `VendorApplicationManager::can_apply()` folgende Regeln geprüft:
1. Der Benutzer darf die Rolle `rentiva_vendor` noch nicht besitzen.
2. Es darf keine bestehende ausstehende Bewerbung geben.
3. Die Prüfung `Mode::canUseVendorMarketplace()` muss bestätigen, dass die Lizenz diese Funktion unterstützt.

---

## 🔒 3. Datenspeicherung & Sicherheit

Bewerbungen werden als `mhmrentiva_vendor_app`-CPT-Einträge gespeichert.

### Verschlüsselung von IBAN und Dokumenten
IBANs und Ausweisdokumente werden niemals im Klartext in die Datenbank geschrieben; sie werden verschlüsselt und an ihren Datensatz gebunden, und Dokumente werden in einem privaten Speicher abgelegt. Du kannst sie mit einem eigenen Schlüssel schützen. Siehe [Sicherheit & Datenschutz](/docs/vendor/security-privacy).

---

## ⚙️ 4. Freigabe durch den Admin & Rollenzuweisung

### Freigabeablauf (`Approve`)
Wenn im Admin-Bereich auf „Freigeben“ geklickt wird, führt `VendorOnboardingController::approve()` nacheinander Folgendes aus:
1. **Rollen-Upgrade:** Dem Benutzer wird die Rolle `rentiva_vendor` zugewiesen.
2. **Meta-Synchronisierung:** Die Daten aus dem Bewerbungs-Post (`_vendor_*`) werden in die User-Meta-Tabellen (`_mhmrentiva_vendor_*`) kopiert. Ab v4.23.1 werden auch die Felder `_vendor_account_holder` und `_vendor_tax_office` synchronisiert.
3. **Protokollierung:** Das Freigabedatum und die ID des freigebenden Admins werden gespeichert.
4. **Benachrichtigung:** Der Hook `mhmrentiva_vendor_approved` wird ausgelöst.

### Ablehnungsablauf (`Reject`)
Wenn der Admin eine Bewerbung ablehnt:
1. Der Status der Bewerbung wird auf `trash` gesetzt.
2. Der Ablehnungsgrund wird in `_vendor_rejection_note` gespeichert.
3. Der Hook `mhmrentiva_vendor_rejected` wird ausgelöst.

---

## 📧 5. E-Mail-Benachrichtigungen

Alle Statusänderungen im Lebenszyklus eines Anbieters werden von der Klasse `VendorNotifications` verarbeitet:
- **Bewerbung eingegangen:** Der Bewerber wird informiert, dass seine Bewerbung geprüft wird.
- **Freigegeben:** Eine Willkommensnachricht und Zugangsdaten zum Dashboard werden versendet.
- **Abgelehnt:** Eine informative E-Mail mit dem Ablehnungsgrund wird versendet.

---

## 🚗 6. Einreichen von Fahrzeugen (v4.23.0)

Nachdem ein Anbieter freigegeben wurde, kann er über das Formular `[rentiva_vehicle_submit]` Fahrzeuge hinzufügen. In v4.23.0 hinzugefügte Funktionen:

### Nach Stadt gefilterte Auswahl von Standorten/Routen
Transfer-Standorte und -Routen werden anhand des Meta-Werts `_vendor_city` des Anbieters gefiltert. Für die Abfrage nach Stadt wird `LocationProvider::get_by_city()` verwendet.

### Preise pro Route
Anbieter können für jede Route einen eigenen Preis festlegen. Der vom Admin definierte Bereich `min_price` / `max_price` wird erzwungen. Meta-Schlüssel: `_mhmrentiva_transfer_route_prices` (JSON).

### Kapazitätsfelder
- **Passagierkapazität:** Maximale Anzahl an Passagieren.
- **Gepäcklimits:** Kapazitäten für großes und kleines Gepäck.

### Upload des Fahrzeugscheins
Anbieter können den Fahrzeugschein über das Formular hochladen. Dieses Dokument wird vom Admin zur Verifizierung geprüft.

### Upload des Versicherungsnachweises (v4.23.1)
Zusätzlich zum Fahrzeugschein kann ein Versicherungsnachweis hochgeladen werden. Meta-Schlüssel: `_mhmrentiva_vehicle_insurance_doc`. Dieses Feld wurde aus dem Bewerbungsformular in das Formular zum Einreichen von Fahrzeugen verschoben – so ist ein eigener Versicherungsnachweis pro Fahrzeug möglich.

### Sperre für kostenpflichtige Inserate (v4.24.1)

Wenn das System für kostenpflichtige Inserate vom Admin aktiviert ist, wird das Fahrzeug beim Absenden des Formulars als **Entwurf** gespeichert und der Anbieter auf die WooCommerce-Zahlungsseite weitergeleitet. Sobald die Zahlung abgeschlossen ist, wechselt das Fahrzeug automatisch in den Status „Ausstehende Überprüfung“. Details findest du unter [System für kostenpflichtige Inserate](/docs/vendor/vendor-management#-paid-listing-system-v4241).

### Bearbeitung & erneute Prüfung
Wenn ein Anbieter ein kritisches Feld ändert (Marke, Modell, Kennzeichen usw.), wird das Fahrzeug automatisch erneut zur Prüfung eingereiht (`VendorVehicleReviewManager`). Kleinere Änderungen (Preis, Beschreibung) werden sofort veröffentlicht.

### Anbieter-Badge
Fahrzeuge von Anbietern werden auf den Fahrzeugkarten mit einem Anbieter-Badge gekennzeichnet.

---

### Was der Bewerber sieht (6.7.0)
Das Formular (**Persönliche Informationen**, **Finanzinformationen**, **Über dich**, **Erforderliche Dokumente** und, falls aktiviert, **Anbietervereinbarung**) befindet sich auch im Tab **Anbieter werden** unter „Mein Konto“. **Steuernummer** (10 oder 11 Ziffern) und **Finanzamt** sind optional; die **Kurzbiografie** wird im öffentlichen Profil angezeigt. Die IBAN wird beim Absenden des Formulars geprüft. Nach dem Absenden sieht der Bewerber *Deine Bewerbung wird geprüft.* und erhält das Ergebnis per E-Mail. Ein gesperrter Anbieter sieht *Dein Anbieterkonto ist gesperrt.* Ein freigegebener Anbieter sieht *Du bist auf dieser Website bereits Anbieter.* mit einem Button **Zum Anbieterbereich**. Ein Konto, dessen Anbieterstatus du aufgehoben und gesperrt hast, sieht *Mit diesem Konto ist keine Bewerbung als Anbieter möglich.* mit **Fahrzeuge durchsuchen** und **Der Website-Verwaltung schreiben**.

### Das Inseratsformular im Anbieterbereich (6.7.0)
**+ Neues Inserat** im Anbieterbereich öffnet das Fahrzeugformular innerhalb des Bereichs. Die Stadt ist die aus **Mein Profil** und kann nicht geändert werden; der Abholort wird bei reinen Transfer-Fahrzeugen nicht abgefragt; Farbe und Kilometerstand sind optional; der Hubraum wird bei Elektrofahrzeugen nicht abgefragt. Fotos sammeln sich an, während der Anbieter sie hinzufügt (das erste ist das Hauptfoto, jedes kann entfernt werden, ein Zähler zeigt, wie viele vom Minimum und Maximum genutzt sind). Fahrzeugschein und Versicherungsnachweis siehst nur du. Bei einer Inseratsgebühr wird der Anbieter nach dem Absenden zur Zahlungsseite weitergeleitet; andernfalls geht das Inserat in die Prüfung und bleibt nach der Freigabe für die Inseratsdauer online.

## Zusammenfassung des Abschnitts
- Der Onboarding-Prozess basiert vollständig auf AJAX und erfordert kein Neuladen der Seite.
- Sensible Finanzdaten (IBAN) und Ausweisdokumente werden verschlüsselt gespeichert.
- Rollen- und Meta-Synchronisierung laufen als atomare Operation.
- Das Bewerbungsformular unterstützt 3 Dokument-Uploads (Ausweis, Führerschein, Adressnachweis). Der Versicherungsnachweis wurde in v4.23.1 in das Formular zum Einreichen von Fahrzeugen verschoben.
- Das Formular zum Einreichen von Fahrzeugen umfasst eine nach Stadt gefilterte Auswahl von Standorten/Routen, Preise pro Route und den Upload des Versicherungsnachweises.
- Die Stadtauswahl nutzt in allen Formularen die SelectWoo-Komponente (v4.23.1).
- Wenn die Funktion für kostenpflichtige Inserate aktiviert ist, leitet das Absenden des Fahrzeugformulars auf die WC-Zahlungsseite weiter (v4.24.1).

## Änderungsprotokoll
| Datum | Version | Hinweis |
|---|---|---|
| 01.12.2026 | Pro 6.7.0 | Bewerbungsstatus, das Inseratsformular im Anbieterbereich und die Verschlüsselung von IBANs und Dokumenten aktualisiert. |
| 18.11.2026 | Pro 6.5.0 | Integrierte Vertragsvorlage bei leerem Text und die einfache Formatierung dokumentiert. |
| 29.06.2026 | 4.61.0 | Sperre durch Anbietervereinbarung dokumentiert: verpflichtende Einwilligungs-Checkbox im Bewerbungsformular, serverseitige Durchsetzung und Zustimmungsnachweis mit Zeitstempel bei der Bewerbung. |
| 23.04.2026 | 4.27.2 | Englische Übersetzung hinzugefügt. |
| 01.04.2026 | 4.24.1 | Sperre für kostenpflichtige Inserate: Ablauf Fahrzeug einreichen → Entwurf → WC-Zahlung → ausstehende Überprüfung hinzugefügt. |
| 28.03.2026 | 4.23.1 | Bewerbungsformular: Servicegebiete und Fahrzeugversicherung entfernt. Kontoinhaber (Pflichtfeld) und Finanzamt (optional) hinzugefügt. Stadtauswahl auf SelectWoo umgestellt. Versicherungsnachweis in das Formular zum Einreichen von Fahrzeugen verschoben. Meta-Synchronisierung aktualisiert. |
| 27.03.2026 | 4.23.0 | Dokument-Uploads (4 Arten), Prozess zum Einreichen von Fahrzeugen, nach Stadt gefilterte Routenauswahl, Routenpreise, Kapazitätsfelder und Mechanismus zur erneuten Prüfung hinzugefügt. |
| 19.03.2026 | 4.21.2 | Seite mit Details zur HMAC-Verschlüsselung und Meta-Synchronisierung aktualisiert. |
