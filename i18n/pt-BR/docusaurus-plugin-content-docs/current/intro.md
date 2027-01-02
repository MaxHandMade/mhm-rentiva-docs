---
slug: /
sidebar_position: 0
title: "Boas-vindas"
hide_table_of_contents: true
---

import Link from '@docusaurus/Link';

![Versão](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Documentação](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Atualizado](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

# Documentação do MHM Rentiva

Boas-vindas à central de documentação oficial do **MHM Rentiva** — o plugin para WordPress que leva suas operações de aluguel de veículos a um nível profissional. Esta central oferece um guia completo tanto para proprietários de sites quanto para desenvolvedores.

:::tip Acesso rápido
Procurando um recurso específico? Use as categorias principais abaixo para ir direto às informações de que você precisa.
:::

## Edições — Lite x Pro

**MHM Rentiva (Lite)** é a edição gratuita publicada no WordPress.org. Ela cobre todo o núcleo de aluguel — gestão da frota, disponibilidade, reservas, clientes, checkout do WooCommerce, notificações por e-mail, as páginas da conta do cliente e todos os shortcodes, blocos e widgets do Elementor — **sem limites de veículos, reservas ou anúncios, sem recursos temporários e sem telas bloqueadas**. Ela vem totalmente traduzida para nove idiomas (turco, alemão, espanhol, francês, italiano, português do Brasil, holandês, polonês e russo): a interface, os avisos e os e-mails.

**MHM Rentiva Pro** é um *complemento pago separado* instalado junto com o Lite. Ele não substitui o Lite; ele adiciona por cima a camada de marketplace, traslados e conformidade:

| Recurso exclusivo do Pro | O que abrange |
| --- | --- |
| **Marketplace com vários fornecedores** | Cadastro e aprovação de fornecedores, painel do fornecedor, anúncios dos fornecedores |
| **Repasses, comissão e livro-razão dos fornecedores** | Apuração de comissões, compensação, aprovação de repasses, livro-razão |
| **Denúncias e disputas de fornecedores** | Denúncias de fornecedores para o administrador e o fluxo de recurso |
| **Traslados VIP + rotas baseadas em locais** | Busca/resultados de traslados, gestão de rotas, rotas populares |
| **Mensagens com clientes** | Conversas entre administrador ↔ cliente |
| **Relatórios avançados** | Relatórios ampliados além do painel do Lite |
| **Tela de exportação dedicada** | A página de administração de exportação independente |
| **Ferramentas de LGPD/GDPR e retenção de dados** | Exportação/exclusão de dados, consentimento, cron de retenção |

:::info Como saber qual é qual
Toda página da documentação que descreve um recurso do Pro traz um selo **![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square)** no topo. As páginas sem ele documentam funcionalidades do Lite que funcionam na edição gratuita.

Os recursos do Pro dependem de uma **licença válida**, e não ficam apenas ocultos — com o Pro instalado, mas sem licença, essas telas permanecem desativadas. O Pro está disponível em [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

---

<div className="row">
  <div className="col col--6 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #0f766e' }}>
      <h3 className="cardTitle">🚀 Primeiros passos</h3>
      <p className="cardDescription">Coloque o sistema em funcionamento em minutos. Um roteiro passo a passo para requisitos, ativação e configuração inicial.</p>
      <Link className="button button--secondary button--block" to="/docs/getting-started/reading-order">Comece agora</Link>
    </div>
  </div>
  <div className="col col--6 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #3578e5' }}>
      <h3 className="cardTitle">⚙️ Configuração principal</h3>
      <p className="cardDescription">Configurações gerais, gateways de pagamento do WooCommerce, configuração de impostos e sistemas de notificação por e-mail.</p>
      <Link className="button button--secondary button--block" to="/docs/core-configuration/settings">Definir configurações</Link>
    </div>
  </div>
</div>

<div className="row">
  <div className="col col--6 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #e5ad24' }}>
      <h3 className="cardTitle">🚗 Recursos e uso</h3>
      <p className="cardDescription">Aproveite ao máximo a gestão de veículos, o acompanhamento de reservas, o portal do cliente e os módulos de relatórios.</p>
      <Link className="button button--secondary button--block" to="/docs/features-usage/reading-order">Guia do usuário</Link>
    </div>
  </div>
  <div className="col col--6 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #df3c29' }}>
      <h3 className="cardTitle">💻 Guia do desenvolvedor</h3>
      <p className="cardDescription">Referências da REST API, listas de hooks/filtros e esquema do banco de dados para quem deseja personalizar o plugin.</p>
      <Link className="button button--secondary button--block" to="/docs/developer/reading-order">Detalhes técnicos</Link>
    </div>
  </div>
</div>

---

## 🔝 Tópicos populares
Procurando uma resposta rápida? Navegue pelos tópicos mais visitados:

- 💳 [Integração de pagamento do WooCommerce](./core-configuration/payments)
- 📧 [Personalizando modelos de e-mail](./core-configuration/emails)
- 🏎️ [Adicionando veículos e calendário de disponibilidade](./features-usage/vehicles)
- 🧩 [Referência de shortcodes](./features-usage/shortcodes/overview)
- ✅ [Checklist pós-instalação](./getting-started/post-install-checklist)
- ➕ [Gestão de serviços adicionais](./features-usage/additional-services-usage)
- 🛠️ [Guia de solução de problemas](./faq/common-issues)

---

## 🏗️ Recursos técnicos
Documentação técnica aprofundada para desenvolvedores:

- 🧱 [Arquitetura de módulos](./developer/core/technical-architecture)
- 💰 [Governança financeira](./developer/financial/governance-controls)
- 🧾 [Modelo de dados do livro-razão](./developer/financial/financial-ledger-model)
- 🧪 [Auditoria de controladores](./developer/testing/test-suite)
- 🧠 [Arquitetura da REST API](./api/overview)
- 🌐 [Referência da REST API v1](./api/v1/rest-api-v1)

---

## 🤝 Ecossistema de fornecedores
- 🚀 [Cadastro de fornecedores](./vendor/onboarding)
- 💳 [Sistema de repasses e livro-razão](./vendor/payouts-ledger)
- 📊 [Análises e desempenho](./vendor/analytics)
- 🛡️ [Segurança e privacidade](./vendor/security-privacy)

---

## 🌐 Suporte e comunidade
- **Relatar um problema:** [GitHub Issues](https://github.com/MaxHandMade/mhm-rentiva/issues)
- **Fórum da comunidade:** [Suporte do WordPress](https://wordpress.org/support/plugin/mhm-rentiva)
- **Blog do desenvolvedor:** [Blog](/blog)

---

### Registro de alterações
| Data | Versão | Observação |
| :--- | :--- | :--- |
| 23.04.2026 | 4.27.2 | Correção urgente de contaminação nos testes de configurações + eliminação de aviso duplicado de complemento. |
| 23.04.2026 | 4.27.1 | Correção urgente de vazamento de idioma (locale) na i18n. |
| 23.04.2026 | 4.27.0 | Preparação para envio ao WordPress.org. |
| 21.03.2026 | 4.21.5 | Todos os IDs de rota e mapeamentos de categoria verificados 100%. |
