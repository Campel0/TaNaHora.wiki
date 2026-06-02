# Documentação, Modelagem e Relatório de Execução de Testes da API (TaNaHora)

Este documento reúne a **Documentação de Referência da API**, a **Modelagem de Testes por Particionamento de Equivalência**, a **Implementação no Postman** e o **Relatório de Execução de Testes** para todos os endpoints do projeto **TaNaHora**.

---

## 👥 1. Cadastro de Usuário (`POST /usuarios`)

### Documentação da API — Cadastro de Usuário

#### Endpoint
`POST /usuarios`

#### Descrição
Responsável pelo cadastro de novos usuários no sistema.

#### Requisição
##### Headers
`Content-Type: application/json`

##### Body
```json
{
  "nome": "string",
  "email": "string",
  "senha": "string"
}
```

#### Respostas

##### 201 — Registrado com sucesso
```json
{
  "mensagem": "Cadastro realizado com sucesso",
  "usuario": {
    "id": 1,
    "nome": "Pedro Silva",
    "email": "novo_usuario@email.com"
  }
}
```

##### 400 — Campos obrigatórios vazios
```json
{
  "mensagem": "Todos os campos obrigatórios devem ser preenchidos"
}
```

##### 409 — E-mail já cadastrado
```json
{
  "mensagem": "Este e-mail já está cadastrado"
}
```

---

### Modelagem de Teste de API — Particionamento de Equivalência

#### Partições de Equivalência — Cadastro
| Índice | Partição | Descrição | Resultado Esperado |
| :--- | :--- | :--- | :--- |
| **P1** | Campos vazios ou ausentes | Um ou mais campos obrigatórios (`nome`, `email` ou `senha`) ausentes ou nulos no body | Todos os campos obrigatórios devem ser preenchidos |
| **P2** | E-mail duplicado | O `email` fornecido já está cadastrado por outro usuário na base de dados | Este e-mail já está cadastrado |
| **P3** | Cadastro válido | Todos os dados obrigatórios informados e e-mail único | Cadastro realizado com sucesso |

#### Casos de teste

##### CT01 — Partição P1: Campos vazios ou ausentes
```json
{
  "nome": "",
  "email": "novo_usuario@email.com",
  "senha": "123"
}
```
###### Resultado esperado
`Todos os campos obrigatórios devem ser preenchidos`

##### CT02 — Partição P2: E-mail duplicado
```json
{
  "nome": "Pedro Silva",
  "email": "usuario_existente@email.com",
  "senha": "senhaSegura123"
}
```
###### Resultado esperado
`Este e-mail já está cadastrado`

##### CT03 — Partição P3: Cadastro válido
```json
{
  "nome": "Pedro Silva",
  "email": "novo_usuario@email.com",
  "senha": "senhaSegura123"
}
```
###### Resultado esperado
`Cadastro realizado com sucesso`

---

### Implementação no Postman

#### Endpoint
`POST http://localhost:3000/usuarios`

#### Configuração padrão da requisição
##### Headers
| Key | Value |
| :--- | :--- |
| Content-Type | application/json |

##### Autenticação
Não aplicável.

#### Caso de Teste 01 — Campos vazios ou ausentes
##### Body (Request)
```json
{
  "nome": "",
  "email": "novo_usuario@email.com",
  "senha": "123"
}
```
##### Testes (Postman - Tests)
```javascript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});

pm.test("Mensagem de erro de campos obrigatorios", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Todos os campos obrigatórios devem ser preenchidos");
});
```

#### Caso de Teste 02 — E-mail duplicado
##### Body (Request)
```json
{
  "nome": "Pedro Silva",
  "email": "usuario_existente@email.com",
  "senha": "senhaSegura123"
}
```
##### Testes (Postman - Tests)
```javascript
pm.test("Status code deve ser 409", function () {
    pm.response.to.have.status(409);
});

pm.test("Mensagem de erro de email duplicado", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Este e-mail já está cadastrado");
});
```

#### Caso de Teste 03 — Cadastro válido
##### Body (Request)
```json
{
  "nome": "Pedro Silva",
  "email": "novo_usuario@email.com",
  "senha": "senhaSegura123"
}
```
##### Testes (Postman - Tests)
```javascript
pm.test("Status code deve ser 201", function () {
    pm.response.to.have.status(201);
});

pm.test("Mensagem de sucesso de cadastro", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Cadastro realizado com sucesso");
});
```

---

### Relatório de Execução de Testes — API de Cadastro de Usuário

#### Endpoint testado
`POST /usuarios`

#### Ambiente de testes
* Ferramenta: Postman
* Ambiente: Local (localhost)
* Base URL: `http://localhost:3000`
* Data de execução: 02/06/2026

#### Casos de Teste e Evidências

##### CT01 — Campos vazios ou ausentes
* **Resultado esperado:** 400 — Todos os campos obrigatórios devem ser preenchidos
* **Resultado obtido:** 400 — Todos os campos obrigatórios devem ser preenchidos
* **Status:** Aprovado

###### Evidência (Response Body - Postman)
```json
{
  "mensagem": "Todos os campos obrigatórios devem ser preenchidos"
}
```

##### CT02 — E-mail duplicado
* **Resultado esperado:** 409 — Este e-mail já está cadastrado
* **Resultado obtido:** 409 — Este e-mail já está cadastrado
* **Status:** Aprovado

###### Evidência (Response Body - Postman)
```json
{
  "mensagem": "Este e-mail já está cadastrado"
}
```

##### CT03 — Cadastro válido
* **Resultado esperado:** 201 — Cadastro realizado com sucesso
* **Resultado obtido:** 201 — Cadastro realizado com sucesso
* **Status:** Aprovado

###### Evidência (Response Body - Postman)
```json
{
  "mensagem": "Cadastro realizado com sucesso",
  "usuario": {
    "id": 1,
    "nome": "Pedro Silva",
    "email": "novo_usuario@email.com"
  }
}
```

#### Resumo dos resultados
| Total de testes | Aprovados | Reprovados |
| :--- | :--- | :--- |
| 3 | 3 | 0 |

#### Conclusão
Os testes executados apresentaram conformidade com o comportamento esperado do endpoint, sem divergências entre o resultado obtido e o resultado esperado.

================================================================================

## 🔐 2. Autenticação (`POST /login`)

### Documentação da API — Login de Usuário

#### Endpoint
`POST /login`

#### Descrição
Responsável pela autenticação do usuário no sistema e geração do token de acesso JWT.

#### Requisição
##### Headers
`Content-Type: application/json`

##### Body
```json
{
  "email": "string",
  "senha": "string"
}
```

#### Respostas

##### 200 — Login realizado com sucesso
```json
{
  "mensagem": "Login realizado com sucesso",
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "usuario": {
    "id": 1,
    "nome": "Pedro Silva",
    "email": "novo_usuario@email.com"
  }
}
```

