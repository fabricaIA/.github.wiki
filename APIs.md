## SIMO API

A **SIMO API** é um serviço construído com **FastAPI** para o ecossistema SIMO. Ela atua encapsulando a complexidade dos modelos de Inteligência Artificial para fornecer predições inteligentes sobre contratos (classificando a ocorrência de aditivos e realizando a regressão de valores financeiros).

### Arquitetura e Implementação
O projeto foi desenhado aplicando rigorosamente as práticas de Engenharia de Software da Fábrica de IA:
* **Arquitetura em Camadas (Layered Architecture):** Baixo acoplamento com fluxo bem definido entre *Controllers* (validação de dados via Pydantic), *Services* (regras de negócio e Mappers) e *Repositories* (comunicação isolada com a IA).
* **Performance e MLOps:** Infraestrutura agnóstica a algoritmos (suportando XGBoost, Random Forest, etc.). Utiliza o gerenciamento de memória via evento `lifespan` (startup) para manter os modelos pré-carregados, garantindo inferências de alta velocidade sem sobrecarga de I/O.
* **Segurança e Padronização:** Rotas preditivas integralmente protegidas por autenticação JWT (Bearer Token). A documentação dos contratos é viva e automatizada via padrão OpenAPI (Swagger UI/ReDoc).

🔗 **Acesse o Código-Fonte e a Documentação Técnica Integrada:**
[SIMO API - Repositório GitHub](https://github.com/fabricaIA/SIMO-Desafio/tree/main/src)

### Endpoints

[Listagem de Modelos de IA Disponíveis](https://github.com/fabricaIA/.github/wiki/Listagem-de-Modelos-de-IA-Dispon%C3%ADveis)

[Classificação](https://github.com/fabricaIA/.github/wiki/Classifica%C3%A7%C3%A3o)

[Classificação em lotes](https://github.com/fabricaIA/.github/wiki/Classifica%C3%A7%C3%A3o-em-lotes)

[Regressão](https://github.com/fabricaIA/.github/wiki/Regress%C3%A3o)

[Regressão em lotes](https://github.com/fabricaIA/.github/wiki/Regress%C3%A3o-em-lotes)