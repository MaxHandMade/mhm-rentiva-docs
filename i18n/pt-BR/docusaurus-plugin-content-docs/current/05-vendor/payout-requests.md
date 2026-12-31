---
id: payout-requests
title: "Solicitações de repasse"
sidebar_label: "Solicitações de repasse"
sidebar_position: 1
---

![Versão](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Atualizado](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Recurso Pro
Esta página documenta um recurso do complemento **MHM Rentiva Pro**. Ele não faz parte da edição gratuita
Lite no WordPress.org e exige o Pro instalado junto com o Lite, além de uma licença válida.
Consulte [Edições — Lite vs Pro](/docs/) para ver a divisão completa ou adquira o Pro em [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

Quando o marketplace de fornecedores está ativo, o pagamento do que os fornecedores ganharam é gerenciado na tela **MHM Rentiva > Solicitações de repasse**.

:::info O MHM Rentiva não movimenta dinheiro
Você envia o pagamento pelo seu próprio banco, para o IBAN exibido na solicitação. Aprovar uma solicitação no MHM Rentiva apenas registra que você pagou: o fornecedor recebe o recibo por e-mail e o valor sai do saldo dele.
:::

---

## 📅 Fluxo de solicitação de repasse

1. **Solicitação:** o fornecedor pede um repasse no painel do fornecedor (**Ganhos e repasses > Solicitar um pagamento**). O valor precisa atingir o valor mínimo de repasse e o fornecedor precisa ter um IBAN cadastrado. Um fornecedor pode ter apenas uma solicitação aberta por vez. Um administrador também pode abrir uma: quando um fornecedor é cancelado e bloqueado, todo o saldo restante vai para uma única solicitação, sem valor mínimo (ela é marcada como **Solicitação de encerramento**).
2. **Análise:** você vê as solicitações aguardando na tela.
3. **Pagamento:** você envia o valor pelo seu banco.
4. **Aprovação:** você aprova a solicitação e informa o número da transferência do banco. O recibo é emitido e a solicitação passa a **Paga**.

### A tela
- **Cartões:** **Solicitações aguardando**, **Total aguardando**, **Pago neste mês** e **Aguardando há mais tempo**.
- **Abas:** **Aguardando**, **Pagas**, **Rejeitadas**, **Com falha** e **Todas**, com uma busca por fornecedor e **Baixar como CSV**.
- **Tabela:** solicitação, fornecedor, valor, saldo disponível, IBAN, data, status e os botões **Aprovar** e **Recusar**. Uma solicitação sem IBAN exibe *Sem IBAN* e tem um link para a página do fornecedor, onde você pode obter os dados bancários.
- **Aprovar:** a janela mostra o fornecedor, o valor e o IBAN (a visualização do IBAN é registrada). Você marca *Enviei o valor para este IBAN do meu próprio banco.* e pode adicionar a **Referência bancária**, que é impressa no recibo. **Aprovar e enviar o recibo** conclui a operação. Selecione várias linhas e use **Aprovar selecionadas** para aprová-las de uma vez.
- **Recusar:** um **Motivo da rejeição** é obrigatório. O valor permanece no saldo do fornecedor; o fornecedor recebe o motivo por e-mail e o vê no painel.
- **Repasses congelados:** enquanto **Configurações > Marketplace de fornecedores > Repasses aos fornecedores > Congelar todos os repasses aos fornecedores** estiver ativado, nada pode ser aprovado e a tela informa isso. O **Valor mínimo de repasse** fica na mesma seção.

## 🏧 Parâmetros de cálculo dos ganhos

O sistema considera os seguintes itens:
- **Valor total do aluguel:** o valor líquido do aluguel do veículo.
- **Comissão da plataforma:** a parte retida pelo administrador.
- **Receita extra:** receita adicional de serviços como seguro, cadeirinha infantil etc.

<div style={{ border: '1px solid #e5e7eb', padding: '20px', borderRadius: '8px', background: '#f9fafb', marginBottom: '20px' }}>
  <strong>📸 Imagem em breve: lista de solicitações de repasse</strong><br/>
  <em>A tela de gerenciamento de repasses do MHM Rentiva aparecerá aqui.</em>
</div>

---

## 📄 Extratos de repasse (v4.61.0)

Quando você aprova um repasse, o sistema gera automaticamente um **extrato de pagamento** (_hakediş makbuzu_) para o período coberto por esse repasse. O extrato é **numerado sequencialmente** (por exemplo, `MKB-2026-0001`) e congelado como um **registro imutável** no momento da aprovação — ele nunca é reescrito depois, então sempre reflete os valores como eram quando o fornecedor foi pago.

O extrato lista todas as movimentações do livro-razão no período — ganhos e eventuais penalidades — com os totais do período e o valor pago. O fornecedor recebe automaticamente um **e-mail** com um link para visualizá-lo e imprimi-lo pelo painel.

### Onde encontrá-lo

- **Administrador:** o número do extrato e um link **Ver** aparecem na tela **Solicitações de repasse**, ao lado do repasse aprovado.
- **Fornecedor:** o extrato aparece nas solicitações de repasse do fornecedor (**Recibo**), e o e-mail leva diretamente a ele (aberto dentro da própria sessão do fornecedor no painel).

### Detalhamento da comissão

Cada linha de ganho no extrato mostra a divisão completa, para que o fornecedor veja exatamente como o valor líquido foi calculado:

| Coluna | Significado |
| :--- | :--- |
| **Bruto** | O valor total da reserva antes da comissão. |
| **Comissão** | A taxa da plataforma e o valor deduzido (por exemplo, `%20 · 400.00`). |
| **Líquido** | O que o fornecedor realmente ganhou (Bruto − Comissão). |

Uma linha **"Total de comissão deduzida"** do período soma a comissão de todos os ganhos do extrato. As linhas de penalidade e de reembolso mostram "—" em Bruto/Comissão (elas não têm comissão). Os extratos emitidos **antes da v4.61.0** não foram registrados com esse detalhamento e mostram apenas o valor líquido.

**Reembolsos do período.** Os reembolsos a clientes ficam em uma linha separada, **Reembolsos do período**, e não são contados como penalidades. Um extrato anterior mostra cada reembolso uma única vez. Os totais não mudam.

### Identidade visual do extrato

O extrato traz a identidade da sua empresa. Em **Configurações → Marketplace de fornecedores → Extrato de repasse** você pode definir:

- Nome da empresa, endereço, repartição fiscal e número de inscrição fiscal, telefone e e-mail
- Um **logotipo** da empresa
- Uma **nota de rodapé** personalizada (por exemplo, um aviso legal)

A identidade visual é aplicada **quando o extrato é visualizado**, então qualquer alteração nessas configurações aparece imediatamente em todos os extratos — inclusive nos já emitidos.

---

## 🛠️ Infraestrutura técnica

Todos os registros de ganhos são armazenados de forma atômica na tabela `mhmrentiva_ledger`. Um reembolso é lançado como débito para o fornecedor cujo crédito ele estorna. Os extratos são armazenados como um snapshot imutável no registro do repasse aprovado e renderizados sob demanda.

---

### Resumo da seção
- **Repasse** é o sistema que gerencia os ganhos dos fornecedores.
- **O controle de saldo** é atualizado automaticamente após cada reserva.
- **As solicitações** são finalizadas com a aprovação do administrador.

### Registro de alterações
| Data | Versão | Observação |
| :--- | :--- | :--- |
| 02.12.2026 | Pro 6.7.1 | Os reembolsos a clientes ficam em uma linha separada, Reembolsos do período, no extrato de repasse. |
| 01.12.2026 | Pro 6.7.0 | Tela Solicitações de repasse documentada: você envia o pagamento, aprova com a referência bancária ou recusa com um motivo, aprovação em massa, CSV, solicitações de encerramento, uma solicitação aberta por fornecedor. |
| 29.06.2026 | 4.61.0 | Extratos de repasse (numerados, imprimíveis), detalhamento da comissão e identidade visual do extrato documentados. |
| 23.04.2026 | 4.27.2 | Tradução para o inglês adicionada. |
| 18.03.2026 | 4.21.2 | Novo documento criado. |
