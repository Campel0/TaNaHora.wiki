# Teste de API – Cadastro de Medicamento

**Endpoint:**

```http
POST /medicamentos
```

**Objetivo:**

Validar o funcionamento do cadastro de medicamentos, verificando o comportamento da API para entradas válidas e inválidas.

---

# Teste – Partição de Equivalência

## Partições de Equivalência


| Índice | Partição | Descrição | Resultado Esperado |
|----------|----------|----------|----------|
| P1 | Dados válidos | Todos os campos preenchidos corretamente | Cadastro realizado |
| P2 | Nome vazio | Campo nome não informado | Erro de validação |
| P3 | Dosagem vazia | Campo dosagem não informado | Erro de validação |
| P4 | Intervalo vazio| Campo intervalo não informado | Erro de validação |
| P5 | Hora inicial vazia | Campo horaInicio não informado | Erro de validação |

---

## Casos de Teste

### CT01 – Cadastro válido

### Requisição

```json
{
  "nome": "Dipirona",
  "dosagem": "500mg",
  "intervalo": 6,
  "horaInicio": "08:00"
}
```

### Resultado Esperado

```text
Medicamento cadastrado com sucesso.
```

---

### CT02 – Nome vazio

### Requisição

```json
{
  "nome": "",
  "dosagem": "500mg",
  "intervalo": 6,
  "horaInicio": "08:00"
}
```

### Resultado Esperado

```text
Nome, dosagem, intervalo e horário inicial são obrigatórios.
```

---

### CT03 – Dosagem vazia

### Requisição

```json
{
  "nome": "Dipirona",
  "dosagem": "",
  "intervalo": 6,
  "horaInicio": "08:00"
}
```

### Resultado Esperado

```text
Nome, dosagem, intervalo e horário inicial são obrigatórios.
```

---

### CT04 – Intervalo vazio

### Requisição

```json
{
  "nome": "Dipirona",
  "dosagem": "500mg",
  "intervalo": 0,
  "horaInicio": "8:00"
}
```

### Resultado Esperado

```text
Nome, dosagem, intervalo e horário inicial são obrigatórios.
```

---

### CT05 – Hora inicial vazia

### Requisição

```json
{
  "nome": "Dipirona",
  "dosagem": "500mg",
  "intervalo": 6,
  "horaInicio": ""
}
```

### Resultado Esperado

```text
Nome, dosagem, intervalo e horário inicial são obrigatórios.
```

---

# Documentação da API

## Endpoint

```http
POST /medicamentos
```

## Descrição

Realiza o cadastro de um medicamento para o usuário autenticado.

## Headers

| Chave | Valor |
|---------|---------|
| Content-Type | application/json |
| Authorization | Bearer Token |

## Body

```json
{
  "nome": "string",
  "dosagem": "string",
  "intervalo": "number",
  "horaInicio": "HH:mm"
}
```

## 201 - Resposta de Sucesso

```json
{
  "mensagem": "Medicamento cadastrado com sucesso"
}
```

## 404 - Resposta de Erro

```json
{
  "mensagem": "Nome, dosagem, intervalo e horário inicial são obrigatórios"
}
```

---

# Implementação do Teste no Postman

### URL

```http
http://localhost:3000/medicamentos
```

### Headers

| Key | Value |
|---------|---------|
| Content-Type | application/json |
| Authorization | Bearer TOKEN_JWT |



### CT01 – Cadastro Válido - Sucesso

## Body Request

```json
{
  "nome": "Paracetamol",
  "dosagem": "50mg",
  "intervalo": 6,
  "horaInicio": "08:00"
}
```

## Testes (Postman - Tests)

```javascript
pm.test("Successful POST request", function () {
    pm.expect(pm.response.code).to.be.oneOf([200, 201]);
});
```

### CT02 - Nome vazio - inválido

## Body Request

```json
{
  "nome": "",
  "dosagem": "500mg",
  "intervalo": 6,
  "horaInicio": "08:00"
}
```

## Testes (Postman - Tests)

pm.test("Successful POST request", function () {
    pm.expect(pm.response.code).to.be.oneOf([200, 201]);
});

### CT03 - Dosagem vazia - Inválida

## Body Request

```json
{
  "nome": "Dipirona",
  "dosagem": "",
  "intervalo": 6,
  "horaInicio": "08:00"
}
```

## Testes (Postman - Tests)

pm.test("Successful POST request", function () {
    pm.expect(pm.response.code).to.be.oneOf([200, 201]);
});

### CT04 - Intervalo Vazio - Inválido

## Body Request

```json
{
  "nome": "Dipirona",
  "dosagem": "500mg",
  "intervalo": 0,
  "horaInicio": "8:00"
}
```

## Testes (Postman - Tests)

pm.test("Successful POST request", function () {
    pm.expect(pm.response.code).to.be.oneOf([200, 201]);
});

