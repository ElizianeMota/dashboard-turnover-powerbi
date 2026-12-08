# Dashboard de Turnover | Power BI

Painel de turnover de uma rede de varejo **fictícia** (VarejoNE S.A., cerca de 560 pessoas em Pernambuco), de jan/2024 a dez/2025. Mostra quanto o quadro gira, onde as saídas se concentram e quanto isso custa.

**Ferramentas:** Power BI Desktop · DAX · Power Query

> Base 100% fictícia, a mesma do projeto [people-analytics-headcount-remuneracao](https://github.com/ElizianeMota/people-analytics-headcount-remuneracao). Colaboradores identificados só por código, sem nome, CPF ou data de nascimento.

## Páginas

**1. Visão geral:** headcount, desligamentos, turnover dos últimos 12 meses (total e voluntário), custo estimado, evolução mensal e comparação entre admissões e desligamentos.

![Visão geral](img/pagina1.png)

**2. Por que as pessoas saem:** tipo de saída, tempo de casa na saída, saídas nos primeiros 90 dias e uma matriz por área e cargo com destaque para os cargos críticos.

![Por que as pessoas saem](img/pagina2.png)

## Indicadores (2025)

| Indicador | Valor |
|---|---|
| Turnover (12 meses) | 38,3% |
| Turnover voluntário | 20,8% |
| Desligamentos | 197, dos quais 131 em Lojas |
| Custo estimado do turnover | R$ 1,18 milhão |

## Decisões de modelagem

- **Tabelas sem relacionamento:** cada pessoa tem duas datas (admissão e desligamento), então as medidas filtram o calendário por conta própria em vez de depender de uma relação ativa.
- **Turnover de 12 meses:** desligamentos dos últimos 12 meses divididos pela média do headcount no fim de cada um desses meses. É a mesma definição usada no [diagnóstico de turnover para PMEs](https://github.com/ElizianeMota/diagnostico-turnover-pme).
- **Custo estimado:** reposição (R$ 1.500) + 30 dias de vaga vazia + 50% de um salário em treinamento. As premissas são medidas próprias e podem ser trocadas no modelo. Fim de contrato planejado não entra.

Todas as medidas estão em [`medidas_dax.md`](medidas_dax.md), e o tema de cores em [`tema_people_analytics.json`](tema_people_analytics.json).

## Estrutura

```
├── dashboard_turnover.pbix
├── dados/
│   ├── colaboradores.csv
│   └── calendario.csv
├── medidas_dax.md
├── tema_people_analytics.json
└── img/
```

---

Feito por **Eliziane Mota**, Analista de RH | People Analytics · [LinkedIn](https://www.linkedin.com/in/eliziane-mota/)
