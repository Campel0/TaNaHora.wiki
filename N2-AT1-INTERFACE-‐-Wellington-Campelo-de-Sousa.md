# Modelagem de Teste Web — Tabela de Decisão

Este documento apresenta a modelagem de testes funcionais para o frontend web do sistema **TaNaHora** utilizando a técnica de **Tabela de Decisão (Decision Table Testing)**. 

A técnica mapeia combinações de condições (entradas da tela) a ações ou resultados esperados, garantindo a validação lógica completa de regras de negócios em formulários e telas do sistema.

---

## 👥 1. Cadastro de Usuário (`cadastro.html`)

### Interface
![Mockup da Interface de Cadastro](/C:/Users/Welli/.gemini/antigravity-ide/brain/7b3008f2-72ca-4164-b82a-40305530ca4d/cadastro_ui_mockup_1780360009931.png)

### Tabela de Decisão

| Condição / Regra | CT01 | CT02 | CT03 | CT04 | CT05 |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **R1 – Nome preenchido** | S | N | S | S | S |
| **R2 – Email válido** | S | S | N | S | S |
| **R3 – Senha >= 8 caracteres** | S | S | S | N | S |
| **R4 – Confirmação igual à senha** | S | S | S | S | N |
| **Resultado esperado** | Cadastro realizado | Nome obrigatório | Email inválido | Senha inválida | Senhas diferentes |

### Casos de Teste Derivados da Tabela de Decisão

#### CT01 — Validação da Regra R1: Todos os campos válidos
| Campo | Valor |
| :--- | :--- |
| **Nome** | João Silva |
| **Email** | joao@email.com |
| **Senha** | 12345678 |
| **Confirmar Senha** | 12345678 |

##### Resultado esperado:
`Cadastro realizado com sucesso.`

---

#### CT02 — Validação da Regra R1: Nome não preenchido
| Campo | Valor |
| :--- | :--- |
| **Nome** | *(Vazio)* |
| **Email** | joao@email.com |
| **Senha** | 12345678 |
| **Confirmar Senha** | 12345678 |

##### Resultado esperado:
`Todos os campos obrigatórios devem ser preenchidos` (Nome obrigatório).

---

#### CT03 — Validação da Regra R2: E-mail com formato inválido
| Campo | Valor |
| :--- | :--- |
| **Nome** | João Silva |
| **Email** | joaoemail.com |
| **Senha** | 12345678 |
| **Confirmar Senha** | 12345678 |

##### Resultado esperado:
`Por favor, insira um endereço de e-mail válido.`

---

#### CT04 — Validação da Regra R3: Senha inferior a 8 caracteres
| Campo | Valor |
| :--- | :--- |
| **Nome** | João Silva |
| **Email** | joao@email.com |
| **Senha** | 12345 |
| **Confirmar Senha** | 12345 |

##### Resultado esperado:
`A senha deve possuir no mínimo 8 caracteres.`

---

#### CT05 — Validação da Regra R4: Senha e confirmação diferentes
| Campo | Valor |
| :--- | :--- |
| **Nome** | João Silva |
| **Email** | joao@email.com |
| **Senha** | 12345678 |
| **Confirmar Senha** | 87654321 |

##### Resultado esperado:
`As senhas informadas não correspondem.`

================================================================================

## 🔐 2. Login (`index.html`)

### Interface
![Mockup da Interface de Login](/C:/Users/Welli/.gemini/antigravity-ide/brain/7b3008f2-72ca-4164-b82a-40305530ca4d/login_ui_mockup_1780360029077.png)

### Tabela de Decisão

| Condição / Regra | CT06 | CT07 | CT08 | CT09 |
| :--- | :---: | :---: | :---: | :---: |
| **R1 – E-mail preenchido e válido** | N | S | S | S |
| **R2 – Senha preenchida** | - | N | S | S |
| **R3 – Credenciais corretas (no banco)** | - | - | N | S |
| **Resultado esperado** | E-mail inválido / obrigatório | Senha obrigatória | Usuário ou senha incorretos | Login efetuado com sucesso |

### Casos de Teste Derivados da Tabela de Decisão

#### CT06 — Validação da Regra R1: E-mail não preenchido
| Campo | Valor |
| :--- | :--- |
| **Email** | *(Vazio)* |
| **Senha** | 12345678 |

##### Resultado esperado:
`E-mail e senha são obrigatórios.`

---

#### CT07 — Validação da Regra R2: Senha não preenchida
| Campo | Valor |
| :--- | :--- |
| **Email** | pedro@email.com |
| **Senha** | *(Vazio)* |

##### Resultado esperado:
`E-mail e senha são obrigatórios.`

---

