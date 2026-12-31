---
id: vendor-reports
title: "Denúncias e contestações de fornecedores"
sidebar_label: "Denúncias de fornecedores"
sidebar_position: 12
slug: /features-usage/vendor-reports
---

![Versão](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Atualizado](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Recurso Pro
Esta página documenta um recurso do complemento **MHM Rentiva Pro**. Ele não faz parte da edição gratuita
Lite no WordPress.org e exige o Pro instalado junto com o Lite, além de uma licença válida.
Consulte [Edições — Lite vs Pro](/docs/) para ver a divisão completa ou adquira o Pro em [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info SPA em React (desde a v4.40.0)
A página administrativa de Denúncias de fornecedores foi migrada para uma **SPA em React** na v4.40.0 (Faz 6). Os dados são obtidos pelos endpoints REST `/wp-json/mhm-rentiva/v1/vendor-reports/*`. Componentes: `VendorReportsPage`, `FilterBar`, `ReportTable`, `DetailView`, `ActionForm`, `StatusBadge`. As mensagens flash usam o padrão `window.mhmRentivaVendorReports.flash` (o PHP `enqueue_assets()` lê `$_GET['updated']`/`$_GET['error']` antes que `history.replaceState` remova os parâmetros).
:::

O sistema de denúncias de fornecedores oferece aos fornecedores um canal estruturado para levar problemas ao administrador da plataforma e para contestar ações automáticas (como penalidades por retirada). Uma tabela personalizada, um modal compartilhado, uma página administrativa — cinco contextos diferentes o acionam. **Requer uma licença Pro.**

Introduzido na [v4.35.0](/blog/rentiva-v4.35.0-release).

---

## O que é uma denúncia de fornecedor?

Uma denúncia de fornecedor é uma mensagem estruturada de um fornecedor para você, o administrador. Ela **não** é uma mensagem voltada ao cliente e **não** é uma avaliação pública. O sistema oferece suporte a cinco contextos:

| Contexto | Usado para | Onde o fornecedor a inicia (painel do fornecedor) |
| :--- | :--- | :--- |
| `booking` | Problemas com clientes (não comparecimento, danos, disputa) ou uma reserva que o fornecedor não consegue cumprir | **Relatar um problema** em uma linha de reserva e na página **Detalhes** da reserva |
| `mhmrentiva_vehicle` | Uma alteração em um anúncio que o painel não permite editar (categoria, preço, fotos) ou um problema com um anúncio pausado | **Relatar um problema** em uma linha de anúncio e em uma linha pausada no histórico de **Pontuação de confiança** |
| `vehicle_action` | Motivo informado ao retirar ou pausar: suspende a penalidade | A janela que se abre quando o fornecedor clica em **Retirar** ou **Pausar** |
| `penalty` | Contestar uma penalidade já cobrada | **Contestar penalidade** no histórico de **Pontuação de confiança** |
| `general` | Uma mensagem livre para você | **Escrever ao administrador** em **Pontuação de confiança** e **Meu perfil** |

Os cinco compartilham uma única estrutura de dados (uma linha em `wp_mhmrentiva_vendor_reports`) e a mesma tela administrativa. Um fornecedor só pode denunciar o próprio anúncio, uma reserva de um veículo próprio ou uma penalidade registrada para ele.

---

## Fluxo do fornecedor — enviando uma denúncia

### A partir de uma reserva
1. O fornecedor abre **Reservas** no painel do fornecedor.
2. Cada linha tem **Relatar um problema** (a página **Detalhes** da reserva também tem).
3. Abre-se uma janela com um título e uma descrição (no mínimo 20 caracteres).
4. Ao enviar, a denúncia é salva como `open` e você recebe um e-mail.

### Retirando ou pausando um anúncio
Por padrão, retirar um anúncio custa pontos de confiança e registra uma penalidade no livro-razão: uma parcela da receita mensal média do fornecedor que aumenta conforme o número de retiradas nos últimos 12 meses (padrões de 10%, 25% e 50%, em **Configurações > Marketplace de fornecedores > Configurações de penalidade por retirada**). O fornecedor pode explicar o motivo:

1. Em **Meus anúncios**, o fornecedor clica em **Retirar** (ou **Pausar**).
2. A janela mostra o custo: as retiradas até o momento, a penalidade, a pontuação de confiança antes e depois e o período de espera antes de anunciar novamente.
3. O motivo é opcional. **Vazio:** o fornecedor aceita a penalidade. **Pelo menos 20 caracteres:** trata-se de uma contestação, salva como uma denúncia `vehicle_action`, e a penalidade aguarda a sua decisão.
4. Em ambos os casos, o anúncio é retirado (ou pausado) imediatamente.
5. Enquanto a contestação estiver aberta ou em análise, a penalidade fica suspensa. Se você a recusar, a penalidade é cobrada; se você a aceitar, a penalidade é estornada e a retirada não é contabilizada.

Um fornecedor que retira novamente enquanto uma contestação está aberta acrescenta o novo motivo à mesma denúncia; os valores se somam e a sua decisão abrange todos eles. A decisão é tomada uma única vez: uma denúncia encerrada não pode ser reaberta. Um anúncio que o fornecedor não pode retirar não recebe contestação. **Pausar** custa pontos de confiança, mas não dinheiro, portanto não há penalidade a contestar.

### Contestando uma penalidade cobrada
Em **Pontuação de confiança > Histórico de pontuação e multas**, uma penalidade cobrada tem **Contestar penalidade**. O fornecedor escreve o motivo e a denúncia é salva como `penalty`. A linha passa então a mostrar o estado da contestação (**Abrir**, **Em análise**, **Resolvida**, **Rejeitado**). Uma contestação aceita devolve a penalidade e o histórico mostra *Contestação acolhida*.

### Entrando em contato com o administrador
**Escrever ao administrador** (em **Pontuação de confiança** e **Meu perfil**) abre a janela com o contexto `general` para uma mensagem livre: sugestões, dúvidas sobre a conta ou qualquer coisa que não se encaixe nos outros quatro. Para conversas com o site, o fornecedor também pode usar **Mensagens > Escrever à administração**.

---

## Fluxo do administrador — resolvendo uma denúncia

### Página de lista

**MHM Rentiva > Denúncias de fornecedores** abre uma lista paginada filtrada por status (padrão: `open`) e contexto. Colunas:

- ID da denúncia
- Nome + ID do fornecedor
- Rótulo do contexto (Reserva / Veículo / Ação no veículo / Contestação de penalidade / Geral)
- Título (link para os detalhes)
- Etiqueta de status
- Data de criação
- Botão de ação (Abrir detalhes)

### Página de detalhes

Clicar em uma denúncia abre a visualização de detalhes com:

- Título da denúncia (cabeçalho)
- Status, fornecedor, contexto (com link de context_id, se aplicável)
- Data e hora de envio
- Descrição completa em um bloco estilizado
- Nota do administrador existente (se houver)
- Formulário de ação (somente para denúncias não finalizadas):
  - Área de texto opcional para nota do administrador
  - Três botões de envio: **Marcar como resolvida**, **Recusar**, **Marcar como em análise**

### Efeitos colaterais da resolução

| Contexto | "Marcar como resolvida" | "Recusar" |
| :--- | :--- | :--- |
| `booking` | Atualização de status + e-mail ao fornecedor | Igual |
| `mhmrentiva_vehicle` | Igual | Igual |
| `vehicle_action` | A retirada não é contabilizada e a penalidade suspensa é estornada | A penalidade suspensa é cobrada: a pontuação cai e o débito é registrado no livro-razão |
| `penalty` | A penalidade é estornada (um lançamento compensatório no livro-razão) e o histórico mostra *Contestação acolhida* | A penalidade é mantida; a contestação é encerrada |
| `general` | Atualização de status + e-mail | Igual |

Ambas as resoluções enviam ao fornecedor um e-mail (modelo `vendor_report_resolved`) com a nota do administrador e o novo status.

### Marcar como em análise

Define `status=in_review`. A suspensão da penalidade continua ativa (in_review conta como "aberta" para o callback do filtro). Nenhum e-mail é enviado ao fornecedor — trata-se de uma marcação interna para triagem.

---

## O filtro de penalidade — `mhmrentiva_before_apply_penalty`

Dois pontos de hook de filtro envolvem a dedução da pontuação e o lançamento no livro-razão. Plugins ou temas podem usar esse filtro para introduzir outros motivos de suspensão além das denúncias de fornecedores:

```php
/**
 * @param bool   $apply      Whether to apply the penalty. Default true.
 * @param int    $vehicle_id Vehicle post ID.
 * @param int    $vendor_id  Vendor user ID.
 * @param string $reason     Penalty reason ('withdrawal').
 * @param float  $penalty    Pre-calculated penalty amount.
 */
add_filter('mhmrentiva_before_apply_penalty', function ($apply, $vehicle_id, $vendor_id, $reason, $penalty) {
    if ($reason === 'withdrawal' && my_holiday_freeze_active()) {
        return false; // suspend penalties during a platform-wide freeze
    }
    return $apply;
}, 20, 5);
```

O próprio `PenaltySuspensionHook` do plugin é registrado com prioridade 10. Qualquer callback do filtro que retorne `false` bloqueia a penalidade naquela execução do hook; uma denúncia vendor_action aberta é apenas um entre vários motivos possíveis.

---

## Banco de dados

Nova tabela personalizada `{prefix}mhmrentiva_vendor_reports`:

| Coluna | Tipo | Observações |
| :--- | :--- | :--- |
| `id` | BIGINT UNSIGNED AUTO_INCREMENT | Chave primária |
| `vendor_id` | BIGINT UNSIGNED | Indexada |
| `context_type` | VARCHAR(20) | `booking` / `mhmrentiva_vehicle` / `vehicle_action` / `penalty` / `general` |
| `context_id` | VARCHAR(64) | ID inteiro, UUID do livro-razão ou NULL |
| `title` | VARCHAR(255) | |
| `description` | LONGTEXT | Mínimo de 20 caracteres imposto na camada de serviço |
| `status` | VARCHAR(20) | `open` / `in_review` / `resolved` / `rejected` |
| `admin_note` | LONGTEXT | NULL até a primeira ação do administrador |
| `admin_user_id` | BIGINT UNSIGNED | NULL até a primeira ação do administrador |
| `created_at` | DATETIME | |
| `updated_at` | DATETIME | |
| `resolved_at` | DATETIME | Definida quando o status passa a ser final (resolved/rejected) |

Índices: `vendor_id`, `context_type`, `context_id`, `status`, composto `(vendor_id, status)`, composto `(context_type, context_id, status)` (o caminho crítico de busca de denúncias abertas), `created_at`.

Classe de migração: `src/Core/Database/Migrations/VendorReportsMigration.php`. Registrada em `DatabaseMigrator::run_migrations()`. `DatabaseMigrator::CURRENT_VERSION` elevado de 3.5.0 → 3.6.0 para acionar a migração em instalações existentes.

---

## Lite vs Pro

Todo o sistema de denúncias de fornecedores é controlado por `Mode::canUseVendorMarketplace()`. Nos planos Lite:

- O submenu administrativo **Denúncias de fornecedores** não é registrado.
- O handler AJAX retorna 403.
- O modal compartilhado não é enfileirado.
- O callback do filtro de penalidade continua registrado, mas sempre retorna `apply` inalterado (não há denúncias abertas porque os fornecedores não podem registrar nenhuma).

Na prática, os fornecedores do Lite retiram veículos da forma antiga — penalidade direta, sem registro de motivo, sem caminho de contestação. O upgrade para o Pro libera o sistema completo.

Para testar isso localmente, ative uma licença real no site local — a partir da 5.0.0 não há constante nem configuração que libere o Pro sem um token de licença verificado.

---

## Pontos de extensão para desenvolvedores

| Hook / Classe | Finalidade |
| :--- | :--- |
| `mhmrentiva_before_apply_penalty` | Filtro — controla a dedução da pontuação e o lançamento no livro-razão. Assinatura com 5 argumentos. |
| `mhmrentiva_vendor_report_created` | Ação — disparada após uma denúncia ser persistida. O subsistema de e-mail a escuta. 3 argumentos. |
| `mhmrentiva_vendor_report_resolved` | Ação — disparada após o status mudar para final. 3 argumentos (report_id, vendor_id, new_status). |
| `VendorReportRepository` | API pública: `create()`, `find()`, `update_status()`, `find_by_vendor()`, `has_open_report_for()`, `reset_has_open_cache()` |
| `VendorReportService` | API pública: `create_report()`, `resolve_report()`, `reject_report()` |

---

## Componentes React (v4.40.0+)

| Componente | Finalidade |
| :--- | :--- |
| `VendorReportsPage` | Raiz — orquestração da visualização de lista + visualização de detalhes |
| `FilterBar` | Controles de filtro de status e contexto |
| `ReportTable` | Lista de denúncias paginada e filtrável |
| `DetailView` | Detalhes completos da denúncia com informações do fornecedor e descrição |
| `ActionForm` | Formulário de Resolver / Recusar / Marcar como em análise com nota do administrador |
| `StatusBadge` | Etiqueta de status codificada por cores (open / in_review / resolved / rejected) |

**Endpoints REST:**
- `GET /wp-json/mhm-rentiva/v1/vendor-reports` — lista paginada, filtrável por status e contexto
- `GET /wp-json/mhm-rentiva/v1/vendor-reports/{id}` — detalhes de uma única denúncia

Todos os endpoints exigem a capacidade `manage_options`.

---

### Registro de alterações

| Data | Versão | Observação |
| :--- | :--- | :--- |
| 15.12.2026 | Pro 6.8.1 | Contagens antes de um substantivo (dias, reservas, veículos) e a mensagem de tamanho mínimo usam formas no singular e no plural em todos os idiomas incluídos. |
| 01.12.2026 | Pro 6.7.0 | Lado do fornecedor reescrito para o painel do fornecedor reconstruído: onde cada denúncia começa, a janela de retirada e pausa, contestações, decisões aceitas e recusadas. |
| 06.05.2026 | 4.40.0 | Migração completa para SPA em React. VendorReportsPage, FilterBar, ReportTable, DetailView, ActionForm, StatusBadge. Padrão de flag flash via `window.mhmRentivaVendorReports.flash`. |
| 23.04.2026 | 4.27.2 | Documentação sincronizada com a versão atual do plugin. |
| 05.04.2026 | 4.35.0 | Versão inicial — sistema de denúncias de fornecedores introduzido. 5 contextos (booking, vehicle, vehicle_action, penalty, general), filtro de suspensão de penalidade, tabela personalizada no banco de dados. |

---

## Veja também

- [Notas da versão v4.35.0](/blog/rentiva-v4.35.0-release) — introdução do recurso
- [Ciclo de vida do veículo](./vehicle-lifecycle) — fluxo de pausar/retirar/expirar com o qual o contexto `vehicle_action` se integra
- [Candidatura de fornecedor](./shortcodes/vendor-apply) — como os fornecedores entram no marketplace, para começar
