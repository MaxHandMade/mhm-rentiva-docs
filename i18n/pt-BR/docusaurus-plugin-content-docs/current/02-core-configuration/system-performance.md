---
id: system-performance
title: "Configurações de sistema e desempenho"
sidebar_label: "Sistema e desempenho"
sidebar_position: 11
slug: /core-configuration/system-performance
---

![Versão](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Atualizado](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

A velocidade (cache) e a segurança (WAF — Web Application Firewall) do plugin são gerenciadas a partir desta central. Configure todas as otimizações de proteção e velocidade na aba **MHM Rentiva > Configurações > Sistema e desempenho**.

---

## ⚡ Sistema e desempenho (cache)

O MHM Rentiva usa uma camada avançada de cache de objetos para reduzir a carga do banco de dados.

- **Ativar cache de objetos:** quando ativo, as consultas ao banco de dados são armazenadas na memória, aumentando significativamente a velocidade de carregamento das páginas.
- **Durações de TTL do cache:**
    - **Padrão:** duração de armazenamento dos dados gerais (horas).
    - **Listas:** duração do cache das listas de veículos e de reservas (minutos).
    - **Relatórios e gráficos:** com que frequência as estatísticas são atualizadas (minutos).
- **Limite de meta queries:** número máximo de meta queries por requisição. Manter esse valor baixo deixa o sistema mais leve.

---

### 🖼️ IMAGEM: CONFIGURAÇÕES DE SISTEMA E DESEMPENHO
*(Aba Configurações > Sistema e desempenho, configurações de cache e TTL)*

---

## 🛡️ Controle de IP e firewall

Aplique restrições por IP e por país para manter usuários mal-intencionados e bots de spam longe do seu sistema.

- **Lista de permissões:** adicione aqui os endereços IP do seu escritório ou da sua equipe de gestão para garantir que nunca sejam bloqueados.
- **Lista de bloqueio:** bloqueie permanentemente IPs mal-intencionados conhecidos.
- **Restrição por país:** adicione à lista de permitidos apenas os países que você atende (por exemplo, TR, DE) e bloqueie o resto do mundo com um único clique.

---

## 🔓 Regras de segurança avançadas

Regras de proteção integradas contra os tipos de ataque mais comuns que o sistema pode enfrentar:

- **Proteção contra força bruta:** bloqueia temporariamente contas após repetidas tentativas de senha incorreta.
- **Proteção contra SQL Injection e XSS:** higieniza os dados vindos de formulários para garantir a segurança do banco de dados.
- **Proteção contra CSRF:** bloqueia requisições forjadas e manipulação de formulários.

---

### 🖼️ IMAGEM: PAINEL DE SEGURANÇA E FIREWALL
*(Aba Configurações — interface de restrição de IP e regras de segurança)*

---

## 🚥 Limites de tráfego e controle de requisições (Limitação de taxa)

Defina limites por IP e por minuto para evitar o uso abusivo dos recursos do sistema.

| Tipo de limite | Descrição |
| :--- | :--- |
| **Limite global de requisições** | Limite total de chamadas que um usuário pode fazer às funções do plugin. |
| **Requisição de reserva** | Quantas novas tentativas de reserva podem ser feitas a partir de um IP por minuto? |
| **Requisição de pagamento** | Limita as tentativas no gateway de pagamento para evitar transações fraudulentas. |

---

## 🩺 Manutenção e status do sistema

Veja as informações principais do seu servidor em tempo real na seção **"Status do sistema"**, na parte inferior da página:
- Versões do PHP / WordPress
- Tipo de servidor (Apache, Nginx etc.)
- **Modo SQL:** verifica se você está executando no modo `High Performance` para obter o melhor desempenho.

### Resumo da seção
- O **cache de objetos** aumenta a velocidade e reduz a carga do banco de dados.
- A **Limitação de taxa** impede ataques de bots e tentativas de força bruta.
- As **regras de WAF** oferecem uma camada de segurança em nível de software.

### Histórico de alterações
| Data | Versão | Observação |
| :--- | :--- | :--- |
| 23.04.2026 | 4.27.2 | Tradução para o inglês adicionada. |
| 19.03.2026 | 4.21.2 | Guia de sistema, desempenho e segurança (WAF) criado. |
