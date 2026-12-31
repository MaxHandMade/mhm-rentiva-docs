---
id: system-diagnostics-usage
title: "Saúde do sistema e teste de configurações"
sidebar_label: "Saúde do sistema"
sidebar_position: 18
slug: /features-usage/system-diagnostics
---

![Versão](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-usage_guide-0f766e?style=flat-square) ![Atualizado](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

A Saúde do sistema e o Teste de configurações permitem que você verifique se todos os componentes do plugin (gateways de pagamento, e-mail, tarefas cron, estoque de veículos) estão funcionando corretamente. Acesse pela aba **MHM Rentiva > Configurações > Settings Test**.

Recomenda-se executar esses testes periodicamente para manter seu negócio funcionando sem problemas.

---

## Testes por categoria

O sistema de diagnóstico analisa seu negócio sob os seguintes tópicos:

- **Entrega de e-mails:** testa se as notificações estão chegando aos clientes.
- **Permissões de gravação em diretórios:** verifica as permissões das pastas de imagens dos veículos e das saídas de relatórios.
- **Links de páginas críticas:** verifica se as páginas de busca, reserva e pagamento estão no ar.
- **Status do WP Cron:** monitora se as tarefas agendadas (lembretes, cálculos de repasse) estão sendo enfileiradas corretamente.

---

### 🖼️ IMAGEM: RELATÓRIO DE DIAGNÓSTICO DO SISTEMA
*(Página de teste de configurações e notificações de sucesso/erro)*

---

## Resolução de erros e ações

Quando um teste falha, o sistema oferece as seguintes soluções:
- **Correção com um clique:** se o problema for simples — como uma página ausente —, ele cria a página automaticamente.
- **Log detalhado:** mostra o detalhe técnico do erro (por exemplo, erro de servidor 500) para facilitar a obtenção de suporte.
- **Nova verificação:** depois de resolver o problema, execute o teste novamente para verificar o status.

---

### Resumo da seção
- **Garantia operacional:** evite a perda de clientes causada por configurações incorretas.
- **Diagnóstico rápido:** determine em segundos se um problema está no servidor ou na configuração.

### Histórico de alterações
| Data | Versão | Observação |
| :--- | :--- | :--- |
| 23.04.2026 | 4.27.2 | Documentação sincronizada com a versão atual do plugin. |
| 19.03.2026 | 4.21.2 | Guia de uso da Saúde do sistema e do Teste de configurações criado. |
