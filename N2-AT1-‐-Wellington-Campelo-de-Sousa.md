# Modelagem de Teste de API — Particionamento de Equivalência

Neste documento, modelamos as partições de equivalência e casos de teste para cada um dos endpoints disponíveis na API do projeto **TaNaHora**, seguindo a estrutura padrão especificada.

---

## Endpoint: `POST /usuarios`

### Partições de Equivalência — Cadastro de Usuário

| Índice | Partição | Descrição | Resultado Esperado |
| :--- | :--- | :--- | :--- |
| **P1** | Campos vazios ou ausentes | Um ou mais campos obrigatórios (`nome`, `email` ou `senha`) ausentes ou nulos no body da requisição | Todos os campos obrigatórios devem ser preenchidos |
| **P2** | E-mail duplicado | O `email` fornecido já está cadastrado por outro usuário na base de dados | Este e-mail já está cadastrado |
| **P3** | Cadastro válido | Todos os dados obrigatórios informados e e-mail único | Cadastro realizado com sucesso |

### Casos de teste

#### CT01 — Partição P1: Campos vazios ou ausentes
```json
{
  "nome": "",
  "email": "novo_usuario@email.com",
  "senha": "123"
}
```
##### Resultado esperado
`Todos os campos obrigatórios devem ser preenchidos` (HTTP 400)

#### CT02 — Partição P2: E-mail duplicado
```json
{
  "nome": "Pedro Silva",
  "email": "usuario_existente@email.com",
  "senha": "senhaSegura123"
}
```
##### Resultado esperado
`Este e-mail já está cadastrado` (HTTP 409)

#### CT03 — Partição P3: Cadastro válido
```json
{
  "nome": "Pedro Silva",
  "email": "novo_usuario@email.com",
  "senha": "senhaSegura123"
}
```
##### Resultado esperado
`Cadastro realizado com sucesso` (HTTP 201)

---

## Endpoint: `POST /login`

### Partições de Equivalência — Autenticação de Usuário

| Índice | Partição | Descrição | Resultado Esperado |
| :--- | :--- | :--- | :--- |
| **P4** | Credenciais vazias ou ausentes | Um ou ambos os campos obrigatórios (`email` ou `senha`) ausentes ou nulos no body | E-mail e senha são obrigatórios |
| **P5** | Usuário inexistente | E-mail fornecido não está cadastrado no banco de dados | Usuário ou senha inválidos |
| **P6** | Senha incorreta | Usuário cadastrado no banco de dados, mas senha fornecida não corresponde | Usuário ou senha inválidos |
| **P7** | Login válido | E-mail cadastrado e senha correta correspondente | Login realizado com sucesso |

### Casos de teste

#### CT04 — Partição P4: Credenciais vazias ou ausentes
```json
{
  "email": "pedro@email.com",
  "senha": ""
}
```
##### Resultado esperado
`E-mail e senha são obrigatórios` (HTTP 400)

#### CT05 — Partição P5: Usuário inexistente
```json
{
  "email": "inexistente@email.com",
  "senha": "123"
}
```
##### Resultado esperado
`Usuário ou senha inválidos` (HTTP 401)

#### CT06 — Partição P6: Senha incorreta
```json
{
  "email": "novo_usuario@email.com",
  "senha": "senha_incorreta"
}
```
##### Resultado esperado
`Usuário ou senha inválidos` (HTTP 401)

#### CT07 — Partição P7: Login válido
```json
{
  "email": "novo_usuario@email.com",
  "senha": "senhaSegura123"
}
```
##### Resultado esperado
`Login realizado com sucesso` (HTTP 200) com retorno do Token JWT

---

## Endpoint: `POST /recuperar-senha`

### Partições de Equivalência — Solicitação de Recuperação

| Índice | Partição | Descrição | Resultado Esperado |
| :--- | :--- | :--- | :--- |
| **P8** | E-mail vazio ou ausente | Campo `email` em branco ou não enviado no body da requisição | E-mail é obrigatório |
| **P9** | E-mail não encontrado | O e-mail enviado não existe na tabela de usuários | E-mail não encontrado |
| **P10** | E-mail válido | O e-mail enviado existe cadastrado na base de dados | Link enviado para o e-mail |

### Casos de teste

#### CT08 — Partição P8: E-mail vazio ou ausente
```json
{
  "email": ""
}
```
##### Resultado esperado
`E-mail é obrigatório` (HTTP 400)

#### CT09 — Partição P9: E-mail não encontrado
```json
{
  "email": "nao_existe@email.com"
}
```
##### Resultado esperado
`E-mail não encontrado` (HTTP 404)

