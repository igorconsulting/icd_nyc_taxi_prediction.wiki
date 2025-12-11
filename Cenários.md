# Visão de Projeto

Esta seção apresenta cenários positivos e negativos elaborados segundo o modelo de John Carroll (1999), que ajudam a esclarecer:

- a intenção do criador do software,
- o tipo de experiência esperada pelo usuário,
- limitações previstas,
- diretrizes implícitas para evolução do sistema.

Os cenários funcionam como uma bússola para orientar interpretação, uso e manutenção futura do programa.

---

# Cenário Positivo 1 — Uso Operacional para Análise de Mobilidade

Marina é pesquisadora de mobilidade urbana e está investigando como fatores climáticos influenciam a demanda por táxis.  
Ela abre o painel do *NYC Taxi Demand Predictor*, seleciona um período recente e visualiza as curvas de valores reais e previstos.  
Consegue alternar rapidamente entre regiões da cidade e identificar padrões comportamentais.  

Em seguida, exporta um trecho da série e utiliza como insumo para outro estudo correlacional.  
Todas as ações ocorrem de forma fluida, sem falhas, permitindo que Marina foque exclusivamente na pesquisa.

**Propriedades evocadas:**

- visualização intuitiva,
- previsões consistentes,
- facilidade de exploração interativa,
- compatibilidade com fluxos de análise externos.

---

# Cenário Positivo 2 — Ciclo Completo de Treinamento e Avaliação

Roberto, cientista de dados, deseja treinar uma nova versão do modelo com configurações alternativas.  
Ele executa, em sequência:

1. `make backfill`  
2. `make features`  
3. `make training`

O sistema realiza o processamento histórico, gera os atributos necessários, treina o modelo e registra métricas.  
Roberto acessa o *feature store* e verifica que todas as tabelas e *feature views* foram atualizadas corretamente.  
Ao final, compara resultados com execuções anteriores, sem retrabalho.

**Propriedades evocadas:**

- modularidade dos pipelines,
- rastreabilidade,
- robustez das execuções,
- suporte a experimentação contínua.

---

# Cenário Negativo 1 — Limitação Prevista do Dataset

Laura tenta utilizar o sistema com um dataset diferente do NYC Taxi Dataset, contendo colunas inconsistentes.  
Ao iniciar o *backfill*, o programa exibe um erro claro informando quais campos obrigatórios não foram encontrados.  

Ela percebe que os dados estão fora do padrão previsto e entende que precisa reformatá-los.  
O sistema não falha silenciosamente: a mensagem é explícita e instrutiva.

**Limitação exposta:**

- o sistema depende de um schema específico, e dados externos devem ser adaptados.

---

# Cenário Negativo 2 — Dependência de Credenciais Externas

Felipe tenta rodar a inferência pela primeira vez sem preencher o arquivo `.env`.  
O programa interrompe o pipeline e informa que as credenciais do Hopsworks estão ausentes.  

Ele entende imediatamente a origem do problema porque o erro descreve a ação necessária: criar um projeto no Hopsworks e registrar as chaves.  
Após configurar, tudo funciona como esperado.

**Limitação exposta:**

- o sistema depende de serviços externos e exige configuração mínima antes do uso.

---

# Observação Final

Esses cenários expressam:

- **a intenção do criador**, ao mostrar como o software deve ser usado;  
- **a interpretação esperada do usuário**, ao demonstrar o fluxo de interação;  
- **limitações conhecidas**, que não constituem erro de projeto, mas parte de seu escopo;  
- **orientações para evolução**, já que evidenciam pontos onde extensões futuras podem ocorrer.

Eles formam a base conceitual para a documentação técnica e o manual de uso do sistema.
