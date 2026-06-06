# CT-SAY-03— Cadastro de Medicamento sem Intervalo

## Identificação

* **ID do caso de teste:** CT-SAY-03
* **Título:** Validação do campo obrigatório "Intervalo" no cadastro de medicamento
* **Tipo de teste:** Teste de aceite
* **Técnica utilizada:** Partição de Equivalência
* **Requisito relacionado:** R1 — Cadastrar medicamento
* **Modo de falha relacionado:** F1 — Usuário não consegue concluir o cadastro do medicamento
* **Funcionalidade testada:** Cadastro de medicamento

---

## Objetivo

Validar se o sistema impede o cadastro de medicamentos quando o campo **Intervalo** não é preenchido.

O teste verifica se a validação dos campos obrigatórios está funcionando corretamente antes do envio dos dados ao sistema.


| Código | Descrição |
|---|---|
| T13 | Tentativa de cadastro de medicamento deixando o campo "intervalo" em branco (deve impedir). |

---

## Pré-condições

* Frontend acessível pelo navegador.
* Backend em execução.
* Usuário autenticado.
* Tela de cadastro de medicamentos acessível.

---

## Dados de Entrada

| Campo | Valor |
|---------|---------|
| Nome | Dipirona |
| Dosagem | 500mg |
| Intervalo | (vazio) |
| Hora de início | 08:00 |

---

## Partição de Equivalência

### Partições Identificadas

| Partição | Descrição | Resultado Esperado |
|-----------|------------|-------------------|
| P1 | Intervalo preenchido corretamente | Cadastro realizado com sucesso |
| P2 | Intervalo não informado | Cadastro bloqueado |

---

## Casos de Teste Derivados

| Caso | Partição | Resultado Esperado |
|--------|-----------|-------------------|
| PE-01 | P1 | Cadastro realizado com sucesso |
| PE-02 | P2 | Exibir mensagem de campo obrigatório |

---

## Procedimento de Execução

1. Realizar login no sistema.
2. Acessar a tela de cadastro de medicamentos.
3. Informar:
   * Nome: Dipirona
   * Dosagem: 500mg
   * Hora de início: 08:00
4. Deixar o campo **Intervalo** em branco.
5. Clicar em **Cadastrar**.

---

## Resultado Esperado

O sistema deve impedir o cadastro do medicamento e apresentar a mensagem:

> Todos os campos, incluindo a hora de início, são obrigatórios.

Nenhum medicamento deve ser registrado na base de dados.

---

## Resultado Obtido

Ao tentar cadastrar o medicamento sem informar o intervalo, o sistema bloqueou a operação e apresentou mensagem informando que todos os campos obrigatórios devem ser preenchidos.

Nenhum registro foi criado no banco de dados.

---

## Evidência

| Caso | Resultado Esperado | Resultado Obtido | Status |
|---------|---------|---------|---------|
| PE-02 | Cadastro bloqueado | Cadastro bloqueado | Aprovado |
| PE-02 | Exibição de mensagem de erro | Mensagem exibida corretamente | Aprovado |


<img width="1212" height="687" alt="image" src="https://github.com/user-attachments/assets/eab94b6b-549b-4eb3-b1c8-3eae55c75a12" />


---

## Status do Teste

**Aprovado**

---

## Observações

O sistema validou corretamente o preenchimento do campo **Intervalo**, impedindo o cadastro de medicamentos com informações incompletas e garantindo a integridade dos dados necessários para o cálculo das notificações.