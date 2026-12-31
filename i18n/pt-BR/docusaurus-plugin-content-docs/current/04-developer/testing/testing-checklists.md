---
id: testing-checklists
title: "Checklists de testes"
sidebar_label: "Checklists de testes"
sidebar_position: 3
---

![Versão](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Documentação](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Atualizado](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Finalidade
Esta página contém os checklists críticos que devem ser concluídos quando um novo recurso é desenvolvido ou antes da publicação de uma versão.
:::

# ✅ Checklists de testes

Além dos testes automatizados, os checklists a seguir devem ser executados de forma manual ou semiautomática para manter a integridade do sistema.

---

## 🛠️ Processo de desenvolvimento (verificações locais)

Esta é a última camada antes de o código ser enviado ao ambiente de homologação:
- [ ] **Tipagem estrita:** Todos os novos arquivos PHP contêm `declare(strict_types=1);`?
- [ ] **Sanitização:** Todos os valores de `$_POST` e `$_GET` foram sanitizados?
- [ ] **Escape:** Todas as saídas HTML foram filtradas com `esc_html` ou `wp_kses`?
- [ ] **i18n:** Todas as strings exibidas ao usuário foram marcadas com o text domain `mhm-rentiva`?

---

## 💰 Testes financeiros e de cenários

Para alterações que afetam a camada financeira, os seguintes cenários devem ser verificados:
- [ ] **Integridade do livro-razão:** O saldo é refletido corretamente em `Ledger` após a transação?
- [ ] **Aprovação dupla:** O princípio Maker-Checker está funcionando? (Bloqueio da autoaprovação).
- [ ] **Exportação CSV:** A lista de pagamentos pode ser exportada em formato compatível com o Excel (UTF-8 BOM)?
- [ ] **Fluxo negativo:** Os erros de saldo insuficiente ou de data inválida estão sendo capturados?

---

## 🚀 Checklist pré-lançamento

Etapas que devem ser concluídas antes de versões minor/major:
- [ ] **Verificação de migrações:** As migrações SQL (up/down) estão prontas para novas tabelas ou colunas?
- [ ] **Limpeza de cache:** Os transients antigos foram limpos via `CacheManager`?
- [ ] **Auditoria de shortcodes:** Todos os shortcodes do front-end (`[rentiva_...]`) estão sendo renderizados corretamente?
- [ ] **Limite de requisições:** A limitação de requisições (rate limiting) está ativa nos endpoints da API?

---

## 📱 Controle de qualidade de UI/UX

- [ ] **Design responsivo:** Os widgets do Elementor são exibidos corretamente em celulares e tablets?
- [ ] **Seletor de data:** O seletor de calendário funciona em todos os navegadores (Chrome, Safari, Firefox)?
- [ ] **Interface de erros:** As mensagens de erro dos formulários orientam o usuário corretamente?

## Resumo da seção
- Os checklists garantem a qualidade operacional do sistema.
- Concluir os itens financeiros **não é opcional**.
- Cada checklist concluído é documentado no `Sprint Report`.

## Registro de alterações
| Data | Versão | Observação |
|---|---|---|
| 23.04.2026 | 4.27.2 | Tradução para o inglês adicionada. |
| 19.03.2026 | 4.21.2 | Página atualizada com itens de dívida técnica e de teste de estresse financeiro. |
