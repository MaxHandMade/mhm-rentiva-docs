---
id: vehicle-lifecycle
title: "Gerenciamento do ciclo de vida dos veículos"
sidebar_label: "Ciclo de vida"
sidebar_position: 4
slug: /features-usage/vehicle-lifecycle
---

![Versão](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Atualizado](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Recurso Pro
Esta página documenta um recurso do complemento **MHM Rentiva Pro**. Ele não faz parte da edição
gratuita Lite no WordPress.org e requer o Pro instalado junto com o Lite, além de uma licença válida.
Consulte [Edições — Lite vs Pro](/docs/) para ver a divisão completa ou adquira o Pro em [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

O Gerenciamento do ciclo de vida dos veículos controla toda a vida útil de cada veículo na plataforma — da ativação à expiração, da retirada da plataforma à nova listagem — por meio de uma máquina de estados baseada em regras. **Requer uma licença Pro.**

---

## Máquina de estados

Cada veículo se encontra em um dos 5 estados a seguir:

| Estado | Descrição |
|-------|-------------|
| `pending_review` | Veículo aguardando análise, ainda não publicado |
| `active` | O veículo está ativo; os clientes podem visualizá-lo e alugá-lo |
| `paused` | O fornecedor o pausou temporariamente; o veículo está oculto |
| `expired` | O período de listagem de 90 dias terminou; o veículo foi removido da listagem |
| `withdrawn` | O fornecedor o retirou; o veículo saiu da plataforma |

### Transições permitidas

```
pending_review → active         (admin approval)
active         → paused         (vendor pause)
active         → withdrawn      (vendor withdraw)
paused         → active         (vendor resume)
paused         → withdrawn      (vendor withdraw)
expired        → active         (vendor renew)
withdrawn      → active         (vendor re-list)
```

Transições não definidas são rejeitadas por `VehicleLifecycleManager`.

---

## Período de listagem de 90 dias

- Quando um veículo passa para `active`, começa uma **contagem regressiva de 90 dias**.
- Um cron diário identifica os veículos cujo prazo terminou e os move para `expired`.
- E-mails de aviso são enviados automaticamente ao fornecedor:
  - **10 dias** antes da expiração
  - **3 dias** antes da expiração

> Um fornecedor pode iniciar um novo período de 90 dias para um veículo expirado usando a ação **"Renovar"**.

---

## Ações de autoatendimento do fornecedor

Os fornecedores podem gerenciar seus veículos sem a intervenção do administrador:

### Pausar
O veículo ativo é removido temporariamente da listagem. Isso não afeta as reservas pendentes — o veículo apenas não pode receber novas reservas.

### Retomar
O veículo pausado é reativado. O tempo de listagem restante continua (o tempo não é contado enquanto o veículo está pausado).

### Retirar
O veículo é removido permanentemente da plataforma. **Uma penalidade pode ser aplicada** (veja abaixo).

### Renovar
Um veículo expirado é reativado e um novo período de 90 dias começa.

### Listar novamente
Um veículo retirado é adicionado de volta à plataforma. O contador histórico de penalidades é preservado.

---

## Sistema de penalidades por retirada

Uma penalidade progressiva é aplicada para desestimular retiradas arbitrárias de veículos pelos fornecedores:

| Número de retiradas | Taxa de penalidade |
|------------------|--------------|
| 1ª retirada | Gratuita |
| 2ª retirada | **10%** da receita média mensal |
| 3ª em diante | **25%** da receita média mensal |

**Janela móvel de 12 meses:** o contador de penalidades conta as retiradas dos últimos 12 meses. Retiradas com mais de 12 meses são excluídas da contagem.

As deduções são registradas automaticamente no livro-razão e subtraídas do cálculo do próximo repasse.

### Registro do motivo da retirada e recurso (v4.35.0)

Desde a [v4.35.0](/blog/rentiva-v4.35.0-release), os fornecedores podem informar um motivo ao retirar um veículo. A antiga caixa de diálogo `confirm()` do navegador foi substituída pelo **modal de denúncia do fornecedor** compartilhado, que solicita um motivo (mínimo de 20 caracteres). Quando um motivo é informado:

1. Uma denúncia `vehicle_action` é registrada com `status=open` antes da execução do AJAX de retirada.
2. Dentro de `VehicleLifecycleManager::withdraw()`, o novo filtro `mhmrentiva_before_apply_penalty` verifica se há uma denúncia aberta. O callback `PenaltySuspensionHook` retorna `false`, **suspendendo tanto a dedução da pontuação quanto o débito no livro-razão**.
3. O veículo ainda passa para `withdrawn` (status do post, meta do ciclo de vida e data de carência são todos definidos), mas a penalidade financeira fica suspensa até a análise do administrador.

O administrador analisa o recurso em **MHM Rentiva → Bayi Raporları**:

- **Resolvida** (motivo do fornecedor aceito) → nenhuma ação. A pontuação e o livro-razão nunca foram alterados. O fornecedor não perdeu nenhum ponto nem nenhuma TL.
- **Rejeitado** (o administrador mantém a penalidade) → `apply_deferred_penalty()` é executado: `ReliabilityScoreCalculator::update()` recalcula (a retirada está no estado, então a pontuação cai) e `PenaltyRecorder::record_penalty()` grava o débito adiado no livro-razão. A penalidade é aplicada retroativamente.

Envios sem um parâmetro POST `reason` continuam retrocompatíveis — eles aplicam a penalidade imediatamente, como antes. Consulte a página [Denúncias de fornecedores](./vendor-reports) para ver a documentação completa do sistema.

---

## Antifraude: proteção de datas bloqueadas

Para evitar manipulação de preços:

- Um fornecedor não pode cancelar um veículo que tenha uma reserva ativa e listá-lo novamente para as mesmas datas a um preço mais alto.
- As datas de reservas canceladas pelo fornecedor permanecem fechadas para novas reservas por **30 dias**.
- `AntiGamingBlocker` armazena esses bloqueios usando a meta key `_mhmrentiva_anti_gaming_blocks`.

---

## Pontuação de confiabilidade do fornecedor

Uma pontuação de confiabilidade entre 0 e 100 é calculada para cada fornecedor:

- Recalculada diariamente por `ReliabilityScoreCalculator`.
- **Fatores incluídos na fórmula:**
  - Taxa de reservas concluídas (positivo)
  - Taxa de cancelamento (negativo)
  - Frequência de retiradas (negativo)
  - Duração das pausas (levemente negativo)

| Pontuação | Interpretação |
|-------|----------------|
| 80–100 | Fornecedor confiável |
| 60–79 | Médio |
| 40–59 | Requer atenção |
| 0–39 | Alto risco |

O administrador vê a pontuação atual de cada fornecedor na lista de usuários.

---

## Notificações por e-mail do ciclo de vida

Existem modelos de e-mail automáticos para todas as transições de estado:

| Evento | Destinatário |
|-------|-----------|
| Veículo ativado | Fornecedor |
| Veículo pausado | Fornecedor |
| Pausa encerrada | Fornecedor |
| Veículo retirado | Fornecedor + Administrador |
| Aviso de 10 dias | Fornecedor |
| Aviso de 3 dias | Fornecedor |
| Período de listagem expirado | Fornecedor + Administrador |
| Veículo renovado | Fornecedor |
| Veículo listado novamente | Fornecedor |

---

## Interface do administrador

### Coluna da lista de veículos
O status do ciclo de vida de cada veículo é exibido com um selo colorido:
- Verde: Ativo
- Amarelo: Pausado
- Vermelho: Expirado
- Preto: Retirado

### Meta box de edição do veículo
A meta box **"Ciclo de vida"** na tela de edição do veículo mostra:
- Indicador do status atual
- Botão de transição de status (transições permitidas)
- Data de expiração do período de listagem
- Contador de penalidades por retirada

### Lista de usuários
Uma coluna de pontuação de confiabilidade foi adicionada às linhas dos fornecedores.

---

## Filtro de ativos no frontend

6 shortcodes do frontend agora filtram automaticamente os veículos em manutenção ou em estado passivo:

- `[rentiva_vehicles_grid]`
- `[rentiva_vehicles_list]`
- `[rentiva_featured_vehicles]`
- `[rentiva_vehicle_details]`
- `[rentiva_search_results]`
- `[rentiva_transfer_results]`

Veículos no estado `expired` ou `withdrawn` são excluídos automaticamente das consultas por meio de `MetaQueryHelper`.

---

> **Observação:** o Gerenciamento do ciclo de vida dos veículos requer uma licença **Pro**. Na edição Lite, os veículos são gerenciados apenas pelo status de post do WordPress (`publish`/`draft`); os recursos de máquina de estados, sistema de penalidades e pontuação de confiabilidade não estão disponíveis.
