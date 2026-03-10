# Endpoint: Listar Modelos de IA Disponíveis

## Sumário
* [Sobre](#sobre)
* [Como usar?](#como-usar)
* [Exemplo](#exemplo)
* [Resposta](#resposta)
* [HTTP Status](#http-status)
* [Diagrama de sequência](#Diagrama-de-sequência)

---

## Sobre

O endpoint de listagem de modelos retorna um array com os nomes (aliases) dos modelos de Inteligência Artificial que foram carregados na memória RAM durante a inicialização (evento `lifespan`) da API e estão prontos para uso. Este endpoint fornece **observabilidade** para o sistema, permitindo que o front-end ou outras integrações saibam dinamicamente quais algoritmos estão disponíveis antes de solicitar uma predição.

---

## Como usar?

**URL:** `GET /modelos`

**Cabeçalho da requisição:**
* `Accept: application/json`
* `Authorization: Bearer <seu_token_jwt>` *(Acesso protegido)*

---

## Exemplo

Exemplo de requisição utilizando o `curl`:

```bash
curl -X 'GET' \
  'http://localhost:8000/modelos' \
  -H 'accept: application/json' \
  -H 'Authorization: Bearer SEU_TOKEN_AQUI'
```

---

## Resposta

A resposta retorna um objeto JSON padronizado pelo schema ModelListResponse, contendo a contagem e os nomes dos modelos em operação.

### Exemplo de Sucesso (Status 200):
```bash
{
  "status": "sucesso",
  "total_modelos": 2,
  "modelos": [
    "aditivo_classificacao",
    "aditivo_regressao"
  ]
}
```

---

### HTTP Status:

| Código | Descrição | Causa Comum |
| :--- | :--- | :--- |
| **200** | OK | Consulta realizada e modelos listados com sucesso. |
| **401** | Unauthorized | Token JWT ausente, inválido ou expirado. |
| **500** | Internal Server Error | Erro técnico inesperado ao acessar o serviço ou ler o cache de modelos da aplicação. |


### Diagrama de sequência:
<img width="1401" height="700" alt="mermaid-diagram-2026-03-04-130759" src="https://mermaid.ink/img/pako:eNp1kt9q2zAUxl_loCsHXM9_kjTVRaFzy6BLm2KHDTaPoNkniVZb8iQ5NAt5ml3sAfoIebHJcZINQg0ySOd3zvedI21ILgsklGj82aDI8ZazhWJVJsB-NVOG57xmwkAMTENcchTmPJi0wUQ2BhU4la1YznIpjJJliap3zqct_9ByKaoVz_EcGZ-QsWQFqkx0THxxfZ1Q-HA3hXd7JanBeY9MWempfEZxkOv-j9IgyJWN2ZxPrOQF2_3Z_ZZw_3kKK87gFmsUhe7oxNZOKZRcG6Zmh-qzgutaCr5Crp03iqfumEIshW5Kw4BJyFm-RBAMKqx2r8oKJTcPXVZqRSz9X2teJ6W9Z1yfJMYXnZmxNfNVG_UNnLsXChlhBTd8JWd5ybTmc26lmMyIC57nvWWPwk1dWrLrvZCtV6OYkeA8rQs7bp73_rlLu16M2r3yg09rIsF2DBqPXHcPZ2FwJt9_oJG940gtF1MIfR8mH8G5TyePMJeqYoYVskdcslC8INSoBl1SoQ20W7Jp0zNillhhRtq-C5wzO96MZGJr0-wj-SJldcxUslksCZ2zUttdUxfMHN_y6VTZm0YVy0YYQkf94b4IoRvyQuhFEA29aDiMroIwDAaBH166ZG3PL0MvCEaDQTgKhoPQj0Zbl_zaC_veVdSPQrt8fxhEfT_a_gXdABEk?type=png)](https://mermaid.live/edit#pako:eNp1kt9q2zAUxl_loCsHXM9_kjTVRaFzy6BLm2KHDTaPoNkniVZb8iQ5NAt5ml3sAfoIebHJcZINQg0ySOd3zvedI21ILgsklGj82aDI8ZazhWJVJsB-NVOG57xmwkAMTENcchTmPJi0wUQ2BhU4la1YznIpjJJliap3zqct_9ByKaoVz_EcGZ-QsWQFqkx0THxxfZ1Q-HA3hXd7JanBeY9MWempfEZxkOv-j9IgyJWN2ZxPrOQF2_3Z_ZZw_3kKK87gFmsUhe7oxNZOKZRcG6Zmh-qzgutaCr5Crp03iqfumEIshW5Kw4BJyFm-RBAMKqx2r8oKJTcPXVZqRSz9X2teJ6W9Z1yfJMYXnZmxNfNVG_UNnLsXChlhBTd8JWd5ybTmc26lmMyIC57nvWWPwk1dWrLrvZCtV6OYkeA8rQs7bp73_rlLu16M2r3yg09rIsF2DBqPXHcPZ2FwJt9_oJG940gtF1MIfR8mH8G5TyePMJeqYoYVskdcslC8INSoBl1SoQ20W7Jp0zNillhhRtq-C5wzO96MZGJr0-wj-SJldcxUslksCZ2zUttdUxfMHN_y6VTZm0YVy0YYQkf94b4IoRvyQuhFEA29aDiMroIwDAaBH166ZG3PL0MvCEaDQTgKhoPQj0Zbl_zaC_veVdSPQrt8fxhEfT_a_gXdABEk"/>