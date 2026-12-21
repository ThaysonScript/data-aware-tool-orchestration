# Data-Aware Tool Orchestration

Sistema de orquestração inteligente de ferramentas para agentes de IA, desenvolvido para executar tarefas de recomendação colaborativa em grandes conjuntos de dados com eficiência, controle de custos e adaptação à complexidade das operações.

## Sobre o projeto

O **Data-Aware Tool Orchestration** é um projeto que explora uma arquitetura na qual agentes de inteligência artificial utilizam ferramentas especializadas para resolver tarefas complexas de processamento e análise de dados.

A proposta é permitir que o agente selecione diferentes estratégias de execução conforme a natureza da tarefa, o volume de dados envolvido e o custo computacional das operações.

Em vez de depender exclusivamente de chamadas individuais a pequenas ferramentas ou de operações completamente abstraídas, o sistema disponibiliza diferentes níveis de granularidade, permitindo que o agente escolha como executar cada tarefa.

O projeto utiliza o conjunto de dados **Netflix Prize** como cenário de aplicação, explorando técnicas de filtragem colaborativa e recomendação de filmes.

## Objetivos

- Desenvolver um agente de IA baseado no paradigma ReAct.
- Implementar uma arquitetura de ferramentas com diferentes níveis de granularidade.
- Permitir a seleção de estratégias de execução conforme as características das tarefas.
- Integrar agentes de linguagem a um motor especializado de processamento de dados.
- Reduzir operações redundantes e transferências desnecessárias de informações.
- Monitorar o desempenho, o consumo de recursos e a eficiência das operações.
- Construir uma arquitetura extensível para futuras aplicações com agentes e ferramentas especializadas.

## Funcionalidades

O sistema contempla quatro operações principais de recomendação:

### 1. Busca de filmes semelhantes

Identifica filmes com padrões de avaliação semelhantes a um filme informado pelo usuário.

### 2. Busca de usuários semelhantes

Identifica usuários com preferências cinematográficas semelhantes às de um usuário de referência.

### 3. Recomendação para grupos

Gera recomendações considerando as preferências de múltiplos usuários, buscando equilibrar os interesses individuais e coletivos.

### 4. Predição de filmes indesejados

Identifica filmes que possuem maior probabilidade de receber avaliações negativas de determinado usuário.

## Arquitetura

A arquitetura separa a interpretação e o planejamento realizados pelo agente da execução das operações sobre os dados.

```mermaid
flowchart TD
    A[Solicitação do usuário] --> B[Agente ReAct]
    B --> C[Análise da tarefa]
    C --> D[Orquestrador de ferramentas]
    D --> E{Estratégia de execução}

    E --> F[Ferramentas atômicas]
    E --> G[Ferramentas compostas]
    E --> H[Ferramentas especializadas]

    F --> I[Motor de dados]
    G --> I
    H --> I

    I --> J[Processamento e análise]
    J --> K[Resultado estruturado]
    K --> B
    B --> L[Resposta ao usuário]

    D --> M[Monitoramento e métricas]
    I --> M
    B --> M
```

### Componentes principais

| Componente | Responsabilidade |
|---|---|
| Agente ReAct | Interpretação das solicitações, planejamento e utilização de ferramentas. |
| Orquestrador | Seleção da estratégia de execução e gerenciamento das ferramentas disponíveis. |
| Motor de dados | Processamento das operações de recomendação e consultas ao conjunto de dados. |
| Ferramentas | Interface de comunicação entre o agente e as operações do sistema. |
| Monitoramento | Registro das chamadas, resultados, tempo de execução e consumo de recursos. |

## Níveis de granularidade das ferramentas

O sistema disponibiliza diferentes níveis de abstração para a execução das operações.

### Ferramentas atômicas

Representam operações pequenas e específicas, permitindo que o agente construa uma sequência de execução.

Exemplos:

- `get_user_likes`
- `get_movie_ratings`
- `get_common_users`
- `calculate_jaccard`
- `rank_candidates`

### Ferramentas compostas

Agrupam operações relacionadas, reduzindo a necessidade de múltiplas chamadas individuais.

Exemplos:

- `get_candidate_movies`
- `calculate_movie_similarities`
- `calculate_group_scores`

### Ferramentas especializadas

Representam operações completas do domínio, abstraindo etapas internas de processamento.

Exemplos:

