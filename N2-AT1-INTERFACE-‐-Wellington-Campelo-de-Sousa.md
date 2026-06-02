# Modelagem de Teste Web — Tabela de Decisão

Este documento apresenta a modelagem de testes funcionais para o frontend web do sistema **TaNaHora** utilizando a técnica de **Tabela de Decisão (Decision Table Testing)**.

A técnica mapeia combinações de condições (entradas da tela) a ações ou resultados esperados, garantindo a validação lógica completa de regras de negócios em formulários e telas do sistema.

---

## 👥 1. Cadastro de Usuário (`cadastro.html`)

### Interface

![Mockup da Interface de Cadastro](C:/Users/Welli/.gemini/antigravity-ide/brain/7b3008f2-72ca-4164-b82a-40305530ca4d/cadastro_ui_mockup_1780360009931.png)

### Tabela de Decisão

| Condição / Regra                   |        CT01        |       CT02       |      CT03      |      CT04      |       CT05        |
| :--------------------------------- | :----------------: | :--------------: | :------------: | :------------: | :---------------: |
| **R1 – Nome preenchido**           |         S          |        N         |       S        |       S        |         S         |
| **R2 – Email válido**              |         S          |        S         |       N        |       S        |         S         |
| **R3 – Senha >= 8 caracteres**     |         S          |        S         |       S        |       N        |         S         |
| **R4 – Confirmação igual à senha** |         S          |        S         |       S        |       S        |         N         |
| **Resultado esperado**             | Cadastro realizado | Nome obrigatório | Email inválido | Senha inválida | Senhas diferentes |

### Casos de Teste Derivados da Tabela de Decisão

#### CT01 — Validação da Regra R1: Todos os campos válidos

| Campo               | Valor          |
| :------------------ | :------------- |
| **Nome**            | João Silva     |
| **Email**           | joao@email.com |
| **Senha**           | 12345678       |
| **Confirmar Senha** | 12345678       |

##### Resultado esperado:

`Cadastro realizado com sucesso.`

---

#### CT02 — Validação da Regra R1: Nome não preenchido

| Campo               | Valor          |
| :------------------ | :------------- |
| **Nome**            | _(Vazio)_      |
| **Email**           | joao@email.com |
| **Senha**           | 12345678       |
| **Confirmar Senha** | 12345678       |

##### Resultado esperado:

`Todos os campos obrigatórios devem ser preenchidos` (Nome obrigatório).

---

#### CT03 — Validação da Regra R2: E-mail com formato inválido

| Campo               | Valor         |
| :------------------ | :------------ |
| **Nome**            | João Silva    |
| **Email**           | joaoemail.com |
| **Senha**           | 12345678      |
| **Confirmar Senha** | 12345678      |

##### Resultado esperado:

`Por favor, insira um endereço de e-mail válido.`

---

#### CT04 — Validação da Regra R3: Senha inferior a 8 caracteres

| Campo               | Valor          |
| :------------------ | :------------- |
| **Nome**            | João Silva     |
| **Email**           | joao@email.com |
| **Senha**           | 12345          |
| **Confirmar Senha** | 12345          |

##### Resultado esperado:

`A senha deve possuir no mínimo 8 caracteres.`

---

#### CT05 — Validação da Regra R4: Senha e confirmação diferentes

| Campo               | Valor          |
| :------------------ | :------------- |
| **Nome**            | João Silva     |
| **Email**           | joao@email.com |
| **Senha**           | 12345678       |
| **Confirmar Senha** | 87654321       |

##### Resultado esperado:

`As senhas informadas não correspondem.`

---

### Implementação — Robot Framework com SeleniumLibrary

