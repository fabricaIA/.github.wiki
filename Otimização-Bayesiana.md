## O que é Otimização Bayesiana?

A Otimização Bayesiana (Bayesian Optimization) é um método de busca inteligente para encontrar os melhores hiperparâmetros de um modelo de aprendizado de máquina quando a avaliação de cada configuração é cara ou demorada. 
Ao treinar um modelo, é necessário escolher hiperparâmetros como taxa de aprendizado, profundidade de árvores, número de neurônios, entre outros. Contudo, testar cada combinação exige treinar e validar o modelo, o que pode consumir muito tempo e recursos computacionais.

## Principais características

* **Eficiência amostral:** encontra boas soluções com menos avaliações da função objetivo. 
* **Aprendizado iterativo:** utiliza os resultados anteriores para guiar a busca. 
* **Balanceamento entre exploração e exploração:** procura tanto regiões promissoras quanto áreas ainda pouco conhecidas. 
* **Adequada para funções caras de avaliar:** especialmente útil quando treinar o modelo leva minutos, horas ou até dias. 
* **Otimização de caixa-preta (black-box):** não requer conhecimento da forma matemática da função objetivo nem o cálculo de gradientes. 


## Como funciona?

A Otimização Bayesiana constrói um modelo probabilístico da função objetivo (por exemplo, a acurácia do modelo em função dos hiperparâmetros) e utiliza esse modelo para estimar quais regiões do espaço de busca parecem mais promissoras. A cada nova avaliação, o modelo é atualizado com as informações obtidas, tornando as próximas escolhas mais inteligentes. 

> Imagine que você está tentando melhorar a qualidade da sua conexão para jogar online. Você pode alterar várias configurações do roteador, como: Canal de transmissão; Frequência (2,4 GHz ou 5 GHz); Largura de banda; Algumas opções avançadas de desempenho.
O problema é que cada vez que você muda uma configuração, precisa testar a conexão, jogar algumas partidas e medir a latência. Isso leva tempo. A Otimização Bayesiana funciona de forma mais inteligente. Após cada teste, ela "aprende" algo sobre o comportamento da rede. Se percebe que determinadas configurações reduziram bastante a latência, passa a investigar configurações parecidas. Ao mesmo tempo, ocasionalmente testa opções diferentes para verificar se existe uma configuração ainda melhor. 


### Requisitos

- **Definição do espaço de busca:** é necessário especificar quais hiperparâmetros serão otimizados e seus respectivos intervalos de valores.
- **Função objetivo:** deve existir uma métrica capaz de avaliar o desempenho de cada configuração testada, como acurácia, precisão, recall, F1-score ou erro médio.
- **Capacidade de avaliação:** o modelo deve poder ser treinado e validado para cada conjunto de hiperparâmetros sugerido pelo algoritmo.
- **Tempo de processamento elevado:** a técnica é mais vantajosa quando cada avaliação é relativamente custosa, pois seu principal benefício é reduzir a quantidade de testes necessários.
- **Número limitado de avaliações:** normalmente é utilizada quando não é viável testar todas as combinações possíveis de hiperparâmetros.


## Vantagens & Limitações

| Vantagens | Limitações |
|:---|:---|
| Encontra boas configurações com menos testes do que Grid Search e Random Search. | Pode se tornar menos eficiente em espaços de busca com muitas dimensões (muitos hiperparâmetros). |
| Reduz o custo computacional quando o treinamento do modelo é demorado. | Possui maior complexidade de implementação em comparação com métodos de busca simples. |
| Aprende com os resultados anteriores e direciona a busca para regiões promissoras. | O modelo probabilístico utilizado adiciona um custo computacional extra ao processo de otimização. |
| Equilibra exploração de novas regiões e aproveitamento de boas configurações já encontradas. | O desempenho depende da escolha adequada da função de aquisição e dos parâmetros da otimização. |
| Funciona bem para problemas de otimização do tipo "caixa-preta", sem exigir gradientes. | Pode não trazer vantagens significativas quando a avaliação do modelo é muito rápida. |
| Geralmente encontra soluções de alta qualidade com um número limitado de avaliações. | Pode convergir para regiões subótimas caso o modelo probabilístico represente mal o espaço de busca. |


## Quando usar?

- Quando o treinamento e a avaliação do modelo forem computacionalmente caros ou demorados.
- Quando houver poucos recursos para testar um grande número de combinações de hiperparâmetros.
- Quando o espaço de busca dos hiperparâmetros for grande e inviável de explorar exaustivamente.
- Quando se deseja obter bons resultados com menos avaliações do que métodos como Grid Search.
- Quando a função objetivo for uma "caixa-preta", ou seja, não houver uma expressão matemática simples para otimizar diretamente.
- Quando o objetivo for maximizar o desempenho de modelos de Machine Learning ou Deep Learning de forma eficiente.
- Como alternativa mais inteligente a buscas aleatórias em problemas de otimização de hiperparâmetros.


### Aplicações

- **Otimização de hiperparâmetros em Machine Learning:** ajuste automático de parâmetros de modelos como árvores de decisão, Random Forests, XGBoost, redes neurais e SVMs.
- **Deep Learning:** busca eficiente por taxas de aprendizado, número de camadas, tamanho de lotes (*batch size*) e outras configurações de redes neurais.
- **Visão Computacional:** otimização de modelos utilizados em reconhecimento de imagens, detecção de objetos e classificação visual.
- **Processamento de Linguagem Natural (PLN):** ajuste de modelos para tarefas de tradução automática, análise de sentimentos e classificação de textos.
- **Saúde:** ajuste de modelos utilizados na previsão de doenças, apoio ao diagnóstico e análise de exames médicos.

## Implementação Rápida

A implementação é feita utilizando Python com a biblioteca Optuna.

```python
# Biblioteca: Optuna
import optuna
from sklearn.ensemble import RandomForestClassifier

# Função objetivo
def objective(trial):

    # Espaço de busca dos hiperparâmetros
    n_estimators = trial.suggest_int("n_estimators", 50, 300)
    max_depth = trial.suggest_int("max_depth", 2, 20)

    # Modelo com os hiperparâmetros sugeridos
    model = RandomForestClassifier(
        n_estimators=n_estimators,
        max_depth=max_depth,
        random_state=42
    )

    # Fluxo padrão
    model.fit(X_train, y_train)

    # Retorna a métrica a ser otimizada
    return model.score(X_test, y_test)

# Processo de otimização
study = optuna.create_study(direction="maximize")
study.optimize(objective, n_trials=50)

# Melhores hiperparâmetros encontrados
best_params = study.best_params

# Modelo final
model = RandomForestClassifier(**best_params, random_state=42)
model.fit(X_train, y_train)

# Predição
y_pred = model.predict(X_test)
```


## Referências e Links Adicionais

### Documentação Oficial

- Optuna (Documentação Oficial): https://optuna.readthedocs.io/
- API Reference do Optuna: https://optuna.readthedocs.io/en/stable/reference/index.html


