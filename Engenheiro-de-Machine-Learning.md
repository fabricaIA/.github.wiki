# 🤖 Engenheiro de Machine Learning

## 1. Descrição do Perfil

**Responsabilidade central:** conceber, desenvolver, avaliar, implantar e manter modelos de Machine Learning (ML) adequados ao problema público, assegurando rigor metodológico, desempenho técnico, explicabilidade, segurança e sustentabilidade ao longo do tempo.

O Engenheiro de Machine Learning atua na interseção entre ciência de dados, estatística e engenharia de software, sendo responsável por transformar dados preparados em modelos capazes de apoiar ou automatizar decisões em processos governamentais. Esse perfil reconhece explicitamente a natureza experimental dos sistemas de ML e os riscos associados a vieses, degradação de desempenho, mudanças de contexto, alucinações em modelos generativos e impactos indesejados em políticas públicas.

No contexto da Fábrica de IA, o Engenheiro de ML não se limita a implementar modelos de IA. Ele estabelece padrões técnicos e operacionais para que a modelagem seja controlada e auditável, assegurando coerência com a governança institucional e legislativa (LGPD). Isso inclui definir critérios de sucesso, formalizar métricas e processos de avaliação, orientar decisões sobre explicabilidade e riscos. Além disso, preparar a transição do experimento para um ativo em operação.

Em termos de prática, o Engenheiro de ML conduz a experimentação com a equipe de Engenharia de Dados: registra configurações e resultados, compara alternativas de forma reprodutiva e seleciona modelos candidatos com base em evidências e estrutura o caminho para monitoramento e implementação. Para isso, é recomendado utilizar ferramentas de rastreamento de experimentos (MLflow e Weights & Biases) e mecanismos de estruturação de pipelines (Kubeflow Pipelines, Airflow e Prefect), em coordenação com a equipe de Engenharia de Software.

Sua atuação se distribui ao longo do ciclo:
- **Viabilidade e Concepção:** traduz o problema institucional em formulação de ML e define métricas e riscos.
- **Desenvolvimento do MVP:** treina e avalia modelos.
- **Piloto:** acompanha o comportamento inicial, ajusta e documenta limitações.
- **Operação:** estabelece rotinas de treinamento, controle de versões e governança de mudanças do modelo.

---

## 2. Competências e Domínios Técnicos

- Domínio de fundamentos de ML e avaliação experimental;
- Capacidade de seleção de atributos, seleção e ajuste de modelos supervisionados e não supervisionados;
- Análise de qualidade, viés e risco no algoritmo;
- Implementação de práticas de MLOps (versionamento, experimentação, registro de modelos e automação);
- Monitoramento contínuo, incluindo detecção de inconsistências e deriva de conceito;
- Aplicação de boas práticas de engenharia de software adaptadas ao ML (testes automatizados, revisão de código e controles de qualidade);
- Princípios de ética e responsabilidade (Responsible AI), incluindo mitigação de vieses e privacidade;
- Compreensão de domínios frequentes do setor público (finanças, saúde, educação, segurança, entre outros) para interpretar resultados no contexto correto.

---

## 3. Atuação predominante no processo

### Etapa I – Entendimento do Problema e Definição de Métricas

Nesta etapa, o Engenheiro de ML atua em conjunto com as áreas demandantes, ciência de dados e governança para traduzir a necessidade institucional em um problema formal de Machine Learning, delimitando escopo, restrições e critérios.

#### Atividades principais

- Caracterizar o problema e o contexto de decisão, identificando objetivo, público afetado, riscos e restrições (LGPD, transparência, explicabilidade e prazos);
- Definir o enquadramento técnico do problema (M1–M2), escolhendo a classe de tarefa mais adequada e as métricas associadas;
- Definir o protocolo de avaliação, incluindo divisão de dados (treino, validação e teste), estratégia de validação e métricas primárias e secundárias;
- Estabelecer baseline e metas, registrando critérios mínimos de desempenho e condições de aceitação para avanço nos experimentos.

#### Enquadramentos técnicos típicos

