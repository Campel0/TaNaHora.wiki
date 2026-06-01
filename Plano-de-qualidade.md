O software TaNaHora é uma aplicação voltada para a organização e acompanhamento da administração de medicamentos, necessitando de atributos de qualidade relacionados à adequação funcional, capacidade de interação, confiabilidade, eficiência de desempenho, segurança e compatibilidade. O plano de qualidade foi elaborado com base na norma ISO 25010, que define características para avaliação da qualidade de software.

Tendo em vista a ISO 25010, utilizaremos as seguintes características:

# Confiabilidade (Reliability)
A confiabilidade é um atributo essencial para o TaNaHora, pois o sistema tem como objetivo auxiliar usuários e cuidadores no acompanhamento da administração de medicamentos. Falhas no funcionamento podem resultar na perda de registros, ausência de notificações ou inconsistências no histórico de administração, comprometendo a finalidade do sistema e a confiança do usuário.

Consideram-se as seguintes subcaracterísticas da ISO 25010:

### Falta de Falhas (Faultlessness)
Grau em que o sistema executa suas funções especificadas sem apresentar falhas durante a operação normal.<br>
**Meta**: Garantir o funcionamento correto das funcionalidades essenciais do sistema.<br>
**Critério mensurável**: Pelo menos 95% dos casos de teste dos fluxos principais devem passar sem erro nas rotas POST /usuarios, POST /login, POST /medicamentos, GET /medicamentos, GET /notificacoes, POST /notificacoes/status, GET /historico e GET /historico/:medicamentoId.<br>
**Descrição das métricas utilizadas:**<br>
A métrica utilizada será a taxa de aprovação dos casos de teste dos fluxos principais.<br>
Será calculada da seguinte forma:<br>
Taxa de aprovação = (casos de teste aprovados / total de casos de teste executados) × 100<br>
O sistema será considerado satisfatório nesse atributo se pelo menos 95% dos casos de teste forem executados com sucesso, sem erro inesperado nas funcionalidades críticas.<br>
**Ferramentas ou procedimentos de medição:**<br>
Será utilizado o Postman para testar diretamente as rotas principais da API:<br>
POST /usuarios<br>
POST /login<br>
POST /medicamentos<br>
GET /medicamentos<br>
GET /notificacoes<br>
POST /notificacoes/status<br>
GET /historico<br>
GET /historico/:medicamentoId<br>
Cada requisição será executada com dados válidos, verificando se o sistema retorna o status HTTP esperado, resposta em JSON e ausência de erro interno do servidor.<br>
Também poderá ser utilizado o Robot Framework para automatizar a execução dos mesmos fluxos e registrar quais testes passaram ou falharam.<br>

### Disponibilidade (Availability)

Grau em que o sistema permanece operacional e acessível quando necessário para uso.<br>
**Meta**: Garantir que o sistema esteja disponível para utilização durante os períodos de teste.<br>
**Critério mensurável**: Em uma janela contínua de 30 minutos de teste, a rota GET / e as rotas principais da API devem responder com sucesso em pelo menos 95% das verificações realizadas.<br>
**Descrição das métricas utilizadas:**<br>
A métrica utilizada será a taxa de disponibilidade das rotas durante o período de teste.<br>
Será calculada da seguinte forma:<br>
Taxa de disponibilidade = (verificações com sucesso / total de verificações realizadas) × 100<br>
O sistema será considerado satisfatório nesse atributo se, durante uma janela contínua de 30 minutos, pelo menos 95% das verificações retornarem resposta bem-sucedida.<br>
**Ferramentas ou procedimentos de medição**<br>
Será utilizado o Postman para realizar verificações periódicas nas rotas principais da API, incluindo:<br>
GET /
POST /login
GET /medicamentos
GET /notificacoes
GET /historico<br>
As verificações devem confirmar se a API está acessível, se retorna resposta válida e se não apresenta erro interno do servidor.<br>
Também pode ser utilizado o Apache JMeter para automatizar requisições repetidas durante o intervalo de 30 minutos e calcular a porcentagem de respostas bem-sucedidas.<br>

### Tolerância a Falhas (Fault Tolerance)
Grau em que o sistema continua operando adequadamente mesmo diante de falhas ou entradas inválidas.<br>
**Meta**: Minimizar interrupções causadas por erros de operação ou dados incorretos.<br>
**Critério mensurável**: 100% dos cenários de erro previstos devem ser tratados com resposta controlada e sem derrubar o servidor, incluindo: POST /usuarios com campos vazios, POST /login com campos vazios, POST /medicamentos sem nome, dosagem, intervalo ou horaInicio, POST /notificacoes/status com status inválido e acessos às rotas protegidas sem token válido.<br>
**Descrição das métricas utilizadas:**<br>
A métrica utilizada será a taxa de tratamento controlado de erros previstos.<br>
Será calculada da seguinte forma:<br>
Taxa de tratamento de erros = (cenários de erro tratados corretamente / total de cenários de erro executados) × 100<br>
O sistema será considerado satisfatório nesse atributo se 100% dos cenários de erro previstos forem tratados com resposta controlada, sem encerramento inesperado da aplicação ou queda do servidor.<br>
**Ferramentas ou procedimentos de medição:**<br>
Será utilizado o Postman para enviar requisições com dados inválidos ou incompletos às rotas da API, incluindo:<br>
POST /usuarios com campos vazios<br>
POST /login com campos vazios<br>
POST /medicamentos sem nome, dosagem, intervalo ou horaInicio<br>
POST /notificacoes/status com status inválido<br>
GET /medicamentos sem token válido<br>
GET /notificacoes sem token válido<br>
GET /historico sem token válido<br>
As verificações devem confirmar se o sistema retorna mensagens e códigos de erro adequados, como erro de validação ou acesso negado, sem apresentar erro interno inesperado ou derrubar o servidor.<br>
Também pode ser utilizado o Robot Framework para automatizar esses cenários de erro e registrar quais validações foram tratadas corretamente.<br>

