---
id: additional-services-usage
title: "Gerenciamento de serviços adicionais"
sidebar_label: "Serviços adicionais"
sidebar_position: 9
---

![Versão](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Documentação](https://img.shields.io/badge/docs-usage_guide-0f766e?style=flat-square) ![Atualizado](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

Serviços adicionais é a área de gerenciamento onde você define produtos que agregam valor extra às reservas de aluguel de veículos (Cadeirinha de Bebê, GPS, Seguro Completo, Bagagem Portuária etc.). Acesse esta seção em **MHM Rentiva > Serviços adicionais**.

Esses serviços são somados ao total da reserva e melhoram a eficiência operacional.

---

## 🧺 Criando um novo serviço adicional

Ao adicionar um produto ou serviço, os seguintes parâmetros são configurados:

- **Nome do serviço:** O nome que o cliente vê no carrinho (ex.: Cadeirinha de Bebê).
- **Descrição:** Informações detalhadas sobre o produto e suas condições de uso.
- **Preços:**
    - **Preço diário:** Cobrado por cada dia do aluguel (ex.: $50 / dia).
    - **Preço fixo:** Cobrado uma única vez por reserva (ex.: Pacote de Seguro $500).
- **Serviço obrigatório:** Quando marcado, o cliente não consegue concluir uma reserva sem este serviço (ex.: Seguro Padrão).
- **Quantidade máxima:** Quantas unidades podem ser selecionadas para um único veículo (ex.: no máx. 2 Cadeirinhas de Bebê). Isso também se aplica aos serviços adicionais de traslado: o seletor do traslado permite que o cliente escolha até essa quantidade.

---

### 🖼️ IMAGEM: GERENCIAMENTO DE SERVIÇOS ADICIONAIS
*(Lista de serviços adicionais e configurações de preço)*

---

## 🚘 Compatibilidade com veículos (atribuição)

Nem todos os serviços podem ser adequados para todos os veículos.
- **Específico por veículo:** Você pode definir um serviço de bagagem para 8–9 pessoas exclusivamente para o grupo "Micro-ônibus".
- **Atribuição global:** Alguns serviços (ex.: Autorização de Saída Internacional) são aplicados automaticamente a toda a frota.

---

## 🛒 Seleção pelo cliente e gerenciamento do carrinho

O cliente vê esses serviços como uma lista na página de detalhes do veículo ou na etapa de finalização da compra.
- **Cálculo em tempo real:** Quando um serviço adicional é selecionado, o valor total é atualizado instantaneamente via Ajax.
- **Resumo:** Os serviços adicionais selecionados são discriminados tanto no e-mail do cliente quanto no registro da reserva no painel administrativo.

---

---

## 🆕 v4.36.0 — Contexto e tipo de preço

A partir da v4.36.0, todo serviço adicional tem dois novos campos na tela de edição:

### Contexto (taxonomia `mhmrentiva_addon_context`)

Uma metabox de opções no painel lateral com três opções:

| Contexto | Significado |
| :--- | :--- |
| **Somente aluguel** | Exibido apenas no fluxo de reserva de aluguel |
| **Somente traslado** | Exibido apenas no fluxo de reserva de traslado (seletor em modal) |
| **Ambos** | Exibido nos dois fluxos |

(Pro) Abaixo da caixa **Contextos**, a tela de edição do serviço adicional também tem a opção **Cadeirinha: em um traslado com crianças, já vem marcada**. Quando ativada, o serviço adicional já vem marcado em um traslado com crianças e o cliente pode desmarcá-lo. **Observação para o cliente** é o texto exibido junto com ele; deixe em branco para exibir a observação padrão sobre cadeirinhas.

- **Padrão:** `Rental only` (os serviços adicionais existentes são migrados automaticamente para este valor na atualização)
- **Onde o cliente vê:**
    - Aluguel: as caixas de seleção existentes no formulário de reserva. Em um celular, um serviço adicional com quantidade (uma cadeirinha, por exemplo) mantém seu nome em uma linha, e o seletor de quantidade passa para uma segunda linha quando a linha é estreita.
    - Traslado: uma indicação "+ N serviços adicionais disponíveis" acima do botão "Adicionar ao carrinho" em cada cartão de resultado da busca; clicar no botão abre um seletor em modal

A **Observação para o cliente** da cadeirinha mantém as barras invertidas ao ser salva; por exemplo, `Isofix\Group 1` permanece como foi digitado (desde o Pro 6.8.1).

### Tipo de preço (post meta `_mhmrentiva_addon_pricing_type`)

Um campo de seleção na metabox principal com três opções:

| Tipo | Cálculo | Válido em |
| :--- | :--- | :--- |
| **Por reserva (fixo)** | `mhmrentiva_addon_price` (fixo) | Ambos os contextos |
| **Por dia** | `addon_price × rental_days` | Aluguel |
| **Por passageiro** | `addon_price × (adults + children)` | Traslado |

- **Padrão:** `Per booking (fixed)` (os serviços adicionais existentes são migrados automaticamente)
- **Interface administrativa dinâmica:** quando você altera a opção de Contexto, o campo de seleção Tipo de preço desativa as opções incompatíveis com um sufixo `(incompatible with context)`. Funciona via JS, sem necessidade de salvar para visualizar.
- **Proteção no servidor:** se, de alguma forma, um contorno do JS salvar uma combinação inválida (ex.: `Rental only` + `Per passenger`), o servidor redefine o tipo de preço para `Per booking` e exibe um aviso administrativo.

### Pré-visualização do modal de traslado

Quando um cliente clica em "Adicionar ao carrinho" em um resultado de busca de traslado e existe pelo menos um serviço adicional com contexto de traslado:

```
┌─ Modal ──────────────────────────────────┐
│ Add-ons for your VIP transfer            │
│ İstanbul Havalimanı ➝ Taksim Ofis        │
├──────────────────────────────────────────┤
│ ☑ Welcome Banner (required)  +30 ₺       │
│ ☐ Child Seat                  +25 ₺      │
│ ☐ VIP Assistant   +15 ₺ × 3 yolcu = 45 ₺ │
├──────────────────────────────────────────┤
│ Vehicle 280 ₺ + add-ons 95 ₺ = 375 ₺     │
│           [ Cancel ]   [ Add to cart ]   │
└──────────────────────────────────────────┘
```

- Os serviços adicionais obrigatórios aparecem no topo, pré-marcados e bloqueados.
- O total é atualizado em tempo real conforme o cliente marca ou desmarca as caixas de seleção.
- "Cancelar" volta atrás sem enviar nada; "Adicionar ao carrinho" envia a seleção junto com os dados do traslado existentes.
- Se nenhum serviço adicional com contexto de traslado estiver configurado, o modal não é exibido e o comportamento atual de adição direta permanece inalterado.

### Migração

No primeiro `init` após a atualização para a v4.36.0, todo registro legado `vehicle_addon` recebe automaticamente:
- `addon_context = rental`
- `_mhmrentiva_addon_pricing_type = per_booking`

Isso é **idempotente** — uma alteração manual feita pelo operador (mudar o contexto para `transfer` ou o tipo de preço para `per_day`) nunca é sobrescrita nas inicializações seguintes. A migração é controlada por um sinalizador de opção interno.

### Sem limite de serviços adicionais

O Lite **não tem limite no número de serviços adicionais**. Publique quantos precisar; o Pro não altera isso.

---

### Resumo da seção
- Ofereça opções variadas de serviços para criar **Fontes de receita adicionais**.
- Cubra seus custos com **Estratégias de preço** (diário / fixo / por reserva / por passageiro).
- Use a **Apresentação específica por veículo** e a **Segmentação por contexto** para exibir os serviços adicionais certos no fluxo certo.
- Clientes de traslado veem um **seletor em modal** objetivo, com totais em tempo real que consideram os multiplicadores.

### Registro de alterações
| Data | Versão | Observação |
| :--- | :--- | :--- |
| 15.12.2026 | Pro 6.8.1 | A observação da cadeirinha mantém as barras invertidas ao ser salva. |
| 01.12.2026 | 6.5.0 | Layout no celular de um serviço adicional com quantidade. |
| 09.11.2026 | 6.3.1 | Correção: a observação "o Lite limita a 4 serviços adicionais publicados" foi removida. O Lite não tem limite de serviços adicionais. |
| 29.04.2026 | 4.36.0 | Adicionada a taxonomia `mhmrentiva_addon_context` (aluguel / traslado / ambos) e `_mhmrentiva_addon_pricing_type` (per_booking / per_day / per_passenger). Seletor em modal para traslado com total em tempo real. Migração idempotente de dados. |
| 19.03.2026 | 4.21.2 | Guia de uso de serviços adicionais criado. |
