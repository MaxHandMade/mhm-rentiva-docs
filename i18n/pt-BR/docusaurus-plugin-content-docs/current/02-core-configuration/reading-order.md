---
id: core-configuration-reading-order
title: "Roteiro de configuração principal"
sidebar_label: "Ordem de leitura"
sidebar_position: 1
slug: /core-configuration/reading-order
hide_table_of_contents: true
---

import Link from '@docusaurus/Link';

![Versão](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Documentação](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Atualizado](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

# ⚙️ Roteiro de configuração principal

Depois de instalar o plugin, as configurações precisam ser definidas seguindo uma estrutura lógica para que os processos operacionais funcionem sem problemas. Esta seção aborda as etapas de configuração principais que formam o "coração" do sistema.

:::tip GUIA DE CONFIGURAÇÃO
Siga os cartões organizados por categoria abaixo para configurar o sistema por completo. Cada cartão oferece acesso rápido ao grupo de configurações correspondente.
:::

---

<div className="row">
  <div className="col col--4 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #0f766e' }}>
      <h3 className="cardTitle">🏢 1. Configurações gerais</h3>
      <p className="cardDescription">Defina as informações da empresa, a moeda e os modos de operação principais.</p>
      <Link className="button button--secondary button--block" to="/docs/core-configuration/settings">Configurações gerais</Link>
    </div>
  </div>
  <div className="col col--4 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #3578e5' }}>
      <h3 className="cardTitle">📅 2. Reserva</h3>
      <p className="cardDescription">Durações do aluguel, percentuais de sinal e comportamento das reservas.</p>
      <Link className="button button--secondary button--block" to="/docs/core-configuration/booking-settings">Reserva</Link>
    </div>
  </div>
  <div className="col col--4 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #e5ad24' }}>
      <h3 className="cardTitle">💳 3. Pagamentos</h3>
      <p className="cardDescription">Configure os gateways de pagamento do WooCommerce e as regras de cobrança.</p>
      <Link className="button button--secondary button--block" to="/docs/core-configuration/payments">Configurações de pagamento</Link>
    </div>
  </div>
</div>

<div className="row">
  <div className="col col--4 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #df3c29' }}>
      <h3 className="cardTitle">📧 4. Notificações</h3>
      <p className="cardDescription">Modelos de e-mail, configurações de SMTP e notificações automáticas.</p>
      <Link className="button button--secondary button--block" to="/docs/core-configuration/emails">Configurações de e-mail</Link>
    </div>
  </div>
  <div className="col col--4 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #6366f1' }}>
      <h3 className="cardTitle">🏎️ 5. Campos do veículo</h3>
      <p className="cardDescription">Dados técnicos (tipo de combustível, câmbio etc.) e definições de características do veículo.</p>
      <Link className="button button--secondary button--block" to="/docs/core-configuration/vehicle-settings">Configurações de veículos</Link>
    </div>
  </div>
  <div className="col col--4 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #ec4899' }}>
      <h3 className="cardTitle">🔑 6. Licença</h3>
      <p className="cardDescription">Ative sua chave para desbloquear os recursos Pro.</p>
      <Link className="button button--secondary button--block" to="/docs/core-configuration/license">Gerenciamento de licença</Link>
    </div>
  </div>
</div>

<div className="row">
  <div className="col col--6 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #8b5cf6' }}>
      <h3 className="cardTitle">⚡ 7. Sistema e desempenho</h3>
      <p className="cardDescription">Cache, regras de segurança e verificações de integridade do sistema.</p>
      <Link className="button button--secondary button--block" to="/docs/core-configuration/system-performance">Sistema e velocidade</Link>
    </div>
  </div>
  <div className="col col--6 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #10b981' }}>
      <h3 className="cardTitle">🛠️ 8. Manutenção e ferramentas</h3>
      <p className="cardDescription">Limpeza do banco de dados, monitoramento do cron e ferramentas de diagnóstico.</p>
      <Link className="button button--secondary button--block" to="/docs/core-configuration/maintenance">Página de manutenção</Link>
    </div>
  </div>
</div>

---

## 📈 Diagrama do fluxo de configuração

```mermaid
graph TD
    Start((START)) --> GS[1. General Settings]
    GS --> BS[2. Booking Management]
    BS --> PS[3. Payment Settings]
    PS --> ES[4. Email Gateways]
    ES --> AS[5. Vehicle Fields]
    AS --> LZ[6. License Activation]
    LZ --> SP[7. System & Security]
    SP --> UT[8. Maintenance & Diagnostics]
    UT --> End((COMPLETE))
```

---

### Resumo da seção
- Definir as configurações na ordem correta evita conflitos no sistema.
- Recomendamos validar o sistema ao final com as ferramentas de **Manutenção e diagnóstico**.

## Histórico de alterações
| Data | Versão | Observação |
|---|---|---|
| 23.04.2026 | 4.27.2 | Tradução para o inglês adicionada. |
| 19.03.2026 | 4.21.2 | Roteiro de configuração principal criado com design de cartões premium. |
