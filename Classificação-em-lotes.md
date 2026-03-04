# Sumário
1. [Sobre](#sobre)
2. [Como usar?](#como-usar)
   - [Exemplo](#exemplo)
3. [Resposta](#resposta)
4. [HTTP Status](#http-status)
5. [Fluxo de Execução](#fluxo-de-execução)

---

### Sobre
O endpoint `predict_batch_classificacao` permite o processamento de múltiplos registros simultaneamente. Ele utiliza o modelo de classificação para prever a necessidade de aditivos em uma lista de contratos, sendo ideal para otimização de performance em predições de larga escala (batch processing).

---

### Como usar?
#### URL: **POST /predict/aditivo/batch/classificacao**

**Cabeçalho da requisição:**
* `Content-Type: application/json`
* `Accept: application/json`

#### Exemplo: 

```bash
curl -X 'POST' \
  'http://localhost:8000/predict/aditivo/batch/classificacao' \
  -H 'accept: application/json' \
  -H 'Content-Type: application/json' \
  -d '[
    {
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
    },
    {
      "valor": 50000.0,
      "nivel_complexidade": 0.3,
      "realized_percentage": 90.0,
      "total_contracts_business": 2,
      "total_addendums_business": 0,
      "aditivo_rate_business": 0.0,
      "total_contracts_company": 1,
      "total_aditivo_company": 0,
      "aditivo_rate_company": 0.0,
      "expected_progress": 95.0,
      "execution_rate": 1.0,
      "execution_risk": 0.05,
      "time_pressure": 0.8,
      "progress_velocity": 0.9,
      "remaining_work": 10.0,
      "required_velocity": 0.5,
      "velocity_ratio": 1.8,
      "risk_score": 0.1,
      "aditivo_rate_territory": 0.05,
      "daily_execution_rate": 0.02,
      "expected_daily_rate": 0.02,
      "execution_efficiency": 1.0,
      "acceleration_needed": 0.0,
      "acceleration_factor": 1.0,
      "velocity_risk": 0.05,
      "acceleration_risk": 0.05,
      "contratado_rank": 5.0,
      "modalidade_encoded": 3,
      "regime_execucao_encoded": 1,
      "action_tipologia_encoded": 2,
      "territory_name_encoded": 8
    }
  ]'
```

#### Resposta

Status

```json
[
  {
    "has_addendum": true,
    "label": "Sim"
  },
  {
    "has_addendum": false,
    "label": "Não"
  }
]
```


#### HTTP Status:

| Código | Descrição | Causa Comum |
| :--- | :--- | :--- |
| **200** | OK | Predição em lote realizada com sucesso. |
| **400** | Bad Request | ValidationException: Erro nos tipos de dados ou dados fora dos limites esperados em um dos itens. |
| **422** | Unprocessable Entity | Erro de validação de esquema (Pydantic) no corpo da requisição (esperava-se uma lista). |
| **500** | Internal Server Error | ModelInferenceException: Falha ao carregar o arquivo .joblib ou erro técnico na inferência em lote. |

Diagrama de sequência:
<img width="1555" height="700" alt="mermaid-diagram-2026-03-04-130045" src="https://github.com/user-attachments/assets/ee1a4b9f-a170-46d5-ac0a-7ead68c32936" />

