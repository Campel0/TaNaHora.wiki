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

**Resultado esperado:** Login realizado com sucesso (redirecionamento de tela).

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

Suite Setup       Open Browser    ${URL}    ${BROWSER}
Suite Teardown    SeleniumLibrary.Close Browser
Test Setup        Navegar para a tela de login

*** Variables ***
${URL}                 http://localhost:3001/index.html
${BROWSER}             chrome

${EL_EMAIL}            id=email
${EL_SENHA}            id=senha
${EL_BOTAO}            xpath=//button[contains(text(),'Entrar')]
${EL_MENSAGEM}         id=mensagem

*** Test Cases ***
CT01 - Deve realizar login com credenciais validas
    Dado que o usuario informa o email    usuario_cadastrado@email.com
    E informa a senha    senha_correta
    Quando solicitar o login sem aguardar
    Entao o sistema deve redirecionar para    medicamentos.html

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
Navegar para a tela de login
    Go To    ${URL}
    Maximize Browser Window
    Wait Until Element Is Visible    ${EL_EMAIL}    timeout=10s

Dado que o usuario informa o email
    [Arguments]    ${valor}=${EMPTY}
    Clear Element Text    ${EL_EMAIL}
    Run Keyword If    '${valor}' != '${EMPTY}'    Input Text    ${EL_EMAIL}    ${valor}

E informa a senha
    [Arguments]    ${valor}=${EMPTY}
    Clear Element Text    ${EL_SENHA}
    Run Keyword If    '${valor}' != '${EMPTY}'    Input Password    ${EL_SENHA}    ${valor}

Quando solicitar o login
    Click Element    ${EL_BOTAO}
    Sleep    2s

Quando solicitar o login sem aguardar
    Click Element    ${EL_BOTAO}

Entao o sistema deve apresentar a mensagem
    [Arguments]    ${texto_esperado}
    Wait Until Element Contains    ${EL_MENSAGEM}    ${texto_esperado}    timeout=7s

Entao o sistema deve redirecionar para
    [Arguments]    ${pagina}
    Wait Until Location Contains    ${pagina}    timeout=10s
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
| URL | http://localhost:3001/index.html |
| Data de execução | 01/06/2026 |

### Evidências dos Casos de Teste

| Caso de Teste | Resultado Esperado | Resultado Obtido | Status |
|---------------|-------------------|-----------------|--------|
| CT01 — Login válido | Login realizado com sucesso (redirecionamento) | Login realizado com sucesso (redirecionamento) | Aprovado |
| CT02 — E-mail vazio | E-mail e senha são obrigatórios | E-mail e senha são obrigatórios | Aprovado |
| CT03 — Senha vazia | E-mail e senha são obrigatórios | E-mail e senha são obrigatórios | Aprovado |
| CT04 — Credenciais inválidas | Usuário ou senha inválidos | Usuário ou senha inválidos | Aprovado |

*(Abaixo estão os prints reais gerados pelo Robot Framework)*

**Evidência CT01 - Login válido:**<br>
<img width="800" alt="login-ct01" src="https://github.com/user-attachments/assets/9cd2cd4c-991a-4a42-b04d-f73715bfd9d1" />

**Evidência CT02 - E-mail vazio:**<br>
<img width="800" alt="login-ct02" src="https://github.com/user-attachments/assets/a6796874-4aa9-4b7b-8194-6ea6f9909ac0" />

**Evidência CT03 - Senha vazia:**<br>
<img width="800" alt="login-ct03" src="https://github.com/user-attachments/assets/e9f06952-7402-4ec4-ad51-d22edff097c0" />

**Evidência CT04 - Credenciais inválidas:**<br>
<img width="800" alt="login-ct04" src="https://github.com/user-attachments/assets/f7038fac-fc34-488e-b0e4-0e0e26200fce" />

### Arquivos de Evidência da Execução

Os arquivos abaixo foram gerados automaticamente pelo Robot Framework após a execução da suíte de testes e estão no repositório GitHub:

- **report.html**: Resumo executivo da execução dos testes
- **log.html**: Log detalhado da execução dos testes
- **output.xml**: Resultado bruto da execução dos testes

