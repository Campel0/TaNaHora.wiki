# CT-MAT-03 — Exibição de aviso após cadastro de medicamento

## Identificação

**ID do caso de teste:** CT-MAT-03  
**Título:** Validação da exibição de aviso após cadastro de medicamento  
**Tipo de teste:** Teste de controle de falha  
**Técnica utilizada:** Partição de equivalência  
**Requisito relacionado:** R4 — Notificar usuário em relação à ingestão do medicamento  
**Modo de falha relacionado:** F6 — Alerta não é exibido  
**Funcionalidade testada:** Tela de avisos/notificações de medicamentos  

---

## Objetivo

Validar se, após o cadastro de um medicamento válido, o sistema exibe um aviso na tela de notificações.

Também é verificado se, ao tentar cadastrar um medicamento com campos obrigatórios ausentes, o sistema impede o cadastro e informa que existem campos não preenchidos.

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

| Campo | Valor válido | Valor inválido |
|---|---|---|
| E-mail | matheus@email.com | Não se aplica |
| Senha | 396285a | Não se aplica |
| Nome do medicamento | medicamento | Em branco |
| Dosagem | 500mg | 500mg |
| Intervalo | 1h | 1h |
| Horário inicial | 22:00 | 22:00 |

---

## Partição de equivalência

A técnica de partição de equivalência foi aplicada separando situações em que um aviso deve ou não deve ser exibido após o cadastro de medicamento.

| Partição | Condição | Resultado esperado |
|---|---|---|
| Partição válida | Medicamento cadastrado com os campos obrigatórios preenchidos | O aviso deve ser exibido na tela de notificações |
| Partição inválida | Tentativa de cadastro com campo obrigatório ausente | O sistema deve impedir o cadastro e exibir aviso informando que há campos ausentes |

Neste teste foram utilizadas duas partições: uma válida, para verificar se o aviso aparece após o cadastro correto, e uma inválida, para verificar se o sistema impede o cadastro quando há campos obrigatórios ausentes.

---

## Procedimento de execução

### Cenário 1 — Cadastro válido

1. Abrir o sistema TaNaHora no navegador.
2. Realizar login com um usuário válido.
3. Acessar a tela de cadastro de medicamentos.
4. Preencher os dados do medicamento:
   - Nome: medicamento
   - Dosagem: 500mg
   - Intervalo: 1h
   - Horário inicial: 22:00
5. Salvar o medicamento.
6. Acessar a tela de avisos/notificações.
7. Verificar se algum aviso é exibido na tela de notificações após o cadastro.

### Cenário 2 — Cadastro com campo obrigatório ausente

1. Acessar a tela de cadastro de medicamentos.
2. Deixar o campo **Nome** em branco.
3. Preencher os demais campos:
   - Dosagem: 500mg
   - Intervalo: 1h
   - Horário inicial: 22:00
4. Tentar salvar o medicamento.
5. Verificar se o sistema impede o cadastro.
6. Verificar se o sistema exibe aviso informando que há campos obrigatórios ausentes.
7. Acessar a tela de avisos/notificações.
8. Verificar se nenhum aviso referente ao cadastro inválido foi criado.

---

## Resultado esperado

No cadastro válido, após salvar o medicamento, o sistema deve exibir um aviso na tela de notificações.

Esse aviso deve permitir que o usuário registre uma ação relacionada ao medicamento, como **Tomado** ou **Pular**, caso essas opções estejam disponíveis na interface.

No cadastro inválido, o sistema deve impedir o cadastro do medicamento e exibir um aviso informando que há campos obrigatórios ausentes.

Nenhum aviso deve ser criado na tela de notificações para o medicamento com cadastro inválido.

---

## Resultado obtido

No cenário válido, após cadastrar o medicamento, foi exibido um aviso na tela de notificações.

A interface apresentou opções de ação relacionadas ao aviso, como **Tomado** e **Pular**.

No cenário inválido, ao tentar cadastrar o medicamento com campo obrigatório ausente, o sistema impediu o cadastro e exibiu aviso informando que havia campos ausentes.

---

## Status do teste

**Aprovado.**

---

## Observações

O teste foi considerado aprovado porque o sistema exibiu um aviso após o cadastro válido do medicamento e impediu o cadastro quando havia campo obrigatório ausente.

Entretanto, este caso valida apenas a exibição do aviso após o cadastro e a separação entre cadastro válido e inválido. Ele não valida se o aviso respeita corretamente o horário configurado.

A validação do horário correto da notificação foi tratada em outro caso de teste, no qual foi identificado que o sistema exibe o aviso independentemente do horário configurado.