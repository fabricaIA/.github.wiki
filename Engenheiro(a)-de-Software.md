# Engenheiro(a) de Software

### Responsabilidade Central

transformar modelos de IA em soluções de software robustas, utilizáveis, escaláveis, seguras e perfeitamente integradas ao ecossistema tecnológico governamental, garantindo que a inovação transforme a prestação do serviço público e institucional de forma efetiva e sustentável.

No contexto da Fábrica de IA, esse perfil atua como a ponte entre o modelo experimental e o sistema em produção, expandindo a visão tradicional da Engenharia de Software ao integrar práticas de Engenharia de Requisitos, Arquitetura de Sistemas e desenvolvimento seguro ao processo de pesquisa e desenvolvimento e construção de sistemas inteligentes. Para isso, traz para o contexto da Fábrica de IA a cultura DevOps (DevSecOps) à construção dos modelos de IA, desde as fases iniciais de sua concepção e análise de viabilidade à implantação e operação desses modelos como partes integrantes de soluções de software, garantindo que requisitos não-funcionais (como segurança, manutenibilidade, escalabilidade e disponibilidade) sejam orgânicos da solução. 

Além disso, esse perfil deve suportar de forma subjacente o processo principal de ML à operacionalização dos artefatos de dados e ML, garantindo a durabilidade e a reprodutibilidade dos experimentos. Portanto, esse perfil é o guardião da cultura DevOps em sentido amplo, garantindo de ponta a ponta a orquestração dos ciclos contínuos de realimentação típicos dos sistemas de ML.

---

# Papel Estratégico na Fábrica de IA

O Engenheiro(a) de Software:

- Integra Engenharia de Requisitos, Arquitetura de Sistemas e Desenvolvimento Seguro ao ciclo de IA.
- Garante que requisitos não-funcionais (segurança, escalabilidade, disponibilidade, manutenibilidade) sejam orgânicos da solução.
- Suporta a operacionalização e reprodutibilidade dos experimentos de ML.
- Atua como guardião da cultura DevOps ponta a ponta.
- Orquestra ciclos contínuos de realimentação típicos de sistemas baseados em Machine Learning.

---

# Competências e Domínios Técnicos

## 1️⃣ Engenharia de Software e Requisitos

- Levantamento de requisitos funcionais e não-funcionais
- Modelagem de processos (AS-IS / TO-BE)
- Design Patterns
- Código limpo
- Arquitetura de banco de dados

## 2️⃣ Arquitetura e Integração

- Microsserviços e monólitos
- APIs REST e gRPC
- Desenvolvimento de serviços RAG para consumo de LLMs comerciais
- Integração com sistemas legados
- Integração com infraestruturas institucionais

## 3️⃣ Qualidade e Testabilidade

- Pirâmide de testes (unitário, integração, regressão)
- Property-based testing
- Testes automatizados
- Observabilidade como parte da arquitetura

## 4️⃣ DevSecOps e MLOps

- Conteinerização (Docker)
- Orquestração (Kubernetes)
- CI/CD (GitHub Actions)
- Segurança by design
- Monitoramento (logs, métricas, tracing)
- Monitoramento de Data Drift
- Pipelines de retreino (MLflow, Airflow)

---

# Atuação no Processo Lean R&D

---

## 🔎 Fase I – Lean Inception (3 dias)

### Objetivo
Alinhamento estratégico e descoberta do MVP.

### Atividades

- Avaliar viabilidade técnica de integração com sistemas legados
- Definir requisitos não-funcionais (segurança, escalabilidade, latência)
- Contribuir com arquitetura macro do MVP

### Inputs

- Visão do produto  
- Dores dos usuários  
- Restrições institucionais  

### Outputs

- Desenho inicial da arquitetura  
- Stack tecnológica sugerida  

---

## Fase II – Technical Feasibility / Conception (1 mês)

### Objetivo
Validação técnica e design da solução.

### Atividades

- Prototipar APIs (Swagger/OpenAPI)
- Modelar banco de dados (SQL/NoSQL)
- Validar infraestrutura Docker
- Definir contratos entre time de Dados e Backend

### Inputs

- Modelo de ML preliminar
- Fontes de dados identificadas
- Requisitos de segurança

### Outputs

- Prova de Conceito (PoC)
- Especificação de APIs
- Ambiente de desenvolvimento definido

---

## Fase III – Agile Development (3 meses)

### Objetivo
Desenvolvimento do MVP funcional.

