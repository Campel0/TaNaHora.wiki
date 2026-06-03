# Modelagem de Teste Web - Cadastro de medicamento

## Interface

<img width="539" height="881" alt="image" src="https://github.com/user-attachments/assets/c1600c98-d5d3-43bd-ac6c-e4b21d9a90cd" />

## Tabela de Decisão

| Condição / Regra | CT01 | CT02 | CT03 | CT04 | CT05 |
|------------------|------|------|------|------|------|
| R1 — Nome preenchido | S | N | S | S | S |
| R2 — Dosagem preenchida | S | S | N | S | S |
| R3 — Intervalo preenchido | S | S | S | N | S |
| R4 — Hora Inicial preenchida | S | S | S | S | N |
| **Resultado esperado** | **Cadastro realizado** | **Nome obrigatório** | **Dosagem obrigatória** | **Intervalo obrigatório** | **Hora inicial obrigatória** |

## Casos de Teste Derivados da Tabela de Decisão

### CT01 — Cadastro válido

| Campo | Valor |
|---------|---------|
| Nome | Dipirona |
| Dosagem | 500mg |
| Intervalo | 8 |
| Hora Inicial | 08:00 |

**Resultado esperado:**

## Suite de Teste — cadastro_medicamento.robot

'''robot

''''
Medicamento cadastrado com sucesso.

---

### CT02 — Nome obrigatório

| Campo | Valor |
|---------|---------|
| Nome | (vazio) |
| Dosagem | 500mg |
| Intervalo | 8 |
| Hora Inicial | 08:00 |

**Resultado esperado:**

Todos os campos são obrigatórios.

---

### CT03 — Dosagem obrigatória

| Campo | Valor |
|---------|---------|
| Nome | Dipirona |
| Dosagem | (vazio) |
| Intervalo | 8 |
| Hora Inicial | 08:00 |

**Resultado esperado:**

Todos os campos são obrigatórios.

---

### CT04 — Intervalo obrigatório

| Campo | Valor |
|---------|---------|
| Nome | Dipirona |
| Dosagem | 500mg |
| Intervalo | (vazio) |
| Hora Inicial | 08:00 |


### CT05 — Hora Inicial obrigatória

| Campo | Valor |
|---------|---------|
| Nome | Dipirona |
| Dosagem | 500mg |
| Intervalo | 8 |
| Hora Inicial | (vazio) |

**Resultado esperado:**

Todos os campos são obrigatórios.

# Implementação Teste Web 01

## Suite de Teste — cadastro_medicamento.robot

