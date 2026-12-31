---
id: vehicle-categories
title: "Kategorie pojazdów i taksonomie"
sidebar_label: "Kategorie pojazdów"
sidebar_position: 4
slug: /features-usage/vehicle-categories
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-usage_guide-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

Kategorie pojazdów pozwalają podzielić pojazdy z Twojej floty na logiczne grupy i zapewniają rozbudowane opcje filtrowania na stronie (frontend). Zarządzasz nimi w **MHM Rentiva > Kategorie pojazdów**.

Na tej stronie możesz przypisać pojazdy do głównych klas i utworzyć strukturę hierarchiczną.

---

## Zarządzanie kategoriami (Kategorie)

Służą do podziału pojazdów na główne klasy (np. Ekonomiczne, VIP, SUV, Dostawcze).

- **Struktura hierarchiczna:** Kategorie mogą być zagnieżdżone (np. Osobowe > Sedan).
- **Obrazek kategorii:** W niektórych motywach ikony lub obrazki kategorii są używane na stronach z listami.
- **Integracja z shortcode'ami:** Użyj parametrów takich jak `[rentiva_vehicles category="vip"]`, aby wyświetlić pojazdy z określonej kategorii.

---

### 🖼️ OBRAZEK: LISTA KATEGORII POJAZDÓW
*(Strona zarządzania kategoriami pojazdów i hierarchia kategorii)*

<div style={{ border: '1px solid #e5e7eb', borderRadius: '8px', padding: '20px', backgroundColor: '#f9fafb', textAlign: 'center', margin: '20px 0' }}>
  <p style={{ margin: 0, color: '#6b7280', fontWeight: 'bold' }}>🖼️ OBRAZEK: LISTA KATEGORII POJAZDÓW</p>
  <p style={{ margin: '5px 0 0 0', fontSize: '12px', color: '#9ca3af' }}>mhm-rentiva-vehicle-category-list</p>
</div>

---

## Filtrowanie i zgodność z wyszukiwaniem

Każda kategoria, którą tu zdefiniujesz, automatycznie staje się opcją filtra w formularzu wyszukiwania pojazdów na stronie. Dzięki tym definicjom Twoi klienci mogą łatwo znaleźć pojazdy z określonej kategorii.

---

### Podsumowanie sekcji
- Segmentuj pojazdy za pomocą **Kategorii**.
- Utrzymuj porządek w złożonych flotach dzięki **Hierarchii** (np. Osobowe > Sedan > Luksusowy sedan).
- **Struktura URL:** Zadbaj o to, aby strony archiwów poszczególnych kategorii były przyjazne dla SEO.

### Historia zmian
| Data | Wersja | Uwaga |
| :--- | :--- | :--- |
| 23.04.2026 | 4.27.2 | Dokumentacja zsynchronizowana z aktualnym wydaniem wtyczki. |
| 19.03.2026 | 4.21.2 | Sekcję funkcji przeniesiono do „Ustawienia pojazdów”; dokument uproszczono. |
