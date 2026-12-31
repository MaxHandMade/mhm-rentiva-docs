---
id: vendor-overview
title: "Economia e gerenciamento de fornecedores"
sidebar_label: "Visão geral"
sidebar_position: 1
hide_table_of_contents: true
---

import Link from '@docusaurus/Link';

![Versão](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Atualizado](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Recurso Pro
Esta página documenta um recurso do complemento **MHM Rentiva Pro**. Ele não faz parte da edição gratuita
Lite no WordPress.org e exige o Pro instalado junto com o Lite, além de uma licença válida.
Consulte [Edições — Lite vs Pro](/docs/) para ver a divisão completa ou adquira o Pro em [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

# 🤝 Economia e gerenciamento de fornecedores

A central de documentação que abrange o ciclo de vida, as operações financeiras e as regras do marketplace para fornecedores que alugam veículos pelo portal do MHM Rentiva.

:::tip GERENCIAMENTO DE FORNECEDORES
Use os cartões abaixo para encontrar informações detalhadas sobre a cadastro de fornecedores, os processos de repasse e os padrões de segurança.
:::

---

<div className="row">
  <div className="col col--6 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #0f766e' }}>
      <h3 className="cardTitle">🚀 Cadastro de fornecedores</h3>
      <p className="cardDescription">Cadastro de novos fornecedores, aprovação de perfil e um guia para enviar veículos ao sistema.</p>
      <Link className="button button--secondary button--block" to="/docs/vendor/onboarding">Guia de cadastro</Link>
    </div>
  </div>
  <div className="col col--6 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #3578e5' }}>
      <h3 className="cardTitle">💳 Repasse e livro-razão</h3>
      <p className="cardDescription">Registros do livro-razão financeiro, solicitações de repasse e gerenciamento de períodos de pagamento.</p>
      <Link className="button button--secondary button--block" to="/docs/vendor/payouts-ledger">Detalhes financeiros</Link>
    </div>
  </div>
</div>

<div className="row">
  <div className="col col--6 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #e5ad24' }}>
      <h3 className="cardTitle">📊 Análises e desempenho</h3>
      <p className="cardDescription">Estatísticas de receita por fornecedor, taxas de ocupação dos veículos e dados de desempenho.</p>
      <Link className="button button--secondary button--block" to="/docs/vendor/analytics">Estatísticas de fornecedores</Link>
    </div>
  </div>
  <div className="col col--6 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #df3c29' }}>
      <h3 className="cardTitle">🛡️ Segurança e privacidade</h3>
      <p className="cardDescription">Proteção de dados pessoais, contratos com fornecedores e protocolos de transação segura.</p>
      <Link className="button button--secondary button--block" to="/docs/vendor/security-privacy">Guia de segurança</Link>
    </div>
  </div>
</div>

---

<div className="row">
  <div className="col col--6 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #7c3aed' }}>
      <h3 className="cardTitle">💰 Sistema de anúncios pagos</h3>
      <p className="cardDescription">Taxa de anúncio baseada no WooCommerce: barreira de pagamento para novos veículos, renovações e republicações.</p>
      <Link className="button button--secondary button--block" to="/docs/vendor/vendor-management#-paid-listing-system-v4241">Detalhes da taxa de anúncio</Link>
    </div>
  </div>
  <div className="col col--6 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #059669' }}>
      <h3 className="cardTitle">🔄 Ciclo de vida do veículo</h3>
      <p className="cardDescription">Período de anúncio de 90 dias, pausa, renovação, retirada do anúncio e pontuação de confiabilidade.</p>
      <Link className="button button--secondary button--block" to="/docs/vendor/vendor-management#-vehicle-lifecycle-management-v4240">Detalhes do ciclo de vida</Link>
    </div>
  </div>
</div>

## 🔝 Referências rápidas
- 💰 [Como criar uma solicitação de repasse?](/docs/vendor/payout-requests)
- 🏢 [O painel do fornecedor: o que os fornecedores veem](/docs/vendor/vendor-management#vendor-panel)
- 🛠️ [Tela de gerenciamento de fornecedores: advertências, suspensão, banimentos](/docs/vendor/vendor-management#vendor-management-screen)
- 💵 [Comissão e o valor restante](/docs/vendor/vendor-management#commission-and-the-remainder)
- 💳 [Sistema de anúncios pagos](/docs/vendor/vendor-management#-paid-listing-system-v4241)

---

### Resumo da seção
- Esta seção define a ponte comercial e técnica entre o administrador e o fornecedor.
- Todas as transações financeiras são registradas no **MHM Ledger**, que só permite acréscimos.
- Os fornecedores trabalham no painel do fornecedor; você gerencia inscrições, advertências, repasses e banimentos em **MHM Rentiva > Gerenciamento de fornecedores** e **MHM Rentiva > Solicitações de repasse**.

## Histórico de alterações
| Data | Versão | Observação |
|---|---|---|
| 01.12.2026 | Pro 6.7.0 | As referências rápidas agora levam ao painel do fornecedor reformulado e à tela Gerenciamento de fornecedores. |
| 23.04.2026 | 4.27.2 | Tradução para o inglês adicionada. |
| 01.04.2026 | 4.24.1 | Cartões Sistema de anúncios pagos e Ciclo de vida do veículo adicionados. Referências rápidas atualizadas. |
| 28.03.2026 | 4.23.1 | Selo de versão atualizado; referências ao redesenho do formulário de fornecedor e à migração para SelectWoo da v4.23.1. |
| 26.03.2026 | 4.23.0 | Selo de versão atualizado; referências à arquitetura de locais de traslado da v4.23.0. |
| 19.03.2026 | 4.21.2 | Página de visão geral com design de cartões premium criada para a categoria de fornecedores. |
