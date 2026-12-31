---
title: "Envio de veículos pelo fornecedor"
description: "Guia de uso e referência técnica do módulo de envio de veículos pelo fornecedor."
sidebar_position: 25
---
![Versão](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Atualizado](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Objetivo
Esta página descreve o módulo de envio de veículos pelo fornecedor como referência padrão, abrangendo aspectos técnicos e operacionais.
:::

# 🚗 Envio de veículos pelo fornecedor

## Conteúdo
- Uso
- Recursos
- Notas para desenvolvedores

O módulo de envio de veículos pelo fornecedor foi projetado para gerenciar e apresentar aos visitantes os processos de envio de veículos do **fornecedor** na plataforma MHM Rentiva.

## Uso

:::tip IMAGEM EM BREVE
Uma captura de tela mostrando a aparência deste módulo no frontend (visível aos visitantes) será adicionada aqui.
:::

Para adicionar este módulo a qualquer página ou post, use o shortcode abaixo:

```shortcode
[rentiva_vehicle_submit]
```

Você também pode inseri-lo visualmente pelo editor de blocos do Gutenberg selecionando **"MHM Rentiva → Vendor Vehicle Submission"**.

### Parâmetros

Os seguintes parâmetros estão disponíveis no shortcode:

| Parâmetro | Padrão | Descrição |
| :--- | :--- | :--- |
| - | - | Este shortcode não aceita parâmetros. |


## Recursos

### 📱 Design responsivo
- **Celular:** layout de coluna única.
- **Tablet (abaixo de 782px):** visualização otimizada.
- **Desktop:** visualização completa com o número de colunas ou a largura configurados.

### 🚀 Foco em desempenho
- **Cache inteligente:** as consultas ao banco de dados são otimizadas e armazenadas em cache pelo sistema.
- **Carregamento condicional:** os recursos estáticos só são enfileirados nas páginas em que o módulo é usado.

### 🚗 Seleção de local e rota de traslado (v4.23.0)

A partir da v4.23.0, o formulário de envio de veículos inclui campos específicos do módulo de traslado.

#### Seleção de local filtrada por cidade
Os locais de traslado são filtrados automaticamente com base no valor de meta `_vendor_city` do fornecedor. Consultados via `LocationProvider::get_by_city()`. Os fornecedores só podem ver e selecionar locais pertencentes à sua própria cidade.

- **Chave de meta:** `_mhmrentiva_transfer_locations` (array)
- **Chave de meta:** `_mhmrentiva_transfer_routes` (array)

#### Preço por rota
Para cada rota selecionada, o fornecedor pode informar seu próprio preço dentro da faixa `min_price` / `max_price` definida pelo administrador. Preços fora da faixa são rejeitados.

- **Chave de meta:** `_mhmrentiva_transfer_route_prices` (JSON)
- **Alternativa:** se nenhum preço do fornecedor for definido, é usado o valor `base_price` da rota.

#### Capacidade de passageiros e bagagem
- **Capacidade de passageiros:** número máximo de passageiros que o veículo pode transportar.
- **Bagagem grande:** capacidade máxima de malas grandes.
- **Bagagem pequena:** capacidade máxima de bolsas pequenas/bagagem de mão.

#### Envio do documento do veículo (registro)
O fornecedor pode enviar o documento de registro do veículo pelo formulário. O documento é revisado pelo administrador para verificação.

### 🖥️ No painel do fornecedor (6.7.0)

**+ Novo anúncio** no painel do fornecedor abre este formulário dentro do painel ([Gerenciamento de fornecedores](/docs/vendor/vendor-management#vendor-panel)). Seções: **Detalhes do veículo**, **Descrição curta**, **Preço e detalhes técnicos**, **Tipo de serviço**, **Características e equipamentos do veículo** e **Documentos e fotos**.

- **Cidade:** vem do **Meu perfil** do fornecedor e é somente leitura (um link leva ao perfil). O servidor também limita a cidade, o local e a rota a ela.
- **Local de retirada:** solicitado quando o fornecedor tem locais de aluguel para escolher; veículos somente de traslado não o recebem. Cor e quilometragem são opcionais. **Cilindrada (L)** não é solicitada para veículos elétricos.
- **Fotos:** vão se acumulando conforme o fornecedor as adiciona; a primeira é a imagem principal, cada uma pode ser removida e um contador mostra quantas foram adicionadas (entre o mínimo e o máximo definidos em **Configurações > Marketplace de fornecedores**; 4 e 8 por padrão).
- **Documentos:** o **Documento de registro do veículo** e o **Seguro do veículo** são vistos apenas pelo administrador do site.
- **Após o envio:** com taxa de anúncio, o fornecedor vai para a página de pagamento e o anúncio entra em revisão assim que for pago; caso contrário, entra em revisão imediatamente. Depois de aprovado, permanece ativo durante o período do anúncio. **Ir para meus anúncios** retorna ao painel.

## Notas para desenvolvedores

- **Estrutura HTML:** todos os contêineres começam com a classe `.mhm-rentiva-vehicle-submit-wrapper`.
- **Personalização:** as variáveis CSS (`--mhm-color-primary` etc.) são herdadas do arquivo global `css-variables.css`.
- **Campos de traslado:** exibidos/ocultados por meio de alternância em JS quando o tipo de serviço é definido como "Traslado" ou "Ambos".

## Resumo da seção
- O formulário de envio de veículos pelo fornecedor inclui seleção de local/rota de traslado, preço por rota e campos de capacidade, além das informações básicas do veículo.
- A filtragem por cidade garante que os fornecedores vejam apenas locais da sua própria região.

## Registro de alterações
| Data | Versão | Nota |
|---|---|---|
| 01.12.2026 | Pro 6.7.0 | Documentado o formulário dentro do painel do fornecedor. |
| 23.04.2026 | 4.27.2 | Adicionada a tradução para o inglês. |
| 27.03.2026 | 4.23.0 | Documentados a seleção de local/rota de traslado filtrada por cidade, o preço por rota, os campos de capacidade e o envio do registro. |
| 19.03.2026 | 4.21.0-docs | Página organizada em ordem alfabética e espaço reservado para imagem adicionado. |
