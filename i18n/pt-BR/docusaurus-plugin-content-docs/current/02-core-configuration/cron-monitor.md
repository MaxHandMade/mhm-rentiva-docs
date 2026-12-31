---
id: cron-monitor
title: "Monitor de tarefas cron"
sidebar_label: "Monitor de tarefas cron"
sidebar_position: 15
slug: /core-configuration/cron-monitor
---

![Versão](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Documentação](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Atualizado](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

A aba Monitor de tarefas cron é a área administrativa onde você acompanha, em tempo real, o status das tarefas automatizadas (operações agendadas) que o MHM Rentiva executa em segundo plano. Acesse-a em **MHM Rentiva > Configurações > Monitor de tarefas cron**.

O plugin usa o sistema WP-Cron para operações como envio de e-mails, cancelamento de reservas e limpeza de dados.

---

## 🕒 Principais tarefas monitoradas

Neste painel, você pode visualizar todas as filas e tarefas agendadas específicas do plugin:

- **Cancelamento automático de reservas:** remove automaticamente do sistema as reservas aguardando pagamento cujo prazo expirou.
- **Fila de e-mails:** coloca na fila e envia as mensagens de confirmação, lembrete ou agradecimento devidas aos clientes.
- **Políticas de retenção de dados:** limpa logs antigos e dados temporários de acordo com os períodos de retenção definidos em Configurações.
- **Verificação de licença e atualizações:** realiza a validação periódica da licença e verifica se há novas versões do plugin.

---

### 🖼️ IMAGEM: PAINEL DO MONITOR DE TAREFAS CRON
*(Configurações > aba Monitor de tarefas cron — lista de tarefas ativas e botões "Executar agora")*

---

:::tip Intervenção manual
Se uma tarefa aparecer como "Agendado", mas parecer travada, ou se você precisar executá-la imediatamente, clique no botão **"Executar agora"** ao lado da tarefa correspondente para acioná-la manualmente.
:::

---

### Resumo da seção
- Use a **transparência em segundo plano** para ver quais tarefas o sistema executará e quando.
- **Simplifique a detecção de erros** — uma tarefa cron que não é executada pode interromper o envio de e-mails.
- Mantenha o **controle operacional** acionando manualmente tarefas críticas (por exemplo, o cancelamento) sempre que necessário.

### Histórico de alterações
| Data | Versão | Observação |
| :--- | :--- | :--- |
| 23.04.2026 | 4.27.2 | Tradução para o inglês adicionada. |
| 19.03.2026 | 4.21.2 | Documentação do Monitor de tarefas cron criada como página independente. |
