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


# HdU2 — Cadastrar medicamento
**Sendo** um usuário do aplicativo	**posso**	cadastrar o remédio informando o intervalo de dosagem	
**para** ser alertado sobre o horário que preciso administrar o medicamento.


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


### Cenário	2:	Exibir alerta no horário programado	
DADO	que existe um medicamento cadastrado com intervalo de dosagem
QUANDO     chegar o horário programado
ENTÃO	o sistema envia uma notificação ao usuário
informando que está na hora de administrar o medicamento

