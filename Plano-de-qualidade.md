## Índice pretendido para os atributos de qualidade relevantes

O software TaNaHora é uma aplicação voltada para a organização e agendamento de horários de medicamentos, necessitando de atributos de qualidade relacionados à confiabilidade, eficiência de desempenho, segurança e compatibilidade. O plano de qualidade foi elaborado com base na norma ISO 25010, que define características para avaliação da qualidade de software.<br>

Tendo em vista a ISO 25010, podemos utilizar as seguintes características:<br><br>


Confiabilidade, considerando as subcaracterísticas:<br>	

Falta de falhas: Grau em que um sistema, produto ou componente executa funções especificadas sem falha sob operação normal.<br>
Meta: Reduzir a ocorrência de erros críticos no sistema.<br>
Critério mensurável: Máximo de 10 falhas críticas por mês.<br>

Disponibilidade: Grau em que um sistema, produto ou componente está operacional e acessível quando necessário para uso.<br>
Meta: Minimizar períodos de indisponibilidade.<br>
Critério mensurável: Tempo máximo de indisponibilidade inferior a 10 horas por mês.<br>
Tolerância de falhas: Meta quantitativa- 80% das falhas tratadas sem queda do sistema.<br>

Recuperabilidade: Grau em que, em caso de interrupção ou falha, um produto ou sistema pode recuperar os dados diretamente afetados e restabelecer o estado desejado do sistema.<br>
Meta: Restaurar funcionamento do sistema rapidamente após erro.<br>
Critério mensurável: Após uma falha, a funcionalidade do sistema dever ser restaurada em até 30 minutos.<br><br>


### Eficiência de desempenho:<br>

Justificativa: O sistema deve responder rapidamente às ações do usuário, principalmente durante operações de login, cadastro e atualização de medicamentos.<br>

Comportamento temporal: Grau em que o tempo de resposta e as taxas de throughput de um produto ou sistema, ao executar suas funções, atendem aos requisitos (ISO 25010).<br>

Metas quantitativas:<br> 
* Login realizado em até 2000 milisegundos;
* Cadastro de medicamento em até 3000 milisegundos;
* Suporte mínimo de 50 usuários simultâneos sem erro.<br>
* Suporte de até 100 usuários simultâneos sem degradação crítica de desempenho.

Métricas utilizadas:<br>

* Tempo médio de resposta em milisegundos (ms);
* Taxa de erros (em porcentagem);
* Tempo máximo de resposta.<br>

Ferramentas de medição:<br>

* Apache JMeter<br>

Metodologia de Validação<br>

Serão realizados testes de carga utilizando o Apache JMeter, simulando múltiplos usuários realizando login, cadastro e atualização de medicamentos simultaneamente. Serão coletados dados como tempo de resposta e estado do testes, que serão suficientes para a extração das métricas necessárias.













Critério mensurável: Tempo médio de resposta inferior a 2000 milisegundos (ms).<br>
Metodologia para validação do índice obtido: Será utilizada a ferramenta Apache JMeter para calcular os dados necessários para os testes. O tempo de amostra representa o tempo total necessário para execução de uma requisição no sistema, sendo utilizado para validar o desempenho da aplicação.
<br>Passo a passo do teste:




Utilização de recursos - Grau em que as quantidades e tipos de recursos usados por um produto ou sistema, ao executar suas funções, atendem aos requisitos.<br>
Meta: Evitar consumo excessivo de memória RAM.<br>
Critério mensurável: Uso médio de CPU inferior a 80%.<br>

Capacidade - Grau em que os limites máximos de um produto ou parâmetro do sistema atendem aos requisitos.<br>
Meta: Suportar múltiplos usuários simultaneamente.<br>
Critério mensurável: Suportar pelo menos 30 usuários simultâneos.<br><br>


Segurança, considerando as subcaracterísticas:<br>

Confidencialidade: Grau em que um produto ou sistema garante que os dados sejam acessíveis apenas para aqueles autorizados a ter acesso.<br>
Critério mensurável: Bloquear 100% das tentativas de acesso não autorizado.<br>

Integridade: Grau em que um sistema, produto ou componente garante que o estado de seu sistema e dados estejam protegidos contra modificações ou exclusão não autorizadas, seja por ação maliciosa ou erro do computador.<br>
Meta: Impedir alterações sem permissão adequada.<br>
Critério mensurável: 0 alterações não autorizadas registradas.<br>

Autenticidade: Grau em que a identidade de um sujeito ou recurso pode ser comprovada como sendo a reivindicada.<br>
Meta: Exigir autenticação para acesso às funcionalidades restritas.<br>
Critério mensurável: Garantir autenticação correta em 95% das tentativas válidas.<br><br>


Compatibilidade, considerando as subcaracterísticas:<br>
Interoperabilidade - Grau em que um sistema, produto ou componente pode trocar informações com outros produtos e usar mutuamente as informações que foram trocadas.<br>
Metas: Permitir integração com APIs e bancos de dados externos.<br>
Critério mensurável: 90% das requisições de integração executadas corretamente.<br>
