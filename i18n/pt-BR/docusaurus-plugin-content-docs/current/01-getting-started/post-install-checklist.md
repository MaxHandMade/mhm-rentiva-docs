---
id: post-install-checklist
title: "Checklist pós-instalação"
sidebar_label: "Checklist"
sidebar_position: 4
---

![Versão](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Documentação](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Atualizado](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

Depois de concluir as etapas de instalação e o Assistente de configuração, siga a checklist abaixo para garantir que o seu site esteja totalmente funcional. Esta checklist é a verificação final de segurança antes de você começar a aceitar reservas reais.

---

### 🛠️ Verificação da configuração
- [ ] **Configurações salvas:** Todas as abas da página `MHM Rentiva > Settings` foram revisadas e salvas.
- [ ] **Moeda:** A moeda e o símbolo são exibidos corretamente na aba `General Settings`.
- [ ] **Data e hora:** O fuso horário do seu site (`Settings > General`) corresponde à localização da sua empresa.
- [ ] **Licença:** Você confirmou que a sua chave aparece como "Ativo" na página `License`.

### 📄 Páginas e shortcodes
- [ ] **Atribuição de páginas:** Cada função (Busca, Listagem, Detalhes, Finalização da compra, Minha conta) está atribuída à página correta em `Settings > Shortcode Pages`.
- [ ] **Teste de exibição:** As páginas geradas abrem corretamente e sem erros no frontend.
- [ ] **Integração ao menu:** O Painel do cliente (Minha conta) e as páginas de busca foram adicionados ao menu principal.

### 💰 Pagamentos e finanças
- [ ] **Gateways de pagamento:** Os métodos de pagamento do WooCommerce (Stripe, PayPal, transferência bancária etc.) foram ativados.
- [ ] **Pagamento de teste:** Pelo menos um pagamento de reserva foi concluído com sucesso no modo Sandbox/Teste.
- [ ] **Cálculo de preços:** Os preços diários dos veículos e os serviços adicionais aparecem corretamente no carrinho.

### 📧 Sistema de notificações
- [ ] **E-mail de teste:** Um e-mail de teste foi enviado por meio de `Settings > Email Templates`.
- [ ] **Verificação de SMTP:** Os e-mails estão chegando aos destinatários sem cair na pasta de spam (recomenda-se usar SMTP).
- [ ] **Notificações do administrador:** Uma notificação por e-mail é enviada ao administrador quando uma nova reserva é recebida.

### 🚗 Gerenciamento de veículos e estoque
- [ ] **Veículo de exemplo:** Pelo menos um veículo com atributos reais foi adicionado ao sistema.
- [ ] **Categorias:** Os veículos foram agrupados por classe (Econômico, SUV, VIP etc.).
- [ ] **Verificação do calendário:** O calendário de disponibilidade do veículo é atualizado corretamente após uma reserva.

---

## Verificação técnica (para desenvolvedores)

Se você encontrar algum problema técnico, verifique o seguinte:

1. **Links permanentes:** Acesse `Settings > Permalinks` e clique em "Salvar alterações" para limpar as regras de reescrita (`flush_rewrite_rules`).
2. **Sincronização com o WooCommerce:** Use os logs de `WooCommerceBridge` para verificar se o MHM Rentiva está enviando dados para o carrinho do WooCommerce.
3. **Verificação do banco de dados:** Você pode verificar os dados de sessão ativos na tabela `wp_mhmrentiva_sessions` pelo phpMyAdmin.

---

### Resumo da seção
- A checklist é composta por **5 categorias principais**.
- Concluir um pagamento de teste **antes de entrar no ar** é fundamental.
- **Limpar os links permanentes** resolve muitos erros relacionados a páginas.

### Histórico de alterações
| Data | Versão | Observação |
| :--- | :--- | :--- |
| 23.04.2026 | 4.27.2 | Tradução para o inglês adicionada. |
| 18.03.2026 | 4.21.2 | Estrutura da checklist atualizada com ícones e categorias modernos. |
| 26.02.2026 | 4.21.0 | Versão inicial criada. |
