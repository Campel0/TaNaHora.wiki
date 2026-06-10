Esta página centraliza os links para as páginas de modelagem dos casos de teste do projeto **TaNaHora**.

As modelagens foram organizadas a partir dos testes de aceite e dos testes de controle de falha, utilizando técnicas de teste de caixa preta:

- Partição de equivalência
- Análise de valor de borda
- Tabela de decisão


## Relação entre Casos de Teste Modelados e Testes Cobertos

| Caso de teste | Técnica utilizada | Testes de aceite cobertos | Testes de falha cobertos | Resultado geral | Link |
|---|---|---|---|---|---|
| CT-01 | Análise de valor de borda | T4 | TF5 | Reprovado | [Acessar página](https://github.com/Campel0/TaNaHora/wiki/CT%E2%80%9001) |
| CT-02 | Análise de valor de borda | - | TF11 | Aprovado | [Acessar página](https://github.com/Campel0/TaNaHora/wiki/CT%E2%80%9002) |
| CT-03 | Partição de equivalência | - | TF6 | Reprovado parcialmente | [Acessar página](https://github.com/Campel0/TaNaHora/wiki/CT%E2%80%9003) |
| CT-04 | Tabela de decisão | - | TF16 | Reprovado | [Acessar página](https://github.com/Campel0/TaNaHora/wiki/CT%E2%80%9004) |
| CT-05 | Partição de equivalência | - | TF17 | Reprovado | [Acessar página](https://github.com/Campel0/TaNaHora/wiki/CT%E2%80%9005) |
| CT-06 | Tabela de decisão | T21 | - | Reprovado | [Acessar página](https://github.com/Campel0/TaNaHora/wiki/CT%E2%80%9006) |
| CT-07 | Partição de equivalência | T8, T9, T24 | TF10, TF18, TF19 | Aprovado | [Acessar página](https://github.com/Campel0/TaNaHora/wiki/CT%E2%80%9007) |
| CT-08 | Análise de valor de borda | T22 | - | Aprovado | [Acessar página](https://github.com/Campel0/TaNaHora/wiki/CT%E2%80%9008) |
| CT-09 | Análise de valor de borda | - | TF20 | Aprovado | [Acessar página](https://github.com/Campel0/TaNaHora/wiki/CT%E2%80%9009) |
| CT-10 | Análise de valor de borda | - | TF21 | Aprovado | [Acessar página](https://github.com/Campel0/TaNaHora/wiki/CT%E2%80%9010) |
| CT-11 | Análise de valor de borda | T03, T25 | - | Aprovado | [Acessar página](https://github.com/Campel0/TaNaHora/wiki/CT%E2%80%9011) |
| CT-12 | Partição de equivalência | T15 | - | Aprovado | [Acessar página](https://github.com/Campel0/TaNaHora/wiki/CT%E2%80%9012) |
| CT-13 | Partição de equivalência | T13 | - | Aprovado | [Acessar página](https://github.com/Campel0/TaNaHora/wiki/CT%E2%80%9013) |
| CT-14 | Partição de equivalência | T14 | - | Aprovado | [Acessar página](https://github.com/Campel0/TaNaHora/wiki/CT%E2%80%9014) |
| CT-15 | Partição de equivalência | T23 | TF24 | Aprovado | [Acessar página](https://github.com/Campel0/TaNaHora/wiki/CT%E2%80%9015) |
| CT-16 | Análise de valor de borda | - | TF14 | Aprovado | [Acessar página](https://github.com/Campel0/TaNaHora/wiki/CT%E2%80%9016) |
| CT-17 | Análise de valor de borda | - | TF15 | Reprovado | [Acessar página](https://github.com/Campel0/TaNaHora/wiki/CT%E2%80%9017) |
| CT-18 | Partição de equivalência | - | TF24 | Aprovado | [Acessar página](https://github.com/Campel0/TaNaHora/wiki/CT%E2%80%9018) |
| CT-19 | Tabela de decisão | - | TF8 | Aprovado | [Acessar página](https://github.com/Campel0/TaNaHora/wiki/CT%E2%80%9019) |
| CT-20 | Partição de equivalência | - | TF22 | Aprovado | [Acessar página](https://github.com/Campel0/TaNaHora/wiki/CT%E2%80%9020) |
| CT-21 | Análise de valor de borda | - | TF23 | Aprovado | [Acessar página](https://github.com/Campel0/TaNaHora/wiki/CT%E2%80%9021) |

## Páginas de Modelagem

| Página | Tipo | Técnicas utilizadas | Testes de aceite cobertos | Testes de falha cobertos | Link |
|---|---|---|---|---|---|
| Saymon — API | API | Partição de equivalência | T1, T2, T11, T12, T15 | TF1, TF2, TF12, TF25 | [Acessar página](https://github.com/Campel0/TaNaHora/wiki/N2-AT1-%E2%80%90-Saymon-Silva-Gomes) |
| Saymon — Interface | Interface Web | Tabela de decisão | T1, T3, T6, T11, T12 | TF1, TF3, TF25 | [Acessar página](https://github.com/Campel0/TaNaHora/wiki/N2-AT1-%E2%80%90-Interface-%E2%80%90-Saymon-Silva-Gomes) |
| Wellington — API | API | Partição de equivalência | T1, T2, T3, T5, T6, T7, T10, T11, T12, T15, T17 | TF1, TF2, TF3, TF7, TF12, TF25 | [Acessar página](https://github.com/Campel0/TaNaHora/wiki/N2-AT1-API-%E2%80%90-Wellington-Campelo-de-Sousa) |
| Wellington — Interface | Interface Web | Tabela de decisão | T1, T2, T11, T12, T19 | TF1, TF2, TF11, TF13, TF25 | [Acessar página](https://github.com/Campel0/TaNaHora/wiki/N2-AT1-INTERFACE-%E2%80%90-Wellington-Campelo-de-Sousa) |
| Matheus — API | API | Partição de equivalência | T5, T17, T18 | TF4, TF7, TF25 | [Acessar página](https://github.com/Campel0/TaNaHora/wiki/N2-AT1-%E2%80%90-API-%E2%80%90-Matheus-Alves-Abreu) |
| Matheus — Interface | Interface Web | Tabela de decisão e Partição de equivalência | T5, T16, T17, T18 | TF4, TF7 | [Acessar página](https://github.com/Campel0/TaNaHora/wiki/N2-AT1-%E2%80%90-Interface-%E2%80%90-Matheus-Alves-Abreu) |
| Luiz Gustavo — API | API | Partição de equivalência e Análise de valor de borda | T5 | TF7, TF25 | [Acessar página](https://github.com/Campel0/TaNaHora/wiki/N2-AT1-%E2%80%90-API-%E2%80%90-Luiz-Gustavo-Gouvea-Damascena) |
| Luiz Gustavo — Interface | Interface Web | Tabela de decisão e Partição de equivalência | T3, T6 | TF3, TF25 | [Acessar página](https://github.com/Campel0/TaNaHora/wiki/N2-AT1-%E2%80%90-Interface-%E2%80%90-Luiz-Gustavo-Gouvea-Damascena) |
| Samuel — API | API | Partição de equivalência, Análise de valor de borda e Tabela de decisão | T2, T3, T6, T7, T15 | TF2, TF3, TF12, TF25 | [Acessar página](https://github.com/Campel0/TaNaHora/wiki/N2-AT1-%E2%80%90-API-%E2%80%90-Samuel-Barto-Alves) |
| Samuel — Interface | Interface Web | Tabela de decisão e Partição de equivalência | T1, T2, T11, T12, T15, T19 | TF1, TF2, TF9, TF11, TF12, TF13, TF25 | [Acessar página](https://github.com/Campel0/TaNaHora/wiki/N2-AT1-%E2%80%90-Interface-%E2%80%90-Samuel-Barto-Alves) |