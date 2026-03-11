Este documento mostra como usar **DVC (Data Version Control)** para versionar dados, modelos e pipelines no seu projeto.


## 📌 O que é DVC?

DVC é uma ferramenta que permite **versionar arquivos grandes** (dados, modelos) que Git não consegue gerenciar bem. É como Git, mas para dados e modelos de Machine Learning!

**Por que precisa de DVC?**
- ❌ Git não é bom para arquivos > 100MB
- ❌ Seus arquivos CSV/modelos (.joblib) ficam muito grandes
- ✅ DVC rastreia essas mudanças
- ✅ DVC permite recuperar versões antigas
- ✅ DVC funciona com Git para código + dados

---

## 1️. Inicializar DVC no Projeto

### Passo 1: Instalar DVC
```bash
pip install dvc dvc[gs]  # gs = Google Storage (opcional)
```

### Passo 2: Inicializar DVC no seu repositório
```bash
cd seu_projeto
git init                    # Se não tiver Git ainda
dvc init                    # Inicializar DVC
```

**O que acontece:**
- Cria pasta `.dvc/` (como `.git/`)
- Cria arquivo `.dvc/.gitignore` (para ignorar arquivos temporários)
- Cria arquivo `.dvcignore` (similar ao `.gitignore`)

### Passo 3: Confirmar no Git
```bash
git add .dvc .dvcignore .gitignore
git commit -m "Inicializar DVC"
```

---

## 2️. Rastreando Arquivos e Pastas

### 2.1 Rastrear um Arquivo CSV
```bash
# Rastrear arquivo de dados
dvc add data/raw/action_projects_siafe_contracts_raw.csv
```

**O que acontece:**
- Cria arquivo `data/raw/action_projects_siafe_contracts_raw.csv.dvc`
- Adiciona arquivo original ao `.gitignore` (não vai pro Git)
- Armazena informações sobre versão em `.dvc`

**Próximo passo:** Adicionar só o `.dvc` ao Git
```bash
git add data/raw/action_projects_siafe_contracts_raw.csv.dvc
git add .gitignore
git commit -m "Rastrear dados raw com DVC"
```

### 2.2 Rastrear uma Pasta Inteira
```bash
# Rastrear pasta de modelos
dvc add models/
```

**Resultado:**
- Cria `models/.gitignore` e `models.dvc`
- Rastreia TODOS os arquivos em `models/`

```bash
# Adicionar ao Git
git add models.dvc .gitignore
git commit -m "Rastrear modelos com DVC"
```

### 2.3 Ver Status do DVC
```bash
dvc status                  # Ver o que mudou
dvc diff                    # Ver diferenças entre versões
```

---

## 3️. Configurando Armazenamento Remoto

### 3.1 Usar Local Storage (Pasta no computador)
```bash
# Criar pasta para armazenamento remoto
mkdir -p ../dvc-storage

# Configurar como remoto
dvc remote add -d myremote ../dvc-storage
```

**Agora:**
- `-d` = defini como padrão (`-d` = default)
- `myremote` = nome do remoto

### 3.2 Usar Google Drive
```bash
# Configurar Google Drive
dvc remote add -d gdrive 'gdrive://ID_DA_PASTA'

# Autenticar
dvc remote modify gdrive auth                                # Abrirá navegador
```

### 3.3 Usar AWS S3
```bash
# Configurar S3
dvc remote add -d s3remote s3://seu-bucket/dvc-storage

# Configurar credenciais (em ~/.aws/credentials)
```

### 3.4 Ver Remotos Configurados
```bash
dvc remote list              # Listar todos os remotos
dvc remote modify myremote   # Modificar remoto
```

---

## 4️. Sincronizando com Remoto

### 4.1 Push - Enviar para Remoto
```bash
# Enviar dados para armazenamento remoto
dvc push

# Enviar arquivo específico
dvc push data/raw/action_projects_siafe_contracts_raw.csv.dvc

# Enviar com verbosidade
dvc push -v
```

**O que acontece:**
- Arquivos grandes são compactados
- Enviados para remoto (Google Drive, S3, etc)
- Só você envia, não é público

### 4.2 Pull - Baixar do Remoto
```bash
# Baixar dados do armazenamento remoto
dvc pull

# Baixar arquivo específico
dvc pull data/raw/action_projects_siafe_contracts_raw.csv.dvc

# Forçar baixar mesmo que exista
dvc pull --force
```

**Cenário:**
- Você clonou o repo de um colega
- Viu arquivo `models.dvc` mas pasta `models/` está vazia
- Roda `dvc pull` → Arquivos são baixados!

