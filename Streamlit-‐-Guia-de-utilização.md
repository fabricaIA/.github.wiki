## Visão Geral

O Streamlit é um framework Python voltado para a construção rápida de aplicações web interativas, especialmente útil em projetos de Engenharia de Dados, Ciência de Dados e validação de informações. Ele permite transformar scripts Python em interfaces web sem necessidade de conhecimento em frontend (HTML, CSS ou JavaScript), sendo ideal para dashboards internos, validação de bases, auditoria de dados e ferramentas administrativas.

No contexto institucional, o Streamlit pode ser utilizado para:

- Visualização exploratória de bases de dados
- Validação de qualidade de dados
- Monitoramento de indicadores
- Criação de ferramentas internas de conferência e auditoria

## Arquitetura Básica de Aplicações Streamlit

A arquitetura de uma aplicação Streamlit é simples e baseada em execução reativa do script Python.

### Modelo de Execução

O arquivo principal (ex: `app.py`) é executado de cima para baixo.
Qualquer interação do usuário (botão, selectbox, input) dispara nova execução do script.
O estado pode ser controlado via `st.session_state`.

### Componentes Principais

- Interface: `st.title()`, `st.write()`, `st.dataframe()`, `st.metric()`
- Entrada de dados: `st.text_input()`, `st.selectbox()`, `st.date_input()`
- Controle de fluxo: `st.button()`, `st.checkbox()`
- Estado: `st.session_state`
- Cache: `@st.cache_data` e `@st.cache_resource`

### Criando a Primeira Visualização
<img width="500" height="333" alt="image" src="https://github.com/user-attachments/assets/5c8bafca-7beb-47f4-a679-ff961ba0d49f" />

Execute o seguinte comando para iniciar o aplicativo do Streamlit e visualizar o dashboard:
`streamlit run app.py`












