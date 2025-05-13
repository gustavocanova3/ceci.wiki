# Casos de Uso (Parte 3: Protótipo Wireframe Ceci)

Este documento descreve os casos de uso para as funcionalidades da interface principal/dashboard do aplicativo "Ceci", conforme demonstrado no protótipo interativo (node-id=181-1484) e baseado nos documentos de funcionalidades e requisitos (Parte 3). O ator principal é "Usuário" e "Sistema" (aplicativo Ceci).

## 1. Casos de Uso da Navegação Principal e Dashboard

### CU501: Navegar para Seção Principal via Aba
*   **Ator Principal:** Usuário
*   **Pré-condições:** O usuário está autenticado e visualizando a interface principal/dashboard do aplicativo Ceci.
*   **Fluxo Principal:**
    1.  O Usuário visualiza a barra de abas principal (Fotos, Meus eventos, Compartilhados comigo, Coleções, Curtidas, Estatísticas).
    2.  O Usuário clica em uma das abas desejadas (ex: "Meus eventos").
    3.  O Sistema atualiza a área de conteúdo principal para exibir as informações e funcionalidades correspondentes à aba selecionada (ex: lista de eventos do usuário).
    4.  O Sistema destaca visualmente a aba ativa.
    5.  O Sistema atualiza o contador numérico na aba (se aplicável) para refletir o número de itens na seção.
*   **Pós-condições:** O usuário visualiza o conteúdo da seção principal selecionada.
*   **Requisitos Relacionados:** RF501.1, RF501.2, RF501.3, RF501.4, RF501.5, RF501.6, RNF201.1, RNF201.2, RNF201.3, RNF202.1.

### CU502: Realizar Busca Global de Eventos e Álbuns
*   **Ator Principal:** Usuário
*   **Pré-condições:** O usuário está autenticado e visualizando a interface principal/dashboard.
*   **Fluxo Principal:**
    1.  O Usuário localiza a barra de busca "Pesquisar em eventos e álbuns".
    2.  O Usuário digita os termos de busca no campo de texto.
    3.  O Usuário clica no ícone de lupa ou pressiona Enter.
    4.  O Sistema processa a consulta de busca nos eventos e álbuns do usuário.
    5.  O Sistema exibe uma lista de resultados correspondentes aos termos pesquisados, ou uma mensagem se nenhum resultado for encontrado.
*   **Fluxos Alternativos:**
    *   **CU502.A1: Nenhum resultado encontrado:** O Sistema informa ao usuário que a busca não retornou resultados.
*   **Pós-condições:** O usuário visualiza os resultados da busca ou uma notificação de ausência de resultados.
*   **Requisitos Relacionados:** RF502.1, RF502.2, RF502.3, RNF201.4, RNF202.2.

### CU503: Acessar Criação Rápida de Evento
*   **Ator Principal:** Usuário
*   **Pré-condições:** O usuário está autenticado e visualizando a interface principal/dashboard.
*   **Fluxo Principal:**
    1.  O Usuário clica no botão "Criar evento" localizado na barra de ações principal (cabeçalho).
    2.  O Sistema redireciona o usuário para o início do fluxo de criação de evento (conforme detalhado em CU101 na Parte 2).
*   **Pós-condições:** O usuário é direcionado para a primeira etapa do formulário de criação de evento.
*   **Requisitos Relacionados:** RF503.1.

## 2. Casos de Uso de Gerenciamento Contextual de Evento

(Assumindo que um evento, como "Sunset Abril 4", foi selecionado e está em foco no dashboard)

### CU601: Navegar para Seção de Detalhes do Evento em Foco via Aba
*   **Ator Principal:** Usuário
*   **Pré-condições:** O usuário está autenticado, visualizando o dashboard, e um evento específico está em foco (ex: "Sunset Abril 4").
*   **Fluxo Principal:**
    1.  O Usuário visualiza o nome do evento em foco e a barra de abas secundárias do evento (Informações, Visibilidade, Colaboradores, Convidados, Estatísticas).
    2.  O Usuário clica em uma das abas secundárias desejadas (ex: "Colaboradores").
    3.  O Sistema atualiza a área de conteúdo para exibir as informações e funcionalidades correspondentes à aba do evento selecionada (ex: lista de colaboradores do evento "Sunset Abril 4" e opções para gerenciá-los).
    4.  O Sistema destaca visualmente a aba do evento ativa.
*   **Pós-condições:** O usuário visualiza e pode interagir com a seção de detalhes do evento em foco selecionada.
*   **Requisitos Relacionados:** RF601.1, RF602.1, RF602.2, RF602.3, RF602.4, RF602.5, RNF201.1, RNF201.2.

### CU602: Acessar Ações Contextuais do Evento em Foco
*   **Ator Principal:** Usuário
*   **Pré-condições:** O usuário está autenticado, visualizando o dashboard, e um evento específico está em foco.
*   **Fluxo Principal (Exemplo: Enviar Fotos):**
    1.  O Usuário clica no botão "Enviar fotos" na barra de ações contextuais.
    2.  O Sistema inicia o fluxo de upload de fotos, pré-selecionando o evento em foco como destino (conforme detalhado em CU202 na Parte 2).
*   **Fluxo Principal (Exemplo: Mais Opções):**
    1.  O Usuário clica no ícone de mais opções (três pontos verticais).
    2.  O Sistema exibe um menu dropdown com ações adicionais para o evento em foco (ex: Editar Evento, Excluir Evento, Compartilhar Evento).
    3.  O Usuário seleciona uma ação do menu.
    4.  O Sistema inicia o fluxo correspondente à ação selecionada.
*   **Fluxo Principal (Exemplo: Criar Álbum Pessoal Contextual):**
    1.  O Usuário clica no botão "Criar álbum pessoal".
    2.  O Sistema inicia o fluxo de criação de álbum (conforme detalhado em CU201 na Parte 2), possivelmente com o evento em foco como sugestão de associação.
*   **Pós-condições:** A ação contextual selecionada pelo usuário é iniciada.
*   **Requisitos Relacionados:** RF603.1, RF603.2, RF603.3, RF603.4.

(Os casos de uso detalhados na Parte 2 para criação de evento, edição de evento, criação de álbum, upload de fotos, gerenciamento de visibilidade, colaboradores, convidados e estatísticas são os fluxos completos que são acessados a partir dos pontos de entrada descritos nestes casos de uso da Parte 3.)

Estes casos de uso focam nas interações com a interface principal/dashboard do protótipo, servindo como pontos de entrada para os fluxos mais detalhados já documentados.
