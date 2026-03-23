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

Adicione ao seu arquivo `requirements.txt`:
```text
prometheus-fastapi-instrumentator==7.0.0
prometheus-client
```

#### Estrutura de Métricas Personalizadas

Crie o arquivo `api/infra/monitoring/metrics.py` para definir os seletores de dados que serão enviados ao Prometheus.

```python
from prometheus_client import Counter, Histogram

# Contador de predições por tipo e resultado
PREDICTION_COUNTER = Counter(
    'simo_predictions_total',
    'Total de predições realizadas',
    ['model_type', 'result'] # Labels para filtrar no Grafana
)

# Histograma para ver a distribuição dos valores preditos
ADITIVO_VALUE_GAUGE = Histogram(
    'simo_aditivo_value_percent',
    'Valor percentual predito para o aditivo',
    buckets=[0, 5, 10, 20, 50, 100]
)
```

#### Configuração da API (main.py)

No arquivo principal, configure o logger para salvar em arquivo (para o Promtail ler) e instrumente o FastAPI.

> **Importante:** Evite o uso de **emojis** nos logs para prevenir erros de codificação no Loki/Grafana.

```python
import logging
from prometheus_fastapi_instrumentator import Instrumentator

# Configuração de Logs
logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s [%(levelname)s] %(name)s: %(message)s",
    handlers=[
        logging.FileHandler("logs/api.log", encoding='utf-8'),
        logging.StreamHandler()
    ]
)
logger = logging.getLogger(__name__)

# Instrumentação Prometheus
Instrumentator().instrument(app).expose(app)

@app.middleware("http")
async def log_requests(request: Request, call_next):
    logger.info(f"Requisição recebida: {request.method} {request.url.path}")
    response = await call_next(request)
    logger.info(f"Resposta enviada: Status {response.status_code}")
    return response
```

#### Uso nos Services

Para coletar métricas de negócio, utilize o `PREDICTION_COUNTER` e o `ADITIVO_VALUE_GAUGE` dentro da lógica de serviço:

```python
# Exemplo de incremento de métrica
PREDICTION_COUNTER.labels(model_type='classification', result='Sim').inc()

# Exemplo de observação de valor (Histograma)
ADITIVO_VALUE_GAUGE.observe(valor_final)
```

#### Infraestrutura (Docker & Configs)

### Prometheus (`prometheus.yml`)
Na raiz do projeto, configure onde o Prometheus deve buscar as métricas.
```yaml
global:
  scrape_interval: 15s

scrape_configs:
  - job_name: 'simo-api'
    static_configs:
      - targets: ['host.docker.internal:8000'] # Para rodar local fora do container
      # - targets: ['api:8000'] # Se a API estiver no mesmo docker-compose
```

### Promtail (`promtail-config.yml`)
Configura a coleta dos arquivos de log para enviar ao Loki.
```yaml
clients:
  - url: http://loki:3100/loki/api/v1/push

scrape_configs:
  - job_name: system
    static_configs:
      - targets: [localhost]
        labels:
          job: fastapi-logs
          __path__: /var/log/*.log
```

### Docker Compose
Adicione os serviços à sua malha:
```yaml
services:
  prometheus:
    image: prom/prometheus:latest
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml
    ports:
      - "9090:9090"

  grafana:
    image: grafana/grafana:latest
    ports:
      - "3000:3000"
    environment:
      - GF_SECURITY_ADMIN_PASSWORD=admin
    volumes:
      - grafana_data:/var/lib/grafana

  loki:
    image: grafana/loki:latest
    ports:
      - "3100:3100"

  promtail:
    image: grafana/promtail:latest
    volumes:
      - ./logs:/var/log
    command: -config.file=/etc/promtail/config.yml
```

#### Otimização do Build

Certifique-se de ignorar pastas de ambiente virtual e dados pesados para que o container fique leve:
```text
.venv/
venv/
data/
models/
results/
__pycache__/
.git/
```

