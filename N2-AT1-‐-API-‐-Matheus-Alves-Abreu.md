# TESTE DE API01 - Registro de Status da Notificação (Matheus Alves Abreu)

## Endpoint

POST /notificacoes/status

## Partições de Equivalência — Registro de status da administração de medicamento

| Índice | Partição | Descrição | Resultado Esperado |
|---|---|---|---|
| P1 | Status válido — Tomado | Requisição autenticada com medicamentoId existente para o usuário logado e status igual a “Tomado” | Status registrado com sucesso |
| P2 | Status válido — Pular | Requisição autenticada com medicamentoId existente para o usuário logado e status igual a “Pular” | Status registrado com sucesso |
| P3 | Status inválido | Requisição autenticada com medicamentoId existente, porém com status diferente de “Tomado” ou “Pular” | Status deve ser Tomado ou Pular |
| P4 | Campo obrigatório ausente | Requisição autenticada sem medicamentoId ou sem status | medicamentoId e status são obrigatórios |
| P5 | Medicamento inexistente ou não autorizado | Requisição autenticada com medicamentoId inexistente ou que não pertence ao usuário logado | Medicamento não encontrado ou acesso não autorizado |

## Casos de teste

### CT01 — Partição P1: Status válido — Tomado

```json
{
  "medicamentoId": 16,
  "status": "Tomado"
}
```

**Resultado esperado**

Status registrado com sucesso

### CT02 — Partição P2: Status válido — Pular

```json
{
  "medicamentoId": 16,
  "status": "Pular"
}
```

**Resultado esperado**

Status registrado com sucesso

### CT03 — Partição P3: Status inválido

```json
{
  "medicamentoId": 16,
  "status": "Atrasado"
}
```

**Resultado esperado**

Status deve ser Tomado ou Pular

### CT04 — Partição P4: Campo obrigatório ausente

```json
{
  "medicamentoId": 16
}
```

**Resultado esperado**

medicamentoId e status são obrigatórios

### CT05 — Partição P5: Medicamento inexistente ou não autorizado

```json
{
  "medicamentoId": 9999,
  "status": "Tomado"
}
```

**Resultado esperado**

Medicamento não encontrado ou acesso não autorizado.

# Documentação do teste API01 — Registro de Status da Notificação

## Endpoint

POST /notificacoes/status

## Descrição

Responsável por registrar no histórico do usuário o status de administração de um medicamento, informando se ele foi marcado como “Tomado” ou “Pular”.

Esta rota é protegida por autenticação. Para utilizá-la, é necessário enviar um token Bearer válido no cabeçalho Authorization.

## Requisição

### Headers

| Chave | Valor |
|---|---|
| Content-Type | application/json |
| Authorization | Bearer token_jwt |

### Body

```json
{
  "medicamentoId": "number",
  "status": "Tomado ou Pular"
}
```

## Exemplo de requisição

```json
{
  "medicamentoId": 16,
  "status": "Tomado"
}
```

## Respostas previstas

### 200 — Status registrado com sucesso

```json
{
  "mensagem": "Status registrado com sucesso",
  "registro": {
    "id": 1,
    "usuario_id": 1,
    "medicamento_id": 1,
    "medicamento": "Nome do medicamento",
    "data": "data registrada pelo sistema",
    "hora": "hora registrada pelo sistema",
    "status": "Tomado"
  }
}
```

### 400 — Campos obrigatórios não informados

```json
{
  "mensagem": "medicamentoId e status são obrigatórios"
}
```

### 400 — Status inválido

```json
{
  "mensagem": "Status deve ser Tomado ou Pular"
}
```

### 404 — Medicamento não encontrado ou acesso não autorizado

```json
{
  "mensagem": "Medicamento não encontrado ou acesso não autorizado"
}
```

### 401 — Token não fornecido

```json
{
  "mensagem": "Acesso negado. Token não fornecido."
}
```

### 401 — Formato de token inválido

```json
{
  "mensagem": "Formato de token inválido."
}
```

### 401 — Token inválido ou expirado

```json
{
  "mensagem": "Token inválido ou expirado."
}
```

### 500 — Erro ao registrar status

```json
{
  "mensagem": "Erro ao registrar status"
}
```

## Observação

Os exemplos de resposta representam o formato esperado conforme o comportamento atual da API. Como o projeto ainda está em desenvolvimento, os valores de `id`, `usuario_id`, `medicamento_id`, `data`, `hora` e `medicamento` podem variar conforme os dados cadastrados no banco de testes.

# Implementação no Postman (TESTE API01)

## POST http://localhost:3000/notificacoes/status

## Configuração padrão da requisição

### Headers

| Key | Value |
|---|---|
| Content-Type | application/json |
| Authorization | Bearer token_jwt |

## Autenticação

Aplicável. Esta rota exige autenticação por Bearer Token.

