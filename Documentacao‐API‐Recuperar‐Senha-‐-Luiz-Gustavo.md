# Testes de API — Projeto TaNaHora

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