#### CT10 — Partição P10: E-mail válido
```json
{
  "email": "novo_usuario@email.com"
}
```
##### Resultado esperado
`Link enviado para o e-mail` (HTTP 200)

---

## Endpoint: `POST /medicamentos` (Requer Token JWT)

### Partições de Equivalência — Cadastro de Medicamento

| Índice | Partição | Descrição | Resultado Esperado |
| :--- | :--- | :--- | :--- |
| **P11** | Campos obrigatórios ausentes | Um ou mais dos campos obrigatórios (`nome`, `dosagem`, `intervalo` ou `horaInicio`) em branco ou não enviados | Nome, dosagem, intervalo e horário inicial são obrigatórios |
| **P12** | Cadastro válido | Todos os campos obrigatórios enviados corretamente com dados válidos | Medicamento cadastrado com sucesso |

### Casos de teste

#### CT11 — Partição P11: Campos obrigatórios ausentes
```json
{
  "nome": "",
  "dosagem": "500mg",
  "intervalo": "8 horas",
  "horaInicio": "08:00"
}
```
##### Resultado esperado
`Nome, dosagem, intervalo e horário inicial são obrigatórios` (HTTP 400)

#### CT12 — Partição P12: Cadastro válido
```json
{
  "nome": "Paracetamol",
  "dosagem": "750mg",
  "intervalo": "8 horas",
  "horaInicio": "08:00",
  "horarios": ["08:00", "16:00", "00:00"]
}
```
##### Resultado esperado
`Medicamento cadastrado com sucesso` (HTTP 201)

---

## Endpoint: `GET /medicamentos/:id` (Requer Token JWT)

### Partições de Equivalência — Busca por ID

| Índice | Partição | Descrição | Resultado Esperado |
| :--- | :--- | :--- | :--- |
| **P13** | ID inexistente | O `id` do medicamento enviado na URL não existe no banco de dados | Medicamento não encontrado |
| **P14** | Acesso não autorizado (IDOR) | O medicamento existe na base de dados, mas pertence a outro usuário | Medicamento não encontrado |
| **P15** | ID válido | O medicamento existe e pertence ao usuário autenticado | Dados do medicamento correspondente |

### Casos de teste

#### CT13 — Partição P13: ID inexistente
```
Parâmetro de URL:
id: 9999
```
##### Resultado esperado
`Medicamento não encontrado` (HTTP 404)

#### CT14 — Partição P14: Acesso não autorizado (IDOR)
```
Parâmetro de URL:
id: 5 (id cadastrado por outro usuário no banco)
```
##### Resultado esperado
`Medicamento não encontrado` (HTTP 404)

#### CT15 — Partição P15: ID válido
```
Parâmetro de URL:
id: 1 (id do medicamento do usuário ativo)
```
##### Resultado esperado
Retorno do objeto JSON do medicamento com status HTTP 200

---

## Endpoint: `PUT /medicamentos/:id` (Requer Token JWT)

### Partições de Equivalência — Atualização de Medicamento

| Índice | Partição | Descrição | Resultado Esperado |
| :--- | :--- | :--- | :--- |
| **P16** | ID inexistente ou de terceiros | Medicamento do `id` especificado não existe ou pertence a outro usuário | Medicamento não encontrado ou acesso não autorizado |
| **P17** | Atualização válida | ID pertence ao usuário e campos fornecidos estão válidos | Medicamento atualizado com sucesso |

### Casos de teste

#### CT16 — Partição P16: ID inexistente ou de terceiros
```
Parâmetro de URL:
id: 9999

Body:
{
  "nome": "Ibuprofeno"
}
```
##### Resultado esperado
`Medicamento não encontrado ou acesso não autorizado` (HTTP 404)

#### CT17 — Partição P17: Atualização válida
```
Parâmetro de URL:
id: 1

Body:
{
  "dosagem": "600mg",
  "intervalo": "12 horas"
}
```
##### Resultado esperado
`Medicamento atualizado com sucesso` (HTTP 200)

---

## Endpoint: `DELETE /medicamentos/:id` (Requer Token JWT)

### Partições de Equivalência — Remoção de Medicamento

| Índice | Partição | Descrição | Resultado Esperado |
| :--- | :--- | :--- | :--- |
| **P18** | ID inexistente ou de terceiros | O `id` do medicamento não existe ou pertence a outro usuário | Medicamento não encontrado ou acesso não autorizado |
| **P19** | Remoção válida | O `id` do medicamento existe e pertence ao usuário autenticado | Medicamento removido com sucesso |

### Casos de teste

