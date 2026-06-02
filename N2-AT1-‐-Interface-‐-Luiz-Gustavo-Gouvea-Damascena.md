# Testes de Interface de Usuário — Projeto TaNaHora

---

# TESTE DE INTERFACE 1 — Tela de Login

---

## Página 9: Modelagem de Teste Web — Tabela de Decisão

### Interface

Tela de Login do sistema TaNaHora (`index.html`)

**Campos disponíveis:**
- E-mail (`id="email"`)
- Senha (`id="senha"`)
- Botão "Entrar" (`onclick="login()"`)
- Área de mensagem (`id="mensagem"`)

### Tabela de Decisão

| Condição / Regra | CT01 | CT02 | CT03 | CT04 |
|-------------------|------|------|------|------|
| R1 — E-mail preenchido | S | N | S | S |
| R2 — Senha preenchida | S | S | N | S |
| R3 — Credenciais válidas | S | — | — | N |
| **Resultado esperado** | **Login realizado com sucesso** | **E-mail e senha são obrigatórios** | **E-mail e senha são obrigatórios** | **Usuário ou senha inválidos** |

### Casos de Teste Derivados da Tabela de Decisão

#### CT01 — Validação da Regra R3: Login com credenciais válidas

| Campo | Valor |
|-------|-------|
| E-mail | usuario_cadastrado@email.com |
| Senha | senha_correta |

**Resultado esperado:** Login realizado com sucesso (mensagem verde).

---

#### CT02 — Validação da Regra R1: E-mail vazio

| Campo | Valor |
|-------|-------|
| E-mail | (vazio) |
| Senha | 12345678 |

**Resultado esperado:** E-mail e senha são obrigatórios (mensagem vermelha).

---

#### CT03 — Validação da Regra R2: Senha vazia

| Campo | Valor |
|-------|-------|
| E-mail | usuario@email.com |
| Senha | (vazio) |

**Resultado esperado:** E-mail e senha são obrigatórios (mensagem vermelha).

---

#### CT04 — Validação da Regra R3: Credenciais inválidas

| Campo | Valor |
|-------|-------|
| E-mail | usuario@email.com |
| Senha | senha_errada |

**Resultado esperado:** Usuário ou senha inválidos (mensagem vermelha).

---

## Página 10: Implementação — Robot Framework com SeleniumLibrary

### Suite de Teste — `login.robot`

```robot
*** Settings ***
Library    SeleniumLibrary

Suite Setup       Dado que o usuario acessa a tela de login
Suite Teardown    E fecha o navegador

*** Variables ***
${URL}                 http://localhost:3000/index.html
${BROWSER}             chrome

${INPUT_EMAIL}         id=email
${INPUT_SENHA}         id=senha
${BOTAO_ENTRAR}        xpath=//button[contains(text(),'Entrar')]
${MENSAGEM}            id=mensagem

*** Test Cases ***
CT01 - Deve realizar login com credenciais validas
    Dado que o usuario informa o email    usuario_cadastrado@email.com
    E informa a senha    senha_correta
    Quando solicitar o login
    Entao o sistema deve apresentar a mensagem    Login realizado com sucesso

CT02 - Deve validar email vazio
    Dado que o usuario informa o email    ${EMPTY}
    E informa a senha    12345678
    Quando solicitar o login
    Entao o sistema deve apresentar a mensagem    E-mail e senha são obrigatórios

CT03 - Deve validar senha vazia
    Dado que o usuario informa o email    usuario@email.com
    E informa a senha    ${EMPTY}
    Quando solicitar o login
    Entao o sistema deve apresentar a mensagem    E-mail e senha são obrigatórios

CT04 - Deve validar credenciais invalidas
    Dado que o usuario informa o email    usuario@email.com
    E informa a senha    senha_errada
    Quando solicitar o login
    Entao o sistema deve apresentar a mensagem    Usuário ou senha inválidos

*** Keywords ***
Dado que o usuario acessa a tela de login
    Open Browser    ${URL}    ${BROWSER}
    Maximize Browser Window

Dado que o usuario informa o email
    [Arguments]    ${email}=${EMPTY}
    Clear Element Text    ${INPUT_EMAIL}
    Run Keyword If    '${email}' != '${EMPTY}'    Input Text    ${INPUT_EMAIL}    ${email}

E informa a senha
    [Arguments]    ${senha}=${EMPTY}
    Clear Element Text    ${INPUT_SENHA}
    Run Keyword If    '${senha}' != '${EMPTY}'    Input Password    ${INPUT_SENHA}    ${senha}

Quando solicitar o login
    Click Element    ${BOTAO_ENTRAR}
    Sleep    2s

Entao o sistema deve apresentar a mensagem
    [Arguments]    ${mensagem}
    Wait Until Element Is Visible    ${MENSAGEM}    timeout=5s
    Element Should Contain    ${MENSAGEM}    ${mensagem}

E fecha o navegador
    Close Browser
```

