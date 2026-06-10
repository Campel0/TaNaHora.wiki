# 🗣️ Meu Roteiro Pessoal de Apresentação - TaNaHora

Este documento foi criado para guiar a sua parte na apresentação do projeto **TaNaHora**. Ele une as suas duas responsabilidades: a parte de abertura (Membro 1) e a apresentação técnica dos Testes Web com Tabela de Decisão e Robot Framework.

---

## 🎙️ PARTE 1: Abertura, Concepção e Escopo (Membro 1)
*Tempo estimado para esta parte: ~3 minutos*

### Slide 1: Abertura e Introdução
*   **Foco visual do slide:** O problema do esquecimento de remédios e os nomes do grupo.
*   **🗣️ O que você vai falar:** 
    > *"Olá a todos, meu nome é [Seu Nome] e hoje nosso grupo vai apresentar o TaNaHora, uma aplicação desenvolvida para auxiliar pacientes no controle de seus medicamentos diários. O grande problema que resolvemos é o esquecimento e a falta de acompanhamento de tratamentos contínuos, algo que impacta diretamente a saúde de milhares de pessoas. Vamos apresentar como estruturamos a concepção, a qualidade e os testes do sistema para garantir que ele seja totalmente confiável."*

### Slide 2: Objetivos do Sistema
*   **Foco visual do slide:** Objetivo Geral (plataforma intuitiva) e Específicos (autenticação, CRUD, painel de avisos).
*   **🗣️ O que você vai falar:**
    > *"O nosso Objetivo Geral é criar uma aplicação web que seja simples de usar, inclusive por pessoas com dificuldades tecnológicas. Nossos três objetivos específicos se dividem em: segurança com a autenticação individual dos pacientes; a facilidade de gerenciar a lista de medicamentos (operações de CRUD); e o registro ativo do histórico de administração — garantindo que o paciente ou o médico saibam exatamente se a medicação foi tomada ou pulada."*

### Slide 3: Persona e História de Usuário (User Story)
*   **Foco visual do slide:** Foto ilustrativa da Dona Maria, 67 anos, hipertensa e diabética + O fluxo "Como / Eu quero / Para que".
*   **🗣️ O que você vai falar:**
    > *"Para guiar o desenvolvimento, definimos a persona da Dona Maria das Dores. Ela representa o nosso usuário final: uma idosa que toma 4 remédios por dia e precisa de extrema simplicidade para não errar a dose. A nossa História de Usuário foca exatamente no quadro de avisos diário dela, onde com apenas um clique ela consegue atualizar o status da dose de forma visualmente clara e gerar seu histórico automatizado sem o risco de tomar o remédio em duplicidade."*

---

## 💻 PARTE 2: Apresentação dos Testes Web (Tabela de Decisão + Robot Framework)
*Como você foi o responsável por estruturar a modelagem e automação de interface, aqui está o roteiro para explicar o seu trabalho técnico.*

### Slide de Explicação Teórica: Tabela de Decisão
*   **Foco visual do slide:** Print da Tabela de Decisão do Cadastro de Usuários ou Medicamentos mostrando os cenários (CT01, CT02, etc.).
*   **🗣️ O que você vai falar:**
    > *"Além da concepção do projeto, fiquei responsável pela modelagem dos testes de interface (o frontend web). Para isso, utilizei a técnica de Tabela de Decisão. Essa técnica foi ideal porque nossos formulários de cadastro possuem várias regras combinadas: o nome é obrigatório, o email precisa ter formato válido, e a senha mínimo de 8 caracteres. Com a tabela de decisão, mapeamos não apenas o 'caminho feliz' do sistema, mas todas as combinações de falha que precisavam exibir alertas na tela do usuário."*

### Slide de Automação: Robot Framework e Resultados
*   **Foco visual do slide:** Print de um trecho de código `.robot` e o resumo do terminal mostrando os `PASS` dos testes.
*   **🗣️ O que você vai falar:**
    > *"Com a modelagem definida, desenvolvemos a automação desses testes de interface utilizando o Robot Framework em conjunto com a SeleniumLibrary. O robô foi programado para abrir o navegador, preencher os campos do formulário simulando o comportamento da Dona Maria, clicar nos botões de submissão e validar se a mensagem de erro ou sucesso aparecia na tela no tempo certo.*
    > 
    > *No total, executamos 9 casos de teste web: 4 cobrindo a tela de cadastro de usuários e 5 cobrindo o cadastro de medicamentos. Tivemos uma taxa de 100% de sucesso (status PASS) em todos os cenários. Isso nos garantiu, na prática, que o sistema barra de forma eficiente qualquer dado inconsistente antes mesmo dele chegar ao nosso backend."*

---

## 💡 Dicas para não se perder:
1. **Ensaie o tempo:** Tente ler essas falas cronometrando no seu celular. O ideal é que toda a sua fala dure em torno de 4 a 5 minutos (contando a parte de abertura e a parte de testes).
2. **Entenda o código (se perguntarem):** No Robot Framework, usamos `Input Text` para digitar nos campos, `Click Button` para enviar o formulário e `Wait Until Element Contains` para garantir que a mensagem de sucesso ou erro realmente apareceu na tela. Se o professor perguntar como você validou, mencione esses comandos.
3. **Mantenha a calma:** O roteiro flui de forma natural (Abertura -> Público Alvo -> Como garantimos que funciona para esse público testando a tela). 