- **Classificação:** o modelo distingue uma ou mais classes (alvo) de um conjunto de dados. Exemplos: árvore de decisão, random forest, KNN, redes neurais e XGBoost.
- **Regressão:** o modelo estima uma ou mais informações (saída) referente ao conjunto de dados, buscando uma função matemática com o mínimo de erro. Exemplos: SVM, regressão linear e redes neurais.
- **Processamento de linguagem natural:** o modelo trabalha com texto (classificar, extrair informações, responder perguntas, traduzir, resumir). Exemplos: Naive Bayes, SVM, LSTM/GRU, Transformers (BERT), GPT.
- **Visão computacional:** o modelo analisa imagens/vídeos (classificação, detecção de objetos, segmentação, reconhecimento). Exemplos: CNN (VGG, ResNet), EfficientNet, YOLO, U-Net, Vision Transformer (ViT).
- **Modelos generativos:** o modelo cria novos dados parecidos com os dados de treino (texto, imagem, áudio, tabular), aprendendo a distribuição dos dados. Exemplos: GAN, VAE, Diffusion Models (Stable Diffusion), LLMs (GPT), modelos autoregressivos.

#### Métricas de avaliação (M3–M5)

**Classificação:**
- Acurácia: proporção total de acertos (atenção para bases desbalanceadas);
- F1-Score: média harmônica entre precisão e recall;
- Precisão: entre os preditos como positivos, quantos são realmente positivos;
- Recall: entre os positivos reais, quantos o modelo encontrou;
- ROC-AUC: capacidade de separação do classificador ao variar o limiar;
- Matriz de confusão: tabela com acertos/erros por classe.

**Regressão:**
- RMSE: erro quadrático médio (raiz), penaliza mais erros grandes;
- MAE: erro absoluto médio, menos sensível a outliers.

**Ranqueamento:**
- Precision@k / Recall@k: qualidade considerando apenas os top-k itens retornados;
- MAP@k: média da precisão ao longo das posições relevantes;
- NDCG@k: avalia ranking ponderando mais os acertos no topo.

**LLMs e tarefas de linguagem:**
- Qualidade de conteúdo: ROUGE (resumo), BLEU (tradução), BERTScore (semântica);
- Confiabilidade: taxa de alucinação, checagem de consistência e avaliação humana amostral;
- Utilidade operacional: taxa de sucesso da tarefa, tempo por atendimento, custo por requisição e taxa de retrabalho.

#### Governança, restrições e riscos

- Identificar restrições legais, éticas e operacionais (M14): LGPD, bases legais, minimização de dados, explicabilidade exigida, requisitos de auditoria e limitações de uso;
- Mapear riscos algorítmicos iniciais (M11–M13): vieses, impacto desigual, risco de decisão automatizada indevida, fragilidade a mudanças de contexto (deriva) e riscos de segurança (ex.: data leakage).

#### Entregáveis

- Documento de Definição do Problema de ML (escopo, hipóteses, métricas e critérios de sucesso);
- Matriz de Métricas Técnicas e de Impacto (métricas primárias/secundárias e interpretação institucional);
- Registro preliminar de riscos (riscos, mitigação inicial, responsáveis e próximos passos).

---

### Etapa II – Preparação, Limpeza e Validação de Dados

O Engenheiro de Machine Learning atua em coordenação com a Engenharia de Dados para validar tecnicamente o conjunto de dados que sustentará a modelagem, garantindo que ele seja adequado ao objetivo institucional, consistente, representativo e utilizável de forma reprodutível.

#### Atividades principais

- Verificar qualidade e consistência dos dados (M3): checar integridade, padrões de preenchimento, duplicidades, coerência entre campos, distribuição de classes/valores e sinais de data leakage;
- Tratar problemas de dados (M3): identificar e definir estratégias para valores ausentes, inconsistências e outliers (remoção, imputação, normalização/capagem, regras de validação), registrando decisões e impactos;
- Avaliar representatividade e vieses (M11–M13): analisar desbalanceamentos e possíveis vieses estatísticos (por grupo, região, período, unidade administrativa etc.) e propor medidas de mitigação;
- Assegurar conformidade legal e ética (M14): garantir aderência à LGPD, minimização de dados, controle de acesso e, quando aplicável, anonimização/pseudonimização e documentação de base legal e finalidade;
- Garantir reprodutibilidade e rastreabilidade (M10): padronizar e automatizar a preparação (pipelines), versionar dados e scripts, e registrar configurações para permitir auditoria e repetição do processo.

#### Entregáveis

- Dataset validado e versionado (com dicionário/descrição mínima e critérios de corte aplicados);
- Relatório de Qualidade e Conformidade de Dados (achados, correções, limitações e riscos residuais);
- Scripts/pipelines reprodutíveis de preparação (com versionamento e registro de parâmetros).

---

### Etapa III – Engenharia de Features e Estruturação da Pipeline

