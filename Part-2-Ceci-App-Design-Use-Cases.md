# Casos de Uso (Parte 2: Wireframe Ceci)

Este documento descreve os casos de uso para as principais funcionalidades do aplicativo "Ceci", identificadas a partir da análise do design Figma "Wireframe Ceci (cópia)" e dos documentos de funcionalidades e requisitos previamente elaborados. O ator principal é "Usuário" (representando o usuário do aplicativo Ceci) e "Sistema" (representando o aplicativo Ceci).

## 1. Casos de Uso de Gerenciamento de Eventos

### CU101: Criar Novo Evento
*   **Ator Principal:** Usuário
*   **Pré-condições:** O usuário está autenticado no sistema.
*   **Fluxo Principal:**
    1.  O Usuário seleciona a opção "Criar novo evento" (na página inicial ou menu).
    2.  O Sistema apresenta o formulário de "Criar evento - Informações".
    3.  O Usuário preenche o nome, data, horário, local e descrição do evento e clica em "Próximo".
    4.  O Sistema apresenta o formulário de "Criar evento - Visibilidade".
    5.  O Usuário seleciona a opção de visibilidade desejada (Público, Privado, Somente convidados) e clica em "Próximo".
    6.  O Sistema apresenta o formulário de "Criar evento - Colaboradores".
    7.  O Usuário busca e adiciona os colaboradores desejados e clica em "Próximo".
    8.  O Sistema apresenta o formulário de "Criar evento - Convite".
    9.  O Usuário adiciona emails/contatos dos convidados, personaliza a mensagem (opcional) e clica em "Criar Evento".
    10. O Sistema valida os dados, cria o evento.
    11. O Sistema exibe a tela "Evento Criado" com uma mensagem de sucesso e o QR Code do evento.
*   **Fluxos Alternativos:**
    *   **CU101.A1: Cancelar Criação de Evento:** Em qualquer etapa do formulário de criação (Informações, Visibilidade, Colaboradores, Convite), o Usuário clica em "Cancelar". O Sistema descarta as informações e retorna à tela anterior (ex: Meus Eventos).
    *   **CU101.A2: Voltar Etapa na Criação:** Em qualquer etapa do formulário após a primeira (Visibilidade, Colaboradores, Convite), o Usuário clica em "Voltar". O Sistema retorna à etapa anterior do formulário, mantendo os dados já inseridos.
    *   **CU101.A3: Erro de Validação:** Se houver erro na validação dos dados em qualquer etapa, o Sistema exibe uma mensagem de erro específica e permite ao Usuário corrigir.
*   **Pós-condições:** Um novo evento é criado e armazenado no sistema. O usuário pode visualizar o evento criado.
*   **Requisitos Relacionados:** RF101.1, RF101.2, RF101.3, RF101.4, RF101.5, RNF101.1, RNF101.3, RNF101.4.

### CU102: Editar Evento Existente
*   **Ator Principal:** Usuário (proprietário do evento ou colaborador com permissão)
*   **Pré-condições:** O usuário está autenticado e visualizando a lista de "Meus Eventos" ou os detalhes de um evento específico.
*   **Fluxo Principal:**
    1.  O Usuário seleciona a opção para editar um evento (ex: botão "Editar informações" na tela de detalhes do evento, ou um ícone de edição na lista de eventos).
    2.  O Sistema exibe o formulário de edição do evento, preenchido com os dados atuais (Informações, Visibilidade, Colaboradores, Convidados - possivelmente em abas ou seções separadas).
    3.  O Usuário modifica os campos desejados.
    4.  O Usuário salva as alterações (ex: clicando em "Salvar").
    5.  O Sistema valida os dados e atualiza as informações do evento.
    6.  O Sistema exibe uma mensagem de confirmação.
*   **Fluxos Alternativos:**
    *   **CU102.A1: Cancelar Edição:** O Usuário clica em "Cancelar" durante a edição. O Sistema descarta as alterações não salvas e retorna à tela anterior.
*   **Pós-condições:** As informações do evento são atualizadas no sistema.
*   **Requisitos Relacionados:** RF103.1, RF103.2, RF103.3, RF103.4, RNF101.1.

### CU103: Visualizar Estatísticas do Evento
*   **Ator Principal:** Usuário (proprietário do evento ou colaborador com permissão)
*   **Pré-condições:** O usuário está autenticado e visualizando os detalhes de um evento específico.
*   **Fluxo Principal:**
    1.  O Usuário seleciona a opção/aba "Estatísticas" do evento.
    2.  O Sistema coleta e processa os dados de estatísticas do evento.
    3.  O Sistema exibe as estatísticas (ex: número de visualizações, participantes, engajamento) e os gráficos correspondentes.
*   **Pós-condições:** O usuário visualiza as métricas de desempenho do evento.
*   **Requisitos Relacionados:** RF106.1, RF106.2, RNF102.3.

## 2. Casos de Uso de Gerenciamento de Álbuns e Fotos

