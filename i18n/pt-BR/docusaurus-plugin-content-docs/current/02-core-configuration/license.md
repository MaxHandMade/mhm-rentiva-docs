---
id: license-management
title: "Gerenciamento de licença"
sidebar_label: "Gerenciamento de licença"
sidebar_position: 8
slug: /core-configuration/license
---

![Versão](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Atualizado](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

O MHM Rentiva (Lite) é gratuito e não precisa de chave de licença. O **MHM Rentiva Pro** é um plugin complementar separado, e os recursos dele (Traslado VIP, Mensagens, Relatórios avançados, o marketplace de fornecedores e muito mais) precisam de uma chave de licença válida. Com o Pro instalado, você gerencia sua chave pelo menu **MHM Rentiva > Licença**.

---

## 💻 Ambientes locais e de homologação

**Uma chave de licença válida é obrigatória em todos os ambientes**, inclusive em sites locais e de homologação.

Versões anteriores desbloqueavam o Pro automaticamente em hosts terminados em `.dev`, `.local`, `.test`, `.staging` ou `.localhost` ("Modo de desenvolvedor"). Isso foi removido na **5.0.0**: `.dev` é um domínio real, que qualquer pessoa pode registrar, então um site de produção poderia acabar com recursos pagos desbloqueados por acidente. Agora um recurso só é liberado por um token de licença assinado que seja validado — não existe constante, opção ou filtro que libere um recurso sem ele.

Para trabalhar em uma cópia local ou de homologação, ative sua licença nela como faria em qualquer outro site. Se você precisar da chave em mais de um site ao mesmo tempo, desative-a primeiro no site em que você já terminou (veja abaixo).

---

## 🔁 A verificação do site durante a ativação

Quando você ativa uma chave, o servidor de licenças consulta seu site de volta para confirmar que a solicitação realmente partiu dele. O site responde apenas com o hash do site. A constante `MHM_RENTIVA_LICENSE_PING_SECRET` não é mais lida, então você pode removê-la do `wp-config.php`; mantê-la lá não tem nenhum efeito.

---

## 🟢 Status e ativação da licença

**MHM Rentiva > Licença** é uma única tela que sempre mostra o estado da sua licença, desde a primeira ativação até uma chave expirada. Ela nunca exibe a chave completa: a chave aparece mascarada e não é mostrada por inteiro novamente depois que você a ativa.

A tela mostra um destes estados:

1. **Ative sua licença** (ainda sem chave): cole a chave do e-mail da sua compra em **Chave de licença** e clique em **Ativar licença**. A chave fica armazenada neste site.
2. **Licença ativa:** o selo mostra **Atualizações ativas**, e o cartão lista o que está ativo para este site, a **Chave** mascarada, a **Última verificação** e, em **Assinatura**, um botão **Gerenciar assinatura**.
3. **A licença termina em breve:** exibido quando faltam 30 dias ou menos. Informa a data de término e os dias restantes (o selo fica vermelho quando faltam 7 dias ou menos) e oferece **Gerenciar assinatura** e uma explicação de como funciona a renovação. O Pro continua ativo até o fim.
4. **Período de carência offline:** o servidor de licenças não pode ser alcançado, mas a última verificação ocorreu há menos de sete dias. Os recursos do Pro continuam ativos pelos dias restantes, e nada muda se a conexão voltar a tempo.
5. **Servidor de licenças não alcançado há 7 dias:** após o período de tolerância, o cartão informa que o servidor não é alcançado há 7 dias, então os recursos do Pro ficam pausados enquanto os aluguéis continuam funcionando. Verifique a conexão do site e clique em **Verificar agora**. A ativação é mantida; os recursos voltam na próxima verificação bem-sucedida.
6. **Não foi possível verificar:** a chave está salva, mas não pode ser verificada neste site. Os recursos e as atualizações do Pro ficam desativados por enquanto. O cartão lista as etapas: clique em **Verificar agora**; se você alterou o endereço do site ou copiou o site, desative a licença neste site e ative-a novamente; se o problema continuar, use **Falar com o suporte**.
7. **Licença expirada** ou **Licença não ativa:** a data de término passou (ou a chave foi recusada). São oferecidos **Renovar licença** e um campo **Nova chave de licença**. Os aluguéis continuam funcionando; apenas os recursos do Pro, as atualizações e o suporte param. As comissões dos fornecedores continuam sendo registradas enquanto o Pro está ativo, então os ganhos de um fornecedor estão completos quando você renova; os repasses aguardam a licença (veja [Gerenciamento de fornecedores](/docs/vendor/vendor-management#commission-and-the-remainder)).

Quando dois estados podem se aplicar, a tela escolhe o primeiro que se encaixa nesta ordem: tolerância offline, offline após o período de tolerância, não foi possível verificar, expirada, não ativa, terminando em breve, ativa. **Verificar agora** consulta o servidor de licenças novamente na mesma hora.

**Mover a licença para outro site:** uma licença funciona em um site. **Desativar neste site** (depois que você confirmar com **Sim, desativar**) libera a licença, para que você possa ativar a chave em outro site. Caso contrário, o novo site pode receber a resposta de que a licença tem ativações demais. A confirmação abre abaixo do texto do cartão.

---
## 💎 O que o Lite inclui e o que o Pro adiciona

O Lite **não tem limites de veículos, reservas, clientes ou serviços adicionais, nem recursos com prazo ou telas bloqueadas**. O Pro não aumenta nenhum limite do Lite; ele adiciona seus próprios módulos. Cada módulo do Pro só é liberado quando sua licença o inclui.

| Área | Incluído no Lite | Adicionado com o Pro |
| :--- | :--- | :--- |
| **Veículos, reservas, clientes, serviços adicionais** | Quantos você precisar, sem limites | Nada a mais (não há limite a remover) |
| **Galeria do veículo** | Até o número de imagens definido nas configurações (padrão de 50 por veículo) | Nada a mais |
| **Painel** | Cartões de estatísticas, gráfico de receita, reservas recentes, próximas operações, resumos de status e de pagamento | Nada a mais |
| **Relatórios** | Apenas as métricas do painel | A tela **Relatórios**: relatórios de receita, de reservas e de clientes |
| **Exportar** | Lista de clientes em CSV | **Exportação expandida**: reservas, veículos e logs em CSV ou JSON, com filtros |
| **E-mail** | 14 modelos editáveis (reserva, status, cancelamento, lembrete, reembolso, boas-vindas, recibo offline, pagamento restante) | Modelos extras para os módulos próprios do Pro (fornecedores, anúncios, repasses, mensagens) |
| **Mensagens** | Formulário de contato e a tela Mensagens de contato | **Mensagens**: conversas entre cliente e administrador, também na Minha conta do cliente |
| **Marketplace de fornecedores e repasses** | — | Solicitações de fornecedores, painel do fornecedor, comissões, repasses e relatórios de fornecedores |
| **Traslado VIP** | — | Locais, rotas, busca e reserva de traslados (liberado com qualquer licença Pro ativa) |
| **Privacidade / LGPD (GDPR)** | Exportação e exclusão de dados pessoais nas ferramentas de privacidade do WordPress (reservas, mensagens de contato, log de e-mails, dados da conta, log da aplicação) e o texto do guia de políticas | O cartão de consentimento na Minha conta e as solicitações de dados, exportação e exclusão das mensagens, dos dados de fornecedores e dos registros de consentimento do Pro, limpeza por retenção de dados (veja [Privacidade e dados pessoais](../03-features-usage/privacy-personal-data.md)) |

---

## ⏰ Lembrete de renovação e problemas de conexão (Pro)

- **Lembrete de renovação:** Nos últimos 14 dias antes de a licença expirar, um aviso informa a **data de expiração** e tem um botão **Gerenciar licença** que abre a página Licença. Ele aparece apenas nas telas do MHM Rentiva, em **Plugins** e no painel do WordPress, não em todas as páginas do admin. **Lembrar-me em 3 dias** oculta o aviso para você por três dias; o botão só é oferecido enquanto restarem pelo menos quatro dias, e no último dia o lembrete sempre aparece.
- **Problemas no servidor de licenças:** Se o servidor de licenças não puder ser alcançado, responder com uma falha temporária (HTTP 5xx) ou um limite de requisições (HTTP 429), ou se a resposta não vier do próprio servidor (por exemplo, uma página de portal cativo), o Pro não é desativado: ele continua funcionando por até **sete dias** após a última verificação de licença bem-sucedida e exibe um aviso de **Aviso de conexão**.
- **Mais de sete dias:** Se a licença ainda não puder ser verificada após sete dias, o Pro **pausa** seus recursos e exibe um aviso com um botão **Verificar agora**; a tela Licença informa que o servidor não é alcançado há 7 dias. A ativação é mantida: os recursos voltam sozinhos na próxima verificação bem-sucedida (a verificação agendada é executada a cada seis horas; **Verificar agora** verifica na mesma hora), então você não precisa ativar novamente.
- **Uma recusa real:** Qualquer recusa do servidor de licenças (por exemplo, uma licença inválida, revogada ou desconhecida) continua desativando o Pro.

:::info Alterado no Pro 6.5.0
O lembrete de renovação informa a data de expiração, leva à página Licença e não aparece mais em todas as páginas do admin.
:::

:::info Alterado no Pro 6.5.1
Quando a licença não pode ser verificada por mais de sete dias, o Pro pausa em vez de remover a ativação do site e volta sozinho na próxima verificação bem-sucedida.
:::

---

### Resumo da seção
- O Lite funciona sem licença e não tem limites; uma chave de licença desbloqueia apenas os módulos do MHM Rentiva Pro.
- Sua licença é ativada ou desativada em uma única etapa pelo menu **MHM Rentiva > Licença**.
- Uma licença válida é obrigatória em todos os lugares, inclusive em sites locais e de homologação — a partir da 5.0.0, não existe ambiente que desbloqueie o Pro sem ela.
- Antes de mudar de domínio, sempre libere a licença antiga usando o botão **Desativar**.

### Histórico de alterações
| Data | Versão | Observação |
| :--- | :--- | :--- |
| 03.12.2026 | Pro 6.7.2 | Comissões de fornecedores registradas enquanto a licença está vencida; confirmação de desativação abaixo do texto do cartão de mudança. |
| 02.12.2026 | Pro 6.7.1 | A verificação do site na ativação responde apenas com o hash do site; a constante PING_SECRET não é mais lida. |
| 01.12.2026 | Pro 6.7.0 | A tela Licença foi redesenhada: chave mascarada, um cartão por estado em uma ordem fixa, uma mensagem clara após o período de tolerância offline e um layout que se adapta ao celular. |
| 19.11.2026 | Pro 6.5.1 | Documentadas a pausa após sete dias sem licença verificada e a recuperação sem ativar novamente. |
| 18.11.2026 | 6.4.0 / Pro 6.5.0 | Documentados o lembrete de renovação, a tolerância de sete dias durante problemas no servidor de licenças e a divisão de Privacidade / LGPD (GDPR) entre Lite e Pro. |
| 09.11.2026 | 6.3.1 | Correção: o Lite não tem limites de veículos, reservas, clientes ou serviços adicionais desde a 5.2.0. A antiga tabela "Lite (Limite) / Pro (Ilimitado)" foi substituída pelo que o Lite inclui e o que o Pro adiciona, conferido com o código do plugin. "API REST completa" e "Notificações por e-mail" foram removidos como itens exclusivos do Pro. |
| 23.04.2026 | 4.27.2 | Tradução para o inglês adicionada. |
| 27.03.2026 | 4.23.0 | Limites do Lite atualizados (veículos: 3→5, clientes: 3→10, galeria: 3→5). Recursos exclusivos do Pro separados: Fornecedores e repasses, LGPD (GDPR), Notificações por e-mail. |
| 19.03.2026 | 4.21.2 | Guia de gerenciamento de licença modernizado com imagens e notas técnicas. |
| 26.02.2026 | 4.21.0 | Versão inicial criada. |
