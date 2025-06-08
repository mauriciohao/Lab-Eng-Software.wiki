**RNF-Login-001 – Armazenamento seguro de senha (Segurança)**

**Descrição Geral**

As senhas dos usuários devem ser armazenadas exclusivamente em formato criptografado no banco de dados, garantindo que mesmo com um vazamento de dados, os atacantes não tenham acesso direto às credenciais.
---

**Cenário (Formato Kazman)**

| Campo                     | Descrição                                                                 |
|--------------------------|---------------------------------------------------------------------------|
| **ID do cenário**        | RNF-Login-001                                                           |
| **Título do cenário**    | Armazenamento seguro de senhas               |
| **Requisito funcional**  | `POST /register` – Cadastro de novo usuário                                    |
| **Atributo de qualidade**| Segurança                                              |
| **Fonte do estímulo**    | Usuário submetendo formulário de cadastro                                                      |
| **Estímulo**             | Envio de e-mail e senha via cadastro (cadastro.html)                     |
| **Artefato**             | `auth.py` + `usuario.py`                                    |
| **Ambiente**             | Backend Flask + SQLite/PostgreSQL      |
| **Resposta esperada**    | Senha armazenada criptografada                    |
| **Medição da resposta**  | Banco de dados não possui nenhuma senha em texto plano (senha LIKE '%123%' = 0 resultados)|

---

**Tática Arquitetônica**

**Tática Selecionada**
> **Uso de hashing seguro com bcrypt**

**Justificativa**
- Garante irreversibilidade da senha; mesmo acesso ao banco não compromete os dados

**Como foi implementada**

```python
from werkzeug.security import generate_password_hash
usuario.senha = generate_password_hash(dados.get("senha"))
 
```

**Diagrama de Fluxo**

```mermaid
graph TD
  A["Usuário Autenticado"] --> B["POST /api/grupo"]
  B --> C["POST /grupos"]
  C --> D["Recebe dados: nome, descrição, regras, membros"]
  D --> E["gera código com gerar_codigo_convite()"]
  E --> F["Verifica unicidade no banco"]
  F --> G["Código salvo no banco"]
  G --> H["Retorna JSON com código"]
```
**Evidência de Implementação no Código**    

![image](https://github.com/user-attachments/assets/4ad6e0fa-4572-4ede-b942-9da28cef3bfa)    

**Melhorias Futuras**
* Registrar logs de tentativa de geração
* Configurar tamanho do código conforme ambiente (produção vs testes)
* Migrar para identificadores base64 ou alfanuméricos mais curtos
* Adicionar cache ou bloom filter se banco crescer muito 

---
**Link do nuvem**   
https://frontend-controle-gasto.onrender.com

**Link do video**     
https://youtu.be/ufE_nqSEhWk   


