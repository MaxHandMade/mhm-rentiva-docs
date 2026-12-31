---
id: maintenance
title: "Manutenção e limpeza do banco de dados"
sidebar_label: "Limpeza do banco de dados"
sidebar_position: 14
slug: /core-configuration/maintenance
---

![Versão](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Atualizado](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

Remover periodicamente dados desnecessários e otimizar as tabelas do banco de dados é fundamental para o desempenho do sistema a longo prazo. Essas operações são gerenciadas na aba **MHM Rentiva > Configurações > Limpeza do banco de dados**.

---

## 🧹 Ferramentas de limpeza do banco de dados

O painel tem seis botões que você pode executar com um único clique:

1.  **Analisar banco de dados:** Verifica o banco de dados e preenche o **Relatório de limpeza do banco de dados** abaixo (depois disso, o botão passa a exibir *Analisar integridade*).
2.  **Limpar metadados órfãos:** Remove metadados deixados por veículos ou reservas excluídos.
3.  **Limpar transients expirados:** Exclui dados temporários (transients) do sistema que já expiraram.
4.  **Otimizar carregamento automático:** Otimiza as opções `autoload` que o WordPress carrega a cada requisição, melhorando a velocidade.
5.  **Otimizar tabelas:** Recupera o espaço excedente (overhead) nas tabelas MySQL e atualiza os índices.
6.  **Remover registros antigos:** Exclui permanentemente logs e entradas de fila com mais de 30 dias.

**Chaves de metadados inválidas** são limpas no próprio relatório: após uma análise, a linha *Chaves de metadados inválidas* exibe um botão **Limpar** quando há algo a ser removido. Desde a versão 6.1.5, essa limpeza não toca nas chaves em `_mhmcs_` — elas pertencem ao MHM Currency Switcher (os preços fixos de cada produto e, quando os pedidos são armazenados como posts, a moeda e a taxa de câmbio registradas em cada pedido), e não ao MHM Rentiva.

:::info Sem backup, sem exclusão (6.1.5)
As limpezas de metadados inválidos, metadados órfãos e logs antigos copiam primeiro o que estão prestes a remover para uma tabela de backup. Se essa tabela de backup não puder ser criada ou preenchida, a limpeza **não exclui nada**, informa o motivo e remove a tabela de backup que não conseguiu preencher. Os backups gerados em cada execução são listados em **Backups incrementais de limpeza**.
:::

---

### 🖼️ IMAGEM: PAINEL DE LIMPEZA DO BANCO DE DADOS
*(Aba Configurações > Limpeza do banco de dados e tabela do relatório de limpeza)*

---

## 💾 Snapshot do sistema (backup)

Antes de realizar qualquer operação crítica, você pode fazer um backup completo de todos os seus dados de aluguel (veículos, definições, reservas).

- **Armazenamento seguro:** Os backups são armazenados em um diretório protegido, sem acesso público pela web.
- **Restaurar (rollback):** Se ocorrer um erro, você pode voltar a um estado anterior com um único clique na lista "Backups incrementais de limpeza".

:::caution Aviso crítico
As operações de limpeza não podem ser desfeitas. Sempre crie uma cópia do seu sistema usando o botão **"Iniciar snapshot"** antes de continuar.
:::

---

## 📊 Relatório de limpeza do banco de dados

Após uma operação, o sistema fornece um relatório detalhado mostrando a quantidade de dados (em número e tamanho) que foi limpa em cada categoria.

### Monitoramento de tabelas personalizadas
Nesta tela, você pode monitorar em tempo real o número de linhas e o tamanho em disco das tabelas específicas do plugin, como `payment_log`, `transfer_routes` e `message_logs`.

---

## Desinstalação e limpeza de tabelas

Quando o plugin é removido por completo (excluído), o desinstalador exclui o conteúdo dele e remove as próprias tabelas.

**Conteúdo que ele exclui.** Veículos, reservas, serviços adicionais, mensagens de contato e os dois tipos de log são posts do WordPress, e não tabelas, e são excluídos como posts: `mhmrentiva_vehicle`, `mhmrentiva_booking`, `mhmrentiva_addon`, `mhmrentiva_contact`, `mhmrentiva_app_log`, `mhmrentiva_email_log`. Registros que ainda usam os tipos de post anteriores à versão 6.0.0, `vehicle` e `vehicle_booking`, são excluídos junto com eles.

**Tabelas que ele remove.**

- Fila e relatórios: `mhmrentiva_queue`, `mhmrentiva_report_queue`, `mhmrentiva_notification_queue`
- Avaliações: `mhmrentiva_ratings`
- Registros de pagamento: `mhmrentiva_payment_log`
- Sessões: `mhmrentiva_sessions`
- Logs de mensagens: `mhmrentiva_message_logs`
- Controle multisite: `mhmrentiva_tenants`, `mhmrentiva_usage_metrics`
- Cópias de recuperação: `mhmrentiva_backup_records`
- Locais de traslado: `rentiva_transfer_locations` (+ legado `mhm_rentiva_transfer_locations`)
- Rotas de traslado: `rentiva_transfer_routes` (+ legado `mhm_rentiva_transfer_routes`)

As grafias desses nomes anteriores à versão 6.0.0 também são removidas, e qualquer outra coisa que tenha ficado sob o prefixo de tabela próprio do plugin, `mhmrentiva_`, é eliminada em seguida.

:::info As seis tabelas do complemento NÃO são removidas
O livro-razão de comissões, a política de comissões, os relatórios de fornecedores, as tarefas em segundo plano, a trilha de auditoria de repasses e o registro de chaves pertencem ao complemento pago, e remover o Lite não os afeta. Eles guardam um histórico financeiro somente de inclusão, e um site que está removendo o Lite pode estar prestes a reinstalá-lo. Cada plugin remove os próprios dados; desinstale o complemento para remover esses.
:::

:::caution
A desinstalação não pode ser desfeita. Os dados de veículos, reservas e traslados são excluídos permanentemente. A exceção é uma reserva dentro do período de retenção que você definiu (consulte [Documentos de aluguel](../03-features-usage/rental-documents.md)): ela é mantida com seus registros, e o relatório de desinstalação informa quantas foram mantidas.

**As contas de clientes são preservadas.** Os clientes são usuários do WordPress, e o desinstalador não exclui usuários nem os dados de perfil deles — apenas as reservas que faziam referência a eles.
:::

---

## Gerenciamento de cache

O cache do sistema é gerenciado no acordeão **Cache**, na aba **Manutenção**. Essa seção é renderizada por `MaintenanceSettings::render_group_cache()` e oferece um ponto único de controle (o problema de renderização duplicada foi resolvido na v4.22.1).

---

### Resumo da seção
- Faça uma **limpeza periódica** para evitar o inchaço do banco de dados.
- O sistema de **snapshot** oferece uma rede de segurança antes de cada operação.
- Os logs podem ser configurados para serem limpos automaticamente após 30 dias.

### Histórico de alterações
| Data | Versão | Observação |
| :--- | :--- | :--- |
| 17.09.2026 | 6.1.5 | Rótulos das ferramentas correspondem à tela; limpeza de metadados inválidos, chaves do Currency Switcher e a regra sem backup, sem exclusão documentadas. |
| 23.04.2026 | 4.27.2 | Tradução para o inglês adicionada. |
| 27.03.2026 | 4.22.1 | 5 tabelas ausentes adicionadas ao desinstalador. Seção de cache documentada como o ponto único de renderização. |
| 19.03.2026 | 4.21.2 | Detalhes de limpeza do banco de dados e backup adicionados. |
