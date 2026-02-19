# Engenheiro(a) de Software

### Responsabilidade Central

Transformar modelos de IA (IA’s comerciais e modelos de Machine Learning treinados pela equipe) em soluções de software:

- Robustas  
- Utilizáveis  
- Escaláveis  
- Seguras  
- Observáveis  
- Integradas ao ecossistema tecnológico governamental  

Esse perfil é responsável por **operacionalizar os artefatos produzidos pelas atividades de Dados e Machine Learning**, garantindo que os modelos sejam disponibilizados como **serviços confiáveis**, com padrões adequados de:

- Qualidade
- Segurança
- Observabilidade
- Manutenção
- Reprodutibilidade

Atua como a **ponte entre o modelo experimental e o sistema em produção**, incorporando cultura **DevOps/DevSecOps e MLOps** desde a concepção até a operação contínua.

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

