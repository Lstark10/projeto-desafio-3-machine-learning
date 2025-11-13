# 🛡️ Sistema de Detecção de Fraudes em Transações Financeiras

## 📋 Descrição do Projeto

Este projeto implementa um sistema de machine learning para detecção de fraudes em transações financeiras utilizando o algoritmo **LightGBM**. O modelo é capaz de identificar transações fraudulentas com alta precisão, utilizando técnicas de otimização de hiperparâmetros e validação cruzada estratificada.

## 🎯 Objetivo

Desenvolver um modelo preditivo robusto que consiga:

- Identificar transações fraudulentas com alta precisão (Precision)
- Maximizar a detecção de fraudes (Recall)
- Minimizar falsos positivos
- Encontrar o melhor threshold de classificação através de otimização

## 📊 Dataset

O dataset contém informações sobre transações financeiras com as seguintes características:

### Colunas Principais:

- **ID_Transacao**: Identificador único da transação
- **ID_Cliente**: Identificador único do cliente
- **Estabelecimento**: Nome do estabelecimento
- **Segmento**: Tipo de estabelecimento (Loja Online, Oficina Mecânica, Posto de Combustível, etc.)
- **DataHora**: Data e hora da transação
- **Valor**: Valor da transação
- **Fraude**: Variável target (0 = Não Fraudulenta, 1 = Fraudulenta)

## 🔧 Tecnologias Utilizadas

### Bibliotecas Principais:

- **LightGBM**: Modelo de gradient boosting para classificação
- **Optuna**: Otimização de hiperparâmetros
- **Pandas**: Manipulação de dados
- **NumPy**: Operações numéricas
- **Scikit-learn**: Métricas e validação cruzada
- **Plotly**: Visualizações interativas
- **Matplotlib/Seaborn**: Visualizações estáticas
- **SciPy**: Testes estatísticos
- **Joblib**: Serialização do modelo

## 🚀 Instalação

OBS: Caso queira optar por executar em ambientes como google collab ou anaconda jupyter, basta descomentar a primeira célula do arquivo .ipynb e executar o arquivo caso esteja faltando alguma dependencia. É uma alternativa ao arquivo de requirements.txt.

### Pré-requisitos

- Python 3.12

### Passos de Instalação

1. Clone o repositório ou baixe os arquivos do projeto

2. Instale as dependências:

```bash
pip install -r requirements.txt
```

## 📁 Estrutura do Projeto

```
desafio 3/
│
├── dataset.csv                    # Dataset com transações
├── modelo_antifraude.ipynb        # Notebook principal com todo o pipeline
├── modelo_antifraude.pkl          # Modelo treinado (gerado após execução)
├── requirements.txt               # Dependências do projeto
└── README.md                      # Documentação do projeto
```

## 🔍 Pipeline do Projeto

### 1. **Análise Exploratória de Dados (EDA)**

- Carregamento e visualização dos dados
- Análise estatística descritiva
- Visualização de distribuições (histogramas, boxplots, gráficos de barras)
- Análise de correlações
- Testes de hipótese (ANOVA) entre variáveis numéricas e target

### 2. **Feature Engineering**

A partir da coluna `DataHora`, foram criadas as seguintes features:

- **Hora**: Hora do dia da transação
- **Dia_Semana**: Dia da semana (0-6)
- **Mes**: Mês da transação

### 3. **Seleção de Features**

Features selecionadas para o modelo:

- `Hora`
- `Valor`

### 4. **Modelagem**

- **Algoritmo**: LightGBM (Light Gradient Boosting Machine)
- **Técnica de Validação**: Stratified K-Fold Cross-Validation (5 folds)
- **Métrica Principal**: Average Precision (AUC-PR)
- **Abordagem**: Modelo otimizado para dados desbalanceados

### 5. **Otimização de Threshold**

- Análise da curva Precision-Recall
- Determinação do melhor threshold para maximizar recall mantendo precisão aceitável
- Otimização com Optuna para encontrar o melhor valor de `min_precision`

### 6. **Otimização de Hiperparâmetros**

Utilização do **Optuna** para:

- Otimizar o parâmetro `min_precision`
- Maximizar o recall do modelo
- 30 trials de otimização

### 7. **Avaliação do Modelo**

Métricas utilizadas:

- **AUC-PR** (Area Under Precision-Recall Curve)
- **Precision** (Precisão)
- **Recall** (Revocação)
- **F1-Score**
- **Matriz de Confusão**

## 📈 Resultados

O modelo final é avaliado utilizando:

- Curva Precision-Recall
- Matriz de Confusão
- Relatório de Classificação completo
- Threshold otimizado para balancear precisão e recall

## 💾 Salvamento do Modelo

O modelo treinado é salvo utilizando **joblib**:

```python
joblib.dump(final_model, 'modelo_antifraude.pkl')
```

Para carregar o modelo:

```python
import joblib
modelo = joblib.load('modelo_antifraude.pkl')
```

## 🎨 Visualizações

O projeto inclui diversas visualizações:

- Histogramas de variáveis numéricas
- Gráficos de barras para variáveis categóricas
- Boxplots por classe de fraude
- Matriz de correlação
- Curva Precision-Recall
- Matriz de Confusão

## 🧪 Como Usar

### Executar o Notebook Completo:

1. Abra o arquivo `modelo_antifraude.ipynb` no Jupyter Notebook ou VS Code
2. Execute todas as células sequencialmente
3. O modelo será treinado e salvo automaticamente

### Fazer Predições:

```python
import joblib
import pandas as pd

# Carregar o modelo
modelo = joblib.load('modelo_antifraude.pkl')

# Preparar dados de entrada
dados_novos = pd.DataFrame({
    'Hora': [14, 2, 23],
    'Valor': [150.00, 500.00, 1200.00]
})

# Fazer predições
probabilidades = modelo.predict(dados_novos)
predicoes = (probabilidades >= best_threshold).astype(int)

print(f"Probabilidades: {probabilidades}")
print(f"Predições: {predicoes}")
```

## ⚙️ Parâmetros do Modelo

```python
params = {
    'objective': 'binary',
    'metric': 'average_precision',
    'boosting_type': 'gbdt',
    'random_state': 42,
    'verbose': 0,
    'is_unbalance': True
}
```

## 🔬 Metodologia de Validação

- **Stratified K-Fold**: 5 folds
- Garantia de distribuição proporcional de fraudes em cada fold
- Agregação de probabilidades de todos os folds para avaliação
- Determinação de threshold ótimo baseado em toda a validação cruzada

## 📝 Observações Importantes

- O dataset apresenta **desbalanceamento de classes** (fraudes são minoria)
- O parâmetro `is_unbalance=True` do LightGBM ajuda a lidar com esse desbalanceamento
- A escolha do threshold é crítica para balancear precisão e recall
- A métrica Average Precision (AUC-PR) é mais adequada que AUC-ROC para dados desbalanceados
