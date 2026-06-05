# Documentação de Testes Automatizados - API TaNaHora

Esta wiki descreve o plano de testes, catálogo de casos de teste de aceite e de controle de falhas, bem como as instruções para execução dos testes automatizados desenvolvidos para a API do sistema **TaNaHora**.

---

## 🛠️ Tecnologias e Estrutura dos Testes

Os testes da API foram implementados utilizando:
* **Jest**: Framework de testes javascript para asserções e orquestração da execução.
* **Supertest**: Biblioteca para simular requisições HTTP nas rotas da API Express sem a necessidade de subir o servidor de rede real.
* **Banco de Dados em Memória (Mock)**: Para evitar que a execução dos testes altere ou delete os dados de desenvolvimento (`usuarios.json`, `medicamentos.json`, etc.), o mecanismo de leitura e escrita do banco de dados em arquivos foi mockado em tempo de execução. Isso garante que a base de dados seja limpa a cada teste e os arquivos físicos permaneçam intactos.

---

## 🚀 Como Executar os Testes

Para executar a suíte de testes de forma automatizada no ambiente do backend, siga as instruções abaixo:

1. Abra o terminal na pasta `backend` do projeto:
   ```bash
   cd backend
   ```
2. Instale as dependências de desenvolvimento (caso ainda não o tenha feito):
   ```bash
   npm install
   ```
3. Execute o comando de teste:
   ```bash
   npm test
   ```

---

## 📋 Catálogo de Casos de Teste

Abaixo estão detalhados os testes de aceite e testes de controle de falha implementados.

### 🟢 Testes de Aceite (Acceptance Tests)

#### **T8 - Edição do nome de um medicamento já cadastrado**
* **Objetivo**: Garantir que o sistema permite alterar o nome de um medicamento já cadastrado e que a alteração seja persistida com sucesso.
* **Entradas**: `PUT /medicamentos/1` com o corpo `{ "nome": "Paracetamol Alterado" }`.
* **Passos para reproduzir**:
  1. Efetuar o cadastro de um medicamento (Ex: "Paracetamol").
  2. Enviar uma requisição `PUT` para `/medicamentos/:id` com o novo nome.
  3. Enviar uma requisição `GET` para `/medicamentos/:id` e validar se o nome retornado é o novo.
* **Resultado Esperado**: Código HTTP `200 OK`, mensagem confirmando a atualização e o novo nome retornado na busca.
* **Código do Teste (Jest)**:
  ```javascript
  test('T8 - Edição do nome de um medicamento já cadastrado', async () => {
    const novoNome = "Paracetamol Alterado";

    const resPut = await request(app)
      .put(`/medicamentos/${medicamentoId}`)
      .set('Authorization', `Bearer ${token}`)
      .send({ nome: novoNome });

    expect(resPut.status).toBe(200);
    expect(resPut.body.mensagem).toBe("Medicamento atualizado com sucesso");
    expect(resPut.body.medicamento.nome).toBe(novoNome);

    const resGet = await request(app)
      .get(`/medicamentos/${medicamentoId}`)
      .set('Authorization', `Bearer ${token}`);

    expect(resGet.status).toBe(200);
    expect(resGet.body.nome).toBe(novoNome);
  });
  ```
* **Status**: ✅ **Passou**

---

#### **T9 - Edição do horário de um medicamento já cadastrado**
* **Objetivo**: Garantir que o sistema permite alterar a lista de horários de um medicamento cadastrado e que os novos alertas de horário reflitam essa alteração.
* **Entradas**: `PUT /medicamentos/1` com o corpo `{ "horarios": ["09:00", "17:00", "01:00"] }`.
* **Passos para reproduzir**:
  1. Efetuar a atualização dos horários de tomada de um medicamento através da rota `PUT`.
  2. Realizar uma consulta na rota de notificações `/notificacoes`.
  3. Validar se a notificação correspondente a esse medicamento lista os novos horários configurados.
