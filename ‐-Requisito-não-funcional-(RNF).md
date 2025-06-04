**RNF-CRIAÇÂO DO GRUPO-001 – Geração automática de código de convite**

**Descrição Geral**

Durante a criação de um grupo, o sistema deve gerar automaticamente um código de convite único, seguro e reutilizável, garantindo que cada grupo tenha um identificador público exclusivo para entrada de novos membros.

---

**Cenário (Formato Kazman)**

| Campo                     | Descrição                                                                 |
|--------------------------|---------------------------------------------------------------------------|
| **ID do cenário**        | RNF-CRIAÇÂO DO GRUPO-001                                                           |
| **Título do cenário**    | Geração automática e única de código de convite                  |
| **Requisito funcional**  | `POST /grupo` – Criação de grupo                                      |
| **Atributo de qualidade**| Confiabilidade + Usabilidade + Segurança                                              |
| **Fonte do estímulo**    | Usuário autenticado criando novo grupo                                                      |
| **Estímulo**             | Envio de requisição com nome, descrição, regras e membros                      |
| **Artefato**             | `grupo_service.py` + `controlador_grupo.py`                                    |
| **Ambiente**             | Backend Flask com banco SQLite/PostgreSQL, múltiplos acessos concorrentes      |
| **Resposta esperada**    | Código de convite aleatório, exclusivo e salvo no banco                    |
| **Medição da resposta**  | 100% dos grupos criados têm código único, sem colisões em 100 execuções|

---

**Tática Arquitetônica**

**Tática Selecionada**
> **Geração de identificador seguro via secrets.choice() e verificação de unicidade**

**Justificativa**
- Elimina dependência do usuário em criar identificadores
- Melhora segurança e experiência do usuário
- Evita colisões de códigos com verificação de unicidade no banco

**Como foi implementada**
- A função `gerar_codigo_convite()` gera um código e verifica no banco com:
```python
codigo_convite = gerar_codigo_convite()
while Grupo.query.filter_by(codigo_convite=codigo_convite).first():
    codigo_convite = gerar_codigo_convite()  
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


