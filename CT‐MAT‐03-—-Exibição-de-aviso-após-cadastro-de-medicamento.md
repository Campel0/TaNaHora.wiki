# CT-MAT-03 — Exibição de aviso após cadastro de medicamento

## Identificação

**ID do caso de teste:** CT-MAT-03  
**Título:** Validação da exibição de aviso após cadastro de medicamento  
**Tipo de teste:** Teste de controle de falha  
**Técnica utilizada:** Partição de equivalência  
**Requisito relacionado:** R4 — Notificar usuário em relação à ingestão do medicamento  
**Requisito relacionado:** R8 — Validar campos obrigatórios nos formulários  
**Requisito relacionado:** R10 — Exibir mensagens de erro orientativas ao usuário  
**Modo de falha relacionado:** F6 — Alerta não é exibido  
**Funcionalidade testada:** Cadastro de medicamento e tela de avisos/notificações  

---

## Objetivo

Validar se, após o cadastro de um medicamento válido, o sistema exibe um aviso na tela de notificações.

Além disso, validar se o sistema impede o cadastro quando há campos obrigatórios ausentes ou quando o campo de intervalo é preenchido com valor inválido.

Este caso cobre o teste:

| Código | Descrição |
|---|---|
| TF6 | Teste de exibição da notificação após cadastro |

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

| Partição | Nome do medicamento | Dosagem | Intervalo | Horário inicial | Tipo de entrada |
|---|---|---|---|---|---|
| P1 | medicamento | 500mg | 1 | 22:00 | Dados válidos |
| Pi1 | medicamento | 500mg | vazio | 22:00 | Campo obrigatório ausente |
| Pi2 | medicamento | 500mg | abc | 22:00 | Intervalo inválido |

---

## Partição de equivalência

A técnica de partição de equivalência foi aplicada separando entradas válidas e inválidas para o cadastro de medicamento.

| Partição | Condição | Resultado esperado |
|---|---|---|
| P1 — Partição válida | Medicamento cadastrado com nome, dosagem, intervalo numérico e horário inicial preenchidos corretamente | O medicamento deve ser cadastrado e o aviso deve ser exibido na tela de notificações |
| Pi1 — Partição inválida 1 | Medicamento cadastrado com campo obrigatório ausente | O sistema deve impedir o cadastro e exibir aviso informando que há campos ausentes |
| Pi2 — Partição inválida 2 | Medicamento cadastrado com o campo intervalo preenchido com letras | O sistema deve impedir o cadastro e exibir aviso informando: “Preencha o campo de intervalo com um número” |

---

## Procedimento de execução

### Cenário P1 — Cadastro válido

1. Abrir o sistema TaNaHora no navegador.
2. Realizar login com um usuário válido.
3. Acessar a tela de cadastro de medicamentos.
4. Preencher os dados do medicamento:
   - Nome: medicamento
   - Dosagem: 500mg
   - Intervalo: 1
   - Horário inicial: 22:00
5. Salvar o medicamento.
6. Acessar a tela de avisos/notificações.
7. Verificar se algum aviso é exibido na tela de notificações após o cadastro.

### Cenário Pi1 — Cadastro com campo obrigatório ausente

1. Abrir o sistema TaNaHora no navegador.
2. Realizar login com um usuário válido.
3. Acessar a tela de cadastro de medicamentos.
4. Preencher parcialmente os dados do medicamento:
   - Nome: medicamento
   - Dosagem: 500mg
   - Intervalo: vazio
   - Horário inicial: 22:00
5. Tentar salvar o medicamento.
6. Verificar se o sistema impede o cadastro.
7. Verificar se o sistema exibe aviso informando que há campos ausentes.

### Cenário Pi2 — Cadastro com intervalo inválido

1. Abrir o sistema TaNaHora no navegador.
2. Realizar login com um usuário válido.
3. Acessar a tela de cadastro de medicamentos.
4. Preencher os dados do medicamento:
   - Nome: medicamento
   - Dosagem: 500mg
   - Intervalo: abc
   - Horário inicial: 22:00
5. Tentar salvar o medicamento.
6. Verificar se o sistema impede o cadastro.
7. Verificar se o sistema exibe mensagem orientativa informando que o campo intervalo deve ser preenchido com um número.

---

## Resultado esperado

No cenário **P1**, após o cadastro válido do medicamento, o sistema deve exibir um aviso na tela de notificações.

No cenário **Pi1**, o sistema deve impedir o cadastro e exibir aviso informando que há campos obrigatórios ausentes.

No cenário **Pi2**, o sistema deve impedir o cadastro e exibir uma mensagem orientativa, como: **“Preencha o campo de intervalo com um número”**.

---

## Resultado obtido

No cenário **P1**, após cadastrar o medicamento com dados válidos, foi exibido um aviso na tela de notificações.

No cenário **Pi1**, ao tentar cadastrar o medicamento com campo obrigatório ausente, o sistema impediu o cadastro e exibiu aviso informando que havia campos ausentes.

No cenário **Pi2**, ao preencher o campo intervalo com letras, o sistema não impediu o cadastro. O medicamento foi cadastrado mesmo com o intervalo preenchido de forma inválida.

---

## Status do teste

| Partição | Resultado esperado | Resultado obtido | Status |
|---|---|---|---|
| P1 | Cadastrar medicamento válido e exibir aviso na tela de notificações | O medicamento foi cadastrado e o aviso foi exibido | Aprovado |
| Pi1 | Impedir cadastro com campo obrigatório ausente e exibir aviso | O sistema impediu o cadastro e informou que havia campos ausentes | Aprovado |
| Pi2 | Impedir cadastro com intervalo inválido e exibir mensagem orientativa | O sistema aceitou letras no campo intervalo e cadastrou o medicamento | Reprovado |

**Status geral do caso de teste:** Reprovado parcialmente.

---

## Observações

O teste confirmou que o sistema exibe um aviso após o cadastro válido do medicamento.

Também foi confirmado que o sistema valida campos obrigatórios ausentes, exibindo aviso ao usuário.

Entretanto, foi identificado que o campo **intervalo** aceita valores não numéricos, como letras. O comportamento esperado seria impedir o cadastro e exibir uma mensagem orientativa informando que o campo deve ser preenchido com um número.

Dessa forma, o caso de teste foi considerado parcialmente reprovado, pois duas partições apresentaram o comportamento esperado e uma partição apresentou falha.