* **Resultado Esperado**: Código HTTP `200 OK`, com a alteração refletindo na listagem dinâmica de alertas de horários.
* **Código do Teste (Jest)**:
  ```javascript
  test('T9 - Edição do horário de um medicamento já cadastrado', async () => {
    const novosHorarios = ["09:00", "17:00", "01:00"];

    const resPut = await request(app)
      .put(`/medicamentos/${medicamentoId}`)
      .set('Authorization', `Bearer ${token}`)
      .send({ horarios: novosHorarios });

    expect(resPut.status).toBe(200);

    const resGetNotif = await request(app)
      .get('/notificacoes')
      .set('Authorization', `Bearer ${token}`);

    expect(resGetNotif.status).toBe(200);
    const notificacao = resGetNotif.body.find(n => n.medicamentoId === medicamentoId);
    expect(notificacao).toBeDefined();
    expect(notificacao.horarios).toEqual(novosHorarios);
  });
  ```
* **Status**: ✅ **Passou**

---

#### **T24 - Tentar editar deixando campos obrigatórios vazios**
* **Objetivo**: Impedir que campos cruciais para a administração (nome, dosagem ou intervalo) sejam atualizados com valores vazios/nulos, preservando o valor anteriormente salvo.
* **Entradas**: `PUT /medicamentos/1` com o corpo `{ "nome": "" }`.
* **Passos para reproduzir**:
  1. Tentar fazer uma requisição `PUT` para alterar o nome de um medicamento passando uma string vazia `""`.
  2. Verificar se a API bloqueia a requisição.
  3. Buscar o medicamento e garantir que o nome antigo permanece salvo.
* **Resultado Esperado**: Código HTTP `400 Bad Request`, contendo a mensagem avisando que os campos não podem ser vazios. O banco de dados deve manter o dado original intacto.
* **Código do Teste (Jest)**:
  ```javascript
  test('T24 - Tentar editar deixando campos obrigatórios vazios', async () => {
    const resPut = await request(app)
      .put(`/medicamentos/${medicamentoId}`)
      .set('Authorization', `Bearer ${token}`)
      .send({ nome: "" });

    expect(resPut.status).toBe(400);
    expect(resPut.body.mensagem).toContain("não podem ser vazios");

    const resGet = await request(app)
      .get(`/medicamentos/${medicamentoId}`)
      .set('Authorization', `Bearer ${token}`);

    expect(resGet.status).toBe(200);
    expect(resGet.body.nome).toBe("Paracetamol"); // Mantém o nome anterior
  });
  ```
* **Status**: ✅ **Passou**

---

### 🔴 Testes de Falha (Fault Control Tests)

#### **TF10 - Teste de Caracteres Especiais no Nome (Scripts / XSS)**
* **Objetivo**: Evitar falhas de segurança do tipo Cross-Site Scripting (XSS) impedindo a inserção de tags HTML (`<script>`, `<div>`) no nome do medicamento.
* **Entradas**: `POST /medicamentos` ou `PUT /medicamentos/1` com `{ "nome": "<script>alert('XSS')</script>" }`.
* **Passos para reproduzir**:
  1. Tentar cadastrar um medicamento contendo `<script>` no nome.
  2. Tentar atualizar um medicamento cadastrado inserindo caracteres como `<` ou `>`.
* **Resultado Esperado**: Código HTTP `400 Bad Request`, com uma mensagem informando que o nome do medicamento contém caracteres inválidos, impedindo a injeção.
* **Código do Teste (Jest)**:
  ```javascript
  test('TF10 - Bloquear caracteres de script/XSS no nome do medicamento', async () => {
    const nomeInvalido = "<script>alert('XSS')</script>";

    const resPost = await request(app)
      .post('/medicamentos')
      .set('Authorization', `Bearer ${token}`)
      .send({
        nome: nomeInvalido,
        dosagem: "500mg",
        intervalo: "8",
        horarios: ["08:00"]
      });

    expect(resPost.status).toBe(400);
    expect(resPost.body.mensagem).toContain("caracteres inválidos");

    const resPut = await request(app)
      .put(`/medicamentos/${medicamentoId}`)
      .set('Authorization', `Bearer ${token}`)
      .send({ nome: nomeInvalido });

    expect(resPut.status).toBe(400);
  });
  ```
* **Status**: ✅ **Passou**

---

#### **TF18 - Teste de Atualização de Notificação Após Edição (Intervalo)**
* **Objetivo**: Validar se a alteração do intervalo de tempo entre doses é aplicada imediatamente e se a data/hora da **próxima dose** nas notificações/alertas é recalculada dinamicamente e com precisão baseada no novo intervalo.
* **Entradas**: `PUT /medicamentos/1` com `{ "intervalo": "4" }` após registrar uma tomada de dose.
* **Passos para reproduzir**:
  1. Registrar uma dose tomada pelo usuário.
  2. Consultar as notificações e verificar a próxima dose (deve ser `última dose + 8h`).
  3. Atualizar o intervalo do medicamento para `4` (horas).
  4. Consultar as notificações de novo e verificar se a próxima dose foi recalculada corretamente (passando a ser `última dose + 4h`).
