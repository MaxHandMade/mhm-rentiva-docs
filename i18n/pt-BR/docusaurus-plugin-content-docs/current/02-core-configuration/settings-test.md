---
id: settings-test
title: "Teste de configurações (testes de diagnóstico)"
sidebar_label: "Teste de configurações"
sidebar_position: 16
slug: /core-configuration/settings-test
---

![Versão](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Documentação](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Atualizado](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

A aba Teste de configurações é uma ferramenta de diagnóstico que verifica automaticamente se todas as partes do plugin (Banco de dados, E-mail, Sistema de arquivos, Integração com o WooCommerce etc.) estão configuradas corretamente. Acesse-a em **MHM Rentiva > Configurações > Teste de configurações**.

Ela garante que o seu sistema atenda a todos os requisitos após a instalação do plugin ou após alterações no servidor.

---

## 🩺 Categorias de teste abrangentes

O sistema realiza uma verificação aprofundada nas seguintes categorias principais:

- **Infraestrutura de e-mail:** conexão SMTP, nome do remetente dos e-mails, disponibilidade dos modelos e entregabilidade de mensagens de teste.
- **Permissões do sistema de arquivos:** verifica se arquivos CSS, JS e de log podem ser gravados nos diretórios designados (por exemplo, `/uploads/mhm-rentiva/`).
- **Configuração de segurança:** validade das chaves de autenticação e se os mecanismos de restrição por IP e a proteção contra força bruta estão ativos.
- **Integração com o WooCommerce:** verifica se os métodos de pagamento, as regras de impostos e a sincronização de produtos são totalmente compatíveis com o plugin.
- **Integridade interna do sistema:** adequação do SQL Mode para desempenho, versão do PHP e correção das configurações principais do WordPress (Fuso horário etc.).

---

### 🛡️ Resultados do relatório de diagnóstico

O significado de cada linha na tela do relatório:

| Ícone | Status | Descrição |
| :---: | :--- | :--- |
| ✅ | **APROVADO** | O componente do sistema em questão atende a todos os requisitos e está funcionando sem problemas. |
| ❌ | **FALHOU** | Um erro crítico de configuração (por exemplo, falta de permissão de gravação de arquivos). Precisa ser corrigido. |
| ⚠️ | **AVISO** | O sistema está operacional, mas recomenda-se uma melhoria de desempenho ou de configuração. |

---

### 🖼️ IMAGEM: RELATÓRIO DO TESTE DE CONFIGURAÇÕES
*(Configurações > aba Teste de configurações — lista de resultados do diagnóstico e tela de resumo do relatório)*

---

### Resumo da seção
- Execute este teste após cada alteração de configuração para uma **Solução rápida de problemas**.
- Compartilhe os resultados desta página com a nossa equipe antes de fazer **Solicitações de suporte**, para agilizar o processo de diagnóstico.
- Faça uma **Instalação segura** para garantir que os seus clientes não encontrem erros durante o processo de reserva.

### Histórico de alterações
| Data | Versão | Observação |
| :--- | :--- | :--- |
| 23.04.2026 | 4.27.2 | Tradução para o inglês adicionada. |
| 19.03.2026 | 4.21.2 | Documentação do Teste de configurações (diagnóstico) criada como página independente. |
