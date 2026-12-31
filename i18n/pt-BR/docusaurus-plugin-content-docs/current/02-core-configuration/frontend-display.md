---
id: frontend-display
title: "Configurações de interface e exibição"
sidebar_label: "Interface e exibição"
sidebar_position: 12
slug: /core-configuration/frontend-display
---

![Versão](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Documentação](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Atualizado](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

A aba **Interface e exibição** é uma área de administração abrangente onde você personaliza a aparência voltada ao usuário, os rótulos dos botões, as mensagens de alerta e os URLs das páginas do plugin. Acesse-a em **MHM Rentiva > Configurações > Interface e exibição**.

---

## 🎨 Cores

A seção **Cores** é a primeira da aba. Ela define a única cor de destaque (principal) que o plugin usa no seu site: botões principais, links, dias selecionados no calendário e o suave plano de fundo colorido das telas de reserva. A interface do MHM Rentiva também usa a fonte Plus Jakarta Sans, servida a partir dos próprios arquivos do plugin (sem requisição ao Google), e cantos de 4 px em cartões, botões e caixas de reserva.

Em **Cor de destaque** você escolhe um modo:

- **Automático — usar a cor do site:** o MHM Rentiva lê a cor do seu site. Ele verifica estas fontes em ordem e usa a primeira cor real que encontrar:
  1. **Configuração do tema:** a cor principal de um tema compatível (temas Thembay, Avanam, listeo, politic, upstudy e Astra). Se você nunca a alterou, o padrão do próprio tema é usado e a linha de origem mostra "padrão do tema".
  2. **Cor global do Elementor:** a cor global **Destaque** e, em seguida, **Primária**. As cores de fábrica do Elementor são ignoradas, portanto só conta uma cor que você tenha definido.
  3. **Paleta de cores do tema (theme.json):** a cor de botão de um tema de blocos e, em seguida, as cores `primary` e `accent` da paleta.
  4. **Padrão do MHM Rentiva:** um azul (`#2271b1`) quando nenhuma das opções acima fornece uma cor.
- **Cor personalizada:** escolha sua própria cor com o seletor de cores. Ela substitui o resultado automático.

Abaixo do seletor você vê:

- **Origem:** de qual fonte vem a cor atual, com uma amostra e o código hexadecimal, por exemplo "Origem: configuração do tema (Astra)".
- **Pré-visualização:** uma pequena amostra (botão, link, três dias do calendário, etiqueta "Confirmado") que é redesenhada conforme você altera a cor.
- **Dois avisos de legibilidade**, exibidos somente quando necessário:
  - "Esta cor é clara demais para texto na página..." O destaque continua como preenchimento dos botões, mas links e textos usam um tom mais escuro para que permaneçam legíveis. O tom ao passar o mouse é derivado automaticamente; com um destaque muito escuro, ele fica mais claro em vez de mais escuro.
  - "Esta cor clara é difícil de distinguir de um plano de fundo branco."

:::tip Limpe o cache das páginas
As cores são impressas na página. Se você usa um plugin de cache de páginas ou se a sua hospedagem armazena páginas em cache, limpe esse cache depois de alterar a cor, como a própria seção lembra.
:::

:::info Alterado na 6.4.0
As cores agora acompanham o seu site automaticamente. Nas versões anteriores, a interface sempre usava um azul fixo.
:::

### Para desenvolvedores
Três filtros permitem que um tema ou plugin personalizado participe. `mhmrentiva_accent_color` recebe a cor hexadecimal e o id da origem e retorna a cor final (ele tem a palavra final, mesmo no modo Personalizado, e então a linha de origem mostra "filtro de desenvolvedor"). `mhmrentiva_accent_sources` altera a lista ordenada de fontes automáticas, e `mhmrentiva_theme_adapters` adiciona suporte a outro tema. Em uma página de pagamento cujo carrinho contém um aluguel e outros produtos, os tokens de destaque `--rvs-*` são declarados em `#payment`; um tema os lê em `#payment` ou abaixo.

---

## 🖼️ Configurações principais de exibição de veículos

Controle a hierarquia visual nas páginas de listagem de veículos:

- **Veículos por página:** o número máximo de veículos listados em uma única página (por exemplo, 12).
- **Ordenação padrão:** o critério pelo qual a página de listagem é ordenada no primeiro carregamento (preço crescente, ano decrescente etc.).

:::note Configurações removidas (v4.22.1)
As configurações **Mostrar imagens dos veículos** (`mhmrentiva_vehicle_show_images`), **Mostrar características** (`mhmrentiva_vehicle_show_features`) e **Mostrar disponibilidade** (`mhmrentiva_vehicle_show_availability`), presentes em versões anteriores, foram removidas na v4.22.1 porque não eram usadas no código. Esses controles de exibição agora são gerenciados diretamente pelos parâmetros do shortcode (`show_features`, `show_badges` etc.).
:::

---

## ✍️ Rótulos e textos personalizados

Altere em segundos qualquer texto de botão ou formulário do plugin para combinar com o seu idioma ou com o tom da sua marca. Esta seção é estruturada em acordeão:

- **Botões gerais:** rótulos de botões como "Alugar agora", "Ver detalhes", "Fazer uma reserva".
- **Mensagens de notificação:** alertas instantâneos como "Adicionado aos favoritos", "Você precisa estar conectado", "Processando...".
- **Rótulos de formulário:** nomes dos campos do formulário de reserva como "Nome", "Sobrenome", "Telefone".
- **Pagamento e validação:** mensagens críticas do sistema como "Calculando...", "Pagamento realizado com sucesso", "Seleção de data inválida".

---

![Configurações > aba Interface e exibição](/img/docs/screens/settings-frontend.webp)

*Configurações > aba Interface e exibição, grupos de rótulos e configurações de exibição*

---

## 🔗 Links permanentes e estrutura de URLs das páginas

Defina manualmente os caminhos das páginas que são essenciais para o funcionamento correto do plugin:

- **URL do formulário de reserva:** o endereço completo da página que contém o shortcode `[rentiva_booking_form]`.
- **Página de login e cadastro:** as páginas personalizadas de login e cadastro para as quais os clientes são redirecionados.

:::tip Detecção automática
Se você deixar esses campos em branco, o sistema verificará automaticamente o banco de dados para encontrar as páginas que contêm os shortcodes correspondentes. No entanto, se você tiver uma estrutura de páginas personalizada, é recomendável informar o URL completo aqui.
:::

---

### Resumo da seção
- **Personalize todos os botões** para combinar com o idioma do seu público-alvo e oferecer uma experiência de usuário melhor.
- **Alinhe o layout visual** das páginas de listagem com o design do seu site.
- **Defina os URLs das páginas** para garantir que o fluxo de reserva funcione sem interrupções.

### Histórico de alterações
| Data | Versão | Observação |
| :--- | :--- | :--- |
| 02.12.2026 | 6.5.1 | Tokens de destaque em #payment para um carrinho misto. |
| 18.11.2026 | 6.4.0 | Seção Cores adicionada (cor automática do site, cor personalizada, avisos, filtros). |
| 23.04.2026 | 4.27.2 | Tradução para o inglês adicionada. |
| 27.03.2026 | 4.22.1 | Adicionada observação sobre a remoção das configurações de controle de exibição não utilizadas (`show_images`, `show_features`, `show_availability`). |
| 19.03.2026 | 4.21.2 | Documentação de Interface e exibição criada com todos os grupos de rótulos e a configuração de URLs. |
