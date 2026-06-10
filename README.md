# Credit Risk Modeling

Projeto completo de modelagem de risco de crédito desenvolvido com base no dataset Home Credit Default Risk, utilizando técnicas de engenharia de dados, feature engineering, machine learning e scorecards para estimativa de Probability of Default (PD).

O objetivo do projeto é reproduzir práticas utilizadas por bancos, fintechs e bureaus de crédito, contemplando todo o ciclo de desenvolvimento de um modelo de risco: desde a construção da base analítica até a interpretação, monitoramento e governança do modelo.

## Objetivos

- Estimar a probabilidade de inadimplência (Probability of Default — PD).
- Desenvolver um score de crédito interpretável.
- Identificar os principais fatores associados ao risco de default.
- Demonstrar práticas de modelagem utilizadas em instituições financeiras.
- Construir um portfólio alinhado a posições de Credit Risk Modeling e Credit Analytics.

## Dataset

**Fonte:**

- Home Credit Default Risk (Kaggle)

**Principais tabelas utilizadas:**

- application_train
- application_test
- bureau
- bureau_balance
- previous_application
- installments_payments
- credit_card_balance
- POS_CASH_balance

**Volume total analisado:**

- Mais de 58 milhões de registros históricos e transacionais.

## Arquitetura do Projeto

```text
project/

├── data/
│   ├── raw/
│   ├── interim/
│   └── processed/
│
├── db/
│   └── home_credit.duckdb
│
├── notebooks/
│
├── src/
│   ├── data/
│   ├── sql/
│   ├── features/
│   ├── modeling/
│   ├── evaluation/
│   ├── explainability/
│   ├── scorecard/
│   └── monitoring/
│
├── reports/
│
└── tests/
```

## Metodologia

O projeto segue uma adaptação do CRISP-DM para modelagem de crédito:

1. Business Understanding
2. Data Understanding
3. Data Quality Assessment
4. Exploratory Data Analysis
5. Feature Engineering
6. Feature Selection
7. Baseline Modeling
8. Advanced Modeling
9. Model Evaluation
10. Interpretability
11. Business Recommendations
12. Monitoring

## Tecnologias

- Python
- SQL
- DuckDB
- Pandas
- NumPy
- Scikit-learn
- LightGBM
- XGBoost
- SHAP
- Matplotlib
- Seaborn

## Principais Técnicas

### Feature Engineering

- Credit-to-Income Ratio
- Debt Indicators
- Delinquency Features
- Bureau Features
- Credit Utilization Features
- Behavioral Features

### Seleção de Variáveis

- Information Value (IV)
- Weight of Evidence (WOE)
- Mutual Information
- Permutation Importance
- SHAP Importance

### Modelagem

- Logistic Regression
- Random Forest
- LightGBM
- XGBoost

### Métricas

- ROC-AUC
- GINI
- KS
- Precision
- Recall
- F1-Score
- PR-AUC
- Calibration Metrics

### Interpretabilidade

- SHAP
- Feature Importance
- Partial Dependence Plots (PDP)
- Segment Analysis

### Monitoramento

- PSI (Population Stability Index)
- CSI (Characteristic Stability Index)
- Drift Detection
- Champion vs Challenger

## Conceitos de Crédito Abordados

- Probability of Default (PD)
- Scorecards
- Weight of Evidence (WOE)
- Information Value (IV)
- Expected Loss (EL)
- Loss Given Default (LGD)
- Exposure At Default (EAD)
- Reject Inference
- Model Monitoring
- Credit Risk Governance

## Resultados

Em desenvolvimento.

Ao final do projeto serão reportadas métricas como:

- ROC-AUC
- GINI
- KS
- Calibration Metrics
- Stability Metrics

## Próximos Passos

- Construção da base analítica consolidada
- Feature Engineering
- Modelagem de PD
- Desenvolvimento de Scorecard
- Interpretabilidade
- Monitoramento
- Governança e MLOps

## Autor

Gabriel de Almeida Farias Cassola

Projeto desenvolvido com foco em posições de Credit Risk Modeling, Credit Analytics, Risk Modeling e Data Science aplicadas ao mercado financeiro.