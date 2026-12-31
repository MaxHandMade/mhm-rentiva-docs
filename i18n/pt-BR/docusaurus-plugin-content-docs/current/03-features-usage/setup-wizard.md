---
id: setup-wizard
title: "Assistente de configuração"
sidebar_label: "Assistente de configuração"
sidebar_position: 15
slug: /features-usage/setup-wizard
---
![Versão](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-usage_guide-0f766e?style=flat-square) ![Atualizado](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

O Assistente de configuração orienta você na preparação do MHM Rentiva em uma nova instalação do WordPress e na configuração das opções. Você pode reabrir este assistente a qualquer momento em **MHM Rentiva > Assistente de configuração**. Ele tem cinco etapas numeradas, cada uma exibida como um cartão: Verificação do sistema, Páginas obrigatórias, Configurações de e-mail, Interface e exibição e Resumo e testes.

Em uma tela estreita (um celular ou uma janela pequena), a barra de etapas é substituída por uma única linha, por exemplo **Etapa 2 de 5: Páginas obrigatórias**.

---

## Etapa 1: Requisitos do sistema (Verificação do sistema)

Analisa seu ambiente WordPress para confirmar que o MHM Rentiva pode funcionar de forma confiável. Cada linha mostra o valor atual, o valor recomendado e um status. Resolva tudo o que estiver marcado como obrigatório antes de continuar:

- **WooCommerce:** É verificado se está instalado e ativo (obrigatório).
- **Versão do PHP:** Comparada com a versão mínima exigida pelo plugin (PHP 8.2+).
- **Versão do WordPress:** Comparada com a versão mínima exigida pelo plugin (WordPress 7.0+).
- **Versão do banco de dados:** Recomenda-se MySQL 5.7+ ou MariaDB 10.3+.
- **Limite de memória do PHP:** Recomenda-se 256 MB. Abaixo disso, a etapa mostra uma observação com a linha a ser adicionada ao `wp-config.php`.
- **`max_execution_time` do PHP:** *Aviso* abaixo de 60 segundos; aumente-o para importações grandes.
- **HTTPS / SSL:** *Aviso* se não for detectado um certificado SSL válido.
- **WP-Cron:** *Aviso* se o WP-Cron estiver desativado; os e-mails agendados e os lembretes precisam dele ou de um cron job real no servidor.
- **Entrega de e-mails:** *Aviso* se nenhum provedor SMTP for detectado.

As versões mínimas do PHP e do WordPress são lidas do próprio plugin, portanto esta etapa sempre corresponde aos requisitos reais do plugin.

**Enquanto uma verificação marcada como Obrigatória falhar, você não poderá continuar.** O botão fica acinzentado e a linha ao lado dele diz "Resolva os itens marcados como "Obrigatório" para continuar." Corrija essas linhas e recarregue a página. **Pular assistente** continua funcionando.

---

## Etapa 2: Páginas obrigatórias

O MHM Rentiva usa páginas personalizadas do WordPress para pesquisa, detalhes do veículo, reserva e contato (páginas de shortcode). Você pode criar essas páginas com o botão **Criar páginas ausentes** ou abrir **Abrir páginas de shortcode** para vincular páginas existentes. As páginas configuradas pelo assistente (com seus URLs recomendados) são:

1. **Formulário de reserva** (`[rentiva_booking_form]`) -> `/booking-form/`
2. **Pesquisa unificada** (`[rentiva_unified_search]`) -> `/unified-search/`
3. **Resultados da pesquisa** (`[rentiva_search_results]`) -> `/search-results/`
4. **Detalhes do veículo** (`[rentiva_vehicle_details]`) -> `/vehicle-details/`
5. **Lista de veículos** (`[rentiva_vehicles_list]`) -> `/vehicles-list/`
6. **Formulário de contato** (`[rentiva_contact]`) -> `/contact-form/`

A tabela de páginas mostra o endereço real de uma página que já existe; para uma página ausente, mostra o endereço que **Criar páginas ausentes** criará, que é o nome da página no idioma do site (um número é adicionado se o endereço já estiver em uso). Em um site com links permanentes Simples, a tabela mostra links `?page_id=`. As páginas criadas usam o layout de página largo.

:::info Páginas opcionais
As páginas **Grade de veículos** (`[rentiva_vehicles_grid]`) e **Comparação de veículos** (`[rentiva_vehicle_comparison]`) são opcionais e não são exigidas pelo assistente. Você pode criá-las manualmente conforme necessário.
:::

Um status "Presente" ou "Ausente" é exibido ao lado de cada página, junto com um link "Editar" para as páginas existentes.

---

## Etapa 3: Configurações de e-mail e notificações

A tela em que você configura os dados do remetente e as notificações automáticas por e-mail das reservas.
*O assistente avisa logo de início que o sistema de e-mail padrão do WordPress pode ser pouco confiável e recomenda um plugin SMTP, como WP Mail SMTP ou Fluent SMTP.*

**Campos de configuração:**
- **Nome do remetente** e **E-mail do remetente:** O nome e o endereço usados nos e-mails enviados aos clientes.
- **Endereço de resposta (Reply-To):** Para onde o e-mail vai quando um cliente clica em "Responder".
- **Modo de teste** e **Endereço de e-mail de teste:** Enquanto o modo de teste estiver ativado, todos os e-mails vão apenas para o endereço de teste. Desative-o antes de colocar o site no ar.

**Opções de automação:**
- **Envio de e-mails ativado**
- **Envio automático de e-mails ativado** (por exemplo, quando o status de uma reserva muda)
- **Registrar e-mails no tipo de post de registro de e-mails:** mantém um registro dos e-mails enviados.

---

## Etapa 4: Interface e exibição

Configurações básicas financeiras, de duração e de cores que aparecem no lado do cliente, nos formulários de reserva e nos cartões de veículos:

- **Moeda e posição da moeda:** *O MHM Rentiva se integra ao WooCommerce.* Com o WooCommerce ativo, o assistente mostra "Gerenciado pelo WooCommerce: …" e não altera a moeda; um link leva você às Configurações do WooCommerce caso precise fazer uma alteração.
- **Dias de aluguel padrão:** A duração padrão do aluguel preenchida previamente nos formulários (1–30).
- **Mínimo de dias de aluguel:** O número mínimo de dias que o sistema aceitará.
- **Máximo de dias de aluguel:** Um limite que impede aluguéis excessivamente longos.
- **Cor de destaque:** A mesma configuração de **Configurações > Interface e exibição > Cores** (Automática ou Personalizada, com pré-visualização).

:::info Alterado na versão 6.4.0
As opções "Mostrar selos de recursos" e "Mostrar selo de disponibilidade" dos cartões de veículos foram removidas; agora isso é controlado por parâmetros de shortcode (`show_features`, `show_badges` etc.).
:::

---

## Etapa 5: Resumo e testes

Lista todas as etapas com seus status. Se a sua estrutura de links permanentes for "Simples", um aviso pede que você a altere (por exemplo, para "Nome do post") para que as páginas do site funcionem. Use **Abrir configurações**, **Revisar páginas de shortcode** ou **Enviar e-mail de teste** para verificar tudo e, em seguida, clique em **Concluir configuração**.

## Veículos de exemplo {#sample-vehicles}

Desde a versão 6.8.0, um pacote de tema pode adicionar veículos de exemplo para que um site novo não pareça vazio. O próprio MHM Rentiva não adiciona nenhum.

**O que os visitantes veem.** Os exemplos aparecem nas suas listas de veículos e têm páginas próprias, mas os visitantes não podem alugá-los. Na página do veículo, o cartão de reserva é substituído pela frase **Este é um veículo de exemplo e não pode ser alugado.** Os cartões não têm botão de reserva e a comparação não tem link de escolha para eles.

**Sua reserva de teste.** Um administrador do site ainda pode reservar um exemplo para testar o site. Um exemplo com uma reserva ou um pedido não pode ser excluído até que você exclua essa reserva.

**Alterar um exemplo não o torna seu.** Ele continua sendo um exemplo e os visitantes continuam sem poder alugá-lo. Para alugar seu próprio carro, adicione um novo veículo.

### Excluir os veículos de exemplo

Enquanto houver exemplos no site, um aviso acima de **MHM Rentiva > Veículos** informa quantos existem. Clique em **Excluir os exemplos** nesse aviso. A tela **Excluir os veículos de exemplo** os separa em três grupos:

| Grupo | O que acontece |
| :--- | :--- |
| **… veículos de exemplo serão excluídos** | Exemplos que você não alterou. **Mostrar a lista** exibe os nomes deles. |
| **Você alterou … veículos** | Você alterou o nome, o preço, as fotos ou os detalhes. Eles são mantidos, a menos que você marque **Excluir este também** ao lado de um veículo. |
| **… veículos não podem ser excluídos** | Eles têm uma reserva ou estão em um pedido. A tela inclui um link para ela. Se for sua própria reserva de teste, exclua-a primeiro (também da Lixeira) e depois volte. |

Clique no botão de exclusão e confirme com **Sim, excluir**. **Isso não pode ser desfeito:** os veículos e suas fotos são excluídos permanentemente.

O que é mantido:
- os veículos que você adicionou, suas páginas e seu menu,
- um exemplo com uma reserva ou um pedido,
- uma foto usada por outro conteúdo ou cujo texto você alterou,
- uma categoria de veículo que ainda contém um veículo ou outra categoria, ou que você alterou.

---

### Resumo da seção
- O Assistente de configuração começa com uma verificação do sistema e usa o WooCommerce para a moeda, oferecendo a você uma base sólida.
- Depois que o assistente é concluído, as páginas obrigatórias, os shortcodes e a automação de e-mails ficam prontos.

### Histórico de alterações
| Data | Versão | Observação |
| :--- | :--- | :--- |
| 27.12.2026 | 6.8.0 | O botão Continuar fica bloqueado enquanto uma verificação obrigatória falha; rótulo de etapa em uma linha em telas estreitas; veículos de exemplo e como excluí-los. |
| 24.12.2026 | 6.7.1 | A versão mínima do PHP é 8.2. |
| 02.12.2026 | 6.5.1 | Os endereços de página recomendados são os reais; as páginas criadas usam o layout largo. |
| 18.11.2026 | 6.4.0 | O assistente reflete as cinco etapas reais (a etapa de licença não faz parte do assistente); cor de destaque adicionada; etapas de e-mail e de exibição atualizadas; versões mínimas lidas do plugin. |
| 23.04.2026 | 4.27.2 | Documentação sincronizada com a versão atual do plugin. |
| 27.03.2026 | 4.22.1 | Lista de páginas obrigatórias atualizada: `rentiva_vehicle_details` adicionada, `rentiva_vehicles_grid` e `rentiva_vehicle_comparison` removidas (agora opcionais). 7 -> 6 páginas. |
| 19.03.2026 | 4.21.2 | Guia de uso criado. |
