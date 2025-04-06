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
![image](https://github.com/user-attachments/assets/097e0a2d-eb41-4fe5-8309-8782829cf4fc)   

# Diagrama de Estados
![image](https://github.com/user-attachments/assets/951b6f43-70f5-4ea0-b6d8-03c465e82fb4)   
![image](https://github.com/user-attachments/assets/96473319-b98b-41c7-b48c-22c24aa3c570)   
![image](https://github.com/user-attachments/assets/c46c577b-13d7-4261-9c9b-7848432aa083)   

# Diagrama de Sequencia  

![image](https://github.com/user-attachments/assets/67ccf79b-06b8-43f2-977a-0cc712055ad5)    
**Descrição:** Este diagrama mostra o fluxo de criação e gerenciamento de grupo:   
1. Criador inicia a criação do grupo.
1. O sistema valida permissões.
1. O grupo é criado e um novo membro é registrado.
1. Um código de convite é gerado.
1. Uma notificação com o código é enviada ao membro.
1. O membro aceita o convite e o sistema envia essa aceitação ao criador.

![image](https://github.com/user-attachments/assets/be4ffe53-621c-4ef8-99c0-e56df1607101)   
**Descrição:** Este diagrama representa o fluxo para adicionar e confirmar uma despesa:     
1. O membro cadastra uma despesa (valor/prazo).
1. O sistema adiciona a despesa.
1. A despesa é registrada no sistema.
1. O sistema pede confirmação da despesa.
1. O membro pode editar a despesa.
1. O sistema atualiza a despesa.
1. O membro confirma.
1. O sistema envia a despesa para o grupo (possivelmente com notificação).

![image](https://github.com/user-attachments/assets/02df0245-c342-451a-b516-c7f5a8660441)   
**Descrição:** Este diagrama cobre o processo de pagamento de uma despesa e notificação:   
1. O membro confirma o valor da despesa.
1. O sistema (rateio) calcula as dívidas.
1. O valor é atualizado.
1. O membro realiza o pagamento, podendo ser:
    * 3.1 pagamento individual (parte da dívida)
    * 3.2 pagamento total

1. O comprovante é enviado.
1. O sistema confirma o pagamento.
1. O sistema notifica os envolvidos.

# Diagrama de Comunicação  
O diagrama representa o processo completo de lançamento de despesa, desde a autenticação até o envio de notificações aos membros — exatamente como descrito no UC02 - Lançar Despesa.   
![image](https://github.com/user-attachments/assets/a7c589c3-f89d-4b10-8b53-0245db3f12a8)

# Diagrama de Atividades
![image](https://github.com/user-attachments/assets/ea8426c3-3271-496e-9c7d-b730df4e1f62)

# Diagrama de Pacotes
![image](https://github.com/user-attachments/assets/634dd81b-8764-4f5f-bb82-bcb80cf431ae)    
**1. Camada de Apresentação (UI)**   
**Responsável por:** Interface com o usuário   
**Módulos:**   
* **Autenticação**   
> * Login  
> * Registro   
* **Gerenciamento de Usuários**
> * Perfil do Usuário
> * Grupos
* **Gerenciamento de Despesas**
> * Adicionar Despesa
> * Visualizar Despesas
* **Relatórios**   
> * Relatório Mensal
> * Relatório por Categoria/Grupo   

**2. Camada de Aplicação**     
**Responsável por:** Casos de uso e controle de fluxo       
**Módulos:**     
* **Autenticação**         
> * Gestão de Sessão
> * Autorização
* **Gerenciamento de Usuários**           
> * Criar/Editar Usuário
> * Gerenciar Membros do Grupo
* **Gerenciamento de Despesas**         
> * Calcular Divisão
> * Gerar Cobranças
* **Relatórios**           
> * Gerar Relatório  

**3. Camada de Domínio**
**Responsável por:** Regra de negócio      
**Módulos:**                         
* **Entidades**                            
> * Usuário
> * Grupo
> * Despesa
> * Divisão de Despesa
* **Serviços de Domínio**                   
> * Validador de Despesa
> * Calculadora de Rateio   

**4. Camada de Serviços / Middleware**   
**Responsável por:** Integrações e serviços externos    
**Módulos:**
* **Autenticação**   
> * Serviço de Autenticação Externa 
> * Serviço de Autorização 
* **Notificações**   
> * Envio de e-mail/SMS
* **Pagamentos**   
> * Integração com Gateway de Pagamento
* **Armazenamento**   
> * Upload de Comprovantes (Amazon S3)

**5. Camada de Persistência**   
**Responsável por:** Acesso e armazenamento de dados  
**Módulos:** 
* **Repositórios**  
> * Usuário 
> * Grupo
> * Despesa
* **Banco de Dados**   
> * MySQL/PostgreSQL
> * MongoDB
* **Armazenamento de Arquivos**   
> * Comprovantes PDF/Imagem

# Diagrama de Componentes
![image](https://github.com/user-attachments/assets/10ed1feb-7a14-45fb-bad3-589265c5f85a)


# Diagrama de Deployment
![image](https://github.com/user-attachments/assets/e05182f9-fd10-41f4-a6b6-5d5d4dd9cee2)
* **1. Cliente**  
  > * Responsável por: Interface de acesso do usuário  
  > * Módulos:  
  >   * Frontend  
  >     * Mobile  
  >     * Web via HTTPS  
  >   * Comunicação  
  >     * Protocolo HTTP  

* **2. Balanceador de Carga**  
  > * Responsável por: Distribuir requisições entre servidores  
  > * Módulos:  
  >   * NGINX  
  >     * Balanceamento de carga  
  >     * Proxy reverso  

* **3. Servidores de Aplicação**  
  > * Responsável por: Processamento da lógica da aplicação  
  > * Módulos:  
  >   * API REST  
  >     * Endpoints da aplicação  
  >   * Autenticação  
  >     * Verificação de identidade  
  >   * Integração com Banco de Dados  
  >     * MongoDB  

* **4. Banco de Dados**  
  > * Responsável por: Armazenamento estruturado e cache de dados  
  > * Módulos:  
  >   * MongoDB  
  >     * 1 Primário + 2 Réplicas  
  >   * Redis (cache)  
  >     * Armazenamento temporário  
  >     * Aceleração de acesso a dados  

* **5. Armazenamento de Arquivos**  
  > * Responsável por: Persistência de arquivos enviados pelo usuário  
  > * Módulos:  
  >   * Comprovantes  
  >     * Arquivos PDF ou Imagem  
  >   * Versionamento  
  >     * Controle de versões dos arquivos  

* **6. Serviços de Terceiros**  
  > * Responsável por: Funcionalidades externas integradas via API  
  > * Módulos:  
  >   * Pagamento  
  >     * API de serviços financeiros externos  
# 🧠 Arquitetura da Aplicação

Este repositório descreve a arquitetura de uma aplicação web moderna, escalável e baseada em microsserviços. O sistema é composto por múltiplas camadas que se comunicam entre si via APIs e protocolos seguros.

## 📐 Visão Geral da Arquitetura

A arquitetura está dividida em seis camadas principais:

* **1. Cliente**  
  > * Responsável por: Interface de acesso do usuário  
  > * Módulos:  
  >   * Frontend  
  >     * Mobile  
  >     * Web via HTTPS  
  >   * Comunicação  
  >     * Protocolo HTTP  

* **2. Balanceador de Carga**  
  > * Responsável por: Distribuir requisições entre servidores  
  > * Módulos:  
  >   * NGINX  
  >     * Balanceamento de carga  
  >     * Proxy reverso  

* **3. Servidores de Aplicação**  
  > * Responsável por: Processamento da lógica da aplicação  
  > * Módulos:  
  >   * API REST  
  >     * Endpoints da aplicação  
  >   * Autenticação  
  >     * Verificação de identidade  
  >   * Integração com Banco de Dados  
  >     * MongoDB  

* **4. Banco de Dados**  
  > * Responsável por: Armazenamento estruturado e cache de dados  
  > * Módulos:  
  >   * MongoDB  
  >     * 1 Primário + 2 Réplicas  
  >   * Redis (cache)  
  >     * Armazenamento temporário  
  >     * Aceleração de acesso a dados  

* **5. Armazenamento de Arquivos**  
  > * Responsável por: Persistência de arquivos enviados pelo usuário  
  > * Módulos:  
  >   * Comprovantes  
  >     * Arquivos PDF ou Imagem  
  >   * Versionamento  
  >     * Controle de versões dos arquivos  

* **6. Serviços de Terceiros**  
  > * Responsável por: Funcionalidades externas integradas via API  
  > * Módulos:  
  >   * Pagamento  
  >     * API de serviços financeiros externos  

## 🧰 Tecnologias Utilizadas

- NGINX (Load Balancer)
- Node.js / Express (API REST)
- MongoDB (Banco NoSQL)
- Redis (Cache)
- MySQL/PostgreSQL (opcional para outros dados)
- Integrações via API (Pagamentos, etc.)
- Armazenamento de arquivos (S3, local ou similar)

## 📊 Diagrama da Arquitetura

Você pode visualizar o diagrama estrutural abaixo (ou incluir uma imagem diretamente no README):

![Diagrama da Arquitetura](caminho/para/diagrama.png)

---

## ✍️ Contribuição

Fique à vontade para abrir issues, sugerir melhorias ou enviar pull requests!

## 📄 Licença

Este projeto está licenciado sob a [MIT License](LICENSE).