*(Lembre-se de anexar as imagens de screenshot caso tenha gerado durante o teste ou colocar os links diretos para os arquivos HTML no repositório)*

### Resumo dos Resultados

| Total de testes | Aprovados | Reprovados |
|----------------|-----------|------------|
| 4 | 4 | 0 |

### Conclusão

Os testes automatizados executados utilizando Robot Framework e SeleniumLibrary apresentaram conformidade com o comportamento esperado da tela de login, sem divergências entre os resultados esperados e os resultados obtidos.

---
---

# TESTE DE INTERFACE 2 — Tela de Recuperar Senha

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

Suite Setup       Open Browser    ${URL}    ${BROWSER}
Suite Teardown    SeleniumLibrary.Close Browser
Test Setup        Navegar para a tela de recuperar senha

*** Variables ***
${URL}                 http://localhost:3001/recuperar-senha.html
${BROWSER}             chrome

${EL_EMAIL}            id=email
${EL_BOTAO}            xpath=//button[contains(text(),'Enviar Link')]
${EL_MENSAGEM}         id=mensagem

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
Navegar para a tela de recuperar senha
    Go To    ${URL}
    Maximize Browser Window
    Wait Until Element Is Visible    ${EL_EMAIL}    timeout=10s

Dado que o usuario informa o email
    [Arguments]    ${valor}=${EMPTY}
    Clear Element Text    ${EL_EMAIL}
    Run Keyword If    '${valor}' != '${EMPTY}'    Input Text    ${EL_EMAIL}    ${valor}

Quando solicitar a recuperacao
    Click Element    ${EL_BOTAO}
    Sleep    2s

Entao o sistema deve apresentar a mensagem
    [Arguments]    ${texto_esperado}
    Wait Until Element Contains    ${EL_MENSAGEM}    ${texto_esperado}    timeout=7s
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
| URL | http://localhost:3001/recuperar-senha.html |
| Data de execução | 01/06/2026 |

### Evidências dos Casos de Teste

| Caso de Teste | Resultado Esperado | Resultado Obtido | Status |
|---------------|-------------------|-----------------|--------|
| CT01 — E-mail vazio | Digite o e-mail | Digite o e-mail | Aprovado |
| CT02 — E-mail não cadastrado | E-mail não encontrado | E-mail não encontrado | Aprovado |
| CT03 — E-mail cadastrado | Link enviado para o e-mail | Link enviado para o e-mail | Aprovado |

*(Abaixo estão os prints reais gerados pelo Robot Framework)*

**Evidência CT01 - E-mail vazio:**<br>
<img width="800" alt="recuperar-ct01" src="https://github.com/user-attachments/assets/25ba8dea-a070-464e-a153-ed49a5b7b150" />

**Evidência CT02 - E-mail não cadastrado:**<br>
<img width="800" alt="recuperar-ct02" src="https://github.com/user-attachments/assets/105a2d8f-8a22-446e-bf5d-5d97a4ab58a2" />

**Evidência CT03 - Link enviado com sucesso:**<br>
<img width="800" alt="recuperar-ct03" src="https://github.com/user-attachments/assets/d4641057-e7e7-4c40-bfa7-89cc080ff06c" />

### Arquivos de Evidência da Execução

Os arquivos abaixo foram gerados automaticamente pelo Robot Framework após a execução da suíte de testes e estão no repositório GitHub:

- **report.html**: Resumo executivo da execução dos testes
- **log.html**: Log detalhado da execução dos testes
- **output.xml**: Resultado bruto da execução dos testes

*(Lembre-se de anexar as imagens de screenshot caso tenha gerado durante o teste ou colocar os links diretos para os arquivos HTML no repositório)*

### Resumo dos Resultados

| Total de testes | Aprovados | Reprovados |
|----------------|-----------|------------|
| 3 | 3 | 0 |

### Conclusão

Os testes automatizados executados utilizando Robot Framework e SeleniumLibrary apresentaram conformidade com o comportamento esperado da tela de recuperação de senha, sem divergências entre os resultados esperados e os resultados obtidos.
