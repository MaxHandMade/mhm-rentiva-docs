---
id: financial-image-backlog
title: "Rejestr zaległych grafik finansowych (zasoby)"
sidebar_label: "Zaległe grafiki finansowe"
sidebar_position: 10
---

![Wersja](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Zaktualizowano](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Funkcja Pro
Ta strona opisuje funkcję dodatku **MHM Rentiva Pro**. Nie jest ona częścią darmowej
wersji Lite dostępnej na WordPress.org i wymaga zainstalowania Pro obok Lite oraz ważnej licencji.
Pełny podział znajdziesz w sekcji [Edycje — Lite a Pro](/docs/), a wersję Pro możesz kupić na [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Cel
Ta strona śledzi aktualny stan diagramów, rysunków technicznych i zasobów multimedialnych używanych w dokumentacji finansowej.
:::

# 🖼️ Rejestr zaległych grafik finansowych

System dokumentacji korzysta obecnie w podejściu hybrydowym z **dynamicznych diagramów Mermaid** i ikon **statycznych SVG**. Poniższa lista pokazuje, z którego zasobu wizualnego korzysta każda strona techniczna.

## 📊 Spis diagramów i grafik

| Kod | Ścieżka pliku / typ | Status | Odniesienie do strony |
| :--- | :--- | :--- | :--- |
| **FIN-MERMAID-OVERVIEW** | `Mermaid Code` | ✅ Aktualny | Przegląd finansów |
| **FIN-IMG-LEDGER-001** | `ledger-001.svg` | 🔄 Oczekuje na poprawkę | Model księgi |
| **FIN-MERMAID-POLICY** | `Mermaid Code` | ✅ Aktualny | Prowizja i zasady |
| **FIN-MERMAID-GOV** | `Mermaid Code` | ✅ Aktualny | Mechanizmy nadzoru |
| **FIN-IMG-ANALYTICS-001** | `analytics-001.svg`| ✅ Aktualny | Wskaźniki analityczne |
| **FIN-IMG-DB-001** | `db-001.svg` | ⚠️ Brak (V4.21) | Architektura bazy danych |
| **FIN-MERMAID-SIG** | `Mermaid Code` | ✅ Aktualny | Kryptografia audytu i integralność |

---

## 🛠️ Standardy wizualne

1. **Użycie Mermaid:** W przypadku przepływów architektonicznych i diagramów sekwencji zawsze należy preferować Mermaid. Dzięki temu diagramy można łatwo aktualizować przy każdej aktualizacji dokumentacji.
2. **Format SVG:** Pliki SVG w katalogu `/static/img/docs/financial/` są używane do stałych schematów i relacji między tabelami.
3. **Konwencja nazewnictwa:** Ściśle przestrzegaj formatu `fin-fin-img-{category}-{index}.svg`.

---

## 📅 Planowane dodatki (TODO)

- [ ] **Mapa ścieżki wypłaty:** Diagram sekwencji pokazujący ścieżkę żądania wypłaty od użytkownika końcowego do banku.
- [ ] **Wizualizacja łańcucha skrótów kryptograficznych:** Ilustracja techniczna pokazująca, jak łączy się łańcuch SHA-256.
- [ ] **Diagram przepływu podatków:** Diagram rozkładu pozycji podatkowych (VAT, podatek u źródła) w księdze.

## Podsumowanie sekcji
- Rejestr zaległych grafik jest centralną listą kontrolną zasobów dynamicznych i statycznych.
- Wszystkie nowo dodane diagramy Mermaid muszą zostać zarejestrowane na tej liście.

## Dziennik zmian
| Data | Wersja | Uwagi |
|---|---|---|
| 23.04.2026 | 4.27.2 | Dodano tłumaczenie na język angielski. |
| 19.03.2026 | 4.21.2 | Zmodernizowano rejestr grafik, aby odzwierciedlał migrację do Mermaid i nową strukturę zasobów. |
| 26.02.2026 | 4.21.0-docs | Ujednolicono stronę zgodnie ze standardem jednego szablonu. |
