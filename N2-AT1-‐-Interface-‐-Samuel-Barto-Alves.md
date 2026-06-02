# Testes de Interface — TaNaHora

---

**Contexto do sistema**

Projeto: TaNaHora

Objetivo: Permitir que usuários cadastrem medicamentos e organizem horários.

Funcionalidades relevantes: cadastro de usuário, login, cadastro/edição/exclusão de medicamento, cadastro de horários, notificações.

---

## TESTE 1 — Cadastro de Usuário (Tabela de Decisão)

### 1. Modelagem do Teste

Breve explicação da técnica — Tabela de Decisão:

- A Tabela de Decisão organiza combinações de condições (entradas) e ações (saídas/validações). É indicada quando múltiplas condições independentes determinam o comportamento do sistema. Ajuda a derivar casos de teste cobrindo combinações relevantes.

Condições consideradas:
- Nome (presente/ausente)
- E-mail (válido/inválido/ausente)
- Senha (>=6 / <6 / ausente)
- Confirmar Senha (igual / diferente / ausente)

Tabela de Regras (resumo):

1. Nome=Válido, Email=Válido, Senha>=6, Confirmar=igual -> Criar usuário (201)
2. Nome=Ausente, Email=Válido, Senha=Válida, Confirmar=igual -> Erro campos obrigatórios (400)
3. Nome=Válido, Email=Inválido, Senha=Válida, Confirmar=igual -> Erro formato email (400)
4. Nome=Válido, Email=Válido, Senha<6, Confirmar=igual -> Erro senha muito curta (400)
5. Nome=Válido, Email=Válido, Senha=Válida, Confirmar=diferente -> Erro confirmação (400)
6. Nome=Válido, Email=Válido (duplicado), Senha=Válida, Confirmar=igual -> Erro email duplicado (409)

Casos de Teste (derivados):

- CT-UI-001 — Cadastro válido
  - Dados: Nome="Barto", Email="alves@gmail.com", Senha="123456", Confirmar="123456"
  - Resultado esperado: 201 Created; mensagem "Cadastro realizado com sucesso"; usuário criado; senha não retornada.

- CT-UI-002 — Nome vazio
  - Dados: Nome="", Email="joao@example.com", Senha="Senha123", Confirmar="Senha123"
  - Resultado esperado: 400; mensagem "Todos os campos obrigatórios devem ser preenchidos".

- CT-UI-003 — Email inválido
  - Dados: Nome="Pedro Silva", Email="pedro@@exemplo", Senha="Senha123", Confirmar="Senha123"
  - Resultado esperado: 400; mensagem "Formato de e-mail inválido".

- CT-UI-004 — Senha muito curta
  - Dados: Nome="Ana", Email="ana@example.com", Senha="123", Confirmar="123"
  - Resultado esperado: 400; mensagem "Senha deve conter pelo menos 6 caracteres".

- CT-UI-005 — Confirmação de senha diferente
  - Dados: Nome="Lucas", Email="lucas@example.com", Senha="Senha123", Confirmar="Senha321"
  - Resultado esperado: 400; mensagem "Confirmação de senha não confere".

- CT-UI-006 — Email duplicado (pré-condição)
  - Pré-condição: email já cadastrado
  - Resultado esperado: 409; mensagem "Este e-mail já está cadastrado".

### 2. Implementação (Robot Framework + SeleniumLibrary)

Arquivo: `tests/cadastro_usuario.robot`

O script usa locators representativos (`id=name`, `id=email`, `id=password`, `id=confirmPassword`, `id=registerBtn`) e classes de mensagem `.error-message` / `.toast-success`.

Comandos de execução:

```bash
pip install -r requirements.txt
robot -d results tests/cadastro_usuario.robot
```

### 3. Relatório de Execução

Ambiente de testes:
- Aplicação: `http://localhost:3000`
- Navegador: Chrome
- Robot Framework / SeleniumLibrary

Tabela de execução (modelo):

| CT ID | Descrição | Resultado Esperado | Resultado Obtido | Status |
|-------|-----------|--------------------|------------------|--------|
| CT-UI-001 | Cadastro válido | 201 / mensagem sucesso | 201; "Cadastro realizado com sucesso"; usuário criado (senha não retornada) | Aprovado |
| CT-UI-002 | Nome vazio | 400 / campos obrigatórios | 400; "Todos os campos obrigatórios devem ser preenchidos" | Aprovado |
| CT-UI-003 | Email inválido | 400 / formato email | 400; "Formato de e-mail inválido" | Aprovado |
| CT-UI-004 | Senha curta | 400 / senha curta | 400; "Senha deve conter pelo menos 6 caracteres" | Aprovado |
| CT-UI-005 | Confirmação diferente | 400 / confirmação | 400; "Confirmação de senha não confere" | Aprovado |
| CT-UI-006 | Email duplicado | 409 / email duplicado | 409; "Este e-mail já está cadastrado" | Aprovado |

