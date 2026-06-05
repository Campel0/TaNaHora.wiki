# CT-MAT-01 — Exibição de aviso no horário configurado

## Identificação

**ID do caso de teste:** CT-MAT-01  
**Título:** Validação da exibição do aviso de medicamento no horário configurado  
**Tipo de teste:** Teste de aceite e teste de controle de falha  
**Técnica utilizada:** Tabela de decisão  
**Requisito relacionado:** R4 — Notificar usuário em relação à ingestão do medicamento  
**Modo de falha relacionado:** F5 — Alerta exibido em horário incorreto  
**Funcionalidade testada:** Tela de avisos/notificações de medicamentos  

---

## Objetivo

Validar se o sistema exibe o aviso do medicamento apenas no horário configurado pelo usuário e se o aviso deixa de aparecer após o usuário registrar a ação como **Tomado**.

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
- Robot Framework instalado.
- SeleniumLibrary configurada.
- Navegador Chrome disponível.
- Katalon Recorder utilizado como apoio para identificação dos elementos da interface, quando necessário.

---

## Dados de entrada

| Campo | Valor |
|---|---|
| E-mail | matheus@email.com |
| Senha | 396285a |
| Nome do medicamento | medicamento |
| Dosagem | 500mg |
| Intervalo | 8h |
| Horário inicial | Horário futuro gerado automaticamente pelo teste |

---

## Tabela de decisão

| Condição | Cenário 1 | Cenário 2 |
|---|---|---|
| Medicamento cadastrado | Sim | Sim |
| Horário configurado já chegou | Não | Não se aplica |
| Usuário selecionou Tomado | Não | Sim |
| Aviso deve aparecer? | Não | Não |

---

## Procedimento de execução

1. Abrir o sistema TaNaHora no navegador.
2. Realizar login com um usuário válido.
3. Acessar a tela de cadastro de medicamentos.
4. Cadastrar um medicamento com horário futuro.
5. Acessar a tela de avisos/notificações antes do horário configurado.
6. Verificar se o aviso do medicamento aparece antes do horário.
7. Acessar novamente a tela de avisos/notificações.
8. Selecionar a opção **Tomado**.
9. Recarregar a tela de notificações.
10. Verificar se o aviso deixou de aparecer.

---

## Resultado esperado

O sistema deve exibir o aviso somente quando o horário configurado for atingido.

Antes do horário configurado, o aviso não deve aparecer na tela de notificações.

Após o usuário selecionar a opção **Tomado**, o aviso correspondente deve deixar de ser exibido na lista de notificações ativas.

---

## Resultado obtido

O teste automatizado foi executado com Robot Framework e SeleniumLibrary.

No primeiro cenário, o medicamento cadastrado com horário futuro apareceu imediatamente na tela de notificações, antes do horário configurado.

No segundo cenário, após selecionar a opção **Tomado**, o medicamento continuou sendo exibido na tela de notificações.

Mensagem apresentada pelo Robot Framework:

```text
Element 'id=listaNotificacoes' should not contain text 'medicamento' but it did.
```

---

## Status do teste

**Reprovado.**

---

## Observações

A falha indica que a tela de notificações está exibindo medicamentos cadastrados independentemente do horário configurado.

Também foi observado que o aviso permanece visível mesmo após o usuário registrar o medicamento como **Tomado**.

Dessa forma, o sistema aparenta possuir uma tela de avisos, mas não controla corretamente o horário de exibição do aviso nem remove a notificação após a ação do usuário.

---

## Código do teste automatizado — Robot Framework

