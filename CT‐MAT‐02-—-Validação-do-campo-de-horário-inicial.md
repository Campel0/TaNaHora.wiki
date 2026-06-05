# CT-MAT-02 — Validação do campo de horário inicial

## Identificação

**ID do caso de teste:** CT-MAT-02  
**Título:** Validação dos limites do campo de horário inicial  
**Tipo de teste:** Teste de controle de falha  
**Técnica utilizada:** Análise de valor de borda — BVA2  
**Requisito relacionado:** R8 — Validar campos obrigatórios nos formulários  
**Modo de falha relacionado:** F11 — Horário do medicamento salvo em formato inválido  
**Funcionalidade testada:** Cadastro de medicamento  

---

## Objetivo

Validar se o campo de horário inicial do cadastro de medicamento aceita apenas horários dentro do formato válido, impedindo a inserção de valores fora do intervalo permitido.

---

## Pré-condições

- Frontend acessível pelo navegador.
- Backend em execução.
- Usuário cadastrado no sistema.
- Usuário autenticado.
- Tela de cadastro de medicamento disponível.
- Teste realizado por observação da interface web.

---

## Dados de entrada

| Campo | Valor |
|---|---|
| Nome do medicamento | medicamento |
| Dosagem | 500mg |
| Intervalo | 1h |
| Horário inicial válido inferior | 00:00 |
| Horário inicial válido superior | 23:59 |
| Horário inicial inválido | 24:00 |
| Horário inválido extremo | 99:99 |

---

## Análise de valor de borda — BVA2

A técnica BVA2 foi aplicada considerando os limites aceitos pelo campo de horário inicial.

O campo de horário deve aceitar valores no formato de 24 horas, dentro do intervalo de **00:00** até **23:59**. Valores fora desse intervalo devem ser rejeitados pela interface.

| Borda | Valores analisados | Regra esperada |
|---|---|---|
| B1 — Limite inferior válido | 00:00 | O sistema deve aceitar o menor horário válido |
| B2 — Limite superior | 23:59 e 24:00 | 23:59 deve ser aceito; 24:00 deve ser rejeitado |
| B3 — Valor inválido extremo | 99:99 | O sistema deve rejeitar o valor por estar fora do formato esperado |

---

## Casos analisados no BVA2

| Caso BVA2 | Horário informado | Resultado esperado |
|---|---|---|
| BVA2-01 | 00:00 | O sistema deve aceitar o horário |
| BVA2-02 | 23:59 | O sistema deve aceitar o horário |
| BVA2-03 | 24:00 | O sistema deve rejeitar o horário |
| BVA2-04 | 99:99 | O sistema deve rejeitar o horário |

---

## Procedimento de execução

1. Abrir o sistema TaNaHora no navegador.
2. Realizar login com um usuário válido.
3. Acessar a tela de cadastro de medicamentos.
4. Preencher nome, dosagem e intervalo com valores válidos.
5. Informar o horário inicial como **00:00**.
6. Verificar se o campo aceita o valor.
7. Informar o horário inicial como **23:59**.
8. Verificar se o campo aceita o valor.
9. Tentar informar o horário inicial como **24:00**.
10. Verificar se a interface impede ou rejeita o valor.
11. Tentar informar o horário inicial como **99:99**.
12. Verificar se a interface impede ou rejeita o valor.

---

## Resultado esperado

O sistema deve aceitar os horários **00:00** e **23:59**, pois ambos estão dentro do intervalo válido.

O sistema deve rejeitar os valores **24:00** e **99:99**, pois não representam horários válidos no formato esperado.

---

## Resultado obtido

A interface permitiu a inserção de horários válidos dentro do padrão esperado, como **00:00** e **23:59**.

Ao tentar inserir valores fora do padrão, como **24:00** e **99:99**, o campo de horário não permitiu a entrada inválida pela interface.

---

## Status do teste

**Aprovado.**

---

## Observações

O teste foi considerado aprovado porque o campo de horário da interface restringe a entrada a valores compatíveis com o formato de horário.

Esse comportamento impede que horários inválidos sejam cadastrados diretamente pela interface, reduzindo o risco de salvar um medicamento com horário inicial fora do padrão esperado.