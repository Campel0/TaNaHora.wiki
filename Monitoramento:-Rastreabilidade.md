Para a matriz de rastreabilidade, serão considerados os seguintes requisitos e modo de falhas:<br

Requisitos: 

* R1 - Cadastrar medicamento;
* R2 - Cadastrar usuário;
* R3 - Entrar na conta;
* R4 - Notificar usuário em relação a ingestão do medicamento;
* R5 - Consultar o histórico de administração de medicamento.

Modo de falha:

* f1 - usuário não consegue concluir o cadastro do medicamento
* f2 - usuário não consegue realizar o cadastro de login
* f3 - Usuário não consegue autenticar as credenciais
* f4 - usuário acessa dado sem credenciais 
* f5 - Alerta exibido em horário incorreto.
* f6 = Alerta não é exibido
* f7 - Histórico não é exibido
* f8 - Histórico de outro usuário é exibido

Já os testes serão divididos em teste de aceite e teste de controle de falha:

Teste de aceite:

* T1 - Cadastro de medicamento com dados válidos
* T2 - Cadastro de usuário com dados válidos
* T3 - Login com credenciais válidas
* T4 - Recebimento de notificação de medicamento
* T5 - Consulta do histórico de administração

Teste de falhas:

* TF1 - Validação do Cadastro de Medicamento
* TF2 - Validação do Cadastro de Usuário
* TF3 - Validação de Credencial
* TF4 - Teste de Login sem credenciais válidas
* TF5 - Teste de Notificação em horário correto
* TF6 = Teste de Exibição da Notificação Após Cadastro
* TF7 - Teste de Consulta de Histórico
* TF8 - Teste de Isolamento de Dados do Histórico


Segue abaixo a tabela com a matriz de rastreabilidade implementada:

[Tabela - Matriz de rastreabilidade](https://docs.google.com/spreadsheets/d/13A9q6TO_gYqGK5vtbLCLoZhljz5d4qIZxsy0J1ogqGg/edit?usp=sharing)







