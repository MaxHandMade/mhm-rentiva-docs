---
id: export
title: "Exportar"
sidebar_position: 13
slug: /features-usage/export
---
![Versão](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Atualizado](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Recurso Pro
Esta página documenta um recurso do complemento **MHM Rentiva Pro**. Ele não faz parte da edição
Lite gratuita no WordPress.org e requer o Pro instalado junto com o Lite, além de uma licença válida.
Consulte [Edições — Lite vs Pro](/docs/) para ver a divisão completa ou adquira o Pro em [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

A tela Exportar grava os dados de aluguel em um arquivo para análise, contabilidade ou backup. Abra-a em **MHM Rentiva > Exportar** ou pelo botão **Exportar** no canto superior direito da lista de reservas.

:::info Quem pode exportar
Somente usuários com a permissão **manage options** (administradores) podem abrir a tela, baixar um arquivo ou usar as rotas REST. Uma função que tem apenas a permissão "export" do WordPress é recusada com um erro 403.
:::

---

## Escolha o que exportar

Três abas, cada uma com o número de registros que contém:

1. **Reservas:** os registros de reserva com dados do cliente, do veículo e do pagamento.
2. **Veículos:** o inventário de veículos, suas especificações e preços.
3. **Registros do aplicativo:** os registros de log do aplicativo.

A aba escolhida é mantida no endereço da página.

![Tela Exportar](/img/docs/screens/export-screen.webp)

*Exportar: abas, filtros, visualização, a caixa do arquivo e o histórico de exportações*

---

## Filtros

A caixa **Quais reservas / Quais veículos / Quais registros** restringe o arquivo. Um filtro vazio inclui todos os registros.

| Aba | Filtros |
| :--- | :--- |
| **Reservas** | **Criado em** (Qualquer período, Hoje, Ontem, Últimos 7 dias, Últimos 30 dias, Este mês, Mês passado, Este ano, Ano passado ou Intervalo personalizado com uma data inicial e uma final), **Status da reserva**, **Status do pagamento**, **Método de pagamento** |
| **Veículos** | **Categoria**, **Status de publicação** (Publicado ou Qualquer status), **Proprietário** (Todos os proprietários, Este site ou Fornecedores) |
| **Registros do aplicativo** | **Criado em** |

O filtro de data considera o dia em que o registro foi criado, no fuso horário do seu site. Uma data inicial posterior à data final é recusada antes de qualquer envio. No celular, a caixa de filtros pode ser recolhida.

## Visualizar

**Visualizar** mostra quantos registros correspondem e uma amostra de cinco linhas (a amostra de reservas não inclui dados de contato). Alterar qualquer filtro limpa a visualização, para que uma contagem antiga nunca apareça ao lado de filtros novos.

Se nada corresponder, a tela informa isso (para reservas, também informa quando a primeira reserva confirmada foi feita) e o botão de download exibe **Nada para baixar**. Um arquivo vazio nunca é baixado; se você enviar uma seleção vazia mesmo assim, voltará à tela com um aviso.

## A caixa do arquivo

- **Formato:** **CSV** (abre no Excel, Numbers e Google Sheets) ou **JSON** (para levar os dados a outro sistema).
- **Colunas do arquivo:** a lista de colunas que o arquivo terá.
- **Baixar:** o botão mostra quantos registros o arquivo contém, depois que você tiver uma visualização.

### Arquivos CSV

- UTF-8 com marca de ordem de bytes (BOM), para que o Excel leia corretamente letras acentuadas.
- **Os cabeçalhos estão no idioma do site.** Datas e horas estão no **horário do site**, escritas como `2026-11-30 14:30`. Os valores têm duas casas decimais; IDs e valores permanecem como números.
- Os arquivos de reservas contêm: ID, Criado, Status, Status do pagamento, Gateway, Veículo, Retirada, Devolução, Local de retirada, Local de devolução, Localização do veículo (hoje), Total, Valor pago, Moeda, Nome do cliente, E-mail do cliente e Telefone do cliente. Os **locais** de retirada e devolução são preenchidos apenas em reservas de traslado. **Localização do veículo (hoje)** é o local de aluguel do veículo hoje, não no momento da reserva, e fica vazio para traslados.
- **Escape de fórmulas:** uma célula que uma planilha poderia executar como fórmula (começa com `=`, `+`, `-` ou `@`, com ou sem caracteres invisíveis antes) recebe um `'` na frente, para abrir como texto simples. A mesma verificação é feita após `;`, `,`, tabulação, `|` ou quebra de linha dentro de uma célula, porque planilhas em alguns idiomas (como turco e alemão) dividem um arquivo CSV em `;`. Isso se aplica a todos os arquivos CSV e XLS gravados pelo Pro: exportações, arquivos de relatório e o CSV de repasses.

### Arquivos JSON

- Os nomes dos campos são em inglês e fixos. As datas estão em ISO 8601 com o deslocamento do seu site; números são números.
- Uma exportação JSON não é cortada em 50 linhas, e sua contagem de registros é igual à da visualização.

:::caution Chaves JSON obsoletas, removidas na 7.0
Os arquivos JSON de reservas e de logs ainda contêm a chave antiga `date` (e, para reservas, o bloco antigo `contact`) ao lado das novas chaves `created` e `customer_name`, `customer_email`, `customer_phone`. As chaves antigas serão removidas na 7.0; leia as novas.
:::

---

## Histórico

Cada arquivo que você baixa é adicionado à tabela **Histórico**: data, tipo de registro, formato, número de linhas e usuário. A tabela mantém as **últimas 50** exportações. **Excluir** remove uma entrada apenas do histórico; o arquivo em si não é excluído.

---

## Para desenvolvedores

Rotas em `/wp-json/mhm-rentiva/v1/admin/export/` (todas exigem `manage_options`):

- `GET history` retorna o histórico.
- `DELETE {id}` remove uma entrada do histórico.
- `POST preview` retorna a contagem de registros e uma amostra de cinco linhas para o tipo e os filtros selecionados.

O arquivo em si é um POST de formulário simples para `admin-post.php` (ação `mhmrentiva_export`) com um nonce.

---

### Resumo da seção
- Exporte Reservas, Veículos ou Registros do aplicativo como CSV ou JSON, com filtros e visualização.
- Somente administradores (manage options) podem exportar; todo arquivo de planilha faz escape de fórmulas.
- Seleções vazias não baixam nada; o histórico mantém as últimas 50 exportações.

### Registro de alterações
| Data | Versão | Observação |
| :--- | :--- | :--- |
| 01.12.2026 | Pro 6.7.0 | Exportação reconstruída: abas Reservas, Veículos e Registros do aplicativo, filtros, visualização, caixa do arquivo, histórico das últimas 50 exportações. Permissão manage options obrigatória. Datas do CSV no horário do site, novas colunas de reservas, cabeçalhos no idioma do site, correções no JSON, escape de fórmulas em todos os arquivos CSV e XLS. Botão Exportar na lista de reservas. |
| 12.05.2026 | 4.52.0 | Migração completa para SPA em React. Visualização de registros em tempo real, histórico de exportações via REST com exclusão por entrada, download de CSV via admin-post.php preservado. Cerca de 780 linhas de renderização PHP legada removidas. |
| 23.04.2026 | 4.27.2 | Documentação sincronizada com a versão atual do plugin. |
| 26.03.2026 | 4.23.0 | 4 bugs críticos de exportação corrigidos (post_type, contagem de registros, exclusão do histórico, erro de tipo no PHP 8). |
| 19.03.2026 | 4.21.2 | Módulos de exportação, opções de filtro e histórico de exportações explicados com base na interface real. |
| 26.02.2026 | 4.21.0 | Versão inicial criada. |