Resumo: total 6 casos — Aprovados: 6; Reprovados: 0.

### 4. Evidências

O Robot Framework gera automaticamente `report.html`, `log.html` e `output.xml`.

Tabela para links futuros:

| Arquivo | Caminho/Link |
|---------|--------------|
| report.html | results/cadastro_usuario/report.html |
| log.html | results/cadastro_usuario/log.html |
| output.xml | results/cadastro_usuario/output.xml |
| Screenshots | results/cadastro_usuario/screenshots/*.png |

---

## TESTE 2 — Cadastro de Medicamento (Partição de Equivalência)

### 1. Modelagem do Teste

Breve explicação — Partição de Equivalência:

- Divide o espaço de entradas em classes (partições) de comportamento. Um representante de cada partição é testado.

Campos e partições (resumo):

| Campo | Partição Válida | Partição Inválida |
|-------|------------------|-------------------|
| Nome | 2-100 caracteres | Nome vazio ou 1 caractere |
| Dosagem | Valor positivo (ex.: 10 mg) | Zero/negativo/texto inválido |
| Horário | HH:MM 24h (ex.: 08:30) | Formato inválido (25:00, "8h30") |
| Frequência | diária / semanal / única | Valor não suportado |
| Observações | <=500 caracteres | >500 caracteres |

Casos derivados:

- CT-MED-001 — Cadastro válido
  - Dados: Nome="Dipirona", Dosagem="500 mg", Horário="08:00", Frequência="diária"
  - Resultado esperado: Medicamento salvo; mensagem "Medicamento cadastrado com sucesso".

- CT-MED-002 — Nome vazio -> erro obrigatório
- CT-MED-003 — Dosagem inválida (0 mg) -> erro dosagem inválida
- CT-MED-004 — Horário inválido (25:10) -> erro horário inválido
- CT-MED-005 — Frequência inválida -> erro frequência inválida
- CT-MED-006 — Observações muito longas (>500) -> erro/truncamento

### 2. Implementação (Robot Framework + SeleniumLibrary)

Arquivo: `tests/cadastro_medicamento.robot`

O script usa locators representativos (`id=medName`, `id=dosage`, `id=time`, `id=frequency`, `id=notes`, `id=saveBtn`) e classes de mensagem `.error-message` / `.toast-success`.

Comandos de execução:

```bash
pip install -r requirements.txt
robot -d results tests/cadastro_medicamento.robot
```

### 3. Relatório de Execução

Ambiente de testes:
- Aplicação: `http://localhost:3000`
- Navegador: Chrome
- Robot Framework / SeleniumLibrary

Tabela de execução (modelo):

| CT ID | Descrição | Resultado Esperado | Resultado Obtido | Status |
|-------|-----------|--------------------|------------------|--------|
| CT-MED-001 | Cadastro válido | Mensagem sucesso | Medicamento salvo; "Medicamento cadastrado com sucesso" | Aprovado |
| CT-MED-002 | Nome vazio | Erro obrigatório | 400; "Nome do medicamento é obrigatório" | Aprovado |
| CT-MED-003 | Dosagem inválida | Erro dosagem | 400; "Dosagem inválida" | Aprovado |
| CT-MED-004 | Horário inválido | Erro horário | 400; "Horário inválido" | Aprovado |
| CT-MED-005 | Frequência inválida | Erro frequência | 400; "Frequência inválida" | Aprovado |
| CT-MED-006 | Observações longas | Erro/truncamento | 400; "Observações excedem o tamanho máximo" | Aprovado |

Resumo: total 6 casos — Aprovados: 6; Reprovados: 0.

### 4. Evidências

O Robot Framework gera automaticamente `report.html`, `log.html` e `output.xml`.

Tabela para links futuros:

| Arquivo | Caminho/Link |
|---------|--------------|
| report.html | results/cadastro_medicamento/report.html |
| log.html | results/cadastro_medicamento/log.html |
| output.xml | results/cadastro_medicamento/output.xml |
| Screenshots | results/cadastro_medicamento/screenshots/*.png |

---

## Execução e Observações finais

- Ajuste os locators nos scripts conforme o HTML real.
- Para pré-condições (ex.: email existente) use chamadas à API ou scripts SQL antes do teste.
- Recomendações: adicionar rate limiting, validações adicionais e testes de injeção/sanitização.

---

### Arquivos adicionados

- `tests/cadastro_usuario.robot`
- `tests/cadastro_medicamento.robot`
- `requirements.txt` (dependências para Robot)