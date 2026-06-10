# ⏰ TaNaHora - Roteiro de Apresentação e Guia de Estudos (N2 AT2)

Este guia foi elaborado para ajudar o grupo de 5 integrantes a se preparar, estudar e apresentar o projeto **TaNaHora** de forma descomplicada e estruturada dentro do tempo máximo de **15 minutos** (aproximadamente **3 minutos para cada integrante**). 

Para facilitar o estudo, o conteúdo está dividido em 5 partes lógicas. Cada integrante será responsável por uma parte, e cada slide contém o **conteúdo visual** e as **dicas de fala (o que dizer)**.

---

## 👥 Divisão das Falas do Grupo
*   **Membro 1 (Abertura, Concepção e Escopo):** Apresenta a ideia do projeto, objetivos gerais/específicos, a persona selecionada e a história de usuário (HU).
*   **Membro 2 (Engenharia de Requisitos e Qualidade):** Explica a Regra de Negócio principal, o Requisito Funcional com seu Critério de Aceitação e o Atributo de Qualidade definido no plano.
*   **Membro 3 (Análise de Riscos - FMEA):** Explica o conceito do FMEA no contexto do projeto, apresenta a Tabela/Matriz FMEA, foca em um modo de falha crítico e detalha a ação de controle adotada.
*   **Membro 4 (Técnicas de Modelagem de Testes):** Explica conceitualmente as três técnicas de modelagem de teste de caixa preta aplicadas no projeto: Partição de Equivalência (PE), Análise de Valor Limite (BVA) e Tabela de Decisão (TD).
*   **Membro 5 (Testes Práticos e Encerramento):** Demonstra a aplicação prática dos testes por meio de 1 caso de teste de API (Postman) e 1 de Interface (Robot Framework), detalhando a modelagem, a implementação em código e o resultado PASS, concluindo a apresentação.

---

## 📑 ROTEIRO E CONTEÚDO DOS SLIDES

### 🎙️ PARTE 1: Concepção do Projeto & Persona (Wellington)
*Tempo estimado: 3 minutos*

#### Slide 1: Abertura e Introdução
*   **Título:** TaNaHora - Sistema de Gerenciamento de Medicamentos
*   **Subtítulo:** Apresentação da Avaliação N2 AT2
*   **Conteúdo do Slide:** 
    *   *Desafio:* Auxiliar pacientes no controle diário de seus medicamentos, evitando esquecimentos e promovendo uma adesão rigorosa ao tratamento de saúde.
    *   *Nomes dos Integrantes:* [Inserir Nome 1], [Inserir Nome 2], [Inserir Nome 3], [Inserir Nome 4], [Inserir Nome 5].
*   **🗣️ O que falar:** 
    > *"Olá a todos, meu nome é [Seu Nome] e hoje nosso grupo vai apresentar o TaNaHora, uma aplicação desenvolvida para auxiliar pacientes no controle de seus medicamentos diários. O grande problema que resolvemos é o esquecimento e a falta de acompanhamento de tratamentos contínuos, algo que impacta diretamente a saúde de milhares de pessoas. Vamos apresentar como estruturamos a qualidade e os testes do sistema para garantir que ele seja totalmente confiável."*

#### Slide 2: Objetivos do Sistema
*   **Conteúdo do Slide:**
    *   **Objetivo Geral:** Oferecer uma plataforma web intuitiva baseada em Glassmorphism que permita o registro e acompanhamento rigoroso do consumo de medicamentos.
    *   **Objetivos Específicos:**
        1.  Desenvolver um fluxo de autenticação seguro para garantir a privacidade dos dados de saúde de cada paciente.
        2.  Implementar uma interface limpa e responsiva para a criação, leitura, atualização e exclusão (CRUD) de medicamentos.
        3.  Criar um painel de avisos automatizado com base nos horários cadastrados, permitindo registrar as doses como "Tomadas" ou "Puladas" para gerar um histórico confiável.
*   **🗣️ O que falar:**
    > *"O nosso Objetivo Geral é criar uma aplicação web que seja simples de usar, inclusive por pessoas com dificuldades tecnológicas. E nossos três objetivos específicos se dividem na segurança (com autenticação individual dos pacientes), na facilidade de gerenciar a lista de medicamentos (CRUD) e no registro ativo do histórico de administração — garantindo que o paciente ou seu médico saibam exatamente se a medicação foi tomada ou pulada."*

