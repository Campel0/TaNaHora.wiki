Esta página apresenta as ações de controle de risco baseadas em testes para os modos de falha identificados na análise FMEA do sistema TaNaHora. Cada ação tem como objetivo reduzir a probabilidade de ocorrência da falha ou aumentar sua capacidade de detecção antes que afete o usuário final.

### Ações de controle baseada em teste:

TF1 - Validação do Cadastro de Medicamento

Modo de Falha Controlado: F1 – usuário não consegue concluir o cadastro do medicamento.

Descrição:
Realizar o cadastro de um medicamento informando todos os campos obrigatórios e verificar se o registro é armazenado corretamente no sistema. Repetir o teste com campos obrigatórios vazios para validar as mensagens de erro.

Resultado Esperado:
O sistema deve cadastrar o medicamento quando os dados forem válidos e impedir o cadastro quando existirem campos obrigatórios não preenchidos.<br><br>



TF2 - Validação do Cadastro de Usuário

Modo de Falha Controlado: F2 – Usuário não consegue realizar cadastro.

Descrição:
Cadastrar um novo usuário com dados válidos e verificar se a conta é criada corretamente. Realizar tentativas utilizando e-mail já cadastrado e outro teste com campos obrigatórios vazios.

Resultado Esperado:
O sistema deve criar o usuário apenas quando os dados forem válidos e impedir cadastros duplicados ou incompletos.<br><br>


TF3 - Validação de credencial

Modo de Falha Controlado: F3 – Usuário não consegue autenticar as credenciais.

Descrição:
Após login bem-sucedido, verificar se o token JWT é retornado pelo backend e armazenado corretamente pelo frontend.

Resultado Esperado:
O token deve ser gerado e disponibilizado para utilização nas rotas protegidas.<br><br>

TF4 - Teste de Login

Modo de Falha Controlado: F4 – usuário acessa dado sem credenciais.

Descrição:
Realizar login utilizando credenciais válidas e inválidas, verificando a geração do token JWT e as mensagens de erro retornadas.

Resultado Esperado:
O sistema deve autenticar usuários válidos e bloquear usuários com credenciais inválidas.<br><br>

TF5 - Teste de notificação

Modo de Falha Controlado: F5 – Alerta exibido em horário incorreto.

Descrição:
Cadastrar um medicamento com horário de início e intervalo conhecidos e verificar se a notificação é exibida exatamente no horário esperado.

Resultado Esperado:
A notificação deve ser exibida no horário configurado pelo usuário.<br><br>

TF6 - Teste de Exibição da Notificação Após Cadastro

Modo de Falha Controlado: F6 – Alerta não é exibido.

Descrição sucinta do teste:
Cadastrar um medicamento com intervalo curto para verificar se o sistema gera a notificação correspondente.

Resultado Esperado:
A notificação deve ser exibida ao usuário quando o horário programado for atingido.<br><br>


TF7 - Teste de Consulta de Histórico

Modo de Falha Controlado: F7 – Histórico não é exibido.

Descrição:
Acessar a tela de histórico após registrar ações no sistema e verificar se os registros são apresentados corretamente.

Resultado Esperado:
O histórico deve exibir todos os registros pertencentes ao usuário autenticado.<br><br>


TF8 - Teste de Isolamento de Dados do Histórico

Modo de Falha Controlado: F8 – Histórico de outro usuário é exibido.

Descrição:
Criar dois usuários distintos e verificar se cada usuário visualiza apenas seus próprios registros de histórico.

Resultado Esperado:
Nenhum usuário deve visualizar informações pertencentes a outra conta.<br><br>





