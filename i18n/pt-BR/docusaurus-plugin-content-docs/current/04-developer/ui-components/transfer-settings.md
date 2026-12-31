---
id: transfer-settings
title: "Configurações de traslado (configuração global)"
sidebar_label: "Configurações de traslado"
sidebar_position: 8
---

![Versão](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Atualizado](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Recurso Pro
Esta página documenta um recurso do complemento **MHM Rentiva Pro**. Ele não faz parte da edição gratuita
Lite no WordPress.org e requer o Pro instalado junto com o Lite, além de uma licença válida.
Consulte [Edições — Lite vs Pro](/docs/) para ver a divisão completa ou adquira o Pro em [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Objetivo
Esta página descreve a classe `TransferSettings`, que define o comportamento global do módulo de traslado (regras de pagamento, porcentagens de sinal, tipos de local personalizados e regras de retirada no aeroporto).
:::

# ⚙️ Configurações de traslado

`TransferSettings` é a classe central que define as regras financeiras e estruturais das operações de traslado. Ela é totalmente integrada à arquitetura moderna de `SettingsHelper` e `SettingsCore` do MHM Rentiva.

---

## 🏗️ Grupos de configurações e campos

A classe gerencia as seguintes configurações no painel administrativo sob o ID `mhmrentiva_transfer_section`:

### 1. Comportamento de pagamento (tipo de pagamento)
Determina o modelo de pagamento que o cliente usa ao fazer uma reserva de traslado:
- **Pagamento integral obrigatório:** o valor total é cobrado no momento da reserva.
- **Sinal (percentual):** apenas uma porcentagem especificada (sinal) é cobrada. Um veículo com sua própria porcentagem de sinal usa essa porcentagem.

### 2. Porcentagem do sinal
A porcentagem aplicada quando o modelo de pagamento está definido como "Porcentagem".
- **Padrão:** 20%
- **Intervalo:** 1% – 100% (validação `number_field` com segurança de tipos).

### 3. Tipos de local personalizados
Tipos inseridos manualmente para atender às necessidades operacionais, além dos tipos de local padrão (Aeroporto, Hotel etc.).
- **Formato:** inseridos por meio de um `textarea_field`, uma categoria por linha.
- **Exemplo:** `Stadium`, `Exhibition Center`, `Yacht Marina`.

### 4. Retirada no aeroporto
Uma segunda seção, `mhmrentiva_transfer_airport_section`, contém as regras para traslados que começam em um local do tipo `airport`. Um tipo personalizado chamado "Aeroporto" não conta; apenas a chave integrada conta.
- `mhmrentiva_transfer_free_wait_min`: minutos de espera gratuitos após o horário de pouso. Padrão 60, limitado a 0–240 (`WaitPolicy::MAX_FREE_MIN`).
- `mhmrentiva_transfer_wait_fee`: um valor a cada 15 minutos na moeda do site, exibido para fins informativos e pago ao motorista. Vazio por padrão. Ele é lido com `CurrencyHelper::to_amount()` (assim, "12,5" equivale a 12.5), e um valor que não seja maior que 0 ou que seja maior que 100000 é armazenado vazio.
- `mhmrentiva_transfer_ask_flight`: define se o campo opcional de número do voo é exibido. Ativado por padrão.

`WaitPolicy::current()` lê esses valores em tempo real. `WaitPolicy::for_booking( $id )` retorna os valores com os quais uma reserva foi criada (`_mhmrentiva_free_wait_min`, `_mhmrentiva_wait_fee`, `_mhmrentiva_wait_fee_currency`), de modo que uma alteração posterior nas configurações não reescreve o que foi exibido a um cliente existente.

---

## 🛠️ Integração técnica

### Registro
Os campos de configuração são registrados com segurança de tipos por meio de `SettingsHelper`:

```php
SettingsHelper::select_field(
    $page_slug,
    'mhmrentiva_transfer_deposit_type',
    __( 'Payment Type', 'mhm-rentiva' ),
    $options,
    $description,
    self::SECTION_TRANSFER
);
```

### Métodos de acesso
Métodos estáticos estão disponíveis para acesso seguro a essas configurações a partir de outras partes do código:
- `TransferSettings::get_deposit_type()`
- `TransferSettings::get_deposit_rate()`
- `WaitPolicy::current()`, `WaitPolicy::for_booking( $booking_id )` e `WaitPolicy::ask_flight()` para os valores do aeroporto

---

## 🛡️ Regras de validação

- **Sanitização:** valores de texto são filtrados por meio de `sanitize_text_field`; valores de textarea, por meio de `sanitize_textarea_field`.
- **Validação:** campos numéricos são convertidos em inteiros por meio de `absint` e não podem exceder os valores mínimo/máximo especificados.

## Resumo da seção
- Todas as regras globais do módulo de traslado são gerenciadas por esta classe.
- As configurações são apresentadas como uma seção integrada na página de configurações gerais do MHM Rentiva.
- As regras de pagamento são referenciadas diretamente por `TransferBookingHandler`.

## Registro de alterações
| Data | Versão | Observação |
|---|---|---|
| 01.12.2026 | Pro 6.7.0 | Configurações de retirada no aeroporto adicionadas; intervalo da porcentagem do sinal corrigido para 1–100. |
| 23.04.2026 | 4.27.2 | Tradução para o inglês adicionada. |
| 19.03.2026 | 4.21.2 | Classe TransferSettings atualizada para refletir os modelos de pagamento e os tipos de local. |