##### 400 — Credenciais ausentes
```json
{
  "mensagem": "E-mail e senha são obrigatórios"
}
```

##### 401 — E-mail ou senha inválidos
```json
{
  "mensagem": "Usuário ou senha inválidos"
}
```

---

### Modelagem de Teste de API — Particionamento de Equivalência

#### Partições de Equivalência — Login
| Índice | Partição | Descrição | Resultado Esperado |
| :--- | :--- | :--- | :--- |
| **P4** | Credenciais vazias ou ausentes | E-mail ou senha em branco ou ausente no corpo da requisição | E-mail e senha são obrigatórios |
| **P5** | E-mail não cadastrado | O e-mail informado não pertence a nenhuma conta cadastrada | Usuário ou senha inválidos |
| **P6** | Senha incorreta | O e-mail existe, mas a senha informada é incorreta | Usuário ou senha inválidos |
| **P7** | Login válido | E-mail cadastrado e senha correspondente correta | Login realizado com sucesso |

#### Casos de teste

##### CT04 — Partição P4: Credenciais vazias ou ausentes
```json
{
  "email": "pedro@email.com",
  "senha": ""
}
```
###### Resultado esperado
`E-mail e senha são obrigatórios`

##### CT05 — Partição P5: E-mail não cadastrado
```json
{
  "email": "inexistente@email.com",
  "senha": "123"
}
```
###### Resultado esperado
`Usuário ou senha inválidos`

##### CT06 — Partição P6: Senha incorreta
```json
{
  "email": "novo_usuario@email.com",
  "senha": "senha_incorreta"
}
```
###### Resultado esperado
`Usuário ou senha inválidos`

##### CT07 — Partição P7: Login válido
```json
{
  "email": "novo_usuario@email.com",
  "senha": "senhaSegura123"
}
```
###### Resultado esperado
`Login realizado com sucesso`

---

### Implementação no Postman

#### Endpoint
`POST http://localhost:3000/login`

#### Configuração padrão da requisição
##### Headers
| Key | Value |
| :--- | :--- |
| Content-Type | application/json |

##### Autenticação
Não aplicável.

#### Caso de Teste 04 — Credenciais vazias ou ausentes
##### Body (Request)
```json
{
  "email": "pedro@email.com",
  "senha": ""
}
```
##### Testes (Postman - Tests)
```javascript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});

pm.test("Mensagem de erro de campos obrigatorios", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("E-mail e senha são obrigatórios");
});
```

#### Caso de Teste 05 — E-mail não cadastrado
##### Body (Request)
```json
{
  "email": "inexistente@email.com",
  "senha": "123"
}
```
##### Testes (Postman - Tests)
```javascript
pm.test("Status code deve ser 401", function () {
    pm.response.to.have.status(401);
});

pm.test("Mensagem de erro de usuario inexistente", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Usuário ou senha inválidos");
});
```

#### Caso de Teste 06 — Senha incorreta
##### Body (Request)
```json
{
  "email": "novo_usuario@email.com",
  "senha": "senha_incorreta"
}
```
##### Testes (Postman - Tests)
```javascript
pm.test("Status code deve ser 401", function () {
    pm.response.to.have.status(401);
});

pm.test("Mensagem de erro de senha incorreta", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Usuário ou senha inválidos");
});
```

#### Caso de Teste 07 — Login válido
##### Body (Request)
```json
{
  "email": "novo_usuario@email.com",
  "senha": "senhaSegura123"
}
```
##### Testes (Postman - Tests)
```javascript
pm.test("Status code deve ser 200", function () {
    pm.response.to.have.status(200);
});

pm.test("Salva o token JWT nas variaveis do Postman", function () {
    var json = pm.response.json();
    pm.expect(json.token).to.exist;
    pm.environment.set("token", json.token);
});
```

---

### Relatório de Execução de Testes — API de Autenticação

#### Endpoint testado
`POST /login`

#### Ambiente de testes
* Ferramenta: Postman
* Ambiente: Local (localhost)
* Base URL: `http://localhost:3000`
* Data de execução: 02/06/2026

#### Casos de Teste e Evidências

##### CT04 — Credenciais vazias ou ausentes
* **Resultado esperado:** 400 — E-mail e senha são obrigatórios
* **Resultado obtido:** 400 — E-mail e senha são obrigatórios
* **Status:** Aprovado

###### Evidência (Response Body - Postman)
```json
{
  "mensagem": "E-mail e senha são obrigatórios"
}
```

##### CT05 — E-mail não cadastrado
* **Resultado esperado:** 401 — Usuário ou senha inválidos
* **Resultado obtido:** 401 — Usuário ou senha inválidos
* **Status:** Aprovado

###### Evidência (Response Body - Postman)
```json
{
  "mensagem": "Usuário ou senha inválidos"
}
```

##### CT06 — Senha incorreta
* **Resultado esperado:** 401 — Usuário ou senha inválidos
* **Resultado obtido:** 401 — Usuário ou senha inválidos
* **Status:** Aprovado

###### Evidência (Response Body - Postman)
```json
{
  "mensagem": "Usuário ou senha inválidos"
}
```

##### CT07 — Login válido
* **Resultado esperado:** 200 — Login realizado com sucesso
* **Resultado obtido:** 200 — Login realizado com sucesso
* **Status:** Aprovado

###### Evidência (Response Body - Postman)
```json
{
  "mensagem": "Login realizado com sucesso",
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6MSwiZW1haWwiOiJub3ZvX3VzdWFyaW9AZW1haWwuY29tIn0...",
  "usuario": {
    "id": 1,
    "nome": "Pedro Silva",
    "email": "novo_usuario@email.com"
  }
}
```

#### Resumo dos resultados
| Total de testes | Aprovados | Reprovados |
| :--- | :--- | :--- |
| 4 | 4 | 0 |

#### Conclusão
Os testes executados apresentaram conformidade com o comportamento esperado do endpoint, sem divergências entre o resultado obtido e o resultado esperado.

================================================================================

## 🔑 3. Recuperar Senha (`POST /recuperar-senha`)

### Documentação da API — Recuperação de Senha

#### Endpoint
`POST /recuperar-senha`

#### Descrição
Inicia o processo de redefinição de senha enviando um e-mail de recuperação ao usuário cadastrado.

#### Requisição
##### Headers
`Content-Type: application/json`

##### Body
```json
{
  "email": "string"
}
```

#### Respostas

##### 200 — Link enviado com sucesso
```json
{
  "mensagem": "Link enviado para o e-mail"
}
```

##### 400 — E-mail obrigatório ausente
```json
{
  "mensagem": "E-mail é obrigatório"
}
```

##### 404 — E-mail não encontrado
```json
{
  "mensagem": "E-mail não encontrado"
}
```

---

### Modelagem de Teste de API — Particionamento de Equivalência

