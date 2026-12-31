---
title: "Formulário de inscrição de fornecedor"
description: "Guia de uso e referência técnica do módulo Formulário de inscrição de fornecedor."
sidebar_position: 24
---
![Versão](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Atualizado](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Recurso Pro
Esta página documenta um recurso do complemento **MHM Rentiva Pro**. Ele não faz parte da edição gratuita
Lite no WordPress.org e exige o Pro instalado junto com o Lite, além de uma licença válida.
Consulte [Edições — Lite vs Pro](/docs/) para ver a divisão completa ou adquira o Pro em [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Objetivo
Esta página descreve o módulo Formulário de inscrição de fornecedor como referência padrão, abrangendo os aspectos técnicos e operacionais.
:::

# 🚗 Formulário de inscrição de fornecedor

## Conteúdo
- Uso
- Recursos
- Notas para desenvolvedores

O módulo Formulário de inscrição de fornecedor foi projetado para gerenciar e apresentar aos visitantes os processos de cadastro de **fornecedor** na plataforma MHM Rentiva.

## Uso

:::tip IMAGEM EM BREVE
Uma captura de tela mostrando a aparência deste módulo no frontend (voltada ao visitante) será adicionada aqui.
:::

Para adicionar este módulo a qualquer página ou post, use o shortcode abaixo:

```shortcode
[rentiva_vendor_apply]
```

Você também pode inseri-lo visualmente pelo editor de blocos do Gutenberg selecionando **"MHM Rentiva → Vendor Application Form"**.

### Parâmetros

Os seguintes parâmetros estão disponíveis no shortcode:

| Parâmetro | Padrão | Descrição |
| :--- | :--- | :--- |
| - | - | Este shortcode não aceita parâmetros. |


## Recursos

### 📱 Design responsivo
- **Celular:** Layout de coluna única.
- **Tablet (abaixo de 782px):** Visualização otimizada.
- **Desktop:** Visualização completa com o número de colunas ou a largura configurados.

### 🚀 Foco em desempenho
- **Cache inteligente:** As consultas ao banco de dados são otimizadas e armazenadas em cache pelo sistema.
- **Carregamento condicional:** Os arquivos estáticos só são enfileirados nas páginas em que o módulo é usado.

### 📜 Contrato de fornecedor

Quando **Exigir contrato de fornecedor** está ativado (**Configurações → Marketplace de fornecedores → Contrato de fornecedor**), o formulário exibe o texto do contrato e uma caixa de seleção de consentimento obrigatória; a inscrição não pode ser enviada sem ela. Se o texto estiver vazio, um modelo integrado é exibido no lugar. Ele é um ponto de partida, não uma orientação jurídica: revise-o e adapte-o ao seu negócio e à legislação local. O texto aceita `# Heading`, `**bold**`, `- list item` e `---`. Consulte [Cadastro de fornecedores](/docs/vendor/onboarding).

### 📝 Seções e estados do formulário

O formulário tem as seções **Informações pessoais** (o nome e o e-mail vêm da conta; telefone e cidade são solicitados), **Informações financeiras** (**Nome do titular da conta**, **IBAN**, **Repartição fiscal** e **Número de identificação fiscal** opcionais), **Sobre você** (**Biografia curta**), **Documentos obrigatórios** e, quando o contrato está ativado, **Contrato de fornecedor**. O IBAN é verificado quando o formulário é enviado. O mesmo formulário abre na aba **Torne-se um fornecedor** de Minha conta.

O que um visitante vê no lugar do formulário: um convite para fazer login (sem login); *Sua inscrição está em análise.* após o envio; *Você já é um fornecedor neste site.* com **Ir para o painel do fornecedor**; *Sua conta de fornecedor está suspensa.*; um aviso de que novas inscrições estão encerradas; e, para uma conta que você cancelou e bloqueou, *Esta conta não pode se inscrever para se tornar fornecedor.* com **Ver veículos** e **Escrever à administração**. Consulte [Cadastro de fornecedores](/docs/vendor/onboarding).

## Notas para desenvolvedores

- **Estrutura HTML:** Todos os contêineres começam com a classe `.mhm-rentiva-vendor-apply-wrapper`.
- **Personalização:** As variáveis CSS (`--mhm-color-primary` etc.) são herdadas do arquivo global `css-variables.css`.

## Resumo da seção
- A página Formulário de inscrição de fornecedor foi alinhada à estrutura padrão da documentação, com títulos de referência consistentes.

## Registro de alterações
| Data | Versão | Nota |
|---|---|---|
| 01.12.2026 | Pro 6.7.0 | Documentadas as seções do formulário e os estados que um visitante vê. |
| 18.11.2026 | Pro 6.5.0 | Documentado o contrato de fornecedor exibido no formulário, com o modelo integrado para texto vazio. |
| 23.04.2026 | 4.27.2 | Tradução para o inglês adicionada. |
| 19.03.2026 | 4.21.0-docs | Página colocada em ordem alfabética e espaço reservado para imagem adicionado. |
