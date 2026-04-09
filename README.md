# 💳 Previsão de Risco de Crédito com Machine Learning

Este projeto aplica técnicas de **Machine Learning** para prever o risco de crédito de clientes, classificando-os como **"Bons Pagadores"** ou **"Inadimplentes"** com base em dados históricos.

O modelo foi desenvolvido utilizando o algoritmo **Random Forest**, com foco em interpretabilidade e desempenho.

---

## 🚀 Objetivo

Ajudar instituições financeiras a:
- Reduzir riscos de inadimplência
- Melhorar a tomada de decisão na concessão de crédito
- Identificar padrões relevantes no comportamento dos clientes

---

## 🧠 Pipeline do Projeto

O fluxo de desenvolvimento foi dividido nas seguintes etapas:

### 1. 🔧 Limpeza de Dados
- Tratamento de valores nulos utilizando **moda**
- Remoção de colunas irrelevantes (ex: IDs)

### 2. 🏗️ Engenharia de Atributos
- **Ordinal Encoding** → Variáveis com hierarquia  
  _(ex: Escolaridade, Profissão)_
- **One-Hot Encoding** → Variáveis categóricas nominais  
  _(ex: Estado Civil)_

### 3. 🤖 Modelagem
- Algoritmo utilizado: `RandomForestClassifier`
- Treinamento com divisão entre treino e teste

### 4. 📊 Avaliação
- **Acurácia**
- **Matriz de Confusão**
- Análise de erros (falsos positivos e falsos negativos)

---

## 📈 Resultados

- 🎯 **Acurácia:** ~71%

### 🔍 Principais Variáveis (Feature Importance)
As variáveis que mais impactam a decisão do modelo são:

1. 💰 Valor do Empréstimo  
2. 🎂 Idade do Cliente  
3. ⏳ Duração do Empréstimo  

---

## ⚠️ Análise da Matriz de Confusão

O modelo apresenta um comportamento **conservador**:

- ✅ Boa identificação de **bons pagadores**
- ⚠️ Dificuldade em detectar todos os **inadimplentes**
- 📌 Presença de **falsos positivos**

> 💡 Isso indica que o modelo pode ser ajustado para melhorar o recall da classe de inadimplentes.

---

## 🛠️ Como Executar o Projeto

1. Clone o repositório: `git clone https://github.com/lucasm-brandao/Projeto-Credito-MachineLearning`
2. Instale as dependências: `pip install -r requirements.txt`
3. Execute o notebook: `jupyter notebook analise_credito.ipynb`

---
[cite_start]Desenvolvido por [Lucas de Moraes Brandão](https://www.linkedin.com/in/lucas-mbrandao/) - Estudante de Ciência da Computação @ **UFRJ**[cite: 1, 8].