#### Partições de Equivalência — Recuperação
| Índice | Partição | Descrição | Resultado Esperado |
| :--- | :--- | :--- | :--- |
| **P8** | E-mail vazio ou ausente | Campo e-mail em branco ou ausente no corpo da requisição | E-mail é obrigatório |
| **P9** | E-mail não encontrado | O e-mail informado não está cadastrado na base de dados | E-mail não encontrado |
| **P10** | E-mail válido | O e-mail fornecido existe na tabela de usuários | Link enviado para o e-mail |

#### Casos de teste

##### CT08 — Partição P8: E-mail vazio ou ausente
```json
{
  "email": ""
}
```
###### Resultado esperado
`E-mail é obrigatório`

##### CT09 — Partição P9: E-mail não encontrado
```json
{
  "email": "nao_existe@email.com"
}
```
###### Resultado esperado
`E-mail não encontrado`

##### CT10 — Partição P10: E-mail válido
```json
{
  "email": "novo_usuario@email.com"
}
```
###### Resultado esperado
`Link enviado para o e-mail`

---

### Implementação no Postman

#### Endpoint
`POST http://localhost:3000/recuperar-senha`

#### Configuração padrão da requisição
##### Headers
| Key | Value |
| :--- | :--- |
| Content-Type | application/json |

##### Autenticação
Não aplicável.

#### Caso de Teste 08 — E-mail vazio ou ausente
##### Body (Request)
```json
{
  "email": ""
}
```
##### Testes (Postman - Tests)
```javascript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});

pm.test("Mensagem de erro de email obrigatorio", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("E-mail é obrigatório");
});
```

#### Caso de Teste 09 — E-mail não encontrado
##### Body (Request)
```json
{
  "email": "nao_existe@email.com"
}
```
##### Testes (Postman - Tests)
```javascript
pm.test("Status code deve ser 404", function () {
    pm.response.to.have.status(404);
});

pm.test("Mensagem de erro de email nao encontrado", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("E-mail não encontrado");
});
```

#### Caso de Teste 10 — E-mail válido
##### Body (Request)
```json
{
  "email": "novo_usuario@email.com"
}
```
##### Testes (Postman - Tests)
```javascript
pm.test("Status code deve ser 200", function () {
    pm.response.to.have.status(200);
});

pm.test("Mensagem de sucesso no envio", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Link enviado para o e-mail");
});
```

---

### Relatório de Execução de Testes — API de Recuperação de Senha

#### Endpoint testado
`POST /recuperar-senha`

#### Ambiente de testes
* Ferramenta: Postman
* Ambiente: Local (localhost)
* Base URL: `http://localhost:3000`
* Data de execução: 02/06/2026

#### Casos de Teste e Evidências

##### CT08 — E-mail vazio ou ausente
* **Resultado esperado:** 400 — E-mail é obrigatório
* **Resultado obtido:** 400 — E-mail é obrigatório
* **Status:** Aprovado

###### Evidência (Response Body - Postman)
```json
{
  "mensagem": "E-mail é obrigatório"
}
```

##### CT09 — E-mail não encontrado
* **Resultado esperado:** 404 — E-mail não encontrado
* **Resultado obtido:** 404 — E-mail não encontrado
* **Status:** Aprovado

###### Evidência (Response Body - Postman)
```json
{
  "mensagem": "E-mail não encontrado"
}
```

##### CT10 — E-mail válido
* **Resultado esperado:** 200 — Link enviado para o e-mail
* **Resultado obtido:** 200 — Link enviado para o e-mail
* **Status:** Aprovado

###### Evidência (Response Body - Postman)
```json
{
  "mensagem": "Link enviado para o e-mail"
}
```

#### Resumo dos resultados
| Total de testes | Aprovados | Reprovados |
| :--- | :--- | :--- |
| 3 | 3 | 0 |

#### Conclusão
Os testes executados apresentaram conformidade com o comportamento esperado do endpoint, sem divergências entre o resultado obtido e o resultado esperado.

================================================================================

## 💊 4. Cadastrar Medicamento (`POST /medicamentos`)

### Documentação da API — Cadastrar Medicamento

#### Endpoint
`POST /medicamentos`

#### Descrição
Registra um novo medicamento vinculado ao usuário autenticado.

#### Requisição
##### Headers
`Content-Type: application/json`  
`Authorization: Bearer <token_jwt>`

##### Body
```json
{
  "nome": "string",
  "dosagem": "string",
  "intervalo": "string",
  "horaInicio": "string",
  "horarios": ["string"]
}
```

#### Respostas

##### 201 — Medicamento cadastrado com sucesso
```json
{
  "mensagem": "Medicamento cadastrado com sucesso",
  "medicamento": {
    "id": 1,
    "usuario_id": 1,
    "nome": "Paracetamol",
    "dosagem": "750mg",
    "intervalo": "8 horas",
    "hora_inicio": "08:00",
    "horarios": ["08:00", "16:00", "00:00"]
  }
}
```

##### 400 — Campos obrigatórios ausentes
```json
{
  "mensagem": "Nome, dosagem, intervalo e horário inicial são obrigatórios"
}
```

##### 401 — Não autorizado
```json
{
  "mensagem": "Token inválido ou expirado."
}
```

---

### Modelagem de Teste de API — Particionamento de Equivalência

#### Partições de Equivalência — Cadastro de Medicamento
| Índice | Partição | Descrição | Resultado Esperado |
| :--- | :--- | :--- | :--- |
| **P11** | Campos obrigatórios ausentes | Um ou mais campos obrigatórios (`nome`, `dosagem`, `intervalo` ou `horaInicio`) em branco ou não fornecidos | Nome, dosagem, intervalo e horário inicial são obrigatórios |
| **P12** | Cadastro válido | Todos os campos obrigatórios enviados corretamente | Medicamento cadastrado com sucesso |

#### Casos de teste

##### CT11 — Partição P11: Campos obrigatórios ausentes
```json
{
  "nome": "",
  "dosagem": "500mg",
  "intervalo": "8 horas",
  "horaInicio": "08:00"
}
```
###### Resultado esperado
`Nome, dosagem, intervalo e horário inicial são obrigatórios`

##### CT12 — Partição P12: Cadastro válido
```json
{
  "nome": "Paracetamol",
  "dosagem": "750mg",
  "intervalo": "8 horas",
  "horaInicio": "08:00",
  "horarios": ["08:00", "16:00", "00:00"]
}
```
###### Resultado esperado
`Medicamento cadastrado com sucesso`

---

### Implementação no Postman

#### Endpoint
`POST http://localhost:3000/medicamentos`

#### Configuração padrão da requisição
##### Headers
| Key | Value |
| :--- | :--- |
| Content-Type | application/json |
| Authorization | Bearer {{token}} |

##### Autenticação
Bearer Token (Utilizando a variável `{{token}}` salva no login).

#### Caso de Teste 11 — Campos obrigatórios ausentes
##### Body (Request)
```json
{
  "nome": "",
  "dosagem": "500mg",
  "intervalo": "8 horas",
  "horaInicio": "08:00"
}
```
##### Testes (Postman - Tests)
```javascript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});

pm.test("Mensagem de erro de campos ausentes", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Nome, dosagem, intervalo e horário inicial são obrigatórios");
});
```

