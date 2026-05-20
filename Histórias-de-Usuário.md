# HdU1 — Cadastro de usuário
**Como** usuário do sistema **quero** cadastrar um usuário no sistema **para** poder acessar e utilizar as funcionalidades de gerenciamento de medicamentos do paciente.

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


# HdU2 — Cadastro de medicamento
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


# HdU3 — Receber notificação de medicamento
**Como** um usuário do sistema **quero** receber notificações quando chegar o horário de administração de um medicamento **para** não esquecer de administrá-lo ao paciente no momento correto.

### Cenário 1: Notificação exibida no horário correto

DADO que existe um medicamento cadastrado no sistema E que há um horário de administração definido QUANDO o horário programado é alcançado ENTÃO o sistema exibe uma notificação com o nome do medicamento juntamente a um alarme sonoro E informa a dosagem que deve ser administrada  E apresenta a opção de marcar como "Tomado" ou "Pular".

### Cenário 2: Opção de registro de situação de administração não informada

DADO que existe um medicamento cadastrado E que chegou o horário programado QUANDO a notificação é exibida E o usuário  não registrou a administração por meio das opções no tempo estipulado ENTÃO o sistema registra automaticamente a dose como a opção "Pular". 

# HdU4 — Consulta ao histórico de administração
**Como** usuário do sistema **quero** consultar o histórico de administração de medicamentos **para** acompanhar se as doses foram tomadas corretamente ao longo do tempo.

### Cenário 1: Consulta ao histórico de medicamentos

DADO que existem medicamentos cadastrados no sistema E que já houve registros de administração QUANDO o usuário acessa a opção de histórico ENTÃO o sistema apresenta uma lista com os medicamentos E mostra a data, horário e situação da administração (Tomado ou Pulado).

### Cenário 2: Histórico sem registros

DADO que existem medicamentos cadastrados
E que ainda não houve registro de administração
QUANDO o usuário acessa a opção de histórico
ENTÃO o sistema apresenta a mensagem "Nenhum registro de administração encontrado".

### Cenário 3: Consulta detalhada de um medicamento

DADO que existem registros de administração no sistema
QUANDO o usuário seleciona um medicamento específico no histórico
ENTÃO o sistema apresenta os registros de administração relacionados a esse medicamento
E informa data, horário e situação da dose registrada.

# HdU5 — Entrar na conta
**Como** usuário do sistema **quero** entrar em minha conta previamente cadastrada **para** acessar as funcionalidades do sistema.

# HdU6 — Recuperar senha
**Como** usuário do sistema **quero** recuperar minha senha **Quando** tiver esquecido ou desejo modificar **para** restabelecer o acesso ao sistema por meio de autenticação