#### CT18 — Partição P18: ID inexistente ou de terceiros
```
Parâmetro de URL:
id: 9999
```
##### Resultado esperado
`Medicamento não encontrado ou acesso não autorizado` (HTTP 404)

#### CT19 — Partição P19: Remoção válida
```
Parâmetro de URL:
id: 1
```
##### Resultado esperado
`Medicamento removido com sucesso` (HTTP 200)

---

## Endpoint: `GET /notificacoes` (Requer Token JWT)

### Partições de Equivalência — Listagem de Notificações

| Índice | Partição | Descrição | Resultado Esperado |
| :--- | :--- | :--- | :--- |
| **P20** | Sem medicamentos cadastrados | Usuário não possui medicamentos na base de dados para gerar notificações | Nenhum medicamento cadastrado |
| **P21** | Com medicamentos cadastrados | Usuário possui pelo menos um medicamento para geração de notificações | Lista de notificações geradas |

### Casos de teste

#### CT20 — Partição P20: Sem medicamentos cadastrados
*(Nenhum parâmetro de entrada exigido)*
##### Resultado esperado
`Nenhum medicamento cadastrado` (HTTP 404)

#### CT21 — Partição P21: Com medicamentos cadastrados
*(Nenhum parâmetro de entrada exigido)*
##### Resultado esperado
Retorno da lista de notificações com as propriedades do medicamento (HTTP 200)

---

## Endpoint: `POST /notificacoes/status` (Requer Token JWT)

### Partições de Equivalência — Registro de Status da Dose

| Índice | Partição | Descrição | Resultado Esperado |
| :--- | :--- | :--- | :--- |
| **P22** | Parâmetros ausentes | Falta o `medicamentoId` ou o `status` no corpo da requisição | medicamentoId e status são obrigatórios |
| **P23** | Status inválido | O valor de `status` fornecido difere de "Tomado" ou "Pular" | Status deve ser Tomado ou Pular |
| **P24** | Medicamento inválido ou de terceiros | O `medicamentoId` informado não pertence ao usuário ativo ou não existe | Medicamento não encontrado ou acesso não autorizado |
| **P25** | Registro válido | `medicamentoId` pertence ao usuário logado e status é válido | Status registrado com sucesso |

### Casos de teste

#### CT22 — Partição P22: Parâmetros ausentes
```json
{
  "status": "Tomado"
}
```
##### Resultado esperado
`medicamentoId e status são obrigatórios` (HTTP 400)

#### CT23 — Partição P23: Status inválido
```json
{
  "medicamentoId": 1,
  "status": "Não Tomado"
}
```
##### Resultado esperado
`Status deve ser Tomado ou Pular` (HTTP 400)

#### CT24 — Partição P24: Medicamento inválido ou de terceiros
```json
{
  "medicamentoId": 9999,
  "status": "Tomado"
}
```
##### Resultado esperado
`Medicamento não encontrado ou acesso não autorizado` (HTTP 404)

#### CT25 — Partição P25: Registro válido
```json
{
  "medicamentoId": 1,
  "status": "Tomado"
}
```
##### Resultado esperado
`Status registrado com sucesso` (HTTP 200) e nova linha gravada no histórico

---

## Endpoint: `GET /historico/:medicamentoId` (Requer Token JWT)

### Partições de Equivalência — Busca de Histórico por Medicamento

| Índice | Partição | Descrição | Resultado Esperado |
| :--- | :--- | :--- | :--- |
| **P26** | Sem histórico registrado | Medicamento pertence ao usuário logado, mas não tem registros no histórico | Nenhum registro encontrado para este medicamento |
| **P27** | Medicamento de terceiros ou inexistente | `medicamentoId` na URL pertence a outro usuário ou não existe no banco | Nenhum registro encontrado para este medicamento |
| **P28** | Registros encontrados | Medicamento pertence ao usuário logado e possui registros no histórico | Lista de registros de administrações do medicamento |

### Casos de teste

#### CT26 — Partição P26: Sem histórico registrado
```
Parâmetro de URL:
medicamentoId: 2 (id do medicamento ativo sem tomadas)
```
##### Resultado esperado
`Nenhum registro encontrado para este medicamento` (HTTP 404)

#### CT27 — Partição P27: Medicamento de terceiros ou inexistente
```
Parâmetro de URL:
medicamentoId: 5 (id do medicamento de outro usuário)
```
##### Resultado esperado
`Nenhum registro encontrado para este medicamento` (HTTP 404)

#### CT28 — Partição P28: Registros encontrados
```
Parâmetro de URL:
medicamentoId: 1 (id do medicamento ativo com registros)
```
##### Resultado esperado
Array contendo os registros de histórico do medicamento correspondente (HTTP 200)
