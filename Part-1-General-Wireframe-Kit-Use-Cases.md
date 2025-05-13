# Casos de Uso

Este documento descreve os casos de uso para as principais funcionalidades identificadas a partir da análise do design Figma ("Wireframing in Figma"), funcionalidades e requisitos previamente documentados. Os atores principais são "Usuário" (representando um visitante geral ou cliente potencial) e "Sistema" (representando a aplicação web ou website).

## 1. Casos de Uso Principais

### CU001: Navegar pelo Site/Aplicativo
*   **Ator Principal:** Usuário
*   **Pré-condições:** O usuário está acessando qualquer página do site/aplicativo que contenha elementos de navegação.
*   **Fluxo Principal:**
    1.  O Usuário visualiza o menu de navegação principal (cabeçalho) ou os links no rodapé.
    2.  O Usuário clica em um link de menu desejado (ex: "Sobre Nós", "Serviços", "Contato") ou em um link no rodapé.
    3.  O Sistema carrega e exibe a página correspondente ao link clicado.
*   **Fluxos Alternativos:**
    *   **CU001.A1: Navegar para a Página Inicial via Logo:**
        1.  O Usuário clica no logo da aplicação no cabeçalho.
        2.  O Sistema carrega e exibe a página inicial.
*   **Pós-condições:** O usuário é direcionado para a página solicitada.
*   **Requisitos Relacionados:** RF001.1, RF001.2, RF001.3, RF001.4, RNF001.1, RNF001.2, RNF002.1

### CU002: Visualizar Conteúdo da Página
*   **Ator Principal:** Usuário
*   **Pré-condições:** O usuário navegou para uma página específica do site/aplicativo.
*   **Fluxo Principal:**
    1.  O Sistema exibe o conteúdo da página, incluindo textos, imagens, seções de destaque (Hero), layouts de corpo, e outros elementos visuais conforme o design.
    2.  O Usuário visualiza o conteúdo apresentado.
*   **Fluxos Alternativos:**
    *   **CU002.A1: Visualizar Depoimentos:**
        1.  Se a página contém uma seção de depoimentos, o Sistema exibe os depoimentos.
        2.  O Usuário visualiza os depoimentos.
        3.  (Se houver carrossel/slider) O Usuário interage com os controles do carrossel para ver outros depoimentos.
        4.  (Se houver carrossel/slider) O Sistema exibe o depoimento seguinte/anterior.
*   **Pós-condições:** O usuário consumiu a informação apresentada na página.
*   **Requisitos Relacionados:** RF002.1, RF002.2, RF002.3, RF002.4, RF002.5, RF002.6, RNF001.5, RNF001.6, RNF002.1, RNF002.3

### CU003: Realizar Cadastro de Novo Usuário
*   **Ator Principal:** Usuário (não autenticado)
*   **Pré-condições:** O usuário está em uma página que oferece a opção de cadastro (ex: clicou em "Cadastre-se" na navegação ou em uma seção de CTA).
*   **Fluxo Principal:**
    1.  O Usuário acessa o formulário de cadastro.
    2.  O Sistema exibe os campos do formulário de cadastro (ex: Nome, Email, Senha, Confirmação de Senha).
    3.  O Usuário preenche os campos do formulário com seus dados.
    4.  O Usuário clica no botão de submissão (ex: "Criar Conta", "Cadastrar").
    5.  O Sistema valida os dados inseridos (conforme RF005.2).
    6.  O Sistema cria uma nova conta de usuário.
    7.  O Sistema exibe uma mensagem de sucesso e, opcionalmente, redireciona o usuário para uma página de boas-vindas ou para a área logada.
*   **Fluxos Alternativos:**
    *   **CU003.A1: Erro de Validação no Formulário:**
        1.  No passo 5 do Fluxo Principal, o Sistema detecta um erro de validação (ex: email inválido, senha não confere, campo obrigatório não preenchido).
        2.  O Sistema exibe mensagens de erro claras e específicas próximas aos campos problemáticos.
        3.  O Usuário corrige os dados e tenta submeter o formulário novamente (retorna ao passo 3 do Fluxo Principal).
    *   **CU003.A2: Acessar Termos e Política de Privacidade:**
        1.  Durante o preenchimento do formulário, o Usuário clica no link para "Termos de Serviço" ou "Política de Privacidade".
        2.  O Sistema exibe os Termos de Serviço ou a Política de Privacidade em uma nova aba/janela ou modal.
