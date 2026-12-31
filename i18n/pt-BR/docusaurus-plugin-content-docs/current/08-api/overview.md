---
id: overview
title: "API REST e Sistema Nervoso"
sidebar_label: "Visão geral"
sidebar_position: 1
hide_table_of_contents: true
---

import Link from '@docusaurus/Link';

![Versão](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Documentação](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Atualizado](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

# 🧠 API REST e Sistema Nervoso

Boas-vindas ao sistema nervoso central que rege o fluxo de dados entre todos os módulos do MHM Rentiva, as integrações com sistemas externos e a comunicação da interface moderna (Interactivity API).

:::tip GUIA TÉCNICO
Use os cartões abaixo para acessar informações técnicas detalhadas sobre as camadas assíncronas do sistema, os protocolos seguros e os planos futuros.
:::

---

<div className="row">
  <div className="col col--6 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #0f766e' }}>
      <h3 className="cardTitle">🌐 Endpoints v1 (Atual)</h3>
      <p className="cardDescription">Endpoints REST ativos no momento. Referências para aluguéis, serviços de localização e auditorias de integridade.</p>
      <Link className="button button--secondary button--block" to="/docs/api/v1/rest-api-v1">Referência v1</Link>
    </div>
  </div>
  <div className="col col--6 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #3578e5' }}>
      <h3 className="cardTitle">🏗️ Planejamento v2 (Futuro)</h3>
      <p className="cardDescription">A transição do sistema para API-First. Suporte a aplicativos móveis, design de JWT e roteiro da arquitetura de API de próxima geração.</p>
      <Link className="button button--secondary button--block" to="/docs/api/rest-v2-planning">Plano v2</Link>
    </div>
  </div>
</div>

<div className="row">
  <div className="col col--6 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #e5ad24' }}>
      <h3 className="cardTitle">🛡️ Segurança e Licenciamento</h3>
      <p className="cardDescription">Assinatura HMAC, gerenciamento de chaves de API e protocolos de comunicação com o servidor de licenças externo.</p>
      <Link className="button button--secondary button--block" to="/docs/api/license-server-protocols">Detalhes de segurança</Link>
    </div>
  </div>
  <div className="col col--6 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #df3c29' }}>
      <h3 className="cardTitle">🔍 Auditoria e Arquitetura</h3>
      <p className="cardDescription">Auditoria de controladores, hierarquia do Sistema Nervoso e relatórios de otimização de desempenho.</p>
      <Link className="button button--secondary button--block" to="/docs/api/api-nervous-system">Análise da arquitetura</Link>
    </div>
  </div>
</div>

---

## 🔝 Tópicos técnicos populares
Os tópicos de API de que os desenvolvedores mais precisam:

- 🛡️ [Métodos de autenticação da API](./v1/auth-and-security)
- 🔑 [Uso do gerenciador de chaves de API](./v1/api-key-manager)
- 🧾 [API de callback de pagamento](./v1/financial-rest-callbacks)
- 🚦 [Códigos de erro e limitação de taxa](./v1/rate-limits-and-errors)

---

### Resumo da seção
- Os documentos desta seção foram preparados para desenvolvedores que desejam entender a infraestrutura técnica do plugin.
- Todos os processos de transição `v1` e `v2` são apresentados com uma hierarquia padronizada.

## Registro de alterações
| Data | Versão | Observação |
|---|---|---|
| 23.04.2026 | 4.27.2 | Tradução para o inglês adicionada. |
| 21.03.2026 | 4.21.3 | Links quebrados (Referência v1, Plano v2 etc.) corrigidos como caminhos relativos. |
| 19.03.2026 | 4.21.2 | Página inicial com design de cartões premium criada para a categoria API. |
