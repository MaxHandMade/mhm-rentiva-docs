---
id: setup-wizard
title: "Assistente de configuração"
sidebar_label: "Assistente de configuração"
sidebar_position: 3
slug: /getting-started/setup-wizard
---

![Versão](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Atualizado](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

Quando você ativa o MHM Rentiva pela primeira vez, um **Assistente de configuração** interativo orienta você pelas etapas essenciais de configuração. O assistente permite concluir as configurações críticas necessárias para que o plugin funcione perfeitamente com o seu site — tudo em poucos minutos. Cada etapa é um cartão numerado; as etapas são listadas na parte superior da tela. Em uma tela estreita, a lista de etapas é substituída por uma única linha, por exemplo "Etapa 2 de 5: Páginas obrigatórias".

---
![Assistente de configuração, etapa Verificação do sistema](/img/docs/screens/setup-wizard.webp)

*Uma captura de tela ampla mostrando as etapas numeradas e o cartão Verificação do sistema*

---

## Etapas do assistente

O Assistente de configuração é composto por 5 etapas:

### 1. Verificação do sistema
A primeira etapa verifica se o seu servidor está pronto para executar o MHM Rentiva.
- São verificados o status do WooCommerce, a **versão do PHP**, a **versão do WordPress**, a versão do banco de dados, o limite de memória do PHP, `max_execution_time`, HTTPS, WP-Cron e o envio de e-mails.
- As versões mínimas de PHP e WordPress exibidas são as exigidas pelo próprio plugin. Enquanto uma verificação marcada como **Obrigatório** falhar, o botão Continuar fica bloqueado e a tela informa o motivo.
- Você pode sair do assistente a qualquer momento com **Pular assistente**.

### 2. Páginas obrigatórias
O plugin requer páginas dedicadas para recursos como busca, listagem, detalhes e reserva de veículos.
- Com um **único clique** (**Criar páginas ausentes**), você pode criar automaticamente todas as páginas obrigatórias junto com seus shortcodes. Ao todo, são verificadas **6 páginas obrigatórias**: Formulário de reserva, Pesquisa unificada, Resultados da busca, Detalhes do veículo, Lista de veículos e Formulário de contato.
- A tabela de páginas mostra o endereço real de uma página que já existe; para uma página ausente, mostra o endereço que **Criar páginas ausentes** criará, que é o nome da página no idioma do site (um número é adicionado se o endereço já estiver em uso). Em um site com links permanentes do tipo Simples, a tabela mostra links `?page_id=` em vez disso. As páginas criadas usam o layout de página largo.
- Se essas páginas já existirem, o assistente as detecta e as marca como "Presente".
- **Observação:** As páginas Grade de veículos (`rentiva_vehicles_grid`) e Comparação de veículos (`rentiva_vehicle_comparison`) são opcionais e não são exigidas pelo assistente.

### 3. Configurações de e-mail
Defina os dados do remetente para confirmações de reserva e comunicações com clientes.
- **Nome do remetente**, **E-mail do remetente** e **Endereço de resposta (Reply-To)** são configurados aqui.
- O **Modo de teste** envia todos os e-mails somente para o **Endereço de e-mail de teste** até que você esteja pronto para entrar em produção.
- **Automação:** ative ou desative o envio de e-mails, o envio automático e o registro de e-mails.
- **Observação sobre SMTP:** é altamente recomendável usar um plugin SMTP externo (WP Mail SMTP ou Fluent SMTP) para evitar problemas de entrega de e-mails no seu site.

### 4. Interface e exibição
Defina os valores padrão para os formulários de reserva e os cartões de veículos do seu site.
- **Moeda e posição da moeda:** se o WooCommerce estiver instalado, esses valores são gerenciados pelo WooCommerce e exibidos apenas para informação; altere-os nas configurações do WooCommerce. O assistente não altera a moeda.
- **Dias de aluguel padrão, mínimo e máximo:** as durações de aluguel usadas nos formulários e limites.
- **Cor de destaque:** a mesma configuração de **Configurações > Interface e exibição > Cores** (Automática ou Personalizada).

### 5. Resumo e testes
É apresentada uma lista de verificação final mostrando o status de cada etapa.
- Se os links permanentes do seu WordPress estiverem definidos como "Simples", um aviso pede que você mude para uma estrutura como "Nome do post", pois as páginas do site precisam disso.
- Use **Abrir configurações**, **Revisar páginas de shortcode** ou **Enviar e-mail de teste** para uma última verificação e, em seguida, **Concluir configuração** (ou **Ir para o painel**).

:::info Licença
O assistente não tem uma etapa de licença. Se você usa o MHM Rentiva Pro, ative sua chave na página **Licença**.
:::

:::tip Veículos de exemplo
Se o seu tema adicionou veículos de exemplo, os visitantes os veem, mas não podem alugá-los. Consulte [Veículos de exemplo](../03-features-usage/setup-wizard.md#sample-vehicles) para saber como excluí-los.
:::

---

## Reiniciando o assistente

Se você achar que cometeu um erro nas configurações após concluir o assistente, ou se quiser recriar páginas ausentes:

1. Acesse **MHM Rentiva > Assistente de configuração** no painel administrativo do WordPress.
2. Siga as etapas novamente desde o início para atualizar a configuração.

:::important Aviso de perda de dados
Executar o assistente novamente **não** exclui seus dados existentes (veículos, reservas) — ele apenas atualiza as configurações gerais e as atribuições de páginas.
:::

---

## Observação técnica: redirecionamento automático (para desenvolvedores)

Quando o plugin é instalado pela primeira vez, ele define a opção `mhmrentiva_setup_redirect` como `1`. O hook `admin_init` verifica essa opção, redireciona o usuário para o assistente e exclui a opção. O redirecionamento é ignorado quando vários plugins são ativados ao mesmo tempo.

Para verificar o status do assistente programaticamente:
```php
$is_completed = get_option('mhmrentiva_setup_completed'); // '1' means completed
```

---

### Resumo da seção
- O Assistente de configuração é composto por **5 etapas**.
- O recurso de **criação automática de páginas** agiliza o processo de configuração.
- O assistente pode ser fechado assim que a configuração estiver concluída.

### Histórico de alterações
| Data | Versão | Observação |
| :--- | :--- | :--- |
| 27.12.2026 | 6.8.0 | Continuar fica bloqueado enquanto uma verificação obrigatória falha; linha de etapa em telas estreitas; referência aos veículos de exemplo. |
| 02.12.2026 | 6.5.1 | Os endereços de página recomendados são os reais; as páginas criadas usam o layout largo. |
| 18.11.2026 | 6.4.0 | Novo visual com etapas numeradas; cor de destaque adicionada à etapa Interface e exibição; opções dos cartões de veículos removidas; etapas listadas como no plugin (sem etapa de licença). |
| 23.04.2026 | 4.27.2 | Tradução para o inglês adicionada. |
| 27.03.2026 | 4.22.1 | Lista de páginas obrigatórias atualizada: `rentiva_vehicle_details` adicionada, `rentiva_vehicles_grid` e `rentiva_vehicle_comparison` removidas (agora opcionais). 7 → 6 páginas. |
| 18.03.2026 | 4.21.2 | Conteúdo atualizado para o modelo híbrido (usuário + técnico). |
| 26.02.2026 | 4.21.0 | Versão inicial criada. |
