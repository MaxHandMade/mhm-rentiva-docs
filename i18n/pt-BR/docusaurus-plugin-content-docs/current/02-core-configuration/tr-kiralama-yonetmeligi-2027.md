---
id: tr-rental-regulation-2027
title: "Regulamento turco de aluguel de veículos (2027) e o MHM Rentiva"
sidebar_label: "Regulamento turco de aluguel 2027"
sidebar_position: 17
slug: /core-configuration/tr-rental-regulation-2027
---

![Versão](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Documentação](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Atualizado](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::caution Aviso legal
O MHM Rentiva é um software. Essas ferramentas oferecem campos, configurações e documentos para as suas obrigações previstas no regulamento turco "Motorlu Kara Taşıtlarının Kiralanması Hakkında Yönetmelik" (Regulamento sobre o Aluguel de Veículos Terrestres Motorizados, Diário Oficial 33341, em vigor a partir de 1/1/2027). As obrigações continuam sendo suas. O MHM Rentiva não garante a conformidade legal e não presta assessoria jurídica. Os modelos e textos de exemplo são um ponto de partida; peça ao seu advogado que os revise.
:::

O que o MHM Rentiva 6.6.0 registra para empresas de aluguel turcas. Tudo vem desativado ou vazio por padrão; a atualização não altera nada até que você ative os recursos.

- **Dados da empresa** (Configurações > Gerenciamento de reservas): razão social, endereço, números de inscrição fiscal e de registro comercial, contatos; os documentos da reserva identificam a empresa com esses dados.
- **Aviso de pagamento antecipado (kapora):** texto ou caixa de seleção opcional antes da confirmação do pedido; cada exibição é armazenada com a reserva.
- **Selo do contrato:** o texto do contrato aceito pelo cliente é selado com uma impressão digital (fingerprint); uma cópia é enviada por e-mail ou entregue impressa; alterações posteriores são adicionadas como aditivo.
- **Registros de entrega e devolução:** emitidos a partir da tela da reserva, por e-mail ou impressos; correções abrem uma nova versão.
- **Bloqueio de retenção:** com um período de retenção superior a 0 anos, as reservas documentadas ou pagas são mantidas integralmente até o fim do período que você definir. Um administrador pode suspender o bloqueio informando um motivo, que fica registrado.
- **Veículos de fornecedores do Pro:** os documentos identificam o site como "Aracı platform" (Plataforma intermediária) e indicam o fornecedor como "Araç sahibi" (Proprietário do veículo) (declaração do próprio fornecedor, não verificada).
- **Perfil de país Türkiye (complemento gratuito separado, MHM Türkiye Rental Pack):** adiciona uma aba Türkiye com os dados de certificado e de registro para os documentos, compara seis configurações com valores sugeridos e aplica somente as que você marcar, além de listar os dados ausentes nos registros de entrega e devolução sem bloqueá-los. Requer o MHM Rentiva 6.6.0 ou posterior. Baixe-o na [página de releases no GitHub](https://github.com/MaxHandMade/mhm-turkiye-rental-pack/releases/latest).
- Não incluído: opção de assinatura manuscrita e números de carteira de motorista.

Como trabalhar com esses documentos na tela da reserva: [Documentos de aluguel](../03-features-usage/rental-documents.md).

O guia completo está disponível em turco: [Türkçe rehber](https://maxhandmade.github.io/mhm-rentiva-docs/tr/docs/core-configuration/tr-rental-regulation-2027).
