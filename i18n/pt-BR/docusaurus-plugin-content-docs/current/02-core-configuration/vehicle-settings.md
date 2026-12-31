---
id: vehicle-settings
title: "Configurações de veículos"
sidebar_label: "Configurações de veículos"
sidebar_position: 6
slug: /core-configuration/vehicle-settings
---

![Versão](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Atualizado](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

A página Configurações de veículos é a central de controle onde você define tanto a estrutura de dados (transmissão, tipo de combustível, placa etc.) quanto o formato de apresentação dos veículos da sua frota. Ela é gerenciada em duas abas principais pelo menu **MHM Rentiva > Configurações de veículos**.

---

## 1. Definições de campos

Nesta aba, você determina quais campos de dados ficam ativos em cada cartão de veículo e página de detalhes, e quais são obrigatórios.

### 🏠 Detalhes do veículo
Gerencie os dados técnicos exibidos nos cartões de veículos e nas páginas de detalhes:
- **Detalhes básicos:** Preço diário, Placa, Modelo, Ano do modelo, Marca, Sinal e Status de disponibilidade.
- **Recursos e detalhes personalizados:** Quilometragem, Número de assentos, Tipo de transmissão, Cilindrada do motor, Cor, Número de portas e Tipo de combustível.

### ⚙️ Recursos do veículo
Selecione os itens de conforto com que os veículos estão equipados (Ar-condicionado, ABS, Direção hidráulica, Bluetooth etc.) e adicione recursos personalizados.

### 🎒 Equipamentos do veículo
Gerencie os acessórios físicos disponíveis no veículo (Estepe, Kit de primeiros socorros, Rastreador GPS etc.).

### ➕ Adição de campos personalizados
Quer adicionar um campo que não está predefinido no sistema? Digite o rótulo desejado na caixa "Nome do detalhe personalizado", selecione o tipo de dado (Texto, Número etc.) e crie seus próprios campos técnicos.

---

### 🖼️ IMAGEM: DEFINIÇÕES DE CAMPOS DO VEÍCULO
*(Captura de tela da aba MHM Rentiva > Configurações de veículos > Definições de campos)*

---

## 2. Opções de exibição

Esta aba controla o layout e a visibilidade dos campos que você definiu na interface do frontend (voltada ao usuário).

### 🔄 Itens visíveis do cartão e ordenação
- **Arrastar e soltar:** Determine quais informações aparecem primeiro nos cartões de veículos (página de listagem) arrastando e soltando os itens.
- **Ocultar:** Remova os itens que você não deseja da lista "Itens visíveis" clicando no botão `x` ao lado deles.

### 🌟 Recursos em destaque
Nas páginas de detalhes do veículo, independentemente da tabela de especificações técnicas, gerencie a ordem e a presença dos recursos destacados no topo (campos com ícones em destaque).

### 📊 Configurações da tabela de comparação
Quando um usuário utiliza o recurso de comparação de veículos, selecione individualmente quais detalhes, recursos ou equipamentos são comparados na tabela.

---

### 🖼️ IMAGEM: CONFIGURAÇÕES DE EXIBIÇÃO E ORDENAÇÃO
*(Captura de tela da aba MHM Rentiva > Configurações de veículos > Opções de exibição)*

---

## 💡 Notas técnicas e recomendações

:::important Segurança dos dados
Se você desativar um campo em "Definições de campos", os dados inseridos anteriormente para esse campo **não são excluídos** — eles apenas ficam ocultos para os usuários. Os dados voltam a aparecer quando você reativa o campo.
:::

- **Ordenação:** A ordenação por arrastar e soltar se aplica às tabelas de veículos, às visualizações em lista e às listas da página "Minha conta".
- **Ícones:** O sistema atribui automaticamente ícones adequados para recursos e equipamentos padrão.

### Resumo da seção
- **Definições de campos:** Determina quais dados são coletados.
- **Opções de exibição:** Determina como e em que ordem os dados são apresentados.
- **Campos personalizados:** Permite adicionar um número ilimitado de detalhes técnicos.

### Histórico de alterações
| Data | Versão | Nota |
| :--- | :--- | :--- |
| 23.04.2026 | 4.27.2 | Tradução para o inglês adicionada. |
| 19.03.2026 | 4.21.2 | Definições de campos e opções de exibição adicionadas em detalhes. |
| 26.02.2026 | 4.21.0 | Versão inicial criada. |
