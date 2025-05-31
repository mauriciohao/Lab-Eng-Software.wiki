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

