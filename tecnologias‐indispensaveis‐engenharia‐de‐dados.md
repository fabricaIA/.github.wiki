# 🛠️ Tecnologias Indispensáveis - Eng. de Dados

Este documento descreve o conjunto mínimo de tecnologias necessárias para viabilizar projetos básicos de Engenharia de Dados na Fábrica de IA. As ferramentas aqui apresentadas representam a base estrutural para construção de pipelines confiáveis, rastreáveis e reprodutíveis.

---

# 1. Linguagens e Manipulação de Dados

Esta categoria representa a base estrutural de qualquer projeto de Engenharia de Dados. Antes de discutir arquitetura, governança ou modelos de IA, é necessário garantir a capacidade de acessar, consultar, transformar e validar dados.

As ferramentas abaixo constituem o núcleo mínimo para qualquer pipeline funcional.

## 1.1 SQL (PostgreSQL / MySQL)

O SQL (Structured Query Language) é a linguagem padrão para interação com bancos de dados relacionais. Em ambientes institucionais ou governamentais, dados estruturados estão majoritariamente armazenados em bancos como PostgreSQL ou MySQL.

O domínio de SQL permite:

- Consultar grandes volumes de dados de forma eficiente;
- Realizar filtros, agregações e junções entre múltiplas tabelas;
- Implementar regras de transformação diretamente no banco;
- Projetar e modelar estruturas lógicas (normalização, chaves primárias e estrangeiras);
- Criar visões (views) para padronização de consumo de dados.

Além disso, SQL é frequentemente a primeira camada de validação da qualidade dos dados. Mesmo em arquiteturas modernas (lakehouse ou data lakes), SQL continua sendo a interface universal de consulta. Em projetos básicos, é indispensável para extração e preparação inicial dos dados.

Links Úteis:

