---
id: shortcodes-overview
title: "Lista de todos os shortcodes"
sidebar_label: "Lista de shortcodes"
sidebar_position: 1
slug: /features-usage/shortcodes/overview
---
![Versão](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Atualizado](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

A seção de shortcodes é o ponto central da arquitetura que integra todas as funcionalidades de frontend do MHM Rentiva ao WordPress. O sistema inclui **28 shortcodes ativos** no total. Você pode colocá-los em qualquer lugar do seu site usando o editor de texto clássico ou as integrações com construtores de páginas.

---

## 🏗️ Suporte a blocos do Gutenberg e ao Elementor

O MHM Rentiva adota a arquitetura moderna do WordPress. Todos os **28 shortcodes listados** aqui produzem, internamente, uma "saída renderizada" (Render Output) padrão.

- **Blocos do Gutenberg:** todos os shortcodes estão disponíveis como blocos nativos de arrastar e soltar no editor Gutenberg — não é necessário digitar shortcodes manualmente. Os parâmetros do shortcode aparecem no painel de configurações do bloco (Inspetor), à direita.
- **Widgets do Elementor:** os componentes do próprio plugin estão disponíveis como widgets no painel do Elementor. Ao usar o Elementor, você pode adicionar o componente desejado e configurar suas opções visuais sem digitar um shortcode (`[rentiva_...]`).

Em ambos os casos, o backend de renderização (Render Parity) é alimentado por uma única fonte — a infraestrutura de shortcodes descrita nesta página.

---

## 📋 28 shortcodes ativos e como usá-los

O sistema oferece shortcodes organizados em 6 categorias principais por função. Abaixo você encontra cada shortcode com exemplos de parâmetros.

### 1. Módulo de reservas
Shortcodes essenciais para iniciar e concluir o fluxo de aluguel:

**1. Formulário de reserva:** formulário para selecionar as datas do aluguel, o seguro e os serviços adicionais.
*   **Shortcode:** `[rentiva_booking_form]`
*   **Parâmetros principais:** `vehicle_id`, `show_addons`
*   **Exemplo:** `[rentiva_booking_form vehicle_id="101" show_addons="1"]`

**2. Calendário de disponibilidade:** exibe o calendário de disponibilidade mensal ou diário de um veículo.
*   **Shortcode:** `[rentiva_availability_calendar]`
*   **Parâmetros principais:** `vehicle_id`, `months_to_show`, `show_pricing`
*   **Exemplo:** `[rentiva_availability_calendar vehicle_id="101" months_to_show="2" show_pricing="1"]`

### 2. Módulo de listagem e busca de veículos
Apresenta visualmente aos clientes a filtragem de veículos e os detalhes de cada veículo:

**3. Detalhes do veículo:** lista todos os atributos de um único veículo.
*   **Shortcode:** `[rentiva_vehicle_details]`
*   **Parâmetros principais:** `vehicle_id`, `show_gallery`, `show_features`, `show_similar_vehicles`
*   **Exemplo:** `[rentiva_vehicle_details vehicle_id="45" show_gallery="1"]`

**4. Lista de veículos (visualização em lista):**
*   **Shortcode:** `[rentiva_vehicles_list]`
*   **Parâmetros principais:** `limit`, `category`, `orderby`, `order`
*   **Exemplo:** `[rentiva_vehicles_list limit="10" order="asc"]`

**5. Veículos em destaque:**
*   **Shortcode:** `[rentiva_featured_vehicles]`
*   **Parâmetros principais:** `limit`, `autoplay`, `layout`
*   **Exemplo:** `[rentiva_featured_vehicles limit="6" autoplay="1" layout="grid"]`

**6. Grade de veículos (visualização em grade):**
*   **Shortcode:** `[rentiva_vehicles_grid]`
*   **Parâmetros principais:** `limit`, `columns`, `category`, `show_price`
*   **Exemplo:** `[rentiva_vehicles_grid limit="12" columns="3" category="suv"]`

**7. Pesquisa unificada:** formulário combinado de busca de aluguel.
*   **Shortcode:** `[rentiva_unified_search]`
*   **Parâmetros principais:** `default_tab`, `show_location_select`, `style`
*   **Exemplo:** `[rentiva_unified_search default_tab="rental" style="glass"]`

**8. Visualização dos resultados da busca:** grade de veículos retornada pela busca.
*   **Shortcode:** `[rentiva_search_results]`
*   **Parâmetros principais:** `layout`, `results_per_page`, `show_filters`
*   **Exemplo:** `[rentiva_search_results layout="grid" results_per_page="12"]`

**9. Comparação de veículos:** comparação de recursos lado a lado.
*   **Shortcode:** `[rentiva_vehicle_comparison]`
*   **Parâmetros principais:** `max_vehicles`, `show_prices`
*   **Exemplo:** `[rentiva_vehicle_comparison max_vehicles="4" show_prices="1"]`

### 3. Módulo de conta do usuário
(**Auth=Sim** — ativo apenas para usuários conectados):

**10. Painel do cliente (descontinuado na 6.2.0):** mostra ao cliente conectado uma linha e um link para Minha conta; visitantes não veem nada. Use a página Minha conta no lugar dele.
*   **Shortcode:** `[rentiva_user_dashboard]`
*   **Parâmetros principais:** -
*   **Referência:** [Painel principal da conta (descontinuado)](./user-dashboard)

**11. Minhas reservas:** lista de reservas ativas ou anteriores.
*   **Shortcode:** `[rentiva_my_bookings]`
*   **Parâmetros principais:** `limit`, `status`
*   **Exemplo:** `[rentiva_my_bookings limit="10" status="confirmed"]`

**12. Meus favoritos:** veículos salvos nos favoritos pelo usuário.
*   **Shortcode:** `[rentiva_my_favorites]`
*   **Parâmetros principais:** `limit`, `columns`, `show_availability_status`
*   **Exemplo:** `[rentiva_my_favorites columns="4"]`

**13. Histórico de pagamentos:** recibos e registros de transações.
*   **Shortcode:** `[rentiva_payment_history]`
*   **Parâmetros principais:** `limit`, `show_payment_method`
*   **Exemplo:** `[rentiva_payment_history limit="20"]`

**14. Resolvedor de comissões:** sistema específico para afiliados / fornecedores.
*   **Shortcode:** `[rentiva_commission_resolver]`
*   **Parâmetros principais:** -
*   **Exemplo:** `[rentiva_commission_resolver]`

### 4. Módulo de serviços de traslado

**15. Formulário de busca de traslado:** seleção de local de embarque / desembarque do passageiro.
*   **Shortcode:** `[rentiva_transfer_search]`
*   **Parâmetros principais:** `show_pickup`, `show_dropoff`
*   **Exemplo:** `[rentiva_transfer_search show_pickup="1" show_dropoff="1"]`

**16. Resultados de traslado:** listagem de tarifas de traslado.
*   **Shortcode:** `[rentiva_transfer_results]`
*   **Parâmetros principais:** `limit`, `show_luggage_info`
*   **Exemplo:** `[rentiva_transfer_results limit="10" show_luggage_info="1"]`

**17. Rotas populares (v4.34.0+):** vitrine na página inicial com rotas de traslado VIP; os cartões clicáveis levam diretamente à busca de traslado.
*   **Shortcode:** `[rentiva_popular_routes]`
*   **Parâmetros principais:** `limit`, `columns`, `order`, `featured_only`, `filter_origin_city`
*   **Exemplo:** `[rentiva_popular_routes columns="3" limit="6" order="featured"]`
*   **Referência:** [Rotas populares](./popular-routes)

### 5. Módulo de suporte e engajamento

**18. Mensagens (sistema de tickets):**
*   **Shortcode:** `[rentiva_messages]`
*   **Parâmetros principais:** `show_thread_preview`
*   **Exemplo:** `[rentiva_messages show_thread_preview="1"]`

**19. Formulário de contato e feedback:**
*   **Shortcode:** `[rentiva_contact]`
*   **Parâmetros principais:** `email_to`, `type`, `show_booking_id_field`
*   **Exemplo:** `[rentiva_contact email_to="info@rentiva.com" show_booking_id_field="1"]`

**20. Depoimentos / avaliações:**
*   **Shortcode:** `[rentiva_testimonials]`
*   **Parâmetros principais:** `limit`, `columns`, `filter_rating`
*   **Exemplo:** `[rentiva_testimonials limit="5" columns="3" filter_rating="5"]`

**21. Formulário de nota e avaliação do veículo:**
*   **Shortcode:** `[rentiva_vehicle_rating_form]`
*   **Parâmetros principais:** `vehicle_id`, `show_form`, `show_ratings_list`
*   **Exemplo:** `[rentiva_vehicle_rating_form vehicle_id="45"]`

**22. Prova de conceito (POC) da página inicial:**
*   **Shortcode:** `[rentiva_home_poc]`
*   **Parâmetros principais:** (Experimental)
*   **Exemplo:** `[rentiva_home_poc]`

### 6. Módulo de fornecedores
Para parceiros comerciais que desejam anunciar seus veículos para aluguel na plataforma:

**23. Formulário de inscrição de fornecedor / empresa:**
*   **Shortcode:** `[rentiva_vendor_apply]`
*   **Parâmetros principais:** -
*   **Exemplo:** `[rentiva_vendor_apply]`

**24. Tela de envio de veículos:**
*   **Shortcode:** `[rentiva_vehicle_submit]`
*   **Parâmetros principais:** (parâmetros de verificação da conta)
*   **Exemplo:** `[rentiva_vehicle_submit]`

**25. Perfil público do fornecedor (v4.37.0+):**
*   **Shortcode:** `[rentiva_vendor_profile]`
*   **Parâmetros principais:** `slug`, `show_badge`, `show_about`, `show_vehicles`, `show_reviews`, `show_location`, `max_vehicles`, `max_reviews`
*   **Exemplo:** `[rentiva_vendor_profile slug="akif-otomotiv"]`
*   **Referência:** [Perfil público do fornecedor](./vendor-profile)

**26. Diretório de fornecedores (v4.38.0+):**
*   **Shortcode:** `[rentiva_vendor_directory]`
*   **Parâmetros principais:** `per_page`, `default_sort`, `show_filter_bar`, `show_breadcrumb`, `show_pagination`, `empty_message`
*   **Exemplo:** `[rentiva_vendor_directory per_page="12" default_sort="rating"]`
*   **Referência:** [Diretório de fornecedores](./vendor-directory)

**27. Caixa de entrada de reservas do fornecedor (somente no painel):**
*   **Shortcode:** `[rentiva_vendor_bookings]`
*   **Parâmetros principais:** `limit` (tamanho da página, padrão 10)
*   **Exemplo:** `[rentiva_vendor_bookings limit="10"]`
*   **Referência:** [Lista de reservas do fornecedor](./vendor-bookings)

**28. Extrato do fornecedor (somente no painel, transações financeiras):**
*   **Shortcode:** `[rentiva_vendor_ledger]`
*   **Parâmetros principais:** Nenhum (apenas filtros de URL — `paged`, tipo, intervalo de datas)
*   **Exemplo:** `[rentiva_vendor_ledger]`
*   **Referência:** [Extrato do fornecedor](./vendor-ledger)

---

## 🛠️ Gerenciamento e verificação de páginas ausentes

A tela MHM Rentiva > Páginas de shortcodes (Painel) oferece as seguintes informações para ajudar os administradores:

*   **Mensagens de 19 páginas ativas:** quando o plugin é instalado, ele cria automaticamente as **páginas de URL principais vinculadas a 19 desses shortcodes** (`/booking/`, `/support/` etc.) e as exibe como "Ativo". Os demais shortcodes podem ser adicionados a páginas extras conforme necessário (por exemplo, `/vendor-panel/`).
*   **Depuração e cache:** se um shortcode for removido de uma página por engano, o contador **"Páginas ausentes"** e o botão "Depurar" no painel permitem identificar qual função deixou de estar no ar.

### Resumo da seção
- **28 shortcodes:** cobrem todos os pontos do seu projeto, das reservas ao B2B.
- **Renderização em ponto único:** use shortcodes no editor clássico, no Elementor ou no Gutenberg — todos são alimentados pelo mesmo sistema central.
- **Flexibilidade por parâmetros:** passe dados externos para cada shortcode para alterar o layout, os limites da consulta e muito mais.
