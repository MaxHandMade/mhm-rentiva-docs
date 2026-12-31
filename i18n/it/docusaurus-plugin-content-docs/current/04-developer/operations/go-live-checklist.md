---
id: go-live-checklist
title: "Checklist di messa in produzione (protocollo di rilascio)"
sidebar_label: "Checklist di go-live"
sidebar_position: 3
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::important Avviso critico
Tutte le voci devono essere "Verdi" (superate) prima della messa in produzione. In particolare, la correttezza delle chiavi finanziarie previene errori irreversibili nei dati.
:::

# 🚀 Checklist di messa in produzione

Questo protocollo è pensato per garantire la continuità del sistema e la sicurezza dei dati durante i passaggi di versione di MHM Rentiva.

---

## 🏗️ 1. Controlli dell'infrastruttura e della licenza

- [ ] **Attivazione della modalità Pro:** la chiave di licenza è stata convalidata sul server di produzione per i controlli `Mode::featureEnabled()`?
- [ ] **Migrazioni SQL:** gli script `up()` necessari per le tabelle `{$wpdb->prefix}mhmrentiva_*` sono stati eseguiti senza errori?
- [ ] **Imposizione di SSL:** è stato confermato che il traffico dei pagamenti ai venditori e dei webhook passa solo tramite HTTPS?
- [ ] **SMTP / Mailer:** un'email di prova è stata consegnata correttamente tramite `Mailer::send()`?

---

## 💰 2. Impostazioni di sicurezza finanziaria

- [ ] **Segreti HMAC:** i set dedicati di API Secret e Key per l'ambiente di produzione sono stati inseriti correttamente?
- [ ] **Idempotenza dei webhook:** è stato verificato che le callback ripetute non creino voci duplicate in `Ledger` (con la modalità di test disattivata)?
- [ ] **Codici valuta:** è stato confermato che le impostazioni di valuta attuali di WooCommerce sono compatibili con `CurrencyHelper` di MHM Rentiva?
- [ ] **Blocco della governance:** i permessi finanziari critici (Approvazione in blocco) sono stati assegnati esclusivamente ai ruoli `Checker` autorizzati?

---

## ⚡ 3. Applicazione e prestazioni

- [ ] **Minificazione delle risorse:** i file CSS e JS sono stati minificati per l'ambiente di produzione?
- [ ] **Svuotamento della cache:** i transient e le cache degli oggetti rimasti dalla versione precedente sono stati svuotati tramite `CacheManager`?
- [ ] **Verifica degli shortcode:** gli shortcode `[rentiva_...]` nelle pagine di prenotazione critiche vengono visualizzati correttamente?
- [ ] **Stato dei cron:** i processi di reportistica finanziaria attivati tramite `wp-cron` sono attivi?

---

## 🚨 4. Preparazione alle emergenze (rollback)

- [ ] **Backup del DB:** è stata verificata l'accessibilità di un backup aggiornato del database?
- [ ] **Rollback della versione:** un tag `git` o un backup del pacchetto è pronto per tornare alla versione stabile precedente in caso di errore?
- [ ] **Comunicazione:** tutti gli stakeholder (venditori, team operativo) sono stati informati sulla finestra di rilascio?

## Riepilogo della sezione
- Il protocollo di messa in produzione è parte integrante del processo di rilascio delle versioni.
- Una sola lacuna nelle voci finanziarie porta il rilascio allo stato "Bloccato".

## Registro delle modifiche
| Data | Versione | Nota |
|---|---|---|
| 23.04.2026 | 4.27.2 | Aggiunta la traduzione inglese. |
| 19.03.2026 | 4.21.2 | Pagina ampliata con le voci di attivazione PRO e sicurezza finanziaria. |
