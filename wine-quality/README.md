# Desafio da Qualidade do Vinho

O dataset do **Wine Quality** contém informações físico-químicas (inputs) e sensoriais (output) de vinhos tintos e brancos da região do Vinho Verde, em Portugal. A variável de saída é a **qualidade do vinho**, dada por especialistas em uma escala de **0 a 10**.

Esse problema pode ser tratado de duas formas:

- **Classificação:** Prever a classe (tinto ou branco) de cada vinho.
- **Regressão:** Prever o valor exato da qualidade (contínuo).

Devido à natureza dos dados:

- As classes são **desbalanceadas** (há muito mais vinhos “médios” do que “ruins” ou “excelentes”).
- Nem todas as variáveis de entrada são necessariamente relevantes.
- Há possibilidade de explorar **detecção de outliers** e **seleção de atributos**.

---

## Tarefas

### 1. Análise Exploratória de Dados (EDA)

- Crie uma coluna para classe “tinto” ou “branco”, de acordo com o dataset.
- Explorar correlações entre variáveis físico-químicas, a qualidade e a classe.
- Identificar outliers e discutir se devem ser removidos.
- Verificar desbalanceamento de classes.

### 2. Implementação de Modelos do Zero (usando apenas **NumPy**)

- Criar ao menos **um modelo de regressão**.
- Criar ao menos **um modelo de classificação**.
- Implementar **funções de custo** adequadas (MSE para regressão; cross-entropy ou accuracy para classificação).
- Implementar **gradiente descendente** ou outra forma de otimização.

### 3. Métricas de Avaliação

- Para regressão: **RMSE, MAE, R²**.
- Para classificação: **Acurácia, Precisão, Recall, F1-score**.
- Comparar os resultados entre classificação e regressão.

### 4. Comparação com Modelos Prontos

- Utilizar bibliotecas como **scikit-learn** para rodar modelos equivalentes (ex: Regressão Linear, Regressão Logística, Random Forest, etc.).
- Comparar desempenho com os modelos implementados manualmente.

### 5. Discussão

- Quais variáveis foram mais relevantes?
- O modelo feito do zero conseguiu competir com os prontos?
- O desbalanceamento de classes afetou os resultados?
- Quais melhorias poderiam ser feitas?

---

## Requisitos

- Usar apenas **NumPy** para implementar os modelos base.
- Usar bibliotecas auxiliares somente para **visualização** (matplotlib, seaborn) e **EDA** (pandas).
- Código bem documentado, com funções organizadas.
- Relatório final em formato **notebook Jupyter**.

---

## Entregáveis

1. **Notebook** com:
    - EDA (gráficos, tabelas e insights).
    - Implementação manual dos modelos.
    - Comparação com modelos prontos.
    - Discussão dos resultados.
    - Referências utilizadas.

---

## Referências

- Cortez, P., Cerdeira, A., Almeida, F., Matos, T., & Reis, J. (2009). *Modeling wine preferences by data mining from physicochemical properties.* Decision Support Systems, 47(4), 547-553.
- Documentação oficial do dataset: [UCI Machine Learning Repository – Wine Quality.](https://archive.ics.uci.edu/dataset/186/wine+quality)
