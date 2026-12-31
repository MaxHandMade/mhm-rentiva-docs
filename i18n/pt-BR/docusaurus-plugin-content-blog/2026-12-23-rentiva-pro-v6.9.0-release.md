---
slug: rentiva-pro-v6.9.0-release
title: "MHM Rentiva Pro 6.9.0 — Preços por período para um veículo e mínimo de dias por período"
authors: [maxhandmade]
tags: [release, rentiva, pro, pricing]
date: 2026-12-23T12:30
---

A 6.9.0 amplia o calendário de preços do MHM Rentiva 6.7.0: um veículo pode ter um preço próprio em uma temporada ou período especial, e um período pode exigir um número mínimo de dias de aluguel. **Atualize primeiro o MHM Rentiva (Lite) para a 6.7.0 e depois o Pro:** junto com um Lite mais antigo, o Pro 6.9.0 se desativa e exibe um aviso. O Pro não executa nenhuma etapa no banco de dados nesta atualização. Sites licenciados veem a linha "6.9.0 está disponível" abaixo do MHM Rentiva Pro na tela Plugins; baixe o ZIP na sua conta wpalemi.com e faça o upload.

<!--truncate-->

## Preços por período para um veículo

A tela de edição do veículo tem uma nova caixa **Preços por período**. Para cada temporada e período especial futuro, o veículo segue a regra geral, tem seu próprio multiplicador (0,1 a 100) ou um preço diário fixo. **Um dia** mostra o resultado enquanto você digita.

![Caixa Preços por período de um veículo: preço diário fixo no Verão e multiplicador próprio no Natal](/img/docs/screens/pricing-calendar-vehicle-periods-en.webp)

Exemplo: um veículo custa 1.950 por dia e tem um preço fixo de Verão de 2.800. Cinco dias em julho custam 14.000. O multiplicador por dia da semana não se aplica a um preço fixo, e o veículo precisa ter um preço diário próprio.

## Mínimo de dias de um período

Os formulários de temporada e de período especial têm um campo **Mínimo de dias**. Um aluguel com pelo menos um dia cobrado no período precisa ter essa quantidade de dias; quando abrange mais de um período, vale o maior valor. Com 3 dias para o Verão, um aluguel de dois dias em julho é recusado.

Ambos se aplicam somente enquanto os preços de temporada estiverem ativados no calendário. Consulte [Pro: mínimo de dias e preços por período por veículo](/docs/features-usage/pricing-calendar#pro).

## Trocas de veículo

Uma troca é recusada quando o novo veículo descumpre o mínimo ou o máximo de dias de aluguel que o anterior atendia. A mensagem indica a tela de edição da reserva, onde a equipe pode salvar fora das regras. Os traslados estão isentos.

---

**Onde obter.** O MHM Rentiva Pro está disponível na sua conta [wpalemi.com](https://wpalemi.com). A atualização anterior está nas [notas de versão do Pro 6.8.1](/blog/rentiva-pro-v6.8.1-release).
