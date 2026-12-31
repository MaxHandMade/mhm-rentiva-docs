---
id: vehicles
title: "Gerenciamento de veículos"
sidebar_label: "Lista de veículos"
sidebar_position: 3
slug: /features-usage/vehicles
---

![Versão](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Documentação](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Atualizado](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

Os veículos são os blocos fundamentais do sistema MHM Rentiva. **MHM Rentiva > Veículos** é a principal tela de gerenciamento, onde todos os veículos da sua frota são listados, seus status são acompanhados e novos veículos são cadastrados.

---

## Lista de veículos e ações rápidas

A lista de veículos oferece uma visão geral da sua frota. Quatro cartões ficam acima dela: **Total de veículos** (com quantos estão reservados neste mês), **Ativos hoje** (veículos que estão com clientes no momento), **Ocupação deste mês** e **Valor das reservas neste mês** (comparado com o mês anterior). O seletor **Lista / Cartões / Calendário** muda a forma como a frota é exibida.

- **Colunas da lista:** Veículo (foto, título e, abaixo, placa, categoria e nome do autor), Local (somente quando o recurso Locais está ativo), Características (assentos, câmbio e combustível), Preço/dia, Esta semana (uma faixa de disponibilidade de 7 dias), Disponível, Ciclo de vida e Destaque. Em **Esta semana**, os dias vazios e os dias reservados são desenhados do mesmo tamanho. Em telas largas (a partir de 1700 px), a coluna **Disponível** se ajusta ao seu conteúdo, o que deixa espaço para **Ciclo de vida**.
- **Edição rápida:** use a ação de linha **"Edição rápida"** para atualizar a placa, o preço, a disponibilidade e os outros campos rápidos sem recarregar a página.
- **Filtragem:** filtre os veículos por categoria, status de disponibilidade, local (quando ativo) ou estado do ciclo de vida (Ativo, Pausado, Expirado, Retirado ou Arquivo).
- **Visualização de calendário:** os veículos são listados pela retirada futura mais próxima (reservas pendentes ou confirmadas, incluindo traslados), da mais próxima para a mais distante, em todas as páginas; os veículos sem nada programado vêm em seguida, por nome.
- **Valor das reservas:** o cartão "Valor das reservas neste mês" soma o preço das reservas confirmadas, em andamento e concluídas deste mês. É o valor reservado, não o dinheiro recebido, e reservas canceladas ou reembolsadas não são contabilizadas.

![Lista de veículos com cartões de resumo e chips de categoria](/img/docs/screens/vehicles-list.webp)

## Rótulos de estado e de exemplo

- **Estado:** um veículo que não está publicado mostra seu estado ao lado do nome na lista, por exemplo **Rascunho** ou **Pendente**.
- **Exemplo:** um veículo adicionado por um pacote de tema como exemplo recebe o rótulo **Exemplo**. Enquanto houver exemplos no site, um aviso acima da lista informa quantos são e que os visitantes não podem alugá-los. O link do aviso, **Excluir os exemplos**, abre a tela de exclusão: consulte [Veículos de exemplo](./setup-wizard.md#sample-vehicles).

---

## Adicionar e editar veículos

A tela de edição do veículo tem um link **"← Veículos"** e o nome do veículo abaixo do título da página. A coluna principal contém, de cima para baixo, as caixas **Galeria do veículo**, **Detalhes do veículo** e **Datas bloqueadas**. A coluna lateral contém **Publicar**, **Destaque**, **Categorias de veículos** e **Imagem do veículo**, seguidas das caixas (Pro) **Status do ciclo de vida**, **Documentos do veículo** e **Configurações de traslado (módulo VIP)**. Se você arrastar as caixas para a sua própria ordem, essa ordem é mantida.

Ao adicionar um novo veículo ou editar um existente, é recomendável preencher todos os campos da caixa **"Detalhes do veículo"**. Quais campos aparecem ali é definido em **Configurações de veículos** (consulte [Configurações de veículos](./vehicle-settings.md)).

Você pode arrastar os detalhes, as características e os equipamentos para a ordem que quiser; a ordem é salva com **Atualizar**, separadamente para cada veículo.

### 1. Dados técnicos principais
- **Disponibilidade:** se o veículo está ativo ou inativo no sistema.
- **Local:** a qual escritório ou região de fornecedor o veículo pertence.
- **Preço e finanças:** valor diário do aluguel e valor do sinal.
- **Dados de identificação:** placa, marca, modelo e ano do modelo.
- **Capacidade:** número de assentos e número de portas.
- **Mecânica:** tipo de câmbio (automático/manual), tipo de combustível (gasolina, diesel, híbrido, elétrico, GLP, GNV ou hidrogênio) e cilindrada do motor.

---

## Características e equipamentos

Duas listas de verificação principais estão disponíveis para cada veículo e podem ser usadas pelos clientes para filtrar:

### Características do veículo
Ar-condicionado, direção hidráulica, ABS, airbags, travamento central, vidros/retrovisores elétricos, faróis de neblina, piloto automático, Bluetooth, navegação, teto solar e bancos aquecidos.

### Equipamentos do veículo
Estepe, kit de primeiros socorros, extintor de incêndio, triângulo de sinalização, capa para carro, cadeirinha infantil, rastreador GPS, câmera veicular e kit de limpeza.

---

## Configurações de traslado (módulo VIP) (Pro)

> A caixa de configurações de traslado faz parte do **MHM Rentiva Pro**.

O MHM Rentiva Pro oferece suporte a operações de traslado VIP, além dos aluguéis padrão. Defina as seguintes configurações na caixa **Configurações de traslado (módulo VIP)**, na coluna lateral do veículo:

- **Tipo de serviço:** somente aluguel, somente traslado ou ambos.
- **Capacidade de passageiros:** número máximo de passageiros.
- **Limites de bagagem:** capacidade máxima de bagagens grandes e pequenas (para cálculo baseado em pontos).
- **Multiplicador de preço:** atribua um multiplicador de preço específico para determinados veículos (por exemplo, 1,2x para veículos VIP).

---

## Gerenciamento de galeria e imagens

- **Imagem do veículo:** a foto principal de perfil exibida nos resultados de busca.
- **Galeria do veículo:** até 50 fotos por padrão, mostrando os detalhes internos e externos do veículo. A caixa da galeria informa o limite real (desde a versão 6.6.0; antes informava 10).

---

## Documentos do veículo (v4.23.1)

O formulário de envio de veículo (`[rentiva_vehicle_submit]`) contém dois campos de upload de documentos:

### Documento de registro do veículo
O fornecedor envia o documento de registro do veículo pelo formulário. Ele é analisado pelo administrador para verificação.

### Documento de seguro do veículo
Adicionado na v4.23.1. Esta seção, que aparece logo após o documento de registro, permite enviar o documento de seguro do veículo.

- **Meta key:** `_mhmrentiva_vehicle_insurance_doc`
- **Processamento:** tratado pelo manipulador AJAX `VehicleSubmit.php` e armazenado na Biblioteca de mídia do WordPress.
- **Histórico:** este campo ficava anteriormente no formulário de cadastro de fornecedor. Na v4.23.1, ele foi movido para o formulário de envio de veículo, para que um documento de seguro possa ser enviado para cada veículo.

---

## Datas bloqueadas

Use a caixa **Datas bloqueadas** para fechar um veículo em datas específicas. Clique nos dias do calendário para fechá-los (no desktop, o calendário mostra este mês e o próximo lado a lado; em uma tela estreita, mostra um mês); os dias fechados aparecem em vermelho e um selo mostra **"N dias bloqueados"**. Cada dia fechado é listado em **Dias bloqueados** com uma observação opcional (**"Adicionar observação... (opcional)"**), e **Limpar tudo** reabre todos os dias deste veículo. As alterações são salvas com **Atualizar**.

- **Aplicar a todos os veículos:** substitui os dias fechados de todos os outros veículos publicados pelos dias fechados deste veículo.
- **Remover de todos os veículos:** remove apenas os dias fechados deste veículo de todos os outros veículos publicados; os demais dias fechados deles permanecem.

(Pro) Os dias fechados por uma penalidade de cancelamento de fornecedor não são copiados nem removidos por esses botões; eles são liberados automaticamente após 30 dias. As datas que você fechou manualmente são mantidas.

Os dois botões atuam sobre a frota inteira, por isso estão disponíveis apenas para usuários que podem editar conteúdo de outras pessoas (administradores).

As observações podem conter quaisquer caracteres, incluindo letras turcas e aspas.

### Bloqueio rápido pelo Calendário mensal de reservas (v4.61.0)

Você também pode bloquear ou liberar um único dia diretamente pelo **Calendário mensal de reservas**, sem abrir o veículo para edição:

- **Clique em um dia vazio** para fechá-lo para novas reservas.
- **Clique em um dia bloqueado** para reabri-lo.

Os dias que já têm uma reserva não são alterados — eles mantêm o popup da reserva e não podem ser bloqueados dessa forma.

---

## Preços por período (Pro) {#period-prices}

Com o MHM Rentiva Pro 6.9.0, a tela de edição do veículo tem uma caixa **Preços por período**. Ela lista as temporadas e os períodos especiais do [calendário de preços](./pricing-calendar.md). Para cada um, escolha **Usar a regra geral**, um **Multiplicador diferente** ou um **Preço diário fixo** para este veículo e salve com **Atualizar**. Um preço fixo é usado sem o multiplicador de dia da semana, e o veículo precisa ter um preço diário próprio.

Exemplo: um veículo custa 1.950 por dia e tem um preço fixo de verão de 2.800. Cinco dias em julho custam 14.000. Consulte [Pro: dias mínimos e preços por período por veículo](./pricing-calendar.md#pro).

---

## Mover um veículo para a lixeira e restaurá-lo

Você pode mover um veículo para a Lixeira pela ação de linha, pela ação em massa ou pela tela de edição. Um veículo que ainda tem reservas futuras não é recusado: as reservas mantêm o veículo, mas os clientes não conseguem mais abrir a página do veículo. Por isso, quando você move um veículo assim para a lixeira, a lista de Veículos mostra um aviso com o número de reservas futuras, um link para cada reserva (as cinco primeiras e depois "e mais N") e um botão **Restaurar veículo**.

**Restaurar veículo** (e **Restaurar** na Lixeira) traz o veículo de volta com o status que ele tinha antes de ir para a lixeira, então um veículo publicado volta a ser publicado e sua página volta a abrir.

---

## Escopo administrativo do AssetManager

A partir da v4.22.0, `AssetManager::enqueue_admin_assets()` é executado apenas nas páginas administrativas do MHM Rentiva (protegido por `is_rentiva_admin_page()`). Na v4.22.1, os tipos de post `mhmrentiva_vehicle`, `mhmrentiva_booking` e `mhmrentiva_addon` também foram adicionados à proteção. Isso garante que as variáveis CSS (`css-variables.css`) sejam carregadas corretamente e que os cartões de KPI não fiquem quebrados.

---

### Resumo da seção
- Os veículos são armazenados como um **CPT** (Custom Post Type) e cada veículo tem seu próprio conjunto de campos meta.
- Ganhe agilidade operacional com a **Edição rápida**.
- Gerencie capacidades de traslado e multiplicadores de preço com o **módulo VIP**.
- **Datas bloqueadas** agora usa um payload JSON para a função "Aplicar a todos".

### Histórico de alterações
| Data | Versão | Observação |
| :--- | :--- | :--- |
| 27.12.2026 | 6.8.0 | Estado exibido ao lado do nome do veículo; rótulo e aviso de Exemplo. |
| 23.12.2026 | 6.7.0 / Pro 6.9.0 | Caixa **Preços por período** (Pro). |
| 02.12.2026 | 6.5.1 | A visualização de calendário lista os veículos pela retirada futura mais próxima. |
| 14.12.2026 | 6.6.0 | A caixa da galeria informa o limite real de 50 imagens. |
| 01.12.2026 | 6.5.0 | O calendário de Datas bloqueadas mostra dois meses no desktop; observações sobre as colunas da lista de veículos. |
| 18.11.2026 | 6.4.0 | Documentados os cartões e colunas da lista de veículos, o novo layout da tela de edição do veículo, a caixa Datas bloqueadas e o aviso da lixeira com Restaurar veículo. |
| 29.06.2026 | 4.61.0 | Documentados a coluna "Adicionado por" (fornecedor/operador) da lista de veículos e o bloqueio rápido de dias pelo Calendário mensal de reservas. |
| 23.04.2026 | 4.27.2 | Documentação sincronizada com a versão atual do plugin. |
| 28.03.2026 | 4.23.1 | Adicionada a seção de upload do documento de seguro do veículo. Seleção de cidade convertida para SelectWoo. |
| 27.03.2026 | 4.23.0 | Documentadas a correção do "Aplicar a todos" de Datas bloqueadas e a proteção administrativa do AssetManager. |
| 19.03.2026 | 4.21.2 | Detalhes do veículo, características, equipamentos e módulo VIP atualizados de acordo com a interface real. |
| 26.02.2026 | 4.21.0 | Versão inicial criada. |