### Recuperabilidade (Recoverability)
Grau em que o sistema consegue recuperar seu estado após uma falha ou interrupção.<br>
**Meta**: Garantir a recuperação adequada dos dados e da operação após falhas.<br>
**Critério mensurável**: Após reiniciar o backend, 100% dos registros criados antes da parada devem continuar acessíveis nas consultas GET /usuarios, GET /medicamentos e GET /historico.<br>
<strong>Descrição das métricas utilizadas:</strong><br>
A métrica utilizada será a taxa de recuperação dos dados após reinicialização do backend.<br>
Será calculada da seguinte forma:<br>
Taxa de recuperação = (registros acessíveis após reinicialização / total de registros criados antes da reinicialização) × 100<br>
O sistema será considerado satisfatório nesse atributo se, após interromper e reiniciar o backend, 100% dos registros criados anteriormente continuarem acessíveis nas consultas GET /usuarios, GET /medicamentos e GET /historico.<br>
<strong>Ferramentas ou procedimentos de medição:</strong><br>
Será utilizado o Postman para criar registros no sistema e validar se eles continuam disponíveis após a reinicialização do backend.<br>
O procedimento consiste em cadastrar um usuário, realizar login, cadastrar um medicamento, registrar uma administração e consultar os dados pelas rotas:<br>
GET /usuarios<br>
GET /medicamentos<br>
GET /historico<br>
Após isso, o servidor backend será interrompido e iniciado novamente. As mesmas consultas serão repetidas para verificar se os dados continuam persistidos e acessíveis no banco de dados.<br>
Também pode ser utilizado o Robot Framework para automatizar esse fluxo e registrar se os dados permaneceram disponíveis após a reinicialização.<br>

## Segurança (Security)
A segurança é um atributo essencial para o TaNaHora, pois o sistema armazena dados pessoais dos usuários, credenciais de acesso e informações relacionadas ao acompanhamento de medicamentos. Como o sistema utiliza autenticação para liberar funcionalidades restritas, é necessário garantir que apenas usuários autorizados consigam acessar, alterar ou consultar os dados cadastrados.<br>
<br>
Consideram-se as seguintes subcaracterísticas da ISO 25010:<br>
<br>
### Confidencialidade (Confidentiality)
Grau em que o sistema assegura que os dados sejam acessíveis apenas por pessoas autorizadas.<br>
**Meta**: Impedir o acesso indevido às informações dos usuários e dos medicamentos cadastrados.<br>
**Critério mensurável**: 100% das requisições feitas às rotas protegidas GET /medicamentos, GET /medicamentos/:id, POST /medicamentos, PUT /medicamentos/:id, DELETE /medicamentos/:id, GET /notificacoes, POST /notificacoes/status, GET /historico e GET /historico/:medicamentoId, sem um token Bearer válido, devem ser bloqueadas com resposta 401.<br>
<strong>Descrição das métricas utilizadas:</strong><br>
A métrica utilizada será a taxa de bloqueio de acessos não autorizados às rotas protegidas.<br>
Será calculada da seguinte forma:<br>
Taxa de bloqueio = (requisições sem token válido bloqueadas / total de requisições sem token válido executadas) × 100<br>
O sistema será considerado satisfatório nesse atributo se 100% das requisições sem token Bearer válido forem bloqueadas com resposta HTTP 401 nas rotas protegidas.<br>
<strong>Ferramentas ou procedimentos de medição:</strong><br>
Será utilizado o Postman para enviar requisições sem token Bearer válido às rotas protegidas da API, incluindo:<br>
GET /medicamentos<br>
GET /medicamentos/:id<br>
POST /medicamentos<br>
PUT /medicamentos/:id<br>
DELETE /medicamentos/:id<br>
GET /notificacoes<br>
POST /notificacoes/status<br>
GET /historico<br>
GET /historico/:medicamentoId<br>
Em cada requisição, o cabeçalho Authorization deverá ser omitido ou preenchido com um token inválido. O teste será considerado aprovado quando o sistema retornar HTTP 401 e não exibir dados de usuários, medicamentos, notificações ou histórico.<br>