#### Slide 3: Persona e História de Usuário (User Story)
*   **Conteúdo do Slide:**
    *   **Persona:** *Dona Maria das Dores, 67 anos*. Aposentada, convive com hipertensão e diabetes. Precisa tomar 4 medicamentos diferentes por dia em horários espaçados. Tem pouca afinidade com interfaces complexas e costuma esquecer se já tomou ou não um remédio.
    *   **História de Usuário (User Story):**
        *   **Como** um paciente em tratamento contínuo (Dona Maria),
        *   **Eu quero** visualizar um painel diário simplificado com as próximas doses dos meus medicamentos e poder marcar cada dose como "Tomada" ou "Pulada",
        *   **Para que** eu tenha certeza se cumpri a prescrição médica sem o risco de esquecer ou tomar a dose em duplicidade.
*   **🗣️ O que falar:**
    > *"Para guiar o desenvolvimento do projeto, definimos a persona da Dona Maria das Dores. Ela representa o nosso usuário final: alguém que precisa de simplicidade extrema para não errar a dose diária. A nossa História de Usuário foca exatamente no quadro de avisos diário dela, onde com apenas um clique ela consegue atualizar o status da dose de forma visualmente clara e gerar seu histórico de forma automatizada."*

---

### 🎙️ PARTE 2: Regras de Negócio, Requisitos e Plano de Qualidade (Luiz)
*Tempo estimado: 3 minutos*

#### Slide 4: Regras de Negócio e Requisitos do Sistema
*   **Conteúdo do Slide:**
    *   **Regra de Negócio (RN01 - Segregação Multiusuário):** Um usuário autenticado só pode visualizar, cadastrar, editar ou excluir dados (medicamentos e histórico) associados ao seu próprio ID de usuário. O backend deve validar e extrair o ID do usuário diretamente do Token JWT ativo.
    *   **Requisito Funcional (RF03 - Cadastro de Medicamento):** O sistema deve permitir que o usuário adicione um novo medicamento informando o Nome, Dosagem, Intervalo (em horas) e o Horário de Início da primeira dose.
    *   **Critério de Aceitação (CA):** O formulário de cadastro de medicamentos só pode ser submetido com sucesso se todos os quatro campos estiverem preenchidos e a hora de início seguir o formato de 24 horas válido (HH:MM). Caso contrário, mensagens de erro visuais devem bloquear o envio.
*   **🗣️ O que falar:**
    > *"Meu nome é [Seu Nome], e vou falar sobre as regras e requisitos do sistema. A principal regra de negócio do TaNaHora é a segurança multiusuário. Garantimos que os dados de saúde sejam estritamente privados: o sistema usa um Token JWT gerado no login e valida todas as requisições de medicamentos. Para ilustrar os requisitos funcionais, temos o Cadastro de Medicamento. O critério de aceitação associado determina que os campos não podem estar em branco e que a hora do medicamento deve estar no formato padrão HH:MM, evitando erros nos cálculos de horários das doses subsequentes."*

#### Slide 5: Plano de Qualidade (Atributo de Qualidade)
*   **Conteúdo do Slide:**
    *   **Atributo de Qualidade Focado:** Confiabilidade (Tratamento de Dados Inconsistentes / Tolerância a Falhas).
    *   **Meta:** Alcançar 100% de consistência nas informações de medicamentos gravadas no banco de dados e impedir que dados corrompidos ou em branco cheguem ao backend.
    *   **Métrica:** 
        $$\text{Métrica} = \frac{\text{Número de cadastros com dados incompletos salvos}}{\text{Total de cadastros realizados}} = 0\%$$
    *   **Metodologia de Validação:** Execução de suítes de testes automatizados de API (Postman) e de interface (Robot Framework) cobrindo cenários com dados em branco e horários de início inválidos (ex: "25:99"). O sistema deve apresentar 100% de rejeição para requisições inválidas, retornando o código de erro HTTP 400 (Bad Request).
*   **🗣️ O que falar:**
    > *"No nosso Plano de Qualidade, destacamos o atributo de Confiabilidade. Como lidamos com a saúde do paciente, não podemos aceitar que um medicamento seja cadastrado sem nome ou com um intervalo que quebre a lógica da aplicação. Nossa meta é que zero cadastros incompletos cheguem ao banco de dados. Medimos isso monitorando se nossos formulários barram as entradas erradas no front e se a nossa API rejeita as requisições malformadas no back. Validamos essa confiabilidade simulando erros humanos via testes de software automatizados."*

