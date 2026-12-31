---
id: post-types
title: "Custom Post Types"
sidebar_label: "Custom Post Types"
sidebar_position: 10
---

![Versão](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Atualizado](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Finalidade
O MHM Rentiva estende as tabelas padrão do WordPress com uma arquitetura de Custom Post Types (CPT) para gerenciar lógicas de negócio complexas.
:::

# 🗄️ Custom Post Types

O plugin armazena os dados em dois grupos principais: "Operacional" (Veículos/Reservas) e "Sistema" (Repasses/Logs).

---

## 💰 1. Post types financeiros

### `mhmrentiva_payout` (Solicitações de repasse)
Gerencia as solicitações de pagamento dos fornecedores dentro do fluxo de trabalho do Modelo B.
- **Uso:** Mantém os status do fluxo de trabalho fora do livro-razão (Pendente, Aprovado, Em processamento).
- **Segurança:** Somente usuários com a capability `manage_options` ou `rentiva_financial_manager` podem visualizar esses registros.
- **Relacionamento:** Cada registro de repasse corresponde a linhas de `mhmrentiva_ledger` no banco de dados por meio do ID da transação.

---

## 💬 2. Post types de comunicação

### `mhmrentiva_message` (Mensagens)
Gerencia o tráfego de mensagens entre clientes, fornecedores e administradores.
- **Gerenciamento de conversas:** Agrupa as mensagens por meio da meta key `_mhmrentiva_thread_id`.
- **Suporte a UUID:** Os IDs de conversa aceitam tanto o formato inteiro quanto o UUID (string).
- **Visibilidade:** Oculto do menu administrativo padrão; gerenciado por meio de uma interface de mensagens dedicada.

---

## 🪵 3. Post types de sistema e auditoria

### `mhmrentiva_app_log` (Logs da aplicação)
Armazena erros do sistema, chamadas de API críticas e trilhas de auditoria.
- **Limpeza automática (retenção):** A rotina `LogRetention::purge()` exclui, por padrão, registros com mais de 30 dias e é executada diariamente.
- **Categorias:** Registra logs nos níveis de gravidade Error, Info e Critical.

---

## 4. Post types operacionais

O plugin trabalha com os seguintes CPTs:
- **`mhmrentiva_vehicle`:** Portfólio de veículos para aluguel.
- **`mhmrentiva_booking`:** Registros de reserva e calendário.
- **`mhmrentiva_addon`:** Serviços adicionais do veículo (cadeirinha infantil, GPS, seguro etc.).

---

### Meta do registro de reserva desde a 6.6.0

Os documentos da reserva, o bloqueio de retenção e o prazo de pagamento armazenam estas meta keys em um post `mhmrentiva_booking`. Leia os documentos por meio das próprias classes do plugin, e não pelas linhas brutas: um documento é um envelope JSON canônico e selado, com um hash sha256.

| Meta key | Conteúdo |
| :--- | :--- |
| `_mhmrentiva_legal_doc` | Um documento selado por linha (contrato de aluguel, aditivo, termo de entrega ou termo de devolução): envelope JSON e hash sha256. Uma correção é uma nova linha; a linha corrigida permanece. Não editável. |
| `_mhmrentiva_legal_delivery` | Uma linha por envio de um documento ao locatário (e-mail, cópia impressa, falha, modo de teste). |
| `_mhmrentiva_handover_pickup_delivered_at` | Quando o locatário recebeu pela primeira vez um termo de entrega. |
| `_mhmrentiva_handover_return_delivered_at` | Quando o locatário recebeu pela primeira vez um termo de devolução. |
| `_mhmrentiva_agreement_seal_failed` | Uma falha na selagem do contrato de aluguel aceito: quando ocorreu e o código de erro. Removido após uma selagem bem-sucedida. |
| `_mhmrentiva_prepayment_notice` | Uma linha por exibição do aviso de pagamento antecipado (onde, versão do texto, valor, moeda, modo, confirmação, se a página realmente o exibiu). |
| `_mhmrentiva_legal_lock_started_at` | Quando o bloqueio de retenção começou na reserva. |
| `_mhmrentiva_legal_retain_until` | A data até a qual a reserva é mantida (o período de retenção que você definiu, contado a partir do último documento). |
| `_mhmrentiva_legal_unlock` | Uma linha por liberação do bloqueio: administrador, horário e motivo. |
| `_mhmrentiva_privacy_retained_at` | Quando uma exclusão de dados pessoais manteve a reserva pela última vez, para que uma execução sobre muitas reservas mantidas avance. |
| `_mhmrentiva_payment_window_minutes` | O prazo de pagamento sob o qual a reserva foi feita, para que uma alteração posterior da configuração não o modifique. |

Use `LegalLock::is_locked( $booking_id )` para verificar se uma reserva está mantida; o filtro `mhmrentiva_legal_lock_allows_delete` pode liberá-la. Consulte [Hooks e filtros](./core/hooks-and-filters.md).

---

## 5. Post types do marketplace de fornecedores (Pro)

### `mhmrentiva_vendor_app` (Candidaturas de fornecedores)
Gerencia as candidaturas de fornecedores dentro do marketplace de fornecedores.
- **Slug do CPT:** `mhmrentiva_vendor_app` (14 caracteres — dentro do limite de 20 caracteres do WordPress). **OBSERVAÇÃO:** NÃO é `mhmrentiva_vendor_application`.
- **Uso:** O processo de cadastro de fornecedores (candidatura, aprovação, rejeição, suspensão) é executado por meio deste CPT.
- **Gerenciamento:** Operações CRUD via `VendorApplicationManager`; transições de status (aprovar/rejeitar/suspender) via `VendorOnboardingController`.
- **Segurança:** Os dados de IBAN são criptografados com AES-256-CBC (flag `OPENSSL_RAW_DATA`). Se o OpenSSL não estiver disponível, é retornada uma string vazia — o texto simples NUNCA é armazenado.
- **Arquivo:** `src/Admin/Vendor/PostType/VendorApplication.php`

## Resumo da seção
- Os CPTs são otimizados com `no_found_rows` e consultas de meta limitadas para reduzir a carga no banco de dados.
- Os registros financeiros (`mhmrentiva_payout`) nunca são excluídos diretamente do banco de dados; eles são arquivados por meio da alteração de status.
- Os logs (`mhmrentiva_app_log`) são removidos regularmente para melhorar o desempenho.
- As candidaturas de fornecedores são armazenadas no CPT `mhmrentiva_vendor_app` (14 caracteres, dentro do limite de 20 caracteres do WP).

## Registro de alterações
| Data | Versão | Observação |
|---|---|---|
| 14.12.2026 | 6.6.0 | Adicionadas as metas do registro de reserva referentes aos documentos, ao bloqueio de retenção e ao prazo de pagamento. |
| 23.04.2026 | 4.27.2 | Adicionada a tradução para o inglês. |
| 27.03.2026 | 4.23.0 | Adicionados os CPTs `mhmrentiva_addon` e `mhmrentiva_vendor_app` e detalhes do marketplace de fornecedores. |
| 19.03.2026 | 4.21.2 | Adicionados detalhes de `mhmrentiva_payout`, `mhmrentiva_message` e `LogRetention`. |
