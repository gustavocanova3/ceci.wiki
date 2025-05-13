# Requisitos Funcionais e Não Funcionais (Parte 2: Wireframe Ceci)

Este documento detalha os requisitos funcionais e não funcionais inferidos a partir da análise do design Figma "Wireframe Ceci (cópia)" e da lista de funcionalidades e componentes identificados para esta parte do aplicativo.

## 1. Requisitos Funcionais (RF)

Os requisitos funcionais descrevem o que o sistema (aplicativo "Ceci") deve fazer.

### RF100: Gerenciamento de Eventos
*   **RF101: Criação de Evento**
    *   RF101.1: O sistema deve permitir que o usuário crie um novo evento fornecendo nome, data, horário, local e descrição.
    *   RF101.2: O sistema deve permitir que o usuário defina a visibilidade do evento (ex: Público, Privado, Somente Convidados).
    *   RF101.3: O sistema deve permitir que o usuário adicione colaboradores ao evento, buscando-os e selecionando-os.
    *   RF101.4: O sistema deve permitir que o usuário convide participantes para o evento, inserindo emails ou selecionando contatos, e personalizando uma mensagem de convite.
    *   RF101.5: O sistema deve confirmar a criação do evento e exibir um QR Code para acesso/compartilhamento do evento.
*   **RF102: Visualização de Eventos**
    *   RF102.1: O sistema deve exibir uma lista dos eventos criados pelo usuário ("Meus Eventos").
    *   RF102.2: O sistema deve exibir uma tela inicial indicando a ausência de eventos e um CTA para criar um novo, caso o usuário não possua eventos.
    *   RF102.3: O sistema deve permitir que o usuário visualize os detalhes completos de um evento selecionado (informações, QR Code, colaboradores, convidados).
*   **RF103: Edição de Evento**
    *   RF103.1: O sistema deve permitir que o usuário edite as informações básicas de um evento existente.
    *   RF103.2: O sistema deve permitir que o usuário altere a configuração de visibilidade de um evento existente.
    *   RF103.3: O sistema deve permitir que o usuário gerencie (adicione/remova) colaboradores de um evento existente.
    *   RF103.4: O sistema deve permitir que o usuário gerencie (adicione/remova/veja status) convidados de um evento existente.
*   **RF104: Exclusão de Evento**
    *   RF104.1: O sistema deve permitir que o usuário exclua um evento existente (requer confirmação).
*   **RF105: Compartilhamento de Evento**
    *   RF105.1: O sistema deve fornecer mecanismos para compartilhar um evento (ex: via QR Code, link direto).
*   **RF106: Estatísticas do Evento**
    *   RF106.1: O sistema deve exibir estatísticas relevantes sobre um evento (ex: número de visualizações, participantes, engajamento com fotos).
    *   RF106.2: O sistema deve apresentar as estatísticas de forma visual, utilizando gráficos.

### RF200: Gerenciamento de Álbuns de Fotos
*   **RF201: Criação de Álbum**
    *   RF201.1: O sistema deve permitir que o usuário crie um novo álbum de fotos, definindo nome e descrição.
    *   RF201.2: O sistema deve permitir que o usuário associe um novo álbum a um evento existente ou o crie como um álbum independente.
*   **RF202: Visualização de Álbuns**
    *   RF202.1: O sistema deve permitir que o usuário visualize os álbuns associados a um evento específico.
    *   RF202.2: O sistema deve permitir que o usuário visualize uma lista geral de todos os seus álbuns.
*   **RF203: Edição de Álbum**
    *   RF203.1: O sistema deve permitir que o usuário edite as informações de um álbum existente (nome, descrição).
*   **RF204: Exclusão de Álbum**
    *   RF204.1: O sistema deve permitir que o usuário exclua um álbum existente (requer confirmação; o que acontece com as fotos deve ser definido - ex: são excluídas ou desassociadas).

### RF300: Gerenciamento de Fotos
*   **RF301: Upload de Fotos**
    *   RF301.1: O sistema deve permitir que o usuário faça upload de múltiplas fotos simultaneamente.
    *   RF301.2: O sistema deve permitir que o usuário selecione o evento e/ou álbum de destino para as fotos enviadas.
    *   RF301.3: O sistema deve exibir o progresso do upload das fotos.
*   **RF302: Visualização de Fotos**
    *   RF302.1: O sistema deve exibir uma galeria de fotos (miniaturas) dentro de um álbum ou evento.
    *   RF302.2: O sistema deve permitir que o usuário visualize uma foto individual em tamanho maior.
    *   RF302.3: O sistema deve exibir informações associadas a uma foto (ex: data de upload, quem enviou).
