🔹 Estória 1: Criação do código de convite (resolvido no backend)      
🟩 Especificação do Cenário do RNF

Id. cenário: RNF-01

Título do cenário: Confirmação da entrega de código de convite ao frontend

Requisito funcional associado: Geração de código de convite

Atributo de qualidade: Disponibilidade

Componente do cenário:

Fonte do estímulo: Usuário autenticado

Estímulo: Requisição para geração de código de convite

Artefato: API de backend para geração de código

Ambiente de operação: Ambiente web com conexão ativa entre frontend e backend

Resposta: O código gerado deve estar disponível via API para o frontend

Medida da resposta: O código deve estar acessível no frontend em até 2 segundos após a requisição    

🟦 Registro da Tática Arquitetural    

Id. Cenários associados: RNF-01

Possíveis táticas: Monitoramento da disponibilidade da API, confirmação de entrega, fila de mensagens

Tática selecionada: Confirmação de entrega via API (resposta HTTP com payload verificado)

Justificativa da tática: Garante que o frontend receba a resposta correta em tempo hábil

Como a tática será implementada?: Verificação de status HTTP 200 e conferência do payload no frontend



🔹 Estória 2: Exibição de valor total e divisão na lista de despesas      
🟩 Especificação do Cenário do RNF       

Id. cenário: RNF-02

Título do cenário: Correção na exibição de valores na lista de despesas

Requisito funcional associado: Visualização de despesas

Atributo de qualidade: Usabilidade

Componente do cenário:

Fonte do estímulo: Usuário autenticado visualizando lista de despesas

Estímulo: Abertura da tela de despesas

Artefato: Componente de frontend e API de cálculo de despesas

Ambiente de operação: Navegador web padrão, conexão com backend ativa

Resposta: O valor total e o valor dividido devem ser exibidos corretamente

Medida da resposta: Os valores devem carregar e aparecer em até 1 segundo com exatidão de 100%

🟦 Registro da Tática Arquitetural

Id. Cenários associados: RNF-02

Possíveis táticas: Validação de dados no frontend, feedback visual, separação de cálculos no backend

Tática selecionada: Validação e pré-processamento de dados no backend

Justificativa da tática: Reduz erros de exibição e melhora tempo de resposta

Como a tática será implementada?: Backend envia valores já processados via API e frontend apenas exibe



🔹 Estória 3: Botão “Fechar rateio” criado no frontend, mas ainda não funcional
🟩 Especificação do Cenário do RNF

Id. cenário: RNF-03

Título do cenário: Implementação do fechamento de rateio com controle de consistência

Requisito funcional associado: Fechar rateio

Atributo de qualidade: Confiabilidade

Componente do cenário:

Fonte do estímulo: Usuário autenticado clicando no botão “Fechar rateio”

Estímulo: Solicitação de fechamento de rateio

Artefato: Módulo de backend responsável por registrar o fechamento

Ambiente de operação: Sistema em estado estável, com cálculos de rateio já realizados

Resposta: Fechamento de rateio registrado sem inconsistências

Medida da resposta: Registro persistente e verificado em banco de dados; confirmação ao usuário em até 2 segundos

🟦 Registro da Tática Arquitetural

Id. Cenários associados: RNF-03

Possíveis táticas: Transações atômicas, logs de auditoria, verificação dupla

Tática selecionada: Transação atômica com rollback automático em erro

Justificativa da tática: Evita que o sistema registre rateios parcialmente fechados

Como a tática será implementada?: Backend usará transação de banco de dados para garantir fechamento completo ou nenhum



🔹 Estória 4: Divisão manual ainda não permite divisão personalizada por valor
🟩 Especificação do Cenário do RNF

Id. cenário: RNF-04

Título do cenário: Divisão manual com valores personalizados por usuário

Requisito funcional associado: Divisão de despesas manual

Atributo de qualidade: Usabilidade

Componente do cenário:

Fonte do estímulo: Usuário autenticado utilizando divisão manual

Estímulo: Seleção de usuários e inserção de valores diferentes por pessoa

Artefato: Módulo de frontend e backend de rateio manual

Ambiente de operação: Sistema com lista de usuários carregada e gasto selecionado

Resposta: O sistema deve permitir a inserção de valores distintos para cada usuário e calcular a soma corretamente

Medida da resposta: A soma dos valores inseridos deve ser igual ao valor total do gasto com margem de erro zero e validação visual imediata (em até 1 segundo)

🟦 Registro da Tática Arquitetural

Id. Cenários associados: RNF-04

Possíveis táticas: Validação local no frontend, feedback visual imediato, verificação no backend

Tática selecionada: Validação local com feedback visual em tempo real

Justificativa da tática: Facilita o ajuste dinâmico pelo usuário e previne erros antes da submissão

Como a tática será implementada?: Frontend calcula a soma em tempo real conforme valores são digitados e exibe alerta se não fechar o total; backend valida novamente antes de salvar



🔹 Estória 5: Anonimização de dados dos usuários
🟩 Especificação do Cenário do RNF

Id. cenário: RNF-05

Título do cenário: Anonimização de dados sensíveis dos usuários

Requisito funcional associado: Cadastro e exibição de informações de usuários

Atributo de qualidade: Segurança

Componente do cenário:

Fonte do estímulo: Requisição de exibição ou exportação de dados

Estímulo: Acesso a informações de usuários por outros participantes

Artefato: API e banco de dados contendo dados sensíveis

Ambiente de operação: Ambiente em que usuários compartilham gastos ou exportam dados

Resposta: O sistema deve ocultar ou anonimizar nome e e-mail de usuários não pertencentes ao grupo visualizado

Medida da resposta: Nenhuma informação pessoal identificável deve ser exibida para terceiros em 100% dos casos

🟦 Registro da Tática Arquitetural

Id. Cenários associados: RNF-05

Possíveis táticas: Substituição de dados por pseudônimos, ocultação condicional, mascaramento de dados

Tática selecionada: Pseudonimização de dados via backend

Justificativa da tática: Garante que apenas usuários autorizados visualizem dados reais

Como a tática será implementada?: Backend retorna nomes como “Usuário X” e e-mails truncados (“***@dominio.com”) caso o usuário visualizador não pertença ao grupo da despesa



🔹 Estória 6: Garantia de privacidade nas despesas dos usuários
🟩 Especificação do Cenário do RNF

Id. cenário: RNF-06

Título do cenário: Restrições de acesso à visualização de despesas

Requisito funcional associado: Visualização de despesas

Atributo de qualidade: Privacidade

Componente do cenário:

Fonte do estímulo: Usuário tentando acessar despesa alheia

Estímulo: Tentativa de abertura de detalhes de despesa sem permissão

Artefato: Backend e camada de autorização do frontend

Ambiente de operação: Usuário autenticado acessando rota protegida

Resposta: O sistema deve bloquear acesso não autorizado

Medida da resposta: Nenhuma despesa fora do escopo do usuário deve ser acessível; resposta HTTP 403 ou redirecionamento em 100% dos casos

🟦 Registro da Tática Arquitetural

Id. Cenários associados: RNF-06

Possíveis táticas: Controle de acesso baseado em usuário, filtragem no backend, proteção de rotas

Tática selecionada: Autorização baseada em usuário no backend

Justificativa da tática: Evita vazamento de dados ao garantir que somente envolvidos tenham acesso

Como a tática será implementada?: Middleware no backend verifica se o usuário pertence à despesa antes de retornar os dados; frontend remove links para despesas sem permissão

