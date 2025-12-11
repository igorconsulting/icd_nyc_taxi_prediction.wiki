# **NYC Taxi Demand Predictor — Home**

Bem-vindo à Wiki do projeto **NYC Taxi Demand Predictor**, desenvolvido como parte da disciplina **INF2102 — Projeto Final de Programação**, do Departamento de Informática da PUC-Rio.
O projeto integra fundamentos de Engenharia de Software, Arquitetura de Sistemas, Documentação Técnica e Aprendizado de Máquina em um sistema modular e reproduzível para previsão de demanda de táxis na cidade de Nova Iorque.

Esta Wiki organiza a documentação do projeto segundo o modelo orientado pela professora **Clarisse de Souza**, incluindo visão de projeto, cenários de uso, documentação técnica detalhada e manual do usuário.

---

# **Descrição Geral do Projeto**

O *NYC Taxi Demand Predictor* é um sistema completo que implementa:

* um pipeline de coleta, preparação e engenharia de atributos para séries temporais;
* integração com *feature stores* (Hopsworks);
* treinamento automatizado de modelos de previsão;
* um pipeline de inferência baseado em janelas deslizantes;
* um painel interativo para visualização de resultados e histórico preditivo.

O sistema foi concebido para apoiar **pesquisadores e profissionais de ciência de dados** interessados em previsão de demanda, análise de séries temporais e arquiteturas modernas de MLOps.
A modularidade e a documentação detalhada permitem sua reutilização em pesquisas e experimentos futuros.

---

# **Estrutura da Documentação**

A Wiki está organizada em seções complementares, que devem ser lidas em qualquer ordem, conforme o interesse do leitor:

## **1. Descrição do Projeto**

Apresenta objetivos, função principal do software, escopo, usuários previstos e ressalvas importantes.

→ *link:* `Descrição do Projeto`

---

## **2. Visão de Projeto (Cenários)**

Inclui cenários positivos e negativos elaborados segundo o modelo de John Carroll (1999), permitindo entender:

* a intenção do criador do software,
* a experiência esperada do usuário,
* limitações conhecidas,
* diretrizes de evolução e manutenção.

→ *link:* `Visão de Projeto`

---

## **3. Documentação Técnica do Sistema**

Conjunto de páginas destinadas a pesquisadores e programadores que desejem:

* compreender o modelo arquitetural,
* reutilizar módulos do projeto,
* estender funcionalidades existentes.

Inclui:

* requisitos funcionais e não funcionais,
* modelos de dados e semântica,
* arquitetura e módulos,
* descrição funcional do sistema,
* detalhes sobre o código e estilo adotado.

→ *link:* `Documentação Técnica`

---

## **4. Manual do Usuário**

Explica, em linguagem clara e orientada a tarefas:

* como instalar e configurar o sistema,
* como executar pipelines de features, treinamento e inferência,
* como usar o painel interativo,
* como interpretar exceções e limitações previstas.

Cada tarefa é estruturada como:

```
Guia de instruções
Exceções previstas e procedimentos associados
```

→ *link:* `Manual do Usuário`

---

## **5. Créditos e Informações Institucionais**

Informações sobre o autor, orientador, contexto acadêmico e referências utilizadas.

→ *link:* `Créditos`

---

# **Navegação Recomendada**

Se você está conhecendo o projeto pela primeira vez:

1. Leia a **Descrição do Projeto**.
2. Estude os **Cenários da Visão de Projeto**.
3. Visite a seção de **Documentação Técnica** se deseja compreender a implementação.
4. Consulte o **Manual do Usuário** para executar o sistema.

---

# **Objetivo da Wiki**

Esta Wiki existe para permitir:

* que usuários entendam o propósito e o funcionamento do sistema;
* que colaboradores futuros compreendam as intenções por trás das decisões de design;
* que pesquisadores reutilizem o sistema em outros contextos;
* que avaliadores examinem a qualidade do projeto conforme os critérios da disciplina.
