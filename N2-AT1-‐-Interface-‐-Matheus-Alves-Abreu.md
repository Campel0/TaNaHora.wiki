# Modelagem de Teste Web 01 — (Matheus Alves Abreu)

Registro de Status pela Tela de Notificações 

## Interface

![Tela de notificações](https://github.com/Campel0/TaNaHora/blob/main/testes-matheus/imagem/notificacoepg.png)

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

# Resultado Teste Web 01 — Registro de Status pela Tela de Notificações

## Resultados da Execução

## Ambiente de Testes

| Item | Valor |
|---|---|
| Ferramenta | Robot Framework |
| Biblioteca | SeleniumLibrary |
| Navegador | Google Chrome |
| Ambiente | Localhost |
| URL | http://127.0.0.1:8080/notificacoes.html |
| Data de execução | 23/06/2026 |

## Evidências dos Casos de Teste

| Caso de Teste | Resultado Esperado | Resultado Obtido | Status |
|---|---|---|---|
| CT01 — Registrar medicamento como Tomado | Status registrado com sucesso | Status registrado com sucesso | Aprovado |
| CT02 — Registrar medicamento como Pular | Status registrado com sucesso | Status registrado com sucesso | Aprovado |
| CT03 — Acessar notificações sem medicamento cadastrado | Nenhum medicamento cadastrado | Nenhum medicamento cadastrado | Aprovado |
| CT04 — Acessar notificações sem autenticação | Usuário redirecionado para login ou acesso bloqueado | Usuário redirecionado para login | Aprovado |

## Arquivos de Evidência da Execução

Os arquivos abaixo foram gerados automaticamente pelo Robot Framework após a execução da suíte de testes:

| Arquivo | Descrição | Link |
|---|---|---|
| report.html | Resumo executivo da execução dos testes | [Abrir report.html](https://github.com/Campel0/TaNaHora/blob/main/testes-matheus/robotselenium/report.html) |
| log.html | Log detalhado da execução dos testes | [Abrir log.html](https://github.com/Campel0/TaNaHora/blob/main/testes-matheus/robotselenium/log.html) |
| output.xml | Resultado bruto da execução dos testes | [Abrir output.xml](https://github.com/Campel0/TaNaHora/blob/main/testes-matheus/robotselenium/output.xml) |
| notificacoes.robot | Arquivo de implementação da suíte de teste | [Abrir notificacoes.robot](https://github.com/Campel0/TaNaHora/blob/main/testes-matheus/robotselenium/notificacoes.robot) |

## Comando de execução utilizado

```bash
robot notificacoes.robot
```

## Resumo dos Resultados

| Total de testes | Aprovados | Reprovados |
|---|---|---|
| 4 | 4 | 0 |

## Conclusão

Os testes automatizados executados utilizando Robot Framework e SeleniumLibrary apresentaram conformidade com o comportamento esperado da tela de notificações. Os cenários de registro de status como “Tomado” e “Pular” foram aprovados, assim como os cenários de ausência de medicamento cadastrado e acesso sem autenticação.

# Modelagem de Teste Web 02 — (Matheus Alves Abreu)
Consulta de Histórico pela Interface
## Modelagem de Teste Web — Particionamento de Equivalência

## Interface

![Tela de histórico](https://github.com/Campel0/TaNaHora/blob/main/testes-matheus/robotselenium2/selenium-screenshot-1.png)

## Partições de Equivalência

| Índice | Partição | Descrição | Resultado Esperado |
|---|---|---|---|
| P1 | Usuário autenticado com histórico existente | O usuário está logado e possui registros de administração de medicamentos no histórico | Os registros do histórico são exibidos na interface |
| P2 | Usuário autenticado sem histórico existente | O usuário está logado, mas não possui registros de administração de medicamentos no histórico | A interface informa que nenhum registro foi encontrado |
| P3 | Usuário não autenticado | O usuário tenta acessar diretamente a tela de histórico sem estar logado | Usuário redirecionado para login ou acesso bloqueado |

## Casos de Teste Derivados do Particionamento de Equivalência

### CT01 — Consultar histórico com registros existentes

| Campo / Condição | Valor |
|---|---|
| Usuário autenticado | Sim |
| Página acessada | historico.html |
| Histórico existente | Sim |
| Ação executada | Aguardar carregamento da tela de histórico |

**Resultado esperado:**

Os registros do histórico são exibidos na interface.

### CT02 — Consultar histórico sem registros existentes

| Campo / Condição | Valor |
|---|---|
| Usuário autenticado | Sim |
| Página acessada | historico.html |
| Histórico existente | Não |
| Ação executada | Aguardar carregamento da tela de histórico |

**Resultado esperado:**

A interface informa que nenhum registro foi encontrado.

### CT03 — Acessar histórico sem autenticação

| Campo / Condição | Valor |
|---|---|
| Usuário autenticado | Não |
| Página acessada | historico.html |
| Histórico existente | Não aplicável |
| Ação executada | Acessar diretamente a tela de histórico |

**Resultado esperado:**

Usuário redirecionado para login ou acesso bloqueado.

# Implementação Teste Web 02

## Arquivo de implementação

A implementação do Teste Web 02 foi realizada utilizando Robot Framework com SeleniumLibrary.

O arquivo `.robot` com a suíte de testes está disponível no repositório do projeto:

[historico.robot](https://github.com/Campel0/TaNaHora/blob/main/testes-matheus/robotselenium2/historico.robot)

# Resultado Teste Web 02

## Resultados da Execução

## Ambiente de Testes

| Item | Valor |
|---|---|
| Ferramenta | Robot Framework |
| Biblioteca | SeleniumLibrary |
| Navegador | Google Chrome |
| Ambiente | Localhost |
| URL | http://127.0.0.1:8080/historico.html |
| Data de execução | 03/06/2026 |

## Evidências dos Casos de Teste

| Caso de Teste | Resultado Esperado | Resultado Obtido | Status |
|---|---|---|---|
| CT01 — Consultar histórico com registros existentes | O sistema deve exibir pelo menos um item no histórico | O sistema exibiu pelo menos um item no histórico | Aprovado |
| CT02 — Consultar histórico sem registros existentes | O sistema não deve exibir itens de histórico | O sistema exibiu um elemento com o seletor `xpath=//ul[@id='lista']/li` | Reprovado |
| CT03 — Acessar histórico sem autenticação | Usuário redirecionado para login ou acesso bloqueado | Usuário redirecionado para login | Aprovado |

## Arquivos de Evidência da Execução

Os arquivos abaixo foram gerados automaticamente pelo Robot Framework após a execução da suíte de testes:

| Arquivo | Descrição | Link |
|---|---|---|
| report.html | Resumo executivo da execução dos testes | [Abrir report.html](https://github.com/Campel0/TaNaHora/blob/main/testes-matheus/robotselenium2/report.html) |
| log.html | Log detalhado da execução dos testes | [Abrir log.html](https://github.com/Campel0/TaNaHora/blob/main/testes-matheus/robotselenium2/log.html) |
| output.xml | Resultado bruto da execução dos testes | [Abrir output.xml](https://github.com/Campel0/TaNaHora/blob/main/testes-matheus/robotselenium2/output.xml) |
| historico.robot | Arquivo de implementação da suíte de teste | [Abrir historico.robot](https://github.com/Campel0/TaNaHora/blob/main/testes-matheus/robotselenium2/historico.robot) |

## Comando de execução utilizado

```bash
robot historico.robot
```

## Resumo dos Resultados

| Total de testes | Aprovados | Reprovados |
|---|---|---|
| 3 | 2 | 1 |

## Conclusão

Os testes automatizados executados utilizando Robot Framework e SeleniumLibrary validaram parcialmente o comportamento esperado da tela de histórico.

O CT01 foi aprovado, pois a interface exibiu pelo menos um item no histórico para um usuário com registros existentes. O CT03 também foi aprovado, pois o sistema bloqueou o acesso sem autenticação, redirecionando o usuário para a tela de login.

O CT02 foi reprovado porque a interface utiliza o mesmo seletor `xpath=//ul[@id='lista']/li` tanto para exibir registros reais do histórico quanto para exibir a mensagem de ausência de registros. Dessa forma, mesmo quando o usuário não possui histórico, ainda existe um elemento `<li>` na lista, fazendo com que o teste automatizado identifique a presença de um item.

A reprovação indica uma limitação na estrutura da interface, pois a mensagem de “nenhum registro encontrado” não possui um identificador específico diferente dos itens reais de histórico. Para melhorar a testabilidade da tela, seria recomendável utilizar identificadores distintos para registros de histórico e mensagens informativas.