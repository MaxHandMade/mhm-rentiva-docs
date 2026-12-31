---
id: vehicle-management
title: "Gerenciamento de veículos (Configurações)"
sidebar_label: "Gerenciamento de veículos"
sidebar_position: 2
slug: /core-configuration/vehicle-management
---

![Versão](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Atualizado](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

A aba Gerenciamento de veículos contém as regras de reserva da sua frota: por quanto tempo, com quanta antecedência e onde um veículo pode ser alugado. Acesse-a em **MHM Rentiva > Configurações > Gerenciamento de veículos**.

---

## 💰 Os preços ficam no calendário de preços

Desde a versão 6.7.0, esta aba não tem campos de preço. O multiplicador de preço base, os multiplicadores por dia da semana (o antigo multiplicador de fim de semana), as temporadas e os períodos especiais ficam em uma única página: [Calendário de preços](../03-features-usage/pricing-calendar.md). Seus valores antigos foram transferidos para lá pela atualização; os preços não mudaram.

Os impostos vêm do WooCommerce (**WooCommerce > Configurações > Imposto**).

---

## 📅 Configurações de disponibilidade de veículos

Aqui são definidas as regras que determinam por quanto tempo e em quais condições os clientes podem alugar veículos.

- **Duração mínima / máxima do aluguel:** O número mínimo e máximo de dias pelos quais os veículos podem ser alugados (Padrão: 1 – 30 dias). A regra é verificada no formulário de reserva, no carrinho e no checkout, em reservas manuais e quando você edita uma reserva. A equipe pode abrir uma exceção, consulte [Reservas](../03-features-usage/bookings.md).
- **Dias de antecedência para reserva:** Com quanta antecedência, a partir de hoje, os clientes podem fazer uma reserva (ex.: 365 dias).
- **Permitir reserva no mesmo dia:** Quando marcada, os clientes podem criar uma solicitação de reserva para o dia atual (aluguel emergencial).
- **Local de aluguel padrão (alternativo):** Se nenhum local específico estiver definido para um veículo ou para o proprietário do veículo (fornecedor), o sistema usa este local "alternativo".

**Dias de antecedência para reserva** e **Permitir reserva no mesmo dia** são verificados pelo servidor desde a versão 6.8.0, não apenas pelo calendário: no formulário de reserva, no preço, nas respostas de disponibilidade (incluindo REST), na busca, e no carrinho e no checkout. Um aluguel que ficou no carrinho até uma data em que não é mais permitido é removido com uma mensagem. Uma reserva já feita dentro do prazo, e que ainda mantém suas datas, ainda pode ser paga. Os traslados não são afetados.

Uma reserva que sua equipe insere na tela de reservas **não** é limitada. Um administrador do site que usa o formulário público de reserva é limitado como qualquer visitante.

---

### Resumo da seção
- Defina os preços no [Calendário de preços](../03-features-usage/pricing-calendar.md).
- Use os **Limites de disponibilidade** para definir seus limites operacionais (mín./máx. de dias).

### Histórico de alterações
| Data | Versão | Observação |
| :--- | :--- | :--- |
| 27.12.2026 | 6.8.0 | As regras de reserva no mesmo dia e de antecedência são verificadas pelo servidor em todos os caminhos do cliente. |
| 23.12.2026 | 6.7.0 | Os campos de preço foram movidos para o calendário de preços; os limites de dias de aluguel são verificados em todos os caminhos. |
| 23.04.2026 | 4.27.2 | Tradução para o inglês adicionada. |
| 19.03.2026 | 4.21.2 | Documentação de Gerenciamento de veículos (Configurações) criada com base em captura de tela do painel e análise de código. |
