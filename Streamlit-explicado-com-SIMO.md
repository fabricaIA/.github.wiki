Este documento mostra como o Streamlit foi utilizado no arquivo `dashboard_app.py` presente no repositório `SIMO-DESAFIO`, na branch `feature/dashboard`, para criar um dashboard interativo.

## O que é Streamlit?

Streamlit é uma biblioteca Python que transforma scripts simples em aplicações web interativas **sem precisar de HTML/CSS/JavaScript**. Em poucas linhas de código, você cria gráficos, filtros e dashboards!

---

## 1. Configuração Inicial

```python
import streamlit as st

# Configurar a página (aba do navegador)
st.set_page_config(
    page_title="Dashboard - Dados de Contratos",
    page_icon="📊",
    layout="wide",
    initial_sidebar_state="expanded"
)
```

**O que faz:**
- `page_title` → Define o título que aparece na aba do navegador
- `page_icon` → Define o ícone da aba (emoji ou URL)
- `layout="wide"` → Usa toda a largura da tela (melhor para dashboards)
- `initial_sidebar_state="expanded"` → Abre a barra lateral por padrão

---

## 2. Estilização com CSS

```python
st.markdown("""
<style>
    .main-header {
        font-size: 2.5rem;
        font-weight: bold;
        color: #1f77b4;
    }
</style>
""", unsafe_allow_html=True)

st.markdown('<div class="main-header">📊 Dashboard Exploratório</div>', unsafe_allow_html=True)
```

**O que faz:**
- Permite escrever CSS customizado para estilizar elementos
- `unsafe_allow_html=True` → Permite usar HTML/CSS no Streamlit

---

## 3. Cache de Dados (Importante!)

```python
@st.cache_data
def load_data():
    """Carrega os dados brutos"""
    df = pd.read_csv(ARQUIVO_RAW, sep=';', low_memory=False)
    return df

# Carregar dados
df_raw = load_data()
```

**O que faz:**
- `@st.cache_data` → Carrega os dados UMA VEZ e reutiliza
- Sem isso, toda vez que você interage, os dados seriam lidos novamente
- **Torna o dashboard muito mais rápido!**

---

## 4. Barra Lateral com Filtros

### 4.1 Título da Sidebar
```python
st.sidebar.header("🔍 Filtros")
```

### 4.2 Seletor de Data
```python
date_range = st.sidebar.date_input(
    "📅 Período de Início",
    value=(min_date, max_date),
    min_value=min_date,
    max_value=max_date
)

df_filtered = df_raw[(df_raw['data_inicio_vigencia'].dt.date >= date_range[0])]
```

**O que faz:**
- Cria um seletor de datas
- Filtra o DataFrame baseado na seleção do usuário

### 4.3 Seletor (Dropdown)
```python
modalidades = ['Todas'] + sorted(df_filtered['modalidade'].dropna().unique().tolist())
modalidade_selecionada = st.sidebar.selectbox("📋 Modalidade", modalidades)

if modalidade_selecionada != 'Todas':
    df_filtered = df_filtered[df_filtered['modalidade'] == modalidade_selecionada]
```

**O que faz:**
- Cria um dropdown com opções
- Filtra dados de acordo com a seleção

### 4.4 Botões de Radio
```python
aditivo_filter = st.sidebar.radio("💰 Aditivo", ['Todos', 'Com Aditivo', 'Sem Aditivo'])

if aditivo_filter == 'Com Aditivo':
    df_filtered = df_filtered[df_filtered['tem_aditivo'] == True]
```

**O que faz:**
- Cria botões de múltipla escolha (selecione apenas um)

### 4.5 Slider (Controle Deslizante)
```python
valor_range = st.sidebar.slider(
    "💵 Faixa de Valor (R$)",
    min_value=min_valor,
    max_value=max_valor,
    value=(min_valor, max_valor),
    format="R$ %d"
)

df_filtered = df_filtered[
    (df_filtered['valor'] >= valor_range[0]) &
    (df_filtered['valor'] <= valor_range[1])
]
```

**O que faz:**
- Cria um slider para selecionar um intervalo
- Útil para filtrar valores mínimos e máximos

### 4.6 Métricas na Sidebar
```python
st.sidebar.metric("📊 Registros", f"{len(df_filtered):,}")
st.sidebar.metric("📈 Total Original", f"{len(df_raw):,}")
```

**O que faz:**
- Exibe números destacados (KPIs)

---

## 5. Conteúdo Principal - Métricas

```python
st.header("📈 Visão Geral")

col1, col2, col3, col4 = st.columns(4)

with col1:
    total_contratos = len(df_filtered)
    st.metric("Total de Contratos", f"{total_contratos:,}")

with col2:
    valor_total = df_filtered['valor_total'].sum()
    st.metric("Valor Total (R$)", f"R$ {valor_total:,.0f}")
```

