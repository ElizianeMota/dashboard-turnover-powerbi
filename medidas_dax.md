# Medidas DAX

No arquivo `.pbix` as medidas ficam na tabela `colaboradores`, separadas nas pastas **Quadro**, **Turnover** e **Custo**. Para recriar, use **Nova medida** e cole cada uma abaixo.

> As tabelas `colaboradores` e `calendario` ficam **sem relacionamento**. As medidas filtram as datas por conta própria, porque cada pessoa tem duas datas (admissão e desligamento).
>
> O `+ 0` no fim das contagens faz um mês sem movimento aparecer como zero nos gráficos, em vez de sumir. Nos visuais por categoria (tipo de saída, tempo de casa) filtrei a categoria em branco, que corresponde a quem ainda está na empresa.

## Parâmetros do custo

```dax
Custo Reposição (R$) = 1500
```
```dax
Dias Vaga Vazia = 30
```
```dax
% Treinamento = 0.5
```

## Quadro

```dax
Headcount =
VAR fim = MAX ( calendario[data] )
RETURN
    COUNTROWS (
        FILTER (
            colaboradores,
            colaboradores[data_admissao] <= fim
                && ( ISBLANK ( colaboradores[data_desligamento] ) || colaboradores[data_desligamento] > fim )
        )
    ) + 0
```
```dax
Headcount Início =
VAR d = MIN ( calendario[data] ) - 1
RETURN
    COUNTROWS (
        FILTER (
            colaboradores,
            colaboradores[data_admissao] <= d
                && ( ISBLANK ( colaboradores[data_desligamento] ) || colaboradores[data_desligamento] > d )
        )
    ) + 0
```
```dax
Admissões =
VAR ini = MIN ( calendario[data] )
VAR fim = MAX ( calendario[data] )
RETURN
    COUNTROWS (
        FILTER ( colaboradores, colaboradores[data_admissao] >= ini && colaboradores[data_admissao] <= fim )
    ) + 0
```
```dax
Desligamentos =
VAR ini = MIN ( calendario[data] )
VAR fim = MAX ( calendario[data] )
RETURN
    COUNTROWS (
        FILTER ( colaboradores, colaboradores[data_desligamento] >= ini && colaboradores[data_desligamento] <= fim )
    ) + 0
```
```dax
Desligamentos Voluntários =
CALCULATE ( [Desligamentos], colaboradores[grupo_saida] = "Voluntária" ) + 0
```

## Turnover

```dax
Turnover Mensal % =
DIVIDE ( [Desligamentos], ( [Headcount Início] + [Headcount] ) / 2 )
```
```dax
Headcount Médio 12m =
VAR fim = MAX ( calendario[data] )
VAR meses =
    FILTER (
        ALL ( calendario ),
        calendario[fim_do_mes] = TRUE ()
            && calendario[data] <= fim
            && calendario[data] > EDATE ( fim, -12 )
    )
RETURN
    AVERAGEX (
        meses,
        VAR d = calendario[data]
        RETURN
            COUNTROWS (
                FILTER (
                    colaboradores,
                    colaboradores[data_admissao] <= d
                        && ( ISBLANK ( colaboradores[data_desligamento] ) || colaboradores[data_desligamento] > d )
                )
            )
    )
```
```dax
Desligamentos 12m =
VAR fim = MAX ( calendario[data] )
VAR ini = EDATE ( fim, -12 ) + 1
RETURN
    COUNTROWS (
        FILTER ( colaboradores, colaboradores[data_desligamento] >= ini && colaboradores[data_desligamento] <= fim )
    ) + 0
```
```dax
Turnover 12m % =
DIVIDE ( [Desligamentos 12m], [Headcount Médio 12m] )
```
```dax
Turnover Voluntário 12m % =
DIVIDE (
    CALCULATE ( [Desligamentos 12m], colaboradores[grupo_saida] = "Voluntária" ),
    [Headcount Médio 12m]
)
```
```dax
% Saídas com menos de 90 dias =
DIVIDE ( CALCULATE ( [Desligamentos], colaboradores[meses_de_casa_na_saida] < 3 ), [Desligamentos] )
```

## Custo

Mesmas premissas do projeto [diagnostico-turnover-pme](https://github.com/ElizianeMota/diagnostico-turnover-pme): reposição + dias com a vaga vazia + treinamento. Fim de contrato planejado não entra.

```dax
Custo Estimado do Turnover =
VAR ini = MIN ( calendario[data] )
VAR fim = MAX ( calendario[data] )
VAR reposicao = [Custo Reposição (R$)]
VAR dias = [Dias Vaga Vazia]
VAR treino = [% Treinamento]
RETURN
    SUMX (
        FILTER (
            colaboradores,
            colaboradores[data_desligamento] >= ini
                && colaboradores[data_desligamento] <= fim
                && colaboradores[grupo_saida] <> "Fim de contrato"
        ),
        reposicao + colaboradores[salario] * dias / 30 + colaboradores[salario] * treino
    )
```
```dax
Custo por Desligamento =
DIVIDE ( [Custo Estimado do Turnover], CALCULATE ( [Desligamentos], colaboradores[grupo_saida] <> "Fim de contrato" ) )
```

## Formatação

| Medida | Formato |
|---|---|
| Turnover Mensal %, Turnover 12m %, Turnover Voluntário 12m %, % Saídas com menos de 90 dias | Porcentagem, 1 casa decimal |
| Custo Estimado do Turnover, Custo por Desligamento | Moeda R$, sem casas decimais |
| Headcount Médio 12m | Número, sem casas decimais |
