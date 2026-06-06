# CT-SAY-02 — Validação de Cadastro com E-mail Já Utilizado

## Identificação

* **ID do caso de teste:** CT-SAY-02
* **Título:** Verificação da mensagem de erro ao cadastrar usuário com e-mail já existente
* **Tipo de teste:** Teste de aceite e controle de falha
* **Técnica utilizada:** Partição de Equivalência
* **Requisito relacionado:** R2 — Cadastrar usuário
* **Modo de falha relacionado:** F2 — Usuário não consegue realizar cadastro
* **Funcionalidade testada:** Cadastro de usuário

---

## Objetivo

Validar se o sistema impede o cadastro de usuários utilizando um e-mail já registrado na base de dados.

O teste verifica se o sistema diferencia corretamente usuários novos de usuários já cadastrados, exibindo uma mensagem de erro apropriada quando houver duplicidade.

---

| Código | Descrição |
|---|---|
| T15 | Verificação da mensagem de "E-mail já em uso" ao tentar cadastrar usuário repetido |


---
## Pré-condições

* Frontend acessível pelo navegador.
* Backend em execução.
* Banco de dados disponível.
* Usuário previamente cadastrado no sistema.
* Tela de cadastro acessível.

---

## Dados de Entrada

| Campo | Valor |
|---------|---------|
| Nome | Saymon |
| E-mail | 123@gmail.com |
| Senha | 123456 |

---

## Partição de Equivalência

### Partições Identificadas

| Partição | Descrição | Resultado Esperado |
|-----------|------------|-------------------|
| P1 | E-mail não cadastrado | Cadastro realizado com sucesso |
| P2 | E-mail já cadastrado | Exibir mensagem "E-mail já está em uso" |

---

## Casos de Teste Derivados

| Caso | Partição | Resultado Esperado |
|--------|-----------|-------------------|
| PE-01 | P1 | Cadastro realizado com sucesso |
| PE-02 | P2 | E-mail já está em uso |

---

## Procedimento de Execução

### PE-01 — Cadastro com E-mail Novo

1. Acessar a tela de cadastro.
2. Informar nome válido.
3. Informar e-mail não cadastrado.
4. Informar senha válida.
5. Acionar o botão "Cadastrar".

### Resultado Esperado

O sistema deve criar o usuário e exibir mensagem de sucesso.

---

### PE-02 — Cadastro com E-mail Já Utilizado

1. Acessar a tela de cadastro.
2. Informar nome válido.
3. Informar um e-mail já existente na base de dados.
4. Informar senha válida.
5. Acionar o botão "Cadastrar".

### Resultado Esperado

O sistema deve impedir o cadastro e exibir mensagem informando que o e-mail já está cadastrado.

---

## Resultado Obtido

Ao tentar cadastrar um usuário utilizando um e-mail previamente registrado na base de dados, o sistema bloqueou a operação e apresentou a mensagem:

> E-mail já está cadastrado.

O comportamento observado está de acordo com a regra de negócio implementada.

---

## Evidência

<img width="540" height="731" alt="image" src="https://github.com/user-attachments/assets/be2b683c-c764-422a-8bd7-2519848738d8" />

---

## Status do Teste

**Aprovado**

---

## Observações

O sistema validou corretamente a unicidade do e-mail durante o processo de cadastro, impedindo registros duplicados e preservando a integridade dos dados dos usuários.

