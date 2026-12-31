---
id: security-privacy
title: "Arquitetura de segurança e privacidade dos fornecedores"
sidebar_label: "Segurança e privacidade"
sidebar_position: 30
---

![Versão](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Atualizado](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Recurso Pro
Esta página documenta um recurso do complemento **MHM Rentiva Pro**. Ele não faz parte da edição gratuita
Lite no WordPress.org e requer o Pro instalado junto com o Lite, além de uma licença válida.
Consulte [Edições — Lite vs Pro](/docs/) para ver a divisão completa ou adquira o Pro em [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Objetivo
O MHM Rentiva usa uma arquitetura de segurança em várias camadas (defesa em profundidade) para proteger os dados financeiros e as informações pessoais dos fornecedores. Esta página explica os métodos de criptografia, o isolamento de dados e os mecanismos de trilha de auditoria.
:::

# 🛡️ Camadas de segurança e privacidade

Os dados dos fornecedores são protegidos por quatro camadas principais, do nível do banco de dados até a interface do aplicativo.

---

## 🔒 1. Criptografia de dados financeiros (IBAN e documentos)

Os IBANs e os documentos de identidade dos fornecedores nunca são armazenados como texto simples.

- **Cifra:** criptografia autenticada moderna (XChaCha20-Poly1305). Um valor fica vinculado ao seu proprietário e ao seu campo, portanto não pode ser copiado para outro registro e continuar podendo ser aberto. Os IBANs armazenados pelo MHM Rentiva antes da versão 6.3.0 foram convertidos na atualização; um IBAN que não pôde ser convertido é listado em um aviso, e o fornecedor o informa novamente em **Meu perfil** (você o aprova).
- **Chave:** por padrão, é derivada das chaves do WordPress (salts). Você pode adicionar uma chave própria: defina `MHM_RENTIVA_SENSITIVE_KEY` em `wp-config.php` (um valor de 32 bytes codificado em base64). Enquanto nenhuma estiver definida, a página Gerenciamento de fornecedores exibe um aviso com uma linha pronta. Adicione-a uma única vez, acima de "That's all, stop editing!", e não altere as chaves do WordPress na mesma edição. **Entendi, não mostrar novamente** oculta o aviso para você quando seus salts estão em `wp-config.php`; a recomendação continua disponível em **Ferramentas > Saúde do site**.
- **Mantenha a linha.** Os dados salvos com a chave não podem ser lidos sem ela. Se a chave estiver ausente ou for diferente, você verá um aviso de erro e os IBANs e documentos não poderão ser lidos; restaurar o valor anterior resolve o problema, enquanto definir uma nova chave não recupera nada. Leve a linha junto com as chaves do WordPress quando você migrar o site.
- **A visualização é registrada.** O IBAN fica mascarado em todos os lugares; **Mostrar** na página do fornecedor ou na janela de aprovação o revela, e cada revelação, cada abertura de documento, decisão sobre IBAN, decisão sobre repasse e alteração de comissão é gravada em um log de auditoria com o administrador e o horário.
- **Documentos** são mantidos em armazenamento privado, não na biblioteca de mídia pública.

:::warning Chaves
Se você depende apenas das chaves do WordPress, alterá-las em `wp-config.php` torna ilegíveis os IBANs e documentos existentes. Faça backup das chaves ou defina `MHM_RENTIVA_SENSITIVE_KEY`.
:::

---

## 🚦 2. Aprovação de alterações em campos de alta criticidade

Um fornecedor não pode alterar o IBAN por conta própria; aplica-se um **Processo de aprovação do administrador**.

### Fluxo de alteração do IBAN
1. **Solicitação:** no painel do fornecedor (**Meu perfil > Conta de pagamento**), o fornecedor informa o novo IBAN e solicita um código.
2. **Código:** um código de 6 dígitos é enviado por e-mail para o endereço da conta (válido por 15 minutos, uso único). O fornecedor o informa para enviar a solicitação. Se o endereço de e-mail da conta tiver sido alterado nas últimas 72 horas, nenhuma solicitação é aceita.
3. **Aguardando:** o novo IBAN é armazenado criptografado como uma solicitação pendente; os repasses continuam sendo feitos para o IBAN registrado. Você e o fornecedor recebem um e-mail.
4. **Decisão:** em **Gerenciamento de fornecedores > Solicitações de IBAN**, você aprova ou rejeita a solicitação. O fornecedor recebe o resultado por e-mail.

**Redefinir o IBAN** na página do fornecedor remove o IBAN (o fornecedor recebe um e-mail), e o fornecedor informa um novo da mesma forma. No caso de uma conta cancelada, você mesmo informa os dados bancários.

## 📁 3. Isolamento de dados e mídia

Os fornecedores não podem acessar os dados ou arquivos de mídia de outros usuários.

- **Isolamento de mídia:** o filtro `ajax_query_attachments_args` restringe os fornecedores a ver apenas as imagens que eles próprios enviaram.
- **Isolamento do painel:** a classe `VendorOwnershipEnforcer` adiciona automaticamente um filtro `post_author` a todas as consultas ao banco de dados, impedindo acessos não autorizados.

---

## 📝 4. Trilha de auditoria

Todos os eventos críticos de segurança são registrados por meio de `AdvancedLogger`.

| Evento | Conteúdo | Nível |
|---|---|---|
| Alteração de IBAN | "O fornecedor #X solicitou uma alteração de IBAN." | `INFO` |
| Tentativa de login | Tentativas de login malsucedidas no painel do fornecedor. | `WARNING` |
| Aprovação de repasse | "O administrador #Y aprovou um repasse para o fornecedor #X." | `CRITICAL` |

Os logs podem ser monitorados na seção **Logs do sistema** do painel administrativo e são excluídos automaticamente com base na configuração `mhmrentiva_log_retention_days`.

---

## 🧾 5a. Dados do fornecedor nos documentos da reserva

Desde o MHM Rentiva Pro 6.8.0. Um documento de reserva entregue a um locatário (contrato de aluguel, registros de entrega e devolução) referente ao veículo de um fornecedor imprime uma linha **Proprietário do veículo**. Somente estes itens do perfil do fornecedor chegam a ela, e apenas como texto simples, um por linha, com no máximo 120 caracteres:

- o nome do titular da conta (o nome de exibição, caso não haja um) e a cidade;
- a repartição fiscal e um número fiscal de **10 dígitos**. Um número de 11 dígitos é um número de identificação pessoal e nunca é impresso.

O IBAN, o endereço de e-mail, o número de telefone e os documentos enviados nunca são impressos. Os dados são uma declaração do próprio fornecedor e não são verificados. Eles são copiados para o documento no momento em que ele é selado, de modo que a cópia do locatário, a impressão e a exportação de dados pessoais os trazem como eram naquele momento, e o documento é mantido pelo período de retenção que você definir, como qualquer outro. A linha é adicionada mesmo quando a licença expirou. Consulte [Documentos de aluguel](../03-features-usage/rental-documents.md).

---

## ⚙️ 5. Resumo técnico de segurança

| Mecanismo | Tipo de proteção | Detalhe |
|---|---|---|
| **Nonce (CSRF)** | Segurança de formulários | Token exclusivo para cada operação AJAX e de formulário. |
| **Capacidade** | Autorização | O acesso fora da função `rentiva_vendor` é bloqueado. |
| **Mascaramento** | Privacidade | Apenas os últimos 4 dígitos dos IBANs são exibidos na interface. |

## Resumo da seção
- Os IBANs e os documentos de identidade são armazenados criptografados, opcionalmente com uma chave própria em `wp-config.php`.
- Alterações críticas estão sujeitas à aprovação do administrador.
- O isolamento em várias camadas mantém os dados dos fornecedores separados uns dos outros.

## Registro de alterações
| Data | Versão | Observação |
|---|---|---|
| 14.12.2026 | Pro 6.8.0 | Documentados os dados do fornecedor impressos nos documentos de reserva do veículo de um fornecedor. |
| 01.12.2026 | Pro 6.7.0 | Documentados a criptografia, a `MHM_RENTIVA_SENSITIVE_KEY` opcional, a alteração de IBAN pelo fornecedor com código enviado por e-mail e o log de auditoria. |
| 23.04.2026 | 4.27.2 | Tradução para o inglês adicionada. |
| 19.03.2026 | 4.21.2 | Adicionados detalhes sobre criptografia de dados, fluxo de aprovação de IBAN e isolamento de mídia. |
