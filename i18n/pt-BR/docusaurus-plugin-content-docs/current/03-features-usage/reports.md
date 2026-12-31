---
id: reports
title: "Relatórios"
sidebar_position: 11
slug: /features-usage/reports
---
![Versão](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Atualizado](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Recurso Pro
Esta página documenta um recurso do complemento **MHM Rentiva Pro**. Ele não faz parte da edição gratuita
Lite no WordPress.org e exige o Pro instalado junto com o Lite, além de uma licença válida.
Consulte [Edições — Lite vs Pro](/docs/) para ver a divisão completa ou adquira o Pro em [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

Os Relatórios transformam suas reservas em números e gráficos. Abra-os em **MHM Rentiva > Relatórios**. Há cinco abas (Visão geral, Receita, Reservas, Veículos, Clientes) e um único controle de **Período** que se aplica a todas elas.

:::caution Diferença entre Lite / Pro
A tela **Relatórios** vem com o MHM Rentiva Pro e é aberta quando sua licença inclui o recurso de relatórios avançados. O Lite não tem tela de Relatórios; o painel do Lite tem seus próprios cartões de estatísticas, gráfico de receita e próximas operações.
:::

:::info Os números podem diferir da 6.6.0
Vários números agora são calculados de outra forma (consulte [Como cada número é calculado](#how-figures-are-computed)). Para o mesmo período, a média diária, a ocupação média, os dias alugados, a receita por veículo e os novos clientes podem diferir do que a 6.6.0 mostrava. Os novos números são os corretos.
:::

---

## O período

O controle de **Período** fica ao lado das abas. Escolha **Últimos 7 dias**, **Últimos 30 dias**, **Últimos 90 dias**, **Este ano** ou **Período personalizado…** (selecione **De** e **Até** e clique em **Aplicar**). A tela é aberta com os últimos 90 dias.

- Um período é uma sequência de dias corridos do seu site, **com o primeiro e o último dia incluídos**.
- A aba e o período escolhidos ficam guardados no endereço da página, então você pode salvar uma visualização nos favoritos ou compartilhar o link dela.
- O primeiro cartão da maioria das abas mostra a variação em relação ao **período anterior**: o período de mesma duração imediatamente antes. Se nada contou como receita nesse período anterior, o cartão informa que não há com o que comparar, em vez de mostrar uma porcentagem.
- Se nenhuma reserva foi feita no período, a Visão geral informa isso, diz quando a primeira reserva foi feita e oferece **Voltar aos últimos 90 dias**.

## As abas

- **Visão geral:** cartões de Receita, Reservas (com as contagens de concluídas e canceladas), Ocupação média e Clientes; receita mensal, status das reservas, os cinco veículos que mais renderam e receita por método de pagamento. Os links levam ao relatório completo de cada parte.
- **Receita:** cartões de Receita total, Média diária, Por reserva e Cancelado. Um gráfico de receita que você pode agrupar por **Dia**, **Semana** ou **Mês**, a receita por método de pagamento (com a participação de cada método) e uma tabela da receita cancelada por dia.
- **Reservas:** cartões de Reservas, Taxa de cancelamento, Aluguel médio e Aguardando aprovação; reservas por status (cada contagem abre as reservas com aquele status), por dia da semana e por hora do dia.
- **Veículos:** cartões de Veículos, Ocupação média, Receita por veículo que gerou receita e O que mais rende; uma tabela de veículos ordenável e pesquisável (filtro por categoria; reservas, dias alugados, ocupação, receita) e uma tabela por categoria.
- **Clientes:** cartões de Clientes, Alugaram novamente, Gasto médio e Novos clientes; os clientes que mais gastaram, dois grupos por gasto e um resumo Novos / Alugaram novamente. A tela mostra apenas os nomes dos clientes: os endereços de e-mail não são mais enviados ao navegador, e a rota REST dos Relatórios não os retorna.

![Relatórios, aba Visão geral](/img/docs/screens/reports-overview.webp)

*Relatórios > Visão geral: controle de período, cartões de resumo e gráficos*

![Relatórios, aba Receita](/img/docs/screens/reports-revenue.webp)

*Relatórios > Receita: média diária, receita por reserva, receita cancelada e a tabela de métodos de pagamento*

### Gráficos e tabelas

Todo gráfico tem um resumo em texto para leitores de tela, e **Mostrar como tabela**, abaixo dele, abre os mesmos números em forma de tabela.

![Relatórios, aba Veículos](/img/docs/screens/reports-vehicles-table.webp)

*Relatórios > Veículos: a tabela de veículos com reservas, dias alugados, ocupação e receita*

---

## Como cada número é calculado {#how-figures-are-computed}

Definições curtas, conforme o plugin as calcula agora.

**O que conta como receita:** o preço total das reservas com o status **Confirmado** ou **Concluído**. Reservas canceladas, reembolsadas, pendentes e não pagas não são receita. A receita é registrada no dia em que a **reserva foi feita**, não no dia da retirada.

| Número | Definição |
| :--- | :--- |
| **Receita total** | A soma das reservas com receita feitas no período. |
| **Média diária** | A receita total dividida por **todos os dias do período**, incluindo os dias sem receita. (A 6.6.0 dividia apenas pelos dias com receita.) |
| **Por reserva** | A receita total dividida pelo número de reservas com receita. |
| **Cancelado** | O preço das reservas canceladas feitas no período. Não é contado como receita. |
| **Método de pagamento** | O método registrado na reserva. Uma reserva confirmada sem um meio de pagamento registrado aparece como **Não registrado**. |
| **Reservas** | As reservas **feitas** no período, qualquer que seja o status. |
| **Taxa de cancelamento** | As reservas canceladas divididas por todas as reservas feitas no período. |
| **Aluguel médio** | A duração média, em dias, da retirada à devolução. |
| **Aguardando aprovação** | Reservas Pendentes: aguardando sua confirmação. |
| **Dias alugados** (por veículo) | Os dias do período durante os quais uma reserva pendente, confirmada, em andamento ou concluída ocupa o veículo. A estadia é recortada ao período e cada dia iniciado conta, então o **último dia do período é contado**. Reservas canceladas e reembolsadas não ocupam um veículo. |
| **Ocupação** (por veículo) | Os dias alugados divididos pelos dias do período. |
| **Ocupação média** | A ocupação média de **todos os veículos publicados**, incluindo os que nunca foram alugados no período. (A 6.6.0 os deixava de fora.) |
| **Receita do veículo** | A receita das reservas feitas no período para aquele veículo. O total abrange todos os veículos; ele não para mais em 20. |
| **Receita por veículo que gerou receita** | A receita dos veículos dividida pelo número de veículos que geraram alguma receita no período. |
| **O que mais rende** | O veículo com a maior receita no período. |
| **Clientes** | Clientes, contados por endereço de e-mail, com uma reserva com receita feita no período. |
| **Alugaram novamente** | A parcela desses clientes que fizeram **mais de uma** reserva com receita no período. |
| **Gasto médio** | O gasto total dividido pelo número de clientes. Reservas canceladas não são gasto. |
| **Novos clientes** | Clientes cuja **primeira** reserva com receita de todas cai no período. (A 6.6.0 também contava clientes recorrentes.) Um cliente pode ser ao mesmo tempo novo e ter alugado novamente. |
| **Grupos por gasto** | **Gasto alto**: gastaram 5.000 ou mais no período; **Regular**: gastaram de 1.000 até 5.000. Os valores estão na sua moeda e, por enquanto, são fixos. |

:::note Aba Clientes
Os totais, os grupos e as contagens de novos / alugaram novamente abrangem todos os clientes do período (antes do Pro 6.7.2, apenas os 100 que mais gastaram). A lista mostra os primeiros 50.
:::

:::info Removido
O número de "distribuição regional" estava sempre vazio. Ele não é mais exibido e será removido dos dados do relatório na 7.0.
:::

---

<div style={{ border: '1px solid #e5e7eb', padding: '20px', borderRadius: '8px', background: '#f9fafb', marginBottom: '20px' }}>
  <strong>IMAGEM: PAINÉIS DE RELATÓRIOS E ANÁLISES</strong><br/>
  <em>mhm-rentiva-reports-all-tabs</em>
</div>

---

### Resumo da seção
- Um único controle de **Período** comanda todas as abas; o primeiro cartão da maioria das abas faz a comparação com o período anterior.
- Receita significa reservas Confirmadas e Concluídas, registradas no dia em que foram feitas.
- Os gráficos têm um resumo para leitores de tela e uma forma de tabela.

## Para desenvolvedores

A tela é uma página React. Seus dados vêm de `GET /wp-json/mhm-rentiva/v1/reports` (parâmetros `tab`, `start_date`, `end_date`; `manage_options` obrigatório). O bloco `kpis` de cada aba traz o valor de cada cartão e o mesmo número para o período `previous` (`null` quando não há com o que comparar). A rota não retorna os endereços de e-mail dos clientes.

---

### Registro de alterações
| Data | Versão | Observação |
| :--- | :--- | :--- |
| 15.12.2026 | Pro 6.8.1 | As contagens antes de um substantivo (dias, reservas, veículos) e a mensagem de duração mínima usam formas de singular e plural em todos os idiomas incluídos. |
| 03.12.2026 | Pro 6.7.2 | Os números da aba Clientes abrangem todos os clientes do período. |
| 01.12.2026 | Pro 6.7.0 | Relatórios reconstruídos: um único controle de período, comparação com o período anterior, gráficos com forma de tabela. A definição de cada número foi documentada; a média diária, a ocupação média, o último dia, o total da receita por veículo e os novos clientes foram corrigidos. |
| 09.11.2026 | 6.3.1 | Correção: a nota Lite / Pro agora diz o que é verdade: a tela Relatórios é um módulo Pro; o gráfico de receita e as próximas operações do painel estão no Lite. |
| 12.05.2026 | 4.49.0 | Correção do empilhamento vertical do filtro de data no celular (breakpoint de 782px). |
| 11.05.2026 | 4.48.0 | Layout de grade de estatísticas em 2 colunas no celular. |
| 06.05.2026 | 4.37.x | Migração completa para SPA em React com Chart.js. 9 arquivos PHP/JS legados removidos. ReportsRestController + 5 componentes de aba. |
| 23.04.2026 | 4.27.2 | Documentação sincronizada com a versão atual do plugin. |
| 27.03.2026 | 4.23.0 | Documentados: restrição Lite/Pro (Gráfico de receita + Próximas operações), design em grade 2x2 do widget de estatísticas, correções de fuso horário (`wp_date`), conjunto de dados de cancelamentos e correção do prefixo da chave de cache. |
| 19.03.2026 | 4.21.2 | Página de Relatórios atualizada de acordo com a interface real, com 5 abas e todos os detalhes dos gráficos. |
| 26.02.2026 | 4.21.0 | Versão inicial criada. |