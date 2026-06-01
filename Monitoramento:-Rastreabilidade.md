Para a matriz de rastreabilidade, serão considerados os seguintes requisitos, modos de falhas e testes:

### **Requisitos:**

* **R1** - Cadastrar medicamento
* **R2** - Cadastrar usuário
* **R3** - Entrar na conta
* **R4** - Notificar usuário em relação a ingestão do medicamento
* **R5** - Consultar o histórico de administração de medicamento
* **R6** - Editar medicamento cadastrado
* **R7** - Excluir medicamento cadastrado
* **R8** - Validar campos obrigatórios nos formulários
* **R9** - Garantir responsividade em dispositivos móveis
* **R10** - Exibir mensagens de erro orientativas ao usuário

<br>

### **Modos de Falha:**

* **F1** - Usuário não consegue concluir o cadastro do medicamento
* **F2** - Usuário não consegue realizar o cadastro de login
* **F3** - Usuário não consegue autenticar as credenciais
* **F4** - Usuário acessa dado sem credenciais
* **F5** - Alerta exibido em horário incorreto
* **F6** - Alerta não é exibido
* **F7** - Histórico não é exibido
* **F8** - Histórico de outro usuário é exibido
* **F9** - Dosagem salva com valor negativo ou zero
* **F10** - Nome do medicamento com caracteres especiais não é aceito
* **F11** - Horário do medicamento salvo em formato inválido
* **F12** - E-mail duplicado é aceito no cadastro
* **F13** - Senha fraca é aceita sem validação
* **F14** - Sessão não expira após tempo de inatividade
* **F15** - Tentativas ilimitadas de login sem bloqueio
* **F16** - Notificação duplicada é enviada
* **F17** - Notificação não dispara com app em segundo plano
* **F18** - Alteração de horário não atualiza a notificação
* **F19** - Campos editados não são validados
* **F20** - Medicamento excluído mas notificação continua ativa
* **F21** - Exclusão sem confirmação do usuário
* **F22** - Datas do histórico exibidas em formato incorreto
* **F23** - Filtro de período não retorna resultados corretos
* **F24** - Tela não é responsiva em dispositivos móveis
* **F25** - Mensagens de erro genéricas sem orientação

<br>

---

Já os testes foram divididos em **Testes de Aceite** e **Testes de Controle de Falha**:

### **Testes de Aceite:**

* **T1** - Cadastro de medicamento com todos os dados válidos e obrigatórios preenchidos.
* **T2** - Cadastro de usuário informando nome, e-mail válido e senha no padrão exigido.
* **T3** - Login informando e-mail e senha corretos previamente cadastrados.
* **T4** - Recebimento de notificação (push/alerta) no horário exato configurado para o medicamento.
* **T5** - Consulta da tela de histórico exibindo corretamente os medicamentos já ingeridos.
* **T6** - Tentativa de login com senha incorreta (deve exibir erro e não logar).
* **T7** - Tentativa de login com e-mail não cadastrado (deve exibir erro).
* **T8** - Edição do nome de um medicamento já cadastrado (salvar e conferir alteração).
* **T9** - Edição do horário de um medicamento já cadastrado (salvar e conferir alteração do alerta).
* **T10** - Exclusão de um medicamento da lista e verificação de que ele não aparece mais.
* **T11** - Tentativa de cadastro de medicamento deixando o campo "Nome" em branco (deve impedir).
* **T12** - Tentativa de cadastro de medicamento deixando o campo "Horário" em branco (deve impedir).
* **T13** - Verificação se o layout da tela de login se adapta corretamente em um smartphone (tela vertical).
* **T14** - Verificação se o layout do dashboard de medicamentos se adapta em tela de tablet.
* **T15** - Verificação da mensagem de "E-mail já em uso" ao tentar cadastrar usuário repetido.
* **T16** - Teste de logout (sair da conta) e tentativa de acessar página interna bloqueada.
* **T17** - Marcar um medicamento como "Tomado" na hora da notificação e checar se vai para o histórico.
* **T18** - Marcar um medicamento como "Pular/Não tomado" e checar o registro no histórico.
* **T19** - Cadastro de usuário informando e-mail em formato inválido (ex:usuario@.com).
* **T20** - Verificação da exibição de mensagem de "Sessão expirada" após muito tempo inativo.
* **T21** - Cadastro de medicamento com intervalo de dose (ex: a cada 8 horas) verificando se os próximos horários são calculados corretamente.
* **T22** - Exclusão de um medicamento verificando se a exclusão foi persistida após atualizar a página.
* **T23** - Teste de responsividade do menu de navegação lateral/inferior em telas pequenas.
* **T24** - Tentar editar um medicamento deixando campos obrigatórios vazios (deve impedir e manter o dado antigo).
* **T25** - Acesso à tela principal verificando se a lista de medicamentos do dia carrega em menos de 3 segundos.

<br>

### **Testes de Falhas:**

* **TF1** - Validação do Cadastro de Medicamento
* **TF2** - Validação do Cadastro de Usuário
* **TF3** - Validação de Credencial
* **TF4** - Teste de Login sem credenciais válidas
* **TF5** - Teste de Notificação em horário correto
* **TF6** - Teste de Exibição da Notificação Após Cadastro
* **TF7** - Teste de Consulta de Histórico
* **TF8** - Teste de Isolamento de Dados do Histórico
* **TF9** - Validação de Dosagem com Valores Limites
* **TF10** - Teste de Caracteres Especiais no Nome
* **TF11** - Validação de Formato de Horário
* **TF12** - Teste de E-mail Duplicado
* **TF13** - Teste de Complexidade de Senha
* **TF14** - Teste de Expiração de Sessão
* **TF15** - Teste de Bloqueio por Tentativas de Login
* **TF16** - Teste de Notificação Duplicada
* **TF17** - Teste de Notificação em Segundo Plano
* **TF18** - Teste de Atualização de Notificação Após Edição
* **TF19** - Teste de Validação na Edição de Medicamento
* **TF20** - Teste de Cancelamento de Notificação Após Exclusão
* **TF21** - Teste de Modal de Confirmação de Exclusão
* **TF22** - Teste de Formatação de Datas no Histórico
* **TF23** - Teste de Filtro de Período no Histórico
* **TF24** - Teste de Responsividade
* **TF25** - Teste de Mensagens de Erro Específicas

<br>

---

Segue abaixo a tabela com a matriz de rastreabilidade implementada:

[Tabela - Matriz de rastreabilidade](https://docs.google.com/spreadsheets/d/13A9q6TO_gYqGK5vtbLCLoZhljz5d4qIZxsy0J1ogqGg/edit?usp=sharing)
