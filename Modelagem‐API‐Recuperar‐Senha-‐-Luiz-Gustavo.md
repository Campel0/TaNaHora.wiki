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

 