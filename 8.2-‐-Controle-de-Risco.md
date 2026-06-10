Esta página apresenta as ações de controle de risco baseadas em testes para os modos de falha identificados na análise FMEA do sistema TaNaHora. Cada ação tem como objetivo reduzir a probabilidade de ocorrência da falha ou aumentar sua capacidade de detecção antes que afete o usuário final.

Ações de controle baseada em teste:
TF1 - Validação do Cadastro de Medicamento

Modo de Falha Controlado: F1 – usuário não consegue concluir o cadastro do medicamento.

Descrição: Realizar o cadastro de um medicamento informando todos os campos obrigatórios e verificar se o registro é armazenado corretamente no sistema. Repetir o teste com campos obrigatórios vazios para validar as mensagens de erro.

Resultado Esperado: O sistema deve cadastrar o medicamento quando os dados forem válidos e impedir o cadastro quando existirem campos obrigatórios não preenchidos.


TF2 - Validação do Cadastro de Usuário

Modo de Falha Controlado: F2 – Usuário não consegue realizar cadastro.

Descrição: Cadastrar um novo usuário com dados válidos e verificar se a conta é criada corretamente. Realizar tentativas utilizando e-mail já cadastrado e outro teste com campos obrigatórios vazios.

Resultado Esperado: O sistema deve criar o usuário apenas quando os dados forem válidos e impedir cadastros duplicados ou incompletos.


TF3 - Validação de credencial

Modo de Falha Controlado: F3 – Usuário não consegue autenticar as credenciais.

Descrição: Após login bem-sucedido, verificar se o token JWT é retornado pelo backend e armazenado corretamente pelo frontend.

Resultado Esperado: O token deve ser gerado e disponibilizado para utilização nas rotas protegidas.


TF4 - Teste de Login

Modo de Falha Controlado: F4 – usuário acessa dado sem credenciais.

Descrição: Realizar login utilizando credenciais válidas e inválidas, verificando a geração do token JWT e as mensagens de erro retornadas.

Resultado Esperado: O sistema deve autenticar usuários válidos e bloquear usuários com credenciais inválidas.


TF5 - Teste de notificação

Modo de Falha Controlado: F5 – Alerta exibido em horário incorreto.

Descrição: Cadastrar um medicamento com horário de início e intervalo conhecidos e verificar se a notificação é exibida exatamente no horário esperado.

Resultado Esperado: A notificação deve ser exibida no horário configurado pelo usuário.


TF6 - Teste de Exibição da Notificação Após Cadastro

Modo de Falha Controlado: F6 – Alerta não é exibido.

Descrição: Cadastrar um medicamento com intervalo curto para verificar se o sistema gera a notificação correspondente.

Resultado Esperado: A notificação deve ser exibida ao usuário quando o horário programado for atingido.


TF7 - Teste de Consulta de Histórico

Modo de Falha Controlado: F7 – Histórico não é exibido.

Descrição: Acessar a tela de histórico após registrar ações no sistema e verificar se os registros são apresentados corretamente.

Resultado Esperado: O histórico deve exibir todos os registros pertencentes ao usuário autenticado.


TF8 - Teste de Isolamento de Dados do Histórico

Modo de Falha Controlado: F8 – Histórico de outro usuário é exibido.

Descrição: Criar dois usuários distintos e verificar se cada usuário visualiza apenas seus próprios registros de histórico.

Resultado Esperado: Nenhum usuário deve visualizar informações pertencentes a outra conta.


TF9 - Validação de Dosagem com Valores Limites

Modo de Falha Controlado: F9 – Dosagem salva com valor negativo ou zero.

Descrição: Tentar cadastrar medicamento com dosagem 0, -1 e valor válido, verificando se o sistema rejeita valores inválidos.

Resultado Esperado: O sistema deve impedir o cadastro com dosagem menor ou igual a zero.


TF10 - Teste de Caracteres Especiais no Nome

Modo de Falha Controlado: F10 – Nome do medicamento com caracteres especiais não é aceito.

Descrição: Cadastrar medicamentos com nomes contendo acentos, hífens e números (ex.: "Ácido Fólico", "Vitamina B-12").

Resultado Esperado: O sistema deve aceitar caracteres especiais válidos no nome do medicamento.


TF11 - Validação de Formato de Horário

Modo de Falha Controlado: F11 – Horário do medicamento salvo em formato inválido.

Descrição: Inserir horários em formatos inválidos (ex.: "25:00", "abc", "99:99") e verificar se o sistema rejeita.

Resultado Esperado: O sistema deve aceitar apenas horários no formato válido (HH:MM).


TF12 - Teste de E-mail Duplicado

