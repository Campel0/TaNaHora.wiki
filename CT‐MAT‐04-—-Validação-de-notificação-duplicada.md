# CT-MAT-04 — Verificação de aviso único na tela de notificações

## Identificação

**ID do caso de teste:** CT-MAT-04  
**Título:** Validação da exibição única do aviso de medicamento  
**Tipo de teste:** Teste de controle de falha  
**Técnica utilizada:** Tabela de decisão  
**Requisito relacionado:** R4 — Notificar usuário em relação à ingestão do medicamento  
**Modo de falha relacionado:** F16 — Notificação duplicada é enviada  
**Funcionalidade testada:** Tela de avisos/notificações de medicamentos  

---

## Objetivo

Validar se o sistema controla corretamente a exibição dos avisos de medicamentos na tela de notificações, verificando se o aviso é exibido de forma única, se respeita o horário configurado e se deixa de aparecer após o usuário selecionar **Tomado** ou **Pular**.

Este caso cobre o teste:

| Código | Descrição |
|---|---|
| TF16 | Teste de notificação duplicada |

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
| Intervalo | 1h |
| Horário inicial | 22:00 |

---

## Tabela de decisão

A técnica de tabela de decisão foi aplicada considerando as condições que influenciam a exibição do aviso na tela de notificações.

| Caso | Medicamento registrado? | Verificar notificação no horário? | Verificar notificação após selecionar Tomado/Pular? | Resultado esperado |
|---|---|---|---|---|
| C1 | Não | Não | Não | Nenhum aviso deve ser exibido |
| C2 | Sim | Não | Não | O aviso não deve ser exibido antes do horário configurado |
| C3 | Sim | Sim | Não | O aviso deve ser exibido no horário configurado, de forma única |
| C4 | Sim | Sim | Sim | Após selecionar **Tomado** ou **Pular**, o aviso deve deixar de aparecer e não deve ser exibido novamente como notificação ativa |

---

## Procedimento de execução

### Cenário C1 — Sem medicamento registrado

1. Acessar o sistema TaNaHora.
2. Realizar login com usuário válido.
3. Acessar a tela de avisos/notificações.
4. Verificar se algum aviso é exibido sem haver medicamento cadastrado.

### Cenário C2 — Medicamento registrado antes do horário

1. Acessar a tela de cadastro de medicamentos.
2. Cadastrar um medicamento com horário futuro.
3. Acessar a tela de avisos/notificações antes do horário configurado.
4. Verificar se o aviso é exibido antes do horário.

### Cenário C3 — Medicamento registrado no horário

1. Cadastrar um medicamento com horário definido.
2. Aguardar até o horário configurado.
3. Acessar a tela de avisos/notificações.
4. Verificar se o aviso é exibido no horário configurado.
5. Verificar se o aviso aparece apenas uma vez na tela.

### Cenário C4 — Após selecionar Tomado ou Pular

1. Com o aviso visível na tela de notificações, selecionar a opção **Tomado** ou **Pular**.
2. Recarregar a tela de notificações.
3. Verificar se o aviso deixou de aparecer.
4. Verificar se o aviso não foi exibido novamente como notificação ativa.

---

## Resultado esperado

O sistema não deve exibir avisos quando não houver medicamento registrado.

Antes do horário configurado, o aviso não deve aparecer na tela de notificações.

No horário configurado, o sistema deve exibir **apenas um aviso** correspondente ao medicamento, evitando notificações duplicadas.

Após o usuário selecionar **Tomado** ou **Pular**, o aviso deve deixar de aparecer e não deve voltar a ser exibido como notificação ativa para o mesmo horário.

---

## Resultado obtido

Durante a observação da interface, foi identificado que o sistema exibe o aviso do medicamento na tela de notificações independentemente do horário configurado.

Também foi observado que, após selecionar **Tomado** ou **Pular**, o aviso continuou aparecendo na tela de notificações.

Não foi identificado controle adequado para impedir a persistência do aviso após a ação do usuário.

---

## Status do teste

| Caso | Resultado esperado | Resultado obtido | Status |
|---|---|---|---|
| C1 | Nenhum aviso deve ser exibido sem medicamento registrado | Nenhum aviso foi exibido | Aprovado |
| C2 | Aviso não deve aparecer antes do horário configurado | O aviso apareceu antes do horário configurado | Reprovado |
| C3 | Aviso deve aparecer no horário configurado, de forma única | O aviso aparece, mas sem controle claro do horário | Reprovado |
| C4 | Aviso deve deixar de aparecer após Tomado/Pular | O aviso continuou aparecendo após a ação | Reprovado |

**Status geral do caso de teste:** Reprovado.

---

## Observações

O teste foi considerado reprovado porque o sistema não controla corretamente a exibição dos avisos na tela de notificações.

O aviso aparece independentemente do horário configurado e permanece visível mesmo após o usuário selecionar **Tomado** ou **Pular**.

Esse comportamento indica falha no controle de estado da notificação. Além disso, o sistema não garante que o aviso seja tratado como uma notificação única associada a um horário específico.