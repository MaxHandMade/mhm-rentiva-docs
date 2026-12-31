---
id: framework-architecture
title: "Arquitetura do framework de aluguel (Leasing Framework)"
sidebar_label: "Arquitetura e personalização"
sidebar_position: 2
---

![Versão](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Atualizado](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Objetivo
Esta página explica como o MHM Rentiva gerencia seu modelo de ativos de aluguel, as diferenças técnicas entre as versões Lite e Pro e o sistema flexível de atributos.
:::

# 🏗️ Arquitetura do framework de aluguel

O MHM Rentiva não é apenas um plugin de aluguel de veículos; é um **framework de aluguel** flexível que pode ser personalizado para carros, bicicletas, barcos ou ativos de aluguel semelhantes.

## 🛠️ Arquitetura modular (Lite vs Pro)

O Lite não tem camada de licenciamento. A antiga classe `MHMRentiva\Admin\Licensing\Mode` foi removida do Lite na versão 5.2.0 e, com ela, todos os limites de capacidade: o Lite **não tem limites de veículos, reservas, clientes, galeria ou serviços adicionais**.

O licenciamento existe apenas no complemento MHM Rentiva Pro. O Pro verifica sua própria trava, `MHMRentiva\Pro\Edition`, antes de registrar cada um de seus módulos.

### 📊 Recursos da licença Pro
| Módulo Pro | Trava |
| :--- | :--- |
| Marketplace de fornecedores, repasses, relatórios de fornecedores, ciclo de vida dos anúncios | `Edition::canUseVendorMarketplace()` (recurso de licença `vendor_marketplace`) |
| Mensagens | `Edition::canUseMessages()` (`messaging`) |
| Relatórios | `Edition::canUseAdvancedReports()` (`advanced_reports`) |
| Exportação ampliada (CSV e JSON) | `Edition::canUseExport()` (`export`) |
| Ferramentas de LGPD/GDPR | `Edition::canUseGdpr()` (`gdpr_tools`) |
| Traslado VIP | `Edition::isPro()` (qualquer licença ativa) |

O servidor de licenças também emite `full_rest_api` e `custom_emails`, mas nenhum código os lê: eles não desbloqueiam nada.

---

## 🧬 Separação entre núcleo e atributos

A plataforma divide os dados em dois grupos principais, de acordo com a prioridade operacional:

### 1. Campos principais
:::danger Não podem ser excluídos / desativados
Esses campos são obrigatórios para o mecanismo de cálculo de preços, reservas e faturamento do sistema.
:::
- **Preços:** preço base diário e alíquotas de impostos.
- **Disponibilidade:** controle de estoque baseado em calendário.
- **Identidade do ativo:** placa, número de série ou ID exclusivo.

### 2. Campos de atributos
:::tip Personalizáveis
Campos que podem ser adicionados ou removidos completamente de acordo com o modelo de negócio.
:::
- **Detalhes do ativo:** tipo de combustível, câmbio, número de assentos.
- **Parâmetros extras:** campos gerenciados por meio de `MHMRentiva\Core\Attribute\AllowlistRegistry` e utilizáveis como parâmetros em shortcodes.

---

## 🧩 Flexibilidade dos módulos (Clean Slate)

O plugin adota uma política de **"Clean Slate"** (tela limpa). Isso permite que você simplifique a interface desativando os recursos de que não precisa:

- **Configurações do plugin:** campos não utilizados podem ser ocultados nas abas em `MHM Rentiva > Settings`.
- **Pipeline da interface:** quando um campo é ocultado, ele é removido automaticamente tanto dos formulários do painel administrativo quanto da tabela de especificações no front-end.

## Resumo da seção
- O sistema aplica limites por meio da classe `Mode`.
- O **Pro** remove todos os limites técnicos, permitindo escalabilidade ilimitada.
- A arquitetura se adapta a modelos de aluguel além de veículos (alterando os atributos técnicos).

## Registro de alterações
| Data | Versão | Observação |
|---|---|---|
| 09.11.2026 | 6.3.1 | Correção: a tabela de capacidade do Lite (3 veículos, 50 reservas…) foi removida; esses limites e a classe `Mode` saíram do Lite na versão 5.2.0. Em seu lugar, são listadas as travas `Edition` do Pro e seus recursos de licença. |
| 23.04.2026 | 4.27.2 | Tradução para o inglês adicionada. |
| 19.03.2026 | 4.21.2 | Página atualizada com os limites Lite/Pro e detalhes atuais da arquitetura. |
