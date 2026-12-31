---
id: messages-rest-endpoints
title: "API de Mensagens e Comunicação (Messages REST)"
sidebar_label: "Mensagens REST"
sidebar_position: 70
---

![Versão](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Atualizado](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Objetivo
A API de Mensagens descreve as rotas REST por trás da tela de Mensagens do administrador. Clientes e fornecedores não usam REST: as telas deles (Minha conta e o painel do fornecedor) são renderizadas no servidor.
:::

# 💬 API de Mensagens e Comunicação

As rotas exigem o **MHM Rentiva Pro** com uma licença que inclua mensagens; sem ela, as rotas não são registradas. Elas ficam no namespace `mhm-rentiva/v1` e toda rota exige a capacidade `manage_options` (um administrador conectado com um nonce REST).

---

## 🏗️ 1. Conversas e IDs

Uma conversa é uma mensagem raiz com respostas abaixo dela. Toda rota recebe o ID de uma conversa e atua sobre a raiz dela: informar o ID de uma resposta atua sobre a conversa correspondente, e o ID de qualquer outro post (uma reserva, por exemplo) retorna 404.

Ponto de registro: `MHMRentiva\Admin\Messages\REST\Messages::register()`

---

## 👨‍💼 2. Rotas do administrador

| Endpoint | Método | Função |
|---|---|---|
| `/messages` | `GET` | Lista as conversas, 20 por página por padrão. |
| `/messages/{id}` | `GET` | Retorna uma conversa com todas as suas mensagens. |
| `/messages/{id}` | `DELETE` | Move a conversa para a lixeira. Retorna `200` com `trashed: false` quando não foi possível movê-la. |
| `/messages/{id}/reply` | `POST` | Envia a resposta do administrador; `close_thread` fecha a conversa ao mesmo tempo. |
| `/messages/{id}/status` | `POST` | Define o status (`pending`, `answered`, `closed`) ou, com `reopen: true`, reabre uma conversa fechada. |
| `/messages/{id}/meta` | `POST` | Define `priority` e/ou `category`. Um valor desconhecido retorna `400`. |
| `/messages/{id}/read` | `POST` | Marca a conversa como lida para o site. |
| `/messages/{id}/report/close` | `POST` | Encerra uma denúncia aberta do cliente ou do fornecedor; a conversa em si permanece como está. |
| `/messages/bulk` | `POST` | Aplica uma ação a até 100 conversas: `status:pending`, `status:answered`, `status:closed` ou `trash`. |

### Filtros da lista

`GET /messages` aceita estes parâmetros:

| Parâmetro | Valores |
|---|---|
| `status` | vazio, `pending`, `answered` ou `closed` |
| `box` | vazio (todas), `own`, `general`, `vendor`, `reported`, `waiting` (24 horas sem resposta) |
| `category`, `priority` | uma chave das configurações de Mensagens |
| `search` | texto simples |
| `page`, `per_page` | `per_page` de 1 a 100 |

A resposta contém `items`, `total`, `pages`, `page`, `counts` (por status), `box_counts` (por caixa) e `stats` (`pending`, `unread`, `answered`, `total`).

### Resposta em massa

Cada ID recebe seu próprio resultado: `{ "id": 45, "ok": true }`, ou `{ "id": 45, "ok": false, "error": "not_found" }` / `"not_allowed"`. Uma conversa alcançada por dois IDs é alterada uma única vez. As ações em massa não enviam e-mail.

---

## 👤 3. Rotas do cliente e do fornecedor — removidas

Versões anteriores listavam as rotas `/customer/messages*` e `/customer/bookings` para as telas do cliente. Elas não existem mais. Uma requisição a elas retorna 404; as telas leem os dados no servidor. Se uma integração as usava, leia as conversas pelas rotas do administrador acima, ou use a ação PHP `mhmrentiva_message_created` e `mhmrentiva_message_reported` (o ID da conversa e a parte que fez a denúncia).

---

## 🛡️ 4. Permissões e segurança

1. **Verificação de função:** toda rota está disponível apenas para usuários com `manage_options`.
2. **Texto simples:** uma mensagem é armazenada e retornada como texto simples; a marcação é removida na entrada.
3. **Mascaramento de contato:** no que um cliente e um fornecedor escrevem um ao outro, números de telefone, endereços de e-mail e links são removidos até que uma reserva seja confirmada. As rotas do administrador também retornam o que foi ocultado, para que você possa ler ambos.

---

## 📤 5. Exemplo de resposta (uma conversa)

```json
{
  "id": 45,
  "subject": "Regarding Vehicle Booking",
  "status": "pending",
  "kind": "vendor",
  "messages": [
    {
      "id": 46,
      "author_type": "customer",
      "author_name": "Ahmet Y.",
      "content_text": "Is a child seat available in the vehicle?",
      "date_iso": "2026-03-19T14:30:00+00:00"
    }
  ]
}
```

A resposta real também contém a prioridade e a categoria, o cartão do cliente, a reserva relacionada, o veículo, o fornecedor (em uma conversa com fornecedor, com o número de advertências ativas) e o estado da denúncia.

## Resumo da seção
- O REST de Mensagens serve apenas para a tela de Mensagens do administrador.
- As rotas do cliente e do fornecedor foram removidas; as telas deles funcionam no servidor.
- Toda rota exige `manage_options` e o Pro.

## Registro de alterações
| Data | Versão | Nota |
|---|---|---|
| 01.12.2026 | Pro 6.7.0 | Página reescrita com as rotas reais (`/messages…`); `/customer/messages*` e `/customer/bookings` removidas; filtro `box` e rotas de denúncia adicionados. |
| 23.04.2026 | 4.27.2 | Tradução para o inglês adicionada. |
| 19.03.2026 | 4.21.2 | Arquitetura de threads, controle de propriedade e estrutura de resposta formatada adicionados. |
