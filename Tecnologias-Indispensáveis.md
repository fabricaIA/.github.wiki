# 🛠️ Tecnologias da Fábrica de IA — Guia de Estudos

Mapeamento das principais tecnologias utilizadas pelo perfil de **Engenheiro(a) de Software** na Fábrica de IA, com suas aplicações no contexto e links de referência para estudo.

## 🐍 Linguagens de Programação

### Python
**Aplicação:** Desenvolvimento de APIs, pipelines de ML, automações e scripts de dados.

- 📘 [Documentação Oficial](https://docs.python.org/3/)
- 🎓 [Python para Iniciantes – Real Python](https://realpython.com/)
- 🎓 [Curso Python – CS50P (Harvard)](https://cs50.harvard.edu/python/)

### Java
**Aplicação:** Desenvolvimento de backends robustos com Spring Boot, integração com sistemas legados.

- 📘 [Documentação Oficial](https://docs.oracle.com/en/java/)
- 🎓 [Java Tutorial – Oracle](https://dev.java/learn/)
- 🎓 [Baeldung – Java & Spring](https://www.baeldung.com/)
---

## 🌐 Frameworks de Desenvolvimento

### FastAPI
**Aplicação:** Construção de APIs RESTful de alta performance para servir modelos de ML (ex.: SIMO API).

- 📘 [Documentação Oficial](https://fastapi.tiangolo.com/)
- 🎓 [Tutorial Oficial – FastAPI](https://fastapi.tiangolo.com/tutorial/)
- 🎓 [FastAPI – Real Python](https://realpython.com/fastapi-python-web-apis/)

### Spring Boot
**Aplicação:** Desenvolvimento de microsserviços em Java para ambientes corporativos e governamentais.

- 📘 [Documentação Oficial](https://spring.io/projects/spring-boot)
- 🎓 [Spring Guides](https://spring.io/guides)
---

## 🧪 Testes

### Pytest
**Aplicação:** Testes unitários e de integração em projetos Python.

- 📘 [Documentação Oficial](https://docs.pytest.org/)
- 🎓 [Pytest – Real Python](https://realpython.com/pytest-python-testing/)
### JUnit
**Aplicação:** Testes unitários em projetos Java/Spring Boot.

- 📘 [Documentação Oficial](https://junit.org/junit5/)
- 🎓 [JUnit 5 Guide – Baeldung](https://www.baeldung.com/junit-5)

---

## 🐳 Infraestrutura e Contêineres

### Docker
**Aplicação:** Conteinerização de aplicações e modelos de ML para garantir reprodutibilidade e portabilidade.

- 📘 [Documentação Oficial](https://docs.docker.com/)
- 🎓 [Docker – Full Course (freeCodeCamp)](https://www.youtube.com/watch?v=fqMOX6JJhGo)

### Kubernetes
**Aplicação:** Orquestração de contêineres em produção, garantindo escalabilidade e alta disponibilidade.

- 📘 [Documentação Oficial](https://kubernetes.io/docs/)
- 🎓 [Kubernetes Basics](https://kubernetes.io/docs/tutorials/kubernetes-basics/)
- 🎓 [KillerCoda – Labs Interativos](https://killercoda.com/kubernetes)

---

## ⚙️ CI/CD e DevSecOps

### GitHub Actions
**Aplicação:** Automação de pipelines CI/CD — build, testes, análise estática e deploy contínuo.

- 📘 [Documentação Oficial](https://docs.github.com/en/actions)
- 🎓 [GitHub Actions – Tutorial Oficial](https://docs.github.com/en/actions/learn-github-actions)
- 🎓 [GitHub Actions – freeCodeCamp](https://www.youtube.com/watch?v=R8_veQiYBjI)

---

## 🤖 MLOps

### MLflow
**Aplicação:** Rastreamento de experimentos, versionamento de modelos e pipelines de retreino.

- 📘 [Documentação Oficial](https://mlflow.org/docs/latest/index.html)
- 🎓 [MLflow Quickstart](https://mlflow.org/docs/latest/getting-started/intro-quickstart/index.html)
- 🎓 [MLflow – Tutorial Prático (YouTube)](https://www.youtube.com/watch?v=ksYIVDue8ak)

### Apache Airflow
**Aplicação:** Orquestração de pipelines de dados e ML, agendamento de retreinos automáticos.

- 📘 [Documentação Oficial](https://airflow.apache.org/docs/)
- 🎓 [Airflow Tutorial Oficial](https://airflow.apache.org/docs/apache-airflow/stable/tutorial/)
- 🎓 [Airflow – Astronomer Learn](https://www.astronomer.io/docs/learn/)

---

## 📊 Observabilidade

### Prometheus
**Aplicação:** Coleta de métricas de aplicações e modelos em produção.

- 📘 [Documentação Oficial](https://prometheus.io/docs/)
- 🎓 [Prometheus Getting Started](https://prometheus.io/docs/prometheus/latest/getting_started/)

### Grafana

- 📘 [Documentação Oficial](https://grafana.com/docs/)
- 🎓 [Site](https://grafana.com/)

### Como implementar ?

Este guia descreve como implementar a pilha de observabilidade (Métricas e Logs) em projetos FastAPI utilizando a estrutura SIMO.

#### Dependências

#### Dependências

#### Dependências

#### Dependências

#### Dependências

#### Dependências

#### Dependências


---

## 🗄️ Banco de Dados

### SQL (PostgreSQL / MySQL)
**Aplicação:** Modelagem e consulta de dados estruturados, base de dados transacionais.

- 📘 [PostgreSQL Docs](https://www.postgresql.org/docs/)
- 🎓 [SQLZoo – Exercícios Interativos](https://sqlzoo.net/)
- 🎓 [Mode SQL Tutorial](https://mode.com/sql-tutorial/)

### NoSQL (MongoDB / Redis)
**Aplicação:** Armazenamento de dados não estruturados, cache e alta escalabilidade.

- 📘 [MongoDB Docs](https://www.mongodb.com/docs/)
- 🎓 [MongoDB University](https://learn.mongodb.com/)

---

## 📄 Documentação de APIs

### Swagger / OpenAPI
**Aplicação:** Geração de documentação viva e interativa para APIs REST (utilizado na SIMO API).

- 📘 [Documentação Oficial](https://swagger.io/docs/)
- 🎓 [OpenAPI Specification](https://spec.openapis.org/oas/latest.html)
- 🎓 [Swagger Tutorial – SmartBear](https://swagger.io/tools/swagger-ui/)

---

## 🔐 Segurança

### JWT (JSON Web Token)
**Aplicação:** Autenticação e autorização segura de rotas em APIs (ex.: rotas preditivas da SIMO API).

- 📘 [jwt.io – Documentação e Debugger](https://jwt.io/)
- 🎓 [JWT – Guia Completo (Auth0)](https://auth0.com/learn/json-web-tokens)

### Pydantic
**Aplicação:** Validação de dados e schemas em APIs Python (FastAPI), garantindo integridade dos inputs.

- 📘 [Documentação Oficial](https://docs.pydantic.dev/)
- 🎓 [Pydantic – Real Python](https://realpython.com/python-pydantic/)

---

## 🎨 Design e Gestão

### Figma
**Aplicação:** Prototipação de interfaces e alinhamento visual entre times.

- 📘 [Documentação Oficial](https://help.figma.com/)
- 🎓 [Figma for Beginners](https://www.figma.com/resources/learn-design/)

### Git / GitHub Projects
**Aplicação:** Versionamento de código e gestão de backlog e tarefas do time.

- 📘 [Git Docs](https://git-scm.com/doc)
- 🎓 [Pro Git Book (Grátis)](https://git-scm.com/book/pt-br/v2)
- 🎓 [GitHub Skills](https://skills.github.com/)

---

> 💡 **Dica de estudo:** comece por **Python + FastAPI + Docker** para ter uma base sólida e aplicável.