Nesta etapa, o Engenheiro de Machine Learning estrutura e valida as transformações necessárias para gerar variáveis informativas, reduzir ruído e maximizar desempenho com boa generalização, assegurando que todo o fluxo seja consistente entre treinamento e uso em produção.

#### Atividades principais

- Projetar e implementar transformações de dados (M3–M5): normalização/padronização, codificação (ex.: one-hot, ordinal, embeddings), agregações e regras de negócio;
- Construir variáveis derivadas relevantes (M3–M5): criar atributos que capturem sinal (interações, estatísticas, janelas temporais, indicadores e agregações por entidade), evitando vazamento de informação (data leakage);
- Avaliar contribuição das features (M3–M5): realizar análises de importância/ablação, correlação e redundância, além de verificar estabilidade do sinal quando aplicável;
- Estruturar a pipeline de forma reproduzível (M10): garantir que as mesmas transformações sejam aplicadas em treino, validação e teste e posteriormente em operação, com controle de versão de código, parâmetros e dependências;
- Documentar decisões técnicas (M10): registrar justificativas para criação/remoção de variáveis, critérios de seleção, impactos observados e limitações conhecidas.

#### Entregáveis

- Pipeline de transformação versionada (código, parâmetros e dependências);
- Catálogo de features (descrição, origem, tipo, transformação aplicada e observações de risco/limitação);
- Relatório técnico de engenharia de atributos (decisões, testes de contribuição, evidências e recomendações).

---

### Etapa IV – Treinamento, Experimentação e Seleção de Modelos

O Engenheiro de Machine Learning conduz a fase experimental de desenvolvimento e seleção de modelos, assegurando rigor metodológico, rastreabilidade das decisões e reprodutibilidade dos resultados ao longo do ciclo.

#### Atividades principais

- Selecionar algoritmos e abordagens compatíveis com o problema (M1–M2): definir modelos candidatos e baselines, considerando restrições de explicabilidade, custo computacional e requisitos operacionais;
- Conduzir experimentos controlados (M6): padronizar splits (treino, validação e teste), aplicar validação apropriada (ex.: validação cruzada quando aplicável) e executar testes com hipóteses claras;
- Registrar execuções e evidências (M10): armazenar parâmetros, versões de dados e código, métricas e artefatos (curvas, matrizes de confusão, relatórios), garantindo que cada resultado seja auditável;
- Comparar e selecionar modelos (M3–M5): avaliar candidatos com base em métricas e critérios previamente definidos, incluindo desempenho global e por segmento relevante, e analisar trade-offs (ex.: precisão vs recall, custo vs ganho);
- Garantir reprodutibilidade experimental (M10): controlar sementes, ambientes e dependências; documentar configurações; e assegurar que os resultados possam ser reproduzidos sob as mesmas condições.

#### Entregáveis

- Registro completo de experimentos (configurações, versões, métricas, artefatos e justificativas);
- Modelo candidato selecionado (baseline vs candidato, critérios de escolha e limitações conhecidas);
- Relatório comparativo de desempenho (métricas principais e secundárias, análise de erro e recomendações para a próxima etapa).

---

### Etapa V – Avaliação, Explicabilidade e Mitigação de Riscos

Nesta etapa, o Engenheiro de Machine Learning consolida evidências técnicas e de governança para decidir se o modelo está apto para avançar (piloto), considerando desempenho, custo operacional, explicabilidade, justiça algorítmica, segurança e privacidade.

#### Atividades principais

- Avaliar desempenho técnico e operacional (M7): medir tempo de inferência, consumo de recursos e requisitos de infraestrutura, estimando impacto no fluxo de trabalho e no custo de operação;
- Validar ganhos frente ao baseline (M6): comparar o modelo candidato com o modelo base (ou regra atual), incluindo métricas primárias/secundárias e análise de trade-offs;
- Identificar instabilidades e degradações iniciais (M9): verificar sinais de fragilidade (sensibilidade a ruído, variações de dados, degradação por segmento) e riscos de generalização;
- Produzir análises de explicabilidade (M11): gerar evidências de interpretabilidade compatíveis com o tipo de modelo e o nível de transparência exigido (global e/ou por caso), destacando padrões de erro e fatores relevantes;
- Avaliar vieses e impactos adversos (M12–M13): analisar desempenho por grupos/segmentos relevantes, identificar disparidades e propor medidas de mitigação (ajustes de dados, limiares, reponderação, restrições de uso);
- Verificar segurança e privacidade (M14): checar aderência a requisitos de proteção de dados (LGPD), controles de acesso, minimização, anonimização quando aplicável e risco de vazamento.