### Integridade (Integrity)
Grau em que o sistema protege seus dados contra modificações ou exclusões não autorizadas.<br>
**Meta**: Garantir que cada usuário possa visualizar e alterar apenas os seus próprios registros.<br>
**Critério mensurável**: 100% das tentativas de consultar, editar, excluir ou registrar dados de outro usuário nas rotas PUT /medicamentos/:id, DELETE /medicamentos/:id, POST /notificacoes/status e GET /historico/:medicamentoId devem ser negadas, sem alterar dados que pertençam a outro usuário.<br>
<strong>Descrição das métricas utilizadas:</strong><br>
A métrica utilizada será a taxa de bloqueio de alterações não autorizadas em dados de outro usuário.<br>
Será calculada da seguinte forma:<br>
Taxa de bloqueio de alterações indevidas = (tentativas não autorizadas bloqueadas / total de tentativas não autorizadas executadas) × 100<br>
O sistema será considerado satisfatório nesse atributo se 100% das tentativas de consultar, editar, excluir ou registrar dados pertencentes a outro usuário forem negadas, sem alterar os registros originais.<br>
<strong>Ferramentas ou procedimentos de medição:</strong><br>
Será utilizado o Postman para criar dois usuários distintos, realizar login com cada um deles e obter seus respectivos tokens de autenticação.<br>
Em seguida, serão feitas requisições usando o token de um usuário para tentar acessar ou modificar dados pertencentes ao outro usuário nas rotas:<br>
PUT /medicamentos/:id<br>
DELETE /medicamentos/:id<br>
POST /notificacoes/status<br>
GET /historico/:medicamentoId<br>
O teste será considerado aprovado quando o sistema negar a operação e os dados do usuário original permanecerem inalterados no banco de dados.<br>

### Autenticidade (Authenticity)
Grau em que a identidade do usuário pode ser comprovada de forma confiável.<br>
**Meta**: Exigir autenticação válida para acesso às funcionalidades restritas do sistema.<br>
**Critério mensurável**: 100% das tentativas de login válidas na rota POST /login devem gerar token JWT e devolver o identificador do usuário;
100% das tentativas com e-mail inexistente, senha incorreta ou campos vazios devem ser recusadas com 401 ou 400, conforme o caso.<br>
<strong>Descrição das métricas utilizadas:</strong><br>
A métrica utilizada será a taxa de autenticações tratadas corretamente pelo sistema.<br>
Será calculada da seguinte forma:<br>
Taxa de autenticação correta = (tentativas de login tratadas corretamente / total de tentativas de login executadas) × 100<br>
O sistema será considerado satisfatório nesse atributo se 100% dos logins válidos retornarem token JWT e identificador do usuário, e 100% dos logins inválidos forem recusados com resposta HTTP adequada.<br>
<strong>Ferramentas ou procedimentos de medição:</strong><br>
Será utilizado o Postman para executar requisições na rota POST /login com diferentes cenários de autenticação.<br>
Devem ser testados os seguintes casos:<br>
POST /login com e-mail e senha válidos<br>
POST /login com e-mail inexistente<br>
POST /login com senha incorreta<br>
POST /login com e-mail em branco<br>
POST /login com senha em branco<br>
POST /login com e-mail e senha em branco<br>
O teste será considerado aprovado quando o login válido retornar HTTP 200, token JWT e dados do usuário, e quando os logins inválidos retornarem HTTP 401 para credenciais inválidas ou HTTP 400 para campos obrigatórios não preenchidos.<br>

### Responsabilização / Rastreabilidade (Accountability)
Grau em que as ações executadas no sistema podem ser associadas ao usuário autenticado.<br>
**Meta**: Garantir que as ações de cadastro, consulta e registro de histórico possam ser vinculadas ao usuário logado.<br>
**Critério mensurável**: 100% dos registros inseridos em medicamentos e histórico devem ser gravados com usuario_id igual ao id presente no token do usuário autenticado, e as consultas GET /medicamentos e GET /historico devem retornar somente os dados desse mesmo usuário.<br>
<strong>Descrição das métricas utilizadas:</strong><br>
A métrica utilizada será a taxa de rastreabilidade correta dos registros por usuário autenticado.<br>
Será calculada da seguinte forma:<br>
Taxa de rastreabilidade = (registros vinculados corretamente ao usuário autenticado / total de registros verificados) × 100<br>
O sistema será considerado satisfatório nesse atributo se 100% dos medicamentos e registros de histórico forem associados ao usuario_id do usuário logado, e se as consultas retornarem apenas dados pertencentes a esse mesmo usuário.<br>
<strong>Ferramentas ou procedimentos de medição:</strong><br>
Será utilizado o Postman para executar testes com dois usuários diferentes cadastrados no sistema.<br>
O procedimento consiste em cadastrar e autenticar dois usuários distintos, obtendo um token Bearer para cada um. Em seguida, cada usuário deverá cadastrar medicamentos e registrar situações de administração. Depois, serão realizadas consultas nas rotas:<br>
GET /medicamentos<br>
GET /historico<br>
GET /historico/:medicamentoId<br>
O teste será considerado aprovado quando cada usuário visualizar apenas os próprios medicamentos e registros de histórico, sem acesso aos dados cadastrados pelo outro usuário.<br>