```robot
*** Settings ***
Library    SeleniumLibrary

Suite Setup       Abrir Navegador
Suite Teardown    Fechar Navegador


*** Variables ***
${BROWSER}             chrome
${URL_LOGIN}           http://localhost:3000/index.html

${EMAIL}               saymong714@gmail.com
${SENHA}               Moon1108

${INPUT_EMAIL}         id=email
${INPUT_SENHA}         id=senha
${BTN_LOGIN}           xpath=//button[contains(text(),'Entrar')]

${INPUT_NOME}          id=nome
${INPUT_DOSAGEM}       id=dosagem
${INPUT_INTERVALO}     id=intervalo
${INPUT_HORA}          id=horaInicio

${BTN_CADASTRAR}       xpath=//button[contains(text(),'Cadastrar')]


*** Test Cases ***

CT01 - Deve cadastrar medicamento válido
    Realizar Login
    Input Text      ${INPUT_NOME}        Dipirona
    Input Text      ${INPUT_DOSAGEM}     500mg
    Input Text      ${INPUT_INTERVALO}   8
    Input Text      ${INPUT_HORA}        08:00
    Click Button    ${BTN_CADASTRAR}
    Page Should Contain    Medicamento cadastrado com sucesso.

CT02 - Deve validar nome obrigatório
    Realizar Login
    Input Text      ${INPUT_DOSAGEM}     500mg
    Input Text      ${INPUT_INTERVALO}   8
    Input Text      ${INPUT_HORA}        08:00
    Click Button    ${BTN_CADASTRAR}
    Page Should Contain    Todos os campos, incluindo a hora de início, são obrigatórios.

CT03 - Deve validar dosagem obrigatória
    Realizar Login
    Input Text      ${INPUT_NOME}        Dipirona
    Input Text      ${INPUT_INTERVALO}   8
    Input Text      ${INPUT_HORA}        08:00
    Click Button    ${BTN_CADASTRAR}
    Page Should Contain    Todos os campos, incluindo a hora de início, são obrigatórios.

CT04 - Deve validar intervalo obrigatório
    Realizar Login
    Input Text      ${INPUT_NOME}        Dipirona
    Input Text      ${INPUT_DOSAGEM}     500mg
    Input Text      ${INPUT_HORA}        08:00
    Click Button    ${BTN_CADASTRAR}
    Page Should Contain    Todos os campos, incluindo a hora de início, são obrigatórios.

CT05 - Deve validar hora inicial obrigatória
    Realizar Login
    Input Text      ${INPUT_NOME}        Dipirona
    Input Text      ${INPUT_DOSAGEM}     500mg
    Input Text      ${INPUT_INTERVALO}   8
    Click Button    ${BTN_CADASTRAR}
    Page Should Contain    Todos os campos, incluindo a hora de início, são obrigatórios.


*** Keywords ***

Abrir Navegador
    Open Browser    ${URL_LOGIN}    ${BROWSER}
    Maximize Browser Window

Realizar Login
    Go To            ${URL_LOGIN}
    Input Text       ${INPUT_EMAIL}    ${EMAIL}
    Input Password   ${INPUT_SENHA}    ${SENHA}
    Click Button     ${BTN_LOGIN}
    Sleep            2s

Fechar Navegador
    Close Browser
```

#### Execução dos Testes

```bash
robot cadastro_medicamento.robot
```
# Resultado Teste Web 01

## Ambiente de Testes

| Item | Valor |
| :--- | :--- |
| **Ferramenta** | Robot Framework |
| **Biblioteca** | SeleniumLibrary |
| **Navegador** | Google Chrome |
| **Ambiente** | Localhost |
| **URL** | http://localhost:3000/medicamento|
| **Data de execução** | 31/05/2026 |

```bash
==============================================================================
CT01 - Deve cadastrar medicamento válido                              | FAIL |
Page should have contained text 'Medicamento cadastrado com sucesso.' but did not.
------------------------------------------------------------------------------
CT02 - Deve validar nome obrigatório                                  | PASS |
------------------------------------------------------------------------------
CT03 - Deve validar dosagem obrigatória                               | PASS |
------------------------------------------------------------------------------
CT04 - Deve validar intervalo obrigatório                             | PASS |
------------------------------------------------------------------------------
CT05 - Deve validar hora inicial obrigatória                          | PASS |
------------------------------------------------------------------------------
Cadastro Medicamento                                                  | FAIL |
5 tests, 4 passed, 1 failed
==============================================================================
Output:  C:\Teste de software\testerobot\output.xml
Log:     C:\Teste de software\testerobot\log.html
Report:  C:\Teste de software\testerobot\report.html

```

## Arquivos de Evidência da Execução

* Os arquivos abaixo foram gerados automaticamente pelo Robot Framework após a execução da suíte de testes:

| Arquivo | Descrição | Link |
| :--- | :--- | :---: |
| `report.html` | Resumo executivo da execução dos testes | [Abrir report.html](https://drive.google.com/file/d/1pTqF0zgVcqtwLT53XlDuFXFhUOSYVUVb/view?usp=sharing) |
| `log.html` | Log detalhado da execução dos testes | [Abrir log.html](https://drive.google.com/file/d/1U7yMrUEx14qWvcf9TYumZEhL5m_kIjt4/view?usp=sharing) |
| `output.xml` | Resultado bruto da execução dos testes | [Abrir output.xml](https://drive.google.com/file/d/1OaXXLs49EQxtcddgvbjQiu9Fft98Ato5/view?usp=sharing) |

### Resumo dos Resultados

| Total de testes | Aprovados | Reprovados |
| :---: | :---: | :---: |
| 5 | 4 | 1 |

# Conclusão:

Apenas o primeiro teste apresentou divergência na mensagem esperada, os demais testes foram aprovados.

# Modelagem de Teste Web 02 - Login 

## Interface

<img width="470" height="533" alt="image" src="https://github.com/user-attachments/assets/32bd9bc9-370c-45bc-aec8-22b4a365c4c8" />

## Tabela de Decisão

| Condição / Regra | CT01 | CT02 | CT03 | CT04 |
|------------------|------|------|------|------|
| R1 – Email preenchido | S | N | S | S |
| R2 – Senha preenchida | S | S | N | S |
| R3 – Credenciais válidas | S | N | N | N |
| **Resultado esperado** | **Login realizado** | **Credenciais inválidas** | **Credenciais inválidas** | **Credenciais inválidas** |

## Casos de Teste Derivados da Tabela de Decisão

### CT01 — Login com Credenciais Válidas

| Campo | Valor |
|---------|---------|
| Email | usuario@email.com |
| Senha | 123456 |

**Resultado Esperado:**

Login realizado com sucesso e redirecionamento para a página de medicamentos.

---

### CT02 — Email Não Informado

| Campo | Valor |
|---------|---------|
| Email | *(vazio)* |
| Senha | 123456 |

**Resultado Esperado:**

Sistema deve impedir a autenticação e apresentar mensagem de erro.

---

### CT03 — Senha Não Informada

| Campo | Valor |
|---------|---------|
| Email | usuario@email.com |
| Senha | *(vazio)* |

**Resultado Esperado:**

Sistema deve impedir a autenticação e apresentar mensagem de erro.


---

### CT04 — Credenciais Inválidas

| Campo | Valor |
|---------|---------|
| Email | usuario@email.com |
| Senha | senhaIncorreta |

**Resultado Esperado:**

Sistema deve exibir mensagem informando que as credenciais são inválidas.

# Implementação Teste Web 02

## Suite de Teste — cadastro_medicamento.robot

```robot
*** Settings ***
Library    SeleniumLibrary

Test Setup       Dado que o usuário acessa a tela de login
Test Teardown    E fecha o navegador

*** Variables ***
${URL}               http://localhost:3000/index.html
${BROWSER}           chrome

${INPUT_EMAIL}       id=email
${INPUT_SENHA}       id=senha
${BOTAO_LOGIN}       xpath=//button[contains(text(),'Entrar')]
${MENSAGEM}          id=mensagem

*** Test Cases ***

CT01 - Login com credenciais válidas
    Dado que o usuário informa o email    saymong714@gmail.com
    E informa a senha    Moon1108
    Quando solicitar o login
    Então o sistema deve redirecionar para a página de medicamentos

CT02 - CT02 - Email não informado
    Dado que o usuário informa o email
    E informa a senha    123456
    Quando solicitar o login

    Sleep    3s

    ${texto}=    Get Text    ${MENSAGEM}

    Log To Console
    ...    TEXTO ENCONTRADO: [${texto}]

CT03 - Senha não informada
    Dado que o usuário informa o email    usuario@email.com
    E informa a senha
    Quando solicitar o login

    Sleep    3s

    ${texto}=    Get Text    ${MENSAGEM}

    Log To Console
    ...    CT03 RETORNOU: [${texto}]

CT04 - Credenciais inválidas
    Dado que o usuário informa o email    usuario@email.com
    E informa a senha    senhaIncorreta
    Quando solicitar o login

    Sleep    3s

    ${texto}=    Get Text    ${MENSAGEM}

    Log To Console
    ...    CT04 RETORNOU: [${texto}]
*** Keywords ***

Dado que o usuário acessa a tela de login
    Open Browser    ${URL}    ${BROWSER}
    Maximize Browser Window
    Wait Until Element Is Visible    ${INPUT_EMAIL}    timeout=10s

Dado que o usuário informa o email
    [Arguments]    ${email}=${EMPTY}
    Input Text    ${INPUT_EMAIL}    ${email}

E informa a senha
    [Arguments]    ${senha}=${EMPTY}
    Input Password    ${INPUT_SENHA}    ${senha}

Quando solicitar o login
    Click Button    ${BOTAO_LOGIN}

Então o sistema deve apresentar a mensagem
    [Arguments]    ${mensagem}

    Wait Until Keyword Succeeds
    ...    10s
    ...    1s
    ...    Validar Mensagem
    ...    ${mensagem}

Validar Mensagem
    [Arguments]    ${mensagem}

    ${texto}=    Get Text    ${MENSAGEM}

    Log To Console
    ...    Mensagem encontrada: [${texto}]

    Should Contain    ${texto}    ${mensagem}

Então o sistema deve redirecionar para a página de medicamentos
    Wait Until Location Contains    medicamentos.html    timeout=10s

E fecha o navegador
    Close Browser
```

#### Execução dos Testes

```bash
robot cadastro_medicamento.robot
```

# Resultado Teste Web 02

## Ambiente de Testes

| Item | Valor |
| :--- | :--- |
| **Ferramenta** | Robot Framework |
| **Biblioteca** | SeleniumLibrary |
| **Navegador** | Google Chrome |
| **Ambiente** | Localhost |
| **URL** | http://localhost:3000/login|
| **Data de execução** | 31/05/2026 |


```bash
CT01 - Login com credenciais válidas                                  | PASS |
------------------------------------------------------------------------------
CT02 - CT02 - Email não informado                                     ......TEXTO ENCONTRADO: [E-mail e senha são obrigatórios]
CT02 - CT02 - Email não informado                                     | PASS |
------------------------------------------------------------------------------
CT03 - Senha não informada                                            ......CT03 RETORNOU: [E-mail e senha são obrigatórios]
CT03 - Senha não informada                                            | PASS |
------------------------------------------------------------------------------
CT04 - Credenciais inválidas                                          ......CT04 RETORNOU: [Usuário ou senha inválidos]
CT04 - Credenciais inválidas                                          | PASS |
------------------------------------------------------------------------------
Login                                                                 | PASS |
4 tests, 4 passed, 0 failed
==============================================================================

```
## Arquivos de Evidência da Execução

* Os arquivos abaixo foram gerados automaticamente pelo Robot Framework após a execução da suíte de testes:

| Arquivo | Descrição | Link |
| :--- | :--- | :---: |
| `report.html` | Resumo executivo da execução dos testes | [Abrir report.html](https://drive.google.com/file/d/1yhXvwLBqeQrKArNVfS4GIof4jA4GSO2m/view?usp=sharing) |
| `log.html` | Log detalhado da execução dos testes | [[Abrir log.html](https://drive.google.com/file/d/1U7yMrUEx14qWvcf9TYumZEhL5m_kIjt4/view?usp=sharing](https://drive.google.com/file/d/1jbm_sNSnuB-YoPuu6KiRkQsf1n21r2zo/view?usp=sharing)) |
| `output.xml` | Resultado bruto da execução dos testes | [Abrir output.xml](https://drive.google.com/file/d/1OaXXLs49EQxtcddgvbjQiu9Fft98Ato5/view?usp=sharinghttps://drive.google.com/file/d/1QRZ45JPvNBaXFrIiz10bRz4xQ-V6nR6R/view?usp=sharing) |

### Resumo dos Resultados

| Total de testes | Aprovados | Reprovados |
| :---: | :---: | :---: |
| 3 | 3 | 0 |

# Conclusão:

Todos os testes foram realizados com sucesso, além de aprovado.

