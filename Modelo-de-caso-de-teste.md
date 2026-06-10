# Modelo de Caso de Teste

Esta página define o modelo padrão que será utilizado pelo grupo para documentar os casos de teste do sistema TaNaHora.

Os casos de teste devem ser elaborados com base nos requisitos funcionais, regras de negócio, plano de qualidade e modos de falha identificados na análise FMEA. Cada caso deve indicar claramente o comportamento esperado do sistema, os dados utilizados, a técnica de teste aplicada e o resultado esperado.

## Template de Caso de Teste

### Identificação

**ID do caso de teste:** CT-XX  
**Título:**  
**Tipo de teste:** Teste de aceite ou teste de controle de falha  
**Técnica utilizada:** Partição de equivalência, análise de valor de borda ou tabela de decisão  
**Requisito relacionado:**  
**Funcionalidade testada:**  

### Objetivo

Descrever de forma breve o que o caso de teste pretende validar.

### Pré-condições

Informar as condições necessárias antes da execução do teste.

Exemplo:

- Backend em execução.
- Banco de dados disponível.
- Frontend acessível pelo navegador.
- Usuário autenticado, quando necessário.

### Dados de entrada

| Campo | Valor |
|---|---|
|  |  |
|  |  |
|  |  |

### Procedimento de execução

1. 
2. 
3. 
4. 

### Resultado esperado

Descrever o comportamento esperado do sistema após a execução do teste.

### Resultado obtido

Registrar o resultado observado após a execução do teste.

### Status do teste

- Aprovado
- Reprovado
- Não executado

### Observações

Registrar informações adicionais, erros encontrados ou evidências relevantes.

## Instruções para criação dos casos de teste

Cada caso de teste deve possuir um identificador único, seguindo o padrão CT-01, CT-02, CT-03 e assim por diante.

O título deve ser objetivo e indicar claramente o comportamento testado.

O campo “Tipo de teste” deve informar se o caso é um teste de aceite, relacionado aos requisitos funcionais do sistema, ou um teste de controle de falha, relacionado aos riscos identificados na FMEA.

O campo “Técnica utilizada” deve indicar uma das técnicas de caixa preta solicitadas no trabalho: partição de equivalência, análise de valor de borda ou tabela de decisão.

Sempre que possível, o caso de teste deve estar vinculado a um requisito funcional, regra de negócio, requisito não funcional, atributo do plano de qualidade ou modo de falha da FMEA.

Os dados de entrada devem ser claros e suficientes para permitir a repetição do teste por qualquer integrante do grupo.

O resultado esperado deve ser definido antes da execução do teste, com base no comportamento especificado nos requisitos ou no comportamento esperado do sistema.

Quando o teste envolver API, devem ser registradas a rota utilizada, o método HTTP e o status esperado.

Quando o teste envolver interface, devem ser registradas a tela acessada, os campos preenchidos, os botões acionados e a mensagem esperada.

O campo “Resultado obtido” e o “Status do teste” devem ser preenchidos somente após a execução do teste.