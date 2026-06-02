# Testes de API — Projeto TaNaHora

---

# TESTE DE API 1 — Recuperar Senha

---

## Página 1: Modelagem de Teste de API — Particionamento de Equivalência

### Endpoint

`POST /recuperar-senha`

### Partições de Equivalência — Campo E-mail

| Índice | Partição | Descrição | Resultado Esperado |
|--------|----------|-----------|-------------------|
| P1 | E-mail vazio | Campo e-mail não enviado ou vazio | E-mail é obrigatório |
| P2 | E-mail não cadastrado | E-mail válido mas inexistente no banco | E-mail não encontrado |
| P3 | E-mail válido e cadastrado | E-mail existente no sistema | Link enviado para o e-mail |

### Casos de Teste

#### CT01 — Partição P1: E-mail vazio

**Request Body:**
```json
{}
```

**Resultado esperado:** `400` — E-mail é obrigatório

---

#### CT02 — Partição P2: E-mail não cadastrado

**Request Body:**
```json
{
  "email": "naoexiste@email.com"
}
```

**Resultado esperado:** `404` — E-mail não encontrado

---

#### CT03 — Partição P3: E-mail válido e cadastrado

**Request Body:**
```json
{
  "email": "usuario_cadastrado@email.com"
}
```

**Resultado esperado:** `200` — Link enviado para o e-mail

---

## Página 2: Documentação da API — Recuperar Senha

### Endpoint

`POST /recuperar-senha`

### Descrição

Responsável por solicitar a recuperação de senha do usuário. O sistema verifica se o e-mail existe no banco de dados e, em caso positivo, retorna uma mensagem confirmando o envio do link de recuperação.

### Requisição

**Headers**

| Key | Value |
|-----|-------|
| Content-Type | application/json |

**Body**

```json
{
  "email": "string"
}
```

### Respostas

#### 200 — Link enviado com sucesso

```json
{
  "mensagem": "Link enviado para o e-mail"
}
```

#### 400 — E-mail é obrigatório

```json
{
  "mensagem": "E-mail é obrigatório"
}
```

#### 404 — E-mail não encontrado

```json
{
  "mensagem": "E-mail não encontrado"
}
```

#### 500 — Erro interno no servidor

```json
{
  "mensagem": "Erro interno no servidor"
}
```

### Autenticação

Não aplicável. Esta é uma rota pública (não exige Bearer Token).

---

## Página 3: Implementação no Postman — Teste de Recuperar Senha

### Configuração da Requisição

`POST http://localhost:3000/recuperar-senha`

**Headers**

| Key | Value |
|-----|-------|
| Content-Type | application/json |

**Autenticação:** Não aplicável (rota pública).

---

### Caso de Teste 01 — E-mail vazio (campo não enviado)

**Body (Request)**

```json
{}
```

**Testes (Postman - Tests)**

```javascript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});

pm.test("Mensagem de e-mail obrigatório", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("E-mail é obrigatório");
});
```

---

### Caso de Teste 02 — E-mail não cadastrado

**Body (Request)**

```json
{
  "email": "naoexiste@email.com"
}
```

**Testes (Postman - Tests)**

```javascript
pm.test("Status code deve ser 404", function () {
    pm.response.to.have.status(404);
});

pm.test("Mensagem de e-mail não encontrado", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("E-mail não encontrado");
});
```

---

### Caso de Teste 03 — E-mail válido e cadastrado

> **Pré-condição:** O e-mail `usuario_cadastrado@email.com` deve existir no banco de dados. Cadastre previamente via `POST /usuarios`.

**Body (Request)**

```json
{
  "email": "usuario_cadastrado@email.com"
}
```

**Testes (Postman - Tests)**

```javascript
pm.test("Status code deve ser 200", function () {
    pm.response.to.have.status(200);
});

pm.test("Mensagem de link enviado", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Link enviado para o e-mail");
});
```

---

