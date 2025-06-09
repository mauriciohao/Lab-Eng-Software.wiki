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
# RNF-GRUPO-002 – Validação de dados na criação de grupo (Robustez)
---

## Descrição Geral  
Durante a criação de um novo grupo, o sistema deve validar se os campos obrigatórios foram corretamente preenchidos (nome e regras) antes de salvar os dados no banco de dados. Isso evita persistência de dados inconsistentes, melhora a experiência do usuário e garante a robustez do sistema.

---

## Cenário (Formato Kazman)

| Campo                     | Descrição                                                                 |
|--------------------------|---------------------------------------------------------------------------|
| **ID do cenário**        | RNF-GRUPO-002                                                              |
| **Título do cenário**    | Validação de campos obrigatórios na criação de grupo                                  |
| **Requisito funcional**  | `POST /grupos` – Criação de grupo                              |
| **Atributo de qualidade**| Robustez + Usabilidade                                                                 |
| **Fonte do estímulo**    | Usuário submetendo formulário de criação de grupo                                 |
| **Estímulo**             | Envio de dados via criar-grupo.html (nome, descrição, regras, membros)                     |
| **Artefato**             | `grupo.js` (frontend) + `controlador_grupo.py` (backend)                                                   |
| **Ambiente**             | Navegador com frontend + backend Flask                                         |
| **Resposta esperada**    | Rejeição imediata de campos vazios ou inválidos                                           |
| **Medição da resposta**  | Nenhum grupo é salvo com campos obrigatórios vazios   |

---
## Tática Arquitetônica

**Tática Selecionada**  
> Validação de campos obrigatórios no frontend (HTML5/JS) e no backend (Flask controller)

**Justificativa**  
- Impede envio de dados inválidos diretamente pelo navegador 
- Reduz chances de erro de banco e inconsistência nos dados
- Melhora a experiência do usuário com feedback instantâneo

**Como foi implementada:**   
Frontend (criar-grupo.html)     
```html
<input type="text" id="nomeGrupo" class="form-control" required>
<textarea id="regras" class="form-control" required></textarea>
```
Backend (controlador_grupo.py) 
```python
if not nome or not regras:
    return erro("Nome e regras são obrigatórios.", 400)
```

---   
## Diagrama de Fluxo   
```mermaid
graph TD
  A["Usuário preenche criar-grupo.html"] --> B["Clica em Criar Grupo"]
  B --> C["Frontend valida campos obrigatórios"]
  C --> D{Todos preenchidos?}
  D -- Não --> E["Exibe erro no formulário"]
  D -- Sim --> F["Envia POST /grupos"]
  F --> G["Backend valida novamente os campos"]
  G --> H{Campos válidos?}
  H -- Não --> I["Retorna erro 400 ao frontend"]
  H -- Sim --> J["Salva grupo no banco de dados"]
  J --> K["Retorna resposta JSON com sucesso"]

```
---
## Evidência   

![image](https://github.com/user-attachments/assets/3115e6bc-cb2c-4ff4-8d2e-07351d757aec)   

![image](https://github.com/user-attachments/assets/9776fc29-b69b-441d-ab43-228264b229d5)    

---
## Melhorias Futuras
* Adicionar validações de tamanho mínimo/máximo (ex: nome ≥ 3 caracteres)
* Validar conteúdo de regras com regex (ex: proibir HTML/script)
* Usar Pydantic ou marshmallow para validação estruturada no backend

---
## Link do nuvem  
https://frontend-controle-gasto.onrender.com



