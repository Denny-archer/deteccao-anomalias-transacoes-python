# Detecção de Anomalias em Transações em Python

Projeto de análise de dados e Machine Learning desenvolvido para identificar transações potencialmente fraudulentas utilizando Python.

## Sobre o projeto

Fraudes em transações financeiras representam um problema relevante para instituições financeiras e empresas de pagamento.

Neste projeto foi utilizado um dataset real de transações de cartão de crédito para desenvolver um modelo capaz de classificar transações como normais ou fraudulentas.

O principal desafio encontrado foi o forte desbalanceamento entre as classes.

## Dataset

O dataset possui:

- 284.807 transações
- 30 variáveis preditoras
- 1 variável alvo (`Class`)
- 284.315 transações normais
- 492 transações fraudulentas

Distribuição:

- Classe 0: 99,8273%
- Classe 1: 0,1727%

O dataset é disponibilizado publicamente e contém transações realizadas por cartões de crédito.

## Tecnologias utilizadas

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Imbalanced-learn
- Jupyter Notebook

## Técnicas utilizadas

### Análise exploratória

- Análise das dimensões do dataset
- Análise dos tipos de dados
- Verificação de valores ausentes
- Distribuição das classes
- Análise dos valores das transações

### Balanceamento

Foram avaliadas duas técnicas:

- UnderSampling
- SMOTE

### Feature Engineering

Foi aplicada transformação logarítmica sobre a variável `Amount`:

`Amount_log = log1p(Amount)`

Também foi utilizada padronização com `StandardScaler`.

### Machine Learning

O modelo principal utilizado foi:

- Regressão Logística

Também foram comparadas diferentes estratégias de balanceamento.

### Avaliação

Foram utilizadas as seguintes métricas:

- Precision
- Recall
- F1-Score
- Accuracy
- Matriz de Confusão

Para este problema, o Recall da classe fraudulenta possui importância especial, pois representa a capacidade do modelo de identificar corretamente as fraudes.

### Ajuste de hiperparâmetros

Foi utilizado `GridSearchCV` para testar diferentes combinações de hiperparâmetros da Regressão Logística.

## Estrutura do projeto

```text
deteccao-anomalias-transacoes-python/
│
├── data/
│   └── creditcard.csv
│
├── images/
│
├── notebooks/
│   └── deteccao_fraudes.ipynb
│
├── src/
│
├── .gitignore
├── README.md
└── requirements.txt
