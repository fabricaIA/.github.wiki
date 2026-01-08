# 🤖 Autoencoder

> **Status:** 🟨 Em Revisão    
> **Tags:** #NaoSupervisionado #DeepLearning #DeteccaoDeAnomalias #ReducaoDimensional  

---

## 📝 O que é o modelo?

O **Autoencoder** é um modelo de *Deep Learning não supervisionado* cujo objetivo principal é **aprender os padrões normais dos dados**, comprimindo a informação de entrada em uma representação menor e, em seguida, reconstruindo-a da forma mais fiel possível.  
Ele não realiza classificação direta, mas é amplamente utilizado para **detecção de anomalias**, **redução de dimensionalidade** e **aprendizado de representações**.

No contexto do projeto, o Autoencoder aprende como são contratos “típicos” e apresenta maior erro ao tentar reconstruir contratos fora desse padrão, o que pode indicar **riscos, inconsistências ou possíveis aditivos**.

---

## 💡 Como funciona?

> A ideia do Autoencoder é semelhante a um processo de compressão e descompressão de arquivos.

Imagine que você compacta um contrato em um arquivo ZIP (encoder) e depois o descompacta (decoder).
Se o contrato segue um padrão comum, a reconstrução será muito próxima do original.
Se o contrato for muito diferente do padrão, a reconstrução será pior — e esse erro se torna um sinal de alerta.

### Lógica do modelo

* **Entrada:** Vetores numéricos representando contratos (valores, prazos, indicadores, embeddings de texto etc.).  
* **Processamento:** O Encoder reduz a dimensionalidade dos dados, criando uma representação comprimida (espaço latente).  
* **Saída:** A reconstrução da entrada original e o erro de reconstrução, que pode ser usado como métrica de anomalia.

### Requisitos

* **Escalonamento:**    
    ✅ Sim — é altamente recomendado normalizar ou padronizar os dados.  
* **Dados faltantes:**    
    ❌ Não aceita NaN — é necessário tratamento ou imputação prévia.  
* **Sensibilidade a outliers:**    
    ⚠️ Sim — é necessário tratamento ou imputação prévia.

---

## ⚙ Principais Hiperparâmetros

| Hiperparâmetro | Função | Impacto |
|---|---|---|
| encoding_dim | tamanho do espaço latente | Controla compressão e capacidade |
| hidden_layers | Arquitetura da rede | Afeta complexidade |
| activation | Função de ativação | Impacta convergência |
| learning_rate | Taxa de aprendizado | Estabilidade do treino |
| batch_size | Tamanho do batch de treinamento | Uso de memória |
| epochs | Épocas de treino | Over/underfitting |
| loss | Função de perda (ex.: MSE, MAE) | Qualidade da reconstrução |

---

## ⚠️ Atenção aos erros de principiante!

* Esperar classificação direta  
* Não normalizar dados  
* Treinar com dados anômalos  
* Arquitetura mal dimensionada  

---

## 📈 Vantagens & Limitações

| ✅ Vantagens | ❌ Limitações |
|---|---|
Não requer dados rotulados | Não é um modelo de classificação direta |
Detecta anomalias | Difícil interpretação |
Reduz dimensionalidade | Sensível à arquitetura |

---

## 🧩 Quando usar?

* Bases sem rótulos  
* Detecção de contratos fora do padrão  
* Pré-processamento para outros modelos  

---

## 🎮 Implementação Rápida

```python
from tensorflow.keras.models import Model
from tensorflow.keras.layers import Input, Dense

input_layer = Input(shape=(X_train.shape[1],))
encoded = Dense(16, activation='relu')(input_layer)
decoded = Dense(X_train.shape[1], activation='linear')(encoded)

autoencoder = Model(input_layer, decoded)
autoencoder.compile(optimizer='adam', loss='mse')
autoencoder.fit(X_train, X_train, epochs=50, batch_size=32)
```