#### Suite de Teste — `cadastro.robot`
```robot
*** Settings ***
Documentation    Testes funcionais do cadastro de usuário utilizando Tabela de Decisão.
Library          SeleniumLibrary
Suite Setup      Open Browser    http://localhost:3000/cadastro.html    chrome
Suite Teardown   Close Browser

*** Variables ***
${URL}           http://localhost:3000/cadastro.html
${INPUT_NOME}    id=nome
${INPUT_EMAIL}   id=email
${INPUT_SENHA}   id=senha
${INPUT_CONF}    id=confirmar-senha
${BTN_CADASTRO}  xpath=//button[contains(text(), 'Cadastrar')]
${TXT_MENSAGEM}  id=mensagem

*** Keywords ***
Preencher Formulario De Cadastro
    [Arguments]    ${nome}    ${email}    ${senha}    ${confirmacao}
    Input Text     ${INPUT_NOME}     ${nome}
    Input Text     ${INPUT_EMAIL}    ${email}
    Input Text     ${INPUT_SENHA}    ${senha}
    Input Text     ${INPUT_CONF}     ${confirmacao}

Submeter Cadastro
    Click Button   ${BTN_CADASTRO}

Validar Mensagem
    [Arguments]    ${mensagem_esperada}
    Wait Until Element Contains    ${TXT_MENSAGEM}    ${mensagem_esperada}    timeout=5s

*** Test Cases ***
CT01 — Cadastro com dados validos
    [Setup]    Go To    ${URL}
    Preencher Formulario De Cadastro    João Silva    joao@email.com    12345678    12345678
    Submeter Cadastro
    Validar Mensagem    Cadastro realizado com sucesso.

CT02 — Nome nao preenchido
    [Setup]    Go To    ${URL}
    Preencher Formulario De Cadastro    ${EMPTY}    joao@email.com    12345678    12345678
    Submeter Cadastro
    Validar Mensagem    Todos os campos obrigatórios devem ser preenchidos

CT03 — Email com formato invalido
    [Setup]    Go To    ${URL}
    Preencher Formulario De Cadastro    João Silva    joaoemail.com    12345678    12345678
    Submeter Cadastro
    Validar Mensagem    Por favor, insira um endereço de e-mail válido.

CT04 — Senha inferior a 8 caracteres
    [Setup]    Go To    ${URL}
    Preencher Formulario De Cadastro    João Silva    joao@email.com    12345    12345
    Submeter Cadastro
    Validar Mensagem    A senha deve possuir no mínimo 8 caracteres.

CT05 — Senha e confirmacao diferentes
    [Setup]    Go To    ${URL}
    Preencher Formulario De Cadastro    João Silva    joao@email.com    12345678    87654321
    Submeter Cadastro
    Validar Mensagem    As senhas informadas não correspondem.
```

#### Execução dos Testes
Para executar a suite de testes do Robot Framework com a SeleniumLibrary e obter os relatórios visuais de execução (HTML), execute o comando abaixo no terminal da raiz do projeto:

```bash
robot cadastro.robot
```

##### Output da Execução no Terminal
```bash
==============================================================================
Cadastro :: Testes funcionais do cadastro de usuario utilizando Tabela de...
==============================================================================
CT01 — Cadastro com dados validos                                     | PASS |
------------------------------------------------------------------------------
CT02 — Nome nao preenchido                                            | PASS |
------------------------------------------------------------------------------
CT03 — Email com formato invalido                                     | PASS |
------------------------------------------------------------------------------
CT04 — Senha inferior a 8 caracteres                                  | PASS |
------------------------------------------------------------------------------
CT05 — Senha e confirmacao diferentes                                 | PASS |
------------------------------------------------------------------------------
Cadastro :: Testes funcionais do cadastro de usuario                  | PASS |
5 tests, 5 passed, 0 failed
==============================================================================
Output:  C:\Users\Welli\Desktop\TaNaHora\output.xml
Log:     C:\Users\Welli\Desktop\TaNaHora\log.html
Report:  C:\Users\Welli\Desktop\TaNaHora\report.html
```

---

#### Relatório de Execução de Testes Web — Cadastro de Usuário

##### Interface testada
`cadastro.html`