---

* Acesse o Grafana em `localhost:3000`.
* Adicione o Prometheus como **Data Source** (`http://prometheus:9090`).
* Adicione o Loki como **Data Source** (`http://loki:3100`).
* Crie um Dashboard e utilize a query `simo_predictions_total` para visualizar seus dados.

#### DashBoard

Criar um dashboard personalizado no Grafana não é apenas uma questão de estética; é a diferença entre ter **dados espalhados** e ter **inteligência de negócio**. No seu caso, onde você lida com modelos de Machine Learning (classificação e regressão), isso se torna ainda mais crítico.

Aqui estão os pilares que justificam o esforço de montar seu próprio painel:

### 1. Visibilidade do "Coração" do Modelo (Saúde de ML)
Métricas padrão de servidor (CPU/RAM) dizem se o computador está ligado, mas não dizem se o modelo está funcionando bem.
* **Detecção de Drift:** Com o seu `ADITIVO_VALUE_GAUGE`, você consegue ver se a distribuição das predições está mudando drasticamente ao longo do tempo (ex: o modelo começou a prever apenas valores baixos?).
* **Volume de Operações:** O `PREDICTION_COUNTER` permite visualizar o volume de requisições por tipo (batch vs. unitário), ajudando a identificar gargalos de processamento.

### 2. Monitoramento de Valor de Negócio (Business Metrics)
Dashboards personalizados permitem traduzir termos técnicos para métricas que interessam aos stakeholders:
* **Proporção de Aprovação:** Quantos "Sim" vs. "Não" o modelo de classificação está gerando? Se houver uma anomalia (ex: 100% de "Não"), o dashboard será o primeiro a te avisar antes que um erro humano ou de dados cause prejuízo.
* **Impacto Financeiro:** Ao monitorar os valores preditos no histograma, você consegue estimar o volume financeiro que está passando pela API em tempo real.

### 3. Correlação de Eventos (Logs + Métricas)
A grande vantagem de ter o Loki e o Prometheus integrados no mesmo dashboard é a **causalidade**:
* Se você notar um pico de erros (`Status 500`) no gráfico, você pode clicar no ponto exato do tempo e ver os logs filtrados pelo Promtail logo abaixo. Isso reduz o **MTTR** (*Mean Time To Resolution* — Tempo Médio de Resolução) de horas para minutos.

### 4. Tomada de Decisão Baseada em Dados
Em vez de "achar" que o sistema está lento ou que o modelo está errando muito, o dashboard oferece provas:
* **Escalabilidade:** Se o volume de `classification_batch` subir muito, você sabe que precisa aumentar o número de réplicas do container ou otimizar a infraestrutura de banco de dados.
* **Ajuste de Modelo:** Se a maioria das predições de regressão está caindo em um *bucket* específico do seu histograma que não era esperado, é um sinal claro de que o modelo precisa de retreino.

---

### Exemplo de Layout Ideal para o seu Projeto:

| Painel | Tipo de Gráfico | Métrica Base |
| :--- | :--- | :--- |
| **Volume de Predições** | Time Series (Linhas) | `sum(rate(simo_predictions_total[5m]))` |
| **Distribuição de Aditivos** | Bar Gauge / Histograma | `simo_aditivo_value_percent_bucket` |
| **Sucesso vs Erro** | Pie Chart (Pizza) | `status_code` (da instrumentação do FastAPI) |
| **Logs em Tempo Real** | Logs Panel | Queries do Loki (`{job="fastapi-logs"}`) |

---

> **Dica de Ouro:** No Grafana, use as **Variáveis (Template variables)**. Isso permitirá que você filtre o dashboard inteiro por "Ambiente" (Dev/Prod) ou "Tipo de Modelo" com apenas um clique, sem precisar criar vários painéis diferentes.

Gostaria que eu te ajudasse a montar a query **PromQL** específica para criar o gráfico de pizza de "Sim vs Não" baseado no seu código?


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