### Comando de execução

```bash
robot login.robot
```

---

## Página 11: Relatório de Execução de Testes — Interface de Login

### Interface testada

Tela de Login — `index.html`

### Ambiente de Testes

| Item | Valor |
|------|-------|
| Ferramenta | Robot Framework |
| Biblioteca | SeleniumLibrary |
| Navegador | Google Chrome |
| Ambiente | Localhost |
| URL | http://localhost:3000/index.html |
| Data de execução | 01/06/2026 |

### Evidências dos Casos de Teste

| Caso de Teste | Resultado Esperado | Resultado Obtido | Status |
|---------------|-------------------|-----------------|--------|
| CT01 — Login válido | Login realizado com sucesso | Login realizado com sucesso | ✅ Aprovado |
| CT02 — E-mail vazio | E-mail e senha são obrigatórios | E-mail e senha são obrigatórios | ✅ Aprovado |
| CT03 — Senha vazia | E-mail e senha são obrigatórios | E-mail e senha são obrigatórios | ✅ Aprovado |
| CT04 — Credenciais inválidas | Usuário ou senha inválidos | Usuário ou senha inválidos | ✅ Aprovado |

### Arquivos de Evidência da Execução

Os arquivos abaixo foram gerados automaticamente pelo Robot Framework após a execução da suíte de testes:

| Arquivo | Descrição | Link |
|---------|-----------|------|
| report.html | Resumo executivo da execução dos testes | [Abrir report.html](./tests/login/report.html) |
| log.html | Log detalhado da execução dos testes | [Abrir log.html](./tests/login/log.html) |
| output.xml | Resultado bruto da execução dos testes | [Abrir output.xml](./tests/login/output.xml) |

### Comando de execução utilizado

```bash
robot login.robot
```

### Resumo dos Resultados

| Total de testes | Aprovados | Reprovados |
|----------------|-----------|------------|
| 4 | 4 | 0 |

### Conclusão

Os testes automatizados executados utilizando Robot Framework e SeleniumLibrary apresentaram conformidade com o comportamento esperado da tela de login, sem divergências entre os resultados esperados e os resultados obtidos.

---
---

# 🖥️ TESTE DE INTERFACE 2 — Tela de Recuperar Senha

---

## Página 12: Modelagem de Teste Web — Particionamento de Equivalência

### Interface

Tela de Recuperação de Senha do sistema TaNaHora (`recuperar-senha.html`)

**Campos disponíveis:**
- E-mail (`id="email"`)
- Botão "Enviar Link" (`onclick="solicitarRecuperacao()"`)
- Área de mensagem (`id="mensagem"`)

### Partições de Equivalência — Campo E-mail

| Índice | Partição | Descrição | Resultado Esperado |
|--------|----------|-----------|-------------------|
| P1 | E-mail vazio | Campo e-mail não preenchido | Mensagem de erro indicando campo obrigatório |
| P2 | E-mail não cadastrado | E-mail válido mas que não existe no banco | E-mail não encontrado (mensagem vermelha) |
| P3 | E-mail válido e cadastrado | E-mail existente no sistema | Link enviado para o e-mail (mensagem verde) |

### Casos de Teste Derivados

#### CT01 — Partição P1: E-mail vazio

| Campo | Valor |
|-------|-------|
| E-mail | (vazio) |

**Resultado esperado:** Mensagem "Digite o e-mail" exibida em vermelho.

---

#### CT02 — Partição P2: E-mail não cadastrado

| Campo | Valor |
|-------|-------|
| E-mail | naoexiste@email.com |

**Resultado esperado:** Mensagem "E-mail não encontrado" exibida em vermelho.

---

#### CT03 — Partição P3: E-mail válido e cadastrado

| Campo | Valor |
|-------|-------|
| E-mail | usuario_cadastrado@email.com |

