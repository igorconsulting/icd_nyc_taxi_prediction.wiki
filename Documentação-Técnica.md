# Documentação Técnica do Sistema

Esta seção destina-se a pesquisadores, estudantes avançados e programadores que desejem compreender, reutilizar ou evoluir o *NYC Taxi Demand Predictor*.  
Inclui requisitos, arquitetura, modelo de dados, descrição funcional dos módulos e diretrizes gerais sobre o código.

---

# 1. Requisitos Funcionais e Não-Funcionais

## 1.1 Requisitos Funcionais

O sistema deve:

1. **Ingerir e limpar dados históricos** do NYC Taxi Dataset.
2. **Gerar atributos derivados** a partir de janelas temporais.
3. **Registrar dados processados** em uma *feature store* (Hopsworks).
4. **Treinar modelos preditivos** com configuração modular.
5. **Executar inferência continua**, produzindo previsões horárias.
6. **Registrar previsões** em uma *feature view* distinta.
7. **Oferecer interface de visualização** para inspeção de séries históricas e previstas.

---

## 1.2 Requisitos Não-Funcionais

O sistema deve:

- ser **modular**, seguindo o princípio da responsabilidade única (SRP);
- ser **reprodutível**, utilizando `uv` para gerenciamento de dependências;
- ser **confiável**, com mensagens de erro claras e consistentes;
- permitir **evolução incremental** sem quebra de compatibilidade;
- apresentar **documentação completa**, incluindo cenários, visão de projeto e manual;
- manter **logs adequados**, possibilitando auditoria e depuração.

---

# 2. Arquitetura Geral do Sistema

A arquitetura é composta por camadas funcionais bem definidas.  
A seguir, um resumo das principais responsabilidades:

```

src/
├── data.py                 # Leitura e limpeza dos dados
├── data_split.py           # Divisão temporal entre treino/validação
├── feature_store_api.py    # Abstrações para comunicação com Hopsworks
├── model.py                # Construção, treinamento e avaliação do modelo
├── inference.py            # Lógica de previsão
├── frontend.py             # Interface Streamlit
├── config.py               # Configurações centrais e metadados
├── logger.py               # Configuração de logs
└── paths.py                # Gerenciamento de caminhos internos

```

O diretório `scripts/` contém **pipelines executáveis**:

```

scripts/
├── feature_pipeline.py
├── training_pipeline.py
├── inference_pipeline.py
├── backfill_feature_group.py
└── backfill_inference.py

```

Esses scripts coordenam a execução dos módulos internos de forma automatizada.

---

# 3. Modelo dos Dados e Semântica

O sistema utiliza dados históricos de corridas de táxi.  
O schema mínimo esperado inclui:

- **pickup_ts**: timestamp da corrida  
- **pickup_location_id**: região da cidade  
- **rides**: contagem de viagens naquele horário  
- **atributos derivados**: defasagens, médias móveis, janelas temporais  

## Semântica

- Cada linha representa um instante temporal único.  
- A série deve ser **ordenada cronologicamente** antes de qualquer operação.  
- O modelo utiliza **janelas deslizantes de histórico** para gerar previsões futuras.  
- A granularidade temporal deve ser de **1 hora**.

---

# 4. Descrição Funcional dos Módulos

## `data.py`
Responsável por carregar o dataset original, realizar limpeza, garantir ordenação temporal e preparar colunas essenciais.

## `data_split.py`
Divide os dados em treino/validação com critério temporal, evitando fuga de informação (*data leakage*).

## `feature_store_api.py`
Define classes e funções para:

- criar *feature groups*,  
- registrar *feature views*,  
- armazenar e recuperar dados no Hopsworks.

## `model.py`
Constrói o pipeline do modelo, incluindo:

- seleção de atributos,  
- padronização numérica,  
- regressão,  
- avaliação por métricas como MAE.

## `inference.py`
Recebe o histórico recente e produz previsões futuras.  
Também registra previsões no Hopsworks quando necessário.

## `frontend.py`
Painel Streamlit para exploração interativa das séries históricas e das previsões.

## `config.py`
Centraliza metadados essenciais do projeto:

- nomes de feature groups,  
- versões,  
- número de janelas históricas (`N_FEATURES`),  
- limites de erro permitidos.

---

# 5. Sobre o Código

- Escrito em **Python 3.9**.  
- Dependências gerenciadas via **uv**.  
- Estruturado segundo práticas de **arquitetura limpa**.  
- Comentários em inglês, com foco na clareza e na orientação ao desenvolvedor.  
- Mensagens de erro descritivas para facilitar depuração.  
- Modularidade que permite facilmente substituir o modelo, o pré-processamento ou a fonte de dados.

---

# 6. Diretrizes para Evolução

Programadores interessados em evoluir o sistema devem observar:

- a arquitetura modular permite substituição do modelo sem afetar scripts externos;  
- novas features de série temporal podem ser adicionadas diretamente no pipeline de modelagem;  
- dashboards adicionais podem ser incorporados ao diretório `src/`;  
- para executar experimentos customizados, recomenda-se criar novos scripts dentro de `scripts/`.

---

Esta documentação fornece base suficiente para entendimento, reuso e modificação do sistema por terceiros.
