---
id: vehicle-settings-usage
title: "Configurações globais de veículos"
sidebar_label: "Configurações de veículos"
sidebar_position: 5
slug: /features-usage/vehicle-settings
---

![Versão](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Atualizado](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

As Configurações globais de veículos permitem que você gerencie os comportamentos comuns de todos os veículos do sistema, os campos de dados exibidos e as listas de equipamentos. Acesse-as em **MHM Rentiva > Configurações de veículos**.

---

## Definições de campos

Esta aba é o ponto central de gerenciamento de todos os campos de dados que formam a identidade técnica de um veículo.

### 1. Detalhes do veículo
Use o botão "Editar nomes" para traduzir ou renomear os campos predefinidos, como **Preço diário, Ano do modelo, Placa, Marca, Modelo, Sinal**.
- **Adicionar detalhe personalizado:** adicione novos campos de dados em formato Texto ou Número além dos campos padrão (por exemplo, "Registro de danos", "Tipo de seguro").

### 2. Características do veículo
Equipamentos de conforto e segurança, como Ar-condicionado, ABS e Bluetooth. Adicione novos equipamentos à sua lista no campo "Nome da característica personalizada".

### 3. Equipamentos do veículo
Equipamentos físicos, como Estepe e Kit de primeiros socorros, são definidos aqui.

---

## Opções de exibição

Nesta aba, controle onde e como os campos que você definiu aparecem no frontend.

### Itens visíveis no card (arrastar e soltar)
Defina, usando arrastar e soltar, quais dados técnicos são exibidos nos cards de listagem de veículos (Grade/Lista) nos resultados de busca.
- **Ordenação:** arraste os itens para cima ou para baixo para alterar a ordem de prioridade (por exemplo, primeiro Tipo de combustível, depois Câmbio).
- **Ocultação:** solte um item na coluna da direita (Itens disponíveis) para torná-lo passivo e ocultá-lo do card.

### Especificações em destaque nos detalhes do veículo
No topo da página do veículo, selecione as 4–5 especificações mais importantes (por exemplo, Número de assentos, Câmbio, Ar-condicionado) que você quer que o cliente veja à primeira vista.

### Configurações da tabela de comparação de veículos
Quando os clientes comparam vários veículos, use a lista de seleção para escolher quais Detalhes, Características e Equipamentos aparecem na tabela de comparação.
- **Ações em massa:** use "Selecionar todos" para incluir todos os equipamentos na tabela de comparação.

<div style={{ border: '1px solid #e5e7eb', padding: '20px', borderRadius: '8px', background: '#f9fafb', marginBottom: '20px' }}>
  <strong>IMAGEM: OPÇÕES DE EXIBIÇÃO E CONFIGURAÇÕES DO CARD</strong><br/>
  <em>mhm-rentiva-display-options-drag-drop</em>
</div>

---

### Resumo da seção
- Estruture seu banco de dados com as **Definições de campos**.
- Otimize o design e a experiência do usuário com as **Opções de exibição**.
- Personalize as visualizações de lista sem escrever código usando a interface de **arrastar e soltar**.

### Histórico de alterações
| Data | Versão | Nota |
| :--- | :--- | :--- |
| 23.04.2026 | 4.27.2 | Documentação sincronizada com a versão atual do plugin. |
| 19.03.2026 | 4.21.2 | Configurações de Opções de exibição e de arrastar e soltar detalhadas com base na interface real. |
| 26.02.2026 | 4.21.0 | Versão inicial criada. |
