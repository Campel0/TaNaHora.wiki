# CT — Expiração de Sessão do Usuário

## Identificação

* **ID do caso de teste:** CT-
* **Título:** Validação da expiração da sessão após vencimento do token JWT
* **Tipo de teste:** Teste de aceite e controle de falha
* **Técnica utilizada:** Análise de Valor de Borda (BVA2)
* **Requisito relacionado:** R3 — Entrar na conta
* **Modo de falha relacionado:** F14 — Sessão não expira após tempo de inatividade
* **Funcionalidade testada:** Controle de autenticação e sessão

---

## Objetivo

Validar se o sistema bloqueia o acesso às páginas protegidas quando a sessão do usuário expira.

O teste verifica se o token JWT deixa de ser aceito após o tempo de validade configurado e se o usuário é redirecionado para a tela de login ao tentar acessar funcionalidades protegidas.


| Código | Descrição |
|---|---|
| TF14 | Tentativa de cadastro de medicamento deixando o campo "Horário da Primeira Dose" em branco (deve impedir). |
---

## Pré-condições

* Frontend acessível pelo navegador.
* Backend em execução.
* Banco de dados disponível.
* Usuário cadastrado.
* Usuário autenticado com sucesso.
* Token JWT armazenado no navegador.

---

## Dados de Entrada

| Campo | Valor |
|---------|---------|
| E-mail | usuario@gmail.com |
| Senha | 123456 |
| Expiração do Token | 1 horas |

---

## Análise de Valor de Borda (BVA2)

A técnica BVA2 foi aplicada considerando o instante de expiração do token JWT.

### Bordas analisadas

| Borda | Tempo observado | Resultado Esperado |
|---------|---------|---------|
| B1 | 59min59s | Acesso permitido |
| B2 | 1h00min00s | Limite de validade |
| B3 | 1h00min01s | Acesso negado |

---

## Casos Analisados

| Caso BVA2 | Tempo | Resultado Esperado |
|------------|------------|------------|
| BVA2-01 | 59min59s | Permitir acesso |
| BVA2-02 | 1h00min00s | Permitir acesso |
| BVA2-03 | 1h00min01s | Bloquear acesso |

---

## Procedimento de Execução

1. Realizar login no sistema com credenciais válidas.
2. Confirmar que o token JWT foi armazenado no navegador.
3. Aguardar até próximo do tempo de expiração.
4. Acessar a página de medicamentos antes da expiração.
5. Verificar que o acesso é permitido.
6. Aguardar o vencimento do token.
7. Atualizar a página ou acessar novamente uma rota protegida.
8. Verificar o comportamento do sistema.

---

## Resultado Esperado

O sistema deve permitir acesso às páginas protegidas enquanto o token estiver válido.

Após a expiração do token, o sistema deve:

* Bloquear o acesso às rotas protegidas.
* Exibir mensagem de autenticação inválida ou sessão expirada.
* Redirecionar o usuário para a tela de login.

---

## Resultado Obtido

Após o vencimento do token JWT, o sistema bloqueou corretamente o acesso às páginas protegidas.

Ao tentar acessar a tela de medicamentos, o usuário foi redirecionado para a tela de login para realizar nova autenticação.

---

## Evidência

| Caso | Resultado Esperado | Resultado Obtido | Status |
|---------|---------|---------|---------|
| BVA2-01 | Acesso permitido | Acesso permitido | Aprovado |
| BVA2-02 | Acesso permitido | Acesso permitido | Aprovado |
| BVA2-03 | Acesso bloqueado | Acesso bloqueado | Aprovado |

---

## Status do Teste

**Aprovado**

---

## Observações

O backend utiliza autenticação baseada em JWT com tempo de expiração configurado durante a geração do token:

<img width="1002" height="55" alt="image" src="https://github.com/user-attachments/assets/b85391d7-84b1-4548-a928-6580cf02f71b" />

O comportamento observado está em conformidade com o requisito de segurança do sistema, impedindo que usuários continuem acessando recursos protegidos após o término da sessão autenticada.