# Aprendizado de Máquina

## 📖 Sobre o Projeto

Este projeto foi desenvolvido para a disciplina de **Aprendizado de Máquina** do curso de **Sistemas de Informação da Universidade do Estado da Bahia (UNEB)**.

O objetivo do trabalho foi analisar e comparar diferentes técnicas de aprendizado de máquina supervisionado e não supervisionado para prever o método contraceptivo utilizado por mulheres com base em características socioeconômicas, educacionais, religiosas e demográficas.

O dataset utilizado foi o **Contraceptive Method Choice**, disponibilizado pela UCI Machine Learning Repository, contendo informações coletadas durante a Pesquisa Nacional de Prevalência de Contraceptivos da Indonésia em 1987.

---

## 🎯 Objetivo

Responder à seguinte pergunta:

> Qual método contraceptivo uma mulher utiliza com base em características sociais, educacionais, religiosas e econômicas?

As classes do problema são:

* **No-use** (não utiliza método contraceptivo)
* **Long-term** (utiliza método de longo prazo)
* **Short-term** (utiliza método de curto prazo)

---

## 📊 Dataset

Características do conjunto de dados:

* 1473 instâncias originais
* 9 atributos preditores
* 1 atributo alvo
* Nenhum valor ausente
* 48 registros duplicados removidos durante o pré-processamento

Principais atributos:

* Idade da esposa
* Escolaridade da esposa
* Escolaridade do marido
* Número de filhos
* Religião
* Situação de trabalho da esposa
* Ocupação do marido
* Índice de padrão de vida
* Exposição à mídia

---

## 🛠️ Pré-processamento

As seguintes etapas foram realizadas:

* Remoção de registros duplicados
* Aplicação de One-Hot Encoding para atributos categóricos nominais
* Preservação dos atributos ordinais
* Padronização dos dados utilizando StandardScaler
* Divisão dos dados em:

  * 80% treinamento
  * 20% teste
* Validação cruzada estratificada com 5 folds

---

## 🤖 Algoritmos Utilizados

### Aprendizado Supervisionado

#### Árvore de Decisão

Foram comparados:

* Modelo Base
* Modelo Otimizado utilizando Grid Search

Hiperparâmetros otimizados:

* max_depth
* criterion
* min_samples_leaf
* min_samples_split
* class_weight

---

#### K-Nearest Neighbors (KNN)

Foram comparados:

* Modelo Base
* Modelo Otimizado utilizando Grid Search

Hiperparâmetros avaliados:

* n_neighbors
* weights
* metric
* p

---

#### Rede Neural Multicamadas (MLP)

Foram comparados:

* Modelo Base baseado na literatura
* Modelo Otimizado utilizando Bayesian Optimization

Hiperparâmetros otimizados:

* Número de camadas ocultas
* Número de neurônios
* Learning Rate

---

### Aprendizado Não Supervisionado

#### K-Means

Utilizado para investigar a existência de agrupamentos naturais no conjunto de dados.

Métricas utilizadas:

* Inércia
* Silhouette Score
* Davies-Bouldin Score

---

## 📈 Resultados

### Árvore de Decisão

| Métrica         | Base   | Otimizada |
| --------------- | ------ | --------- |
| Acurácia        | 40,35% | 53,33%    |
| Precision Macro | 37,94% | 53,82%    |
| Recall Macro    | 37,79% | 52,27%    |
| F1-Score Macro  | 37,95% | 52,16%    |

---

### Rede Neural

| Métrica   | Base   | Otimizada |
| --------- | ------ | --------- |
| Acurácia  | 51,23% | 52,28%    |
| Precision | 52,43% | 53,86%    |
| Recall    | 51,23% | 52,28%    |
| F1-Score  | 50,33% | 52,57%    |

---

### KNN

A otimização apresentou ganhos pouco significativos, indicando que o modelo já estava próximo de sua melhor configuração para este conjunto de dados.

---

### K-Means

Melhor configuração encontrada:

* k = 3 clusters
* Silhouette Score = 0,3828
* Davies-Bouldin Score = 1,1820

Os agrupamentos encontrados refletiram principalmente diferenças socioeconômicas, não correspondendo diretamente às classes reais do problema.

---

## 🏆 Conclusões

Os resultados demonstraram que:

* A Árvore de Decisão foi o algoritmo que mais se beneficiou da otimização de hiperparâmetros.
* A Rede Neural apresentou melhorias consistentes após a Otimização Bayesiana.
* O KNN mostrou desempenho estável, porém pouco sensível à otimização.
* O K-Means identificou perfis socioeconômicos semelhantes, mas não conseguiu reproduzir diretamente os grupos de métodos contraceptivos.

De forma geral, a **Árvore de Decisão Otimizada apresentou o melhor desempenho entre os modelos supervisionados avaliados**, alcançando a maior acurácia e melhor capacidade de generalização.

---

## 👨‍💻 Tecnologias Utilizadas

* Python
* Google Colab
* Pandas
* NumPy
* Scikit-Learn
* TensorFlow / Keras
* Matplotlib
* Seaborn
* Scikit-Optimize

---

## 📚 Referências

* UCI Machine Learning Repository - Contraceptive Method Choice Dataset
* Song (2017) - Predicting Contraceptive Methods Used by Indonesian Women
* Scikit-Learn Documentation
* TensorFlow Documentation

---

Universidade do Estado da Bahia (UNEB)
Curso de Sistemas de Informação
2026