*   **RF303: Interação com Fotos**
    *   RF303.1: O sistema deve permitir que o usuário baixe uma foto.
    *   RF303.2: O sistema deve permitir que o usuário compartilhe uma foto individual.
    *   RF303.3: O sistema deve permitir que o usuário exclua uma foto (requer confirmação).
    *   RF303.4: O sistema deve permitir que o usuário adicione/remova uma foto de uma lista de "favoritos" (se aplicável).
    *   RF303.5: O sistema deve permitir que usuários comentem em fotos (se esta funcionalidade for implementada).
*   **RF304: Gerenciamento em Lote de Fotos**
    *   RF304.1: O sistema deve permitir que o usuário selecione múltiplos eventos para aplicar ações em lote relacionadas a fotos (ex: adicionar um conjunto de fotos a vários eventos selecionados).

### RF400: Gerenciamento de Usuário e Assinatura
*   **RF401: Autenticação de Usuário**
    *   RF401.1: O sistema deve permitir que usuários se autentiquem para acessar o aplicativo (Login).
    *   RF401.2: O sistema deve permitir que novos usuários se registrem (Cadastro - pode reutilizar ou adaptar RF005 da Parte 1, se o sistema for integrado).
*   **RF402: Gerenciamento de Perfil**
    *   RF402.1: O sistema deve permitir que o usuário visualize e edite suas informações de perfil (implícito).
*   **RF403: Assinatura Premium**
    *   RF403.1: O sistema deve permitir que o usuário assine um plano premium ("Ceci Premium").
    *   RF403.2: O sistema deve processar o pagamento da assinatura (detalhes do fluxo de pagamento não estão no wireframe, mas são implícitos).
    *   RF403.3: O sistema deve confirmar a assinatura bem-sucedida.
    *   RF403.4: O sistema deve desbloquear funcionalidades premium para usuários assinantes.

## 2. Requisitos Não Funcionais (RNF)

Os requisitos não funcionais descrevem como o sistema deve ser, definindo qualidades e restrições. Muitos RNFs da Parte 1 são aplicáveis aqui também, com adições/especificações.

### RNF101: Usabilidade (Adaptado de RNF001)
*   RNF101.1: A interface do usuário deve ser intuitiva e fácil de usar, seguindo os layouts e componentes definidos nos wireframes "Ceci".
*   RNF101.2: A navegação entre as seções de gerenciamento de eventos, álbuns e fotos deve ser clara e eficiente.
*   RNF101.3: Os fluxos de criação (evento, álbum) devem ser guiados passo a passo (conforme wireframes com "Próximo"/"Voltar").
*   RNF101.4: O sistema deve fornecer feedback claro para ações do usuário (ex: confirmação de criação, upload em progresso, erros).
*   RNF101.5: O sistema deve ser responsivo, adaptando-se a diferentes tamanhos de tela (desktop, tablet, mobile).

### RNF102: Desempenho (Adaptado de RNF002)
*   RNF102.1: O carregamento de listas de eventos, álbuns e galerias de fotos deve ser rápido, mesmo com grande quantidade de dados (implementar paginação ou carregamento sob demanda, se necessário).
*   RNF102.2: O upload de múltiplas fotos deve ser eficiente e não bloquear a interface do usuário.
*   RNF102.3: A exibição de estatísticas e gráficos deve ser performática.

### RNF103: Segurança (Adaptado de RNF003)
*   RNF103.1: As informações de pagamento para assinaturas premium devem ser processadas de forma segura, em conformidade com os padrões PCI DSS (se aplicável, ou via gateway seguro).
*   RNF103.2: O controle de acesso baseado em visibilidade de evento (público, privado) e papéis (colaboradores) deve ser rigorosamente implementado.
*   RNF103.3: As fotos dos usuários devem ser protegidas contra acesso não autorizado.

### RNF104: Confiabilidade
*   RNF104.1: O sistema deve garantir a integridade dos dados do usuário, especialmente fotos e informações de eventos.
*   RNF104.2: O sistema deve ter mecanismos de backup para os dados dos usuários (fotos, eventos).

### RNF105: Escalabilidade
*   RNF105.1: O sistema deve ser capaz de lidar com um número crescente de usuários, eventos e fotos sem degradação significativa de desempenho.

### RNF106: Compatibilidade (Adaptado de RNF004)
*   RNF106.1: O sistema deve ser compatível com as versões mais recentes dos principais navegadores web.

### RNF107: Manutenibilidade (Adaptado de RNF005)
*   RNF107.1: O código-fonte deve ser bem organizado, modular e documentado.

### RNF108: Acessibilidade (Adaptado de RNF006)
*   RNF108.1: O sistema deve seguir princípios básicos de acessibilidade web (WCAG).

Esta lista de requisitos servirá como base para o desenvolvimento e para a criação dos casos de uso específicos para o aplicativo "Ceci".