Para obter o token, deve ser realizada uma requisição prévia para:

POST http://localhost:3000/login

Após o login, o token retornado deve ser copiado e informado no header Authorization da requisição, no formato:

Bearer token_jwt

Também é necessário possuir um medicamento cadastrado para o usuário autenticado. O medicamentoId utilizado nos testes deve corresponder ao id real de um medicamento retornado pela rota GET /medicamentos.

## Caso de Teste 01 — Status válido: Tomado

### Body (Request)

```json
{
  "medicamentoId": 16,
  "status": "Tomado"
}
```

### Testes (Postman - Tests)

```javascript
pm.test("Status code deve ser 200", function () {
    pm.response.to.have.status(200);
});

pm.test("Mensagem de sucesso", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Status registrado com sucesso");
});

pm.test("Registro deve conter status Tomado", function () {
    var json = pm.response.json();
    pm.expect(json.registro.status).to.eql("Tomado");
});

pm.test("Registro deve conter medicamentoId informado", function () {
    var json = pm.response.json();
    pm.expect(json.registro.medicamento_id).to.eql(16);
});
```

## Caso de Teste 02 — Status válido: Pular

### Body (Request)

```json
{
  "medicamentoId": 16,
  "status": "Pular"
}
```

### Testes (Postman - Tests)

```javascript
pm.test("Status code deve ser 200", function () {
    pm.response.to.have.status(200);
});

pm.test("Mensagem de sucesso", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Status registrado com sucesso");
});

pm.test("Registro deve conter status Pular", function () {
    var json = pm.response.json();
    pm.expect(json.registro.status).to.eql("Pular");
});
```

## Caso de Teste 03 — Status inválido

### Body (Request)

```json
{
  "medicamentoId": 16,
  "status": "Atrasado"
}
```

### Testes (Postman - Tests)

```javascript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});

pm.test("Mensagem de erro para status inválido", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Status deve ser Tomado ou Pular");
});
```

## Caso de Teste 04 — Campo obrigatório ausente

### Body (Request)

```json
{
  "medicamentoId": 16
}
```

### Testes (Postman - Tests)

```javascript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});

pm.test("Mensagem de campos obrigatórios", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("medicamentoId e status são obrigatórios");
});
```

## Caso de Teste 05 — Medicamento inexistente

### Body (Request)

```json
{
  "medicamentoId": 9999,
  "status": "Tomado"
}
```

### Testes (Postman - Tests)

```javascript
pm.test("Status code deve ser 404", function () {
    pm.response.to.have.status(404);
});

pm.test("Mensagem de medicamento não encontrado ou não autorizado", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Medicamento não encontrado ou acesso não autorizado");
});
```

# Relatório de Execução de Testes — API01 de Registro de Status da Notificação

## Endpoint testado

POST /notificacoes/status

## Ambiente de testes

Ferramenta: Postman  
Ambiente: Local (localhost)  
Base URL: http://localhost:3000  
Autenticação: Bearer Token  
Data de execução: 02/06/2026  

## Casos de Teste e Evidências

### CT01 — Status válido: Tomado

Resultado esperado: 200 — Status registrado com sucesso  
Resultado obtido: 200 — Status registrado com sucesso  
Status: Aprovado  

Evidência (Response Body - Postman)

```json
{
  "mensagem": "Status registrado com sucesso",
  "registro": {
    "id": 6,
    "usuario_id": 6,
    "medicamento_id": 16,
    "medicamento": "teste",
    "data": "02/06/2026",
    "hora": "15:09:33",
    "status": "Tomado"
  }
}
```

### CT02 — Status válido — Pular

Resultado esperado: 200 — Status registrado com sucesso  
Resultado obtido: 200 — Status registrado com sucesso  
Status: Aprovado  

Evidência (Response Body - Postman)

```json
{
    "mensagem": "Status registrado com sucesso",
    "registro": {
        "id": 7,
        "usuario_id": 6,
        "medicamento_id": 16,
        "medicamento": "teste",
        "data": "02/06/2026",
        "hora": "15:19:49",
        "status": "Pular"
    }
}
```

### CT03 — Status inválido

Resultado esperado: 400 — Status deve ser Tomado ou Pular  
Resultado obtido: 400 — Status deve ser Tomado ou Pular  
Status: Aprovado  

Evidência (Response Body - Postman)

```json
{
  "mensagem": "Status deve ser Tomado ou Pular"
}
```

### CT04 — Campo obrigatório ausente

Resultado esperado: 400 — medicamentoId e status são obrigatórios  
Resultado obtido: 400 — medicamentoId e status são obrigatórios  
Status: Aprovado  

Evidência (Response Body - Postman)

```json
{
  "mensagem": "medicamentoId e status são obrigatórios"
}
```

### CT05 — Medicamento inexistente

