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

Evidência da execução no Postman:

![Evidência CT01 - Status válido Tomado](
<img width="1438" height="907" alt="image" src="https://github.com/user-attachments/assets/dca1519c-48fa-4b06-8b5e-7de322f0b496" />
)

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

# TESTE DE API02 - Consulta de Histórico (Matheus Alves Abreu)

# Modelagem do teste API02 — Consulta de Histórico

# Documentação do teste API02 — Consulta de Histórico

# Implementação no Postman (TESTE API02)

# Relatório de Execução de Testes — API02 de Consulta de Histórico