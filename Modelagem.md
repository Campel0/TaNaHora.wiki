Esta página centraliza os links para as páginas de modelagem dos casos de teste do projeto **TaNaHora**.

As modelagens foram organizadas a partir dos testes de aceite e dos testes de controle de falha, utilizando técnicas de teste de caixa preta:

- Partição de equivalência
- Análise de valor de borda
- Tabela de decisão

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

## Relação entre Casos de Teste Modelados e Testes Cobertos

| Caso de teste | Técnica utilizada | Testes de aceite cobertos | Testes de falha cobertos | Resultado geral | Link |
|---|---|---|---|---|---|
| CT-01 | Análise de valor de borda | T4 | TF5 | Reprovado | [Acessar página](https://github.com/Campel0/TaNaHora/wiki/CT-01) |
| CT-02 | Análise de valor de borda | - | TF11 | Aprovado | [Acessar página](https://github.com/Campel0/TaNaHora/wiki/CT-02) |
| CT-03 | Partição de equivalência | - | TF6 | Reprovado parcialmente | [Acessar página](https://github.com/Campel0/TaNaHora/wiki/CT-03) |
| CT-04 | Tabela de decisão | - | TF16 | Reprovado | [Acessar página](https://github.com/Campel0/TaNaHora/wiki/CT-04) |
| CT-05 | Partição de equivalência | - | TF17 | Reprovado | [Acessar página](https://github.com/Campel0/TaNaHora/wiki/CT-05) |
| CT-06 | Tabela de decisão | T21 | - | Reprovado | [Acessar página](https://github.com/Campel0/TaNaHora/wiki/CT-06) |
| CT-07 | Partição de equivalência | T8, T9, T24 | TF10, TF18, TF19 | Aprovado | [Acessar página](https://github.com/Campel0/TaNaHora/wiki/CT-07) |
| CT-08 | Partição de equivalência | T8, T9, T24 | TF10, TF18, TF19 | Aprovado | [Acessar página](https://github.com/Campel0/TaNaHora/wiki/CT-07) |
| CT-09 | Partição de equivalência | T8, T9, T24 | TF10, TF18, TF19 | Aprovado | [Acessar página](https://github.com/Campel0/TaNaHora/wiki/CT-07) |
| CT-10 | Partição de equivalência | T8, T9, T24 | TF10, TF18, TF19 | Aprovado | [Acessar página](https://github.com/Campel0/TaNaHora/wiki/CT-07) |
| CT-11 | Partição de equivalência | T8, T9, T24 | TF10, TF18, TF19 | Aprovado | [Acessar página](https://github.com/Campel0/TaNaHora/wiki/CT-07) |
| CT-12 | Partição de equivalência | T8, T9, T24 | TF10, TF18, TF19 | Aprovado | [Acessar página](https://github.com/Campel0/TaNaHora/wiki/CT-07) |
| CT-13 | Partição de equivalência | T8, T9, T24 | TF10, TF18, TF19 | Aprovado | [Acessar página](https://github.com/Campel0/TaNaHora/wiki/CT-07) |
| CT-14 | Partição de equivalência | T8, T9, T24 | TF10, TF18, TF19 | Aprovado | [Acessar página](https://github.com/Campel0/TaNaHora/wiki/CT-07) |
| CT-15| Partição de equivalência | T8, T9, T24 | TF10, TF18, TF19 | Aprovado | [Acessar página](https://github.com/Campel0/TaNaHora/wiki/CT-07) |
| CT-16 | Partição de equivalência | T8, T9, T24 | TF10, TF18, TF19 | Aprovado | [Acessar página](https://github.com/Campel0/TaNaHora/wiki/CT-07) |
| CT-17 | Partição de equivalência | T8, T9, T24 | TF10, TF18, TF19 | Aprovado | [Acessar página](https://github.com/Campel0/TaNaHora/wiki/CT-07) |
| CT-18 | Partição de equivalência | T8, T9, T24 | TF10, TF18, TF19 | Aprovado | [Acessar página](https://github.com/Campel0/TaNaHora/wiki/CT-07) |