#### Caso de Teste 12 — Cadastro válido
##### Body (Request)
```json
{
  "nome": "Paracetamol",
  "dosagem": "750mg",
  "intervalo": "8 horas",
  "horaInicio": "08:00",
  "horarios": ["08:00", "16:00", "00:00"]
}
```
##### Testes (Postman - Tests)
```javascript
pm.test("Status code deve ser 201", function () {
    pm.response.to.have.status(201);
});

pm.test("Mensagem de sucesso no cadastro", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Medicamento cadastrado com sucesso");
});
```

---

### Relatório de Execução de Testes — API de Cadastro de Medicamentos

#### Endpoint testado
`POST /medicamentos`

#### Ambiente de testes
* Ferramenta: Postman
* Ambiente: Local (localhost)
* Base URL: `http://localhost:3000`
* Data de execução: 02/06/2026

#### Casos de Teste e Evidências

##### CT11 — Campos obrigatórios ausentes
* **Resultado esperado:** 400 — Nome, dosagem, intervalo e horário inicial são obrigatórios
* **Resultado obtido:** 400 — Nome, dosagem, intervalo e horário inicial são obrigatórios
* **Status:** Aprovado

###### Evidência (Response Body - Postman)
```json
{
  "mensagem": "Nome, dosagem, intervalo e horário inicial são obrigatórios"
}
```

##### CT12 — Cadastro válido
* **Resultado esperado:** 201 — Medicamento cadastrado com sucesso
* **Resultado obtido:** 201 — Medicamento cadastrado com sucesso
* **Status:** Aprovado

###### Evidência (Response Body - Postman)
```json
{
  "mensagem": "Medicamento cadastrado com sucesso",
  "medicamento": {
    "id": 1,
    "usuario_id": 1,
    "nome": "Paracetamol",
    "dosagem": "750mg",
    "intervalo": "8 horas",
    "hora_inicio": "08:00",
    "horarios": [
      "08:00",
      "16:00",
      "00:00"
    ]
  }
}
```

#### Resumo dos resultados
| Total de testes | Aprovados | Reprovados |
| :--- | :--- | :--- |
| 2 | 2 | 0 |

#### Conclusão
Os testes executados apresentaram conformidade com o comportamento esperado do endpoint, sem divergências entre o resultado obtido e o resultado esperado.

================================================================================

## 💊 5. Buscar Medicamento (`GET /medicamentos/:id`)

### Documentação da API — Buscar Medicamento por ID

#### Endpoint
`GET /medicamentos/:id`

#### Descrição
Busca as informações detalhadas de um medicamento existente por meio do seu ID na URL.

#### Requisição
##### Headers
`Authorization: Bearer <token_jwt>`

##### URL Parameters
`id`: número inteiro (ID do medicamento)

#### Respostas

##### 200 — Medicamento encontrado
```json
{
  "id": 1,
  "usuario_id": 1,
  "nome": "Paracetamol",
  "dosagem": "750mg",
  "intervalo": "8 horas",
  "hora_inicio": "08:00",
  "horarios": ["08:00", "16:00", "00:00"]
}
```

##### 404 — Medicamento não encontrado
```json
{
  "mensagem": "Medicamento não encontrado"
}
```

---

### Modelagem de Teste de API — Particionamento de Equivalência

#### Partições de Equivalência — Busca por ID
| Índice | Partição | Descrição | Resultado Esperado |
| :--- | :--- | :--- | :--- |
| **P13** | ID inexistente | O `id` de medicamento fornecido na URL não existe no banco de dados | Medicamento não encontrado |
| **P14** | Acesso não autorizado (IDOR) | O medicamento existe na base, mas pertence a outra conta de usuário | Medicamento não encontrado |
| **P15** | ID válido | O medicamento existe e pertence ao usuário autenticado | Retorno dos dados do medicamento |

#### Casos de teste

##### CT13 — Partição P13: ID inexistente
```
Parâmetro de URL:
id: 9999
```
###### Resultado esperado
`Medicamento não encontrado`

##### CT14 — Partição P14: Acesso não autorizado (IDOR)
```
Parâmetro de URL:
id: 5 (id de outro usuário cadastrado no banco)
```
###### Resultado esperado
`Medicamento não encontrado`

##### CT15 — Partição P15: ID válido
```
Parâmetro de URL:
id: 1 (id do medicamento do próprio usuário ativo)
```
###### Resultado esperado
Objeto JSON do medicamento

---

### Implementação no Postman

#### Endpoint
`GET http://localhost:3000/medicamentos/:id`

#### Configuração padrão da requisição
##### Headers
| Key | Value |
| :--- | :--- |
| Authorization | Bearer {{token}} |

##### Autenticação
Bearer Token (Utilizando a variável `{{token}}`).

#### Caso de Teste 13 — ID inexistente
##### URL Parameter
`id`: `9999`

##### Testes (Postman - Tests)
```javascript
pm.test("Status code deve ser 404", function () {
    pm.response.to.have.status(404);
});

pm.test("Mensagem de erro de medicamento nao encontrado", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Medicamento não encontrado");
});
```

#### Caso de Teste 14 — Acesso não autorizado (IDOR)
##### URL Parameter
`id`: `5` (medicamento que pertence a outro usuário)

##### Testes (Postman - Tests)
```javascript
pm.test("Status code deve ser 404", function () {
    pm.response.to.have.status(404);
});

pm.test("Mensagem de erro de medicamento nao encontrado", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Medicamento não encontrado");
});
```

#### Caso de Teste 15 — ID válido
##### URL Parameter
`id`: `1` (ID do medicamento do usuário ativo)

##### Testes (Postman - Tests)
```javascript
pm.test("Status code deve ser 200", function () {
    pm.response.to.have.status(200);
});

pm.test("Valida estrutura do medicamento", function () {
    var json = pm.response.json();
    pm.expect(json.id).to.eql(1);
    pm.expect(json.nome).to.exist;
    pm.expect(json.dosagem).to.exist;
});
```

---

### Relatório de Execução de Testes — API de Busca de Medicamentos

#### Endpoint testado
`GET /medicamentos/:id`

#### Ambiente de testes
* Ferramenta: Postman
* Ambiente: Local (localhost)
* Base URL: `http://localhost:3000`
* Data de execução: 02/06/2026

#### Casos de Teste e Evidências

##### CT13 — ID inexistente
* **Resultado esperado:** 404 — Medicamento não encontrado
* **Resultado obtido:** 404 — Medicamento não encontrado
* **Status:** Aprovado

###### Evidência (Response Body - Postman)
```json
{
  "mensagem": "Medicamento não encontrado"
}
```

##### CT14 — Acesso não autorizado (IDOR)
* **Resultado esperado:** 404 — Medicamento não encontrado
* **Resultado obtido:** 404 — Medicamento não encontrado
* **Status:** Aprovado

