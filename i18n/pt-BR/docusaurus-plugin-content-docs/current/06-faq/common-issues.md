---
id: common-issues
title: "Problemas comuns e soluções"
sidebar_label: "Problemas comuns"
sidebar_position: 10
---

![Versão](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Atualizado](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Objetivo
Esta página aborda os problemas técnicos e operacionais mais comuns que usuários e administradores do MHM Rentiva podem encontrar, junto com etapas rápidas de solução.
:::

# 🛠️ Problemas comuns e soluções

Os tópicos abaixo estão organizados em torno dos cenários mais frequentes nas solicitações de suporte.

---

## 📅 1. Problemas de reservas e calendário

### Uma reserva é criada, mas não aparece no calendário?
- **Motivo:** O calendário mostra reservas com status `pending`, `confirmed`, `in_progress` ou `completed`. Uma reserva cancelada, reembolsada ou de não comparecimento, ou que esteja na lixeira, não é exibida.
- **Solução:** Verifique o status na lista de reservas. Se a reserva deve ocupar o calendário, reabra-a ou restaure-a.

### Estou recebendo o erro "As datas selecionadas não estão disponíveis"?
- **Motivo:** Há outra reserva confirmada nessas datas, ou o veículo está no modo "Manutenção".
- **Solução:** Verifique as restrições personalizadas em `Vehicle Settings > Availability` ou examine os conflitos de `Util::has_overlap()`.

### Os visitantes veem "Não é possível calcular os preços no momento. Tente novamente."?
- **Motivo:** Não foi possível ler o calendário de preços. Em vez de um preço errado, nenhum preço é exibido e nada é reservado.
- **Solução:** Geralmente é um problema breve no banco de dados e se resolve sozinho. Se persistir, abra **MHM Rentiva > Calendário de preços**, verifique os valores e clique em **Salvar alterações**; salvar repara o calendário. Consulte [Se os preços não puderem ser calculados](../03-features-usage/pricing-calendar.md#if-prices-cannot-be-calculated).

### Uma reserva é recusada por causa do número de dias?
- **Motivo:** O aluguel é mais curto ou mais longo do que os limites definidos em **Configurações > Gerenciamento de veículos**, ou mais curto do que o mínimo de dias de um período no calendário de preços (Pro).
- **Solução:** Altere os limites ou insira você mesmo a reserva e marque **Salvar fora das regras de aluguel**. Consulte [Limites de dias de aluguel](../03-features-usage/bookings.md#rental-day-limits).

---

## 💳 2. Pagamento e integração com o WooCommerce

### O pagamento foi concluído, mas o status da reserva não mudou?
- **Motivo:** A notificação (webhook do WooCommerce ou IPN, Instant Payment Notification) não está chegando ao MHM Rentiva.
- **Solução:**
    1. Verifique os logs de erro em WooCommerce > Status > Logs.
    2. Use `Order > Actions > Re-send Payment Notification` para acionamento manual.
    3. Verifique os mapeamentos de status na classe `WooCommerceBridge`.

### Erro "Nenhum método de pagamento disponível" na página de pagamento?
- **Motivo:** A moeda definida para o veículo não corresponde à moeda aceita pelo método de pagamento.
- **Solução:** Verifique as configurações de `CurrencyHelper` e as restrições dos métodos de pagamento do WooCommerce.

### A opção de sinal não aparece, um cupom é recusado ou uma reserva foi cancelada por valor restante não pago?
- **Motivo:** **Pagamento restante** está definido como **On-line** em **Configurações > Gerenciamento de reservas**. O sinal só é oferecido quando há tempo para pagar o restante, uma reserva paga on-line é paga separadamente, sem cupons, e um valor restante não pago cancela a reserva no prazo final.
- **Solução:** Consulte [Pagamento restante: perguntas frequentes](./payment-troubleshooting.md#remaining-payment-faq).

---

## 👤 3. Problemas de fornecedores

### Não é possível acessar o painel do fornecedor (erro 403)?
- **Motivo:** O usuário não recebeu a função `rentiva_vendor`, ou a conta está com status "Suspenso".
- **Solução:** Ative a conta no perfil do usuário e verifique a função.

### O saldo do fornecedor mostra 0?
- **Motivo:** A reserva ainda não passou para o status `completed`, ou o lançamento no Ledger ainda não foi `cleared`.
- **Solução:** Revise a seção "Ciclo de ganhos" na documentação de `Payouts & Ledger`.

---

## ⚡ 4. Problemas de desempenho e interface

### As alterações não aparecem no frontend?
- **Motivo:** Cache de página agressivo (WP Rocket, LiteSpeed etc.) ou cache do navegador.
- **Solução:**
    1. Execute uma "Limpeza de cache" nas configurações do MHM Rentiva.
    2. Experimente usar o parâmetro `cache="false"` nos shortcodes.

### Em um site com Polylang ou WPML, os visitantes veem nomes em outro idioma?
- **Desde a 6.4.0:** a mensagem de disponibilidade da página do veículo e os nomes de combustível, transmissão e categoria da barra lateral de busca aparecem no idioma de cada visitante. Os caches compartilhados do MHM Rentiva não armazenam texto; os nomes das categorias são lidos dos termos do seu plugin de tradução.
- **Solução se um idioma ainda mostrar nomes errados:** traduza as categorias de veículos no seu plugin de tradução e limpe o cache de página.

### Como configurar um site em mais de um idioma? {#multilingual-site}
Desde a 6.10.0, os links, os endereços dos veículos, o menu de idiomas e o hreflang levam à página no idioma do visitante. Isso foi testado com o Polylang.
1. **Páginas:** crie cada página do MHM Rentiva uma vez por idioma e vincule as páginas como traduções umas das outras no seu plugin de idiomas.
2. **Veículos:** não os traduza. Mantenha uma única cópia de cada veículo; ela é exibida em todos os idiomas. Se o seu plugin de idiomas mantiver uma cópia para cada idioma, cada cópia terá o próprio calendário, e o mesmo veículo poderá ser alugado duas vezes. O MHM Rentiva avisa você sobre isso.
3. **Carrinho, finalização de compra e Minha conta:** essas páginas pertencem ao WooCommerce, então quem faz a correspondência é o complemento para WooCommerce do seu plugin de idiomas. Somente com o Polylang gratuito, a finalização de compra aparece no idioma principal.
4. **Páginas de fornecedores (Pro):** o diretório de fornecedores e cada página de fornecedor têm um endereço em cada idioma. A palavra no endereço é a mesma em todos os idiomas.

### Os serviços de mapa ou localização não estão funcionando?
- **Motivo:** Chave de API do Google Maps inválida ou HTTP referer restrito.
- **Solução:** Teste a chave em MHM Rentiva > Configurações > aba API.

---

## 📝 Lista de verificação para solução de problemas
Se o problema persistir, siga estas etapas:
1. Ative o modo `WP_DEBUG`.
2. Revise os registros de `AdvancedLogger` (logs do sistema).
3. Desative temporariamente os outros plugins para testar conflitos entre plugins.

## Histórico de alterações
| Data | Versão | Observação |
|---|---|---|
| 02.01.2027 | 6.10.0 | Configuração de um site multilíngue. |
| 23.12.2026 | 6.7.0 | Preços que não podem ser calculados e reservas recusadas pelo número de dias. |
| 01.12.2026 | 6.5.0 | Adicionada a pergunta sobre pagamento restante. |
| 18.11.2026 | 6.4.0 | Adicionada observação sobre multilíngue (Polylang/WPML). |
| 23.04.2026 | 4.27.2 | Adicionada a tradução em inglês. |
| 19.03.2026 | 4.21.2 | Adicionados itens detalhados de solução de problemas para reservas, pagamentos e fornecedores. |
