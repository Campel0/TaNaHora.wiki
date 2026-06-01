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
  "medicamentoId": 1,
  "status": "Tomado"
}
```

**Resultado esperado**

Status registrado com sucesso

### CT02 — Partição P2: Status válido — Pular

```json
{
  "medicamentoId": 1,
  "status": "Pular"
}
```

**Resultado esperado**

Status registrado com sucesso

### CT03 — Partição P3: Status inválido

```json
{
  "medicamentoId": 1,
  "status": "Atrasado"
}
```

**Resultado esperado**

Status deve ser Tomado ou Pular

### CT04 — Partição P4: Campo obrigatório ausente

```json
{
  "medicamentoId": 1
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

# Documentação da API01 — Registro de Status da Notificação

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
  "medicamentoId": 1,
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