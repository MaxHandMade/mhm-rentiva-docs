---
id: go-live-checklist
title: "Checklist de entrada em produção (protocolo de lançamento)"
sidebar_label: "Checklist de produção"
sidebar_position: 3
---

![Versão](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Documentação](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Atualizado](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::important Aviso crítico
Todos os itens devem estar "Verdes" (Aprovados) antes da entrada em produção. Em especial, a correção das chaves financeiras evita erros de dados irrecuperáveis.
:::

# 🚀 Checklist de entrada em produção

Este protocolo foi criado para garantir a continuidade do sistema e a segurança dos dados durante as transições de versão do MHM Rentiva.

---

## 🏗️ 1. Verificações de infraestrutura e licença

- [ ] **Ativação do modo Pro:** A chave de licença foi validada no servidor de produção para as verificações de `Mode::featureEnabled()`?
- [ ] **Migrações SQL:** Os scripts `up()` necessários para as tabelas `{$wpdb->prefix}mhmrentiva_*` foram executados sem erros?
- [ ] **Imposição de SSL:** Foi confirmado que o tráfego de repasses e webhooks passa somente por HTTPS?
- [ ] **SMTP / Mailer:** Um e-mail de teste foi entregue com sucesso via `Mailer::send()`?

---

## 💰 2. Configurações de segurança financeira

- [ ] **Segredos HMAC:** Os conjuntos dedicados de API Secret e Key para o ambiente de produção foram inseridos corretamente?
- [ ] **Idempotência de webhooks:** Foi verificado que callbacks repetidos não criam entradas duplicadas em `Ledger` (com o modo de teste desativado)?
- [ ] **Códigos de moeda:** Foi confirmado que as configurações de moeda atuais do WooCommerce são compatíveis com o `CurrencyHelper` do MHM Rentiva?
- [ ] **Congelamento de governança:** As permissões financeiras críticas (Aprovação em massa) foram atribuídas exclusivamente às funções `Checker` autorizadas?

---

## ⚡ 3. Aplicação e desempenho

- [ ] **Minificação de assets:** Os arquivos CSS e JS foram minificados para o ambiente de produção?
- [ ] **Limpeza de cache:** Os transients e caches de objetos remanescentes da versão anterior foram limpos via `CacheManager`?
- [ ] **Auditoria de shortcodes:** Os shortcodes `[rentiva_...]` nas páginas críticas de reserva estão sendo renderizados corretamente?
- [ ] **Saúde do cron:** As tarefas de relatórios financeiros acionadas via `wp-cron` estão ativas?

---

## 🚨 4. Preparação para emergências (rollback)

- [ ] **Backup do banco de dados:** A acessibilidade de um backup atual do banco de dados foi verificada?
- [ ] **Rollback de versão:** Há uma tag `git` ou um backup do pacote pronto para reverter à versão estável anterior em caso de erro?
- [ ] **Comunicação:** Todas as partes interessadas (Fornecedores, Equipe de Operações) foram informadas sobre a janela de lançamento?

## Resumo da seção
- O protocolo de entrada em produção é parte integrante do processo de lançamento de versões.
- Uma única lacuna nos itens financeiros coloca o lançamento no status "Bloqueado".

## Registro de alterações
| Data | Versão | Observação |
|---|---|---|
| 23.04.2026 | 4.27.2 | Tradução para o inglês adicionada. |
| 19.03.2026 | 4.21.2 | Página ampliada com itens de ativação PRO e de segurança financeira. |