#### Entregáveis

- Relatório de Avaliação Técnica (métricas, baseline vs candidato, custo/latência e limitações);
- Relatório de Explicabilidade e Justiça Algorítmica (evidências de interpretabilidade, análise por grupos e recomendações);
- Análise de Risco Algorítmico (riscos, severidade, mitigação proposta e riscos residuais);
- Parecer de Adequação para Implantação (recomendação de avanço, condicionantes e plano mínimo de monitoramento).

---

### Etapa VI – Implantação e Operacionalização (MLOps)

O Engenheiro de Machine Learning estrutura a implantação do modelo de forma segura, rastreável e controlada, garantindo que o artefato aprovado em avaliação seja disponibilizado com governança (versão, auditoria, rollback) e condições mínimas de operação.

#### Atividades principais

- Versionar e registrar modelos em ambiente controlado (M10): registrar artefatos, métricas, dados/versões e metadados no model registry, assegurando rastreabilidade e governança;
- Implementar pipeline automatizado de implantação (M6–M10): automatizar build/test/deploy do modelo (CI/CD), com validações mínimas antes da liberação (ex.: checagem de schema, smoke tests, testes de integração);
- Definir a estratégia de implantação (M7): selecionar e executar abordagem adequada ao risco (ex.: shadow, A/B ou canary), definindo critérios de avanço e rollback;
- Garantir observabilidade e controle operacional (M7–M10): habilitar logs, métricas e monitoramento de performance/erros, com mecanismos de rollback e gestão de incidentes quando necessário;
- Documentar endpoints e integrações (M10): especificar contratos de entrada/saída (schema), autenticação/autorização, dependências, limites de uso e procedimentos de atualização.

#### Entregáveis

- Modelo implantado em ambiente homologado, com critérios de liberação e rollback definidos;
- Registro no Model Registry (versão, metadados, métricas e trilha de auditoria);
- Documentação técnica de integração (endpoints, schemas, exemplos de requisição/resposta e requisitos operacionais).

---

## 4. Conhecimentos e Ferramentas Típicas

### 4.1 Programação e Bibliotecas de ML

- Linguagens: Python;
- Manipulação de dados: Pandas, NumPy;
- Machine Learning clássico: Scikit-learn, XGBoost, LightGBM, CatBoost;
- Deep Learning: PyTorch, TensorFlow, Keras;
- NLP: Hugging Face Transformers, spaCy, NLTK;
- Visão computacional: OpenCV, torchvision, Ultralytics (YOLO).

### 4.2 Frameworks de Treinamento e Avaliação

- Treinamento distribuído: PyTorch Lightning, Hugging Face Accelerate;
- AutoML: Optuna, Ray Tune;
- Avaliação: Scikit-learn metrics, SHAP, LIME, Evidently AI;
- Ambiente de desenvolvimento: Jupyter Notebook, VS Code.

### 4.3 Registro de Modelos e Rastreio de Experimentos

- Rastreamento de experimentos: MLflow, Weights & Biases;
- Model Registry: MLflow Model Registry;
- Versionamento de dados: DVC, Delta Lake.

### 4.4 Estruturação de Pipelines e MLOps

- Orquestração de pipelines: Kubeflow Pipelines, Airflow, Prefect;
- CI/CD para ML: GitHub Actions, GitLab CI;
- Containerização: Docker, Kubernetes;
- Serving de modelos: FastAPI, TorchServe, TensorFlow Serving, BentoML.

### 4.5 Monitoramento e Observabilidade

- Monitoramento de modelos: Evidently AI, WhyLabs;
- Detecção de Data Drift e Concept Drift;
- Métricas de produção: Prometheus, Grafana;
- Logging: OpenTelemetry.

### 4.6 Governança e Responsabilidade

- Fairness e viés: Fairlearn, AI Fairness 360;
- Explicabilidade: SHAP, LIME, Captum;
- Privacidade: técnicas de anonimização, differential privacy;
- Conformidade: LGPD, documentação de base legal e finalidade.

---

## 5. Princípios Norteadores

- Rigor metodológico e reprodutibilidade em todos os experimentos;
- Explicabilidade e transparência como requisitos nativos;
- Governança e conformidade legal (LGPD) como prioridade;
- Monitoramento contínuo e detecção proativa de degradação;
- Mitigação ativa de vieses e justiça algorítmica;
- Colaboração interdisciplinar com Engenharia de Dados e Engenharia de Software;
- Transição controlada do experimento para operação;
- Documentação como prática contínua, não como etapa final.
