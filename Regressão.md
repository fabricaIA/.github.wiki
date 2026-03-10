# Endpoint: Predição de Valor de Aditivo (Regressão Simples)

## Sumário
* [Sobre](#sobre)
* [Como usar?](#como-usar)
* [Exemplo](#exemplo)
* [Resposta](#resposta)
* [HTTP Status](#http-status)
* [Diagrama de sequência](#Diagrama-de-sequência)

---

## Sobre

O endpoint `predict_valor_aditivo` utiliza um modelo de Machine Learning (Regressão XGBoost) para estimar o valor financeiro provável de um aditivo para **um único contrato**. O modelo processa as variáveis de entrada específicas daquele contrato e retorna um valor contínuo (em porcentagem ou valor financeiro), permitindo a análise de impacto de forma individualizada.

---

## Como usar?

**URL:** `POST /predict/aditivo/regressao`

**Cabeçalho da requisição:**
* `Content-Type: application/json`
* `Accept: application/json`
* `Authorization: Bearer <seu_token_jwt>` *(Se a autenticação já estiver ativa nesta rota)*

---

## Exemplo

Exemplo de requisição utilizando o `curl`:

```bash
curl -X 'POST' \
  'http://localhost:8000/predict/aditivo/regressao' \
  -H 'accept: application/json' \
  -H 'Content-Type: application/json' \
  -H 'Authorization: Bearer SEU_TOKEN_AQUI' \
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

## Resposta

A resposta retorna um objeto JSON com o valor predito para o contrato enviado.

### Exemplo de Sucesso (Status 200):

```bash
{
  "valor_predito": 22.75,
  "status": "sucesso"
}

```
### HTTP Status:

| Código | Descrição | Causa Comum |
| :--- | :--- | :--- |
| **200** | OK | Predição realizada com sucesso. |
| **400** | Bad Request | Erro na regra de negócio ou dados fora dos limites estatísticos aceitos pelo modelo. |
| **401** | Unauthorized | Token JWT ausente, inválido ou expirado. |
| **422** | Unprocessable Entity | Erro de validação de esquema (Pydantic). Algum campo obrigatório está faltando ou com o tipo errado (ex: enviou string no lugar de float). |
| **500** | Internal Server Error | `ModelInferenceException`: Falha ao carregar o arquivo `.joblib` ou erro técnico na inferência. |

### Diagrama de sequência:

<img width="1401" height="700" alt="mermaid-diagram-2026-03-04-130759" src="https://mermaid.ink/img/pako:eNp1U92K2kAUfpVhrlKImjXZVOdiYeuuZVtdxZRSSiCcmtEdiDPpzES6FZ-mF4W-hi_WM0kUizaQwCTfzznfOdnRpco5ZdTw7xWXS_4gYK1hk0qCVwnaiqUoQVoyImDIqBBc2suPC_dxoSrLNfHGYOz9_OnNJSxxsLnmuVhaoWTC9VYs-SVu6nD3ubBiq6ZQllxfsXycn6kteKmMsEq_XiInDjfFNouJgtxpNZhR5-5uwch8lnwivbLR6UHj2tN8rbkxoIj3IZk9t80skJIw0oKzLRRKZy3F0y5CY02LbZ7PynKitphL4k-ZKxdLg8Pvwy9FcmVIDvhsoAmKI6SVyazKvtWird6005g753MHR8MwGFlzm5WncL2UtoVlp15S6tf0YzePc-ROGubGBXSd1MInnaPTl_fvlDI4gwajdBPv9b5rxpNccX34I5cCyGeOcxJQEG8OMgfzTzU1usy7D2BhjIvIPSHLymY5ni-BddHdtmkvX50hmrBWhQL7n3kwMlZ6g7rtNACjN7hGFshKSMCfQWg4Ztzsyi6lzcxrS4vZtBY-SSkSbWXcK2P1_rgwSBwx0g8CMvvY7hL16VqLnDKrK-7TDccq3JHuHCml9oVvuNNJac5XUBU2pancIw33-atSmyNTq2r9QtkKCoOnqsSQjj_w6a3mEnd-pCppKYuiWoOyHf1BWdiNwzCK42g4iONhdOvTV8r6YdgdDG6it0HUjwdREN_uffqzNg26wzAK-3gHQXwTRkG4_wuypV_3?type=png)](https://mermaid.live/edit#pako:eNp1U92K2kAUfpVhrlKImjXZVOdiYeuuZVtdxZRSSiCcmtEdiDPpzES6FZ-mF4W-hi_WM0kUizaQwCTfzznfOdnRpco5ZdTw7xWXS_4gYK1hk0qCVwnaiqUoQVoyImDIqBBc2suPC_dxoSrLNfHGYOz9_OnNJSxxsLnmuVhaoWTC9VYs-SVu6nD3ubBiq6ZQllxfsXycn6kteKmMsEq_XiInDjfFNouJgtxpNZhR5-5uwch8lnwivbLR6UHj2tN8rbkxoIj3IZk9t80skJIw0oKzLRRKZy3F0y5CY02LbZ7PynKitphL4k-ZKxdLg8Pvwy9FcmVIDvhsoAmKI6SVyazKvtWird6005g753MHR8MwGFlzm5WncL2UtoVlp15S6tf0YzePc-ROGubGBXSd1MInnaPTl_fvlDI4gwajdBPv9b5rxpNccX34I5cCyGeOcxJQEG8OMgfzTzU1usy7D2BhjIvIPSHLymY5ni-BddHdtmkvX50hmrBWhQL7n3kwMlZ6g7rtNACjN7hGFshKSMCfQWg4Ztzsyi6lzcxrS4vZtBY-SSkSbWXcK2P1_rgwSBwx0g8CMvvY7hL16VqLnDKrK-7TDccq3JHuHCml9oVvuNNJac5XUBU2pancIw33-atSmyNTq2r9QtkKCoOnqsSQjj_w6a3mEnd-pCppKYuiWoOyHf1BWdiNwzCK42g4iONhdOvTV8r6YdgdDG6it0HUjwdREN_uffqzNg26wzAK-3gHQXwTRkG4_wuypV_3"/>