###### Evidência (Response Body - Postman)
```json
{
  "mensagem": "Medicamento não encontrado"
}
```

##### CT15 — ID válido
* **Resultado esperado:** 200 — Objeto JSON contendo os dados do medicamento
* **Resultado obtido:** 200 — Objeto JSON contendo os dados do medicamento
* **Status:** Aprovado

###### Evidência (Response Body - Postman)
```json
{
  "id": 1,
  "usuario_id": 1,
  "nome": "Paracetamol",
  "dosagem": "750mg",
  "intervalo": "8 horas",
  "hora_inicio": "08:00",
  "horarios": [
    "08:00",
    "16:00",
    "00:00"
  ]
}
```

#### Resumo dos resultados
| Total de testes | Aprovados | Reprovados |
| :--- | :--- | :--- |
| 3 | 3 | 0 |

#### Conclusão
Os testes executados apresentaram conformidade com o comportamento esperado do endpoint, sem divergências entre o resultado obtido e o resultado esperado.

================================================================================

## 💊 6. Atualizar Medicamento (`PUT /medicamentos/:id`)

### Documentação da API — Atualizar Medicamento

#### Endpoint
`PUT /medicamentos/:id`

#### Descrição
Atualiza os dados de um medicamento existente. Todos os campos do corpo são opcionais.

#### Requisição
##### Headers
`Content-Type: application/json`  
`Authorization: Bearer <token_jwt>`

##### URL Parameters
`id`: número inteiro (ID do medicamento)

##### Body
```json
{
  "nome": "string",
  "dosagem": "string",
  "intervalo": "string",
  "horaInicio": "string",
  "horarios": ["string"]
}
```

#### Respostas

##### 200 — Medicamento atualizado com sucesso
```json
{
  "mensagem": "Medicamento atualizado com sucesso",
  "medicamento": {
    "id": 1,
    "usuario_id": 1,
    "nome": "Paracetamol",
    "dosagem": "1g",
    "intervalo": "12 horas",
    "hora_inicio": "08:00",
    "horarios": ["08:00", "20:00"]
  }
}
```

##### 404 — Medicamento não encontrado
```json
{
  "mensagem": "Medicamento não encontrado ou acesso não autorizado"
}
```

---

### Modelagem de Teste de API — Particionamento de Equivalência

#### Partições de Equivalência — Atualização
| Índice | Partição | Descrição | Resultado Esperado |
| :--- | :--- | :--- | :--- |
| **P16** | ID inexistente ou de terceiros | Medicamento com o `id` informado não existe ou pertence a outro usuário | Medicamento não encontrado ou acesso não autorizado |
| **P17** | Atualização válida | ID válido e campos enviados no corpo estão corretos | Medicamento atualizado com sucesso |

#### Casos de teste

##### CT16 — Partição P16: ID inexistente ou de terceiros
```
Parâmetro de URL:
id: 9999

Body:
{
  "nome": "Ibuprofeno"
}
```
###### Resultado esperado
`Medicamento não encontrado ou acesso não autorizado`

##### CT17 — Partição P17: Atualização válida
```
Parâmetro de URL:
id: 1

Body:
{
  "dosagem": "600mg",
  "intervalo": "12 horas"
}
```
###### Resultado esperado
`Medicamento atualizado com sucesso`

---

### Implementação no Postman

#### Endpoint
`PUT http://localhost:3000/medicamentos/:id`

#### Configuração padrão da requisição
##### Headers
| Key | Value |
| :--- | :--- |
| Content-Type | application/json |
| Authorization | Bearer {{token}} |

##### Autenticação
Bearer Token (Utilizando a variável `{{token}}`).

#### Caso de Teste 16 — ID inexistente ou de terceiros
##### URL Parameter
`id`: `9999`

##### Body (Request)
```json
{
  "nome": "Ibuprofeno"
}
```
##### Testes (Postman - Tests)
```javascript
pm.test("Status code deve ser 404", function () {
    pm.response.to.have.status(404);
});

pm.test("Mensagem de erro de medicamento nao encontrado", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Medicamento não encontrado ou acesso não autorizado");
});
```

#### Caso de Teste 17 — Atualização válida
##### URL Parameter
`id`: `1`

##### Body (Request)
```json
{
  "dosagem": "600mg",
  "intervalo": "12 horas"
}
```
##### Testes (Postman - Tests)
```javascript
pm.test("Status code deve ser 200", function () {
    pm.response.to.have.status(200);
});

pm.test("Mensagem de sucesso no update", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Medicamento atualizado com sucesso");
    pm.expect(json.medicamento.dosagem).to.eql("600mg");
});
```

---

### Relatório de Execução de Testes — API de Atualização de Medicamentos

#### Endpoint testado
`PUT /medicamentos/:id`

#### Ambiente de testes
* Ferramenta: Postman
* Ambiente: Local (localhost)
* Base URL: `http://localhost:3000`
* Data de execução: 02/06/2026

#### Casos de Teste e Evidências

##### CT16 — ID inexistente ou de terceiros
* **Resultado esperado:** 404 — Medicamento não encontrado ou acesso não autorizado
* **Resultado obtido:** 404 — Medicamento não encontrado ou acesso não autorizado
* **Status:** Aprovado

###### Evidência (Response Body - Postman)
```json
{
  "mensagem": "Medicamento não encontrado ou acesso não autorizado"
}
```

##### CT17 — Atualização válida
* **Resultado esperado:** 200 — Medicamento atualizado com sucesso
* **Resultado obtido:** 200 — Medicamento atualizado com sucesso
* **Status:** Aprovado

###### Evidência (Response Body - Postman)
```json
{
  "mensagem": "Medicamento atualizado com sucesso",
  "medicamento": {
    "id": 1,
    "usuario_id": 1,
    "nome": "Paracetamol",
    "dosagem": "600mg",
    "intervalo": "12 horas",
    "hora_inicio": "08:00",
    "horarios": [
      "08:00",
      "16:00",
      "00:00"
    ]
  }
}
```

#### Resumo dos resultados
| Total de testes | Aprovados | Reprovados |
| :--- | :--- | :--- |
| 2 | 2 | 0 |

#### Conclusão
Os testes executados apresentaram conformidade com o comportamento esperado do endpoint, sem divergências entre o resultado obtido e o resultado esperado.

================================================================================

## 💊 7. Remover Medicamento (`DELETE /medicamentos/:id`)

### Documentação da API — Remover Medicamento

#### Endpoint
`DELETE /medicamentos/:id`

#### Descrição
Deleta o registro de um medicamento no sistema.

#### Requisição
##### Headers
`Authorization: Bearer <token_jwt>`

##### URL Parameters
`id`: número inteiro (ID do medicamento)

#### Respostas

##### 200 — Medicamento removido
```json
{
  "mensagem": "Medicamento removido com sucesso"
}
```

