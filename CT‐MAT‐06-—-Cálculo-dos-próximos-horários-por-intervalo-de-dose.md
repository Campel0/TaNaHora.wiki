# CT-MAT-06 — Cálculo dos próximos horários por intervalo de dose

## Identificação

**ID do caso de teste:** CT-MAT-06  
**Título:** Validação do cálculo dos próximos horários por intervalo de dose  
**Tipo de teste:** Teste de aceite  
**Técnica utilizada:** Tabela de decisão  
**Requisito relacionado:** R4 — Notificar usuário em relação à ingestão do medicamento  
**Funcionalidade testada:** Cadastro de medicamento e geração dos próximos horários de notificação  

---

## Objetivo

Validar se o sistema calcula corretamente os próximos horários de notificação de um medicamento a partir do horário inicial e do intervalo de dose informado pelo usuário.

Este caso cobre o teste:

| Código | Descrição |
|---|---|
| T21 | Validação de intervalo de dose e próximos horários |

---

## Pré-condições

- Frontend acessível pelo navegador.
- Backend em execução.
- Usuário cadastrado no sistema.
- Usuário autenticado no sistema.
- Tela de cadastro de medicamentos disponível.
- Tela de avisos/notificações disponível.
- Teste realizado por observação da interface web.

---

## Dados de entrada

| Campo | Valor |
|---|---|
| E-mail | matheus@email.com |
| Senha | 396285a |
| Nome do medicamento | medicamento |
| Dosagem | 500mg |
| Horário inicial | 22:00 |
| Intervalo válido | 1 |
| Intervalo inválido | abc |

---

## Tabela de decisão

A técnica de tabela de decisão foi aplicada considerando as condições necessárias para que o sistema calcule os próximos horários de notificação.

| Caso | Medicamento cadastrado? | Horário inicial válido? | Intervalo válido? | Resultado esperado |
|---|---|---|---|---|
| C1 | Sim | Sim | Sim | O sistema deve calcular os próximos horários de notificação com base no horário inicial e no intervalo informado |
| C2 | Sim | Sim | Não | O sistema deve impedir o cadastro ou impedir o cálculo, informando que o intervalo deve ser numérico |
| C3 | Sim | Não | Sim | O sistema deve impedir o cadastro ou impedir o cálculo, informando que o horário inicial é inválido |
| C4 | Não | Não | Não | O sistema não deve calcular nem exibir próximos horários |

---

## Procedimento de execução

### Cenário C1 — Medicamento com horário e intervalo válidos

1. Abrir o sistema TaNaHora no navegador.
2. Realizar login com um usuário válido.
3. Acessar a tela de cadastro de medicamentos.
4. Preencher os dados do medicamento:
   - Nome: medicamento
   - Dosagem: 500mg
   - Horário inicial: 22:00
   - Intervalo: 1
5. Salvar o medicamento.
6. Acessar a tela de avisos/notificações.
7. Verificar se o sistema calcula ou exibe os próximos horários de notificação.
8. Verificar se os próximos horários seguem o intervalo informado.

### Cenário C2 — Medicamento com intervalo inválido

1. Acessar a tela de cadastro de medicamentos.
2. Preencher os dados do medicamento:
   - Nome: medicamento
   - Dosagem: 500mg
   - Horário inicial: 22:00
   - Intervalo: abc
3. Tentar salvar o medicamento.
4. Verificar se o sistema impede o cadastro ou impede o cálculo dos próximos horários.
5. Verificar se o sistema exibe mensagem orientativa informando que o intervalo deve ser numérico.

### Cenário C3 — Medicamento com horário inicial inválido

1. Acessar a tela de cadastro de medicamentos.
2. Preencher os dados do medicamento:
   - Nome: medicamento
   - Dosagem: 500mg
   - Horário inicial: valor inválido
   - Intervalo: 1
3. Tentar salvar o medicamento.
4. Verificar se o sistema impede o cadastro ou impede o cálculo dos próximos horários.
5. Verificar se o sistema exibe mensagem orientativa informando que o horário inicial é inválido.

### Cenário C4 — Sem medicamento cadastrado

1. Acessar a tela de avisos/notificações.
2. Verificar se o sistema exibe próximos horários sem haver medicamento cadastrado.

---

## Resultado esperado

No cenário **C1**, com medicamento cadastrado, horário inicial válido e intervalo válido, o sistema deve calcular os próximos horários de notificação com base no intervalo informado.

Por exemplo, considerando horário inicial **22:00** e intervalo de **1 hora**, os próximos horários esperados seriam:

| Ordem | Horário esperado |
|---|---|
| 1º horário | 22:00 |
| 2º horário | 23:00 |
| 3º horário | 00:00 |

No cenário **C2**, caso o intervalo seja preenchido com valor inválido, o sistema deve impedir o cadastro ou impedir o cálculo dos próximos horários, exibindo uma mensagem orientativa.

No cenário **C3**, caso o horário inicial seja inválido, o sistema deve impedir o cadastro ou impedir o cálculo dos próximos horários, exibindo uma mensagem orientativa.

No cenário **C4**, sem medicamento cadastrado, o sistema não deve calcular nem exibir próximos horários.

---

## Resultado obtido

No cenário **C1**, o medicamento foi cadastrado, porém não foi identificado cálculo ou exibição clara dos próximos horários de notificação com base no intervalo informado.

No cenário **C2**, ao preencher o intervalo com letras, o sistema aceitou o valor inválido e permitiu o cadastro do medicamento.

No cenário **C3**, o campo de horário inicial não permitiu inserir manualmente um horário em formato inválido pela interface utilizada no navegador.

No cenário **C4**, sem medicamento cadastrado, não foram exibidos próximos horários de notificação.

---

## Status do teste

| Caso | Resultado esperado | Resultado obtido | Status |
|---|---|---|---|
| C1 | Calcular próximos horários com base no horário inicial e intervalo válido | Não foi identificado cálculo ou exibição clara dos próximos horários | Reprovado |
| C2 | Impedir intervalo inválido e exibir mensagem orientativa | O sistema aceitou letras no campo intervalo | Reprovado |
| C3 | Impedir horário inicial inválido | A interface não permitiu inserir horário inválido manualmente | Aprovado |
| C4 | Não exibir próximos horários sem medicamento cadastrado | Próximos horários não foram exibidos | Aprovado |

**Status geral do caso de teste:** Reprovado.

---

## Observações

O teste foi considerado reprovado porque não foi identificado cálculo ou exibição clara dos próximos horários de notificação a partir do intervalo informado.

Também foi observada falha no campo **intervalo**, pois o sistema aceitou letras em um campo que deveria receber apenas valores numéricos.

Apesar de o campo de horário inicial impedir a inserção manual de valores inválidos pela interface do navegador, o sistema não demonstrou corretamente a geração dos próximos horários esperados para o medicamento.