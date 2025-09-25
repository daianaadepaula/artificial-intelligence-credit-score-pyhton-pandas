# 🤖 Inteligência Artificial e Previsão de Score de Crédito

Este projeto tem como objetivo prever o score de crédito dos clientes de um banco utilizando Python e Scikit-Learn.
A análise consiste em preparar os dados, treinar modelos de Machine Learning e identificar qual algoritmo apresenta a melhor acurácia para classificar os clientes em: Ruim, Ok, Bom.
---

## 📋 Pré-requisitos

Antes de rodar o projeto, você precisa ter instalado no seu computador:

- [Python 3.10+](https://www.python.org/downloads/)

Além disso, instale as dependências do projeto:

```bash
pip install pandas scikit-learn
```

## 📂 Estrutura do Projeto
.
├── clientes.csv 
├── inicial.ipynb
├── novos_clientes.csv 
└── README.md 

### 📚 O que eu aprendi com este projeto

* Como preparar dados para Machine Learning (transformação, limpeza, codificação).
* Como separar a base em treino e teste para avaliar o modelo.
* Diferenças entre Random Forest e KNN.
* Como calcular a acurácia e comparar modelos.
* Como utilizar o modelo treinado para prever novos clientes.

### 📝 Observações

* A acurácia ideal depende do desafio da empresa. Em bancos, por exemplo, erros podem trazer altos riscos.
* Para melhorar os resultados, é possível:
	* Testar outros algoritmos (Logistic Regression, XGBoost, SVM, etc.).
	* Aumentar a quantidade e qualidade dos dados de treino.
	* Ajustar parâmetros dos modelos (tuning com GridSearch).

## 🔮 Melhorias Futuras

Para evoluir o projeto, algumas ideias são:

* [ ] Criar pipeline de Machine Learning para automatizar todo o processo.
* [ ] Implementar métricas adicionais além da acurácia (precision, recall, f1-score).
* [ ] Criar dashboards para visualizar os resultados e insights.
* [ ] Explorar aprendizado não supervisionado para segmentação de clientes.
* [ ] Testar balanceamento da base de dados caso haja classes desproporcionais.