##### 404 — Não encontrado ou sem acesso
```json
{
  "mensagem": "Medicamento não encontrado ou acesso não autorizado"
}
```

---

### Modelagem de Teste de API — Particionamento de Equivalência

#### Partições de Equivalência — Remoção
| Índice | Partição | Descrição | Resultado Esperado |
| :--- | :--- | :--- | :--- |
| **P18** | ID inválido ou de terceiros | O `id` especificado na URL não existe ou pertence a outro usuário | Medicamento não encontrado ou acesso não autorizado |
| **P19** | Remoção válida | O `id` do medicamento existe e pertence ao usuário autenticado | Medicamento removido com sucesso |

#### Casos de teste

##### CT18 — Partição P18: ID inválido ou de terceiros
```
Parâmetro de URL:
id: 9999
```
###### Resultado esperado
`Medicamento não encontrado ou acesso não autorizado`

##### CT19 — Partição P19: Remoção válida
```
Parâmetro de URL:
id: 1
```
###### Resultado esperado
`Medicamento removido com sucesso`

---

### Implementação no Postman

#### Endpoint
`DELETE http://localhost:3000/medicamentos/:id`

#### Configuração padrão da requisição
##### Headers
| Key | Value |
| :--- | :--- |
| Authorization | Bearer {{token}} |

##### Autenticação
Bearer Token (Utilizando a variável `{{token}}`).

#### Caso de Teste 18 — ID inválido ou de terceiros
##### URL Parameter
`id`: `9999`

##### Testes (Postman - Tests)
```javascript
pm.test("Status code deve ser 404", function () {
    pm.response.to.have.status(404);
});

pm.test("Mensagem de erro de medicamento nao encontrado", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Medicamento não encontrado ou acesso não autorizado");
});
```

#### Caso de Teste 19 — Remoção válida
##### URL Parameter
`id`: `1`

##### Testes (Postman - Tests)
```javascript
pm.test("Status code deve ser 200", function () {
    pm.response.to.have.status(200);
});

pm.test("Mensagem de sucesso na remocao", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Medicamento removido com sucesso");
});
```

---

### Relatório de Execução de Testes — API de Deleção de Medicamentos

#### Endpoint testado
`DELETE /medicamentos/:id`

#### Ambiente de testes
* Ferramenta: Postman
* Ambiente: Local (localhost)
* Base URL: `http://localhost:3000`
* Data de execução: 02/06/2026

#### Casos de Teste e Evidências

##### CT18 — ID inválido ou de terceiros
* **Resultado esperado:** 404 — Medicamento não encontrado ou acesso não autorizado
* **Resultado obtido:** 404 — Medicamento não encontrado ou acesso não autorizado
* **Status:** Aprovado

###### Evidência (Response Body - Postman)
```json
{
  "mensagem": "Medicamento não encontrado ou acesso não autorizado"
}
```

##### CT19 — Remoção válida
* **Resultado esperado:** 200 — Medicamento removido com sucesso
* **Resultado obtido:** 200 — Medicamento removido com sucesso
* **Status:** Aprovado

###### Evidência (Response Body - Postman)
```json
{
  "mensagem": "Medicamento removido com sucesso"
}
```

#### Resumo dos resultados
| Total de testes | Aprovados | Reprovados |
| :--- | :--- | :--- |
| 2 | 2 | 0 |

#### Conclusão
Os testes executados apresentaram conformidade com o comportamento esperado do endpoint, sem divergências entre o resultado obtido e o resultado esperado.

================================================================================

## 🔔 8. Listar Notificações (`GET /notificacoes`)

### Documentação da API — Listar Notificações

#### Endpoint
`GET /notificacoes`

#### Descrição
Mapeia os horários cadastrados dos medicamentos e retorna as notificações geradas para o usuário autenticado.

#### Requisição
##### Headers
`Authorization: Bearer <token_jwt>`

#### Respostas

##### 200 — Notificações listadas com sucesso
```json
[
  {
    "medicamentoId": 1,
    "mensagem": "Tomar Paracetamol - 750mg",
    "horarios": ["08:00", "16:00", "00:00"]
  }
]
```

##### 404 — Sem medicamentos cadastrados
```json
{
  "mensagem": "Nenhum medicamento cadastrado"
}
```

---

### Modelagem de Teste de API — Particionamento de Equivalência

#### Partições de Equivalência — Notificações
| Índice | Partição | Descrição | Resultado Esperado |
| :--- | :--- | :--- | :--- |
| **P20** | Sem medicamentos cadastrados | Usuário autenticado não possui nenhum medicamento em sua base de dados | Nenhum medicamento cadastrado |
| **P21** | Com medicamentos cadastrados | Usuário ativo possui medicamentos e o sistema gera a lista de horários | Array com notificações formatadas |

#### Casos de teste

##### CT20 — Partição P20: Sem medicamentos cadastrados
*(Nenhum dado ou parâmetro de entrada enviado)*
###### Resultado esperado
`Nenhum medicamento cadastrado`

##### CT21 — Partição P21: Com medicamentos cadastrados
*(Nenhum dado ou parâmetro de entrada enviado)*
###### Resultado esperado
Retorno das notificações no formato JSON

---

### Implementação no Postman

#### Endpoint
`GET http://localhost:3000/notificacoes`

#### Configuração padrão da requisição
##### Headers
| Key | Value |
| :--- | :--- |
| Authorization | Bearer {{token}} |

##### Autenticação
Bearer Token (Utilizando a variável `{{token}}`).

#### Caso de Teste 20 — Sem medicamentos cadastrados
##### Testes (Postman - Tests)
```javascript
pm.test("Status code deve ser 404", function () {
    pm.response.to.have.status(404);
});

pm.test("Mensagem de erro de sem medicamentos", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Nenhum medicamento cadastrado");
});
```

#### Caso de Teste 21 — Com medicamentos cadastrados
##### Testes (Postman - Tests)
```javascript
pm.test("Status code deve ser 200", function () {
    pm.response.to.have.status(200);
});

pm.test("Retorna lista de notificacoes", function () {
    var json = pm.response.json();
    pm.expect(json).to.be.an("array");
    if(json.length > 0) {
        pm.expect(json[0].medicamentoId).to.exist;
        pm.expect(json[0].mensagem).to.exist;
    }
});
```

---

### Relatório de Execução de Testes — API de Listagem de Notificações

#### Endpoint testado
`GET /notificacoes`

#### Ambiente de testes
* Ferramenta: Postman
* Ambiente: Local (localhost)
* Base URL: `http://localhost:3000`
* Data de execução: 02/06/2026

#### Casos de Teste e Evidências

##### CT20 — Sem medicamentos cadastrados
* **Resultado esperado:** 404 — Nenhum medicamento cadastrado
* **Resultado obtido:** 404 — Nenhum medicamento cadastrado
* **Status:** Aprovado

