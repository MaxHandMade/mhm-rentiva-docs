---
id: testing-checklists
title: "Checklist di test"
sidebar_label: "Checklist di test"
sidebar_position: 3
---

![Versione](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Documentazione](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Aggiornato](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Scopo
Questa pagina contiene le checklist critiche da completare quando viene sviluppata una nuova funzionalità o prima della pubblicazione di una release.
:::

# ✅ Checklist di test

Oltre ai test automatici, le seguenti checklist devono essere eseguite manualmente o in modo semi-automatico per mantenere l'integrità del sistema.

---

## 🛠️ Processo di sviluppo (controlli locali)

Questo è l'ultimo livello prima che il codice venga inviato all'ambiente di staging:
- [ ] **Tipizzazione rigorosa:** Tutti i nuovi file PHP contengono `declare(strict_types=1);`?
- [ ] **Sanificazione:** Tutti i valori `$_POST` e `$_GET` sono stati sanificati?
- [ ] **Escaping:** Tutti gli output HTML sono stati filtrati con `esc_html` o `wp_kses`?
- [ ] **i18n:** Tutte le stringhe visibili all'utente sono state contrassegnate con il text domain `mhm-rentiva`?

---

## 💰 Test finanziari e di scenario

Per le modifiche che riguardano il livello finanziario, devono essere verificati i seguenti scenari:
- [ ] **Integrità del registro contabile:** Il saldo viene riportato correttamente in `Ledger` dopo la transazione?
- [ ] **Doppia approvazione:** Il principio Maker-Checker funziona? (Blocco in caso di auto-approvazione).
- [ ] **Esportazione CSV:** L'elenco dei pagamenti può essere esportato in un formato compatibile con Excel (UTF-8 BOM)?
- [ ] **Flusso negativo:** Gli errori di saldo insufficiente o di data non valida vengono intercettati?

---

## 🚀 Checklist pre-release

Passaggi da completare prima delle release minor/major:
- [ ] **Controllo delle migrazioni:** Le migrazioni SQL (up/down) sono pronte per le nuove tabelle o colonne?
- [ ] **Svuotamento della cache:** I vecchi transient sono stati eliminati tramite `CacheManager`?
- [ ] **Verifica degli shortcode:** Tutti gli shortcode del frontend (`[rentiva_...]`) vengono visualizzati correttamente?
- [ ] **Limite di frequenza:** Il rate limiting è attivo sugli endpoint API?

---

## 📱 Controllo qualità UI/UX

- [ ] **Design responsive:** I widget di Elementor vengono visualizzati correttamente su mobile e tablet?
- [ ] **Selettore data:** Il selettore del calendario funziona su tutti i browser (Chrome, Safari, Firefox)?
- [ ] **Interfaccia degli errori:** I messaggi di errore dei moduli guidano correttamente l'utente?

## Riepilogo della sezione
- Le checklist garantiscono la qualità operativa del sistema.
- Il completamento delle voci finanziarie **non è facoltativo**.
- Ogni checklist completata viene documentata in `Sprint Report`.

## Registro delle modifiche
| Data | Versione | Nota |
|---|---|---|
| 23.04.2026 | 4.27.2 | Aggiunta la traduzione inglese. |
| 19.03.2026 | 4.21.2 | Pagina aggiornata con le voci relative al debito tecnico e agli stress test finanziari. |
