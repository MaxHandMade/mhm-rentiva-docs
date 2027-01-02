---
id: transfer-settings
title: "Configurações de traslado"
sidebar_label: "Configurações de traslado"
sidebar_position: 4
slug: /core-configuration/transfer-settings
---

![Versão](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Atualizado](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Recurso Pro
Esta página documenta um recurso do complemento **MHM Rentiva Pro**. Ele não faz parte da edição gratuita
Lite no WordPress.org e exige o Pro instalado junto com o Lite, além de uma licença válida.
Consulte [Edições — Lite vs Pro](/docs/) para ver a divisão completa ou adquira o Pro em [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

A aba Configurações de traslado é onde você configura o pagamento, as taxas de sinal, os tipos de local personalizados e as regras de retirada no aeroporto para os serviços de traslado VIP. Acesse-a pela aba **MHM Rentiva > Configurações > Configurações de traslado**.

---

## 🛠️ Ferramentas de acesso rápido

Dois botões de atalho aparecem no canto superior direito da página:

- **Gerenciar locais:** abre a aba **Locais** da tela de Locais, onde você define aeroportos, hotéis ou zonas personalizadas.
- **Gerenciar rotas:** abre a aba **Rotas** da mesma tela, onde você define os preços e as linhas de traslado entre os locais.

---

## 💳 Configuração de traslado

Regras que determinam como os clientes pagam pelas reservas de traslado:

- **Tipo de pagamento:**
    - **Pagamento integral obrigatório:** o valor total é cobrado no momento da reserva.
    - **Sinal (percentual):** apenas uma porcentagem definida é cobrada on-line; o restante é pago depois. Um veículo com sua própria taxa de sinal usa essa taxa em vez desta configuração.
    - **Pagamento no veículo** (desde o Pro 6.10.0): nada é pago no site. O visitante envia uma solicitação, você a aprova, e o passageiro paga no veículo. Vale para os seus próprios veículos; traslados com o veículo de um fornecedor são pagos como antes. Requer o MHM Rentiva 6.10.0.
- **Taxa de sinal (%):** se o tipo de pagamento for sinal, esta é a porcentagem cobrada on-line quando o veículo não tem uma taxa de sinal própria (de 1 a 100, padrão 20).
- **Tipos de local personalizados:** insira nomes para categorias personalizadas além dos tipos padrão (Aeroporto, Hotel, Porto / Cruzeiro, Estação de trem / ônibus, Centro da cidade, Hospital / Clínica), por exemplo, Estádio ou Centro de exposições. Insira um por linha. Eles são adicionados à lista **Tipo** quando você cria um local em **MHM Rentiva > Locais**.
- **Pedir o endereço** (desde o Pro 6.10.0): exibe um campo de endereço opcional para cada ponta do traslado que não seja um aeroporto, como o hotel ou a casa onde o passageiro é buscado ou deixado. Ativado por padrão. O endereço aparece na tela da reserva e na lista de traslados.
- **Sugestões de endereço (chave de API da Geoapify)** (desde o Pro 6.10.0): sugere endereços enquanto o passageiro digita. Informe sua própria chave da Geoapify, um serviço de mapas com um plano gratuito. O texto digitado vai para a Geoapify por meio do seu site: o navegador do visitante nunca recebe a chave, e a Geoapify nunca recebe o endereço IP do visitante. Deixe em branco para não ter sugestões.

---

## ✈️ Retirada no aeroporto

Estas configurações se aplicam a traslados que começam em um local do tipo **Aeroporto**. Consulte [Traslado VIP](../03-features-usage/vip-transfer.md#airport-pickup) para saber como funcionam.

- **Tempo de espera gratuito (minutos):** quanto tempo o motorista espera sem custo após o horário de pouso. 0 significa sem espera gratuita (padrão 60, no máximo 240).
- **Taxa de espera após o tempo gratuito:** um valor a cada 15 minutos na moeda do site, exibido apenas para informação e pago ao motorista; o site não o cobra. Deixe em branco para ocultar a linha da taxa. A vírgula funciona como separador decimal ("12,5").
- **Pedir o número do voo:** exibe ao cliente um campo opcional de número do voo (ativado por padrão).

As alterações se aplicam apenas a novas reservas.

---

### 🖼️ IMAGEM: PAINEL DE CONFIGURAÇÕES DE TRASLADO
*(Aba Configurações > Configurações de traslado: campos de pagamento, tipo de local personalizado e retirada no aeroporto)*

---

## 💡 Links relacionados
Para usar o sistema de traslado por completo, consulte a seguinte documentação:
- [Gerenciamento de locais](../03-features-usage/locations.md)
- [Rotas e preços de traslado](../03-features-usage/transfer-routes.md)
- [Traslado VIP](../03-features-usage/vip-transfer.md)

---

### Resumo da seção
- Use **Tipo de pagamento** para definir sua estratégia de cobrança (integral/parcial).
- Use **Tipos de local personalizados** para ampliar a lista de tipos de local.
- Use a seção **Retirada no aeroporto** para definir o período de espera gratuito e a pergunta sobre o número do voo.
- Use os botões de **Acesso rápido** para ir diretamente às abas Locais e Rotas.

### Registro de alterações
| Data | Versão | Observação |
| :--- | :--- | :--- |
| 02.01.2027 | Pro 6.10.0 | Adicionados Pagamento no veículo, Pedir o endereço e as sugestões de endereço. |
| 01.12.2026 | Pro 6.7.0 | Seção Retirada no aeroporto adicionada; os botões de acesso rápido abrem as abas da tela de Locais; os tipos de pagamento correspondem ao plugin. |
| 23.04.2026 | 4.27.2 | Tradução para o inglês adicionada. |
| 19.03.2026 | 4.21.2 | Documentação das Configurações de traslado atualizada com base em captura de tela do painel e análise do código. |