###### Evidência (Response Body - Postman)
```json
{
  "mensagem": "Nenhum medicamento cadastrado"
}
```

##### CT21 — Com medicamentos cadastrados
* **Resultado esperado:** 200 — Array contendo as notificações geradas
* **Resultado obtido:** 200 — Array contendo as notificações geradas
* **Status:** Aprovado

###### Evidência (Response Body - Postman)
```json
[
  {
    "medicamentoId": 1,
    "mensagem": "Tomar Paracetamol - 750mg",
    "horarios": [
      "08:00",
      "16:00",
      "00:00"
    ]
  }
]
```

#### Resumo dos resultados
| Total de testes | Aprovados | Reprovados |
| :--- | :--- | :--- |
| 2 | 2 | 0 |

#### Conclusão
Os testes executados apresentaram conformidade com o comportamento esperado do endpoint, sem divergências entre o resultado obtido e o resultado esperado.

================================================================================

## 🔔 9. Registrar Status (`POST /notificacoes/status`)

### Documentação da API — Registrar Status da Dose

#### Endpoint
`POST /notificacoes/status`

#### Descrição
Registra no histórico se o usuário tomou ou pulou o horário de uma dose de medicamento.

#### Requisição
##### Headers
`Content-Type: application/json`  
`Authorization: Bearer <token_jwt>`

##### Body
```json
{
  "medicamentoId": 1,
  "status": "Tomado"
}
```

#### Respostas

##### 200 — Status registrado com sucesso
```json
{
  "mensagem": "Status registrado com sucesso",
  "registro": {
    "id": 1,
    "usuario_id": 1,
    "medicamento_id": 1,
    "medicamento": "Paracetamol",
    "data": "02/06/2026",
    "hora": "08:15:30",
    "status": "Tomado"
  }
}
```

##### 400 — Parâmetros obrigatórios ausentes
```json
{
  "mensagem": "medicamentoId e status são obrigatórios"
}
```

##### 400 — Status inválido
```json
{
  "mensagem": "Status deve ser Tomado ou Pular"
}
```

##### 404 — Medicamento inexistente ou sem acesso
```json
{
  "mensagem": "Medicamento não encontrado ou acesso não autorizado"
}
```

---

### Modelagem de Teste de API — Particionamento de Equivalência

#### Partições de Equivalência — Registro de Status
| Índice | Partição | Descrição | Resultado Esperado |
| :--- | :--- | :--- | :--- |
| **P22** | Parâmetros ausentes | `medicamentoId` ou `status` não informado no body da requisição | medicamentoId e status são obrigatórios |
| **P23** | Status inválido | Valor do campo `status` diferente de "Tomado" ou "Pular" | Status deve ser Tomado ou Pular |
| **P24** | Medicamento inválido ou de terceiros | O `medicamentoId` não existe ou pertence a outra conta de usuário | Medicamento não encontrado ou acesso não autorizado |
| **P25** | Registro válido | `medicamentoId` pertencente ao usuário logado e status corretos | Status registrado com sucesso |

#### Casos de teste

##### CT22 — Partição P22: Parâmetros ausentes
```json
{
  "status": "Tomado"
}
```
###### Resultado esperado
`medicamentoId e status são obrigatórios`

##### CT23 — Partição P23: Status inválido
```json
{
  "medicamentoId": 1,
  "status": "Não Tomado"
}
```
###### Resultado esperado
`Status deve ser Tomado ou Pular`

##### CT24 — Partição P24: Medicamento inválido ou de terceiros
```json
{
  "medicamentoId": 9999,
  "status": "Tomado"
}
```
###### Resultado esperado
`Medicamento não encontrado ou acesso não autorizado`

##### CT25 — Partição P25: Registro válido
```json
{
  "medicamentoId": 1,
  "status": "Tomado"
}
```
###### Resultado esperado
`Status registrado com sucesso`

---

### Implementação no Postman

#### Endpoint
`POST http://localhost:3000/notificacoes/status`

#### Configuração padrão da requisição
##### Headers
| Key | Value |
| :--- | :--- |
| Content-Type | application/json |
| Authorization | Bearer {{token}} |

##### Autenticação
Bearer Token (Utilizando a variável `{{token}}`).

#### Caso de Teste 22 — Parâmetros ausentes
##### Body (Request)
```json
{
  "status": "Tomado"
}
```
##### Testes (Postman - Tests)
```javascript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});

pm.test("Mensagem de erro de campos ausentes", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("medicamentoId e status são obrigatórios");
});
```

#### Caso de Teste 23 — Status inválido
##### Body (Request)
```json
{
  "medicamentoId": 1,
  "status": "Não Tomado"
}
```
##### Testes (Postman - Tests)
```javascript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});

pm.test("Mensagem de erro de status invalido", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Status deve ser Tomado ou Pular");
});
```

#### Caso de Teste 24 — Medicamento inválido ou de terceiros
##### Body (Request)
```json
{
  "medicamentoId": 9999,
  "status": "Tomado"
}
```
##### Testes (Postman - Tests)
```javascript
pm.test("Status code deve ser 404", function () {
    pm.response.to.have.status(404);
});

pm.test("Mensagem de erro de medicamento nao encontrado", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Medicamento não encontrado ou acesso não autorizado");
});
```

#### Caso de Teste 25 — Registro válido
##### Body (Request)
```json
{
  "medicamentoId": 1,
  "status": "Tomado"
}
```
##### Testes (Postman - Tests)
```javascript
pm.test("Status code deve ser 200", function () {
    pm.response.to.have.status(200);
});

pm.test("Mensagem de sucesso no registro de status", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Status registrado com sucesso");
    pm.expect(json.registro.status).to.eql("Tomado");
});
```

---

### Relatório de Execução de Testes — API de Status de Dose

#### Endpoint testado
`POST /notificacoes/status`

#### Ambiente de testes
* Ferramenta: Postman
* Ambiente: Local (localhost)
* Base URL: `http://localhost:3000`
* Data de execução: 02/06/2026

#### Casos de Teste e Evidências

##### CT22 — Parâmetros ausentes
* **Resultado esperado:** 400 — medicamentoId e status são obrigatórios
* **Resultado obtido:** 400 — medicamentoId e status são obrigatórios
* **Status:** Aprovado

###### Evidência (Response Body - Postman)
```json
{
  "mensagem": "medicamentoId e status são obrigatórios"
}
```

##### CT23 — Status inválido
* **Resultado esperado:** 400 — Status deve ser Tomado ou Pular
* **Resultado obtido:** 400 — Status deve ser Tomado ou Pular
* **Status:** Aprovado

###### Evidência (Response Body - Postman)
```json
{
  "mensagem": "Status deve ser Tomado ou Pular"
}
```

##### CT24 — Medicamento inválido ou de terceiros
* **Resultado esperado:** 404 — Medicamento não encontrado ou acesso não autorizado
* **Resultado obtido:** 404 — Medicamento não encontrado ou acesso não autorizado
* **Status:** Aprovado

