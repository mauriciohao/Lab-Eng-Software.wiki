✅ Estória 1: Criação do código de convite
*> Requisito Não Funcional: Disponibilidade
*> O sistema deve garantir que o código gerado no backend esteja disponível no frontend em tempo real.

*> Cenário:
*> Fonte do estímulo: Usuário autenticado
*> Estímulo: Requisição de geração de código
*> Artefato: API de backend
*> Ambiente de operação: Aplicação web com conexão ativa
*> Resposta: O código deve ser retornado e exibido no frontend
*> Medida da resposta: Disponível em até 2 segundos

*> Tática arquitetural adotada:
*> Confirmação de entrega via API
*> Backend envia resposta HTTP 200 com payload validado. O frontend exibe imediatamente o código.

✅ Estória 2: Exibição do valor total e divisão na lista de despesas
*> Requisito Não Funcional: Usabilidade
*> Os valores devem ser exibidos corretamente, com leitura clara e sem erro de cálculo.

*> Cenário:
*> Fonte do estímulo: Usuário visualizando lista de despesas
*> Estímulo: Abertura da tela de despesas
*> Artefato: API e componente de frontend
*> Ambiente de operação: Navegador web com conexão ativa
*> Resposta: Exibição correta de valor total e dividido
*> Medida da resposta: Apresentação correta em até 1 segundo

*> Tática arquitetural adotada:
*> Pré-processamento dos valores no backend
*> API já retorna valores calculados para o frontend apenas exibir.

🟡 Estória 3: Fechar rateio (botão criado, mas ainda não funcional)
*> Requisito Não Funcional: Confiabilidade
*> O sistema deve garantir que o fechamento do rateio seja feito de forma consistente e sem falhas.

*> Cenário:
*> Fonte do estímulo: Usuário clicando em “Fechar rateio”
*> Estímulo: Solicitação de fechamento
*> Artefato: Backend de rateio
*> Ambiente de operação: Rateio já calculado e pronto para fechar
*> Resposta: Fechamento é salvo sem inconsistência
*> Medida da resposta: Operação concluída ou revertida 100%

*> Tática arquitetural adotada:
*> Transação atômica com rollback
*> Backend usa transação no banco para garantir que o rateio seja completamente salvo ou revertido.

🟡 Estória 4: Divisão manual incompleta
*> Requisito Não Funcional: Usabilidade
*> O usuário deve conseguir inserir valores diferentes manualmente para cada pessoa.

*> Cenário:
*> Fonte do estímulo: Usuário utilizando divisão manual
*> Estímulo: Seleção de usuários e valores
*> Artefato: Frontend e API de divisão
*> Ambiente de operação: Gasto selecionado e usuários carregados
*> Resposta: Permitir inserção de valores diferentes por usuário
*> Medida da resposta: Soma dos valores = total do gasto

*> Tática arquitetural adotada:
*> Validação local com feedback em tempo real
*> Frontend calcula a soma e alerta se houver erro; backend valida antes de salvar.

🔒 Estória 5: Anonimização de dados
*> Requisito Não Funcional: Segurança
*> Dados pessoais de usuários devem ser ocultados quando visualizados por terceiros.

*> Cenário:
*> Fonte do estímulo: Acesso a dados de outro usuário
*> Estímulo: Exportação ou visualização de dados
*> Artefato: API e banco de dados
*> Ambiente de operação: Acesso externo a grupos de despesas
*> Resposta: Dados devem ser anonimizados
*> Medida da resposta: 100% das respostas sem dados pessoais

*> Tática arquitetural adotada:
*> Pseudonimização no backend
*> API substitui nome e e-mail por apelidos ou máscaras caso o usuário não esteja no grupo.

🔐 Estória 6: Privacidade das despesas
*> Requisito Não Funcional: Privacidade
*> Somente usuários participantes de uma despesa podem visualizá-la.

*> Cenário:
*> Fonte do estímulo: Acesso não autorizado
*> Estímulo: Tentativa de abrir despesa alheia
*> Artefato: Backend de autorização
*> Ambiente de operação: Sistema autenticado, rota protegida
*> Resposta: Acesso negado com mensagem ou redirecionamento
*> Medida da resposta: 100% dos acessos indevidos são bloqueados

*> Tática arquitetural adotada:
*> Autorização baseada em usuário no backend
*> Middleware verifica se o usuário pertence à despesa antes de retornar dados.