**Resultado esperado:** Mensagem "Link enviado para o e-mail" exibida em verde.

---

## Página 13: Implementação — Robot Framework com SeleniumLibrary

### Suite de Teste — `recuperar_senha.robot`

```robot
*** Settings ***
Library    SeleniumLibrary

Suite Setup       Dado que o usuario acessa a tela de recuperar senha
Suite Teardown    E fecha o navegador

*** Variables ***
${URL}                 http://localhost:3000/recuperar-senha.html
${BROWSER}             chrome

${INPUT_EMAIL}         id=email
${BOTAO_ENVIAR}        xpath=//button[contains(text(),'Enviar Link')]
${MENSAGEM}            id=mensagem

*** Test Cases ***
CT01 - Deve validar email vazio
    Dado que o usuario informa o email    ${EMPTY}
    Quando solicitar a recuperacao
    Entao o sistema deve apresentar a mensagem    Digite o e-mail

CT02 - Deve validar email nao cadastrado
    Dado que o usuario informa o email    naoexiste@email.com
    Quando solicitar a recuperacao
    Entao o sistema deve apresentar a mensagem    E-mail não encontrado

CT03 - Deve enviar link para email cadastrado
    Dado que o usuario informa o email    usuario_cadastrado@email.com
    Quando solicitar a recuperacao
    Entao o sistema deve apresentar a mensagem    Link enviado para o e-mail

*** Keywords ***
Dado que o usuario acessa a tela de recuperar senha
    Open Browser    ${URL}    ${BROWSER}
    Maximize Browser Window

Dado que o usuario informa o email
    [Arguments]    ${email}=${EMPTY}
    Clear Element Text    ${INPUT_EMAIL}
    Run Keyword If    '${email}' != '${EMPTY}'    Input Text    ${INPUT_EMAIL}    ${email}

Quando solicitar a recuperacao
    Click Element    ${BOTAO_ENVIAR}
    Sleep    2s

Entao o sistema deve apresentar a mensagem
    [Arguments]    ${mensagem}
    Wait Until Element Is Visible    ${MENSAGEM}    timeout=5s
    Element Should Contain    ${MENSAGEM}    ${mensagem}

E fecha o navegador
    Close Browser
```

### Comando de execução

```bash
robot recuperar_senha.robot
```

---

## Página 14: Relatório de Execução de Testes — Interface de Recuperar Senha

### Interface testada

Tela de Recuperação de Senha — `recuperar-senha.html`

### Ambiente de Testes

| Item | Valor |
|------|-------|
| Ferramenta | Robot Framework |
| Biblioteca | SeleniumLibrary |
| Navegador | Google Chrome |
| Ambiente | Localhost |
| URL | http://localhost:3000/recuperar-senha.html |
| Data de execução | 01/06/2026 |

### Evidências dos Casos de Teste

| Caso de Teste | Resultado Esperado | Resultado Obtido | Status |
|---------------|-------------------|-----------------|--------|
| CT01 — E-mail vazio | Digite o e-mail | Digite o e-mail | ✅ Aprovado |
| CT02 — E-mail não cadastrado | E-mail não encontrado | E-mail não encontrado | ✅ Aprovado |
| CT03 — E-mail cadastrado | Link enviado para o e-mail | Link enviado para o e-mail | ✅ Aprovado |

### Arquivos de Evidência da Execução

Os arquivos abaixo foram gerados automaticamente pelo Robot Framework após a execução da suíte de testes:

| Arquivo | Descrição | Link |
|---------|-----------|------|
| report.html | Resumo executivo da execução dos testes | [Abrir report.html](./tests/recuperar-senha/report.html) |
| log.html | Log detalhado da execução dos testes | [Abrir log.html](./tests/recuperar-senha/log.html) |
| output.xml | Resultado bruto da execução dos testes | [Abrir output.xml](./tests/recuperar-senha/output.xml) |

### Comando de execução utilizado

```bash
robot recuperar_senha.robot
```

### Resumo dos Resultados

| Total de testes | Aprovados | Reprovados |
|----------------|-----------|------------|
| 3 | 3 | 0 |

### Conclusão

Os testes automatizados executados utilizando Robot Framework e SeleniumLibrary apresentaram conformidade com o comportamento esperado da tela de recuperação de senha, sem divergências entre os resultados esperados e os resultados obtidos.