###### Evidência (Response Body - Postman)
```json
{
  "mensagem": "Medicamento não encontrado ou acesso não autorizado"
}
```

##### CT25 — Registro válido
* **Resultado esperado:** 200 — Status registrado com sucesso
* **Resultado obtido:** 200 — Status registrado com sucesso
* **Status:** Aprovado

###### Evidência (Response Body - Postman)
```json
{
  "mensagem": "Status registrado com sucesso",
  "registro": {
    "id": 1,
    "usuario_id": 1,
    "medicamento_id": 1,
    "medicamento": "Paracetamol",
    "data": "02/06/2026",
    "hora": "08:15:30",
    "status": "Tomado"
  }
}
```

#### Resumo dos resultados
| Total de testes | Aprovados | Reprovados |
| :--- | :--- | :--- |
| 4 | 4 | 0 |

#### Conclusão
Os testes executados apresentaram conformidade com o comportamento esperado do endpoint, sem divergências entre o resultado obtido e o resultado esperado.

================================================================================

## 📊 10. Histórico por Medicamento (`GET /historico/:medicamentoId`)

### Documentação da API — Histórico por Medicamento

#### Endpoint
`GET /historico/:medicamentoId`

#### Descrição
Busca a lista de administrações registradas (tomadas ou puladas) associadas a um medicamento do usuário.

#### Requisição
##### Headers
`Authorization: Bearer <token_jwt>`

##### URL Parameters
`medicamentoId`: número inteiro (ID do medicamento)

#### Respostas

##### 200 — Registros de histórico encontrados
```json
[
  {
    "id": 1,
    "usuario_id": 1,
    "medicamento_id": 1,
    "medicamento": "Paracetamol",
    "data": "02/06/2026",
    "hora": "08:15:30",
    "status": "Tomado"
  }
]
```

##### 404 — Sem registros
```json
{
  "mensagem": "Nenhum registro encontrado para este medicamento"
}
```

---

### Modelagem de Teste de API — Particionamento de Equivalência

#### Partições de Equivalência — Histórico
| Índice | Partição | Descrição | Resultado Esperado |
| :--- | :--- | :--- | :--- |
| **P26** | Sem histórico registrado | ID do medicamento pertence ao usuário logado, mas não tem registros no histórico | Nenhum registro encontrado para este medicamento |
| **P27** | Medicamento de terceiros ou inexistente | `medicamentoId` na URL pertence a outro usuário ou não existe no banco de dados | Nenhum registro encontrado para este medicamento |
| **P28** | Registros encontrados | O ID de medicamento pertence ao usuário e possui histórico de administrações | Lista de registros de administrações do medicamento |

#### Casos de teste

##### CT26 — Partição P26: Sem histórico registrado
```
Parâmetro de URL:
medicamentoId: 2 (ID do medicamento próprio sem administrações)
```
###### Resultado esperado
`Nenhum registro encontrado para este medicamento`

##### CT27 — Partição P27: Medicamento de terceiros ou inexistente
```
Parâmetro de URL:
medicamentoId: 5 (ID do medicamento de outro usuário)
```
###### Resultado esperado
`Nenhum registro encontrado para este medicamento`

##### CT28 — Partição P28: Registros encontrados
```
Parâmetro de URL:
medicamentoId: 1 (ID do medicamento próprio com administrações)
```
###### Resultado esperado
Array contendo os registros de histórico do medicamento correspondente

---

### Implementação no Postman

#### Endpoint
`GET http://localhost:3000/historico/:medicamentoId`

#### Configuração padrão da requisição
##### Headers
| Key | Value |
| :--- | :--- |
| Authorization | Bearer {{token}} |

##### Autenticação
Bearer Token (Utilizando a variável `{{token}}`).

#### Caso de Teste 26 — Sem histórico registrado
##### URL Parameter
`medicamentoId`: `2`

##### Testes (Postman - Tests)
```javascript
pm.test("Status code deve ser 404", function () {
    pm.response.to.have.status(404);
});

pm.test("Mensagem de erro de sem historico", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Nenhum registro encontrado para este medicamento");
});
```

#### Caso de Teste 27 — Medicamento de terceiros ou inexistente
##### URL Parameter
`medicamentoId`: `5`

##### Testes (Postman - Tests)
```javascript
pm.test("Status code deve ser 404", function () {
    pm.response.to.have.status(404);
});

pm.test("Mensagem de erro de sem acesso ao historico", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Nenhum registro encontrado para este medicamento");
});
```

#### Caso de Teste 28 — Registros encontrados
##### URL Parameter
`medicamentoId`: `1`

##### Testes (Postman - Tests)
```javascript
pm.test("Status code deve ser 200", function () {
    pm.response.to.have.status(200);
});

pm.test("Retorna lista de historicos", function () {
    var json = pm.response.json();
    pm.expect(json).to.be.an("array");
    if(json.length > 0) {
        pm.expect(json[0].status).to.exist;
        pm.expect(json[0].medicamento).to.eql("Paracetamol");
    }
});
```

---

### Relatório de Execução de Testes — API de Histórico de Medicamento

#### Endpoint testado
`GET /historico/:medicamentoId`

#### Ambiente de testes
* Ferramenta: Postman
* Ambiente: Local (localhost)
* Base URL: `http://localhost:3000`
* Data de execução: 02/06/2026

#### Casos de Teste e Evidências

##### CT26 — Sem histórico registrado
* **Resultado esperado:** 404 — Nenhum registro encontrado para este medicamento
* **Resultado obtido:** 404 — Nenhum registro encontrado para este medicamento
* **Status:** Aprovado

###### Evidência (Response Body - Postman)
```json
{
  "mensagem": "Nenhum registro encontrado para este medicamento"
}
```

##### CT27 — Medicamento de terceiros ou inexistente
* **Resultado esperado:** 404 — Nenhum registro encontrado para este medicamento
* **Resultado obtido:** 404 — Nenhum registro encontrado para este medicamento
* **Status:** Aprovado

###### Evidência (Response Body - Postman)
```json
{
  "mensagem": "Nenhum registro encontrado para este medicamento"
}
```

##### CT28 — Registros encontrados
* **Resultado esperado:** 200 — Array contendo as administrações do medicamento
* **Resultado obtido:** 200 — Array contendo as administrações do medicamento
* **Status:** Aprovado

###### Evidência (Response Body - Postman)
```json
[
  {
    "id": 1,
    "usuario_id": 1,
    "medicamento_id": 1,
    "medicamento": "Paracetamol",
    "data": "02/06/2026",
    "hora": "08:15:30",
    "status": "Tomado"
  }
]
```

#### Resumo dos resultados
| Total de testes | Aprovados | Reprovados |
| :--- | :--- | :--- |
| 3 | 3 | 0 |

#### Conclusão
Os testes executados apresentaram conformidade com o comportamento esperado do endpoint, sem divergências entre o resultado obtido e o resultado esperado.
