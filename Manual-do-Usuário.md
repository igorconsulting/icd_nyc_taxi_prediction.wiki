# Manual do Usuário

Este manual orienta o uso do sistema *NYC Taxi Demand Predictor* para diferentes perfis de usuários, incluindo pesquisadores, estudantes de pós-graduação, analistas de mobilidade urbana e programadores interessados em executar, avaliar ou expandir o sistema.

A estrutura segue o modelo sugerido pela disciplina INF2102:

1. **Guia de Instruções**  
2. **Exceções ou potenciais problemas**  
3. **Alternativas de execução quando aplicável**

---

# Tarefa A — Instalação do Sistema

## Guia de Instruções

1. Instale o Python 3.9 (versão suportada pelo sistema).
2. Instale o gerenciador de ambiente e dependências **uv**:
   ```bash
   curl -LsSf https://astral.sh/uv/install.sh | sh
````

3. Clone o repositório:

   ```bash
   git clone https://github.com/<usuario>/nyc_taxi_prediction
   cd nyc_taxi_prediction
   ```
4. Sincronize as dependências:

   ```bash
   uv sync
   ```
5. Crie o arquivo `.env`:

   ```bash
   cp .env.sample .env
   ```
6. Preencha os campos obrigatórios:

   * `HOPSWORKS_PROJECT_NAME`
   * `HOPSWORKS_API_KEY`
   * opcionalmente: `COMET_ML_*`, caso deseje registro de experimentos.

---

## Exceções ou Potenciais Problemas

* **Erro:** “Failed to authenticate with Hopsworks”.
  **Causa:** credenciais ausentes ou incorretas.
  **Solução:** verifique o `.env`.

* **Erro:** “uv sync failed due to incompatible Python version”.
  **Causa:** Python diferente de 3.9.
  **Solução:** instale a versão suportada explicitamente.

* **Erro ao rodar pipelines:** pacotes ausentes.
  **Solução:** executar novamente `uv sync`.

---

# Tarefa B — Backfill do Feature Store

A tarefa de *backfill* preenche o *feature store* com dados históricos.

## Guia de Instruções

1. Execute:

   ```bash
   make backfill
   ```
2. Aguarde o processamento completo.
3. Verifique no painel Hopsworks se o Feature Group foi populado corretamente.

---

## Exceções ou Potenciais Problemas

* **Erro:** “Missing required column”.
  **Causa:** dataset fora do padrão esperado.
  **Solução:** garantir aderência ao schema documentado.

* **Erro:** “Network error during Hopsworks write”.
  **Causa:** instabilidade da conexão.
  **Solução:** reexecutar o comando.

---

# Tarefa C — Gerar Features Recentes

## Guia de Instruções

1. Execute:

   ```bash
   make features
   ```
2. O sistema filtrará e processará os dados das últimas horas.
3. As features novas serão salvas automaticamente no Feature Store.

---

## Exceções ou Potenciais Problemas

* **Erro:** timestamps fora de ordem.
  **Causa:** dataset corrompido.
  **Solução:** revisar fonte de dados.

* **Erro:** feature group não encontrado.
  **Causa:** backfill não executado previamente.
  **Solução:** rodar `make backfill`.

---

# Tarefa D — Treinamento do Modelo

## Guia de Instruções

1. Execute:

   ```bash
   make training
   ```

2. O sistema:

   * carrega features do Feature Store,
   * divide em treino/validação,
   * treina o modelo,
   * registra métricas,
   * salva o artefato final.

3. Caso Comet ML esteja configurado, o experimento será logado automaticamente.

---

## Exceções ou Potenciais Problemas

* **Erro:** “Insufficient samples for training”.
  **Causa:** feature store incompleto.
  **Solução:** executar novamente `make backfill` e `make features`.

* **Erro:** sobrecarga computacional.
  **Solução:** limitar tamanho da janela temporal ou rodar em máquina com mais memória.

---

# Tarefa E — Gerar Previsões

## Guia de Instruções

1. Execute:

   ```bash
   make inference
   ```
2. O sistema:

   * carrega histórico recente,
   * gera previsões horárias,
   * registra resultados em um Feature Group separado,
   * opcionalmente exibe logs detalhados.

---

## Exceções ou Potenciais Problemas

* **Erro:** “Not enough history to generate predictions”.
  **Causa:** janela temporal não preenchida.
  **Solução:** rodar `make features`.

* **Erro:** “Model not found”.
  **Causa:** treinamento ainda não foi executado.
  **Solução:** executar `make training`.

---

# Tarefa F — Utilizar o Painel Interativo

## Guia de Instruções

1. Execute:

   ```bash
   uv run streamlit run src/frontend.py
   ```

2. Na interface:

   * selecione um local da cidade,
   * escolha o período desejado,
   * visualize curvas de valores reais e previstos.

3. Exporte visualizações, se necessário.

---

## Exceções ou Potenciais Problemas

* **Erro:** “Port already in use”.
  **Solução:** rodar com outra porta:

  ```bash
  streamlit run src/frontend.py --server.port 8502
  ```

---

# Comentário Final

O manual cobre todas as tarefas esperadas para usuários técnicos e não técnicos. Em caso de evolução do sistema, recomenda-se registrar novas tarefas nesta mesma estrutura, mantendo consistência com a visão de projeto definida nos cenários.