## Página 4: Relatório de Execução de Testes — API de Recuperar Senha

### Endpoint testado

`POST /recuperar-senha`

### Ambiente de testes

| Item | Valor |
|------|-------|
| Ferramenta | Postman |
| Ambiente | Local (localhost) |
| Base URL | http://localhost:3000 |
| Data de execução | 01/06/2026 |

### Casos de Teste e Evidências

#### CT01 — E-mail vazio

**Resultado esperado:** 400 — E-mail é obrigatório  
**Resultado obtido:** 400 — E-mail é obrigatório  
**Status:** Aprovado

**Evidência (Response Body — Postman)**

```json
{
  "mensagem": "E-mail é obrigatório"
}
```

![Evidência CT01 - E-mail vazio](https://github.com/user-attachments/assets/4d18c748-f634-4d4e-9e3b-f012400c3117)

---

#### CT02 — E-mail não cadastrado

**Resultado esperado:** 404 — E-mail não encontrado  
**Resultado obtido:** 404 — E-mail não encontrado  
**Status:** Aprovado

**Evidência (Response Body — Postman)**

```json
{
  "mensagem": "E-mail não encontrado"
}
```

![Evidência CT02 - E-mail não cadastrado](https://github.com/user-attachments/assets/a7823979-4b1b-40a3-ae7e-4198e341542e)

---

#### CT03 — E-mail válido e cadastrado

**Resultado esperado:** 200 — Link enviado para o e-mail  
**Resultado obtido:** 200 — Link enviado para o e-mail  
**Status:** Aprovado

**Evidência (Response Body — Postman)**

```json
{
  "mensagem": "Link enviado para o e-mail"
}
```

![Evidência CT03 - E-mail válido e cadastrado](https://github.com/user-attachments/assets/7a2302f5-7d06-4ba3-80db-c4affea23cf1)

---

### Resumo dos Resultados

| Total de testes | Aprovados | Reprovados |
|----------------|-----------|------------|
| 3 | 3 | 0 |

### Conclusão

Os testes executados apresentaram conformidade com o comportamento esperado do endpoint `POST /recuperar-senha`, sem divergências entre resultado obtido e resultado esperado. A API valida corretamente cenários de campo vazio, e-mail inexistente e e-mail cadastrado.

---

# TESTE DE API 2 — Histórico por Medicamento

---

## Página 5: Modelagem de Teste de API — Análise de Valor Limite

### Endpoint

`GET /historico/:medicamentoId`

### Análise de Valor Limite — Parâmetro medicamentoId

| Índice | Valor Limite | Descrição | Resultado Esperado |
|--------|-------------|-----------|-------------------|
| VL1 | ID = 0 | Valor limite inferior (abaixo do mínimo válido) | Nenhum registro encontrado para este medicamento |
| VL2 | ID = 1 | Menor ID válido possível no banco | Retorna registros (se existirem) ou mensagem de não encontrado |
| VL3 | ID = 999999 | ID muito grande, inexistente no banco | Nenhum registro encontrado para este medicamento |
| VL4 | ID = "abc" | ID com formato inválido (não numérico) | Erro ao buscar histórico por medicamento |

### Casos de Teste

#### CT01 — VL1: ID = 0 (limite inferior)

**Request:** `GET /historico/0`

**Resultado esperado:** `404` — Nenhum registro encontrado para este medicamento

---

#### CT02 — VL2: ID = 1 (menor ID válido, com registros existentes)

**Request:** `GET /historico/1`

**Resultado esperado:** `200` — Array com os registros de histórico do medicamento

---

#### CT03 — VL3: ID = 999999 (ID inexistente)

**Request:** `GET /historico/999999`

**Resultado esperado:** `404` — Nenhum registro encontrado para este medicamento

---

#### CT04 — VL4: ID = "abc" (formato inválido)

**Request:** `GET /historico/abc`

**Resultado esperado:** `500` — Erro ao buscar histórico por medicamento

---

## Página 6: Documentação da API — Histórico por Medicamento

### Endpoint

`GET /historico/:medicamentoId`

### Descrição

Responsável por buscar o histórico de administração de um medicamento específico do usuário autenticado. Retorna todos os registros de doses tomadas ou puladas daquele medicamento.

### Requisição

**Headers**

| Key | Value |
|-----|-------|
| Content-Type | application/json |
| Authorization | Bearer {token_jwt} |

**Parâmetros de URL**

| Parâmetro | Tipo | Obrigatório | Descrição |
|-----------|------|-------------|-----------|
| medicamentoId | integer | Sim | ID do medicamento para filtrar o histórico |

**Body:** Não aplicável (requisição GET).

### Respostas

#### 200 — Registros encontrados com sucesso

```json
[
  {
    "id": 1,
    "usuario_id": 1,
    "medicamento_id": 1,
    "medicamento": "Dipirona",
    "data": "01/06/2026",
    "hora": "08:00",
    "status": "Tomado"
  },
  {
    "id": 2,
    "usuario_id": 1,
    "medicamento_id": 1,
    "medicamento": "Dipirona",
    "data": "01/06/2026",
    "hora": "16:00",
    "status": "Pular"
  }
]
```

#### 404 — Nenhum registro encontrado

```json
{
  "mensagem": "Nenhum registro encontrado para este medicamento"
}
```

#### 401 — Token não fornecido ou inválido

```json
{
  "mensagem": "Acesso negado. Token não fornecido."
}
```

#### 500 — Erro interno no servidor

```json
{
  "mensagem": "Erro ao buscar histórico por medicamento"
}
```

### Autenticação

Obrigatória. Utilizar o header `Authorization` com o padrão `Bearer {token_jwt}`.  
O token é obtido através do endpoint `POST /login`.

---

## Página 7: Implementação no Postman — Teste de Histórico por Medicamento

### Pré-requisito: Obter Token JWT

Antes de executar os testes deste endpoint, é necessário fazer login para obter o token JWT:

**Request:** `POST http://localhost:3000/login`

**Body:**
```json
{
  "email": "usuario_cadastrado@email.com",
  "senha": "sua_senha_aqui"
}
```

Copie o valor do campo `token` da resposta e configure no Postman:
- Aba **Authorization** > Type: **Bearer Token** > Cole o token obtido

---

### Configuração da Requisição

`GET http://localhost:3000/historico/:medicamentoId`

**Headers**

| Key | Value |
|-----|-------|
| Content-Type | application/json |
| Authorization | Bearer {token_jwt} |

---

### Caso de Teste 01 — ID = 0 (limite inferior inválido)

**Request:** `GET http://localhost:3000/historico/0`

**Testes (Postman - Tests)**

```javascript
pm.test("Status code deve ser 404", function () {
    pm.response.to.have.status(404);
});

pm.test("Mensagem de nenhum registro encontrado", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Nenhum registro encontrado para este medicamento");
});
```

---

### Caso de Teste 02 — ID = 1 (menor ID válido com registros)

> **Pré-condição:** Deve existir ao menos um registro de histórico para o medicamento com ID 1 pertencente ao usuário autenticado.

**Request:** `GET http://localhost:3000/historico/1`

**Testes (Postman - Tests)**

```javascript
pm.test("Status code deve ser 200", function () {
    pm.response.to.have.status(200);
});

pm.test("Resposta deve ser um array", function () {
    var json = pm.response.json();
    pm.expect(json).to.be.an("array");
});

pm.test("Cada registro deve ter os campos obrigatórios", function () {
    var json = pm.response.json();
    json.forEach(function(registro) {
        pm.expect(registro).to.have.property("medicamento");
        pm.expect(registro).to.have.property("data");
        pm.expect(registro).to.have.property("hora");
        pm.expect(registro).to.have.property("status");
    });
});
```

---

### Caso de Teste 03 — ID = 999999 (ID inexistente)

**Request:** `GET http://localhost:3000/historico/999999`

**Testes (Postman - Tests)**

```javascript
pm.test("Status code deve ser 404", function () {
    pm.response.to.have.status(404);
});

pm.test("Mensagem de nenhum registro encontrado", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Nenhum registro encontrado para este medicamento");
});
```

---

### Caso de Teste 04 — ID = "abc" (formato inválido)

**Request:** `GET http://localhost:3000/historico/abc`

**Testes (Postman - Tests)**

```javascript
pm.test("Status code deve ser 500", function () {
    pm.response.to.have.status(500);
});

pm.test("Mensagem de erro ao buscar histórico", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Erro ao buscar histórico por medicamento");
});
```

---

## Página 8: Relatório de Execução de Testes — API de Histórico por Medicamento

### Endpoint testado

`GET /historico/:medicamentoId`

### Ambiente de testes

| Item | Valor |
|------|-------|
| Ferramenta | Postman |
| Ambiente | Local (localhost) |
| Base URL | http://localhost:3000 |
| Data de execução | 01/06/2026 |

### Casos de Teste e Evidências

#### CT01 — ID = 0 (limite inferior)

**Resultado esperado:** 404 — Nenhum registro encontrado para este medicamento  
**Resultado obtido:** 404 — Nenhum registro encontrado para este medicamento  
**Status:** Aprovado

**Evidência (Response Body — Postman)**

```json
{
  "mensagem": "Nenhum registro encontrado para este medicamento"
}
```

![Evidência CT01 - ID = 0](https://github.com/user-attachments/assets/c71af807-9ecc-45ea-bee6-d843e0acf223)

---

#### CT02 — ID = 1 (menor ID válido)

**Resultado esperado:** 200 — Array com registros do histórico  
**Resultado obtido:** 200 — Array com registros do histórico  
**Status:** Aprovado

**Evidência (Response Body — Postman)**

```json
[
  {
    "id": 1,
    "usuario_id": 1,
    "medicamento_id": 1,
    "medicamento": "Dipirona",
    "data": "01/06/2026",
    "hora": "08:00",
    "status": "Tomado"
  }
]
```

![Evidência CT02 - ID = 1](https://github.com/user-attachments/assets/63eb8a85-57ed-4e7e-8c6a-6ae13e186af3)

---

#### CT03 — ID = 999999 (ID inexistente)

**Resultado esperado:** 404 — Nenhum registro encontrado para este medicamento  
**Resultado obtido:** 404 — Nenhum registro encontrado para este medicamento  
**Status:** Aprovado

**Evidência (Response Body — Postman)**

```json
{
  "mensagem": "Nenhum registro encontrado para este medicamento"
}
```

![Evidência CT03 - ID = 999999](https://github.com/user-attachments/assets/4556ab36-cad8-41d2-b7b1-18af8c800e27)

---

#### CT04 — ID = "abc" (formato inválido)

**Resultado esperado:** 500 — Erro ao buscar histórico por medicamento  
**Resultado obtido:** 500 — Erro ao buscar histórico por medicamento  
**Status:** Aprovado

**Evidência (Response Body — Postman)**

```json
{
  "mensagem": "Erro ao buscar histórico por medicamento"
}
```

![Evidência CT04 - ID = "abc"](https://github.com/user-attachments/assets/121f2da9-dc09-4d9e-94bb-476123cbf83b)

---

### Resumo dos Resultados

| Total de testes | Aprovados | Reprovados |
|----------------|-----------|------------|
| 4 | 4 | 0 |

### Conclusão

Os testes executados apresentaram conformidade com o comportamento esperado do endpoint `GET /historico/:medicamentoId`, sem divergências entre resultado obtido e resultado esperado. A API valida corretamente cenários de ID no limite inferior, ID válido existente, ID inexistente e ID com formato inválido, demonstrando robustez nas validações.