---

### 🎙️ PARTE 3: Análise de Riscos - FMEA (Membro 3)
*Tempo estimado: 3 minutos*

#### Slide 6: O que é o FMEA do TaNaHora
*   **Conteúdo do Slide:**
    *   **Conceito FMEA:** Análise de Modos de Falha e Seus Efeitos (Failure Mode and Effects Analysis). É uma técnica preventiva usada para identificar riscos no software antes de sua liberação.
    *   **Cálculo do RPN (Risk Priority Number):** 
        $$\text{RPN} = \text{Severidade (S)} \times \text{Ocorrência (O)} \times \text{Detecção (D)}$$
        *(Notas de 1 a 10 para cada indicador).*
    *   **Foco Principal da Análise:** Proteger a saúde do paciente garantindo que alarmes de medicamentos nunca deixem de disparar por erros no banco de dados, falhas de validação de horário ou invasões de privacidade.
*   **🗣️ O que falar:**
    > *"Meu nome é [Seu Nome], e vou apresentar a nossa análise de riscos FMEA. O FMEA nos ajuda a mapear onde o software pode falhar, qual o impacto dessa falha no usuário final (que no nosso caso é a Dona Maria) e como podemos nos precaver. Calculamos o Nível de Prioridade de Risco, ou RPN, multiplicando a Severidade do impacto, a Ocorrência da falha e a nossa capacidade de Detecção. Nosso foco total foi mapear falhas críticas no cadastro e disparo das notificações de remédios."*

#### Slide 7: Tabela, Matriz FMEA e Modo de Falha Selecionado
*   **Conteúdo do Slide:**
    *   **Modo de Falha Crítico Selecionado:** O usuário digita uma hora de início inválida (ex: "25:99") ou fora do padrão de 24h, e o sistema aceita salvar no banco de dados.
    *   **Efeito da Falha:** O sistema falha no cálculo das próximas doses, trava a tela de notificações do paciente ou impede o disparo do alarme visual. O paciente deixa de tomar o medicamento de uso contínuo.
    *   **Severidade (S) = 8** (Alta, pois impacta diretamente a saúde do paciente).
    *   **Ocorrência (O) = 5** (Média, pois erros de digitação de hora em teclado numérico são comuns).
    *   **Detecção (D) = 4** (Moderada probabilidade de detecção manual, necessita de teste automatizado específico).
    *   **RPN Inicial = 160** (Risco Crítico - Necessita de ação mitigadora imediata).
    *   **Ação de Controle/Teste Adotada:** Implementar um validador Regex no backend e no frontend (`/^([01]\d|2[0-3]):[0-5]\d$/`) e criar um caso de teste de valor limite (BVA) testando entradas como "24:00" ou "25:99".
*   **🗣️ O que falar:**
    > *"Como exemplo prático de FMEA, mapeamos o risco de o paciente cadastrar uma hora inicial inválida no formulário. Se o sistema aceitar uma entrada como '25:99', o backend não conseguirá calcular as próximas doses. O RPN calculado foi de 160, o que representa uma zona de risco alto. Como ação mitigadora, nós implementamos um validador de formato de hora estrito no backend e blindamos o frontend com testes automatizados de valor limite, garantindo que qualquer entrada fora do intervalo de 00:00 a 23:59 seja imediatamente bloqueada."*

---

### 🎙️ PARTE 4: Técnicas de Modelagem de Testes (Saymon)
*Tempo estimado: 3 minutos*

#### Slide 8: Modelagem 1 - Particionamento de Equivalência (PE)
*   **Conteúdo do Slide:**
    *   **Conceito de PE:** Divisão das entradas do sistema em grupos de dados que devem se comportar da mesma maneira, selecionando pelo menos um representante de cada grupo para os testes.
    *   **Aplicação no Endpoint `POST /usuarios`:**
        *   **Partição Válida (P3):** Dados obrigatórios válidos e e-mail não existente na base de dados $\rightarrow$ *Retorno esperado: 201 - Cadastro realizado com sucesso*.
        *   **Partição Inválida (P1):** Dados obrigatórios ausentes ou nulos no body (ex: nome vazio) $\rightarrow$ *Retorno esperado: 400 - Todos os campos obrigatórios devem ser preenchidos*.
        *   **Partição Inválida (P2):** E-mail duplicado já registrado no banco de dados $\rightarrow$ *Retorno esperado: 409 - Este e-mail já está cadastrado*.
