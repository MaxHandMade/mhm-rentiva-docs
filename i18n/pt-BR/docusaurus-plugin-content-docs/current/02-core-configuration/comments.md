---
id: comments
title: "Avaliações e classificações (Configurações)"
sidebar_label: "Avaliações"
sidebar_position: 7
slug: /core-configuration/comments
---

![Versão](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Documentação](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Atualizado](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

A aba Avaliações é a central para gerenciar o feedback dos clientes, as classificações e a proteção contra spam após uma experiência de aluguel de veículo. Acesse-a em **MHM Rentiva > Configurações > Avaliações**.

---

## ⚙️ Configuração geral

As regras básicas de funcionamento do sistema de avaliações são definidas aqui:

- **Aprovar avaliações automaticamente:** quando marcada, as avaliações são publicadas imediatamente, sem passar pela moderação do administrador.
- **Login obrigatório:** restringe o envio de avaliações apenas a usuários conectados.
- **Permitir avaliações de visitantes:** permite que usuários não cadastrados enviem uma avaliação com o nome e o e-mail.

---

## 🎨 Configurações de exibição

Preferências de exibição no frontend:

- **Avaliações por página:** quantas avaliações são listadas em uma única página (por exemplo, 10).
- **Mostrar classificações:** ativa ou desativa o sistema de classificação por estrelas.
- **Mostrar avatares:** exibe as fotos de perfil dos usuários (Gravatar).
- **Editar e excluir:** permite que os usuários editem ou excluam as próprias avaliações dentro de um período especificado (minutos).

---

## 🛡️ Spam e segurança

Protege o sistema contra conteúdo malicioso e bots:

- **Proteção contra spam:** ativa o sistema de filtragem inteligente.
- **Ativar limite de frequência:** impede que um único usuário envie avaliações demais em um curto período (por exemplo, um limite de 1 avaliação por minuto).
- **Palavras bloqueadas:** uma lista negra de palavras que bloqueiam automaticamente o conteúdo se forem encontradas em uma avaliação. Adicione as entradas separadas por vírgulas (por exemplo, spam, casino, viagra).

---

### 🖼️ IMAGEM: PAINEL DE CONFIGURAÇÕES DE AVALIAÇÕES
*(Aba Configurações > Avaliações, grupos de configurações em estrutura de acordeão)*

---

## ⚡ Cache e desempenho

Usado para reduzir a carga do banco de dados em sites com muito tráfego:

- **Ativar cache de avaliações:** armazena as listas de avaliações em memória temporária.
- **Duração do cache (minutos):** por quanto tempo as listas permanecem atualizadas (por exemplo, 5 min).

---

### Resumo da seção
- Use o **processo de aprovação** para monitorar a qualidade do conteúdo.
- Use os **filtros de spam** para manter a área de feedback limpa.
- Use o **sistema de classificação** para oferecer prova social a outros clientes.

### Histórico de alterações
| Data | Versão | Observação |
| :--- | :--- | :--- |
| 23.04.2026 | 4.27.2 | Tradução para o inglês adicionada. |
| 19.03.2026 | 4.21.2 | Documentação de Avaliações (Configurações) criada com base na captura de tela do painel e na análise do código. |
