---
id: email-delivery
title: "Problemy z wysyłaniem i dostarczaniem e-maili"
sidebar_label: "Dostarczanie e-maili"
sidebar_position: 20
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Cel
MHM Rentiva w dużym stopniu opiera się na systemie e-mail przy potwierdzeniach rezerwacji i powiadomieniach dla sprzedawców. Na tej stronie dowiesz się, jak diagnozować i rozwiązywać problemy z wysyłaniem e-maili.
:::

# 📧 Problemy z wysyłaniem i dostarczaniem e-maili

E-maile systemowe (`Mailer::send`) korzystają z domyślnej funkcji WordPress `wp_mail()`. Problemy z dostarczaniem są zazwyczaj związane z konfiguracją serwera lub dostawcą usługi e-mail.

---

## ❌ 1. E-maile w ogóle nie są wysyłane (błędy systemowe)

### Sprawdzenie logów
- **Diagnoza:** Sprawdź błędy e-maili w zakładce MHM Rentiva > System Logs (AdvancedLogger). Typ wpisu `EmailLog` rejestruje każdą próbę wysyłki.
- **Rozwiązanie:** Zaktualizuj ustawienia SMTP na podstawie komunikatu o błędzie zwróconego przez klasę `Mailer`.

### Konfiguracja SMTP
- **Powód:** Funkcja PHP `mail()` jest zablokowana na wielu nowoczesnych serwerach.
- **Rozwiązanie:** Skonfiguruj dostawcę SMTP (SendGrid, Mailgun itp.) za pomocą wtyczki takiej jak „WP Mail SMTP” lub bezpośrednio w ustawieniach MHM Rentiva.

---

## 📂 2. E-maile trafiają do spamu

### Rekordy SPF, DKIM i DMARC
- **Powód:** Uprawnienia Twojej domeny do wysyłania e-maili mogą nie być poprawnie zdefiniowane.
- **Rozwiązanie:** Zweryfikuj następujące rekordy w ustawieniach DNS:
    - **SPF:** Musi zawierać adres IP serwera wysyłającego e-maile.
    - **DKIM:** Umożliwia cyfrowe podpisywanie e-maili.
    - **DMARC:** Określa politykę wobec sfałszowanych e-maili.

### Niezgodność adresu nadawcy
- **Powód:** „E-mail nadawcy” w ustawieniach może nie odpowiadać adresowi e-mail konta SMTP.
- **Rozwiązanie:** Upewnij się, że adres nadawcy (`From:`) jest zgodny z autoryzowanym adresem SMTP.

---

## 🕒 3. Opóźnione dostarczanie i problemy z kolejką

### Stan WordPress Cron (WP-Cron)
- **Powód:** System przetwarza masowe e-maile lub opóźnione powiadomienia za pomocą WP-Cron. Jeśli Twoja witryna nie ma ruchu, Cron może się nie uruchamiać.
- **Rozwiązanie:** Skonfiguruj prawdziwe zadanie Cron po stronie serwera, które będzie wywoływać `wp-cron.php` co minutę.

### Limity dostawcy usług
- **Powód:** Plany hostingu współdzielonego mogą narzucać godzinowe limity wysyłki e-maili.
- **Rozwiązanie:** Sprawdź swoje limity lub przejdź na profesjonalną usługę dostarczania e-maili.

---

## 🛠️ 4. Tryb testowy i debugowanie

### Tryb testowy e-maili
- **Sprawdzenie:** Jeśli ustawienie `mhmrentiva_email_test_mode` jest włączone, e-maile są tylko zapisywane w `AdvancedLogger`, zamiast trafiać do prawdziwych odbiorców.
- **Rozwiązanie:** Przed uruchomieniem witryny upewnij się, że tryb testowy jest wyłączony.

### Błędy szablonów
- **Powód:** Jeśli używany jest własny szablon HTML (`EmailTemplates`), błędny kod PHP może zatrzymać dostarczanie.
- **Rozwiązanie:** Przetestuj wysyłkę z użyciem domyślnego szablonu.

## Lista kontrolna
1. Sprawdź typ wpisu `EmailLog`.
2. Przetestuj połączenie SMTP.
3. Zweryfikuj rekordy DNS domeny (SPF/DKIM).
4. Potwierdź, że tryb testowy jest wyłączony.

## Historia zmian
| Data | Wersja | Uwaga |
|---|---|---|
| 23.04.2026 | 4.27.2 | Dodano tłumaczenie angielskie. |
| 19.03.2026 | 4.21.2 | Dodano szczegóły dotyczące SMTP, DNS (SPF/DKIM) i trybu testowego. |