## Compatibilidade(Compatibility)
A compatibilidade é um atributo relevante para o TaNaHora porque o sistema foi desenvolvido como uma aplicação web que depende da comunicação correta entre frontend, backend e banco de dados. Além disso, o sistema deve ser acessível em diferentes dispositivos e navegadores, incluindo ambiente Android, conforme previsto nos requisitos não funcionais do projeto. Dessa forma, a compatibilidade garante que o usuário consiga utilizar a plataforma sem falhas de integração ou de acesso em contextos de uso distintos.<br>

Consideram-se as seguintes subcaracterísticas da ISO 25010:<br>

### Interoperabilidade (Interoperability)
Grau em que o sistema pode trocar informações com outros produtos, sistemas ou componentes, utilizando corretamente os dados recebidos e enviados.<br>
**Meta**: Garantir a comunicação correta entre o frontend, a API do backend e o banco de dados.<br>
**Critério mensurável**:100% das respostas das rotas POST /usuarios, POST /login, POST /medicamentos, PUT /medicamentos/:id, DELETE /medicamentos/:id, GET /medicamentos, GET /notificacoes, POST /notificacoes/status, GET /historico, GET /historico/:medicamentoId e POST /recuperar-senha devem ser JSON válidos e compatíveis com o consumo dos scripts usuario.js, auth.js, medicamento.js, notificacao.js, historico.js e recuperar.js.<br>
<strong>Descrição das métricas utilizadas:</strong><br>
A métrica utilizada será a taxa de respostas compatíveis entre frontend e backend.<br>
Será calculada da seguinte forma:<br>
Taxa de compatibilidade = (respostas JSON válidas e compatíveis / total de respostas testadas) × 100<br>
O sistema será considerado satisfatório nesse atributo se 100% das rotas testadas retornarem respostas em JSON válido e com campos compatíveis com o consumo dos scripts do frontend.<br>
<strong>Ferramentas ou procedimentos de medição:</strong><br>
Será utilizado o Postman para enviar requisições às rotas da API e verificar se as respostas retornam JSON válido, status HTTP adequado e campos esperados pelo frontend.<br>
As rotas avaliadas serão:<br>
POST /usuarios<br>
POST /login<br>
POST /medicamentos<br>
PUT /medicamentos/:id<br>
DELETE /medicamentos/:id<br>
GET /medicamentos<br>
GET /notificacoes<br>
POST /notificacoes/status<br>
GET /historico<br>
GET /historico/:medicamentoId<br>
POST /recuperar-senha<br>
Em cada requisição, será verificado se a resposta pode ser interpretada corretamente pelos scripts usuario.js, auth.js, medicamento.js, notificacao.js, historico.js e recuperar.js, sem erro de comunicação entre frontend, backend e banco de dados.<br>

### Coexistência (Co-existence)
Grau em que o sistema consegue executar suas funções em um ambiente compartilhado com outros produtos ou recursos, sem causar impactos negativos.<br>
**Meta**: Garantir que a aplicação funcione corretamente em ambiente web comum, sem conflitos de execução com o navegador ou com outras abas abertas.<br>
**Critério mensurável**: O sistema deve permanecer funcional em pelo menos dois navegadores, Chrome e Edge, executando as páginas index.html, cadastro.html, medicamentos.html, notificacoes.html e historico.html, sem quebra dos scripts ou das requisições para http://localhost:3000.<br>
<strong>Descrição das métricas utilizadas:</strong><br>
A métrica utilizada será a taxa de funcionamento das páginas principais em diferentes navegadores.<br>
Será calculada da seguinte forma:<br>
Taxa de funcionamento = (páginas executadas corretamente / total de páginas testadas) × 100<br>
O sistema será considerado satisfatório nesse atributo se 100% das páginas index.html, cadastro.html, medicamentos.html, notificacoes.html e historico.html forem carregadas corretamente no Chrome e no Edge, sem erro visual, falha de script ou interrupção nas requisições para http://localhost:3000/.<br>
<strong>Ferramentas ou procedimentos de medição:</strong><br>
Será utilizado o Robot Framework com SeleniumLibrary para abrir as páginas principais do sistema nos navegadores Chrome e Edge e verificar se os elementos essenciais de cada tela estão disponíveis.<br>
O procedimento consiste em acessar index.html, cadastro.html, medicamentos.html, notificacoes.html e historico.html em cada navegador, validando o carregamento da página, a presença dos campos, botões e menus principais, além da ausência de erros que impeçam o uso da aplicação.<br>
O Katalon Recorder pode ser utilizado como apoio para gravar os fluxos de navegação no navegador e auxiliar na criação dos testes com Robot Framework e SeleniumLibrary.<br>