### 4.3 Fetch - Apenas Preparar
```bash
# Apenas preparar dados (não extrai ainda)
dvc fetch

# Depois extrai quando precisar
dvc checkout
```

---

## 5️. Versionando Dados

### 5.1 Após Processar Dados
```bash
# 1. Processar dados
python src/data/data_cleaning.py

# 2. Rastrear novo arquivo
dvc add data/processed/features_engineered_completo.csv

# 3. Adicionar ao Git
git add data/processed/features_engineered_completo.csv.dvc

# 4. Commitar
git commit -m "Dados processados - versão 2"

# 5. Push para remoto
dvc push
```

### 5.2 Recuperar Versão Antiga
```bash
# Ver histórico de commits
git log --oneline data/processed/features_engineered_completo.csv.dvc

# Voltar para versão anterior
git checkout abc1234 data/processed/features_engineered_completo.csv.dvc

# Atualizar arquivos
dvc checkout

# Confirmar
git commit -m "Voltar para dados versão anterior"
```

---

## 6️. Rastreando Modelos

### 6.1 Salvar Modelo com DVC
```bash
# Após treinar modelo
python pipelines/pipeline.py

# Rastrear arquivo do modelo
dvc add models/binary_classification_best_model.joblib
dvc add models/binary_classification_metadata.joblib

# Adicionar ao Git
git add models/*.dvc
git commit -m "Modelo treinado - acurácia 85%"

# Enviar para remoto
dvc push
```

### 6.2 Comparar Modelos Diferentes
```bash
# Treinar modelo novo
dvc plots modify models/model1_metrics.json -x epoch -y accuracy

# Visualizar
dvc plots show
```

---

## 7️. Criar Pipeline com DVC

### 7.1 Definir dvc.yaml
Crie um arquivo `dvc.yaml` na raiz do projeto:

```yaml
stages:
  prepare:
    cmd: python src/data/data_cleaning.py
    deps:
      - data/raw/action_projects_siafe_contracts_raw.csv
      - src/data/data_cleaning.py
    outs:
      - data/processed/cleaned_data.csv

  features:
    cmd: python src/features/feature_engineering.py
    deps:
      - data/processed/cleaned_data.csv
      - src/features/feature_engineering.py
    outs:
      - data/processed/features_engineered_completo.csv

  train:
    cmd: python pipelines/pipeline.py
    deps:
      - data/processed/features_engineered_completo.csv
      - pipelines/pipeline.py
    outs:
      - models/binary_classification_best_model.joblib
      - models/binary_classification_metadata.joblib
    metrics:
      - results/evaluation/model_results_summary.csv:
          cache: false
```

### 7.2 Executar Pipeline Completa
```bash
# Executar tudo
dvc repro

# Executar apenas um estágio
dvc repro prepare

# Forçar reexecução
dvc repro --force

# Executar em paralelo (4 jobs)
dvc repro -j 4
```

### 7.3 Visualizar Pipeline
```bash
# Ver estrutura em arquivo de texto
dvc dag

# Ver em gráfico (requer Graphviz)
dvc dag --ascii
```

**Resultado:**
```
      +---------+
      | prepare |
      +---------+
           *
           *
      +---------+
      | features|
      +---------+
           *
           *
       +-------+
       | train |
       +-------+
```

---

## 8. Métricas e Comparação

### 8.1 Registrar Métricas
No arquivo `dvc.yaml`:

```yaml
train:
  cmd: python pipelines/pipeline.py
  metrics:
    - results/evaluation/model_results_summary.csv:
        cache: false
```

### 8.2 Ver Métricas
```bash
# Mostrar métricas
dvc metrics show

# Comparar com versão anterior
dvc metrics diff

# Format específico
dvc metrics show -R
```

### 8.3 Comparar Modelos
```bash
# Treinar modelo 1
dvc repro
git add .
git commit -m "Modelo 1 - acurácia 0.82"

# Mudar código do modelo

# Treinar modelo 2
dvc repro
dvc metrics diff HEAD~1
```

---

## 9️. Gerenciando Armazenamento

### 9.1 Ver Tamanho de Arquivos
```bash
# Ver tamanho rastreado
dvc cache dir              # Localização do cache
du -sh .dvc/cache          # Tamanho do cache local

# Limpar cache
dvc cache remove
dvc cache prune            # Manter apenas versões usadas
```

### 9.2 Armazenamento Externo
```bash
# Configurar pasta específica para cache
dvc cache dir /caminho/grande/cache

# Usar link simbólico (economiza espaço)
dvc config cache.type symlink
```