**O que faz:**
- `st.columns(4)` → Divide a tela em 4 colunas iguais
- `with col1:` → Coloca o conteúdo dentro da primeira coluna
- `st.metric()` → Mostra um número grande e destacado

---

## 6. Abas (Tabs)

```python
tab1, tab2, tab3 = st.tabs([
    "💰 Valores e Aditivos", 
    "📅 Análise Temporal", 
    "📊 Categorias"
])

with tab1:
    st.subheader("💰 Análise de Valores e Aditivos")
    # Conteúdo da aba 1
    
with tab2:
    st.subheader("📅 Análise Temporal")
    # Conteúdo da aba 2
```

**O que faz:**
- Cria abas que o usuário pode clicar para trocar de visualização
- Mantém a página organizada e menos poluída

---

## 7. Gráficos (Plotly)

```python
fig_valor = px.histogram(
    df_filtered.dropna(subset=['valor']),
    x='valor',
    nbins=50,
    title='Distribuição de Valores Iniciais',
    labels={'valor': 'Valor (R$)', 'count': 'Quantidade'},
    color_discrete_sequence=['#1f77b4']
)

fig_valor.update_xaxes(type="log")
fig_valor.update_layout(height=400)
st.plotly_chart(fig_valor, use_container_width=True)
```

**O que faz:**
- `px.histogram()` → Cria um histograma
- `st.plotly_chart()` → Exibe o gráfico no Streamlit
- `use_container_width=True` → Gráfico usa toda a largura disponível
- Plotly permite **interatividade**: zoom, pan, hover com informações

---

## 8. Mensagens de Carregamento (Spinner)

```python
with st.spinner('📊 Carregando gráfico de valores...'):
    fig_valor = px.histogram(...)
    st.plotly_chart(fig_valor, use_container_width=True)
```

**O que faz:**
- Exibe uma animação de carregamento enquanto o código roda
- Melhor experiência do usuário

---

## 9. Tabelas Interativas

```python
st.markdown("**Discriminação de Casos:**")

st.dataframe(
    df_tabela[cols_disponiveis]
        .sort_values('realized_percentage')
        .sample(20),
    use_container_width=True,
    height=300
)
```

**O que faz:**
- `st.dataframe()` → Exibe DataFrames de forma interativa
- Usuário pode clicar nas colunas para ordenar
- Pode pesquisar dentro da tabela

---

## 10. Barra Divisória

```python
st.markdown("---")
```

**O que faz:**
- Cria uma linha separadora visual

---

## Condicionais e Lógica

```python
if quantidade_inc1 > 0:
    col1, col2, col3 = st.columns(3)
    with col1:
        st.metric("Quantidade", f"{quantidade_inc1:,}")
else:
    st.success("✅ Nenhum projeto com esse critério!")
```

**O que faz:**
- Exibe conteúdo diferente baseado em condições
- `st.success()`, `st.error()`, `st.warning()` → Mensagens coloridas

---

## Visualização

<img width="700" height="450" alt="image" src="https://github.com/user-attachments/assets/7c832128-8884-4e8f-9a26-f782d4f6101a" />

---

## 📋 Resumo dos Componentes Usados

| Componente | Função | Exemplo |
|-----------|--------|---------|
| `st.header()` | Título grande | `st.header("Título")` |
| `st.subheader()` | Subtítulo | `st.subheader("Subtítulo")` |
| `st.metric()` | KPI/número destacado | `st.metric("Label", "Valor")` |
| `st.columns()` | Layout em colunas | `col1, col2 = st.columns(2)` |
| `st.tabs()` | Abas | `tab1, tab2 = st.tabs(["Aba 1", "Aba 2"])` |
| `st.selectbox()` | Dropdown | `st.selectbox("Label", options)` |
| `st.radio()` | Botões | `st.radio("Label", options)` |
| `st.slider()` | Controle deslizante | `st.slider("Label", min, max)` |
| `st.date_input()` | Seletor de data | `st.date_input("Label")` |
| `st.dataframe()` | Tabela interativa | `st.dataframe(df)` |
| `st.plotly_chart()` | Gráfico interativo | `st.plotly_chart(fig)` |
| `st.spinner()` | Carregamento | `with st.spinner('...')` |
| `st.sidebar.*` | Coloca na barra lateral | `st.sidebar.selectbox()` |
| `st.cache_data` | Cacheia dados | `@st.cache_data` |

---

## 🚀 Como Executar o Dashboard

```bash
streamlit run dashboard_app.py
```

Isso abre o dashboard no navegador em `http://localhost:8501`

---

## 💡 Dicas Importantes

1. **Organize com `st.columns()` e `st.tabs()`** → Dashboard fica limpo e profissional
2. **Use `@st.cache_data` para dados** → Melhora performance drasticamente
3. **Use emojis nos rótulos** → Deixa a interface mais intuitiva
4. **Explique o que cada filtro faz** → Melhor UX para usuários
5. **Use `with st.spinner()`** → Feedback visual durante processamento
