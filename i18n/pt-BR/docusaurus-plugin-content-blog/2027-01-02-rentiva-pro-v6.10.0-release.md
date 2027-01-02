---
slug: rentiva-pro-v6.10.0-release
title: "MHM Rentiva Pro 6.10.0 — Traslados pagos no veículo e páginas de fornecedores em todos os idiomas"
authors: [maxhandmade]
tags: [release, rentiva, pro, transfer, multilingual]
date: 2027-01-02T16:00
---


Com a 6.10.0, um traslado pode ser pago no veículo e pergunta onde o passageiro será buscado. As páginas de fornecedores respondem em todos os idiomas de um site multilíngue. **Atualize primeiro o Pro e depois o [MHM Rentiva 6.10.0](/blog/rentiva-v6.10.0-release).** O Pro 6.10.0 requer o MHM Rentiva 6.7.0 ou posterior; a parte de idiomas, o pagamento no veículo e os reembolsos de um pedido compartilhado requerem o MHM Rentiva 6.10.0. Duas etapas de banco de dados são executadas sozinhas e mantêm os seus dados. Sites licenciados veem uma linha "6.10.0 está disponível" abaixo de MHM Rentiva Pro na tela de Plugins; baixe o ZIP da sua conta em wpalemi.com e envie-o.

<!--truncate-->

## Traslados

- **Pagamento no veículo:** um novo tipo de pagamento para traslados com os seus próprios veículos. O visitante envia uma solicitação, você a aprova, e o passageiro paga no veículo. Ele fica desativado até que você o escolha; os veículos de fornecedores são pagos como antes.
- **O endereço do passageiro:** um traslado pede o endereço em cada ponta que não seja um aeroporto. Você o vê na tela da reserva e na lista de traslados.
- **Sugestões de endereço:** com a sua própria chave da Geoapify, endereços são sugeridos enquanto o passageiro digita. O navegador do visitante nunca recebe a chave, e a Geoapify nunca recebe o endereço IP do visitante.
- **Uma busca que oferece o que dá para contratar:** sem horários passados nem veículos em manutenção, e somente lugares ligados por uma rota. Em um site com muitos veículos, ela responde em uma fração de segundo.
- **A bagagem em palavras claras:** os cartões dizem quantas malas grandes e pequenas cabem. Os passageiros, a bagagem e o número do voo aparecem no carrinho, no pedido e nos e-mails dele.

Veja [Configurações de traslado](/docs/core-configuration/transfer-settings).

## Fornecedores e idiomas

- O diretório de fornecedores e as páginas de fornecedores têm um endereço em cada idioma, e o menu de idiomas leva ao mesmo fornecedor.
- Dentro do menu de um plugin de idiomas, o Pro parecia desativado, porque a licença tomava o idioma no endereço como outro site. Isso foi corrigido, e os sites licenciados hoje mantêm a licença.
- O Pro agora vem em nove idiomas além do inglês: holandês, polonês e russo são novos.

## Reservas

- Uma troca de veículo, um atraso de voo ou uma venda salvos no mesmo momento não podem mais colocar duas reservas em um mesmo veículo.
- Quando uma reserva cancelada divide o pedido com a reserva de outro fornecedor, a parte dela não é reembolsada automaticamente; você decide.
- Um local pode ter um endereço, um número de telefone, um horário de funcionamento e uma posição no mapa para os visitantes. Veja [Locais](/docs/features-usage/locations).

---

**Onde obter.** O MHM Rentiva Pro está disponível na sua conta em [wpalemi.com](https://wpalemi.com). A atualização anterior está nas [notas de versão do Pro 6.9.1](/blog/rentiva-pro-v6.9.1-release).
