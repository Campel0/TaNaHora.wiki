# Modelagem de Teste Web 01 — (Matheus Alves Abreu)

Registro de Status pela Tela de Notificações 

## Interface

![alt](./testes-matheus/imagem/notificacoepg.png)

## Tabela de Decisão

| Condição / Regra | CT01 | CT02 | CT03 | CT04 |
|---|---|---|---|---|
| R1 — Usuário autenticado | S | S | S | N |
| R2 — Existe medicamento/notificação disponível | S | S | N | - |
| R3 — Usuário seleciona a opção Tomado | S | N | - | - |
| R4 — Usuário seleciona a opção Pular | N | S | - | - |
| Resultado esperado | Status registrado com sucesso | Status registrado com sucesso | Nenhum medicamento cadastrado | Usuário redirecionado para login ou acesso bloqueado |

## Casos de Teste Derivados da Tabela de Decisão

### CT01 — Registrar medicamento como Tomado

| Campo / Condição | Valor |
|---|---|
| Usuário autenticado | Sim |
| Página acessada | notificacoes.html |
| Medicamento/notificação disponível | Sim |
| Ação executada | Clicar no botão “Tomado” |

**Resultado esperado:**

Status registrado com sucesso.

### CT02 — Registrar medicamento como Pular

| Campo / Condição | Valor |
|---|---|
| Usuário autenticado | Sim |
| Página acessada | notificacoes.html |
| Medicamento/notificação disponível | Sim |
| Ação executada | Clicar no botão “Pular” |

**Resultado esperado:**

Status registrado com sucesso.

### CT03 — Acessar notificações sem medicamento cadastrado

| Campo / Condição | Valor |
|---|---|
| Usuário autenticado | Sim |
| Página acessada | notificacoes.html |
| Medicamento/notificação disponível | Não |
| Ação executada | Aguardar carregamento da lista de notificações |

**Resultado esperado:**

Nenhum medicamento cadastrado.

### CT04 — Acessar notificações sem autenticação

| Campo / Condição | Valor |
|---|---|
| Usuário autenticado | Não |
| Página acessada | notificacoes.html |
| Medicamento/notificação disponível | Não aplicável |
| Ação executada | Acessar diretamente a tela de notificações |

**Resultado esperado:**

Usuário redirecionado para login ou acesso bloqueado.

# Implementação Teste Web 01
## Arquivo de implementação

A implementação do Teste Web 01 foi realizada utilizando Robot Framework com SeleniumLibrary.

O arquivo `.robot` com a suíte de testes está disponível no repositório do projeto:

[notificacoes.robot](https://github.com/Campel0/TaNaHora/blob/main/testes-matheus/robotselenium/notificacoes.robot)
# Resultado Teste Web 01

# Modelagem de Teste Web 02 — (Matheus Alves Abreu)

# Implementação Teste Web 02

# Resultado Teste Web 02