Resultado esperado: 404 — Medicamento não encontrado ou acesso não autorizado  
Resultado obtido: 404 — Medicamento não encontrado ou acesso não autorizado  
Status: Aprovado  

Evidência (Response Body - Postman)

```json
{
  "mensagem": "Medicamento não encontrado ou acesso não autorizado"
}
```

# TESTE DE API02 - Consulta de Histórico (Matheus Alves Abreu)

# Modelagem do teste API02 — Consulta de Histórico

## Modelagem de Teste de API — Particionamento de Equivalência

## Endpoint

GET /historico

## Partições de Equivalência — Consulta de Histórico

| Índice | Partição | Descrição | Resultado Esperado |
|---|---|---|---|
| P1 | Consulta válida com histórico existente | Requisição com token Bearer válido de um usuário que possui registros no histórico | Lista de registros de histórico retornada com sucesso |
| P2 | Consulta válida sem histórico existente | Requisição com token Bearer válido de um usuário que não possui registros no histórico | Nenhum registro de administração encontrado |
| P3 | Token não fornecido | Requisição enviada sem o cabeçalho Authorization | Acesso negado. Token não fornecido. |
| P4 | Token inválido ou expirado | Requisição enviada com Authorization no formato Bearer, porém com token inválido ou expirado | Token inválido ou expirado. |

## Casos de teste

### CT06 — Partição P1: Consulta válida com histórico existente

```http
GET /historico
Authorization: Bearer token_valido
```

**Resultado esperado**

Lista de registros de histórico retornada com sucesso.

### CT07 — Partição P2: Consulta válida sem histórico existente

```http
GET /historico
Authorization: Bearer token_valido_de_usuario_sem_historico
```

**Resultado esperado**

Nenhum registro de administração encontrado.

### CT08 — Partição P3: Token não fornecido

```http
GET /historico
```

**Resultado esperado**

Acesso negado. Token não fornecido.

### CT09 — Partição P4: Token inválido ou expirado

```http
GET /historico
Authorization: Bearer token_invalido
```

**Resultado esperado**

Token inválido ou expirado.

# Documentação do teste API02 — Consulta de Histórico
## Endpoint

GET /historico

## Descrição

Responsável por consultar os registros de administração de medicamentos do usuário autenticado.

Esta rota retorna o histórico vinculado ao usuário logado, incluindo informações como medicamento, data, hora e status da administração. A rota é protegida por autenticação, portanto é necessário enviar um token Bearer válido no cabeçalho Authorization.

## Requisição

### Headers

| Chave | Valor |
|---|---|
| Content-Type | application/json |
| Authorization | Bearer token_jwt |

### Body

Não aplicável.

Por se tratar de uma requisição GET, os dados são enviados apenas pelo cabeçalho da requisição, utilizando o token de autenticação do usuário.

## Exemplo de requisição

```http
GET /historico
Authorization: Bearer token_jwt
```

## Respostas previstas

### 200 — Histórico retornado com sucesso

```json
[
  {
    "id": 1,
    "usuario_id": 1,
    "medicamento_id": 1,
    "medicamento": "Nome do medicamento",
    "data": "data registrada pelo sistema",
    "hora": "hora registrada pelo sistema",
    "status": "Tomado"
  }
]
```

### 404 — Nenhum registro de administração encontrado

```json
{
  "mensagem": "Nenhum registro de administração encontrado"
}
```

### 401 — Token não fornecido

```json
{
  "mensagem": "Acesso negado. Token não fornecido."
}
```

### 401 — Formato de token inválido

```json
{
  "mensagem": "Formato de token inválido."
}
```

### 401 — Token inválido ou expirado

```json
{
  "mensagem": "Token inválido ou expirado."
}
```

### 500 — Erro ao listar histórico

```json
{
  "mensagem": "Erro ao listar histórico"
}
```

# Implementação no Postman (TESTE API02)

## GET http://localhost:3000/historico

## Configuração padrão da requisição

### Headers

| Key | Value |
|---|---|
| Content-Type | application/json |
| Authorization | Bearer token_jwt |

## Autenticação

Aplicável. Esta rota exige autenticação por Bearer Token.

Para obter o token, deve ser realizada uma requisição prévia para:

POST http://localhost:3000/login

Após o login, o token retornado deve ser copiado e informado no header Authorization da requisição, no formato:

Bearer token_jwt

Por se tratar de uma requisição GET, não é necessário enviar Body na requisição.

## Caso de Teste 06 — Consulta com histórico existente

### Body (Request)

Não aplicável.

### Configuração específica

Utilizar um token Bearer válido de um usuário que possui registros no histórico.

### Testes (Postman - Tests)

