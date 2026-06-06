# CT-SAY-05 — Responsividade do Menu de Navegação em Telas Pequenas

## Identificação

* **ID do caso de teste:** CT-SAY-09
* **Título:** Verificação da responsividade do menu de navegação em dispositivos com telas pequenas
* **Tipo de teste:** Teste de aceite
* **Técnica utilizada:** Análise de Valor de Borda (BVA2)
* **Requisito relacionado:** R9 — Garantir responsividade em dispositivos móveis
* **Funcionalidade testada:** Interface de navegação do sistema

---

## Objetivo

Validar se o menu de navegação do sistema permanece acessível e funcional em diferentes larguras de tela, especialmente em dispositivos móveis.

O teste verifica se os elementos do menu permanecem visíveis, clicáveis e organizados quando a largura da tela se aproxima dos limites mínimos suportados pela aplicação.

| Código | Descrição |
|---|---|
| T23 | Validar se o menu de navegação do sistema permanece acessível e funcional em diferentes larguras de tela, especialmente em dispositivos móveis. |


---

## Pré-condições

* Frontend em execução.
* Usuário autenticado.
* Navegador com ferramenta de inspeção disponível.
* Acesso à tela principal do sistema.

---

## Dados de Entrada

| Item | Valor |
|--------|--------|
| Navegador | Google Chrome |
| Página | Tela principal |
| Resoluções testadas | 768px, 480px e 320px |

---

## Análise de Valor de Borda (BVA2)

Considerando que a interface foi projetada para uso em desktops e dispositivos móveis, foram avaliadas resoluções próximas aos limites mínimos de visualização.

### Bordas analisadas

| Borda | Largura da Tela | Resultado Esperado |
|---------|---------|---------|
| B1 | 768 px | Menu totalmente funcional |
| B2 | 480 px | Menu adaptado para dispositivos móveis |
| B3 | 320 px | Menu continua acessível sem sobreposição |

---

## Casos Analisados

| Caso BVA2 | Resolução | Resultado Esperado |
|------------|------------|------------|
| BVA2-01 | 768 px | Menu visível e funcional |
| BVA2-02 | 480 px | Menu adaptado corretamente |
| BVA2-03 | 320 px | Menu continua utilizável |

---

## Procedimento de Execução

1. Realizar login no sistema.
2. Acessar a tela principal.
3. Abrir as ferramentas de desenvolvedor do navegador.
4. Ativar o modo de dispositivo móvel.
5. Configurar a largura para 768 px.
6. Verificar o funcionamento do menu.
7. Repetir o teste para 480 px.
8. Repetir o teste para 320 px.
9. Verificar:
   * Exibição correta dos ícones.
   * Visibilidade dos itens do menu.
   * Funcionamento dos links.
   * Ausência de sobreposição de elementos.

---

## Resultado Esperado

O menu de navegação deve permanecer acessível e funcional em todas as resoluções testadas.

Os usuários devem conseguir acessar todas as funcionalidades disponíveis sem perda de informação ou necessidade de rolagem horizontal.

---

## Resultado Obtido

Durante a execução do teste, o menu permaneceu visível e funcional nas resoluções de 768 px, 480 px e 320 px.

Não foram identificadas sobreposições de elementos, cortes de conteúdo ou falhas de navegação.

---

## Evidência

| Caso | Resultado Esperado | Resultado Obtido | Status |
|---------|---------|---------|---------|
| BVA2-01 | Menu funcional em 768 px | Menu funcional | Aprovado |
| BVA2-02 | Menu funcional em 480 px | Menu funcional | Aprovado |
| BVA2-03 | Menu funcional em 320 px | Menu funcional | Aprovado |

---

## Status do Teste

**Aprovado**

---

## Observações

O sistema apresentou comportamento responsivo adequado nas resoluções avaliadas.

Os elementos de navegação permaneceram acessíveis e mantiveram a usabilidade esperada em dispositivos móveis, atendendo aos critérios de compatibilidade e experiência do usuário.