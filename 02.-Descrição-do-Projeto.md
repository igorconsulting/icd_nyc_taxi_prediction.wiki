# Descrição do Projeto

## Nome do Projeto
**NYC Taxi Demand Predictor**

---

## Breve Descrição

O *NYC Taxi Demand Predictor* é um sistema modular para previsão horária da demanda de táxis na cidade de Nova Iorque.  
Ele implementa uma cadeia completa de processamento, incluindo:

- ingestão e limpeza de dados históricos;
- engenharia de atributos orientada a séries temporais;
- integração com uma feature store (Hopsworks);
- treinamento automatizado de modelos;
- inferência contínua baseada em janelas deslizantes;
- painel interativo para visualização das previsões.

O sistema foi desenvolvido como parte do Projeto Final de Programação (INF2102/PUC-Rio) e também integra atividades de pesquisa no doutorado do autor.

---

## Função Principal do Programa

Oferecer um pipeline completo e reproduzível para **previsão horária da demanda de táxis**, suportando análises operacionais, estudos acadêmicos e investigações sobre mobilidade urbana.

---

## Funções Específicas

- Geração de atributos derivados do histórico temporal.
- Backfill automático do *feature store*.
- Treinamento e avaliação de modelos preditivos.
- Registro de previsões em um *feature view*.
- Execução de pipelines automatizados (features, treinamento, inferência).
- Visualização gráfica interativa via Streamlit.

---

## Usuários-Alvo

O software foi concebido principalmente para:

- **Pesquisadores e doutorandos** que estudam previsão de séries temporais.
- **Profissionais de ciência de dados e MLOps** que desejam pipelines reprodutíveis.
- **Estudantes avançados** que buscam um exemplo realista de arquitetura profissional.
- **Analistas de mobilidade urbana** interessados em modelar demanda de transporte.

---

## Natureza do Programa

O projeto é uma **prova de conceito avançada**, construída com rigor técnico e modularidade suficiente para ser reutilizada por terceiros.  
Sua estrutura foi pensada para permitir evolução contínua e extensões futuras.

---

## Ressalvas

- O sistema utiliza o **NYC Taxi Dataset**, cujo formato deve ser preservado para correta execução.
- O uso de **Hopsworks** requer criação de conta e configuração prévia de chaves API.
- Previsões dependem diretamente da qualidade da série temporal fornecida.
- Em ambientes com pouca memória, o processamento de grandes períodos pode demandar otimizações adicionais.