* **Resultado Esperado**: A resposta de notificações deve recalcular dinamicamente o campo `proximaDose` com base no novo intervalo configurado.
* **Código do Teste (Jest)**:
  ```javascript
  test('TF18 - Recalcular a próxima dose das notificações após alterar o intervalo', async () => {
    const timestampDose = Date.now();
    
    // Simula tomada de dose
    mockDb['historico.json'] = [{
      id: 1,
      usuarioId: usuarioId,
      medicamentoId: medicamentoId,
      medicamento: "Paracetamol",
      data: new Date(timestampDose).toLocaleDateString(),
      hora: new Date(timestampDose).toLocaleTimeString(),
      timestamp: timestampDose,
      status: "Tomado"
    }];

    const resGet1 = await request(app)
      .get('/notificacoes')
      .set('Authorization', `Bearer ${token}`);

    expect(resGet1.status).toBe(200);
    const notif1 = resGet1.body.find(n => n.medicamentoId === medicamentoId);
    const proximaDoseEsperada1 = new Date(timestampDose + (8 * 60 * 60 * 1000));
    expect(notif1.proximaDose).toContain(proximaDoseEsperada1.toLocaleTimeString());

    // Altera intervalo de 8h para 4h
    await request(app)
      .put(`/medicamentos/${medicamentoId}`)
      .set('Authorization', `Bearer ${token}`)
      .send({ intervalo: "4" });

    // Consulta novamente
    const resGet2 = await request(app)
      .get('/notificacoes')
      .set('Authorization', `Bearer ${token}`);

    expect(resGet2.status).toBe(200);
    const notif2 = resGet2.body.find(n => n.medicamentoId === medicamentoId);
    const proximaDoseEsperada2 = new Date(timestampDose + (4 * 60 * 60 * 1000));
    expect(notif2.proximaDose).toContain(proximaDoseEsperada2.toLocaleTimeString());
  });
  ```
* **Status**: ✅ **Passou**

---

#### **TF19 - Teste de Validação na Edição de Medicamento (Valores Inválidos)**
* **Objetivo**: Garantir o controle de erros do sistema ao lidar com entradas de dados inconsistentes na edição de um medicamento (como números negativos ou IDs que não existem).
* **Entradas**: 
  1. `PUT /medicamentos/1` com `{ "intervalo": "-12" }`.
  2. `PUT /medicamentos/1` com `{ "intervalo": "oito" }`.
  3. `PUT /medicamentos/999` (ID de medicamento inexistente).
* **Passos para reproduzir**:
  1. Tentar passar um intervalo de horas negativo ou não numérico em uma requisição `PUT`.
  2. Tentar atualizar um ID de medicamento inexistente (ex: `999`).
* **Resultado Esperado**: Retorno de `400 Bad Request` para entradas de intervalo inválidas e `404 Not Found` para medicamentos que não existem no banco de dados.
* **Código do Teste (Jest)**:
  ```javascript
  test('TF19 - Validar intervalo inválido ou negativo e tentar alterar ID inexistente', async () => {
    // 1. Intervalo negativo
    const resNegativo = await request(app)
      .put(`/medicamentos/${medicamentoId}`)
      .set('Authorization', `Bearer ${token}`)
      .send({ intervalo: "-12" });

    expect(resNegativo.status).toBe(400);
    expect(resNegativo.body.mensagem).toContain("maior que zero");

    // 2. Intervalo não numérico
    const resTexto = await request(app)
      .put(`/medicamentos/${medicamentoId}`)
      .set('Authorization', `Bearer ${token}`)
      .send({ intervalo: "oito" });

    expect(resTexto.status).toBe(400);

    // 3. ID de medicamento não cadastrado
    const resInexistente = await request(app)
      .put('/medicamentos/999')
      .set('Authorization', `Bearer ${token}`)
      .send({ nome: "Qualquer" });

    expect(resInexistente.status).toBe(404);
    expect(resInexistente.body.mensagem).toContain("não encontrado");
  });
  ```
* **Status**: ✅ **Passou**