---

## 10. Colaboração em Equipe

### 10.1 Colega Clona seu Repositório
```bash
# Clonar repo
git clone seu_repositorio

# Baixar dados/modelos do DVC
dvc pull
```

### 10.2 Múltiplas Pessoas Trabalhando
```bash
# Pessoa A treina modelo
python pipelines/pipeline.py
dvc add models/
git add models.dvc
git commit "Modelo v2"
git push
dvc push

# Pessoa B puxa as mudanças
git pull
dvc pull              # Baixa modelo novo
```

### 10.3 Evitar Conflitos
```bash
# Sempre puxar antes de modificar dados
dvc pull
dvc repro             # Recriar com dados novos
dvc push              # Enviar mudanças
git push
```

---

## Específico para o SIMO

### Estrutura Atual
```
seu_projeto/
├── data/
│   ├── raw/
│   │   └── action_projects_siafe_contracts_raw.csv      ← RASTREAR
│   └── processed/
│       ├── binary_classification_X_train.csv            ← RASTREAR
│       └── features_engineered_completo.csv             ← RASTREAR
├── models/
│   ├── binary_classification_best_model.joblib          ← RASTREAR
│   ├── multiclass_classification_best_model.joblib      ← RASTREAR
│   └── ... (mais modelos)                               ← RASTREAR
├── pipelines/
│   └── pipeline.py
└── notebooks/
    └── *.ipynb
```

### Setup Recomendado para o SIMO

#### Passo 1: Inicializar
```bash
cd simo-desafio
dvc init
git add .dvc .dvcignore
git commit -m "Inicializar DVC"
```

#### Passo 2: Rastrear Dados
```bash
# Dados raw
dvc add data/raw/action_projects_siafe_contracts_raw.csv
dvc add data/processed/

# Modelos
dvc add models/

# Git
git add data/raw/*.dvc data/processed/*.dvc models.dvc .gitignore
git commit -m "Rastrear dados e modelos com DVC"
```

#### Passo 3: Configurar Remoto
```bash
# Opção A: Local
mkdir -p ~/dvc-storage-simo
dvc remote add -d local ~/dvc-storage-simo

# Opção B: Google Drive
dvc remote add -d gdrive 'gdrive://ID_DA_PASTA'
dvc remote modify gdrive auth

# Salvar configuração
git add .dvc/config
git commit -m "Configurar remoto DVC"
```

#### Passo 4: Push Inicial
```bash
dvc push           # Enviar arquivos para o repositório remoto!
```

#### Passo 5: Criar Pipeline (Opcional mas Recomendado)
Crie `dvc.yaml`:
```yaml
stages:
  prepare:
    cmd: python src/data/data_cleaning.py
    deps:
      - data/raw/action_projects_siafe_contracts_raw.csv
      - src/data/data_cleaning.py
    outs:
      - data/processed/cleaned_data.csv

  train:
    cmd: python pipelines/pipeline.py
    deps:
      - data/processed/cleaned_data.csv
      - pipelines/pipeline.py
    outs:
      - models/
    metrics:
      - results/evaluation/model_results_summary.csv:
          cache: false
```

Execute:
```bash
dvc repro
dvc push
git add dvc.yaml dvc.lock
git commit -m "Definir pipeline com DVC"
```

---

## 📋 Resumo de Comandos

| Comando | Função | Exemplo |
|---------|--------|---------|
| `dvc init` | Inicializar DVC | `dvc init` |
| `dvc add` | Rastrear arquivo | `dvc add data/raw/dados.csv` |
| `dvc remote add` | Adicionar remoto | `dvc remote add -d local ~/dvc-storage` |
| `dvc push` | Enviar para remoto | `dvc push` |
| `dvc pull` | Baixar do remoto | `dvc pull` |
| `dvc fetch` | Preparar dados | `dvc fetch` |
| `dvc checkout` | Restaurar dados | `dvc checkout` |
| `dvc status` | Ver mudanças | `dvc status` |
| `dvc diff` | Comparar versões | `dvc diff` |
| `dvc repro` | Executar pipeline | `dvc repro` |
| `dvc dag` | Ver estrutura | `dvc dag --ascii` |
| `dvc metrics show` | Mostrar métricas | `dvc metrics show` |
| `dvc cache remove` | Limpar cache | `dvc cache remove` |
| `dvc remote list` | Listar remotos | `dvc remote list` |

---

## 📚 Recursos Adicionais

- 📖 [Docs Oficial DVC](https://dvc.org/doc)
- 💬 [Comunidade no Discord](https://discord.com/invite/dvwXA2N)