## Eficiência de Desempenho (Performance Efficiency)
A eficiência de desempenho é um atributo relevante para o TaNaHora porque o sistema precisa responder rapidamente às ações do usuário, especialmente nas operações mais frequentes, como login, cadastro de medicamentos, consulta ao histórico e carregamento das notificações. Como o sistema é usado para acompanhamento de medicamentos, atrasos excessivos podem comprometer a experiência do usuário e reduzir a confiabilidade da aplicação no uso diário.<br>
<br>
Consideram-se as seguintes subcaracterísticas da ISO 25010:<br>

### Comportamento temporal (Time behaviour)
Grau em que o tempo de resposta e o throughput do sistema atendem aos requisitos durante a execução de suas funções.<br>
**Meta**: Garantir respostas rápidas nas principais interações da aplicação.<br>
**Critério mensurável**:POST /login deve responder em até 2000 ms; POST /usuarios em até 3000 ms; POST /medicamentos em até 3000 ms; GET /notificacoes em até 3000 ms; GET /historico em até 3000 ms.<br>
<strong>Descrição das métricas utilizadas:</strong><br>
A métrica utilizada será o tempo de resposta das principais rotas da API.<br>
Será calculada a média de tempo de resposta de cada rota testada, considerando o intervalo entre o envio da requisição e o recebimento da resposta pelo sistema.<br>
O sistema será considerado satisfatório nesse atributo se as rotas atenderem aos seguintes limites:<br>
POST /login: até 2000 ms<br>
POST /usuarios: até 3000 ms<br>
POST /medicamentos: até 3000 ms<br>
GET /notificacoes: até 3000 ms<br>
GET /historico: até 3000 ms<br>
<strong>Ferramentas ou procedimentos de medição:</strong><br>
Será utilizado o Apache JMeter para executar requisições às principais rotas da API e registrar o tempo de resposta de cada uma.<br>
O procedimento consiste em configurar requisições para POST /login, POST /usuarios, POST /medicamentos, GET /notificacoes e GET /historico, utilizando dados válidos e token de autenticação quando necessário.<br>
Ao final da execução, serão analisados os tempos médios e máximos de resposta para verificar se permanecem dentro dos limites definidos.<br>

### Utilização de recursos (Resource utilization)
Grau em que o sistema utiliza de forma adequada os recursos disponíveis durante sua execução.<br>
**Meta**: manter consumo de recursos dentro de limites aceitáveis durante as operações principais do sistema.<br>
**Critério mensurável**: Durante a execução de 100 requisições consecutivas distribuídas entre POST /login, POST /usuarios, POST /medicamentos, GET /medicamentos, GET /notificacoes e GET /historico, o uso de memória do processo Node não deve crescer mais de 20% em relação ao valor inicial, e o backend deve manter taxa de sucesso mínima de 95%.<br>
<strong>Descrição das métricas utilizadas:</strong><br>
A métrica utilizada será a variação do consumo de memória do processo Node.js durante a execução repetida das operações principais do sistema.<br>
Será calculada da seguinte forma:<br>
Variação de memória = ((memória final - memória inicial) / memória inicial) × 100<br>
Também será medida a taxa de sucesso das requisições executadas no teste.<br>
Taxa de sucesso = (requisições bem-sucedidas / total de requisições executadas) × 100<br>
O sistema será considerado satisfatório nesse atributo se, após 100 requisições consecutivas distribuídas entre POST /login, POST /usuarios, POST /medicamentos, GET /medicamentos, GET /notificacoes e GET /historico, o consumo de memória do backend não aumentar mais de 20% em relação ao valor inicial e a taxa de sucesso das requisições for de pelo menos 95%.<br>
<strong>Ferramentas ou procedimentos de medição:</strong><br>
Será utilizado o Apache JMeter para executar 100 requisições consecutivas distribuídas entre as rotas principais da API.<br>
Durante o teste, será acompanhado o consumo de memória do processo Node.js pelo Gerenciador de Tarefas do sistema operacional ou por comando no terminal.<br>
Ao final da execução, serão comparados o consumo inicial e final de memória, além da quantidade de requisições concluídas com sucesso e falha no relatório do JMeter.<br>

### Capacidade (Capacity)
Grau em que o sistema suporta um número adequado de operações ou usuários simultâneos.<br>
**Meta**: Suportar uso concorrente sem queda crítica de desempenho.<br>
**Critério mensurável**: O sistema deve suportar 100 usuários simultâneos executando login, consulta de medicamentos e consulta de histórico por 5 minutos, mantendo taxa de erro inferior a 5% nas respostas esperadas.<br>
<strong>Descrição das métricas utilizadas:</strong><br>
A métrica utilizada será a taxa de erro durante o uso simultâneo do sistema.<br>
Será calculada da seguinte forma:<br>
Taxa de erro = (requisições com erro / total de requisições executadas) × 100<br>
O sistema será considerado satisfatório nesse atributo se, durante 5 minutos de teste com 100 usuários simultâneos, a taxa de erro permanecer inferior a 5% nas operações de login, consulta de medicamentos e consulta de histórico.<br>
<strong>Ferramentas ou procedimentos de medição:</strong><br>
Será utilizado o Apache JMeter para simular 100 usuários simultâneos acessando as principais operações do sistema.<br>
O plano de teste deverá executar requisições para:<br>
POST /login<br>
GET /medicamentos<br>
GET /historico<br>
Durante o teste, serão observados o total de requisições executadas, a quantidade de erros retornados, o tempo médio de resposta e a estabilidade do backend durante o período de 5 minutos.<br>

