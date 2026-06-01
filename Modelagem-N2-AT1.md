# TESTE DE API01 - STATUS (Matheus Alves Abreu)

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