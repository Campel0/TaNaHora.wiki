# CT-MAT-05 — Notificação em segundo plano

## Identificação

**ID do caso de teste:** CT-MAT-05  
**Título:** Validação da notificação com o app em segundo plano  
**Tipo de teste:** Teste de controle de falha  
**Técnica utilizada:** Partição de equivalência  
**Requisito relacionado:** R4 — Notificar usuário em relação à ingestão do medicamento  
**Modo de falha relacionado:** F17 — Notificação não dispara com app em segundo plano  
**Funcionalidade testada:** Notificação de medicamento em segundo plano  

---

## Objetivo

Validar se o sistema exibe a notificação do medicamento mesmo quando o app ou navegador não está em primeiro plano.

Este caso cobre o teste:

| Código | Descrição |
|---|---|
| TF17 | Teste de notificação em segundo plano |

---

## Pré-condições

- Frontend acessível pelo navegador.
- Backend em execução.
- Usuário cadastrado no sistema.
- Usuário autenticado no sistema.
- Medicamento cadastrado com horário definido.
- Permissão de notificação habilitada no navegador, caso aplicável.
- Teste realizado por observação da interface web.

---

## Dados de entrada

| Campo | Valor |
|---|---|
| E-mail | matheus@email.com |
| Senha | 396285a |
| Nome do medicamento | medicamento |
| Dosagem | 500mg |
| Intervalo | 1h |
| Horário inicial | Horário próximo ao horário atual |

---

## Partição de equivalência

A técnica de partição de equivalência foi aplicada considerando o cenário em que o usuário possui um lembrete de medicação cadastrado e o sistema deve emitir a notificação mesmo sem estar em primeiro plano.

| Partição | Condição | Resultado esperado |
|---|---|---|
| P1 — Lembrete cadastrado com app em segundo plano | Usuário cadastrou um medicamento com horário definido e minimizou o app/navegador antes do horário de disparo | O usuário deve ser notificado mesmo com o app em segundo plano |

---

## Procedimento de execução

1. Abrir o sistema TaNaHora no navegador.
2. Realizar login com um usuário válido.
3. Acessar a tela de cadastro de medicamentos.
4. Cadastrar um medicamento com horário próximo ao horário atual.
5. Salvar o medicamento.
6. Minimizar o navegador ou alternar para outra aba/janela antes do horário configurado.
7. Aguardar o horário de disparo da notificação.
8. Verificar se o usuário recebe alguma notificação visível ou perceptível mesmo com o sistema em segundo plano.

---

## Resultado esperado

O sistema deve exibir uma notificação para o usuário mesmo quando o app ou navegador estiver em segundo plano.

A notificação deve permitir que o usuário perceba o lembrete de medicação sem precisar estar com a tela de avisos aberta.

---

## Resultado obtido

Ao cadastrar um medicamento e colocar o navegador em segundo plano, não foi exibida nenhuma notificação perceptível no horário configurado.

O sistema não apresentou alerta visual fora da tela de avisos e também não emitiu notificação do navegador.

---

## Status do teste

| Partição | Resultado esperado | Resultado obtido | Status |
|---|---|---|---|
| P1 | O usuário deve ser notificado com o app em segundo plano | Nenhuma notificação foi exibida com o navegador em segundo plano | Reprovado |

**Status geral do caso de teste:** Reprovado.

---

## Observações

O teste foi considerado reprovado porque o sistema não exibiu notificação quando o app ou navegador estava em segundo plano.

Foi observado que o sistema depende da tela de avisos/notificações estar aberta para que o usuário visualize os lembretes. Dessa forma, a aplicação não controla adequadamente o modo de falha **F17 — Notificação não dispara com app em segundo plano**.