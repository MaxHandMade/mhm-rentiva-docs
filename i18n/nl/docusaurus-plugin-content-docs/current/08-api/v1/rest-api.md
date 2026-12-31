---
id: rest-api-v1
title: "Overzicht REST API v1"
sidebar_label: "REST API"
sidebar_position: 10
---

![Versie](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Documentatie](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Bijgewerkt](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Doel
De MHM Rentiva v1 REST API biedt kern-endpoints voor integratie met externe systemen, ondersteuning van mobiele apps en asynchrone bewerkingen. Alle endpoints worden aangeboden onder de namespace `wp-json/mhm-rentiva/v1`.
:::

# 🌐 Structuur van REST API v1

De v1 API-laag biedt veilige en snelle toegang tot gegevens met behoud van achterwaartse compatibiliteit.

---

## 🔑 1. Authenticatie en beveiliging

Toegang tot de API-endpoints verloopt via drie verschillende methoden, afhankelijk van het type bewerking:

| Methode | Toepassing | Details |
|---|---|---|
| **Openbaar** | Locaties, beschikbaarheid | Geen authenticatie vereist voor openbaar toegankelijke gegevens. |
| **Nonce** | AJAX-/webinteracties | Verificatie van `_wpnonce` header/parameter vereist. |
| **API-sleutel** | Integraties met externe diensten | Authenticatie via `X-Rentiva-API-Key` of Bearer Token. |

---

## 🚀 2. Kern-endpoints

### A. Systeemstatus (`/health`)
- **Methode:** `GET`
- **Functie:** Controleert of de databasetabellen bestaan, de pluginversie en de licentiestatus.
- **Respons:** `{"status": "ok", "version": "4.21.2"}`

### B. Locatiediensten (`/locations`)
- **Methode:** `GET`
- **Functie:** Geeft de gedefinieerde actieve locaties voor de boekings- en transfermodules terug.
- **Parameters:** `?type=airport`, `?city=istanbul`

### C. Beschikbaarheid en prijzen (`/availability`)
- **Methode:** `POST`
- **Functie:** Controleert de beschikbaarheid voor specifieke datums en een voertuig-ID en berekent de nettoprijs via de Pricing Engine.
- **Invoer:** `vehicle_id`, `pickup_date`, `return_date`

---

## 🛡️ 3. Beveiligingslaag (AuthHelper)

`AuthHelper` wordt ingezet voor alle "schrijf"-bewerkingen (POST/PUT/DELETE):
- **Rate limiting:** Limiet op het aantal verzoeken per minuut voor elke API-sleutel.
- **HMAC-verificatie:** Garandeert de integriteit van gegevens bij webhook-callbacks.

---

## 📊 4. Respons- en foutformaat

Het systeem geeft standaard JSON-responsen terug:

```json
{
  "success": true,
  "data": { ... },
  "message": "İşlem başarılı."
}
```

Bij een fout:
```json
{
  "success": false,
  "error_code": "INVALID_PARAMS",
  "message": "Eksik parametre gönderildi."
}
```

---

## ⚛️ 5. Endpoints voor de React SPA in de beheeromgeving (v4.36.0+)

Vanaf v4.36.0 zijn alle belangrijke beheerpagina's gemigreerd naar React SPA's. Elke pagina wordt ondersteund door een eigen REST-controller. Alle endpoints vereisen de capability `manage_options`.

### Dashboard (v4.36.0)

| Methode | Endpoint | Beschrijving |
| :--- | :--- | :--- |
| `GET` | `/dashboard/stats` | KPI-kaarten: totaal aantal boekingen, omzet, actieve voertuigen, klanten |
| `GET` | `/dashboard/recent-bookings` | Gepagineerde widget met recente boekingen |
| `GET` | `/dashboard/recent-transfers` | Overzicht van aankomende transfers |

### Rapporten (v4.37.x)

| Methode | Endpoint | Beschrijving |
| :--- | :--- | :--- |
| `GET` | `/reports/overview` | Samenvattende statistieken over alle tabbladen |
| `GET` | `/reports/revenue` | Gegevens voor het omzetstaafdiagram + dagelijkse detaillijst |
| `GET` | `/reports/bookings` | Verdeling van boekingsstatussen |
| `GET` | `/reports/vehicles` | KPI's voor voertuigprestaties + topvoertuigen |
| `GET` | `/reports/customers` | Diagram van de klantlevenscyclus + samenvattende statistieken |

Alle rapport-endpoints accepteren `?start_date=YYYY-MM-DD&end_date=YYYY-MM-DD` voor filtering op datumbereik.

### Klanten (v4.39.0)

| Methode | Endpoint | Beschrijving |
| :--- | :--- | :--- |
| `GET` | `/customers` | Gepagineerde lijst — ondersteunt `?search=`, `?sort_by=`, `?sort_order=`, `?page=` |
| `GET` | `/customers/{id}` | Details van één klant (aantal boekingen, totaal besteed, eerste/laatste boeking) |
| `DELETE` | `/customers/bulk` | Bulkverwijdering — accepteert een `ids[]`-array in de body van het verzoek |

### Berichten (v4.40.0)

| Methode | Endpoint | Beschrijving |
| :--- | :--- | :--- |
| `GET` | `/messages` | Gepagineerde inbox — filterbaar op status, prioriteit, categorie |
| `GET` | `/messages/{id}` | Threadweergave voor één bericht |
| `POST` | `/messages/{id}/reply` | Een antwoord in een thread versturen |
| `POST` | `/messages/{id}/status` | Berichtstatus bijwerken (pending/replied/closed) |

### Aanbiedersrapporten (v4.40.0)

| Methode | Endpoint | Beschrijving |
| :--- | :--- | :--- |
| `GET` | `/vendor-reports` | Gepagineerde lijst — filterbaar op status en contexttype |
| `GET` | `/vendor-reports/{id}` | Details van één rapport met volledige beschrijving en audittrail |
| `POST` | `/vendor-reports/{id}/resolve` | Markeren als opgelost (activeert het vrijgeven of toepassen van een sanctie, afhankelijk van de context) |
| `POST` | `/vendor-reports/{id}/reject` | Rapport afwijzen (activeert een uitgestelde sanctie voor de context vehicle_action) |

### Aanbiedersbeheer (v4.40.0)

| Methode | Endpoint | Beschrijving |
| :--- | :--- | :--- |
| `GET` | `/vendor-management/applications` | Openstaande aanbiedersaanvragen |
| `GET` | `/vendor-management/vendors` | Lijst met actieve aanbieders met zoeken/filteren |
| `GET` | `/vendor-management/{id}` | Details van aanbieder (gemaskeerde IBAN, documenten, statistieken) |
| `POST` | `/vendor-management/{id}/approve` | Een openstaande aanvraag goedkeuren |
| `POST` | `/vendor-management/{id}/reject` | Een openstaande aanvraag afwijzen |
| `POST` | `/vendor-management/{id}/suspend` | Een actieve aanbieder schorsen |
| `POST` | `/vendor-management/{id}/unsuspend` | Schorsing van een aanbieder opheffen (v4.43.0) |
| `GET` | `/vendor-management/{id}/audit-log` | Auditlog van commissies + sancties (v4.43.0) |

### Export (v4.52.0)

| Methode | Endpoint | Beschrijving |
| :--- | :--- | :--- |
| `GET` | `/admin/export/history` | Gepagineerd exportlog — opgeslagen in transients, max. 50 items, TTL van 1 week |
| `DELETE` | `/admin/export/{id}` | Een specifiek item uit de exportgeschiedenis verwijderen |
| `POST` | `/admin/export/preview` | Totaal aantal records + voorbeeld van 5 rijen voor het geselecteerde berichttype en de datumfilters |

---

## Samenvatting van deze sectie
- De v1 API wordt aangeboden onder `mhm-rentiva/v1`.
- De authenticatiemethode verschilt afhankelijk van hoe kritiek de bewerking is.
- Alle bewerkingen worden gecontroleerd via de centrale `AuthHelper` en `ErrorHandler`.
- Alle endpoints voor de React SPA in de beheeromgeving (v4.36.0+) vereisen de capability `manage_options`.

## Wijzigingslog
| Datum | Versie | Opmerking |
| :--- | :--- | :--- |
| 12.05.2026 | 4.52.0 | Export REST-controller: `/admin/export/history`, `/admin/export/{id}`, `/admin/export/preview`. |
| 07.05.2026 | 4.43.0 | Endpoints `/vendor-management/{id}/unsuspend` + `/vendor-management/{id}/audit-log` toegevoegd. |
| 06.05.2026 | 4.40.0 | REST-controllers voor Berichten, Aanbiedersrapporten en Aanbiedersbeheer toegevoegd (12 nieuwe endpoints). |
| 10.04.2026 | 4.39.0 | Klanten REST-controller: `GET /customers`, `/customers/{id}`, `DELETE /customers/bulk`. |
| 05.04.2026 | 4.37.x | Rapporten REST-controller: 5 tabblad-endpoints met filter op datumbereik. |
| 10.05.2026 | 4.36.0 | Dashboard REST-controller: /dashboard/stats, /dashboard/recent-bookings, /dashboard/recent-transfers. |
| 23.04.2026 | 4.27.2 | Engelse vertaling toegevoegd. |
| 19.03.2026 | 4.21.2 | Architectuur en beveiligingslagen van de v1 API bijgewerkt. |