```robot
*** Settings ***
Documentation    CT-MAT-01 - Validação da exibição do aviso de medicamento no horário configurado.
Library          SeleniumLibrary

Test Teardown    Fechar navegador


*** Variables ***
${URL_LOGIN}             http://127.0.0.1:8080/index.html
${URL_MEDICAMENTOS}      http://127.0.0.1:8080/medicamentos.html
${URL_NOTIFICACOES}      http://127.0.0.1:8080/notificacoes.html
${BROWSER}               chrome

${EMAIL}                 matheus@email.com
${SENHA}                 396285a

${INPUT_EMAIL}           id=email
${INPUT_SENHA}           id=senha
${BOTAO_ENTRAR}          xpath=//button[contains(., "Entrar")]

${INPUT_NOME}            id=nome
${INPUT_DOSAGEM}         id=dosagem
${INPUT_INTERVALO}       id=intervalo
${INPUT_HORA_INICIO}     id=horaInicio
${BOTAO_CADASTRAR}       xpath=//button[@onclick='cadastrarMedicamento()']

${LISTA_NOTIFICACOES}    id=listaNotificacoes

${BOTAO_TOMADO}          xpath=//button[contains(@onclick, "registrarStatus") and contains(@onclick, "Tomado")]
${BOTAO_PULAR}           xpath=//button[contains(@onclick, "registrarStatus") and contains(@onclick, "Pular")]

${NOME_MEDICAMENTO}      medicamento
${DOSAGEM}               500mg
${INTERVALO}             8h


*** Test Cases ***
CT-MAT-01 - Aviso nao deve aparecer antes do horario configurado
    [Documentation]    Valida se um medicamento cadastrado com horário futuro aparece indevidamente na tela de avisos antes do horário.
    Dado que o usuário está autenticado
    E cadastra um medicamento com horário futuro
    Quando acessar a tela de notificações antes do horário configurado
    Então o aviso do medicamento não deve aparecer antes do horário

CT-MAT-01B - Aviso deve sair apos selecionar Tomado
    [Documentation]    Valida se o aviso deixa de aparecer após o usuário registrar o medicamento como Tomado.
    Dado que o usuário está autenticado
    E cadastra um medicamento com horário futuro
    Quando acessar a tela de notificações
    E selecionar a opção Tomado
    Então o aviso do medicamento deve deixar de aparecer


*** Keywords ***
Dado que o usuário está autenticado
    Open Browser    ${URL_LOGIN}    ${BROWSER}
    Maximize Browser Window
    Wait Until Element Is Visible    ${INPUT_EMAIL}    10s
    Input Text        ${INPUT_EMAIL}    ${EMAIL}
    Input Password    ${INPUT_SENHA}    ${SENHA}
    Click Button      ${BOTAO_ENTRAR}
    Sleep             2s

E cadastra um medicamento com horário futuro
    ${hora_futura}=    Gerar horario futuro
    Set Test Variable    ${HORARIO_FUTURO}    ${hora_futura}

    Go To    ${URL_MEDICAMENTOS}
    Wait Until Element Is Visible    ${INPUT_NOME}    10s

    Clear Element Text    ${INPUT_NOME}
    Input Text           ${INPUT_NOME}           ${NOME_MEDICAMENTO}

    Clear Element Text    ${INPUT_DOSAGEM}
    Input Text           ${INPUT_DOSAGEM}        ${DOSAGEM}

    Clear Element Text    ${INPUT_INTERVALO}
    Input Text           ${INPUT_INTERVALO}      ${INTERVALO}

    Clear Element Text    ${INPUT_HORA_INICIO}
    Input Text           ${INPUT_HORA_INICIO}    ${HORARIO_FUTURO}

    Click Button    ${BOTAO_CADASTRAR}
    Sleep           2s

Quando acessar a tela de notificações antes do horário configurado
    Go To    ${URL_NOTIFICACOES}
    Wait Until Element Is Visible    ${LISTA_NOTIFICACOES}    10s
    Sleep    2s

Quando acessar a tela de notificações
    Go To    ${URL_NOTIFICACOES}
    Wait Until Element Is Visible    ${LISTA_NOTIFICACOES}    10s
    Sleep    2s

Então o aviso do medicamento não deve aparecer antes do horário
    Element Should Not Contain    ${LISTA_NOTIFICACOES}    ${NOME_MEDICAMENTO}

E selecionar a opção Tomado
    Wait Until Element Is Visible    ${BOTAO_TOMADO}    10s
    Click Button    ${BOTAO_TOMADO}
    Sleep    2s

Então o aviso do medicamento deve deixar de aparecer
    Reload Page
    Wait Until Element Is Visible    ${LISTA_NOTIFICACOES}    10s
    Sleep    2s
    Element Should Not Contain    ${LISTA_NOTIFICACOES}    ${NOME_MEDICAMENTO}

Gerar horario futuro
    ${agora}=     Get Time    epoch
    ${futuro}=    Evaluate    int(${agora}) + 600
    ${hora}=      Evaluate    __import__('datetime').datetime.fromtimestamp(${futuro}).strftime('%H:%M')
    RETURN        ${hora}

Fechar navegador
    Close All Browsers
```