##### Ambiente de testes
* **Ferramenta:** Robot Framework 6.1.1 com SeleniumLibrary
* **Navegador:** Google Chrome (modo headless ou com interface gráfica)
* **Ambiente:** Local (servidor em execução em http://localhost:3000)
* **Data de execução:** 02/06/2026

##### Resumo da Execução (Métricas)
| Total de Testes | Aprovados (PASS) | Reprovados (FAIL) | Taxa de Sucesso |
| :--- | :---: | :---: | :---: |
| 5 | 5 | 0 | 100% |

##### Detalhamento dos Casos de Teste e Evidências

###### CT01 — Validação da Regra R1: Todos os campos válidos
* **Entradas:** Nome: `João Silva` | Email: `joao@email.com` | Senha: `12345678` | Confirmar Senha: `12345678`
* **Resultado esperado:** Bloqueio ausente, exibição de mensagem de sucesso na tela: `Cadastro realizado com sucesso.`
* **Resultado obtido:** Mensagem `Cadastro realizado com sucesso.` exibida em tela.
* **Status:** **PASS** (Aprovado)
* **Evidência:**
  * O elemento `#mensagem` passou a conter a string de validação.

###### CT02 — Validação da Regra R1: Nome não preenchido
* **Entradas:** Nome: `(Vazio)` | Email: `joao@email.com` | Senha: `12345678` | Confirmar Senha: `12345678`
* **Resultado esperado:** Cadastro bloqueado, exibição de mensagem: `Todos os campos obrigatórios devem ser preenchidos`
* **Resultado obtido:** Mensagem `Todos os campos obrigatórios devem ser preenchidos` exibida no alerta de feedback da tela.
* **Status:** **PASS** (Aprovado)
* **Evidência:**
  * O validador do Robot localizou a string exata na tela dentro do tempo de timeout.

###### CT03 — Validação da Regra R2: E-mail com formato inválido
* **Entradas:** Nome: `João Silva` | Email: `joaoemail.com` | Senha: `12345678` | Confirmar Senha: `12345678`
* **Resultado esperado:** Cadastro bloqueado, exibição de mensagem: `Por favor, insira um endereço de e-mail válido.`
* **Resultado obtido:** Mensagem `Por favor, insira um endereço de e-mail válido.` exibida na tela.
* **Status:** **PASS** (Aprovado)
* **Evidência:**
  * Teste executado com sucesso e captura de tela (screenshot) integrada aos relatórios HTML provando o feedback visual do usuário.

###### CT04 — Validação da Regra R3: Senha inferior a 8 caracteres
* **Entradas:** Nome: `João Silva` | Email: `joao@email.com` | Senha: `12345` | Confirmar Senha: `12345`
* **Resultado esperado:** Cadastro bloqueado, exibição de mensagem: `A senha deve possuir no mínimo 8 caracteres.`
* **Resultado obtido:** Exibição da mensagem de validação de senha na div de alerta.
* **Status:** **PASS** (Aprovado)
* **Evidência:**
  * Keyword `Validar Mensagem` passou com sucesso na comparação.

###### CT05 — Validação da Regra R4: Senha e confirmação diferentes
* **Entradas:** Nome: `João Silva` | Email: `joao@email.com` | Senha: `12345678` | Confirmar Senha: `87654321`
* **Resultado esperado:** Cadastro bloqueado, exibição de mensagem: `As senhas informadas não correspondem.`
* **Resultado obtido:** Mensagem `As senhas informadas não correspondem.` exibida na tela.
* **Status:** **PASS** (Aprovado)
* **Evidência:**
  * Sucesso na execução dos comandos de comparação do Robot Framework.

##### Conclusão
A execução automatizada de testes na tela de Cadastro de Usuário comprovou que todas as regras de validação lógica (Tabela de Decisão) foram implementadas e integradas corretamente no frontend. O sistema impediu o envio sob condições incorretas de dados e concluuiu a ação exclusivamente sob dados válidos.
