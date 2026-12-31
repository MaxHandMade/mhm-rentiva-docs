---
id: audit-crypto-and-export-integrity
title: "Kryptografia audytu i integralność eksportu"
sidebar_label: "Kryptografia i integralność"
sidebar_position: 2
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Funkcja Pro
Ta strona opisuje funkcję dodatku **MHM Rentiva Pro**. Nie jest ona częścią darmowej
edycji Lite dostępnej na WordPress.org i wymaga zainstalowania Pro obok Lite oraz ważnej licencji.
Pełny podział znajdziesz w [Edycje — Lite a Pro](/docs/), a Pro możesz kupić na [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Cel
Ta strona opisuje modele podpisu cyfrowego, zarządzania kluczami i integralności danych (Hash-Chain) używane w procesach audytu finansowego.
:::

# 🔐 Kryptografia audytu i integralność

MHM Rentiva korzysta ze standardów kryptograficznych klasy wojskowej, aby zagwarantować, że raporty finansowe i eksportowane dane nie zostały zmanipulowane.

## 🛠️ Komponenty techniczne

Warstwą zabezpieczeń kryptograficznych zarządzają następujące usługi:

| Usługa | Zadanie | Algorytm |
| :--- | :--- | :--- |
| `ExportSignatureService` | Podpisuje eksportowane pliki (CSV/JSON). | **Ed25519** (odłączony) |
| `KeyPairManager` | Zarządza systemowymi parami kluczy (prywatny/publiczny). | Oparty na **Libsodium** |
| `HashChainService` | Łączy zdarzenia finansowe w łańcuchową sekwencję. | **SHA-256** |

---

## ⚡ Model Hash-Chain (łańcuch integralności)

Każda transakcja finansowa jest zapisywana z odwołaniem do wartości skrótu (hash) poprzedniej transakcji. Dzięki tej strukturze, jeśli zmieniony zostanie choćby jeden wiersz w bazie danych, łańcuch zostaje przerwany, a manipulacja jest natychmiast wykrywana.

```mermaid
graph LR
    subgraph "Hash Chain Workflow"
    A[Transaction 1 <br/> Hash: 0000...] --> B[Transaction 2 <br/> Prev: Hash1 <br/> Hash: ABC...]
    B --> C[Transaction 3 <br/> Prev: Hash2 <br/> Hash: XYZ...]
    C --> D[Action: Chain Verification]
    end
```

---

## 🖋️ Proces podpisywania plików (Ed25519)

Podczas generowania raportu audytowego (Audit Export) wykonywany jest następujący proces:

1.  **Przygotowanie danych:** Dane są generowane w formacie CSV lub JSON.
2.  **Generowanie skrótu hex:** Zawartość pliku jest haszowana za pomocą `SHA-256` (skrót pliku).
3.  **Podpis cyfrowy:** Ten skrót jest podpisywany aktywnym kluczem systemu `Private Key` przy użyciu algorytmu Ed25519.
4.  **Klucz weryfikacyjny:** `Key ID` jest dołączany do pakietu eksportu razem z podpisem.

:::important Weryfikacja
Do weryfikacji podpisu potrzebny jest wyłącznie `Public Key`. Dzięki temu audytor, który otrzymuje dane, może udowodnić, że pochodzą one z systemu MHM Rentiva i nie zostały zmienione podczas przesyłania.
:::

---

## 🔑 Zarządzanie kluczami

- **Ciche generowanie:** Klucze są generowane podczas pierwszej instalacji lub ręcznie za pomocą `KeyPairManager`.
- **Bezpieczne przechowywanie:** `Private Key` jest przechowywany w bazie danych w postaci zaszyfrowanej lub może być odczytywany ze zmiennej środowiskowej (Env).
- **Rotacja:** Zalecana jest okresowa rotacja kluczy; stare klucze należy przenosić do statusu „Archiwum”.

## Podsumowanie sekcji
- System używa **Ed25519** do wydajnego i bezpiecznego podpisywania.
- Struktura **Hash-Chain** uniemożliwia wsteczną manipulację danymi.
- Dane finansowe są chronione zarówno w bazie danych, jak i podczas eksportu.

## Historia zmian
| Data | Wersja | Uwaga |
|---|---|---|
| 23.04.2026 | 4.27.2 | Dodano tłumaczenie angielskie. |
| 19.03.2026 | 4.21.2 | Zaktualizowano stronę o szczegóły architektury Ed25519 i Hash-Chain. |
