---
id: performance-cache
title: "Gerenciamento de desempenho e cache"
sidebar_label: "Desempenho e cache"
sidebar_position: 40
---

![Versão](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Atualizado](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Objetivo
Explica a arquitetura de cache que o MHM Rentiva usa para operar com eficiência em sites de aluguel de veículos com alto tráfego e como resolver problemas comuns de desempenho.
:::

# ⚡ Gerenciamento de desempenho e cache

O sistema oferece otimização em três camadas principais: Object Cache, Transients e cache de página.

---

## 🛠️ 1. Camadas de cache

### Transients do WordPress (nível de banco de dados)
- **Uso:** cálculos de preço, consultas complexas de listagem de veículos e análises de fornecedores.
- **TTL (tempo de vida):** normalmente 15 minutos (`900 seconds`) para dados críticos.
- **Importante:** se os Transients se acumularem no banco de dados sem serem limpos, eles podem causar lentidão em todo o site. Use `mhmrentiva_flush_cache` para a limpeza manual.

### Object Cache (nível de memória)
- **Uso:** se o Redis ou o Memcached estiver ativo, o sistema recupera todos os dados de objetos da memória.
- **Vantagem:** reduz o número de consultas SQL em até 80%.
- **Atenção:** se você estiver enfrentando inconsistências de dados, desative temporariamente o Redis e teste o problema.

---

## 🐢 2. Problemas comuns de desempenho

### Resultados lentos na busca de veículos
- **Motivo:** busca em muitas chaves meta `WP_Query`.
- **Solução:** ative o recurso "Meta Optimizer" do MHM Rentiva. Considere armazenar os metadados usados com frequência (marca, modelo, ano etc.) em uma tabela separada ou em uma estrutura de índice otimizada.

### Páginas de gerenciamento do painel administrativo lentas
- **Motivo:** um grande volume de dados de reservas (mais de 10 mil) sendo listado ao mesmo tempo.
- **Solução:** reduza a quantidade de itens por página (padrão: 20). Desative as colunas desnecessárias no menu "Opções de tela".

---

## 🕒 3. Problemas de dados desatualizados

### Alterei uma configuração, mas ela não aparece no frontend?
- **Possíveis motivos:**
    1. **Cache de página:** o cache de página de plugins como WP Rocket ou LiteSpeed está desatualizado.
    2. **Cache de fragmentos:** áreas como a tabela de preços ou as perguntas frequentes podem ter caches independentes.
- **Solução:** clique no botão de redefinição de cache em MHM Rentiva > Ações rápidas > Redefinir cache.

---

### Depois de atualizar o MHM Rentiva (6.4.0)
Limpe o cache de página uma vez após a atualização (o cache da sua hospedagem, LiteSpeed Cache, WP Rocket e assim por diante). Uma página armazenada em cache na versão 6.3.x mantém a marcação antiga do formulário de reserva e do calendário, e os novos scripts não conseguem ser executados nela. O cache curto do próprio MHM Rentiva é atualizado automaticamente. O mesmo vale depois que você altera a cor de destaque do front-end em **Configurações > Interface e exibição > Cores**.

---

## 📈 4. Monitoramento e medição

Monitore os itens a seguir para acompanhar o desempenho do seu site:
- **TTFB (Time to First Byte):** velocidade do servidor e tempo de execução do PHP.
- **Número de consultas (consultas SQL):** use o plugin "Query Monitor" para ver as consultas do MHM Rentiva como parte do total.
- **Tarefas cron:** verifique se as atualizações financeiras ou as tarefas de limpeza estão sendo executadas conforme o agendamento.

## Lista de verificação
1. Verifique o status do Redis/Memcached.
2. Confira as exclusões do cache de página (a página de finalização da compra deve ser excluída).
3. Otimize consultas meta desnecessárias.
4. Execute periodicamente a "Limpeza do banco de dados".

## Histórico de alterações
| Data | Versão | Observação |
|---|---|---|
| 18.11.2026 | 6.4.0 | Observação sobre cache de página para atualizações e alterações de cor. |
| 23.04.2026 | 4.27.2 | Tradução para o inglês adicionada. |
| 19.03.2026 | 4.21.2 | Cenários de Object Cache, Transients e dados desatualizados adicionados. |