*   **🗣️ O que falar:**
    > *"Meu nome é [Seu Nome], e vou detalhar a modelagem teórica dos nossos testes. Começamos com a técnica de Particionamento de Equivalência. Em vez de testarmos milhares de dados aleatórios, dividimos as entradas em grupos lógicos chamados partições. No cadastro de usuários, temos três partições claras: se os dados estão completos e o e-mail é novo (partição válida), se há campos vazios (partição inválida) e se o e-mail já existe no banco (outra partição inválida). Um teste para cada uma dessas três partições garante a cobertura de toda a lógica do endpoint."*

#### Slide 9: Modelagem 2 - Análise de Valor Limite (BVA)
*   **Conteúdo do Slide:**
    *   **Conceito de BVA (Boundary Value Analysis):** Técnica focada nos limites das partições de equivalência, onde a maioria dos defeitos de programação costuma se concentrar (erros de maior que $>$, menor que $<$, etc.).
    *   **Aplicação no Campo de Senha (Requisito: Mínimo 8 caracteres):**
        *   **Valor Limite Inferior (Inválido):** Senha com 7 caracteres $\rightarrow$ *Esperado: Erro "A senha deve possuir no mínimo 8 caracteres."*
        *   **Valor de Fronteira (Válido):** Senha com exatamente 8 caracteres $\rightarrow$ *Esperado: Sucesso no cadastro.*
        *   **Valor Limite Superior (Válido):** Senha com 9 caracteres $\rightarrow$ *Esperado: Sucesso no cadastro.*
*   **🗣️ O que falar:**
    > *"A segunda técnica utilizada foi a Análise de Valor Limite, ou BVA. Sabemos que a maioria dos erros de programação acontecem nas bordas das validações — como usar 'menor' ao invés de 'menor ou igual'. Aplicamos isso na validação de tamanho mínimo da senha de acesso do paciente. Para a regra de mínimo de 8 caracteres, testamos as fronteiras exatas: uma senha de 7 caracteres (que deve falhar), uma senha de 8 caracteres (que está no limite e deve passar) e uma de 9 caracteres (que deve passar com sucesso)."*

#### Slide 10: Modelagem 3 - Tabela de Decisão (TD)
*   **Conteúdo do Slide:**
    *   **Conceito de TD:** Técnica ideal para testar combinações complexas de entradas que disparam diferentes ações ou comportamentos do sistema.
    *   **Aplicação no Cadastro de Medicamentos (`medicamentos.html`):**
        *   Se o Nome do medicamento estiver vazio $\rightarrow$ *Rejeita (Nome obrigatório).*
        *   Se a Dosagem estiver vazia $\rightarrow$ *Rejeita (Dosagem obrigatória).*
        *   Se o Intervalo estiver vazio $\rightarrow$ *Rejeita (Intervalo obrigatório).*
        *   Se a Hora de Início for inválida (ex: "25:99") $\rightarrow$ *Rejeita (Hora de início inválida).*
        *   Se todas as 4 condições forem verdadeiras/válidas $\rightarrow$ *Cadastra Medicamento com sucesso.*
*   **🗣️ O que falar:**
    > *"Por fim, a Tabela de Decisão é a técnica que usamos para formular regras de negócios combinatórias. Na tela de medicamentos, o cadastro depende da combinação de quatro dados preenchidos corretamente: Nome, Dosagem, Intervalo e Horário Inicial. Nossa tabela de decisão mapeia as combinações possíveis e define as ações automáticas correspondentes, garantindo que o sistema bloqueie o envio caso alguma dessas condições não seja atendida."*

---

### 🎙️ PARTE 5: Testes Práticos de API e Interface (Membro 5) (Samuel)
*Tempo estimado: 3 minutos*

#### Slide 11: Teste Prático 1 - API (Postman)
*   **Conteúdo do Slide:**
    *   **Modelagem (PE):** Teste do fluxo válido do cadastro de usuário (`POST /usuarios`) contra a partição de dados novos.
    *   **Implementação em Código (Postman Tests):**
        ```javascript
        // Verifica o código de status HTTP retornado pelo backend
        pm.test("Status code deve ser 201", function () {
            pm.response.to.have.status(201); // Esperado: HTTP 201 Created
        });

        // Valida se a mensagem de sucesso está correta no JSON
        pm.test("Mensagem de sucesso de cadastro", function () {
            var json = pm.response.json(); // Converte corpo da resposta para objeto
            pm.expect(json.mensagem).to.eql("Cadastro realizado com sucesso");
        });
        ```
    *   **Resultado do Teste:** **PASS** (Aprovado). O endpoint respondeu com status 201 e a mensagem esperada em menos de 100ms.