#### CT08 — Validação da Regra R3: Credenciais não cadastradas ou incorretas
| Campo | Valor |
| :--- | :--- |
| **Email** | pedro@email.com |
| **Senha** | senhaIncorreta123 |

##### Resultado esperado:
`Usuário ou senha inválidos.`

---

#### CT09 — Validação da Regra R3: Login válido
| Campo | Valor |
| :--- | :--- |
| **Email** | pedro@email.com |
| **Senha** | senhaCorreta123 |

##### Resultado esperado:
`Login realizado com sucesso. Redirecionando para medicamentos...`

================================================================================

## 💊 3. Cadastro de Medicamento (`medicamentos.html`)

### Interface
![Mockup da Interface de Medicamentos](/C:/Users/Welli/.gemini/antigravity-ide/brain/7b3008f2-72ca-4164-b82a-40305530ca4d/medicamentos_ui_mockup_1780360066635.png)

### Tabela de Decisão

| Condição / Regra | CT10 | CT11 | CT12 | CT13 | CT14 |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **R1 – Nome preenchido** | N | S | S | S | S |
| **R2 – Dosagem preenchida** | S | N | S | S | S |
| **R3 – Intervalo preenchido** | S | S | N | S | S |
| **R4 – Hora de início preenchida e válida** | S | S | S | N | S |
| **Resultado esperado** | Nome obrigatório | Dosagem obrigatória | Intervalo obrigatório | Horário inicial inválido | Medicamento cadastrado |

### Casos de Teste Derivados da Tabela de Decisão

#### CT10 — Validação da Regra R1: Nome do medicamento não preenchido
| Campo | Valor |
| :--- | :--- |
| **Nome** | *(Vazio)* |
| **Dosagem** | 500mg |
| **Intervalo** | 8 horas |
| **Hora de início** | 08:00 |

##### Resultado esperado:
`Nome, dosagem, intervalo e horário inicial são obrigatórios.`

---

#### CT11 — Validação da Regra R2: Dosagem não preenchida
| Campo | Valor |
| :--- | :--- |
| **Nome** | Paracetamol |
| **Dosagem** | *(Vazio)* |
| **Intervalo** | 8 horas |
| **Hora de início** | 08:00 |

##### Resultado esperado:
`Nome, dosagem, intervalo e horário inicial são obrigatórios.`

---

#### CT12 — Validação da Regra R3: Intervalo não preenchido
| Campo | Valor |
| :--- | :--- |
| **Nome** | Paracetamol |
| **Dosagem** | 500mg |
| **Intervalo** | *(Vazio)* |
| **Hora de início** | 08:00 |

##### Resultado esperado:
`Nome, dosagem, intervalo e horário inicial são obrigatórios.`

---

#### CT13 — Validação da Regra R4: Hora de início inválida
| Campo | Valor |
| :--- | :--- |
| **Nome** | Paracetamol |
| **Dosagem** | 500mg |
| **Intervalo** | 8 horas |
| **Hora de início** | 25:99 |

##### Resultado esperado:
`Por favor, informe uma hora de início válida no formato HH:MM.`

---

#### CT14 — Validação da Regra R4: Cadastro com sucesso
| Campo | Valor |
| :--- | :--- |
| **Nome** | Paracetamol |
| **Dosagem** | 500mg |
| **Intervalo** | 8 horas |
| **Hora de início** | 08:00 |

##### Resultado esperado:
`Medicamento cadastrado com sucesso.`

================================================================================

## 🔑 4. Recuperação de Senha (`recuperar-senha.html`)

### Tabela de Decisão

| Condição / Regra | CT15 | CT16 | CT17 |
| :--- | :---: | :---: | :---: |
| **R1 – E-mail preenchido e válido** | N | S | S |
| **R2 – E-mail cadastrado no sistema** | - | N | S |
| **Resultado esperado** | E-mail obrigatório / inválido | E-mail não encontrado | Link enviado com sucesso |

### Casos de Teste Derivados da Tabela de Decisão

#### CT15 — Validação da Regra R1: E-mail não preenchido ou inválido
| Campo | Valor |
| :--- | :--- |
| **Email** | *(Vazio)* |

##### Resultado esperado:
`E-mail é obrigatório.`

---

#### CT16 — Validação da Regra R2: E-mail não cadastrado
| Campo | Valor |
| :--- | :--- |
| **Email** | inexistente@email.com |

##### Resultado esperado:
`E-mail não encontrado.`

---

#### CT17 — Validação da Regra R2: Envio com sucesso
| Campo | Valor |
| :--- | :--- |
| **Email** | cadastrado@email.com |

##### Resultado esperado:
`Link enviado para o e-mail.`
