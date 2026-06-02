# Modelagem de Teste Web 01 — (Matheus Alves Abreu)

Registro de Status pela Tela de Notificações 

## Interface

![alt](./testes-matheus/imagem/notificacoepg.png)

## Tabela de Decisão

| Condição / Regra | CT01 | CT02 | CT03 | CT04 |
|---|---|---|---|---|
| R1 — Usuário autenticado | S | S | S | N |
| R2 — Existe medicamento/notificação disponível | S | S | N | N |
| R3 — Usuário seleciona a opção Tomado | S | N | N | N |
| R4 — Usuário seleciona a opção Pular | N | S | N | N |
| Resultado esperado | Status registrado com sucesso | Status registrado com sucesso | Nenhum medicamento cadastrado | Usuário redirecionado para login ou acesso bloqueado |

## Casos de Teste Derivados da Tabela de Decisão

### CT01 — Registrar medicamento como Tomado

| Campo / Ação | Valor |
|---|---|
| Usuário autenticado | Sim |
| Página acessada | notificacoes.html |
| Medicamento/notificação disponível | Sim |
| Ação executada | Clicar no botão “Tomado” |

**Resultado esperado:**

Status registrado com sucesso.

### CT02 — Registrar medicamento como Pular

| Campo / Ação | Valor |
|---|---|
| Usuário autenticado | Sim |
| Página acessada | notificacoes.html |
| Medicamento/notificação disponível | Sim |
| Ação executada | Clicar no botão “Pular” |

**Resultado esperado:**

Status registrado com sucesso.

### CT03 — Acessar notificações sem medicamento cadastrado

| Campo / Ação | Valor |
|---|---|
| Usuário autenticado | Sim |
| Página acessada | notificacoes.html |
| Medicamento/notificação disponível | Não |
| Ação executada | Aguardar carregamento da lista de notificações |

**Resultado esperado:**

Nenhum medicamento cadastrado.

### CT04 — Acessar notificações sem autenticação

| Campo / Ação | Valor |
|---|---|
| Usuário autenticado | Não |
| Página acessada | notificacoes.html |
| Medicamento/notificação disponível | Não aplicável |
| Ação executada | Acessar diretamente a tela de notificações |

**Resultado esperado:**

Usuário redirecionado para a tela de login ou acesso bloqueado.

# Implementação Teste Web 01

# Resultado Teste Web 01

# Modelagem de Teste Web 02 — (Matheus Alves Abreu)

# Implementação Teste Web 02

# Resultado Teste Web 02