### CT05 - Horário de início vazio - Inválido

## Body Request

```json
{
  "nome": "Dipirona",
  "dosagem": "500mg",
  "intervalo": 6,
  "horaInicio": ""
}
```

## Testes (Postman - Tests)

pm.test("Successful POST request", function () {
    pm.expect(pm.response.code).to.be.oneOf([200, 201]);
});


# Relatório de Execução de Testes — API de Cadastro de medicamento

### Endpoint testado

```http
POST /medicamentos
```

Ambiente de testes
Ferramenta: Postman
Ambiente: Local (localhost)
Base URL: http://localhost:3000
Data de execução: 30/05/2026

### Casos de Teste e Evidências

* CT01 — CT01 – Cadastro válido
* Resultado esperado: 201 — Cadastrado com sucesso
* Resultado obtido: 201 — Cadastrado com sucesso
* Status: Aprovado

Evidência (Response Body - Postman)

```json
{
    "mensagem": "Medicamento cadastrado com sucesso",
    "medicamento": {
        "id": 22,
        "usuario_id": 5,
        "nome": "Paracetamol",
        "dosagem": "50mg",
        "intervalo": "6",
        "hora_inicio": "08:00",
        "horarios": []
    }
}
```
* CT02 — Nome vazio
* Resultado esperado: 400 — Nome, dosagem, intervalo e horário inicial são obrigatórios.
* Resultado obtido: 400 — Nome, dosagem, intervalo e horário inicial são obrigatórios.
* Status: Aprovado

Evidência (Response Body - Postman)
```json
{
    "mensagem": "Nome, dosagem, intervalo e horário inicial são obrigatórios"
}
```
* CT03 — Dosagem vazia
* Resultado esperado: 400 — Nome, dosagem, intervalo e horário inicial são obrigatórios.
* Resultado obtido: 400 — Nome, dosagem, intervalo e horário inicial são obrigatórios.
* Status: Aprovado

Evidência (Response Body - Postman)
```json
{
    "mensagem": "Nome, dosagem, intervalo e horário inicial são obrigatórios"
}
```
* CT04 — Intervalo vazio
* Resultado esperado: 400 — Nome, dosagem, intervalo e horário inicial são obrigatórios.
* Resultado obtido: 400 — Nome, dosagem, intervalo e horário inicial são obrigatórios.
* Status: Aprovado

Evidência (Response Body - Postman)
```json
{
    "mensagem": "Nome, dosagem, intervalo e horário inicial são obrigatórios"
}
```
* CT05 — Hora de início vazia
* Resultado esperado: 400 — Nome, dosagem, intervalo e horário inicial são obrigatórios.
* Resultado obtido: 400 — INome, dosagem, intervalo e horário inicial são obrigatórios.
* Status: Aprovado

Evidência (Response Body - Postman)
```json
{
    "mensagem": "Nome, dosagem, intervalo e horário inicial são obrigatórios"
}
```
---

# Resultados

| Caso de Teste | Resultado Esperado | Resultado Obtido | Status |
|--------------|-------------------|------------------|--------|
| CT01 | Cadastro realizado | Cadastro realizado | Aprovado |
| CT02 | Erro de validação | Erro de validação | Aprovado |
| CT03 | Erro de validação | Erro de validação | Aprovado |
| CT04 | Erro de validação | Erro de validação | Aprovado |
| CT05 | Erro de validação | Erro de validação | Aprovado |

---

# Conclusão

Os testes executados demonstraram que a API realiza corretamente a validação dos campos obrigatórios do cadastro de medicamentos. As entradas válidas resultaram em cadastro bem-sucedido, enquanto as entradas inválidas foram rejeitadas conforme esperado.


# Teste de API — Cadastro de Usuário


## Modelagem de Teste — Particionamento de Equivalência

### Endpoint

```http
POST /usuarios
```

### Partições de Equivalência — Cadastro de Usuário

| Índice | Partição | Descrição | Resultado Esperado |
|---------|---------|---------|---------|
| P1 | Dados incompletos | Nome, e-mail ou senha ausentes | Cadastro rejeitado |
| P2 | E-mail já cadastrado | Usuário tenta cadastrar um e-mail existente | Cadastro rejeitado |
| P3 | Dados válidos | Nome, e-mail e senha preenchidos corretamente | Usuário cadastrado com sucesso |

---

## Casos de Teste

### CT01 — Dados incompletos

#### Requisição

```json
{
  "nome": "Saymon",
  "email": "",
  "senha": "123456"
}
```

#### Resultado Esperado

```text
  "mensagem": "Todos os campos são obrigatórios"
```


### CT02 — E-mail já cadastrado

#### Requisição

```json
{
  "nome": "Saymon",
  "email": "saymong714@gmail.com",
  "senha": "123456"
}
```

