---
id: features-usage-reading-order
title: "Roteiro de recursos e uso"
sidebar_label: "Ordem de leitura"
sidebar_position: 1
slug: /features-usage/reading-order
hide_table_of_contents: true
---

import Link from '@docusaurus/Link';

![Versão](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Documentação](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Atualizado](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

# 🚗 Roteiro de recursos e uso

Para aproveitar ao máximo tudo o que o MHM Rentiva oferece, recomendamos seguir a ordem operacional abaixo.

:::tip GUIA DE USO
Use os cartões categorizados abaixo para gerenciar suas operações diárias de aluguel, adicionar veículos e gerar relatórios.
:::

---

<div className="row">
  <div className="col col--6 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #0f766e' }}>
      <h3 className="cardTitle">🏎️ 1. Veículos e inventário</h3>
      <p className="cardDescription">Adição de veículos, gerenciamento de categorias, preços e configurações globais de veículos.</p>
      <Link className="button button--secondary button--block" to="/docs/features-usage/vehicles">Gerenciamento de veículos</Link>
    </div>
  </div>
  <div className="col col--6 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #3578e5' }}>
      <h3 className="cardTitle">📅 2. Acompanhamento de reservas</h3>
      <p className="cardDescription">Gerencie as solicitações recebidas, acompanhe o calendário e revise os detalhes das reservas.</p>
      <Link className="button button--secondary button--block" to="/docs/features-usage/bookings">Reservas</Link>
    </div>
  </div>
</div>

<div className="row">
  <div className="col col--6 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #e5ad24' }}>
      <h3 className="cardTitle">✨ 3. Serviços adicionais e VIP</h3>
      <p className="cardDescription">Serviços adicionais como cadeirinhas de bebê e seguro, além das definições de rotas de traslado VIP.</p>
      <Link className="button button--secondary button--block" to="/docs/features-usage/additional-services-usage">Serviços adicionais</Link>
    </div>
  </div>
  <div className="col col--6 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #df3c29' }}>
      <h3 className="cardTitle">💬 4. Clientes e comunicação</h3>
      <p className="cardDescription">Gerenciamento do portal do cliente, programa de fidelidade e sistema de mensagens interno.</p>
      <Link className="button button--secondary button--block" to="/docs/features-usage/customers">Gerenciamento de clientes</Link>
    </div>
  </div>
</div>

<div className="row">
  <div className="col col--12 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #8b5cf6' }}>
      <h3 className="cardTitle">📊 5. Relatórios e análises</h3>
      <p className="cardDescription">Gráficos de desempenho do negócio, relatórios de receita e exportação de dados.</p>
      <Link className="button button--secondary button--block" to="/docs/features-usage/reports">Relatórios e exportação</Link>
    </div>
  </div>
</div>

---

## 📈 Ciclo operacional

```mermaid
graph TD
    A[<b>1. Add Vehicle</b>] --> B[<b>2. Receive Booking</b>]
    B --> C[<b>3. Operations / Delivery</b>]
    C --> D[<b>4. Customer Relations</b>]
    D --> E[<b>5. Reporting & Analytics</b>]
    E --> A
    
    style A fill:#f0fdf4,stroke:#16a34a,stroke-width:2px
    style B fill:#eff6ff,stroke:#2563eb,stroke-width:2px
    style C fill:#fff1f2,stroke:#e11d48,stroke-width:2px
    style D fill:#faf5ff,stroke:#9333ea,stroke-width:2px
    style E fill:#fffbeb,stroke:#d97706,stroke-width:2px
```

---

### Resumo da seção
- Esta seção aborda os fluxos de trabalho do uso diário do plugin.
- O ciclo operacional foi pensado para um negócio de aluguel sustentável.

## Histórico de alterações
| Data | Versão | Observação |
|---|---|---|
| 23.04.2026 | 4.27.2 | Tradução para o inglês adicionada. |
| 21.03.2026 | 4.21.3 | Todos os links dos cartões (Veículos, Reservas, Serviços adicionais etc.) corrigidos para caminhos relativos. |
| 19.03.2026 | 4.21.2 | Roteiro de recursos e uso criado com design de cartões premium. |