- [Guia de utilização (inglês)](https://medium.com/@pratik.941/sql-tutorial-a-guide-to-sql-queries-b6a7cd7da8b6)

## 1.2 Python

O Python é a principal linguagem de integração em projetos de dados e Inteligência Artificial. Sua ampla adoção na comunidade científica e corporativa faz dela uma escolha consolidada para orquestrar tarefas, integrar sistemas e aplicar transformações complexas.

Na Engenharia de Dados, Python é utilizado para:

- Automatizar rotinas de extração e transformação;
- Integrar bancos de dados, APIs e arquivos;
- Aplicar regras de validação e limpeza;
- Criar scripts reutilizáveis para pipelines;
- Implementar testes de consistência de dados.

Sua grande vantagem está no vasto ecossistema de bibliotecas voltadas para dados, estatística e integração com sistemas externos.

Links Úteis:
- [Guia de utilização](https://medium.com/@alberteije/uma-breve-introdu%C3%A7%C3%A3o-ao-python-8b330c5bc4ce)


## 1.3 Pandas

O Pandas é a principal biblioteca de manipulação de dados tabulares em Python. Ele permite trabalhar com estruturas chamadas DataFrames, que funcionam como tabelas em memória, semelhantes a planilhas ou tabelas SQL.

É especialmente importante nas fases de:

- Limpeza de dados (remoção de duplicidades, tratamento de valores nulos);
- Padronização de formatos (datas, textos, categorias);
- Transformações estruturais (pivot, merge, groupby);
- Validação preliminar antes do armazenamento final.

Em projetos básicos, o Pandas é frequentemente o primeiro ambiente de tratamento após a ingestão dos dados. Ele permite configurar regras de transformação que posteriormente podem ser incorporadas a pipelines automatizados.

Links Úteis:
- [Guia de utilização básica](https://medium.com/@dev.daniel.amorim/python-pandas-24ab58577de5)
- [Análise exploratória](https://medium.com/@renata-biaggi/guia-completo-an%C3%A1lise-explorat%C3%B3ria-de-dados-com-python-2964fa2940f4)

---

# 2. Ingestão e Pipeline (ETL / ELT)

A ingestão garante que o dado saia da origem e chegue ao destino de forma íntegra, rastreável e reprodutível. Mesmo em projetos de menor porte, é necessário estruturar minimamente esse fluxo.

## 2.1 DBeaver

O DBeaver é uma ferramenta gráfica (GUI) para administração de bancos de dados. Ele permite conectar-se a diferentes sistemas por meio de uma interface visual intuitiva.

Sua importância está em:

- Visualizar tabelas e registros rapidamente;
- Executar consultas SQL de forma interativa;
- Inspecionar estruturas de banco (schemas, índices, constraints);
- Validar resultados de transformações.

Embora não faça parte diretamente do pipeline automatizado, o DBeaver é fundamental para inspeção, depuração e validação manual durante o desenvolvimento.

Links Úteis:
- [Guia de utilização](https://medium.com/@edilsonathaydejunior/dbeaver-explorando-o-universo-dos-bancos-de-dados-5e55048eaf08)

## 2.2 Postman

O Postman é uma ferramenta para teste e exploração de APIs. Em projetos que dependem de dados externos, o acesso geralmente ocorre por meio de APIs REST.

O Postman permite:

- Testar requisições HTTP (GET, POST, PUT, DELETE);
- Inspecionar respostas em formato JSON;
- Validar autenticação e tokens;
- Documentar chamadas de API.

Antes de automatizar uma integração via Python, é recomendável validar manualmente o comportamento da API utilizando o Postman.

Links Úteis:
- [Guia de utilização](https://medium.com/trainingcenter/testando-sua-api-com-o-postman-9a927ddc2f93)

## 2.3 Docker

O Docker é uma tecnologia de conteinerização que permite empacotar aplicações e suas dependências em um ambiente isolado e reprodutível.

Sua importância em projetos de dados está em:

- Garantir que o ambiente de desenvolvimento seja replicável;
- Evitar conflitos de versões de bibliotecas;
- Facilitar implantação em servidores ou ambientes de homologação;
- Padronizar configurações entre equipes.

Mesmo em projetos básicos, o uso de Docker reduz significativamente problemas de inconsistência entre máquinas e melhora a reprodutibilidade técnica.

Links Úteis:
- [Guia de utilização](https://medium.com/data-hackers/docker-do-zero-a-marinheiro-adf4d9087f76)

---

# 3. Versionamento

Mesmo em projetos iniciais, é essencial garantir rastreabilidade, controle de mudanças e capacidade de auditoria.

## 3.1 Git (GitHub / GitLab)

O Git é o sistema padrão de versionamento de código. Plataformas como GitHub e GitLab permitem armazenar repositórios, controlar versões e colaborar em equipe.

No contexto da Engenharia de Dados, o Git é utilizado para:

- Versionar scripts de extração e transformação;
- Controlar alterações em pipelines;
- Manter histórico de modificações;
- Trabalhar com branches para experimentação segura.

O versionamento não é opcional: ele é requisito mínimo para governança e manutenção sustentável do projeto.

Links Úteis:
- [Guia de utilização](https://medium.com/@hitoshyamamoto/git-na-pr%C3%A1tica-um-guia-completo-e-explicado-para-iniciantes-7cdaf1914e1f)
- [Além do Básico](https://itanuromero.medium.com/al%C3%A9m-do-b%C3%A1sico-como-git-funciona-e-como-us%C3%A1-lo-da-maneira-correta-9c48ddd0711d)

## 3.2 DVC (Data Version Control)

O DVC complementa o Git ao permitir o versionamento de datasets, que normalmente são grandes demais para serem armazenados diretamente em repositórios tradicionais.

Ele possibilita:

- Associar versões específicas de dados a versões de código;
- Reproduzir experimentos com o mesmo conjunto de dados;
- Rastrear qual dataset originou determinado resultado;
- Armazenar dados em repositórios externos (storage remoto).

O DVC representa um diferencial importante quando há necessidade de auditabilidade ou quando múltiplas versões de dados são utilizadas.

Links Úteis:
- [Guia de utilização](https://medium.com/@andre-almd/utilizando-o-data-version-control-dvc-em-projetos-de-machine-learning-9db074d75c02)
- [[Guia DVC (Data Version Control)|Guia DVC (Data Version Control)]]

---

# 4. Exploração e Visualização

Antes de qualquer modelagem, é necessário compreender o comportamento, as inconsistências e os riscos presentes nos dados.

## 4.1 Jupyter Notebook

O Jupyter Notebook é um ambiente para análise exploratória de dados. Ele permite combinar código, visualizações e documentação em um único documento interativo.

É amplamente utilizado para:

- Explorar estatísticas descritivas;
- Testar hipóteses;
- Visualizar distribuições e padrões;
- Prototipar transformações.

Sua principal vantagem é a capacidade de integrar texto e código, facilitando reprodutibilidade e compartilhamento técnico.

Links Úteis:

- [Guia de utilização (inglês)](https://medium.com/velotio-perspectives/the-ultimate-beginners-guide-to-jupyter-notebooks-6b00846ed2af)

## 4.2 Streamlit ou Power BI

Ferramentas de visualização transformam análises técnicas em representações compreensíveis para gestores e equipes multidisciplinares.

**Streamlit** é uma ferramenta em Python para criação rápida de dashboards interativos. É útil para validar qualidade de dados, testar indicadores e compartilhar protótipos internos.

**Power BI** é uma plataforma de Business Intelligence amplamente utilizada em ambientes institucionais. Permite construir dashboards, integrar múltiplas fontes de dados e monitorar indicadores de qualidade e desempenho.

Mesmo dashboards simples ajudam a identificar inconsistências, lacunas e riscos antes da etapa de modelagem.

Links Úteis:

- [Streamlit - Guia Geral](https://medium.com/@coutinholps/dashboard-r%C3%A1pido-com-python-e-streamlit-6aa7df1fda49)
- [Streamlit - SIMO](https://github.com/fabricaIA/.github/wiki/Streamlit-explicado-com-SIMO)