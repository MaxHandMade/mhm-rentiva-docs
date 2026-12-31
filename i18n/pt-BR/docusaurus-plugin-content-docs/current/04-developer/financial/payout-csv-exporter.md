---
id: payout-csv-exporter
title: "Exportador CSV de repasses (relatórios)"
sidebar_label: "Exportador CSV de repasses"
sidebar_position: 13
---

![Versão](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Atualizado](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Recurso Pro
Esta página documenta um recurso do complemento **MHM Rentiva Pro**. Ele não faz parte da edição gratuita
Lite no WordPress.org e exige o Pro instalado junto com o Lite, além de uma licença válida.
Consulte [Edições — Lite vs Pro](/docs/) para ver a divisão completa ou adquira o Pro em [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Objetivo
Esta página descreve o funcionamento técnico e as regras de segurança de dados do componente `PayoutCsvExporter`, que permite a exportação em massa dos registros financeiros de repasses.
:::

# 📊 Exportador CSV de repasses

`PayoutCsvExporter` é uma classe utilitária usada pelos administradores para auditar o histórico de repasses ou obter dados em massa para integrações bancárias. Ela transmite os dados diretamente para o navegador sem carregá-los na memória, garantindo alto desempenho.

---

## 🛠️ Funcionamento técnico

### 1. Acesso e segurança
A operação de exportação é executada por meio de um hook padrão `admin_post` do WordPress:
- **Endpoint:** `/wp-admin/admin-post.php?action=mhmrentiva_export_payouts`
- **Verificação de capacidade:** somente usuários com a capacidade `manage_options` (Administrador) podem acessá-la.
- **Verificação de nonce:** a validade da solicitação é verificada por meio de um **WP Nonce** com a chave `mhmrentiva_export_payouts`.

### 2. Formato dos dados (compatibilidade com o Excel)
O sistema usa **UTF-8 com BOM (Byte Order Mark)** para garantir que os arquivos CSV abram corretamente no Excel:
- **BOM:** a sequência de caracteres `\xEF\xBB\xBF` é adicionada ao início do arquivo.
- **Delimitador:** a vírgula padrão (`,`) é usada como delimitador.
- **Escape de fórmulas:** cada célula passa pela mesma regra das outras exportações do Pro (`CsvCell`). Uma célula que começa com `=`, `+`, `-` ou `@` (também após caracteres invisíveis, ou após um `;`, `,`, tabulação, `|` ou quebra de linha dentro da célula) recebe um `'` na frente, para que a planilha a abra como texto. Os nomes de fornecedores são o tipo de valor que isso protege.

---

## 📋 Estrutura das colunas do CSV (mapeamento)

As colunas do arquivo exportado e suas origens são as seguintes:

| Nome da coluna | Origem dos dados | Descrição |
| :--- | :--- | :--- |
| `Payout ID` | `Post ID` | Identificador único atribuído pelo sistema. |
| `Vendor Name` | Nome de exibição de `WP_User` | Nome completo do fornecedor que está recebendo o pagamento. |
| `Amount` | `_mhmrentiva_payout_amount` | Valor do repasse (formato decimal). |
| `Currency` | Moeda do WC | Moeda base do WooCommerce. |
| `CPT Status` | `post_status` | Status no lado do WordPress (Pendente, Aprovado etc.). |
| `Processor Status`| `_mhmrentiva_payout_status` | Código de status retornado pelo processador de pagamentos (n/a se pendente). |
| `Requested At` | `post_date_gmt` | Data e hora UTC da solicitação. |

---

## 🔒 Protocolos de segurança

### Mascaramento de PII (dados pessoais)
Como as saídas CSV são projetadas para auditoria financeira, as informações sensíveis do fornecedor (IBAN, CPF/CNPJ) não são incluídas nesta exportação por padrão. Esses dados só podem ser acessados pela camada de metadados criptografada dentro do registro de repasse.

### Registro de logs
Cada operação de exportação é registrada na tabela `mhmrentiva_payout_audit` com a ação "export_triggered". Quem baixou os dados, e quando, pode ser rastreado no sistema forense.

---

## 💡 Notas para desenvolvedores

Use o seguinte método no lado do PHP para gerar o link de exportação dinamicamente:

```php
// Get a secure (Nonce-protected) Export URL
$export_url = \MHMRentiva\Admin\PostTypes\Payouts\PayoutCsvExporter::get_export_url();
```

## Resumo da seção
- `PayoutCsvExporter` usa o método de **streaming** para grandes volumes de dados.
- Toda a operação é protegida por verificações de **nonce** e de **capacidade**.
- As saídas estão no formato **pronto para o Excel (UTF-8 BOM)**.

## Histórico de alterações
| Data | Versão | Observação |
|---|---|---|
| 01.12.2026 | Pro 6.7.0 | Escape de fórmulas em cada célula documentado. |
| 23.04.2026 | 4.27.2 | Tradução para o inglês adicionada. |
| 19.03.2026 | 4.21.2 | Página atualizada para refletir a lógica de streaming e a estrutura BOM para Excel no PayoutCsvExporter. |
