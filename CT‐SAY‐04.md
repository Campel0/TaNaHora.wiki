# CT-SAY-04 — Cadastro de Medicamento sem Horário da Primeira Dose

## Identificação

* **ID do caso de teste:** CT-SAY-04
* **Título:** Validação do campo obrigatório "Horário da Primeira Dose" no cadastro de medicamento
* **Tipo de teste:** Teste de aceite
* **Técnica utilizada:** Partição de Equivalência
* **Requisito relacionado:** R1 — Cadastrar medicamento
* **Modo de falha relacionado:** F1 — Usuário não consegue concluir o cadastro do medicamento
* **Funcionalidade testada:** Cadastro de medicamento

---

## Objetivo

Validar se o sistema impede o cadastro de medicamentos quando o campo **Horário da Primeira Dose** não é preenchido.

O teste verifica se a validação dos campos obrigatórios é realizada corretamente antes do envio das informações para o banco de dados.


| Código | Descrição |
|---|---|
| T14 | Tentativa de cadastro de medicamento deixando o campo "Horário da Primeira Dose" em branco (deve impedir). |

---

## Pré-condições

* Frontend acessível pelo navegador.
* Backend em execução.
* Usuário autenticado no sistema.
* Tela de cadastro de medicamentos acessível.

---

## Dados de Entrada

| Campo | Valor |
|---------|---------|
| Nome | Dipirona |
| Dosagem | 500mg |
| Intervalo | 8 |
| Horário da Primeira Dose | (vazio) |

---

## Partição de Equivalência

### Partições Identificadas

| Partição | Descrição | Resultado Esperado |
|-----------|------------|-------------------|
| P1 | Horário informado corretamente | Cadastro realizado com sucesso |
| P2 | Horário não informado | Cadastro bloqueado |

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
   * Intervalo: 8 horas
4. Deixar o campo **Horário da Primeira Dose** em branco.
5. Clicar em **Cadastrar**.

---

## Resultado Esperado

O sistema deve impedir o cadastro do medicamento e apresentar a mensagem:

> Todos os campos, incluindo a hora de início, são obrigatórios.

Nenhum medicamento deve ser cadastrado no sistema.

---

## Resultado Obtido

Ao tentar cadastrar o medicamento sem informar o horário da primeira dose, o sistema bloqueou a operação e apresentou mensagem informando que todos os campos obrigatórios devem ser preenchidos.

Nenhum registro foi criado na base de dados.

---

## Evidência

| Caso | Resultado Esperado | Resultado Obtido | Status |
|---------|---------|---------|---------|
| PE-02 | Cadastro bloqueado | Cadastro bloqueado | Aprovado |
| PE-02 | Exibição da mensagem de erro | Mensagem exibida corretamente | Aprovado |

<img width="1210" height="797" alt="image" src="https://github.com/user-attachments/assets/618d8961-232c-4f25-aa61-576ea1b32d4f" />

---

## Status do Teste

**Aprovado**

---

## Observações

O sistema validou corretamente o preenchimento do campo **Horário da Primeira Dose**, impedindo o cadastro de medicamentos com informações incompletas. Essa validação é essencial para garantir o correto funcionamento do mecanismo de notificações e lembretes de administração de medicamentos.