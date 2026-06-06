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
| T3 | Login informando e-mail e senha corretos previamente cadastrados |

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

# Análise de Valor de Borda — BVA2

A técnica BVA2 foi aplicada considerando o limite máximo aceitável de resposta definido para o endpoint de login.

### Limite estabelecido:
* `POST /login` ≤ 2000 ms

---

### Bordas analisadas

| Borda | Valores analisados | Resultado Esperado |
| :--- | :--- | :--- |
| **B1** | 1999 ms | Aprovação |
| **B2** | 2000 ms | Aprovação |
| **B3** | 2001 ms | Reprovação |

---

### Casos analisados

| Caso BVA2 | Tempo observado | Resultado esperado |
| :--- | :--- | :--- |
| **BVA2-01** | 1999 ms | Aprovar |
| **BVA2-02** | 2000 ms | Aprovar |
| **BVA2-03** | 2001 ms | Reprovar |

---

# Procedimento de Execução

1. Abrir o **Apache JMeter**.
2. Criar um **Test Plan**.
3. Adicionar um **Thread Group**.
4. Configurar o *Thread Group*:
   * **Número de usuários:** 10
   * **Ramp-Up:** 1 segundo
   * **Loop Count:** 10
5. Adicionar um **HTTP Request**.
6. Configurar o *HTTP Request*:
   * **Método:** `POST`
   * **URL:** `http://localhost:3000/login`
7. Adicionar um **HTTP Header Manager**.
8. Inserir no cabeçalho:
   
   | Header | Valor |
   | :--- | :--- |
   | `Content-Type` | `application/json` |

9. Inserir o corpo da requisição (*Body Data*):

   ```json
   {
     "email": "123@gmail.com",
     "senha": "12345"
   }

---

# Resultados do Teste de Desempenho

###Resultado Esperado
* O endpoint `POST /login` deve responder em até **2000 ms**.
* Caso o tempo médio de resposta ultrapasse esse limite, o requisito de desempenho será considerado não atendido.

---

###Resultado Obtido
* Durante a execução do teste utilizando o Apache JMeter, foi observado que o endpoint respondeu com um **tempo médio de 1327 ms**.
* A autenticação foi realizada com sucesso em todas as requisições executadas.

| Métrica | Limite Esperado | Valor Obtido | Status |
| :--- | :---: | :---: | :---: |
| **Tempo Médio de Resposta** | ≤ 2000 ms | 1327 ms | ✅ **APROVADO** |


###Evidência
<img width="1515" height="418" alt="image" src="https://github.com/user-attachments/assets/c1f13c33-8414-43c0-a6ae-458407914367" />


### Observações

O endpoint POST /login apresentou desempenho satisfatório durante a execução do teste.

O tempo médio observado permaneceu significativamente abaixo do limite máximo de 2000 ms definido no Plano de Qualidade, demonstrando conformidade com o atributo de qualidade Eficiência de Desempenho da ISO 25010.