```javascript
pm.test("Status code deve ser 200", function () {
    pm.response.to.have.status(200);
});

pm.test("Resposta deve ser uma lista de registros", function () {
    var json = pm.response.json();
    pm.expect(json).to.be.an("array");
});

pm.test("Registro deve conter campos do histórico", function () {
    var json = pm.response.json();
    pm.expect(json[0]).to.have.property("id");
    pm.expect(json[0]).to.have.property("usuario_id");
    pm.expect(json[0]).to.have.property("medicamento_id");
    pm.expect(json[0]).to.have.property("medicamento");
    pm.expect(json[0]).to.have.property("data");
    pm.expect(json[0]).to.have.property("hora");
    pm.expect(json[0]).to.have.property("status");
});
```

## Caso de Teste 07 — Consulta sem histórico existente

### Body (Request)

Não aplicável.

### Configuração específica

Utilizar um token Bearer válido de um usuário que não possui registros no histórico.

### Testes (Postman - Tests)

```javascript
pm.test("Status code deve ser 404", function () {
    pm.response.to.have.status(404);
});

pm.test("Mensagem de histórico não encontrado", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Nenhum registro de administração encontrado");
});
```

## Caso de Teste 08 — Token não fornecido

### Body (Request)

Não aplicável.

### Configuração específica

Remover o header Authorization da requisição.

### Testes (Postman - Tests)

```javascript
pm.test("Status code deve ser 401", function () {
    pm.response.to.have.status(401);
});

pm.test("Mensagem de token não fornecido", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Acesso negado. Token não fornecido.");
});
```

## Caso de Teste 09 — Token inválido

### Body (Request)

Não aplicável.

### Configuração específica

Utilizar o header Authorization com um token inválido, mantendo o formato Bearer.

Exemplo:

```text
Authorization: Bearer token_invalido
```

### Testes (Postman - Tests)

```javascript
pm.test("Status code deve ser 401", function () {
    pm.response.to.have.status(401);
});

pm.test("Mensagem de token inválido ou expirado", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Token inválido ou expirado.");
});
```

# Relatório de Execução de Testes — API02 de Consulta de Histórico

## Endpoint testado

GET /historico

## Ambiente de testes

Ferramenta: Postman  
Ambiente: Local (localhost)  
Base URL: http://localhost:3000  
Autenticação: Bearer Token  
Data de execução: 02/06/2026  

## Casos de Teste e Evidências

### CT06 — Consulta com histórico existente

Resultado esperado: 200 — Lista de registros de histórico retornada com sucesso  
Resultado obtido: 200 — Lista de registros de histórico retornada com sucesso  
Status: Aprovado  

Evidência (Response Body - Postman)

```json
[
    {
        "id": 2,
        "usuario_id": 6,
        "medicamento_id": 16,
        "medicamento": "teste",
        "data": "01/06/2026",
        "hora": "14:09:23",
        "status": "Tomado"
    },
    {
        "id": 3,
        "usuario_id": 6,
        "medicamento_id": 17,
        "medicamento": "teste 2",
        "data": "01/06/2026",
        "hora": "14:12:23",
        "status": "Pular"
    },
    {
        "id": 4,
        "usuario_id": 6,
        "medicamento_id": 16,
        "medicamento": "teste",
        "data": "01/06/2026",
        "hora": "15:04:11",
        "status": "Tomado"
    },
    {
        "id": 5,
        "usuario_id": 6,
        "medicamento_id": 16,
        "medicamento": "teste",
        "data": "01/06/2026",
        "hora": "15:14:40",
        "status": "Tomado"
    },
    {
        "id": 6,
        "usuario_id": 6,
        "medicamento_id": 16,
        "medicamento": "teste",
        "data": "02/06/2026",
        "hora": "15:09:33",
        "status": "Tomado"
    },
    {
        "id": 7,
        "usuario_id": 6,
        "medicamento_id": 16,
        "medicamento": "teste",
        "data": "02/06/2026",
        "hora": "15:19:49",
        "status": "Pular"
    }
]
```
### CT07 — Consulta sem histórico existente

Resultado esperado: 404 — Nenhum registro de administração encontrado  
Resultado obtido: 404 — Nenhum registro de administração encontrado  
Status: Aprovado  

Evidência (Response Body - Postman)

```json
{
  "mensagem": "Nenhum registro de administração encontrado"
}
```

### CT08 — Token não fornecido

Resultado esperado: 401 — Acesso negado. Token não fornecido.  
Resultado obtido: 401 — Acesso negado. Token não fornecido.  
Status: Aprovado  

Evidência (Response Body - Postman)

```json
{
  "mensagem": "Acesso negado. Token não fornecido."
}
```
### CT09 — Token inválido

Resultado esperado: 401 — Token inválido ou expirado.  
Resultado obtido: 401 — Token inválido ou expirado.  
Status: Aprovado  

Evidência (Response Body - Postman)

```json
{
  "mensagem": "Token inválido ou expirado."
}
```