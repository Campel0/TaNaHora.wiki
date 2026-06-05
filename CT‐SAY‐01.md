# CT-SAY-01 — Tempo de Resposta da API de Login

## Identificação

* **ID do caso de teste:** CT-SAY-02
* **Título:** Validação do tempo de resposta da API de autenticação
* **Tipo de teste:** Teste de desempenho
* **Técnica utilizada:** Análise de Valor de Borda (BVA2)
* **Requisito relacionado:** R3 — Entrar na conta
* **Funcionalidade testada:** Endpoint POST /login

---

## Objetivo

Validar se o endpoint de autenticação responde dentro do limite de desempenho definido no Plano de Qualidade.

O teste verifica se o tempo de resposta da rota POST /login permanece dentro do limite máximo de 2000 ms estabelecido para a aplicação.

---

| Código | Descrição |
|---|---|
| T25 | Teste para verificar se o tempo de requisição do login |
| TF5 | Teste de notificação em horário correto |

---

## Pré-condições

- Frontend acessível pelo navegador.
- Backend em execução.
- Usuário cadastrado no sistema.
- Usuário autenticado no sistema.
- Medicamento cadastrado com horário inicial configurado.
- Tela de avisos/notificações disponível para consulta.
- Teste realizado por observação da interface web.

---