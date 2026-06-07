# Grid Search

---

## O que é Grid Search?

O Grid Search é um método de otimização de hiperparâmetros focado em encontrar a melhor combinação de parâmetros para maximizar o desempenho de um modelo de machine learning. Ele se destaca por realizar uma busca exaustiva, testando sistematicamente todas as combinações de valores definidas pelo usuário. Sua principal característica é a automatização da seleção de hiperparâmetros, embora possa apresentar alto custo computacional quando o espaço de busca é muito grande. 

## Como funciona?

> Imagine que você está configurando um computador para obter o melhor desempenho em um jogo. Você decide testar diferentes combinações de configurações, como: Qualidade gráfica: baixa, média ou alta; Resolução: Full HD ou 4K; Taxa de atualização: 60 Hz ou 144 Hz.
Em vez de alterar uma configuração de cada vez e escolher com base em tentativa e erro, você testa todas as combinações possíveis e mede o desempenho do jogo em cada uma delas. Ao final, identifica a configuração que oferece o melhor equilíbrio entre qualidade visual e desempenho.

## 📈 Vantagens & Limitações

| ✅ Vantagens | ❌ Limitações |
|:---|:---|
| Simples de implementar e interpretar. | Alto custo computacional quando há muitas combinações de hiperparâmetros. |
| Realiza uma busca exaustiva, reduzindo a chance de ignorar boas configurações. | O tempo de execução cresce rapidamente conforme aumenta o espaço de busca. |
| Pode ser combinado com validação cruzada para resultados mais confiáveis. | Pode desperdiçar recursos avaliando combinações pouco promissoras. |
| Automatiza o processo de ajuste de hiperparâmetros. | Exige que o usuário defina previamente os valores a serem testados. |
| Fácil integração com bibliotecas de machine learning. | Não é eficiente para problemas com muitos hiperparâmetros ou intervalos muito amplos. |
| Produz resultados reproduzíveis e sistemáticos. | Pode se tornar impraticável em modelos complexos e grandes volumes de dados. |

## 🧩 Quando usar?

* Quando se deseja encontrar a melhor combinação de hiperparâmetros de forma sistemática e automatizada.

* Quando o número de hiperparâmetros e valores candidatos é relativamente pequeno.

* Quando há recursos computacionais suficientes para testar todas as combinações possíveis.

* Quando é importante garantir que nenhuma configuração definida pelo usuário seja ignorada.

* Em etapas de ajuste fino (tuning) de modelos como árvores de decisão, Random Forest, SVM e redes neurais.

* Quando se busca um método simples, confiável e amplamente utilizado para otimização de hiperparâmetros.

* Como referência (baseline) para comparar com métodos mais avançados de busca, como Random Search ou otimização bayesiana.

## 🔗 Referências e Links Adicionais

### Documentação oficial
- Scikit-learn — GridSearchCV:
  https://scikit-learn.org/stable/modules/generated/sklearn.model_selection.GridSearchCV.html

- Guia do usuário (Hyperparameter Tuning):
  https://scikit-learn.org/stable/modules/grid_search.html

### Artigos e Blogs de referência
- Scikit-learn: Machine Learning in Python (artigo científico da biblioteca):
  https://arxiv.org/abs/1201.0490

- Comparing Randomized Search and Grid Search (Scikit-learn):
  https://scikit-learn.org/stable/auto_examples/model_selection/plot_randomized_search.html

- Grid Search, Random Search, Genetic Algorithm: A Big Comparison for NAS:
  https://arxiv.org/abs/1912.06059

### Tutoriais
- GridSearchCV | Hyperparameter Tuning | Machine Learning with Scikit-Learn:
  https://www.youtube.com/watch?v=TvB_3jVIHhg

- Grid Search CV Tutorial (Intellipaat):
  https://www.youtube.com/watch?v=csae_xWc1kw

### Fóruns e Comunidades
- Stack Overflow:
  https://stackoverflow.com/questions/tagged/scikit-learn

- Reddit — r/MachineLearning:
  https://www.reddit.com/r/MachineLearning/

- Reddit — r/learnmachinelearning:
  https://www.reddit.com/r/learnmachinelearning/

- Discussões oficiais da comunidade Scikit-learn:
  https://github.com/scikit-learn/scikit-learn/discussions