### Atividades

- Desenvolvimento de APIs robustas (FastAPI / Spring Boot)
- Implementação de RAG e integração com LLMs comerciais
- Testes unitários e integração (JUnit, Pytest, Mockito)
- CI/CD automatizado (GitHub Actions)

### Inputs

- Modelos treinados
- Artefatos de dados
- Backlog priorizado

### Outputs

- Código versionado
- Imagem Docker
- Documentação da API
- Cobertura de testes

---

## Fase IV – Transition / Piloto Controlado (2 semanas)

### Objetivo
Integração institucional e estabilização.

### Atividades

- Deploy em homologação (GCP, AWS, Azure ou infra local)
- Configuração de observabilidade (Logging, Métricas, Tracing)
- Testes de carga e performance
- Garantia de segurança e conformidade

### Inputs

- MVP funcional
- Credenciais institucionais
- Ambiente de piloto

### Outputs

- Aplicação em ambiente controlado
- Dashboards de monitoramento
- Relatório de performance

---

## Fase V – Continuous Experimentation / Escala e Operação

### Objetivo
Operação contínua e evolução.

### Atividades

- Orquestração via Kubernetes
- Pipelines MLOps (MLflow / Airflow)
- Monitoramento de Data Drift
- Correção de vulnerabilidades
- Manutenção evolutiva

### Inputs

- Feedback do piloto
- Logs e métricas de produção

### Outputs

- Sistema escalável em produção
- Infraestrutura como código (IaC)
- Relatórios de observabilidade

---

# Ferramentas e Tecnologias

## Desenvolvimento

- Java / Python
- FastAPI
- Django
- Spring Boot
- Git
- Lint
- SonarQube

## Testes

- JUnit
- Mockito
- Pytest

## Infraestrutura

- Docker
- Kubernetes 
- GitHub Actions
- Airflow
- MLflow

## Observabilidade

- OpenTelemetry
- Spring Actuator
- Micrometer
- Prometheus
- Grafana
- Data Drift Monitoring

## Banco de Dados

- SQL
- NoSQL (diferencial)

## Documentação

- Swagger / OpenAPI
- UML
- Wiki
- Manuais técnicos

## Gestão e Design

- GitHub Projects
- Figma
- Loveable

---

# Concepção e Descoberta de Requisitos

Ferramentas e práticas utilizadas:

- Entrevistas
- Workshops de requisitos
- Prototipação rápida
- Etnografia
- Brainstorming

---

# Princípios Norteadores

- Segurança by Design  
- Escalabilidade como requisito nativo  
- Observabilidade como padrão arquitetural  
- Automação como cultura  
- Reprodutibilidade de experimentos  
- Integração contínua entre Dados e Engenharia  

---

# 🚀 Projetos Ativos e Integrações

A atuação do Engenheiro(a) de Software materializa-se na arquitetura e evolução de nossos produtos de Machine Learning. Abaixo estão os projetos que integram nossas soluções preditivas aos sistemas institucionais.

---

## SIMO API

A **SIMO API** é um serviço construído com **FastAPI** para o ecossistema SIMO. Ela atua encapsulando a complexidade dos modelos de Inteligência Artificial para fornecer predições inteligentes sobre contratos (classificando a ocorrência de aditivos e realizando a regressão de valores financeiros).

### 🏛️ Arquitetura e Implementação
O projeto foi desenhado aplicando rigorosamente as práticas de Engenharia de Software da Fábrica de IA:
* **Arquitetura em Camadas (Layered Architecture):** Baixo acoplamento com fluxo bem definido entre *Controllers* (validação de dados via Pydantic), *Services* (regras de negócio e Mappers) e *Repositories* (comunicação isolada com a IA).
* **Performance e MLOps:** Infraestrutura agnóstica a algoritmos (suportando XGBoost, Random Forest, etc.). Utiliza o gerenciamento de memória via evento `lifespan` (startup) para manter os modelos pré-carregados, garantindo inferências de alta velocidade sem sobrecarga de I/O.
* **Segurança e Padronização:** Rotas preditivas integralmente protegidas por autenticação JWT (Bearer Token). A documentação dos contratos é viva e automatizada via padrão OpenAPI (Swagger UI/ReDoc).

🔗 **Acesse o Código-Fonte e a Documentação Técnica Integrada:**
[SIMO API - Repositório GitHub](https://github.com/fabricaIA/SIMO-Desafio/tree/main/src)