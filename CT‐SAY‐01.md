# CT-SAY-01 — Tempo de Resposta da API de Login

## Identificação

* **ID do caso de teste:** CT-SAY-02
* **Título:** Validação do tempo de resposta da API de autenticação
* **Tipo de teste:** Teste de desempenho
* **Técnica utilizada:** Análise de Valor de Borda (BVA2)
* **Requisito relacionado:** R3 — Entrar na conta
* **Funcionalidade testada:** desempenho do Endpoint POST /login

---

## Objetivo

Validar se o endpoint de autenticação responde dentro do limite de desempenho definido no Plano de Qualidade.

O teste verifica se o tempo de resposta da rota POST /login permanece dentro do limite máximo de 2000 ms estabelecido para a aplicação.

---

| Código | Descrição |
|---|---|
| T25 | Teste para verificar o tempo de requisição do login |
| TF5 | Teste de notificação em horário correto |

---

## Pré-condições

* Backend do TaNaHora em execução.
* Banco de dados disponível.
* Usuário previamente cadastrado.
* Apache JMeter instalado.
* Endpoint de login acessível.

---

## Dados de entrada

| Campo | Valor |
|---------|---------|
| Email | 123@gmail.com |
| Senha | 12345 |
