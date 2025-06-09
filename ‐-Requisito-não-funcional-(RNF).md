# RNF-Login-001 – Armazenamento seguro de senha (Segurança)

---

## Descrição Geral  
As senhas dos usuários devem ser armazenadas exclusivamente em formato criptografado no banco de dados, garantindo que mesmo com um vazamento de dados, os atacantes não tenham acesso direto às credenciais.

---

## Cenário (Formato Kazman)

| Campo                     | Descrição                                                                 |
|--------------------------|---------------------------------------------------------------------------|
| **ID do cenário**        | RNF-Login-001                                                              |
| **Título do cenário**    | Armazenamento seguro de senhas                                             |
| **Requisito funcional**  | `POST /register` – Cadastro de novo usuário                               |
| **Atributo de qualidade**| Segurança                                                                  |
| **Fonte do estímulo**    | Usuário submetendo formulário de cadastro                                 |
| **Estímulo**             | Envio de e-mail e senha via cadastro (cadastro.html)                      |
| **Artefato**             | `auth.py` + `usuario.py`                                                   |
| **Ambiente**             | Backend Flask + SQLite/PostgreSQL                                         |
| **Resposta esperada**    | Senha armazenada criptografada                                             |
| **Medição da resposta**  | Banco de dados não possui nenhuma senha em texto plano (`LIKE '%123%'`)   |

---

## Tática Arquitetônica

**Tática Selecionada**  
> Uso de hashing seguro com bcrypt ou Werkzeug (PBKDF2)

**Justificativa**  
- Garante irreversibilidade da senha  
- Protege contra ataques por dicionário ou força bruta  
- Evita exposição de senhas mesmo em caso de vazamento de banco

**Como foi implementada:**

```python
from werkzeug.security import generate_password_hash
usuario.senha = generate_password_hash(dados.get("senha"))
```

---   
## Diagrama de Fluxo   
```mermaid
graph TD
  A["Usuário preenche cadastro.html"] --> B["POST /register"]
  B --> C["Recebe e-mail e senha (texto plano)"]
  C --> D["Aplica hash com generate_password_hash()"]
  D --> E["Armazena hash no banco de dados"]
  E --> F["Retorna sucesso para o frontend"]
```
---
## Evidência   

![image](https://github.com/user-attachments/assets/09f9d3b1-002b-4c3e-8921-9da04e699781)    
![image](https://github.com/user-attachments/assets/45d4b7e9-cc78-4af6-b4fe-9ac11821af20)

---
## Melhorias Futuras
* Aplicar políticas de senha (mínimo de 8 caracteres, símbolos etc.)
* Implementar autenticação em dois fatores (2FA)
* Registrar tentativas de login inválidas para prevenção de brute-force
* Utilizar pepper (chave secreta no backend) para reforço do hash
---

## Link do nuvem  
https://frontend-controle-gasto.onrender.com  

---  
## Link do video
https://youtu.be/zOXYypOMlZs
