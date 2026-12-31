---
id: pricing-calendar
title: "Calendário de preços"
sidebar_label: "Calendário de preços"
sidebar_position: 5.5
slug: /features-usage/pricing-calendar
---

![Versão](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Documentação](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Atualizado](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

O calendário de preços define quanto um veículo custa em cada dia. Temporadas, datas únicas e acréscimos por dia da semana são configurados aqui, em uma única página, e uma visualização mostra o resultado antes de você salvar. Acesse em **MHM Rentiva > Calendário de preços**.

Ele faz parte do MHM Rentiva a partir da versão 6.7.0. Duas de suas opções, mínimo de dias por período e preços por período por veículo, exigem o [MHM Rentiva Pro](#pro).

A tela com quatro temporadas e dois períodos especiais. A visualização mostra qual regra define o preço de cada dia (clique na imagem para ampliar):

[![Tela do calendário de preços: visualização de doze meses, consulta de dia, temporadas, períodos especiais e multiplicadores por dia da semana](/img/docs/screens/pricing-calendar-en.webp)](/img/docs/screens/pricing-calendar-en.webp)

---

## Como o preço de um dia é calculado

Cada dia de um aluguel tem seu preço calculado separadamente e os dias são somados:

1. O preço diário do veículo × o **Multiplicador do preço base**.
2. × o multiplicador do **período especial** em que o dia está; caso contrário, o da sua **temporada**; sem nenhum dos dois, 1,00.
3. × o multiplicador do **dia da semana**.

**Exemplo.** Um veículo custa 1.000 por dia, o Verão é 1,30 e o sábado é 1,20. Um sábado em julho custa 1.000 × 1,30 × 1,20 = **1.560**. Se esse sábado também estiver em um período especial com 1,50, o período especial substitui a temporada: 1.000 × 1,50 × 1,20 = 1.800.

Um aluguel que passa de uma temporada para outra paga cada dia pela sua própria regra. O sinal e o valor restante são calculados a partir desse total.

---

## Temporadas

As temporadas se repetem todos os anos e começam e terminam no dia que você escolher. Clique em **Adicionar temporada**, dê um nome, um início, um fim (o dia final está incluído) e um multiplicador e, em seguida, clique em **Aplicar alterações**.

- Uma temporada pode atravessar o Ano-Novo, por exemplo de 1º de dezembro a 28 de fevereiro.
- As temporadas não podem se sobrepor.
- Nos dias sem temporada, os veículos são alugados pelo seu preço diário.

A lista de temporadas:

![Tabela de temporadas: Primavera, Verão, Outono e Inverno com datas, multiplicador, efeito e mínimo de dias](/img/docs/screens/pricing-calendar-seasons-en.webp)

O formulário de uma temporada. **Mínimo de dias** exige o Pro:

![Formulário da temporada Verão: nome, início, fim, multiplicador e mínimo de dias](/img/docs/screens/pricing-calendar-season-form-en.webp)

## Períodos especiais

Um período especial tem datas únicas: um feriado, uma feira comercial, o Ano-Novo. Nesses dias, ele substitui a temporada; o multiplicador do dia da semana continua sendo aplicado por cima. Os períodos especiais não podem se sobrepor entre si. Um período já encerrado permanece na lista como **Passado** e não afeta mais nenhum preço.

## Dias da semana e multiplicador do preço base

- **Dias da semana:** um multiplicador para cada dia da semana. 1,00 significa nenhuma alteração. O antigo multiplicador de fim de semana agora está no sábado e no domingo.
- **Multiplicador do preço base:** aplicado primeiro, a todos os veículos. 1,00 mantém os preços como estão; 1,10 aumenta todos em 10%.

## Ativar ou desativar os preços de temporada

**Aplicar preços de temporadas e períodos especiais** ativa ou desativa as temporadas e os períodos especiais sem excluí-los. O multiplicador base e os multiplicadores por dia da semana sempre se aplicam.

---

## Confira antes de salvar

- A opção **Visualizar** mostra doze meses e qual regra define o preço de cada dia, incluindo alterações que você ainda não salvou.
- **Consultar um dia** mostra o cálculo de uma data e um exemplo de preço diário.
- Nada chega aos seus clientes até você clicar em **Salvar alterações**. Se um formulário de período ainda estiver aberto, aplique-o ou cancele-o antes.
- Se outra pessoa salvou o calendário enquanto você trabalhava, o seu salvamento é recusado, para que ninguém sobrescreva o trabalho do outro. **Descartar e recarregar** carrega a versão dessa pessoa.

Aqui é consultado o dia 17 de julho de 2027, um sábado: 1.000 × Verão 1,30 × sábado 1,20 = 1.560.

![Visualização de doze meses com uma cor por temporada e Consultar um dia: 17 de julho de 2027 custa 1.560](/img/docs/screens/pricing-calendar-preview-en.webp)

---

## O que os clientes veem

- Os cards de veículos sem datas mostram o preço base. Uma busca com datas, o formulário de reserva e o carrinho mostram o preço real desses dias.
- Um veículo que já está em um carrinho segue o calendário atual. Se o total dele mudou, a página de pagamento mostra o novo total e pede que o cliente o confirme mais uma vez.
- As páginas podem mostrar um preço antigo por até cinco minutos depois que você salva, por causa do cache do plugin. Um cache de página próprio pode mantê-lo por mais tempo; limpe-o após uma alteração de preço.
- **As reservas existentes mantêm seu preço.** Uma reserva só tem o preço recalculado quando você altera o veículo, as datas ou os serviços dela.

Exemplo: um veículo que custa 1.950 por dia, alugado de quinta-feira, 15, a segunda-feira, 19 de julho. Quatro dias pelo preço de Verão (× 1,30) somam 10.140; sábado e domingo (× 1,20) acrescentam a **Diferença por dia** de 1.014:

![Resumo do formulário de reserva: aluguel de 4 dias, diferença por dia, total e sinal](/img/docs/screens/pricing-calendar-customer-price-en.webp)

---

## Pro: mínimo de dias e preços por período por veículo {#pro}

Estas duas opções exigem o MHM Rentiva Pro 6.9.0 com o MHM Rentiva 6.7.0.

**Mínimo de dias de um período.** Os formulários de temporada e de período especial têm um campo **Mínimo de dias**. Ele se aplica quando pelo menos um dia cobrado do aluguel cai no período. Quando um aluguel abrange mais de um período, aplica-se o maior mínimo. Deixe-o vazio para usar o mínimo geral das configurações. Exemplo: com 3 dias para o Verão, um aluguel de dois dias em julho é recusado.

O que o cliente vê com um mínimo de 3 dias no Verão e um aluguel de dois dias:

![Formulário de reserva recusando um aluguel de dois dias em julho: o período mínimo de aluguel é de 3 dias](/img/docs/screens/pricing-calendar-min-days-en.webp)

**Preços por período de um veículo.** Edite um veículo e localize a caixa **Preços por período**. Para cada período, escolha:

| Opção | O que faz |
| --- | --- |
| **Usar a regra geral** | O multiplicador do calendário de preços. |
| **Multiplicador diferente** | Um multiplicador só para este veículo, de 0,1 a 100. |
| **Preço diário fixo** | Este preço por dia. O multiplicador do dia da semana não é aplicado. O veículo precisa ter um preço diário próprio. |

Exemplo: um veículo custa 1.950 por dia e tem um preço fixo de Verão de 2.800. Cinco dias em julho custam 14.000.

A caixa com um preço fixo para o Verão e um multiplicador diferente para o Natal. **Um dia** mostra o resultado enquanto você digita:

![Caixa de preços por período de um veículo: preço diário fixo no Verão e multiplicador próprio no Natal](/img/docs/screens/pricing-calendar-vehicle-periods-en.webp)

Quando você exclui um período, as linhas correspondentes nos veículos também são removidas. Enquanto os preços de temporada estiverem desativados, nenhuma das duas opções se aplica.

---

## Depois de atualizar a partir da 6.6

Suas configurações antigas de temporada e de fim de semana são transferidas automaticamente para o calendário, e os preços continuam os mesmos. Vale a pena conhecer dois casos:

- Se o seu servidor e o seu site usam fusos horários diferentes, os dias bem no início ou no fim de um mês podiam antes ter o preço calculado pelo mês errado. O calendário usa a própria data da reserva, então esses dias agora podem ter um preço diferente e correto. Um aviso informa quando isso se aplica ao seu site.
- Se um desenvolvedor tiver armazenado um multiplicador base fora do intervalo de 0,1 a 100, ele será ajustado para o limite mais próximo.

Se você voltar para a 6.6, alterar as configurações de temporada lá e depois atualizar novamente, o calendário da sua primeira atualização será mantido.

---

## Se os preços não puderem ser calculados {#if-prices-cannot-be-calculated}

| Mensagem | O que fazer |
| --- | --- |
| "Não é possível ler o calendário de preços; por isso, os preços não podem ser calculados e as reservas foram interrompidas." | Abra o calendário de preços, confira os valores, insira suas temporadas novamente e salve. Salvar repara o calendário. |
| "O calendário de preços não foi encontrado; por isso, aplicam-se os preços padrão." | Abra o calendário de preços e salve-o uma vez. |
| "Não é possível calcular os preços no momento. Tente novamente." (exibida aos clientes) | Geralmente é um problema breve no banco de dados. Se persistir, verifique as duas mensagens acima na sua área administrativa. |

---

## Para desenvolvedores

- Filtro `mhmrentiva_pricing_rule_for_date` ( $rule, $vehicle_id, $date, $context ): altera a regra de um dia para um veículo.
- Filtro `mhmrentiva_min_rental_days` ( $min, $vehicle_id, $start_ts, $end_ts, $context ): altera o número mínimo de dias.
- REST, somente para administradores: `GET` e `PUT mhm-rentiva/v1/pricing-calendar`, e `POST mhm-rentiva/v1/pricing-calendar/preview`.

### Registro de alterações
| Data | Versão | Observação |
| :--- | :--- | :--- |
| 23.12.2026 | 6.7.0 / Pro 6.9.0 | Página criada. |
