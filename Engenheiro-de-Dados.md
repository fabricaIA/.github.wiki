# 👨‍💻 Engenheiro de Dados

## 1. Descrição do Perfil

**Responsabilidade central:** garantir a disponibilidade, a qualidade, a governança, a rastreabilidade e a confiabilidade dos dados utilizados ao longo de todo o ciclo de vida da solução de IA, assegurando rigor metodológico, desempenho técnico, explicabilidade e sustentabilidade ao longo do tempo.

O Engenheiro de Dados desempenha papel estruturante em projetos de Inteligência Artificial, uma vez que os dados constituem simultaneamente o principal insumo técnico e uma das maiores fontes de risco organizacional, legal e operacional. Sua atuação busca reduzir incertezas relacionadas à origem, qualidade, atualização, integração e conformidade legal dos dados, criando bases sólidas para a experimentação científica, para o treinamento de modelos e para a operação segura da solução em ambientes institucionais.

Além disso, esse perfil é responsável por viabilizar a reprodutibilidade dos experimentos e a auditabilidade das decisões automatizadas por meio da adequada estruturação, versionamento e rastreabilidade dos dados, aspectos críticos no contexto do setor público.

---

## 2. Competências e Domínios Técnicos

- Integração e consolidação de bases de dados governamentais heterogêneas (estruturadas, semi-estruturadas e não estruturadas);
- Projeto e implementação de pipelines de ingestão, ETL/ELT e versionamento de dados;
- Modelagem lógica e física de dados para suporte a análises exploratórias, treinamento e inferência;
- Tratamento de dados em processamento em lote e, quando aplicável, em streaming;
- Gestão de data lakes, data warehouses e arquiteturas do tipo lakehouse;
- Implementação de mecanismos de versionamento, linhagem (data lineage) e auditoria de dados;
- Definição e aplicação de práticas de governança de dados, segurança da informação e conformidade com a LGPD;
- Monitoramento de desempenho de dados e suporte ao ciclo de vida dos modelos aplicados.

---

## 3. Atuação predominante no processo

### Fase I – Exploração

Nesta fase ocorre a análise preliminar de disponibilidade, acessibilidade, qualidade e riscos associados aos dados. O objetivo é compreender o contexto informacional antes de qualquer definição arquitetural ou modelagem.

#### Atividades principais

- Estudo de dashboards existentes, processos institucionais e contextualização dos dados disponíveis;
- Mapeamento das fontes de dados: bancos relacionais, APIs, arquivos, planilhas ou sistemas legados;
- Data profiling:
  - Identificação de formatos dos dados;
  - Presença de valores nulos;
  - Estruturação (estruturados, semi-estruturados ou não estruturados);
  - Identificação de dados sensíveis.

### Fase II – Viabilidade e Concepção

Nesta etapa são realizadas análises exploratórias aprofundadas, avaliação de riscos técnicos e definição da arquitetura de dados.

#### Atividades principais

- Análise exploratória dos dados, cruzando informações obtidas na fase anterior para teste de hipóteses;
- Avaliação de riscos técnicos, estruturais e legais;
- Definição da arquitetura de dados conforme necessidade e características do projeto:
  - Data Lake;
  - Data Warehouse;
  - Data Lakehouse;
  - Ferramentas e provedores adequados.

#### Modelagem

- Desenvolvimento da relação entre tabelas e entidades;
- Definição de chaves primárias e estrangeiras;
- Estruturação voltada ao suporte de modelos de Machine Learning e visualização de dados.

### Fase III – Desenvolvimento de MVP

Nesta fase ocorre a implementação técnica das estruturas definidas anteriormente, garantindo reprodutibilidade e rastreabilidade.

### Atividades principais

#### Pipelines
- Desenvolvimento de rotinas automáticas para ETL/ELT;
- Estruturação de fluxos de transformação reprodutíveis.

#### Orquestradores
- Definição e implementação de ferramentas para:
  - Controle de tarefas em paralelo;
  - Gerenciamento de dependências entre scripts;
  - Monitoramento de execuções.

#### Banco de Features
- Desenvolvimento de repositório padronizado de variáveis;
- Centralização de cálculos reutilizáveis;
- Suporte a múltiplos modelos de IA.

#### Versionamento
- Implementação de boas práticas de código com Git;
- Versionamento de datasets;
- Garantia de reprodutibilidade de experimentos e resultados de modelos de ML.

---

## 4. Conhecimentos e Ferramentas Típicas

### 4.1 Ingestão e Coleta de Dados

- Linguagens e consultas: SQL, Python, Bash;
- Orquestração de fluxo: Airflow, PDI (Pentaho Data Integration);
- Processamento de big data: Spark;
- Versionamento de dados: DVC, Delta Lake;
- Streaming de dados: Kafka, RabbitMQ, AWS Kinesis.

### 4.2 Integração e Gestão de APIs

- Teste e validação de payloads;
- Gerenciamento de autenticações;
- Simulação de requisições: Postman;
- Desenvolvimento de APIs: FastAPI.

### 4.3 Exploração e Análise de Dados

- Ambiente de desenvolvimento: Jupyter Notebook;
- Manipulação de dados: Python, Pandas;
- Visualização: Plotly, Seaborn, Dash, Streamlit, Power BI, Tableau.

### 4.4 Arquitetura de Dados

- Modelos de armazenamento:
  - Data Lake;
  - Lakehouse;
  - Data Mart;
  - Data Warehouse;

- Formatos de arquivos: CSV, XML, JSON;

- Bancos de dados:
  - Relacionais: PostgreSQL, MySQL, MSSQL;
  - Não Relacionais: MongoDB, Cassandra;

- Bancos vetoriais:
  - Pinecone;
  - Milvus;
  - pgvector;

- Governança: Catálogo de dados;

- Ferramentas de gerenciamento (GUI): DBeaver, DataGrip.

### 4.5 Infraestrutura

- Provedores Cloud: AWS, Azure, Google Cloud;
- Containers: Docker, Kubernetes.

### 4.6 Pipeline

- Metodologias:
  - ETL (Extract, Transform, Load);
  - ELT (Extract, Load, Transform);

- Execução:
  - Processamento distribuído: Spark;
  - Plataformas: Databricks.

### 4.7 Versionamento

- Versionamento de código: Git, GitHub, GitLab;
- Versionamento de dados: DVC, Delta Lake, Apache Iceberg.

### 4.8 Apoio à Implementação de Modelos

- Matemática e manipulação numérica: NumPy, Math;
- Processamento de imagem: OpenCV, Pillow;
- Manipulação de tabelas: Pandas.