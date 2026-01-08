# 🤖 LightGBM (Light Gradient Boosting Machine)

> **Status:** 🟨 Em Revisão    
> **Tags:** #Supervisionado #MachineLearning #Classificacao #Regressao #TabularData #GradientBoosting  

---

## 📝 O que é o modelo?

O **LightGBM** é um algoritmo de *Machine Learning supervisionado* baseado em **Gradient Boosting com árvores de decisão**, desenvolvido para ser **rápido, eficiente e altamente performático**, especialmente em bases de dados tabulares.  
Ele é amplamente utilizado em problemas de **classificação e regressão**, destacando-se por lidar muito bem com **relações não lineares**, grandes volumes de dados e variáveis categóricas codificadas.

No contexto do projeto, o LightGBM é um dos modelos mais indicados para classificar contratos que possuem ou não aditivo, utilizando informações como valores, prazos, histórico da empresa e território.

---

## 💡 Como funciona?

> Pense no LightGBM como uma equipe de “especialistas”. Cada árvore aprende a corrigir os erros cometidos pelas árvores anteriores, tornando o modelo cada vez melhor.

### Lógica do modelo

- **Entrada:**  
  Recebe um conjunto de features numéricas e categóricas (já codificadas), como valor do contrato, prazo, indicadores de execução e histórico do contratado.

- **Processamento:**  
  O modelo constrói árvores de decisão **uma após a outra**.  
  Cada nova árvore foca nos erros das anteriores, ajustando gradualmente as previsões.  
  O LightGBM se diferencia por crescer as árvores **leaf-wise** (por folhas), o que geralmente gera modelos mais precisos e rápidos.

- **Saída:**  
  Produz uma previsão final:
  - Classe (ex.: tem aditivo / não tem aditivo)
  - Probabilidade associada à previsão

### Requisitos

- **Escalonamento:**  
  ❌ Não precisa de normalização ou padronização.

- **Dados faltantes:**  
  ✅ Aceita valores ausentes (NaN) nativamente.

- **Sensibilidade a outliers:**  
  ⚠️ Menos sensível que modelos lineares, mas outliers extremos ainda podem impactar.

---

## ⚙ Principais Hiperparâmetros

Os hiperparâmetros abaixo são os mais relevantes e comumente utilizados em **GridSearch / RandomSearch**.

| Hiperparâmetro | Função | Impacto |
| :--- | :--- | :--- |
| `num_leaves` | Número máximo de folhas por árvore | Aumentar → modelo mais complexo (risco de overfitting). Diminuir → modelo mais simples |
| `max_depth` | Profundidade máxima da árvore | Limita complexidade; valores baixos ajudam a regular |
| `learning_rate` | Taxa de aprendizado | Menor → treino mais estável e lento; maior → risco de overfitting |
| `n_estimators` | Número de árvores | Mais árvores → maior capacidade, mas maior custo |
| `min_data_in_leaf` | Mínimo de amostras por folha | Aumentar ajuda a reduzir overfitting |
| `feature_fraction` | Fração de features usadas por árvore | Ajuda na regularização |
| `bagging_fraction` | Fração de dados usada por árvore | Reduz variância |
| `bagging_freq` | Frequência do bagging | Controla amostragem |

---

## ⚠️ Atenção aos erros de principiante!

- Usar `num_leaves` muito alto sem regularização.  
- Não limitar `max_depth`, causando overfitting.  
- Aumentar `learning_rate` achando que “treina mais rápido”.  
- Usar poucas árvores com learning rate baixo.  
- Fazer feature engineering ruim e esperar que o modelo “resolva tudo”.  
- Ignorar validação cruzada.  
- Comparar métricas sem considerar desbalanceamento de classes.

---

## 📈 Vantagens & Limitações

| ✅ Vantagens | ❌ Limitações |
|:--- | :--- |
Alto desempenho em dados tabulares | Baixa interpretabilidade direta |
Treinamento rápido e eficiente | Sensível a hiperparâmetros |
Lida bem com não linearidades | Pode overfitar sem regularização |
Não exige feature scaling | Mais complexo que modelos lineares |
Aceita dados faltantes | Difícil explicar decisões para público leigo |

---

## 🧩 Quando usar?

- Quando o problema envolve **dados tabulares estruturados**.  
- Quando modelos lineares não capturam bem o padrão.  
- Em problemas de **classificação binária**, como identificar contratos com aditivo.  
- Quando performance é mais importante que interpretabilidade total.  
- Como modelo principal após um baseline simples.

### 📋 Aplicações

- No projeto: classificação de contratos com ou sem aditivo.  
- Sistemas de crédito e risco financeiro.  
- Detecção de fraudes.  
- Previsão de churn.  
- Competição de dados (Kaggle).

---

## 🎮 Implementação Rápida

A implementação abaixo utiliza **Python com a biblioteca LightGBM integrada ao scikit-learn**.

```python
# Biblioteca: lightgbm + scikit-learn
from lightgbm import LGBMClassifier
from sklearn.model_selection import train_test_split

# Instancia do modelo
model = LGBMClassifier(
    n_estimators=300,
    learning_rate=0.05,
    num_leaves=31,
    max_depth=-1,
    random_state=42
)

# Fluxo padrão
model.fit(X_train, y_train)
y_pred = model.predict(X_test)
y_proba = model.predict_proba(X_test)[:, 1]
