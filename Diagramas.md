# **Diagrama de Casos de Uso**
![image](https://github.com/user-attachments/assets/7630c7d3-0fc7-4237-bf1b-88a94323934f)    


**UC01 - Gerenciar Grupo**     
**Ator Principal:** Criador do Grupo    
**Atores Secundários:** Membro (para aceitar convite)    
**Resumo:** Criar grupo, convidar/remover membros e gerenciar participações.   
**Pré-condições:** Criador autenticado.   
**Pós-condições:** Grupo atualizado e membros notificados(UC08).     
**Cenário Principal:**     
1. Criador seleciona "Criar Grupo" e define nome/regras.
1. Convida membros via link ou e-mail.
1. Membros recebem convite e aceitam para entrar no grupo.
1. Criador pode remover membros a qualquer momento.       
                
**Cenários Alternativos:**   
Se um membro recusar o convite, o sistema remove-o da lista pendente.    

---       
**UC02 - Lançar Despesa**   
**Ator Principal:** Membro    
**Atores Secundários:** Criador    
**Resumo:** Adicionar, editar, visualizar ou cancelar despesas com prazo de até 30 dias.    
**Pré-condições:** Membro autenticado e no grupo ativo(UC01).    
**Pós-condições:** Despesa registrada e notificações enviadas(UC08).    
**Cenário Principal:**    
1. Membro seleciona "Adicionar Despesa".
1. Preenche valor, descrição, categoria e prazo de vencimento (máximo 30 dias).
1. Sistema valida e registra a despesa.
1. Membros podem visualizar, editar (antes do vencimento) ou cancelar a despesa.     
               
**Cenários Alternativos:**     
Se o prazo ultrapassar 30 dias, o sistema rejeita a despesa. 
  
--- 
**UC03 - Criar Rateio**   
**Ator Principal:** Criador   
**Atores Secundários:** Membro/Sistema (para cálculos automáticos).    
**Resumo:** Definir prazo de vencimento e iniciar cálculo automático de rateio até a data limite.    
**Pré-condições:** Despesas lançadas e prazo definido(UC02).    
**Pós-condições:** Rateio em andamento com contagem regressiva.    
**Cenário Principal:**     
1. Criador seleciona "Criar Rateio" após adicionar despesas.
1. Sistema inicia cálculo progressivo das dívidas.
1. Rateio é fechado automaticamente no prazo definido.  
                
**Cenários Alternativos:**    
Se nenhuma despesa for adicionada, o sistema bloqueia a criação do rateio.  
 
---
**UC04 - Gerar Pagamento**   
**Ator Principal:** Membro    
**Atores Secundários:** Sistema (para divisão de custos)    
**Resumo:** Opções de pagamento total ou dividido entre membros.    
**Pré-condições:** Rateio criado(UC03).    
**Pós-condições:** Cobranças geradas e notificadas(UC08).       
**Cenário Principal:**   
    
**Opção 1** (Pagamento Total por um Membro):
1. Um membro paga o valor total da despesa.
1. Sistema gera cobranças individuais para os demais membros.   

**Opção 2** (Pagamento Dividido):   
1. Sistema divide o valor igualmente entre todos.   
1. Cada membro recebe uma cobrança individual.
1. Após todos pagarem, o sistema confimar, notifcar membro(criador de pagamento) fazer pagamento total.
                   
**Cenários Alternativos:**  
Se um membro não pagar, o sistema reenvia notificações.   

---
**UC05 - Fechar Rateio**   
**Ator Principal:** Criador ou Sistema (automático)   
**Atores Secundários:** Nenhum   
**Resumo:** Encerrar rateio no prazo definido ou manualmente antes.    
**Pré-condições:** Rateio em andamento.   
**Pós-condições:** Dívidas calculadas e cobranças finalizadas(UC06).   
**Cenário Principal:**    
**Automático:**   
No prazo de vencimento, o sistema calcula as dívidas finais e bloqueia alterações.   
**Manual:**   
Criador seleciona "Fechar Rateio Antecipadamente".     
Sistema valida e executa o cálculo imediato.                         
**Cenários Alternativos:**  
Se o criador cancelar o rateio, todas as dívidas são revertidas e fazer reembolso(UC07).  
    
---
**UC06 - Pagar Despesa (Total/Parcial)**    
**Ator Principal:** Membro   
**Atores Secundários:** Sistema (para confirmação)   
**Resumo:** Podem quitar sua parte da despesa, ou o criador pode pagar o total.    
**Pré-condições:** Cobrança gerada e pendente(UC04).   
**Pós-condições:** Status atualizado(UC05) e notificação enviada(UC06).   
**Cenário Principal:**      
1. Membro seleciona “Pagar”.   
1. Escolhe entre pagamento individual(pagar parte dividar) ou total(total de despesa).   
1. Sistema registra pagamento.   
1. Atualiza status da dívida.   
               
**Cenários Alternativos:**  
Se o pagamento falhar, o membro pode tentar novamente.   
 
--- 
**UC07 - Solicitar Reembolso**     
**Ator Principal:** Membro  
**Atores Secundários:** Sistema (para validação)    
**Resumo:** Solicitar reembolso em caso de pagamento incorreto ou cancelamento de rateio.   
**Pré-condições:** Pagamento registrado e rateio cancelado/erro detectado.    
**Pós-condições:** Reembolso processado e notificado(UC08).  
**Cenário Principal:**        
1. Membro seleciona "Solicitar Reembolso".
1. Sistema verifica o histórico de pagamentos.
1. Se válido, o reembolso é processado automaticamente.
             
**Cenários Alternativos:**   
Se o rateio estiver ativo, o sistema bloqueia a solicitação.   

---
**UC08 - Enviar Notificação Automática**   
**Ator Principal:** Sistema     
**Atores Secundários:** Nenhum   
**Resumo:**  Notificar membros sobre eventos críticos (ex: vencimentos, pagamentos, reembolsos).  
**Pré-condições:**  Evento relevante detectado (ex: nova despesa, pagamento confirmado).  
**Pós-condições:** Notificação entregue aos membros.  
**Cenário Principal:**  
1. Sistema detecta um evento (ex: prazo de vencimento próximo).
1. Gera mensagem personalizada (ex: "Sua parte de R$ 100 vence em 2 dias").
1. Envia notificação por e-mail, SMS ou aplicativo.      
             
**Cenários Alternativos:**   
Se o membro desativar notificações, o sistema registra a preferência.  

---

# Estórias do Usuário
https://docs.google.com/document/d/1MXmWzHSLUb4n3G0uFJkA3d-jOZKPi2FzEi2Kn6C5bOs/edit?usp=sharing

# Diagrama de Classes de Dominio
![image](https://github.com/user-attachments/assets/54aa8931-8107-4998-acb2-4e939464d2db)

# Diagrama de Estados
![image](https://github.com/user-attachments/assets/45bfc8e8-df03-4e1f-99fd-e0043e2b81c1)

![image](https://github.com/user-attachments/assets/c8431f20-eaf1-4ef8-96fd-cc14550a266c)


# Diagrama de Sequencia
O pagador inicia a criação do grupo → sistema valida e registra no banco de dados → gera código de convite.  
![image](https://github.com/user-attachments/assets/8c1d7019-5a3a-4ad0-afac-a74e68dc7ea4)        

Membro usa código válido → sistema vincula ao grupo → notifica o pagador.      
![image](https://github.com/user-attachments/assets/232a5563-2210-4533-9d62-38873f287f1d)     

Pagador/membro adiciona despesa → sistema divide valores → notifica todos.     
![image](https://github.com/user-attachments/assets/023a8dd2-75a8-4d82-a522-df4100124150)    

Sistema envia alertas multicanal (app/e-mail) → membros interagem.   
![image](https://github.com/user-attachments/assets/4490f2fc-ace6-4a6b-8c01-5e5b018f8982)       

Membro quita débito → sistema atualiza status → avisa pagador.     
![image](https://github.com/user-attachments/assets/235ecbeb-ae08-4de1-bafd-5c013045fc73)     

Usuário aplicar filtros → sistema consulta BD → exibe relatório personalizado.     
![image](https://github.com/user-attachments/assets/3d1b1fd7-a595-480a-a1b5-4cb102217810)   

# Diagrama de Comunicação  
O diagrama representa o processo completo de lançamento de despesa, desde a autenticação até o envio de notificações aos membros — exatamente como descrito no UC02 - Lançar Despesa.   
![image](https://github.com/user-attachments/assets/a7c589c3-f89d-4b10-8b53-0245db3f12a8)

# Diagrama de Atividades
![image](https://github.com/user-attachments/assets/ea8426c3-3271-496e-9c7d-b730df4e1f62)

# Diagrama de Pacotes
![image](https://github.com/user-attachments/assets/54f49fbd-e43d-4873-8124-675d28659474)

# Diagrama de Componentes
![image](https://github.com/user-attachments/assets/149d5679-bc1a-4aa9-8134-4afb7617d743)

# Diagrama de Deployment
![image](https://github.com/user-attachments/assets/735b21dd-8a47-4516-be27-8b21e0f43f0e)


