# RF1 — Cadastrar medicamento
* **Classificação**: Funcional.
* **Descrição**: O sistema deve permitir o cadastro de medicamentos com nome, dosagem e intervalo de administração.
* **Referência de RdN**: [RdN2](https://github.com/Campel0/TaNaHora/wiki/Regras-de-Neg%C3%B3cio#rdn2), [RdN3](https://github.com/Campel0/TaNaHora/wiki/Regras-de-Neg%C3%B3cio#rdn3), [RdN6](https://github.com/Campel0/TaNaHora/wiki/Regras-de-Neg%C3%B3cio#rdn6)
* **Referência de HdU**: [HdU2 — Cadastrar medicamento](https://github.com/Campel0/TaNaHora/wiki/Hist%C3%B3rias-de-Usu%C3%A1rio#hdu2--cadastrar-medicamento)

## Critérios de Aceitação:

### Cenário 1:	Cadastro de medicamento com sucesso
DADO	o usuário que está na tela de cadastro de medicamento
QUANDO     ele informa o nome do medicamento	
E	informa o intervalo de dosagem
E         confirma o cadastro	
ENTÃO	o sistema registra o medicamento e apresenta a mensagem: “medicamento cadastrado com sucesso”
E         programa os alertas nos horários correspondentes.


###  Cenário	2:	Cadastro de medicamento com dados incompletos	
DADO que o usuário está na tela de cadastro de medicamento
QUANDO ele não informa o nome do medicamento		
E tenta confirmar o cadastro	
ENTÂO o sistema deve exibir uma mensagem informando: "o nome do medicamento é obrigatório".

# RF2 — Cadastrar usuário
* **Classificação**: Funcional.
* **Descrição**: O sistema deve permitir o cadastro de usuários, armazenando seus dados pessoais de forma adequada para acesso às funcionalidades do sistema.
* **Referência de RdN**: [RdN7](https://github.com/Campel0/TaNaHora/wiki/Regras-de-Neg%C3%B3cio#rdn7)
* **Referência de HdU**: [HdU1 — Cadastro de usuário](https://github.com/Campel0/TaNaHora/wiki/Hist%C3%B3rias-de-Usu%C3%A1rio#hdu1--cadastro-de-usu%C3%A1rio)

## Critérios de Aceitação:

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

# RF3 — Entrar na conta
* **Classificação**: Funcional.
* **Descrição**: O sistema deve permitir que o usuário acesse sua conta utilizando e-mail e senha previamente cadastrados.
* **Referência de RdN**: [RdN7](https://github.com/Campel0/TaNaHora/wiki/Regras-de-Neg%C3%B3cio#rdn7), [RdN8](https://github.com/Campel0/TaNaHora/wiki/Regras-de-Neg%C3%B3cio#rdn8)
* **Referência de HdU**: [HdU5 — Entrar na conta](https://github.com/Campel0/TaNaHora/wiki/Hist%C3%B3rias-de-Usu%C3%A1rio#hdu5--entrar-na-conta)

## Critérios de Aceitação:

### Cenário 1: Login realizado com sucesso

DADO que o usuário está na tela de login
E informa um e-mail cadastrado e uma senha válida
QUANDO solicita entrar na conta
ENTÃO o sistema autentica o usuário
E permite o acesso às funcionalidades do sistema

### Cenário 2: Credenciais inválidas

DADO que o usuário está na tela de login
E informa um e-mail ou senha incorretos
QUANDO solicita entrar na conta
ENTÃO o sistema exibe a mensagem: “E-mail ou senha inválidos”
E não permite o acesso ao sistema.

### Cenário 3: Campos obrigatórios não preenchidos

DADO que o usuário está na tela de login
E deixa o e-mail ou a senha em branco
QUANDO solicita entrar na conta
ENTÃO o sistema exibe a mensagem: “E-mail e senha são obrigatórios”
E não realiza a autenticação.
 
# RF4 — Recuperar senha
* **Classificação**: Funcional.
* **Descrição**: O sistema deve permitir que o usuário recupere sua senha por meio de envio de link ou código de redefinição para o e-mail cadastrado.
* **Referência de RdN**: [RdN7](https://github.com/Campel0/TaNaHora/wiki/Regras-de-Neg%C3%B3cio#rdn7), [RdN8](https://github.com/Campel0/TaNaHora/wiki/Regras-de-Neg%C3%B3cio#rdn8), [RdN9](https://github.com/Campel0/TaNaHora/wiki/Regras-de-Neg%C3%B3cio#rdn9)
* **Referência de HdU**: [HdU6 — Recuperar senha](https://github.com/Campel0/TaNaHora/wiki/Hist%C3%B3rias-de-Usu%C3%A1rio#hdu6--recuperar-senha)

## Critérios de Aceitação:

### Cenário 1: Login realizado com sucesso

DADO que o usuário está na tela de login
E informa um e-mail cadastrado e uma senha válida
QUANDO solicita entrar na conta
ENTÃO o sistema autentica o usuário
E permite o acesso às funcionalidades do sistema

### Cenário 2: Credenciais inválidas

DADO que o usuário está na tela de login
E informa um e-mail ou senha incorretos
QUANDO solicita entrar na conta
ENTÃO o sistema exibe a mensagem: “E-mail ou senha inválidos”
E não permite o acesso ao sistema.

### Cenário 3: Campos obrigatórios não preenchidos

DADO que o usuário está na tela de login
E deixa o e-mail ou a senha em branco
QUANDO solicita entrar na conta
ENTÃO o sistema exibe a mensagem: “E-mail e senha são obrigatórios”
E não realiza a autenticação.

# RF5 — Notificar usuário em relação a ingestão do medicamento
* **Classificação**: Funcional.
* **Descrição**: O sistema deve notificar o usuário por meio de artificio visual e/ou sonoro no horário programado, informando o medicamento e a dosagem.
* **Referência de RdN**:[RdN4](https://github.com/Campel0/TaNaHora/wiki/Regras-de-Neg%C3%B3cio#rdn4), [RdN1](https://github.com/Campel0/TaNaHora/wiki/Regras-de-Neg%C3%B3cio#rdn1)
* **Referência de HdU**:[HdU3 — Receber notificação de medicamento](https://github.com/Campel0/TaNaHora/wiki/Hist%C3%B3rias-de-Usu%C3%A1rio#hdu3--receber-notifica%C3%A7%C3%A3o-de-medicamento)

## Critérios de Aceitação:

### Cenário 1: Notificação exibida no horário correto

DADO que existe um medicamento cadastrado no sistema E que há um horário de administração definido QUANDO o horário programado é alcançado ENTÃO o sistema exibe uma notificação com o nome do medicamento juntamente a um alarme sonoro E informa a dosagem que deve ser administrada  E apresenta a opção de marcar como "OK" ou "Pular".

# RF6 — Consultar o histórico de administração de medicamento
* **Classificação**: Funcional.
* **Descrição**: O sistema deve permitir a consulta ao histórico de administração de medicamentos.
* **Referência de RdN**:[RdN5](https://github.com/Campel0/TaNaHora/wiki/Regras-de-Neg%C3%B3cio#rdn5)
* **Referência de HdU**:[HdU4 — Consulta ao histórico de administração](https://github.com/Campel0/TaNaHora/wiki/Hist%C3%B3rias-de-Usu%C3%A1rio#hdu4--consulta-ao-hist%C3%B3rico-de-administra%C3%A7%C3%A3o) 

## Critérios de Aceitação:

### Cenário 1: Exibição do histórico
DADO que existem registros de administração QUANDO o usuário acessa o histórico ENTÃO o sistema deve exibir os registros com data, horário e status

### Cenário 2: Histórico vazio
DADO que não existem registros QUANDO o usuário acessa o histórico ENTÃO o sistema deve exibir a mensagem "Nenhum registro de administração encontrado"

 