Modo de Falha Controlado: F12 – E-mail duplicado é aceito no cadastro.

Descrição: Cadastrar um usuário e tentar cadastrar outro com o mesmo e-mail.

Resultado Esperado: O sistema deve retornar erro informando que o e-mail já está em uso.


TF13 - Teste de Complexidade de Senha

Modo de Falha Controlado: F13 – Senha fraca é aceita sem validação.

Descrição: Tentar cadastrar com senhas fracas ("123", "a", "") e verificar rejeição.

Resultado Esperado: O sistema deve exigir senha com critérios mínimos de segurança.


TF14 - Teste de Expiração de Sessão

Modo de Falha Controlado: F14 – Sessão não expira após tempo de inatividade.

Descrição: Realizar login, aguardar o tempo de expiração do token e tentar acessar rota protegida.

Resultado Esperado: O sistema deve negar acesso e redirecionar para a tela de login.


TF15 - Teste de Bloqueio por Tentativas de Login

Modo de Falha Controlado: F15 – Tentativas ilimitadas de login sem bloqueio.

Descrição: Realizar múltiplas tentativas de login com credenciais incorretas em sequência.

Resultado Esperado: O sistema deve bloquear temporariamente após número definido de tentativas.


TF16 - Teste de Notificação Duplicada

Modo de Falha Controlado: F16 – Notificação duplicada é enviada.

Descrição: Cadastrar medicamento com horário único e verificar se apenas uma notificação é gerada por horário.

Resultado Esperado: O sistema deve disparar exatamente uma notificação por horário agendado.


TF17 - Teste de Notificação em Segundo Plano

Modo de Falha Controlado: F17 – Notificação não dispara com app em segundo plano.

Descrição: Cadastrar medicamento, minimizar o app e aguardar o horário de disparo.

Resultado Esperado: A notificação deve ser exibida mesmo com o app em segundo plano.


TF18 - Teste de Atualização de Notificação Após Edição

Modo de Falha Controlado: F18 – Alteração de horário não atualiza a notificação.

Descrição: Editar o horário de um medicamento e verificar se a notificação é reagendada para o novo horário.

Resultado Esperado: A notificação anterior deve ser cancelada e uma nova deve ser criada no horário atualizado.


TF19 - Teste de Validação na Edição de Medicamento

Modo de Falha Controlado: F19 – Campos editados não são validados.

Descrição: Editar um medicamento inserindo valores inválidos (dosagem negativa, nome vazio).

Resultado Esperado: O sistema deve rejeitar alterações com dados inválidos.


TF20 - Teste de Cancelamento de Notificação Após Exclusão

Modo de Falha Controlado: F20 – Medicamento excluído mas notificação continua ativa.

Descrição: Excluir um medicamento e verificar se nenhuma notificação futura é disparada para ele.

Resultado Esperado: Todas as notificações associadas ao medicamento excluído devem ser canceladas.


TF21 - Teste de Modal de Confirmação de Exclusão

Modo de Falha Controlado: F21 – Exclusão sem confirmação do usuário.

Descrição: Clicar em excluir medicamento e verificar se um modal de confirmação é exibido antes da ação.

Resultado Esperado: O sistema deve exibir modal pedindo confirmação antes de concluir a exclusão.


TF22 - Teste de Formatação de Datas no Histórico

Modo de Falha Controlado: F22 – Datas do histórico exibidas em formato incorreto.

Descrição: Consultar o histórico e verificar se todas as datas estão no formato dd/mm/aaaa.

Resultado Esperado: As datas devem ser exibidas de forma consistente e legível.


TF23 - Teste de Filtro de Período no Histórico

Modo de Falha Controlado: F23 – Filtro de período não retorna resultados corretos.

Descrição: Aplicar filtro por intervalo de datas no histórico e comparar os resultados com os registros conhecidos.

Resultado Esperado: Apenas registros dentro do intervalo selecionado devem ser exibidos.


TF24 - Teste de Responsividade

Modo de Falha Controlado: F24 – Tela não é responsiva em dispositivos móveis.

Descrição: Acessar o sistema em resoluções de 320px, 768px e 1024px e verificar se o layout se adapta.

Resultado Esperado: Todos os elementos devem ser visíveis e funcionais em todas as resoluções.


TF25 - Teste de Mensagens de Erro Específicas

Modo de Falha Controlado: F25 – Mensagens de erro genéricas sem orientação.

Descrição: Provocar erros conhecidos (login inválido, campo vazio, conexão falha) e verificar as mensagens exibidas.

Resultado Esperado: Cada erro deve exibir mensagem específica orientando o usuário sobre como resolver.