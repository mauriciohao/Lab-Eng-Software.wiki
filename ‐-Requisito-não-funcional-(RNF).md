**RNF-CRIAÇÂO DO GRUPO-001 – Geração automática de código de convite**

**Descrição Geral**

Este Requisito Não Funcional está relacionado à criação automática de códigos de convite únicos no momento da criação de um grupo. A funcionalidade visa garantir **confiabilidade**, **usabilidade** e **segurança**, evitando duplicações e facilitando a adesão de novos membros.

---

**Cenário (Formato Kazman)**

| Campo                     | Descrição                                                                 |
|--------------------------|---------------------------------------------------------------------------|
| **ID do cenário**        | RNF-CRIAÇÂO DO GRUPO-001                                                           |
| **Título do cenário**    | Geração automática de código único de convite para grupo                  |
| **Requisito funcional**  | `POST /api/grupo` – Criação de grupo                                      |
| **Atributo de qualidade**| Usabilidade + Confiabilidade                                              |
| **Fonte do estímulo**    | Usuário autenticado                                                       |
| **Estímulo**             | Requisição de criação de grupo com nome e descrição                       |
| **Artefato**             | `grupo_service.py` + `models/grupo.py`                                    |
| **Ambiente**             | Backend Flask + SQLite, acessado por múltiplos usuários simultâneos       |
| **Resposta esperada**    | Código único de convite gerado e retornado ao usuário                     |
| **Medição da resposta**  | 100% dos grupos criados têm código único, sem colisões em 10.000 execuções|

---

**Tática Arquitetônica**

**Tática Selecionada**
> **Geração de identificadores aleatórios seguros e únicos usando `secrets.token_urlsafe(6)`**

**Justificativa**
- Elimina dependência do usuário em criar identificadores
- Melhora segurança e experiência do usuário
- Evita colisões de códigos com verificação de unicidade no banco

**Como foi implementada**
- A função `gerar_codigo_convite_unico()` gera um código e verifica no banco com:
```python
codigo = secrets.token_urlsafe(6)
while Grupo.query.filter_by(codigo_convite=codigo).first():
    codigo = secrets.token_urlsafe(6)    
```

**Diagrama de Fluxo **

```mermaid
graph TD
  A["Usuário Autenticado"] --> B["POST /api/grupo"]
  B --> C["controlador_grupo.py"]
  C --> D["grupo_service.py"]
  D --> E["gerar_codigo_convite_unico"]
  E --> F["Verifica unicidade no banco"]
  F --> G["Código salvo no banco"]
  G --> H["Retorna JSON com código"]
```
**Melhorias Futuras**
* Registrar logs de tentativa de geração
* Configurar tamanho do código conforme ambiente (produção vs testes)
* Migrar para identificadores base64 ou alfanuméricos mais curtos
* Adicionar cache ou bloom filter se banco crescer muito 

---
**Link do nuvem**   
https://frontend-controle-gasto.onrender.com

**Link do video**   