*   **Pós-condições:** Uma nova conta de usuário é criada no sistema, ou o usuário é informado sobre os erros de validação.
*   **Requisitos Relacionados:** RF005.1, RF005.2, RF005.3, RF005.4, RNF001.1, RNF001.3, RNF001.4, RNF002.2, RNF003.1, RNF003.2

### CU004: Interagir com Chamadas para Ação (CTAs)
*   **Ator Principal:** Usuário
*   **Pré-condições:** O usuário está visualizando uma página que contém um botão de Chamada para Ação (ex: "Saiba Mais", "Ver Produto", "Comece Agora").
*   **Fluxo Principal:**
    1.  O Usuário identifica um botão de CTA relevante.
    2.  O Usuário clica no botão de CTA.
    3.  O Sistema executa a ação associada ao CTA (ex: navega para outra página, abre um modal com mais informações, inicia um processo de compra/contato).
*   **Pós-condições:** A ação correspondente ao CTA é iniciada ou concluída.
*   **Requisitos Relacionados:** RF003.1, RNF001.3, RNF001.4, RNF002.2

### CU005: Realizar Busca (Opcional)
*   **Ator Principal:** Usuário
*   **Pré-condições:** O sistema possui uma funcionalidade de busca implementada e o usuário deseja encontrar informações específicas.
*   **Fluxo Principal:**
    1.  O Usuário localiza o campo de busca (geralmente no cabeçalho).
    2.  O Usuário insere um ou mais termos de busca no campo.
    3.  O Usuário aciona a busca (ex: clicando em um botão "Buscar" ou pressionando Enter).
    4.  O Sistema processa a consulta.
    5.  O Sistema exibe uma página de resultados com os itens correspondentes aos termos buscados.
*   **Fluxos Alternativos:**
    *   **CU005.A1: Nenhum Resultado Encontrado:**
        1.  No passo 5 do Fluxo Principal, o Sistema não encontra resultados para os termos buscados.
        2.  O Sistema exibe uma mensagem informando que nenhum resultado foi encontrado e, opcionalmente, sugere termos alternativos ou dicas de busca.
*   **Pós-condições:** O usuário visualiza os resultados da busca ou uma mensagem indicando que não há resultados.
*   **Requisitos Relacionados:** RF004.1, RF004.2, RNF001.1, RNF002.1, RNF002.2

### CU006: Inscrever-se na Newsletter (Opcional)
*   **Ator Principal:** Usuário
*   **Pré-condições:** O sistema possui um formulário de inscrição para newsletter (ex: no rodapé) e o usuário deseja receber atualizações.
*   **Fluxo Principal:**
    1.  O Usuário localiza o campo de inscrição da newsletter.
    2.  O Usuário insere seu endereço de e-mail no campo fornecido.
    3.  O Usuário clica no botão de submissão (ex: "Inscrever-se", "Enviar").
    4.  O Sistema valida o formato do e-mail.
    5.  O Sistema registra o e-mail do usuário na lista de newsletter.
    6.  O Sistema exibe uma mensagem de confirmação da inscrição.
*   **Fluxos Alternativos:**
    *   **CU006.A1: Email Inválido:**
        1.  No passo 4 do Fluxo Principal, o Sistema detecta que o e-mail fornecido é inválido.
        2.  O Sistema exibe uma mensagem de erro solicitando um e-mail válido.
        3.  O Usuário corrige o e-mail e tenta submeter novamente (retorna ao passo 2 do Fluxo Principal).
*   **Pós-condições:** O e-mail do usuário é adicionado à lista de newsletter, ou o usuário é informado sobre o erro de validação.
*   **Requisitos Relacionados:** RF006.1, RF006.2, RNF001.1, RNF002.2

Estes casos de uso cobrem as interações fundamentais inferidas do kit de wireframing. Para um aplicativo específico, casos de uso mais detalhados e específicos seriam desenvolvidos.