### CU201: Criar Novo Álbum de Fotos
*   **Ator Principal:** Usuário
*   **Pré-condições:** O usuário está autenticado. Pode estar na tela de "Álbuns do evento" ou em uma seção geral de álbuns.
*   **Fluxo Principal:**
    1.  O Usuário seleciona a opção "Criar novo álbum".
    2.  O Sistema exibe o formulário para criação de álbum.
    3.  O Usuário insere o nome do álbum e uma descrição (opcional).
    4.  O Usuário escolhe se deseja associar o álbum a um evento existente ou criá-lo como independente.
    5.  O Usuário clica em "Criar Álbum".
    6.  O Sistema valida os dados e cria o novo álbum.
    7.  O Sistema exibe uma mensagem de confirmação e, opcionalmente, redireciona para o álbum recém-criado.
*   **Fluxos Alternativos:**
    *   **CU201.A1: Cancelar Criação de Álbum:** O Usuário clica em "Cancelar". O Sistema descarta as informações e retorna à tela anterior.
*   **Pós-condições:** Um novo álbum de fotos é criado no sistema.
*   **Requisitos Relacionados:** RF201.1, RF201.2, RNF101.1.

### CU202: Enviar Fotos para um Evento/Álbum
*   **Ator Principal:** Usuário (ou convidado com permissão, dependendo das regras do evento)
*   **Pré-condições:** O usuário está autenticado e acessou a funcionalidade de "Enviar Fotos". Um evento/álbum de destino está selecionado ou será selecionado.
*   **Fluxo Principal:**
    1.  O Usuário seleciona a opção "Enviar Fotos" ou "Adicionar fotos".
    2.  O Sistema exibe a interface de upload.
    3.  O Usuário seleciona as fotos do seu dispositivo.
    4.  (Opcional) O Usuário seleciona o evento e/ou álbum de destino, se ainda não definido.
    5.  O Usuário clica em "Iniciar upload" ou similar.
    6.  O Sistema realiza o upload das fotos e exibe o progresso.
    7.  Após a conclusão, o Sistema exibe uma mensagem de sucesso e as fotos ficam disponíveis no evento/álbum.
*   **Fluxos Alternativos:**
    *   **CU202.A1: Erro no Upload:** Se ocorrer um erro durante o upload de uma ou mais fotos (ex: falha de conexão, formato inválido), o Sistema informa o usuário sobre o erro e quais fotos não foram enviadas.
*   **Pós-condições:** As fotos selecionadas são enviadas e armazenadas no sistema, associadas ao evento/álbum de destino.
*   **Requisitos Relacionados:** RF301.1, RF301.2, RF301.3, RNF101.4, RNF102.2.

### CU203: Visualizar e Interagir com Fotos
*   **Ator Principal:** Usuário
*   **Pré-condições:** O usuário está autenticado e navegou para uma galeria de fotos (de um evento ou álbum) ou para uma foto individual.
*   **Fluxo Principal (Visualizar Galeria):**
    1.  O Sistema exibe as fotos como miniaturas em uma grade.
    2.  O Usuário pode rolar para ver mais fotos.
    3.  O Usuário clica em uma miniatura para ver a foto individualmente.
*   **Fluxo Principal (Visualizar Foto Individual):**
    1.  O Sistema exibe a foto em tamanho maior e suas informações (data, uploader).
    2.  O Usuário pode selecionar opções como "Baixar", "Compartilhar", "Excluir" (se tiver permissão).
    3.  O Sistema executa a ação selecionada.
*   **Pós-condições:** O usuário visualiza as fotos e pode realizar ações sobre elas.
*   **Requisitos Relacionados:** RF302.1, RF302.2, RF302.3, RF303.1, RF303.2, RF303.3.

## 3. Caso de Uso de Assinatura

### CU301: Realizar Assinatura Premium
*   **Ator Principal:** Usuário
*   **Pré-condições:** O usuário está autenticado e deseja acessar funcionalidades premium.
*   **Fluxo Principal:**
    1.  O Usuário navega para a seção de assinatura ou é apresentado a uma oferta premium.
    2.  O Usuário seleciona o plano premium desejado (detalhes do plano não estão no wireframe).
    3.  O Sistema redireciona para um formulário de pagamento seguro (ou integra um gateway).
    4.  O Usuário preenche as informações de pagamento e confirma a transação.
    5.  O Sistema processa o pagamento.
    6.  Se o pagamento for bem-sucedido, o Sistema atualiza o status da conta do usuário para premium.
    7.  O Sistema exibe a tela "Assinatura Sucesso" com a mensagem "ASSINATURA REALIZADA COM SUCESSO" e o logo "Ceci Premium".
    8.  O Usuário clica em "Começar a usar" para acessar as funcionalidades premium ou retornar ao aplicativo.
*   **Fluxos Alternativos:**
    *   **CU301.A1: Falha no Pagamento:** No passo 5, o pagamento falha. O Sistema informa o usuário sobre a falha e permite tentar novamente ou usar outro método de pagamento.
*   **Pós-condições:** A conta do usuário é atualizada para premium, e ele tem acesso a funcionalidades pagas. Ou, o usuário é informado sobre a falha no pagamento.
*   **Requisitos Relacionados:** RF403.1, RF403.2, RF403.3, RF403.4, RNF103.1.

Estes casos de uso cobrem as interações fundamentais para o aplicativo "Ceci" conforme os wireframes fornecidos.
