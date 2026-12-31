---
id: settings
title: "Ustawienia ogólne"
sidebar_label: "Ustawienia ogólne"
sidebar_position: 1
slug: /core-configuration/settings
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

Strona ustawień ogólnych to punkt wyjścia, w którym konfigurujesz podstawowe zasady działania wtyczki, walutę i tożsamość firmy. Otwórz ją z karty **MHM Rentiva > Ustawienia > Ustawienia ogólne**.

---

## ⚙️ Konfiguracja ogólna

Ta sekcja określa podstawowe preferencje wyświetlania i waluty w systemie.

- **Waluta:** MHM Rentiva działa w pełnej integracji z WooCommerce. Jeśli WooCommerce jest aktywny na twojej witrynie, waluta jest pobierana z WooCommerce, a poniższe ustawienie po prostu za nią podąża. Bez WooCommerce wtyczka korzysta z własnego ustawienia waluty, które domyślnie ma wartość **USD**.
- **Pozycja symbolu waluty:** Ustawienia położenia, takie jak symbol po lewej/prawej stronie, są również zarządzane centralnie przez WooCommerce.
- **Tryb ciemny:** Określa schemat kolorów panelu administracyjnego.
    - **Automatycznie (systemowy):** Przełącza się automatycznie w zależności od trybu systemu operacyjnego (nocny/dzienny).
    - **Jasny / Ciemny:** Możesz wybrać stały wygląd.

---

### 🖼️ OBRAZ: EKRAN KONFIGURACJI OGÓLNEJ
*(Ustawienia > karta Ustawienia ogólne, obszar preferencji waluty i wyglądu)*

---

## 🏢 Informacje o marce i dane kontaktowe

Wprowadzone tutaj informacje są automatycznie używane jako symbole zastępcze w wiadomościach e-mail dla klientów, fakturach PDF i formularzach kontaktowych.

- **Nazwa marki:** Pełna nazwa twojej firmy lub marki.
- **E-mail pomocy technicznej:** Adres e-mail używany do obsługi klienta.
- **Telefon kontaktowy:** Oficjalny numer kontaktowy twojej firmy (zalecany format +90 555...).
- **Godziny pomocy technicznej:** Godziny pracy, w których zapewniasz wsparcie klientom (np. 09:00 – 18:00).

---

## 💡 Uwagi techniczne

:::info
Jeśli chcesz zmienić walutę, a WooCommerce jest zainstalowany, wprowadź zmianę w **WooCommerce > Ustawienia > Ogólne**. MHM Rentiva natychmiast wykryje zmianę.
:::

---

### Podsumowanie sekcji
- Podstawowa **waluta** systemu działa w synchronizacji z WooCommerce.
- Wygląd panelu administracyjnego (tryb ciemny) konfigurujesz w sekcji **Konfiguracja ogólna**.
- **Informacje o marce** tworzą tożsamość firmową dokumentów i szablonów wiadomości e-mail.

### Historia zmian
| Data | Wersja | Uwaga |
| :--- | :--- | :--- |
| 23.04.2026 | 4.27.2 | Dodano tłumaczenie angielskie. |
| 19.03.2026 | 4.21.2 | Zaktualizowano dokumentację ustawień ogólnych na podstawie zrzutu ekranu panelu. |
