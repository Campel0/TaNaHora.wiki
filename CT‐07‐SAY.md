# CT-SAY- — Bloqueio por Múltiplas Tentativas de Login

## Identificação

* **ID do caso de teste:** CT-
* **Título:** Validação do bloqueio de acesso após múltiplas tentativas de login inválidas
* **Tipo de teste:** Teste de controle de falha
* **Técnica utilizada:** Análise de Valor de Borda (BVA2)
* **Requisito relacionado:** R3 — Entrar na conta
* **Modo de falha relacionado:** F15 - Tentativas ilimitadas de login sem bloqueio
* **Funcionalidade testada:** Controle de autenticação

---

## Objetivo

Validar se o sistema bloqueia novas tentativas de autenticação após uma quantidade excessiva de logins inválidos consecutivos.

O objetivo é verificar a proteção contra ataques de força bruta e tentativas repetidas de acesso indevido.

---

## Pré-condições

* Frontend acessível pelo navegador.
* Backend em execução.
* Usuário cadastrado no sistema.
* Tela de login disponível.

---

## Dados de Entrada

| Campo | Valor |
|---------|---------|
| E-mail | usuario@email.com |
| Senha | senhaIncorreta |
| Limite de tentativas | 5 |

---

## Análise de Valor de Borda (BVA2)

Foi considerado um limite hipotético de 5 tentativas consecutivas de autenticação inválida.

### Bordas analisadas

| Borda | Tentativas realizadas | Resultado Esperado |
|---------|---------|---------|
| B1 | 4 tentativas | Permitir nova tentativa |
| B2 | 5 tentativas | Permitir última tentativa |
| B3 | 6 tentativas | Bloquear acesso |

---

## Casos Analisados

| Caso BVA2 | Quantidade de Tentativas | Resultado Esperado |
|------------|------------|------------|
| BVA2-01 | 4 | Sistema continua permitindo login |
| BVA2-02 | 5 | Sistema permite a última tentativa |
| BVA2-03 | 6 | Sistema bloqueia novas tentativas |

---

## Procedimento de Execução

1. Acessar a tela de login.
2. Informar um e-mail válido.
3. Informar uma senha incorreta.
4. Clicar em **Entrar**.
5. Repetir o procedimento até atingir o limite configurado.
6. Realizar uma nova tentativa após exceder o limite.
7. Observar o comportamento do sistema.

---

## Resultado Esperado

Após atingir o limite máximo de tentativas inválidas, o sistema deve:

* Bloquear novas tentativas de autenticação temporariamente.
* Exibir mensagem informando o bloqueio.
* Impedir novas requisições de login durante o período de bloqueio.

---

## Resultado Obtido

Durante a execução do teste foi observado que o sistema continuou permitindo tentativas de autenticação mesmo após múltiplos erros consecutivos.

Não foi identificado mecanismo de bloqueio, limitação de tentativas ou atraso progressivo entre tentativas.

---

## Evidência

| Caso | Resultado Esperado | Resultado Obtido | Status |
|---------|---------|---------|---------|
| BVA2-01 | Login permitido | Login permitido | Aprovado |
| BVA2-02 | Login permitido | Login permitido | Aprovado |
| BVA2-03 | Login bloqueado | Login continuou permitido | Reprovado |

---

## Status do Teste

**Reprovado**

---

## Observações

A análise do código-fonte do TaNaHora não identificou mecanismo de bloqueio por número de tentativas de login.

O endpoint `/login` apenas valida as credenciais informadas e retorna:

```javascript
if (!usuario || !bcrypt.compareSync(senha, usuario.senha)) {
  return res.status(401).json({
    mensagem: "Usuário ou senha inválidos"
  });
}
```

Portanto, atualmente o sistema não implementa proteção contra ataques de força bruta.

Como melhoria de segurança, recomenda-se:

* Bloqueio temporário após múltiplas falhas consecutivas.
* Rate Limiting por IP.
* Tempo de espera progressivo entre tentativas.
* Registro de eventos de autenticação suspeitos.

Essas medidas aumentariam a segurança do requisito R3 (Entrar na conta) e reduziriam riscos de acesso não autorizado.