## Adequação Funcional (Functional Suitability)
A adequação funcional é um atributo essencial para o TaNaHora, pois representa a capacidade do sistema de fornecer funcionalidades que atendam às necessidades dos usuários e aos objetivos do projeto. Como o sistema foi desenvolvido para auxiliar no gerenciamento e acompanhamento da administração de medicamentos, é fundamental que suas funcionalidades operem corretamente e forneçam resultados consistentes aos usuários.<br>

Consideram-se as seguintes subcaracterísticas da ISO 25010:<br>

### Completude Funcional (Functional Completeness)
Grau em que o conjunto de funcionalidades cobre todas as tarefas e objetivos especificados para os usuários.<br>
**Meta:** Garantir que todas as funcionalidades definidas nos requisitos do sistema estejam implementadas e disponíveis para uso.<br>
**Critério mensurável:** 100% dos requisitos funcionais RF1 a RF5 devem estar implementados e acessíveis nas telas cadastro.html, index.html, medicamentos.html, notificacoes.html e historico.html.<br>
<strong>Descrição das métricas utilizadas:</strong><br>
A métrica utilizada será a taxa de requisitos funcionais implementados e acessíveis no sistema.<br>
Será calculada da seguinte forma:<br>
Taxa de completude funcional = (requisitos funcionais implementados / total de requisitos funcionais definidos) × 100<br>
O sistema será considerado satisfatório nesse atributo se 100% dos requisitos funcionais RF1 a RF5 estiverem implementados e acessíveis pelas telas correspondentes: cadastro.html, index.html, medicamentos.html, notificacoes.html e historico.html.<br>
<strong>Ferramentas ou procedimentos de medição:</strong><br>
Será utilizado o Robot Framework com SeleniumLibrary para verificar se as funcionalidades principais estão acessíveis pela interface do sistema.<br>
O procedimento consiste em validar se o usuário consegue acessar e executar os fluxos relacionados aos requisitos funcionais:<br>
RF1 - cadastro de medicamento pela tela medicamentos.html<br>
RF2 - cadastro de usuário pela tela cadastro.html<br>
RF3 - login pela tela index.html<br>
RF4 - visualização de notificações pela tela notificacoes.html<br>
RF5 - consulta ao histórico pela tela historico.html<br>
Cada requisito será considerado implementado quando sua tela correspondente estiver acessível e permitir a execução da funcionalidade prevista.<br>

### Correção Funcional (Functional Correctness)
Grau em que o sistema fornece resultados corretos e precisos para as funcionalidades executadas.<br>
**Meta:** Garantir que as funcionalidades produzam resultados consistentes com as regras de negócio definidas.<br>
**Critério mensurável:** Pelo menos 95% dos casos de teste derivados dos critérios de aceitação dos RF1 a RF5 devem retornar exatamente as mensagens esperadas pelo sistema, como Todos os campos obrigatórios devem ser preenchidos, E-mail e senha são obrigatórios, Medicamento cadastrado com sucesso, Status registrado com sucesso e Nenhum registro de administração encontrado.<br>
<strong>Descrição das métricas utilizadas:</strong><br>
A métrica utilizada será a taxa de acerto dos resultados esperados nos casos de teste funcionais.<br>
Será calculada da seguinte forma:<br>
Taxa de correção funcional = (casos de teste com resultado esperado / total de casos de teste executados) × 100<br>
O sistema será considerado satisfatório nesse atributo se pelo menos 95% dos casos de teste derivados dos critérios de aceitação dos RF1 a RF5 retornarem corretamente as mensagens, respostas e comportamentos esperados.<br>
<strong>Ferramentas ou procedimentos de medição:</strong><br>
Será utilizado o Postman para testar as rotas da API relacionadas aos requisitos funcionais RF1 a RF5, verificando se cada operação retorna o status HTTP, a mensagem e os dados esperados.<br>
O procedimento consiste em executar casos de teste para cadastro de usuário, login, cadastro de medicamento, registro de status da medicação e consulta ao histórico, validando mensagens como:<br>
Todos os campos obrigatórios devem ser preenchidos<br>
E-mail e senha são obrigatórios<br>
Medicamento cadastrado com sucesso<br>
Status registrado com sucesso<br>
Nenhum registro de administração encontrado<br>
Cada teste será considerado aprovado quando a resposta obtida for igual ao comportamento esperado definido nos critérios de aceitação dos requisitos funcionais.<br>

