# Sumário
1. [Sobre](#sobre)
2. [Como usar?](#como-usar)
   - [Exemplo](#exemplo)
3. [Resposta](#resposta)
4. [HTTP Status](#http-status)
5. [Fluxo de Execução](#fluxo-de-execução-diagrama-sequência)

### Sobre
O endpoint `predict_classificacao` utiliza um modelo de Machine Learning (Classificação) para analisar variáveis contratuais, de execução e de histórico de fornecedores. O objetivo é prever a probabilidade de um contrato necessitar de um **termo aditivo**.

---

### Como usar?
#### URL: **POST /predict/aditivo/classificacao**

**Cabeçalho da requisição:**
* `Content-Type: application/json`
* `Accept: application/json`

#### Exemplo: 

```bash
curl -X 'POST' \
  'http://localhost:8000/predict/aditivo/classificacao' \
  -H 'accept: application/json' \
  -H 'Content-Type: application/json' \
  -d '{
    "valor": 150000.0,
    "nivel_complexidade": 0.8,
    "realized_percentage": 45.5,
    "total_contracts_business": 10,
    "total_addendums_business": 2,
    "aditivo_rate_business": 0.2,
    "total_contracts_company": 5,
    "total_aditivo_company": 1,
    "aditivo_rate_company": 0.2,
    "expected_progress": 50.0,
    "execution_rate": 0.9,
    "execution_risk": 0.15,
    "time_pressure": 1.2,
    "progress_velocity": 0.5,
    "remaining_work": 54.5,
    "required_velocity": 0.7,
    "velocity_ratio": 0.71,
    "risk_score": 0.3,
    "aditivo_rate_territory": 0.1,
    "daily_execution_rate": 0.01,
    "expected_daily_rate": 0.012,
    "execution_efficiency": 0.85,
    "acceleration_needed": 0.002,
    "acceleration_factor": 1.1,
    "velocity_risk": 0.2,
    "acceleration_risk": 0.25,
    "contratado_rank": 4.5,
    "modalidade_encoded": 1,
    "regime_execucao_encoded": 2,
    "action_tipologia_encoded": 5,
    "territory_name_encoded": 12
  }'
```

#### Resposta

Status

```json
{
  "has_addendum": true,
  "label": "Sim"
}
```

#### HTTP Status:

| Código | Descrição | Causa Comum |
| :--- | :--- | :--- |
| **200** | OK | Predição realizada com sucesso. |
| **400** | Bad Request | `ValidationException`: Erro nos tipos de dados ou dados fora dos limites esperados. |
| **422** | Unprocessable Entity | Erro de validação de esquema (Pydantic) no corpo da requisição. |
| **500** | Internal Server Error | `ModelInferenceException`: Falha ao carregar o arquivo `.joblib` ou erro técnico na inferência. |

---

#### Fluxo de Execução (Diagrama Sequência):

#### Fluxo de Execução (Diagrama Sequência):

![mermaid-diagram](https://github.com/user-attachments/assets/78e5f8d8-31d8-429e-b94e-1ca61ff2dafc)