- `find_similar_movies`
- `find_similar_users`
- `recommend_group`
- `predict_dislikes`

A disponibilidade desses diferentes níveis permite explorar estratégias distintas de utilização das ferramentas pelo agente.

## Orquestração sensível aos dados

Um dos principais elementos do projeto é a utilização de informações sobre os dados e as operações para orientar a seleção das ferramentas.

Entre as características consideradas estão:

- Tipo de tarefa solicitada.
- Volume de dados envolvido.
- Quantidade estimada de registros candidatos.
- Complexidade da operação.
- Tamanho esperado dos resultados.
- Tempo estimado de execução.
- Consumo de memória.
- Volume de dados transferido.
- Disponibilidade de resultados em cache.
- Capacidade de processamento do modelo utilizado.

Essas informações permitem que o sistema considere não apenas qual ferramenta executar, mas também qual estratégia tende a ser mais adequada para determinada situação.

## Conjunto de dados

O projeto utiliza o **Netflix Prize Dataset**, um conjunto de dados histórico de avaliações de filmes.

Características aproximadas:

| Informação | Quantidade |
|---|---:|
| Avaliações | 100 milhões |
| Usuários | 480 mil |
| Filmes | 17.770 |

O processamento dos dados é realizado por componentes especializados, evitando que grandes volumes de registros sejam enviados diretamente ao modelo de linguagem.

O agente recebe resultados estruturados e resumidos, mantendo o contexto da interação focado no planejamento e na tomada de decisões.

## Tecnologias

As tecnologias previstas para o desenvolvimento incluem:

| Tecnologia | Aplicação |
|---|---|
| Python | Linguagem principal do projeto. |
| AgentScope | Construção e execução do agente. |
| DuckDB | Consultas e processamento de dados. |
| Parquet | Armazenamento eficiente dos dados. |
| NumPy | Operações numéricas. |
| SciPy | Processamento de matrizes esparsas. |
| Pydantic | Validação e estruturação de dados. |
| Pytest | Testes automatizados. |
| Matplotlib | Visualização de resultados e métricas. |

## Estrutura do projeto

```text
data-aware-tool-orchestration/
├── data/
│   ├── raw/
│   ├── processed/
│   └── README.md
│
├── docs/
│   └── architecture.md
│
├── experiments/
│   ├── configurations/
│   ├── results/
│   └── analysis/
│
├── src/
│   ├── agent/
│   │   ├── react_agent.py
│   │   └── prompts.py
│   │
│   ├── orchestrator/
│   │   ├── selector.py
│   │   ├── cost_estimator.py
│   │   └── strategies.py
│   │
│   ├── tools/
│   │   ├── atomic/
│   │   ├── composite/
│   │   └── specialized/
│   │
│   ├── data_engine/
│   │   ├── loader.py
│   │   ├── queries.py
│   │   └── storage.py
│   │
│   ├── recommendation/
│   │   ├── movies.py
│   │   ├── users.py
│   │   ├── groups.py
│   │   └── dislikes.py
│   │
│   ├── monitoring/
│   │   ├── logger.py
│   │   └── metrics.py
│   │
│   └── main.py
│
├── tests/
│
├── .env.example
├── .gitignore
├── LICENSE
├── pyproject.toml
└── README.md
```

*Estrutura inicial sugerida, sujeita a alterações durante o desenvolvimento.*

## Instalação

### Pré-requisitos

- Python 3.11 ou superior.
- Git.
- Acesso a um modelo de linguagem compatível com a integração utilizada pelo AgentScope.

### Clonar o repositório

```bash
git clone https://github.com/SEU_USUARIO/data-aware-tool-orchestration.git

cd data-aware-tool-orchestration
```

### Criar ambiente virtual

```bash
python -m venv .venv

source .venv/bin/activate
```

### Instalar dependências

```bash
pip install -e ".[dev]"
```

### Configurar variáveis de ambiente

Crie um arquivo `.env` a partir do exemplo:

```bash
cp .env.example .env
```

Configure as credenciais e os parâmetros necessários para a integração com o modelo de linguagem.

## Execução

A execução do sistema será realizada pelo ponto de entrada principal:

```bash
python -m src.main
```

*Os comandos e parâmetros definitivos serão disponibilizados conforme a implementação dos componentes.*

## Monitoramento

O sistema prevê o registro de informações relacionadas à execução das tarefas, incluindo:

