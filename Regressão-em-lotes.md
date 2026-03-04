# Sumário
1. [Sobre](#sobre)
2. [Como usar?](#como-usar)
   - [Exemplo](#exemplo)
3. [Resposta](#resposta)
4. [HTTP Status](#http-status)
5. [Fluxo de Execução](#fluxo-de-execução)

---

### Sobre
O endpoint `predict_batch_valor_aditivo` utiliza um modelo de Machine Learning (Regressão XGBoost) para estimar o valor financeiro provável de aditivos para múltiplos contratos simultaneamente. O modelo processa as variáveis de entrada para retornar valores contínuos em porcentagem do contrato, permitindo análise de impacto financeiro em larga escala.

---

### Como usar?
#### URL: **POST /predict/aditivo/batch-regressao**

**Cabeçalho da requisição:**
* `Content-Type: application/json`
* `Accept: application/json`

#### Exemplo: 

```bash
curl -X 'POST' \
  'http://localhost:8000/predict/aditivo/batch-regressao' \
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
      "valor": 500000.0,
      "nivel_complexidade": 0.9,
      "realized_percentage": 30.0,
      "total_contracts_business": 20,
      "total_addendums_business": 5,
      "aditivo_rate_business": 0.25,
      "total_contracts_company": 8,
      "total_aditivo_company": 2,
      "aditivo_rate_company": 0.25,
      "expected_progress": 40.0,
      "execution_rate": 0.75,
      "execution_risk": 0.35,
      "time_pressure": 1.5,
      "progress_velocity": 0.4,
      "remaining_work": 70.0,
      "required_velocity": 0.9,
      "velocity_ratio": 0.44,
      "risk_score": 0.6,
      "aditivo_rate_territory": 0.2,
      "daily_execution_rate": 0.005,
      "expected_daily_rate": 0.008,
      "execution_efficiency": 0.62,
      "acceleration_needed": 0.003,
      "acceleration_factor": 1.4,
      "velocity_risk": 0.5,
      "acceleration_risk": 0.45,
      "contratado_rank": 3.2,
      "modalidade_encoded": 1,
      "regime_execucao_encoded": 1,
      "action_tipologia_encoded": 4,
      "territory_name_encoded": 20
    }
  ]'
```

#### Resposta

Status

```json
[
  {
    "valor_predito": 22.75,
    "status": "sucesso"
  },
  {
    "valor_predito": 11.00,
    "status": "sucesso"
  }
]
```


#### HTTP Status:

| Código | Descrição | Causa Comum |
| :--- | :--- | :--- |
| **200** | OK | Predição realizada com sucesso. |
| **400** | Bad Request | `ValidationException`: Erro nos tipos de dados ou dados fora dos limites esperados. |
| **422** | Unprocessable Entity | Erro de validação de esquema (Pydantic) no corpo da requisição. |
| **500** | Internal Server Error | `ModelInferenceException`: Falha ao carregar o arquivo `.joblib` ou erro técnico na inferência. |

Diagrama de sequência:

<img width="1401" height="700" alt="mermaid-diagram-2026-03-04-130759" src="https://github.com/user-attachments/assets/bdfe2bbd-3482-470f-a2ec-0d19a1ad11e8" />