*   **🗣️ O que falar:**
    > *"Meu nome é [Seu Nome], e vou demonstrar a execução prática dos nossos testes. Iniciamos testando o backend com o Postman. Na nossa modelagem do endpoint de cadastro de usuários, focamos na partição de cadastro válido. Implementamos scripts JavaScript nativos do Postman para verificar se o servidor retorna o status HTTP 201 de sucesso e valida a mensagem do JSON de resposta. Nos testes locais, obtivemos 100% de aprovação (status PASS), validando a lógica de gravação de dados do backend."*

#### Slide 12: Teste Prático 2 - Interface Web (Robot Framework)
*   **Conteúdo do Slide:**
    *   **Modelagem (Tabela de Decisão):** Caso CT09 - Cadastro completo e válido de medicamentos.
    *   **Implementação em Código (`medicamentos.robot`):**
        ```robot
        *** Test Cases ***
        CT09 — Cadastro de medicamento com sucesso
            [Setup]    Go To    ${URL}
            # Preenche o formulário com dados válidos
            Preencher Formulario De Medicamento    Paracetamol    500mg    8 horas    08:00
            Submeter Cadastro
            # Valida se a mensagem de sucesso aparece na tela do paciente
            Validar Mensagem    Medicamento cadastrado com sucesso.
        ```
    *   **Resultado do Teste:** **PASS** (Aprovado). O Robot abriu o navegador Chrome de forma automatizada, preencheu os inputs da interface web, enviou os dados e leu com sucesso a mensagem de validação na tela.
*   **🗣️ O que falar:**
    > *"Na interface gráfica, usamos o Robot Framework integrado ao Selenium para simular as ações exatas da nossa persona, a Dona Maria. O caso de teste CT09 realiza o cadastro do medicamento 'Paracetamol'. O script abre a página web, digita o nome do remédio, a dosagem, o intervalo e o horário inicial, clica no botão de cadastrar e aguarda a mensagem visual 'Medicamento cadastrado com sucesso.' O teste foi executado e aprovado com sucesso, demonstrando que toda a camada do frontend está conversando perfeitamente com a API."*

#### Slide 13: Conclusão
*   **Conteúdo do Slide:**
    *   **Resultados Finais das Suítes:**
        *   Testes de API (Postman): 10 casos executados, 10 aprovados (100% de sucesso).
        *   Testes de Interface (Robot Framework): 9 casos executados, 9 aprovados (100% de sucesso).
    *   **Conclusão Geral:** O sistema **TaNaHora** cumpre com êxito os critérios de qualidade e robustez definidos na concepção. As modelagens teóricas de PE, BVA e TD cobriram os pontos mais vulneráveis do software, blindando-o contra falhas operacionais e garantindo uma experiência segura para pacientes em tratamento de saúde.
*   **🗣️ O que falar:**
    > *"Para finalizar nossa apresentação, concluímos que a aplicação das técnicas de modelagem de teste de caixa preta se mostrou extremamente eficaz. Alcançamos uma taxa de 100% de aprovação em todos os testes rodados no backend e no frontend. Isso nos dá a segurança de que o TaNaHora está pronto para ser utilizado de maneira confiável pela Dona Maria e por qualquer outro paciente, garantindo integridade de dados e aderência estrita à prescrição médica. Agradecemos a atenção de todos e abrimos espaço para perguntas!"*

---

## 💡 Dicas de Ouro para a Apresentação
1.  **Atenção ao Tempo:** O tempo total é de **15 minutos**. Dividido por 5 pessoas, dá exatamente **3 minutos para cada**. Marquem um ensaio cronometrado antes da aula para ninguém estourar o tempo.
2.  **O foco é a Qualidade/Teste:** Lembrem-se da instrução do professor: *"A implementação do sistema não deve ser apresentada porque ela não será objeto de avaliação."* Não fiquem explicando o código-fonte em Node.js ou a estrutura do banco de dados. Apresentem os códigos dos **Testes** (JavaScript do Postman e Robot Framework), que são os itens que valem nota.
3.  **Fale com Confiança:** Use os textos descritos nos campos *"O que falar"* como base. Vocês podem ler ou usar como guia para um improviso estruturado.