### Adequação Funcional (Functional Appropriateness)
Grau em que as funcionalidades facilitam o cumprimento das tarefas e objetivos dos usuários.<br>
**Meta:** Permitir que os usuários realizem as principais operações do sistema de forma eficiente e sem procedimentos desnecessários.<br>
**Critério mensurável:** O usuário deve conseguir executar cadastro, login, cadastro de medicamento, consulta de notificações e consulta de histórico por meio dos botões e menus visíveis da interface, sem precisar de manual externo e com no máximo 2 interações de navegação para acessar cada funcionalidade principal.<br>
<strong>Descrição das métricas utilizadas:</strong><br>
A métrica utilizada será a taxa de conclusão dos fluxos principais pela interface do sistema.<br>
Será calculada da seguinte forma:<br>
Taxa de conclusão = (fluxos concluídos com sucesso / total de fluxos testados) × 100<br>
O sistema será considerado satisfatório nesse atributo se 100% dos fluxos principais puderem ser executados pela interface, sem necessidade de comandos externos ou consulta a manual.<br>
<strong>Ferramentas ou procedimentos de medição:</strong><br>
Será utilizado o Robot Framework com SeleniumLibrary para executar os fluxos principais pela interface do sistema.<br>
O procedimento consiste em acessar as páginas do sistema e validar se o usuário consegue realizar as seguintes ações por meio de botões, campos e menus visíveis:<br>
Cadastro de usuário em cadastro.html<br>
Login em index.html<br>
Cadastro de medicamento em medicamentos.html<br>
Consulta de notificações em notificacoes.html<br>
Consulta de histórico em historico.html<br>
Cada fluxo será considerado aprovado se puder ser concluído com sucesso e se a funcionalidade principal estiver acessível com no máximo 2 interações de navegação a partir da tela correspondente.<br>
O Katalon Recorder pode ser utilizado como apoio para gravar os passos realizados na interface e auxiliar na criação dos testes automatizados com Robot Framework e SeleniumLibrary.<br>

## Capacidade de Interação (Interaction Capability)
A capacidade de interação é um atributo relevante para o TaNaHora porque o sistema foi pensado para ser utilizado por pacientes, cuidadores e familiares, incluindo usuários que podem ter diferentes níveis de familiaridade com tecnologia. Dessa forma, a interface precisa ser clara, fácil de compreender e simples de operar, reduzindo erros durante o uso e facilitando a realização das tarefas principais do sistema.<br>
<br>
Consideram-se as seguintes subcaracterísticas da ISO 25010:<br>

### Reconhecibilidade da Adequação (Appropriateness Recognizability)
Grau em que o usuário consegue perceber se o sistema é apropriado para suas necessidades.<br>
**Meta:** Tornar evidente, desde o primeiro acesso, que o sistema foi desenvolvido para organização e acompanhamento de medicamentos.<br>
**Critério mensurável:** 100% das telas principais (index.html, cadastro.html, medicamentos.html, notificacoes.html e historico.html) devem apresentar título e subtítulo coerentes com sua função, deixando explícito ao usuário o propósito da página logo no carregamento.<br>
<strong>Descrição das métricas utilizadas:</strong><br>
A métrica utilizada será a taxa de telas com identificação clara de finalidade.<br>
Será calculada da seguinte forma:<br>
Taxa de identificação clara = (telas com título, subtítulo ou elementos coerentes com sua função / total de telas avaliadas) × 100<br>
O sistema será considerado satisfatório nesse atributo se 100% das telas principais apresentarem informações visuais que permitam ao usuário reconhecer rapidamente a finalidade da página.<br>
<strong>Ferramentas ou procedimentos de medição:</strong><br>
Será utilizado o Robot Framework com SeleniumLibrary para abrir as telas index.html, cadastro.html, medicamentos.html, notificacoes.html e historico.html e verificar a presença de títulos, subtítulos, menus, botões ou textos que indiquem claramente a função de cada página.<br>
O procedimento consiste em validar se a tela de login identifica o acesso ao sistema, se a tela de cadastro indica criação de usuário, se a tela de medicamentos indica cadastro/gerenciamento de medicamentos, se a tela de notificações indica avisos de medicamentos e se a tela de histórico indica consulta de registros de administração.<br>
O teste será considerado aprovado quando cada tela apresentar elementos textuais coerentes com sua finalidade logo no carregamento.<br>

### Aprendibilidade (Learnability)
Grau em que as funções do sistema podem ser aprendidas com facilidade pelos usuários.<br>
**Meta:** Permitir que novos usuários compreendam rapidamente como utilizar o sistema.<br>
**Critério mensurável:** Um usuário novo deve conseguir concluir o cadastro de usuário e o cadastro de medicamento em até 3 minutos, sem recorrer a documentação externa.<br>
<strong>Descrição das métricas utilizadas:</strong><br>
A métrica utilizada será o tempo necessário para um usuário novo concluir os fluxos básicos do sistema.<br>
Será calculada da seguinte forma:<br>
Tempo total de aprendizado = horário de conclusão do fluxo - horário de início do fluxo<br>
O sistema será considerado satisfatório nesse atributo se o usuário conseguir realizar o cadastro de usuário e o cadastro de medicamento em até 3 minutos, sem consultar documentação externa.<br>
<strong>Ferramentas ou procedimentos de medição:</strong><br>
Será utilizado o Robot Framework com SeleniumLibrary para simular o uso da interface no navegador.<br>
O procedimento consiste em acessar cadastro.html, preencher nome, e-mail e senha, concluir o cadastro, realizar login em index.html e, em seguida, acessar medicamentos.html para cadastrar um medicamento informando nome, dosagem, intervalo e horário inicial.<br>
Durante o teste, será medido o tempo total gasto para concluir o fluxo e verificado se as telas, campos e botões necessários estão claros e acessíveis ao usuário.<br>

