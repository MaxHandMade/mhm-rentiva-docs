---
id: layout-import-pipeline
title: "Potok importu układów"
sidebar_label: "Potok układów"
sidebar_position: 3
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Cel
Ta strona wyjaśnia, jak manifesty projektów (JSON) są importowane do systemu, jakie są etapy walidacji oraz jak przebiega atomowy proces importu.
:::

# 🏗️ Potok importu układów

MHM Rentiva korzysta z systemu projektowania niezależnego od motywu. System ten działa, przetwarzając pliki JSON nazywane **manifestami układów** (Layout Manifests). Proces przechodzi przez wielowarstwowy potok walidacji, aby wadliwy projekt nie uszkodził systemu.

## 🛠️ Główne komponenty

System jest koordynowany przez następujące klasy:

| Komponent | Rola |
| :--- | :--- |
| `BlueprintValidator` | Sprawdza poprawność strukturalną i logiczną pliku JSON manifestu. |
| `AtomicImporter` | Stosuje zmiany w ramach jednej transakcji bazy danych. |
| `ContractRules` | Definiuje ścisłe reguły, których projekt musi przestrzegać (np. zakaz używania klas Tailwind). |
| `LayoutRollbackService` | W razie błędu przywraca system do poprzedniego stabilnego projektu. |

---

## 🔄 Przepływ pracy (sekwencja potoku)

Po przesłaniu pliku projektu przechodzi on przez następujące etapy:

```mermaid
graph TD
    A[Load JSON Manifest] --> B{BlueprintValidator}
    B -- Invalid --> C[Report Error & Stop]
    B -- Valid --> D{ContractRules Check}
    D -- Forbidden Pattern Found --> E[Security Rejection]
    D -- Clean --> F[Start AtomicImporter]
    F --> G[Update Site Settings & Tokens]
    G --> H[Build Page Compositions]
    H --> I[Success: New Design Live]
```

---

## 🛡️ Reguły bezpieczeństwa i walidacji

### 1. Walidacja strukturalna (`BlueprintValidator`)
W pliku manifestu muszą znajdować się następujące klucze główne:
- `version`: wersja manifestu (obsługiwana v1.x).
- `pages`: projekty stron i definicje slugów.
- `tokens`: zmienne kolorów, typografii i odstępów.
- `components`: lista używanych komponentów.

### 2. Skanowanie zabronionych wzorców (`ContractRules`)
Obecna architektura zabrania używania w manifestach klas **Tailwind CSS** oraz rozbudowanych definicji stylów inline, aby zapobiec wyciekom CSS i problemom z wydajnością. Gdy `BlueprintValidator` wykryje takie wzorce, automatycznie przerywa operację.

---

## 💾 Operacje atomowe i wycofywanie zmian

Operacja importu działa na zasadzie **atomowości** (wszystko albo nic).
- Jeśli błąd wystąpi na 9. stronie 10-stronicowego manifestu, 8 już zaktualizowanych stron również zostanie przywróconych do poprzedniego stanu.
- Odpowiada za to `LayoutRollbackService`, co zapewnia integralność bazy danych.

---

## 🛠️ Uwagi dla deweloperów

- **Wersja manifestu:** Obecnie obsługiwane są wyłącznie projekty oparte na `1.0.0`.
- **Pamięć podręczna:** Po udanym imporcie pamięć podręczna obiektów platformy (Redis/Memcached) jest automatycznie czyszczona.
- **Log:** Wszystkie operacje importu możesz śledzić za pomocą `AdvancedLogger` w kanale `layout_ingestion`.

## Podsumowanie sekcji
- Potok działa na zasadzie **„Najpierw waliduj, potem zapisuj”**.
- Błędy projektu są wychwytywane w momencie importu, a nie w czasie działania.
- W przypadku niepowodzenia system automatycznie wraca do poprzedniej stabilnej wersji.

## Dziennik zmian
| Data | Wersja | Uwaga |
|---|---|---|
| 23.04.2026 | 4.27.2 | Dodano tłumaczenie angielskie. |
| 19.03.2026 | 4.21.2 | Strona dostosowana do architektury v1.9 i aktualnych reguł walidatora. |