#### Resultado Esperado

```text
  "mensagem": "Usuário já cadastrado"
```


---

### CT03 — Cadastro válido

#### Requisição

```json
{
  "nome": "Novo Usuário",
  "email": "novo.usuario@email.com",
  "senha": "123456"
}
```

#### Resultado Esperado

```text
  "mensagem": "Usuário cadastrado com sucesso"
```

---
# Documentação da API — Cadastro de Usuário

## Endpoint

```http
POST /usuarios
```

## Descrição

Responsável pelo cadastro de novos usuários no sistema TaNaHora.

---

## Requisição

### Headers

| Chave | Valor |
|---------|---------|
| Content-Type | application/json |

### Body

```json
{
  "nome": "string",
  "email": "string",
  "senha": "string"
}
```

---

## Exemplo de Requisição

```http
POST http://localhost:3000/usuarios
```

```json
{
  "nome": "Saymon",
  "email": "saymong714@gmail.com",
  "senha": "123456"
}
```

---

## Respostas

### 201 — Usuário cadastrado com sucesso

```json
{
  "mensagem": "Usuário cadastrado com sucesso"
}
```

### 400 — Campos obrigatórios ausentes

```json
{
  "mensagem": "Todos os campos são obrigatórios"
}
```

### 409 — Usuário já cadastrado

```json
{
  "mensagem": "Usuário já cadastrado"
}
```

### 500 — Erro interno do servidor

```json
{
  "mensagem": "Erro interno do servidor"
}
```

---


# Implementação do Teste no Postman

## Configuração da Requisição

### Método

```http
POST
```

### URL

```http
http://localhost:3000/usuarios
```

### Headers

| Key | Value |
|---------|---------|
| Content-Type | application/json |

---

## Caso de Teste 01 — Cadastro com sucesso

### Body Request

```json
{
  "nome": "Novo Usuário",
  "email": "novo.usuario@email.com",
  "senha": "123456"
}
```

### Testes (Postman - Tests)

```javascript
pm.test("Status deve ser 201", function () {
    pm.response.to.have.status(201);
});

pm.test("Mensagem de sucesso", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.include("sucesso");
});
```

---

## Caso de Teste 02 — Campos obrigatórios não preenchidos

### Body Request

```json
{
  "nome": "Novo Usuário",
  "email": "",
  "senha": "123456"
}
```

### Testes (Postman - Tests)

```javascript
pm.test("Status deve ser 400", function () {
    pm.response.to.have.status(400);
});
```

---

## Caso de Teste 03 — Usuário já cadastrado

### Body Request

```json
{
  "nome": "Saymon",
  "email": "saymong714@gmail.com",
  "senha": "123456"
}
```

### Testes (Postman - Tests)

```javascript
pm.test("Status deve ser 409", function () {
    pm.response.to.have.status(409);
});
```

---

# Relatório de Execução de Testes — API de Cadastro de Usuário

## Endpoint Testado

```http
POST /usuarios
```

## Ambiente de Testes

| Item | Valor |
|---------|---------|
| Ferramenta | Postman |
| Ambiente | Local |
| URL Base | http://localhost:3000 |
| Data da Execução | 31/05/2026 |

---

### Casos de Teste e Evidências

* CT01 – Dados Incompletos
* Resultado esperado: Todos os campos obrigatórios devem ser preenchidos
* Resultado obtido: Todos os campos obrigatórios devem ser preenchidos
* Status: Aprovado

Evidência (Response Body - Postman)

```json
Todos os campos obrigatórios devem ser preenchidos
```

* CT02 — Email já cadastrado
* Resultado esperado: Este e-mail já está cadastrado
* Resultado obtido: Este e-mail já está cadastrado
* Status: Aprovado

Evidência (Response Body - Postman)
```json
{
    "mensagem": "Este e-mail já está cadastrado"
}
```

* CT03 — Cadastro válido
* Resultado esperado: Cadastro realizado com sucesso
* Resultado obtido: Cadastro realizado com sucesso
* Status: Aprovado

Evidência (Response Body - Postman)
```json
{
    "mensagem": "Cadastro realizado com sucesso",
    "usuario": {
        "id": 15,
        "nome": "Novo Usuário",
        "email": "novoo.usuario@email.com"
    }
}
```

# Resumo dos Resultados

| Total de Testes | Aprovados | Reprovados |
|----------------|------------|------------|
| 3 | 3 | 0 |

---

# Conclusão

Os testes realizados no endpoint **POST /usuarios** demonstraram que o sistema valida corretamente os dados obrigatórios para cadastro, impede registros duplicados e permite o cadastro de novos usuários quando todas as informações são fornecidas corretamente. Os resultados obtidos estão de acordo com os requisitos funcionais definidos para o sistema TaNaHora.



