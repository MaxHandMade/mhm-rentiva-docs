---
id: installation
title: "Instalação e primeiros passos"
sidebar_label: "Instalação"
sidebar_position: 2
slug: /getting-started/installation
---

![Versão](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Documentação](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Atualizado](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

O MHM Rentiva é um plugin profissional projetado para transformar o seu site WordPress em uma poderosa plataforma de aluguel de veículos. Este guia mostra como instalar o plugin do zero e concluir as etapas iniciais de configuração.

:::tip Vídeo tutorial
Clique na caixa de vídeo abaixo para assistir a um passo a passo da instalação.
<div className="video-placeholder" style={{ border: '2px dashed #0f766e', padding: '40px', textAlign: 'center', borderRadius: '8px', background: '#f0fdfa', marginBottom: '20px' }}>
  <p><strong>🎥 Vídeo tutorial em breve</strong></p>
  <small>Ele estará disponível aqui assim que for publicado no nosso canal oficial do YouTube.</small>
</div>
:::

---

## 1. Requisitos do sistema

Para um funcionamento estável, o seu servidor e a sua instalação do WordPress devem atender aos seguintes requisitos mínimos:

| Requisito | Versão mínima | Observações |
| :-- | :-- | :-- |
| **WordPress** | 7.0+ | Testado até o WordPress 7.2. Recomenda-se a versão estável mais recente. |
| **PHP** | 8.2+ | Necessário para segurança e desempenho. |
| **WooCommerce** | Ativo, versão atual | **Obrigatório** para todos os fluxos de pagamento no front-end. O plugin não será ativado sem ele. |
| **MHM Rentiva Pro** (opcional) | MHM Rentiva 6.7.0+ | O Pro 6.9.0 precisa do MHM Rentiva 6.7.0 ou mais recente; com um MHM Rentiva mais antigo, o Pro se desativa sozinho e exibe um aviso no painel. |
| **Certificado SSL** | HTTPS | Necessário para que os gateways de pagamento (Stripe, iyzico etc.) funcionem. |
| **Estrutura de links permanentes** | Nome do post | `%postname%` é recomendado para SEO e roteamento. |

---

## 2. Instalação passo a passo

O MHM Rentiva está publicado no [diretório de plugins do WordPress.org](https://wordpress.org/plugins/mhm-rentiva/), então o caminho comum é o que o próprio WordPress oferece. Os outros dois métodos servem para instalar uma **versão específica** em vez da versão atual.

### Método A: pelo diretório do WordPress.org (recomendado)
1. No painel do WordPress, acesse **Plugins > Adicionar novo**.
2. Pesquise por **MHM Rentiva**.
3. Clique em **Instalar agora** e, quando o processo terminar, clique em **Ativar**.

A partir daí, o WordPress mantém o plugin atualizado da mesma forma que atualiza qualquer outro plugin do diretório — você não precisa baixar nada manualmente de novo.

---

![Resultados da pesquisa em Plugins > Adicionar novo com o MHM Rentiva listado](/img/docs/screens/plugin-search.webp)

*Captura de tela mostrando os resultados da pesquisa em Plugins > Adicionar novo com o MHM Rentiva listado*

---

### Método B: enviando um arquivo ZIP
Use este método quando precisar de uma versão específica — por exemplo, uma versão da [página de releases do GitHub](https://github.com/MaxHandMade/mhm-rentiva/releases) — em vez da que está atualmente no diretório.

1. Acesse **Plugins > Adicionar novo** e clique no botão **Enviar plugin**.
2. Escolha o arquivo ZIP e clique em **Instalar agora**.
3. Quando o processo terminar, clique em **Ativar plugin**.

---

![Tela de plugins após ativar o MHM Rentiva](/img/docs/screens/plugin-activated.webp)

*A tela mostrando o botão "Ativar plugin" após um envio bem-sucedido*

---

### Método C: via FTP/SFTP
1. Extraia o arquivo ZIP do plugin para uma pasta no seu computador.
2. Conecte-se ao seu servidor com um cliente FTP (como o FileZilla).
3. Envie a pasta extraída para o diretório `/wp-content/plugins/`.
4. Ative o plugin no painel do WordPress.

---

## 3. Ações automáticas após a instalação

Quando o plugin é ativado, as seguintes ações são executadas automaticamente em segundo plano:

1. **Tabelas do banco de dados:** são criadas tabelas funcionais como `payment_log`, `sessions` e `transfer_routes`.
2. **Registro de CPTs:** os tipos de post personalizados `mhmrentiva_vehicle`, `mhmrentiva_booking` e `mhmrentiva_addon` e suas taxonomias relacionadas são registrados.
3. **Função de cliente:** é adicionada uma função de usuário personalizada chamada `mhmrentiva_customer`.
4. **Regras de reescrita:** os links permanentes são atualizados automaticamente para as páginas de veículos.

---

## 4. Assistente de configuração inicial

Na primeira vez que você ativa o plugin, o sistema redireciona você automaticamente para o **Assistente de configuração**. Este assistente:
- Verifica o seu servidor (PHP, WordPress, WooCommerce, HTTPS, WP-Cron, envio de e-mails).
- Cria automaticamente as páginas necessárias (Formulário de reserva, Pesquisa, Resultados da pesquisa, Detalhes do veículo, Lista de veículos, Formulário de contato).
- Define os dados do remetente dos e-mails e os padrões básicos de exibição e de dias de aluguel.

:::info Navegação manual
Se o assistente não abrir automaticamente, você pode iniciá-lo manualmente em **MHM Rentiva > Assistente de configuração** no menu administrativo do WordPress.
:::

**Idiomas:** o MHM Rentiva vem totalmente traduzido para turco, alemão, espanhol, francês, italiano, português do Brasil, holandês, polonês e russo (interface, avisos e e-mails). Ele segue o **Idioma do site** definido em **Configurações > Geral** no WordPress; qualquer outro idioma pode ser traduzido.

---

## Detalhes técnicos (para desenvolvedores)

Durante a ativação, o plugin usa `register_activation_hook` para disparar a função `mhmrentiva_single_site_activation()`. Essa função mantém o esquema do banco de dados atualizado por meio da classe `DatabaseMigrator`.

Quando `WP_DEBUG` está ativado durante o desenvolvimento, os erros de instalação aparecem nos logs do PHP ou nas caixas de aviso de erro no topo da tela.

---

## Atualização

O WordPress atualiza o MHM Rentiva como qualquer plugin do diretório. Se você também usa o **MHM Rentiva Pro**, atualize primeiro o MHM Rentiva (Lite) e depois o Pro.

:::info Atualizando para a 6.10.0
Se você usa o MHM Rentiva Pro, atualize **primeiro o Pro para a 6.10.0** e depois o MHM Rentiva. Vindo da 6.7.x ou mais recente, o próprio MHM Rentiva não executa nenhuma etapa de banco de dados; o Pro executa duas e mantém os seus dados. Depois, limpe o cache de páginas. Em um site existente, **Reserva em uma só página** continua desativada e os seus prazos de pagamento não mudam.
:::

:::info Alterado na 6.4.0
O MHM Rentiva agora exige o WordPress 7.0 ou mais recente (antes era o 6.7). Após atualizar, **limpe o cache de páginas** (da sua hospedagem, LiteSpeed Cache, WP Rocket etc.): uma página armazenada em cache pela 6.3.x mantém a marcação antiga do formulário de reserva e do calendário, e os novos scripts não serão executados nela. O cache de curta duração do próprio MHM Rentiva se atualiza sozinho.
:::

:::info Atualizando para a 6.7.1
O MHM Rentiva agora exige o PHP 8.2 ou mais recente (antes era o 8.1). Em um servidor com PHP 8.1, o WordPress lista a atualização, mas não a instala, e o site mantém a versão atual; peça à sua hospedagem para mudar para um PHP mais recente (o 8.3 é uma boa escolha). Vindo da 6.7.0, nenhuma etapa de banco de dados é executada, e o Pro 6.9.0 funciona com esta versão como está. Vindo da 6.6.x ou anterior, a observação sobre a 6.7.0 abaixo também se aplica.
:::

:::info Atualizando para a 6.7.0
Esta atualização executa uma etapa de banco de dados: ela move as suas configurações de temporada e de fim de semana para o novo [calendário de preços](../03-features-usage/pricing-calendar.md). Se você usa o MHM Rentiva Pro, atualize primeiro o MHM Rentiva para a 6.7.0 ou mais recente e depois o Pro para a 6.9.0: o Pro 6.9.0 exige o MHM Rentiva 6.7.0 ou mais recente e, junto a um MHM Rentiva mais antigo, desativa os seus recursos e exibe um aviso no painel.
:::

:::info Atualizando para a 6.6.1
Nenhuma etapa de banco de dados é executada nesta atualização. Se você usa o MHM Rentiva Pro, atualize também o Pro para a 6.8.1: o Pro 6.8.1 precisa do MHM Rentiva 6.6.0 ou mais recente, e os dois foram feitos para serem atualizados juntos.
:::

:::info Atualizando para a 6.6.0
Nenhuma etapa de banco de dados é executada nesta atualização. Se você usa o MHM Rentiva Pro, atualize primeiro o MHM Rentiva para a 6.6.0 e depois o Pro para a 6.8.0: o Pro 6.8.0 exige o MHM Rentiva 6.6.0 ou mais recente e, junto a um MHM Rentiva mais antigo, desativa os seus recursos e exibe um aviso no painel. Todas as novas configurações começam vazias ou desativadas, então o seu site se comporta como antes até que você as ative.
:::

:::info Atualizando para a 6.5.2
Nenhuma etapa de banco de dados é executada nesta atualização. Se você usa o MHM Rentiva Pro, atualize primeiro o MHM Rentiva para a 6.5.2 e depois o Pro para a 6.7.2: o Pro 6.7.2 exige o MHM Rentiva 6.5.2 ou mais recente e, junto a um MHM Rentiva mais antigo, desativa os seus recursos e exibe um aviso no painel. Atualize os dois no mesmo dia: os e-mails do próprio Pro só exibem os valores dos marcadores como texto a partir do Pro 6.7.2.
:::

:::info Atualizando para a 6.5.1
Nenhuma etapa de banco de dados é executada nesta atualização. Se você usa o MHM Rentiva Pro, atualize primeiro o MHM Rentiva para a 6.5.1 e depois o Pro para a 6.7.1: o Pro 6.7.1 exige o MHM Rentiva 6.5.1 ou mais recente e, junto a um MHM Rentiva mais antigo, desativa os seus recursos e exibe um aviso no painel.
:::

:::info Atualizando para a 6.5.0
Nenhuma etapa de banco de dados é executada nesta atualização. **Limpe o cache de páginas** depois, para que as páginas armazenadas em cache pela 6.4.x recebam a nova marcação do cartão de reserva e da Minha conta. Se você usa o MHM Rentiva Pro, atualize o Pro para a 6.7.0 depois do Lite 6.5.0: o Pro 6.7.0 exige o MHM Rentiva 6.5.0 ou mais recente e, junto a um Lite mais antigo, desativa os seus recursos e exibe o aviso "O MHM Rentiva Pro exige o MHM Rentiva 6.5.0 ou mais recente. A versão X está ativa, então os recursos do Pro ficam desativados até que o MHM Rentiva seja atualizado." O Pro 6.6.0 continua funcionando com o Lite 6.5.0 até que você o atualize.
:::

---

### Resumo da seção
- **WordPress 7.0+**, **PHP 8.2+** e **WooCommerce** são obrigatórios.
- O **Assistente de configuração** deve ser concluído após a instalação.
- As tabelas do banco de dados são criadas automaticamente na ativação.

### Histórico de alterações
| Data | Versão | Observação |
| :--- | :--- | :--- |
| 02.01.2027 | 6.10.0 | Observação de atualização para a 6.10.0; holandês, polonês e russo adicionados aos idiomas incluídos. |
| 24.12.2026 | 6.7.1 | PHP mínimo elevado para 8.2; observações de atualização para a 6.7.1 e a 6.7.0; o MHM Rentiva Pro 6.9.0 precisa do MHM Rentiva 6.7.0 ou mais recente. |
| 15.12.2026 | 6.6.1 | Observação de atualização para a 6.6.1; o MHM Rentiva Pro 6.8.1 precisa do MHM Rentiva 6.6.0 ou mais recente e foi feito para ser atualizado junto com ele. |
| 14.12.2026 | 6.6.0 | Testado até o WordPress 7.2; observação de atualização para a 6.6.0; o MHM Rentiva Pro 6.8.0 precisa do MHM Rentiva 6.6.0 ou mais recente. |
| 03.12.2026 | 6.5.2 | Observação de atualização para a 6.5.2; o Pro 6.7.2 precisa do MHM Rentiva 6.5.2 ou mais recente. |
| 02.12.2026 | 6.5.1 | Observação de atualização para a 6.5.1; o Pro 6.7.1 precisa do MHM Rentiva 6.5.1 ou mais recente. |
| 18.11.2026 | 6.4.0 | WordPress mínimo elevado para 7.0; requisito do Pro e observações de atualização (cache de páginas) adicionados; descrição do assistente atualizada. |
| 01.12.2026 | 6.5.0 | Observações de atualização para a 6.5.0 e o requisito do Pro 6.7.0; idiomas incluídos. |
| 23.08.2026 | 6.0.7 | A instalação agora começa pelo diretório do WordPress.org; identificadores pós-ativação atualizados para as renomeações da 6.0.0. |
| 23.04.2026 | 4.27.2 | Documentação sincronizada com a versão atual do plugin. |
| 18.03.2026 | 4.21.2 | Revisão do design e conteúdo ampliado. |
| 26.02.2026 | 4.21.0 | Versão inicial criada. |