### Operabilidade (Operability)
Grau em que o sistema possui atributos que facilitam seu uso e controle.<br>
**Meta:** Garantir navegação simples e execução intuitiva das ações mais importantes.<br>
**Critério mensurável:** As ações principais do sistema devem estar disponíveis em no máximo 2 cliques a partir da tela correspondente, por meio de botões e menus claramente visíveis.<br>

### Proteção contra Erros do Usuário (User Error Protection)
Grau em que o sistema protege o usuário contra erros de operação.<br>
**Meta:** Evitar que dados obrigatórios sejam enviados de forma incompleta ou incorreta.<br>
**Critério mensurável:** O sistema deve impedir 100% das submissões incompletas nos seguintes casos: cadastro.html sem nome, e-mail ou senha; index.html sem e-mail ou senha; medicamentos.html sem nome, dosagem, intervalo ou horaInicio; recuperar-senha.html sem e-mail; e POST /notificacoes/status sem medicamentoId ou status válido.<br>

### Assistência ao Usuário (User Assistance)
Grau em que o sistema oferece apoio para que o usuário consiga atingir seus objetivos.<br>
**Meta:** Fornecer mensagens claras de orientação e retorno durante a execução das tarefas.<br>
**Critério mensurável:** 100% das operações principais — cadastro, login, cadastro/edição/exclusão de medicamento, consulta de notificações, consulta de histórico e recuperação de senha — devem exibir mensagem de retorno visível ao usuário, seja em #mensagem ou em toast.<br>
<strong>Descrição das métricas utilizadas:</strong><br>
A métrica utilizada será a taxa de retorno visual ao usuário nas operações principais do sistema.<br>
Será calculada da seguinte forma:<br>
Taxa de retorno visual = (operações com mensagem exibida / total de operações testadas) × 100<br>
O sistema será considerado satisfatório nesse atributo se 100% das operações principais exibirem uma mensagem clara de sucesso, erro ou validação ao usuário, utilizando o campo #mensagem ou o sistema de toast.<br>
<strong>Ferramentas ou procedimentos de medição:</strong><br>
Será utilizado o Robot Framework com SeleniumLibrary para executar as principais ações pela interface do sistema e verificar se as mensagens de retorno são exibidas corretamente.<br>
O procedimento consiste em realizar cadastro de usuário, login, cadastro de medicamento, edição de medicamento, exclusão de medicamento, consulta de notificações, consulta de histórico e recuperação de senha, validando se após cada ação aparece uma mensagem visível ao usuário.<br>
As mensagens esperadas incluem retornos como “Cadastro realizado com sucesso”, “E-mail e senha são obrigatórios”, “Medicamento cadastrado com sucesso”, “Medicamento removido com sucesso” e mensagens de erro ou validação quando a operação não puder ser concluída.<br>

### Autoexplicatividade (Self-descriptiveness)
Grau em que o sistema apresenta informações suficientes para tornar suas funcionalidades imediatamente compreensíveis.<br>
**Meta:** Fazer com que o usuário entenda a função de cada tela e ação sem depender de manual externo.<br>
**Critério mensurável:** 100% dos botões, links, menus e campos das telas principais devem possuir rótulos que deixem clara sua função, como Entrar, Cadastrar, Remédios, Avisos, Histórico, Sair, Enviar Link, Tomado, Pular, Salvar Alterações e Cancelar.<br>
<strong>Descrição das métricas utilizadas:</strong><br>
A métrica utilizada será a taxa de elementos da interface com rótulos esperados e identificáveis.<br>
Será calculada da seguinte forma:<br>
Taxa de autoexplicatividade = (elementos com rótulo esperado encontrado / total de elementos avaliados) × 100<br>
O sistema será considerado satisfatório nesse atributo se 100% dos botões, links, menus e campos das telas principais apresentarem textos ou placeholders que indiquem sua função, como Entrar, Cadastrar, Remédios, Avisos, Histórico, Sair, Enviar Link, Tomado, Pular, Salvar Alterações e Cancelar.<br>
<strong>Ferramentas ou procedimentos de medição:</strong><br>
Será utilizado o Robot Framework com SeleniumLibrary para acessar as telas principais do sistema e validar automaticamente a presença dos rótulos esperados nos elementos da interface.<br>
O procedimento consiste em abrir as páginas index.html, cadastro.html, medicamentos.html, notificacoes.html, historico.html e recuperar-senha.html, verificando se os botões, links, menus e campos possuem textos ou placeholders coerentes com sua finalidade.<br>
O teste será considerado aprovado quando todos os elementos avaliados forem localizados com os rótulos esperados, sem ausência de identificação ou texto genérico que prejudique o entendimento da ação pelo usuário.<br>