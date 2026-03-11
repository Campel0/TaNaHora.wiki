# HdU1 — Cadastro de usuário
Como usuário quero cadastrar um usuário no sistema para poder acessar e utilizar as funcionalidades de gerenciamento de medicamentos do paciente.

### Cenário 1: Cadastro realizado com sucesso

DADO que estou na tela de cadastro de usuário
E informo nome, e-mail e senha válidos
QUANDO solicito realizar o cadastro
ENTÃO o sistema registra o novo usuário
E apresenta a mensagem “Cadastro realizado com sucesso”

### Cenário 2: Campos obrigatórios não preenchidos

DADO que estou na tela de cadastro de usuário
E deixo um ou mais campos obrigatórios em branco
QUANDO solicito realizar o cadastro
ENTÃO o sistema apresenta a mensagem “Todos os campos obrigatórios devem ser preenchidos”
E o cadastro não é realizado

### Cenário 3: E-mail já cadastrado

DADO que estou na tela de cadastro de usuário
E informo um e-mail que já está registrado no sistema
QUANDO solicito realizar o cadastro
ENTÃO o sistema apresenta a mensagem “Este e-mail já está cadastrado”
E o cadastro não é realizado