- Ferramentas selecionadas.
- Parâmetros utilizados.
- Resultados retornados.
- Quantidade de chamadas realizadas.
- Tempo de execução.
- Consumo de memória.
- Volume de dados processado.
- Tokens utilizados pelo modelo.
- Custos estimados e observados.

Essas informações permitem acompanhar o comportamento do agente e compreender o desempenho das diferentes estratégias de execução.

## Desenvolvimento

O projeto está em desenvolvimento e sua implementação será organizada em etapas:

1. Preparação e processamento do conjunto de dados.
2. Implementação do motor de dados.
3. Desenvolvimento dos algoritmos de recomendação.
4. Implementação das ferramentas atômicas, compostas e especializadas.
5. Integração com o AgentScope.
6. Desenvolvimento do orquestrador.
7. Implementação do monitoramento.
8. Integração e validação das funcionalidades.

## Referências e trabalhos relacionados

Os trabalhos abaixo abordam conceitos relacionados à arquitetura do projeto, incluindo agentes de IA, orquestração de ferramentas, granularidade de interfaces, sistemas de recomendação e processamento de dados em larga escala.

### Orquestração e granularidade de ferramentas

1. **[CIPO: Counterfactual Imagination Policy Optimization for Adaptive Tool Granularity Selection (2026)](https://arxiv.org/abs/2610.04991)**  
   Investiga a seleção adaptativa entre ferramentas atômicas e habilidades compostas, utilizando otimização de políticas e avaliações contrafactuais.

2. **[MCP-GRANITE Benchmark: GRANularity Interface TEsting for MCP-Based LLM Agents (2026)](https://arxiv.org/abs/2609.24161)**  
   Apresenta um benchmark para avaliar diferentes níveis de granularidade de ferramentas em agentes baseados em Model Context Protocol (MCP).

3. **[TRAJECT-Bench: A Trajectory-Aware Benchmark for Evaluating Agentic Tool Use (2026)](https://openreview.net/forum?id=TZWnWvsQ0X)**  
   Propõe uma avaliação de trajetórias de agentes, considerando seleção de ferramentas, parametrização e sequência de execução.

### Agentes de IA e sistemas de recomendação

4. **[RecToolBench: Benchmarking Recommendation-Specific Tool Orchestration under Fuzzy User Intent (2026)](https://aclanthology.org/2026.findings-emnlp.1132/)**  
   Apresenta um benchmark para avaliar agentes de recomendação que utilizam ferramentas em tarefas com diferentes níveis de complexidade e intenção do usuário.

5. **[Multi-Agent Collaborative Filtering: Orchestrating Users and Items for Agentic Recommendations (2026)](https://doi.org/10.1145/3774904.3792931)**  
   Explora uma arquitetura multiagente para recomendação colaborativa, utilizando agentes associados a usuários e itens para melhorar as recomendações.

### Agentes de dados e processamento em larga escala

6. **[Both Ends Count! Just How Good are LLM Agents at "Text-to-Big SQL"? (2026)](https://arxiv.org/abs/2602.21480)**  
   Investiga o desempenho de agentes de linguagem em consultas sobre grandes volumes de dados, considerando eficiência, latência e custos de execução.

7. **[Can AI Agents Answer Your Data Questions? A Benchmark for Data Agents (2026)](https://aclanthology.org/2026.emnlp-main.1872/)**  
   Apresenta um benchmark para avaliar agentes capazes de responder perguntas utilizando múltiplas fontes de dados e sistemas de gerenciamento de bancos de dados.

8. **[DABstep: Data Agent Benchmark for Multi-step Reasoning (2025)](https://arxiv.org/abs/2506.23719)**  
   Apresenta um benchmark de tarefas de análise de dados que exigem raciocínio em múltiplas etapas, processamento computacional e interpretação de informações.

---

*Esta lista reúne trabalhos relacionados aos conceitos e tecnologias explorados no projeto.*

## Licença

Este projeto está licenciado sob a licença MIT. Consulte o arquivo [LICENSE](LICENSE) para mais informações.

## Autores

| [<img src="https://github.com/ThaysonScript.png" width="100px"/>](https://github.com/ThaysonScript) | 
|:---:|
| **[ThaysonScript](https://github.com/ThaysonScript)** |

| [<img src="https://github.com/TheSerian.png" width="100px"/>](https://github.com/TheSerian) |
|:---:|
| **[TheSerian](https://github.com/TheSerian)** |
