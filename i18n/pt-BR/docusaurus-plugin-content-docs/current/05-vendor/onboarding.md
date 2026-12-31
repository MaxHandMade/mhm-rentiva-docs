---
id: onboarding
title: "Cadastro de fornecedores"
sidebar_label: "Cadastro"
sidebar_position: 2
---

![Versão](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Atualizado](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Recurso Pro
Esta página documenta um recurso do complemento **MHM Rentiva Pro**. Ele não faz parte da edição gratuita
Lite no WordPress.org e exige o Pro instalado junto com o Lite, além de uma licença válida.
Consulte [Edições — Lite vs Pro](/docs/) para ver a divisão completa ou adquira o Pro em [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Objetivo
Esta página traz uma explicação técnica do processo de cadastro de fornecedores — do formulário de solicitação à aprovação pelo administrador, atribuição de função e sincronização de dados.
:::

# 🚀 Processo de cadastro de fornecedores

O módulo de cadastro do MHM Rentiva usa um **mecanismo de aprovação em duas etapas** para garantir uma estrutura de Marketplace controlada.

---

## 📝 1. Formulário de solicitação e shortcode

As solicitações de fornecedores são enviadas por meio de um formulário renderizado pelo shortcode `[rentiva_vendor_apply]`.

### Implementação técnica
- **Classe:** `MHMRentiva\Admin\Frontend\Shortcodes\Vendor\VendorApply`
- **Manipulador AJAX:** É executado pelo método `handle_ajax()` na ação `mhmrentiva_vendor_apply`.
- **Segurança:** A proteção contra CSRF é feita com `wp_create_nonce('mhmrentiva_vendor_apply_nonce')` em cada solicitação.

### Campos obrigatórios
| Campo | Chave meta | Tipo | Criptografado |
|---|---|---|---|
| Nome completo | `_vendor_full_name` | Texto | Não |
| Telefone | `_vendor_phone` | Texto | Não |
| Cidade / Região | `_vendor_city` | SelectWoo | Não |
| **IBAN** | `_vendor_iban` | Texto | **Sim (criptografado)** |
| **Titular da conta** | `_vendor_account_holder` | Texto | Não |
| Documento de identidade | `_vendor_doc_id` | Arquivo | Não |
| Carteira de motorista | `_vendor_doc_license` | Arquivo | Não |
| Comprovante de endereço | `_vendor_doc_address` | Arquivo | Não |

### Campos opcionais
| Campo | Chave meta | Tipo | Observação |
|---|---|---|---|
| Repartição fiscal | `_vendor_tax_office` | Texto | Adicionado na v4.23.1 |

:::info Alterações no formulário na v4.23.1
- **Áreas de atendimento:** A seção de caixas de seleção foi removida e substituída por uma nota informativa.
- **Seguro do veículo:** Removido do formulário de solicitação e transferido para o formulário de envio de veículo (`[rentiva_vehicle_submit]`).
- **Seleção de cidade:** Convertida de um campo de texto (`<datalist>`) para um componente `<select>` + SelectWoo do WooCommerce (`CityHelper::render_select()`).
- **Titular da conta:** Novo campo obrigatório — informações do titular da conta bancária.
- **Repartição fiscal:** Novo campo opcional.
:::

### Contrato de fornecedor (v4.61.0)

Você pode exigir que os candidatos leiam e aceitem um **contrato de fornecedor** antes de poderem enviar a solicitação.

- Ative **Exigir contrato de fornecedor** em **Configurações → Marketplace de fornecedores → Contrato de fornecedor**. O campo **Texto do contrato** logo abaixo contém o texto exibido aos candidatos.
- Quando ativado, o formulário de solicitação exibe o contrato e uma **caixa de seleção de consentimento obrigatória** — o formulário não pode ser enviado até que ela seja marcada. A mesma exigência é aplicada **no lado do servidor**, de modo que essa barreira não pode ser contornada adulterando o formulário.
- A aceitação é armazenada como prova (com **data e hora**) na solicitação e exibida nos detalhes da solicitação, dando a você um registro de quem aceitou e quando.
- **Texto vazio:** se você ativar o contrato e deixar o texto vazio, os candidatos verão um modelo integrado com oito seções: seus veículos e anúncios, reservas, comissão e repasses, cancelamentos, danos, seguro e responsabilidade, dados pessoais, suspensão e encerramento do contrato, e alterações. O modelo é um ponto de partida, não uma orientação jurídica: revise-o e adapte-o ao seu negócio e à legislação local.
- **Formatação:** o texto aceita formatação simples: `# Heading`, `**bold**`, `- list item` e `---` para uma linha. Nenhum outro HTML é exibido.

---

## 🛡️ 2. Verificações de elegibilidade (`Eligibility`)

Antes que um usuário possa se candidatar, as seguintes regras são verificadas via `VendorApplicationManager::can_apply()`:
1. O usuário não pode já ter a função `rentiva_vendor`.
2. Não pode existir nenhuma solicitação pendente.
3. A verificação `Mode::canUseVendorMarketplace()` deve confirmar que a licença oferece suporte a este recurso.

---

## 🔒 3. Armazenamento e segurança dos dados

As solicitações são armazenadas como entradas do CPT `mhmrentiva_vendor_app`.

### Criptografia de IBAN e documentos
IBANs e documentos de identidade nunca são gravados no banco de dados como texto simples; eles são criptografados e vinculados ao respectivo registro, e os documentos são mantidos em armazenamento privado. Você pode protegê-los com uma chave própria. Consulte [Segurança e privacidade](/docs/vendor/security-privacy).

---

## ⚙️ 4. Aprovação pelo administrador e atribuição de função

### Fluxo de aprovação (`Approve`)
Quando "Aprovar" é clicado no painel administrativo, `VendorOnboardingController::approve()` executa as seguintes etapas em sequência:
1. **Promoção de função:** O usuário recebe a função `rentiva_vendor`.
2. **Sincronização de metadados:** Os dados do post da solicitação (`_vendor_*`) são copiados para as tabelas de metadados do usuário (`_mhmrentiva_vendor_*`). A partir da v4.23.1, os campos `_vendor_account_holder` e `_vendor_tax_office` também são sincronizados.
3. **Registro:** A data de aprovação e o ID do administrador que aprovou são registrados.
4. **Notificação:** O hook `mhmrentiva_vendor_approved` é disparado.

### Fluxo de rejeição (`Reject`)
Quando o administrador rejeita uma solicitação:
1. O status da solicitação é alterado para `trash`.
2. O motivo da rejeição é gravado em `_vendor_rejection_note`.
3. O hook `mhmrentiva_vendor_rejected` é disparado.

---

## 📧 5. Notificações por e-mail

Todas as mudanças de status no ciclo de vida do fornecedor são tratadas pela classe `VendorNotifications`:
- **Solicitação recebida:** O candidato é notificado de que a solicitação está em análise.
- **Aprovada:** São enviadas uma mensagem de boas-vindas e as informações de acesso ao painel.
- **Rejeitada:** É enviado um e-mail informativo com o motivo da rejeição.

---

## 🚗 6. Processo de envio de veículos (v4.23.0)

Depois que um fornecedor é aprovado, ele pode adicionar veículos usando o formulário `[rentiva_vehicle_submit]`. Recursos adicionados na v4.23.0:

### Seleção de local/rota filtrada por cidade
Os locais e rotas de traslado são filtrados com base no valor meta `_vendor_city` do fornecedor. `LocationProvider::get_by_city()` é usado para consultar por cidade.

### Preço por rota
Os fornecedores podem definir seu próprio preço para cada rota. A faixa `min_price` / `max_price` definida pelo administrador é aplicada. Chave meta: `_mhmrentiva_transfer_route_prices` (JSON).

### Campos de capacidade
- **Capacidade de passageiros:** Número máximo de passageiros.
- **Limites de bagagem:** Capacidade de bagagens grandes e pequenas.

### Envio do documento de registro do veículo
Os fornecedores podem enviar o documento de registro do veículo pelo formulário. Esse documento é analisado pelo administrador para verificação.

### Envio do documento de seguro do veículo (v4.23.1)
Um documento de seguro pode ser enviado além do registro. Chave meta: `_mhmrentiva_vehicle_insurance_doc`. Este campo foi transferido do formulário de solicitação para o formulário de envio de veículo — permitindo um documento de seguro separado para cada veículo.

### Barreira de anúncio pago (v4.24.1)

Se o sistema de anúncios pagos estiver ativado pelo administrador, o veículo é salvo como **rascunho** quando o fornecedor envia o formulário, e o fornecedor é redirecionado para a página de pagamento do WooCommerce. Após a conclusão do pagamento, o veículo passa automaticamente para o status "Revisão pendente". Consulte [Sistema de anúncios pagos](/docs/vendor/vendor-management#-paid-listing-system-v4241) para mais detalhes.

### Edição e nova revisão
Quando um fornecedor altera um campo crítico (marca, modelo, placa etc.), o veículo é automaticamente colocado de novo na fila de revisão (`VendorVehicleReviewManager`). Alterações menores (preço, descrição) são publicadas imediatamente.

### Selo de fornecedor
Os veículos de fornecedores são marcados com um selo de fornecedor nos cards de veículos.

---

### O que o candidato vê (6.7.0)
O formulário (**Informações pessoais**, **Informações financeiras**, **Sobre você**, **Documentos obrigatórios** e, quando ativado, **Contrato de fornecedor**) também está na aba **Torne-se um fornecedor** de Minha conta. **Número de identificação fiscal** (10 ou 11 dígitos) e **Repartição fiscal** são opcionais; **Biografia curta** é exibida no perfil público. O IBAN é verificado quando o formulário é enviado. Após o envio, o candidato vê *Sua solicitação está em análise.* e recebe o resultado por e-mail. Um fornecedor suspenso vê *Sua conta de fornecedor está suspensa.* Um fornecedor aprovado vê *Você já é um fornecedor neste site.* com um botão **Ir para o painel do fornecedor**. Uma conta cujo status de fornecedor você cancelou e bloqueou vê *Esta conta não pode se candidatar para se tornar fornecedor.* com **Ver veículos** e **Escrever à administração**.

### O formulário de anúncio no painel do fornecedor (6.7.0)
**+ Novo anúncio** no painel do fornecedor abre o formulário de veículo dentro do painel. A cidade é a que consta em **Meu perfil** e é somente leitura; o local de retirada não é solicitado para veículos exclusivos de traslado; cor e quilometragem são opcionais; a cilindrada do motor não é solicitada para um veículo elétrico. As fotos vão se acumulando à medida que o fornecedor as adiciona (a primeira é a foto principal, cada uma pode ser removida e um contador mostra quantas do mínimo e do máximo estão sendo usadas). Os documentos de registro e de seguro são vistos somente por você. Com uma taxa de anúncio, o fornecedor é levado à página de pagamento após o envio; caso contrário, o anúncio vai para revisão e, uma vez aprovado, permanece ativo durante o período do anúncio.

## Resumo da seção
- O processo de cadastro é totalmente baseado em AJAX e não exige atualização da página.
- Dados financeiros sensíveis (IBAN) e documentos de identidade são armazenados criptografados.
- A sincronização de função e metadados é executada como uma operação atômica.
- O formulário de solicitação aceita o envio de 3 documentos (identidade, carteira de motorista, comprovante de endereço). O documento de seguro foi transferido para o formulário de envio de veículo na v4.23.1.
- O formulário de envio de veículo inclui seleção de local/rota filtrada por cidade, preço por rota e envio do documento de seguro.
- A seleção de cidade usa o componente SelectWoo em todos os formulários (v4.23.1).
- Se o recurso de anúncios pagos estiver ativado, o envio do formulário de veículo redireciona para a página de pagamento do WC (v4.24.1).

## Registro de alterações
| Data | Versão | Observação |
|---|---|---|
| 01.12.2026 | Pro 6.7.0 | Estados da solicitação, o formulário de anúncio dentro do painel do fornecedor e a criptografia de IBANs e documentos atualizados. |
| 18.11.2026 | Pro 6.5.0 | Documentados o modelo de contrato integrado para texto vazio e a formatação simples. |
| 29.06.2026 | 4.61.0 | Documentada a barreira do contrato de fornecedor: caixa de seleção de consentimento obrigatória no formulário de solicitação, aplicação no lado do servidor e prova de aceitação com data e hora na solicitação. |
| 23.04.2026 | 4.27.2 | Tradução para o inglês adicionada. |
| 01.04.2026 | 4.24.1 | Barreira de anúncio pago: adicionado o fluxo envio do veículo → rascunho → pagamento no WC → revisão pendente. |
| 28.03.2026 | 4.23.1 | Formulário de solicitação: Áreas de atendimento e Seguro do veículo removidos. Titular da conta (obrigatório) e Repartição fiscal (opcional) adicionados. Seleção de cidade convertida para SelectWoo. Documento de seguro do veículo transferido para o formulário de envio de veículo. Sincronização de metadados atualizada. |
| 27.03.2026 | 4.23.0 | Adicionados envio de documentos (4 tipos), processo de envio de veículos, seleção de rota filtrada por cidade, preço por rota, campos de capacidade e mecanismo de nova revisão. |
| 19.03.2026 | 4.21.2 | Página atualizada com detalhes da criptografia HMAC e da sincronização de metadados. |
