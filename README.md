# Motoflix Fleet Analytics

**Quais motos a oficina deveria inspecionar primeiro?** A proposta é testar uma fila de triagem com supervisão mecânica. No teste, o modelo sinalizou 67 das 150 motos e identificou 41 das 50 que precisaram de manutenção corretiva.

> Estudo de portfólio de Ronan Rodrigues com dados simulados. Os resultados não descrevem a operação real da Motoflix.

[Abrir análise com resultados](sessao_10.ipynb) · [Dados de motos](dados/motos.csv) · [Serviços](dados/servicos.csv)

## 1. Pergunta e período

A análise combina os gastos com serviços preventivos nos 90 dias até 30/11/2026 com uma pergunta sobre o futuro de cada moto. Haverá manutenção corretiva nos 30 dias seguintes? A classificação estima esse risco. Não mede quantas panes uma inspeção evitaria.

## 2. Dados e qualidade

| Arquivo | Unidade de análise | Duplicatas retiradas | Linhas mantidas |
|---|---|---:|---:|
| motos.csv | Uma moto por id_moto | 7 | 600 |
| servicos.csv | Um serviço por id_servico | 4 | 973 |

O cadastro contém modelo, idade em meses, km desde a última revisão, corretivas nos 12 meses anteriores e o desfecho binário corretiva_30d. O histórico contém data, tipo e custo de cada serviço em reais. Uma moto pode aparecer em vários serviços. O identificador id_moto liga as duas tabelas.

Padronizei os modelos e mantive os cadastros incompletos na categoria NÃO INFORMADO. Dos 973 serviços, 971 têm custo conhecido. Um valor vazio e outro registrado como “pendente” ficaram ausentes. Atribuir zero a ambos reduziria artificialmente o custo médio. Um LEFT JOIN preservou as 112 motos sem serviço registrado nesse período.

## 3. Gastos preventivos

Os gastos conhecidos somaram **R$ 240.050,91**. A média de R$ 247,22 superou a mediana de R$ 212,46 em R$ 34,76. A mediana descreve melhor um atendimento típico porque os poucos serviços caros elevam a média. Aproximadamente 90% dos custos conhecidos ficaram em até R$ 429,10.

![Gasto por modelo e distribuição dos custos por tipo](imagens/analise_custos_motoflix.png)

| Modelo | Motos | Serviços | Custos conhecidos | Gasto conhecido |
|---|---:|---:|---:|---:|
| Factor 150 | 207 | 344 | 343 | R$ 92.075,27 |
| Pop 110 | 210 | 331 | 331 | R$ 82.074,50 |
| CG 160 | 180 | 293 | 292 | R$ 64.552,93 |
| Não informado | 3 | 5 | 5 | R$ 1.348,21 |

A Factor 150 concentrou o maior gasto e o maior volume de serviços. Para comparar custos de manutenção entre modelos, vale medir também gasto por moto e por quilômetro percorrido no mesmo período. A quilometragem desde a revisão não mede a distância percorrida nesses 90 dias.

O método de 1,5 vez o intervalo interquartil apontou 44 custos fora dos limites de −R$ 102,88 e R$ 555,18. Mantive os registros e priorizaria a conferência do serviço 100, uma troca de óleo de R$ 2.450,00. A troca de óleo também teve a maior mediana por tipo, R$ 219,70. O boxplot calcula os limites por tipo, enquanto a análise numérica usa todos os serviços juntos.

## 4. Modelo e validação

Separei uma linha por moto para evitar que motos com mais serviços tivessem maior peso. Usei idade, km desde a revisão e corretivas dos últimos 12 meses. A classe positiva indica pelo menos uma corretiva nos 30 dias seguintes.

Reservei 150 motos para o teste e comparei os modelos nas outras 450 com cinco divisões estratificadas e semente 42. A referência que sempre prevê a classe majoritária teve F1 de 0%. A regressão logística balanceada teve F1 médio de 64,84% e desvio de 6,72 pontos percentuais.

Para escolher o limiar, reuni as previsões de validação de todas as divisões e calculei o F1 global.

| Limiar | Precisão | Recall | F1 |
|---|---:|---:|---:|
| 30% | 47,90% | 91,33% | 62,84% |
| **50%** | **57,81%** | **74,00%** | **64,91%** |
| 70% | 68,22% | 48,67% | 56,81% |

O limiar de 50% maximizou o F1 entre os três candidatos. Se a prioridade fosse identificar mais casos, 30% alcançou o maior recall na validação, com mais alertas indevidos por alerta emitido.

## 5. Teste reservado e decisão

| Acurácia | Precisão | Recall | F1 |
|---:|---:|---:|---:|
| 76,67% | 61,19% | 82,00% | 70,09% |

![Matriz de confusão para 150 motos](imagens/matriz_confusao_motoflix.png)

O modelo detectou 41 corretivas e deixou 9 sem alerta. Das 100 motos sem corretiva, 74 foram classificadas corretamente e 26 receberam alertas indevidos. Inspecionar todas as motos sinalizadas exigiria 67 vagas.

## 6. Piloto proposto

1. Registrar alertas com dados reais em um período futuro e acompanhar cada moto por 30 dias. Manter as revisões programadas e a decisão de imobilização com a equipe mecânica.
2. Comparar a demanda semanal de inspeções com as vagas disponíveis, o tempo de parada e o custo de cada inspeção.
3. Medir guinchos, panes e dias de indisponibilidade em comparação com a rotina atual. Avaliar os custos dos erros antes de rever o limiar em novos dados de desenvolvimento.

A simulação não comprova economia nem desempenho futuro. A divisão aleatória também não avalia mudanças de comportamento da frota ao longo do tempo.

## 7. Como reproduzir

Com Python 3.12, abra um terminal na pasta deste projeto e execute os comandos abaixo. No Windows, use o Python do ambiente virtual para instalar as dependências e iniciar o Jupyter.

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m notebook sessao_10.ipynb
```

Execute as células em ordem. O notebook lê os arquivos da pasta dados, cria o SQLite em memória e grava dois gráficos em imagens. A análise usa Pandas, NumPy, SQLite, Matplotlib, Seaborn e scikit-learn.
