# CT-MAT-01 — Exibição de aviso no horário configurado

## Identificação

**ID do caso de teste:** CT-MAT-01  
**Título:** Validação da exibição do aviso de medicamento conforme horário configurado  
**Tipo de teste:** Teste de aceite e teste de controle de falha  
**Técnica utilizada:** Análise de valor de borda — BVA2  
**Requisito relacionado:** R4 — Notificar usuário em relação à ingestão do medicamento  
**Modo de falha relacionado:** F5 — Alerta exibido em horário incorreto  
**Funcionalidade testada:** Tela de avisos/notificações de medicamentos  

---

## Objetivo

Validar se o sistema exibe o aviso do medicamento conforme o horário configurado pelo usuário, considerando o intervalo de repetição do alarme.

O teste verifica se o aviso aparece no horário inicial configurado, se deixa de aparecer após o período esperado e se volta a aparecer no próximo horário calculado pelo intervalo de dose.

Este caso cobre os testes:

| Código | Descrição |
|---|---|
| T4 | Recebimento de notificação no horário exato configurado para o medicamento |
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

## Dados de entrada

| Campo | Valor |
|---|---|
| E-mail | matheus@email.com |
| Senha | 396285a |
| Nome do medicamento | medicamento |
| Dosagem | 500mg |
| Intervalo | 1h |
| Horário inicial | 22:00 |

---

## Análise de valor de borda — BVA2

A técnica BVA2 foi aplicada considerando o horário de exibição do aviso como ponto de mudança de comportamento do sistema.

Para este teste, foi considerado um medicamento configurado para iniciar às **22:00**, com intervalo de repetição de **1 hora**.

Também foi considerada a regra de que o aviso deveria permanecer disponível por alguns minutos após o horário configurado, deixando de aparecer a partir de **22:06** caso não seja mais considerado ativo. O próximo aviso deveria ocorrer às **23:00**, respeitando o intervalo de 1 hora.

| Borda | Valores analisados | Regra esperada |
|---|---|---|
| B1 — Horário inicial do aviso | 22:00 | O aviso deve aparecer no horário configurado |
| B2 — Fim da janela de exibição | 22:05 e 22:06 | Até 22:05 o aviso pode permanecer; a partir de 22:06 o aviso deve deixar de aparecer |
| B3 — Próximo horário do intervalo | 22:59 e 23:00 | Às 22:59 o próximo aviso ainda não deve aparecer; às 23:00 o próximo aviso deve aparecer |

---

## Casos analisados no BVA2

| Caso BVA2 | Horário observado | Resultado esperado |
|---|---|---|
| BVA2-01 | 22:00 | O aviso deve aparecer |
| BVA2-02 | 22:05 | O aviso ainda pode permanecer visível |
| BVA2-03 | 22:06 | O aviso deve deixar de aparecer |
| BVA2-04 | 22:59 | O próximo aviso ainda não deve aparecer |
| BVA2-05 | 23:00 | O próximo aviso deve aparecer novamente |

---

## Procedimento de execução

1. Abrir o sistema TaNaHora no navegador.
2. Realizar login com um usuário válido.
3. Acessar a tela de cadastro de medicamentos.
4. Cadastrar um medicamento com os seguintes dados:
   - Nome: medicamento
   - Dosagem: 500mg
   - Intervalo: 1h
   - Horário inicial: 22:00
5. Salvar o medicamento.
6. Acessar a tela de avisos/notificações.
7. Observar se o aviso aparece às 22:00.
8. Observar se o aviso permanece até 22:05.
9. Observar se o aviso deixa de aparecer a partir de 22:06.
10. Observar se o aviso não aparece novamente às 22:59.
11. Observar se o aviso aparece novamente às 23:00, respeitando o intervalo de 1 hora.

---

## Resultado esperado

O sistema deve exibir o aviso do medicamento às **22:00**, horário inicial configurado.

O aviso pode permanecer visível até **22:05**, permitindo que o usuário registre a ação relacionada ao medicamento.

A partir de **22:06**, o aviso deve deixar de aparecer como notificação ativa.

Como o intervalo configurado é de **1 hora**, o próximo aviso deve aparecer somente às **23:00**.

---

## Resultado obtido

Durante a observação da interface, foi identificado que o aviso do medicamento permaneceu visível na tela de notificações independentemente do horário configurado.

O aviso foi exibido fora da regra esperada de horário, não respeitando corretamente as bordas definidas para exibição e remoção do alerta.

Também foi observado que a tela de avisos funciona mais como uma listagem de medicamentos cadastrados do que como uma notificação controlada por horário.

---

## Status do teste

**Reprovado.**

---

## Observações

O teste foi considerado reprovado porque o sistema não respeitou corretamente os limites de horário definidos na análise de valor de borda.

A funcionalidade esperada seria que o aviso aparecesse apenas no horário correspondente ao medicamento e respeitasse o intervalo de repetição configurado.

O comportamento observado indica que o sistema não controla adequadamente o momento de exibição do aviso na tela de notificações.