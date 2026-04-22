# Rapid Reviews em Engenharia de Software

> **Status:** 🟨 Em revisão

> Um guia completo sobre o conceito, motivação e execução passo a passo de uma Rapid Review.

---

## Sumário

1. [O que é uma Rapid Review?](#1-o-que-é-uma-rapid-review)
2. [Por que usar Rapid Reviews?](#2-por-que-usar-rapid-reviews)
3. [Rapid Review vs. Revisão Sistemática](#3-rapid-review-vs-revisão-sistemática)
4. [Quando NÃO usar uma Rapid Review](#4-quando-não-usar-uma-rapid-review)
5. [Guia Passo a Passo](#5-guia-passo-a-passo)
   - [Fase 1 - Planejamento](#fase-1---planejamento)
   - [Fase 2 - Execução](#fase-2---execução)
   - [Fase 3 - Relato](#fase-3---relato)
6. [Evidence Briefing - Como Estruturar o Relatório](#6-evidence-briefing---como-estruturar-o-relatório)
7. [Referências](#7-referências)

---

## 1. O que é uma Rapid Review?

Uma **Rapid Review (RR)** é um estudo secundário orientado à prática, cujo objetivo principal é fornecer **evidências científicas para apoiar a tomada de decisão** em contextos reais de desenvolvimento de software. Diferentemente de revisões sistemáticas tradicionais, que podem levar meses ou anos, as Rapid Reviews entregam evidências em **dias ou semanas**, a um custo menor e por meio de formatos mais acessíveis a profissionais da indústria.

### Princípios Fundamentais

As Rapid Reviews, apesar de sua alta variabilidade metodológica, compartilham três aspectos centrais:

**1. Orientação prática e colaboração com profissionais**

Uma RR só faz sentido quando está vinculada a um problema real que existe em um projeto ou empresa de software. Os profissionais (practitioners) devem participar ativamente de todas as etapas, garantindo que as perguntas de pesquisa e os critérios de seleção reflitam as necessidades reais do contexto deles. RRs conduzidas sem essa colaboração são consideradas desvios metodológicos e devem ser evitadas.

**2. Redução de custos e tempo**

Para caber na agenda dos profissionais, a RR simplifica ou omite algumas etapas das revisões sistemáticas completas, como limitar fontes de busca, usar um único revisor para triagem ou dispensar a avaliação formal de qualidade dos estudos. Toda concessão metodológica deve ser registrada e justificada no protocolo.

**3. Comunicação acessível dos resultados**

Os resultados de uma RR devem ser apresentados em formatos que façam sentido para profissionais, não para acadêmicos. O formato recomendado é o **Evidence Briefing**: um documento de uma página que resume as principais descobertas de forma direta e visualmente clara.

> ⚠️ **Importante:** Rapid Reviews são sistemáticas. Elas não são sinônimo de revisão ad-hoc da literatura. Um protocolo bem documentado é obrigatório.

---

## 2. Por que usar Rapid Reviews?

A engenharia de software acumulou, nas últimas décadas, um vasto corpo de pesquisa empírica. O problema é que boa parte desse conhecimento **não chega à prática**: pesquisas mostram que, de 120 estudos secundários analisados, apenas 6 dos seus autores confirmaram impacto direto na indústria, e somente 32 incluíam diretrizes para profissionais. (CARTAXO et al. (2020))

As Rapid Reviews também permitem o desenvolvimento de ferramentas e guias práticos **mais rapidamente** do que revisões sistemáticas completas.

Na engenharia de software, as RRs contribuem para:

- Apoiar decisões de gerentes e desenvolvedores com base em evidências científicas.
- Aproximar a pesquisa acadêmica dos desafios reais da indústria.
- Fortalecer a agenda de pesquisa aplicada dos próprios pesquisadores.

---

## 3. Rapid Review vs. Revisão Sistemática

A tabela abaixo resume as principais diferenças metodológicas entre os dois tipos de estudo secundário:

| Característica       | Rapid Review                                      | Revisão Sistemática (SR)                               |
|----------------------|---------------------------------------------------|--------------------------------------------------------|
| **Origem do problema** | Vinculado a um problema prático real              | Pode emergir de contextos acadêmicos ou práticos       |
| **Perguntas de pesquisa** | Focadas na solução do problema do profissional | Podem ser exploratórias e sem orientação prática       |
| **Stakeholders**     | Conduzida em colaboração com profissionais        | Pesquisadores conduzem o processo; profissionais são opcionais |
| **Prazo**            | Dias ou semanas                                   | Meses ou anos                                          |
| **Fontes de busca**  | Uma ou poucas fontes (ex: Scopus)                 | Múltiplas fontes recomendadas                          |
| **Triagem**          | Pode ser feita por uma única pessoa               | Exige pelo menos dois revisores independentes          |
| **Avaliação de qualidade** | Por uma pessoa ou omitida, com justificativa | Realizada em pares                                     |
| **Extração de dados** | Conduzida por uma única pessoa                   | Conduzida em pares para evitar viés                    |
| **Síntese**          | Narrativa descritiva                              | Métodos sistemáticos (meta-análise, grounded theory…)  |
| **Formato do relatório** | Evidence Briefing ou similar (1 página)       | Artigo científico tradicional                          |
| **Protocolo**        | Obrigatório, mas flexível e documentado           | Obrigatório e rígido                                   |

> ✅ **Conclusão:** RRs e SRs são **complementares**, não concorrentes. SRs produzem conhecimento aprofundado; RRs transferem conhecimento estabelecido para a prática de forma ágil.

---

## 4. Quando NÃO usar uma Rapid Review

Evite conduzir uma Rapid Review nas seguintes situações:

- **Não há um problema prático definido:** Se a motivação for puramente acadêmica, uma revisão sistemática tradicional é mais apropriada.
- **Não há profissionais dispostos a colaborar:** A participação dos profissionais é condição essencial, não opcional.
- **A área de pesquisa não possui estudos primários suficientes:** Antes de iniciar o protocolo, verifique se há literatura disponível sobre o tema. Se não houver, a RR não será viável.
- **O contexto exige máxima rigorosidade:** Para decisões de alto risco ou políticas públicas críticas, uma SR completa é preferível.

---

## 5. Guia Passo a Passo

O processo de uma Rapid Review é dividido em **três fases**: Planejamento, Execução e Relato.

```
┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│ Planejamento │ ──► │   Execução   │ ──► │    Relato    │
└──────────────┘     └──────────────┘     └──────────────┘
```

---

### Fase 1 - Planejamento

#### Passo 1.1 - Identificar a demanda

A necessidade por uma RR pode surgir de três formas:

- Um **profissional ou gestor** busca um pesquisador para embasar uma decisão em evidências.
- Um **pesquisador** identifica que sua agenda de pesquisa se alinha com um problema que uma empresa enfrenta e propõe a RR.
- Um **pesquisador** prospecta problemas práticos entrevistando profissionais, sem um foco predeterminado, e escolhe um tema viável.

#### Passo 1.2 - Definir o problema

Conduza entrevistas ou grupos focais com os profissionais para entender o contexto e o problema real. Esse processo pode ser iterativo: às vezes o problema inicial não tem estudos disponíveis e é necessário ajustar o foco.

Perguntas úteis nessa fase:
- Qual é o maior desafio que vocês enfrentam hoje neste projeto?
- Que decisão precisa ser tomada e por quê ela está travada?
- Que informação ou estratégia ajudaria a resolver isso?

#### Passo 1.3 - Definir as perguntas de pesquisa

As perguntas devem ser formuladas **em colaboração com os profissionais** e devem levar a respostas que ajudem a resolver o problema deles. Evite perguntas puramente exploratórias ou voltadas a lacunas de pesquisa.

**Modelo recomendado de pergunta para RRs:**
> *"Quais são as estratégias para [resolver o problema X] em [contexto Y]?"*
> *"Qual é a efetividade dessas estratégias?"*

**Exemplo (RR sobre Motivação de Equipes):**
- Quais são as estratégias para melhorar a motivação de equipes de desenvolvimento de software?
- Qual é a efetividade dessas estratégias?

#### Passo 1.4 - Definir os papéis dos stakeholders

Determine o que será feito e por quem. Em geral:

| Papel | Responsabilidade típica |
|-------|------------------------|
| **Pesquisador** | Conduz todo o processo metodológico: busca, triagem, extração, síntese |
| **Profissional** | Valida cada etapa, garante a aderência ao contexto prático |

Qualquer nível de participação entre esses dois extremos é válido, desde que ambos estejam engajados.

#### Passo 1.5 - Criar o protocolo

Documente formalmente todas as decisões metodológicas antes de começar. Um protocolo de RR inclui:

- Perguntas de pesquisa
- Estratégia de busca (fontes, strings, filtros)
- Critérios de inclusão e exclusão
- Procedimento de triagem
- Avaliação de qualidade (ou justificativa para omissão)
- Procedimento de extração de dados
- Método de síntese
- Formato do relatório
- Papéis e responsabilidades dos stakeholders
- Limitações e ameaças à validade

> 📝 O protocolo pode ser ajustado durante o processo, mas **todas as mudanças devem ser documentadas e justificadas**.

---

### Fase 2 - Execução

#### Passo 2.1 - Estratégia de busca

Diferente de uma SR que usa múltiplas fontes, em uma RR você pode:

- Usar **uma única fonte de busca** (recomendado: Scopus ou Google Scholar)
- Limitar por **data de publicação** (ex: últimos 10 anos)
- Restringir por **idioma** (ex: apenas inglês e português)
- Filtrar por **área geográfica** ou **método de pesquisa** (ex: apenas estudos de caso)
- Complementar com **snowballing** (buscar nas referências dos artigos encontrados)

> ⚠️ Toda limitação na busca reduz a cobertura potencial. Registre essas decisões como ameaças à validade.

**Dica:** Construa a string de busca com os profissionais. Eles conhecem a terminologia do domínio.

#### Passo 2.2 - Triagem dos estudos

A triagem pode ser conduzida por **uma única pessoa** (diferente das SRs, que exigem dois revisores independentes). Recomenda-se dividir em três subetapas para agilizar:

1. **Triagem por título**: Elimine rapidamente o que está claramente fora do escopo.
2. **Triagem por resumo (abstract)**: Aplique os critérios de inclusão/exclusão.
3. **Leitura completa**: Confirme a inclusão dos estudos restantes.

Os critérios de inclusão/exclusão podem ser **mais restritivos** do que em SRs, pois o objetivo é encontrar estudos conduzidos em contextos semelhantes ao do profissional que motivou a RR.

**Exemplo de critérios de exclusão (RR sobre Motivação em empresa pequena com times co-localizados):**
- Estudos relacionados a grandes empresas
- Estudos sobre equipes distribuídas
- Estudos sobre desenvolvimento open source
- Estudos sobre crowdsourcing

#### Passo 2.3 - Avaliação de qualidade

Em RRs, esta etapa pode ser:

- **Omitida**: Se o tempo for muito curto, registre isso como limitação.
- **Simplificada**: Considere apenas estudos publicados em venues reconhecidos (conferências e periódicos com revisão por pares).
- **Realizada por uma pessoa**: Diferente das SRs, que exigem avaliação em pares.

Se a qualidade da evidência for crítica para a decisão, priorize a avaliação de qualidade e simplifique outra etapa.

#### Passo 2.4 - Extração de dados

Conduza a extração com **um único revisor** para reduzir tempo e esforço. Crie um formulário de extração padronizado com os campos relevantes para responder às suas perguntas de pesquisa.

Campos típicos de extração:
- Estratégia ou prática identificada
- Contexto do estudo (tamanho da empresa, tipo de projeto, etc.)
- Resultados reportados
- Limitações do estudo

Estudos com dados insuficientes devem ser excluídos. Os profissionais podem consultá-los diretamente se desejarem.

#### Passo 2.5 - Síntese das evidências

Use **síntese narrativa**, a abordagem mais comum e adequada para RRs. Agrupe as estratégias encontradas por categoria ou tema e descreva as evidências de forma clara e direta.

Inclua obrigatoriamente:
- **Conclusões**: O que as evidências dizem?
- **Recomendações**: O que você, como pesquisador, sugere ao profissional, dadas as evidências?
- **Implicações**: Como isso se aplica ao contexto específico do profissional?

> 💬 Em uma das RRs conduzidas pelos autores, um profissional deu o seguinte feedback: *"talvez esteja faltando uma conclusão, os comentários do pesquisador"*. Não deixe essa parte de fora.

---

### Fase 3 - Relato

#### Passo 3.1 - Produzir o Evidence Briefing

O **Evidence Briefing** é o formato recomendado para comunicar os resultados de uma RR a profissionais. Trata-se de um **documento de uma página**, visualmente organizado, com as principais descobertas da revisão.

#### Passo 3.2 - Realizar o workshop de apresentação

Apresente os resultados aos profissionais em um workshop. Esse momento serve para:

- Esclarecer dúvidas sobre as descobertas
- Coletar feedback sobre a utilidade da RR
- Discutir como as estratégias encontradas podem ser aplicadas no contexto deles

#### Passo 3.3 - Coletar feedback e fazer follow-up

Após o workshop, entreviste os profissionais para avaliar:
- A clareza das descobertas
- A aplicabilidade ao problema
- A confiança nas evidências apresentadas

Se possível, faça um **follow-up após 1 a 3 meses** para verificar se alguma das estratégias foi efetivamente adotada.

#### Passo 3.4 - Disseminação (opcional)

Se não houver restrições de confidencialidade, considere publicar os resultados e a experiência em um **artigo científico**, relatando o protocolo, os resultados e as percepções dos profissionais

---

## 6. Evidence Briefing - Como Estruturar o Relatório

Um Evidence Briefing é composto por **6 partes**:

```
┌──────────────────────────────────────────────────────────────────┐
│  [6] Logos das instituições envolvidas           [1] TÍTULO      │
├──────────────────────────────────────────────────────────────────┤
│  [2] Resumo (2-3 linhas)                                         │
├──────────────────────────────────┬───────────────────────────────┤
│                                  │  [4] Caixa lateral:           │
│  [3] FINDINGS (Descobertas)      │  - Público-alvo               │
│                                  │  - O que está incluído        │
│  • Descoberta 1                  │  - O que NÃO está incluído    │
│  • Descoberta 2                  │  - O que é uma RR?            │
│  • Descoberta 3                  │                               │
│    ...                           │                               │
│                                  │                               │
├──────────────────────────────────┴───────────────────────────────┤
│  [5] Link para material complementar (protocolo + referências)   │
└──────────────────────────────────────────────────────────────────┘
```

**Diretrizes para cada parte:**

| Parte | Orientação |
|-------|-----------|
| **[1] Título** | Objetivo e direto (máximo 2 linhas) |
| **[2] Resumo** | *"Este briefing reporta evidências científicas sobre [OBJETIVO]."* (máximo 3-4 linhas) |
| **[3] Findings** | Uma descoberta por parágrafo. Use bullets, gráficos e tabelas quando ajudarem. Apenas resultados |
| **[4] Caixa lateral** | Público-alvo, o que está e o que não está coberto, breve explicação do que é uma RR |
| **[5] Material complementar** | Link para o protocolo completo e lista de referências dos estudos primários incluídos |
| **[6] Logos** | Instituições acadêmicas e empresas envolvidas, no topo do documento |

> 📎 Templates e exemplos de Evidence Briefings estão disponíveis em: http://cin.ufpe.br/eseg/briefings

---

## 7. Referências

- CARTAXO, B.; PINTO, G.; SOARES, S. **Rapid Reviews in Software Engineering.** In: FELDERER, M.; TRAVASSOS, G. (eds) Contemporary Empirical Methods in Software Engineering. Springer, Cham, 2020. arXiv:2003.10006. https://doi.org/10.1007/978-3-030-32489-6_13
- PENA, C.; CARTAXO, B.; STEINMACHER, I.; BADAMPUDI, D.; DA SILVA, D.; FERREIRA, W.; ALMEIDA, A.; KAMEI, F.; SOARES, S. **Comparing the Efficacy of Rapid Review With a Systematic Review in the Software Engineering Field.** Journal of Software: Evolution and Process, v. 37, e2748, 2025. https://doi.org/10.1002/smr.2748

---