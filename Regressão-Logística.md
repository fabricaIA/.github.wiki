## O que é o modelo?
A regressão logística é um modelo utilizado para problemas de classificação, especialmente quando a tarefa é decidir entre duas opções, como “sim” ou “não”. Apesar do nome conter a palavra “regressão”, ela não é usada para prever valores contínuos (regressão linear), mas sim para estimar a probabilidade de um dado pertencer a uma determinada classe. No contexto do projeto, ela pode ser usada para estimar a probabilidade de um contrato possuir ou não aditivo, seja de valor ou de prazo.

## Como ele funciona (intuição)?
O funcionamento do modelo pode ser entendido imaginando uma linha que separa dois grupos de dados. No contexto do projeto, cada contrato seria representado como um ponto, formado a partir de suas características, como valor, prazo e histórico do contratado. A regressão logística tenta encontrar a melhor linha (ou plano, quando há muitas variáveis) que separe contratos com aditivo de contratos sem aditivo. Em vez de apenas dizer a classe final, o modelo calcula uma probabilidade entre 0 e 1, indicando o quão confiante ele está de que aquele contrato pertence à classe “com aditivo”. Quanto mais distante o ponto estiver da linha de separação, maior é essa confiança.

## Principais hiperparâmetros

| Parâmetro | Explicação |
|--------|------------------|
| C | Controla a regularização do modelo (valores menores deixam o modelo mais simples) |
| penalty | Tipo de regularização (l1, l2, elasticnet) |
| solver | Algoritmo usado para treinar o modelo (lbfgs, liblinear, saga) |
| max_iter | número máximo de iterações do treinamento |
| class_weight | define pesos para classes desbalanceadas (balanced ou valores customizados) |

## Vantagens
- Simples de entender e implementar.
- Rápido para treinar e prever.
- Fácil de interpretar, especialmente os coeficientes.
- Retorna probabilidades bem calibradas.
- Ótimo modelo de baseline para comparação com modelos mais complexos.

## Limitações
- Assume relação linear entre as variáveis e a decisão final.
- Não lida bem com padrões complexos e não lineares.
- Sensível a outliers.
- Pode exigir normalização ou padronização das variáveis para convergir corretamente.

## Quando usar?

- Como primeiro modelo do projeto (baseline).
- Quando interpretabilidade é importante.
- Em bases pequenas ou médias.
- Em problemas de classificação binária ou multiclasse simples.
- Quando é importante obter probabilidades confiáveis.

## Exemplos de aplicações reais

- No projeto: classificar se um contrato terá ou não aditivo com base em valor/prazo.
- Detecção de spam em e-mails.
- Apoio a diagnósticos médicos iniciais.
- Previsão de clique em anúncios (CTR).

## Armadilhas comuns

- ❌ Não aplicar feature scaling (ex.: StandardScaler ou MinMaxScaler).
- ❌ Ignorar avisos de não convergência do modelo.
- ❌ Não tratar classes desbalanceadas.
- ❌ Usar o modelo em problemas claramente não lineares sem engenharia de atributos.
- ❌ Interpretar probabilidades sem validar o modelo.