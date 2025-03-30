# **Diagrama de Casos de Uso**
![image](https://github.com/user-attachments/assets/0b40ffac-c4f9-4ba2-bf1a-5d196c3db7c4)

**UC01 - Criar um Grupo**   
**Ator Principal:** Pagador  
**Atores Secundários:** Sistema/Membro  
**Resumo:** O pagador cria um novo grupo, gerencia membros (convidar/remover) e pode dissolver o grupo.   
**Pré-condições:** Usuário autenticado como pagador.   
**Pós-condições:** Grupo criado com pagador como administrador.      
**Cenário Principal:**        
1. Pagador seleciona "Criar Grupo".
1. Insere nome do grupo e configurações iniciais.
1. Sistema cria grupo e gera código de convite.
1. Pagador convida membros via link/código.                 

**Cenários Alternativos:** 
* CA1: Código de convite expirado → Sistema gera novo código.
* CA2: Dissolver grupo → Todos os membros são removidos e despesas arquivadas.
---
**UC02 - Entrar em um Grupo**     
**Ator Principal:** Membro  
**Atores Secundários:** Sistema/Membro  
**Resumo:** Membro entra em grupo existente usando código de convite.  
**Pré-condições:** Possuir código de convite válido.    
**Pós-condições:** Entra no um grupo.        
**Cenário Principal:**        
1. Membro insere código de convite.
1. Sistema valida código e adiciona usuário ao grupo.
1. Pagador é notificado sobre novo membro.

**Cenários Alternativos:** 
* CA1: Código inválido → Sistema sugere solicitar novo convite.
---
**UC03 - Adicionar/Remover Despesa**    
**Ator Principal:** Pagador\Membro    
**Atores Secundários:** Sistema  
**Resumo:** Registrar nova despesa compartilhada ou remover despesa pendente, com divisão automática de custos entre membros.    
**Pré-condições:**   
✔ Usuário autenticado  
✔ Pertencer a um grupo ativo   
**Pós-condições:**    
➔ Despesa registrada no sistema com divisão proporcional  
➔ Notificação enviada aos membros    
**Cenário Principal:**  
**1. Adicionar Despesa:**    
a. Pagador ou membro seleciona "Nova Despesa"    
b. Insere: Valor,Descrição,Data de vencimento    
c. Sistema:  
* i. Divide valor igualmente entre membros  
* ii. Gera débitos individuais   
* iii. Atualiza saldos   

d. Notifica todos os membros   
**2. Remover Despesa (apenas pagador):**  
a. Pagador seleciona despesa pendente  
b. Clica "Remover"  
c. Notifica sobre cancelamento  
  
**Cenários Alternativos:**  
* CA1 -Tenta remover despesa quitada → Sistema exibe: "Despesas pagas não podem ser removidas"   
---
**UC04 - Notificações**   
**Ator Principal:** Sistema    
**Atores Secundários:** Membro/Pagador    
**Resumo:** Sistema automatizado de alertas para manter todos os membros informados sobre atividades financeiras do grupo, prazos e atualizações de status.    
**Pré-condições:**    
✔ Despesa registrada ou ação relevante no sistema   
✔ Membros com notificações ativadas           
**Pós-condições:** Status de "lida/não lida" atualizado        
**Cenário Principal:**     
* Disparo Automático - Sistema identifica evento notificável: Nova despesa criada,Pagamento registrado (total ou parcial),Aproximação de vencimento.   
* Entrega Multicanal - Envia via: Notificação push no app (prioritário),E-mail (cópia de segurança),SMS (apenas para vencimentos críticos).  
 
**Cenários Alternativos:**  
*CA1: Notificação não lida → Sistema reenvia após 24h.    
     
---
**UC05 - Pagamento de Despesa**   
**Ator Principal:** Membro/Pagador   
**Atores Secundários:** Sistema   
**Resumo:** Processo flexível para quitação de despesas, permitindo tanto o pagamento integral pelo pagador quanto pagamentos individuais diretos pelos membros.   
**Pré-condições:**    
✔ Despesa registrada no sistema    
✔ Saldo pendente calculado         
**Pós-condições:**   
➔ Status da despesa atualizado      
➔ Histórico de pagamentos registrado      
➔ Notificações enviadas conforme necessário      
**Cenário Principal:**   
**Opção 1:** Pagamento Integral pelo Pagador  
    a. Pagador seleciona despesa      
    b. Escolhe "Pagar Integralmente"        
    c. Sistema:         
  * i. Registra pagamento completo  
*   ii. Atualiza status para "Pago pelo Administrador"    
*   iii. Gera débitos individuais para reembolso    

d. Notifica membros sobre valores a reembolsar     
  
**Opção 2:** Pagamento Direto por Membros   
a. Membro seleciona despesa   
b. Escolhe "Pagar Minha Parte"   
c. Sistema:   
* i. Registra pagamento parcial  
* ii. Atualiza saldo individual   
* iii. Verifica se todos pagaram（- Se completo: marca despesa como "Quitada")   
   
d. Notifica pagador sobre status atualizado       

**Cenários Alternativos:**  
* CA1: Atraso no pagamento → Sistema gera lembrente automático.
* CA2: Pagamento Parcial Incorreto → Sistema notifica e pedir correção de valor
---
**UC06 - Visualizar Despesas**  
**Ator Principal:** Membro/Pagador   
**Atores Secundários:** Sistema  
**Resumo:** Consulta detalhada de despesas compartilhadas com filtros avançados e geração de relatórios.  
**Pré-condições:**  
✔ Usuário autenticado   
✔ Pertencer a pelo menos um grupo  
**Pós-condições:**   
➔ Dados exibidos conforme filtros   
➔ Relatórios disponíveis para download     
**Cenário Principal:**      
**1. Acesso ao Histórico**  
a. Usuário seleciona "Visualizar Despesas"  
b. Sistema exibe:  
* Lista cronológica  
* Resumo por categoria  
* Saldos individuais  

**2. Filtragem Avançada**  
a. Usuário aplica filtros:  
* Período (ex: último mês)  
* Categoria (ex: Aluguel)  
* Status (ex: Pendentes)  
b. Sistema atualiza visualização em tempo real    

**3. Geração de Relatórios**    
a. Usuário seleciona "Gerar Relatório"    
b. Sistema:  
* i. Oferece formatos (PDF, CSV)  
* ii. Inclui:  Detalhes das transações,Gráficos de distribuição,Comparativo temporal   
 
**Cenários Alternativos:**   
CA1: Nenhuma despesa registrada → Sistema sugere criar a primeira.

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
![image](https://github.com/user-attachments/assets/a7c589c3-f89d-4b10-8b53-0245db3f12a8)

# Diagrama de Atividades
![image](https://github.com/user-attachments/assets/ea8426c3-3271-496e-9c7d-b730df4e1f62)

# Diagrama de Pacotes
![image](https://github.com/user-attachments/assets/54f49fbd-e43d-4873-8124-675d28659474)

# Diagrama de Componentes
![image](https://github.com/user-attachments/assets/149d5679-bc1a-4aa9-8134-4afb7617d743)

# Diagrama de Deployment
![image](https://github.com/user-attachments/assets/735b21dd-8a47-4516-be27-8b21e0f43f0e)
