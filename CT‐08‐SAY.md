# CT-SAY-12 — Responsividade da Interface em Diferentes Resoluções

## Identificação

* **ID do caso de teste:** CT-SAY-12
* **Título:** Validação da responsividade da interface em diferentes tamanhos de tela
* **Tipo de teste:** Teste de falha
* **Técnica utilizada:** Análise de Valor de Borda (BVA2)
* **Requisito relacionado:** R3 — Entrar na conta
* **Falha relacionada:** f24 - Tela não é responsiva em dispositivos móveis
* **Funcionalidade testada:** Interface gráfica do sistema

---

## Objetivo

Validar se as telas do sistema TaNaHora permanecem utilizáveis e visualmente organizadas em diferentes resoluções de dispositivos.

O teste verifica se elementos como menus, botões, formulários e listas permanecem acessíveis sem sobreposição ou perda de conteúdo.

---

## Pré-condições

* Frontend em execução.
* Navegador com modo responsivo disponível.
* Usuário autenticado no sistema.
* Tela principal de medicamentos acessível.

---

## Dados de Entrada

| Item | Valor |
|---------|---------|
| Navegador | Google Chrome |
| Página testada | medicamentos.html |
| Resoluções testadas | 320px, 768px e 1920px |

---

## Análise de Valor de Borda (BVA2)

Foram consideradas as larguras mínima, intermediária e máxima normalmente utilizadas pelos usuários.

### Bordas analisadas

| Borda | Resolução | Resultado Esperado |
|---------|---------|---------|
| B1 | 320px | Interface permanece utilizável |
| B2 | 768px | Interface adaptada para tablets |
| B3 | 1920px | Interface corretamente expandida |

---

## Casos Analisados

| Caso BVA2 | Resolução | Resultado Esperado |
|------------|------------|------------|
| BVA2-01 | 320px | Conteúdo visível sem quebra crítica |
| BVA2-02 | 768px | Layout adaptado corretamente |
| BVA2-03 | 1920px | Layout expandido sem distorções |

---

## Procedimento de Execução

1. Abrir o sistema TaNaHora.
2. Realizar login com credenciais válidas.
3. Acessar a tela de medicamentos.
4. Abrir as ferramentas de desenvolvedor do navegador.
5. Ativar o modo responsivo.
6. Configurar a largura para 320px.
7. Verificar:
   * Visibilidade dos campos.
   * Funcionamento dos botões.
   * Ausência de sobreposição.
8. Repetir a verificação em 768px.
9. Repetir a verificação em 1920px.
10. Registrar os resultados observados.

---

## Resultado Esperado

A interface deve permanecer funcional em todas as resoluções testadas.

Os usuários devem conseguir:

* Navegar entre as páginas.
* Cadastrar medicamentos.
* Visualizar notificações.
* Consultar histórico.

Sem necessidade de rolagem horizontal ou perda de elementos visuais.

---

## Resultado Obtido

Durante os testes, a interface adaptou-se corretamente às resoluções avaliadas.

Os componentes permaneceram visíveis e funcionais, sem falhas de navegação ou sobreposição de elementos.

---

## Evidência

| Caso | Resultado Esperado | Resultado Obtido | Status |
|---------|---------|---------|---------|
| BVA2-01 | Interface funcional em 320px | Interface funcional | Aprovado |
| BVA2-02 | Interface funcional em 768px | Interface funcional | Aprovado |
| BVA2-03 | Interface funcional em 1920px | Interface funcional | Aprovado |

---

## Status do Teste

**Aprovado**

---

## Observações

O sistema apresentou comportamento responsivo adequado durante a execução do teste.

Não foram identificadas falhas de layout, cortes de conteúdo ou perda de funcionalidade nas resoluções avaliadas.

A responsividade contribui para a usabilidade do sistema em dispositivos móveis, tablets e desktops, atendendo aos requisitos de experiência do usuário.