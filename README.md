# 🏅 Quadro de Medalhas Olímpicas

## 📊 Descrição do Projeto

Este projeto apresenta um **dashboard de análise do quadro de medalhas
olímpicas**, consolidando os resultados por país a partir de datasets
históricos dos **Jogos Olímpicos de Verão e de Inverno**.

O objetivo é processar os dados e produzir visualizações que permitam
analisar a distribuição de medalhas entre os países ao longo das edições
dos jogos.

O dashboard foi desenvolvido utilizando **Power BI**.

![Dashboard do Quadro de Medalhas](dashboard.png)
------------------------------------------------------------------------

## 🎯 Objetivo

O projeto tem como objetivo:

-   Consolidar o **total de medalhas por país**
-   Separar os resultados entre:
    -   Jogos Olímpicos de **Verão**
    -   Jogos Olímpicos de **Inverno**
    -   **Total Geral**
-   Criar visualizações que destaquem os países com maior número de
    medalhas.

------------------------------------------------------------------------

## 📁 Estrutura da Análise

### 1. Medalhas -- Jogos de Verão

Tabela com a consolidação do total de medalhas por país apenas para as
edições dos Jogos Olímpicos de Verão.

### 2. Medalhas -- Jogos de Inverno

Tabela com a consolidação do total de medalhas por país apenas para as
edições dos Jogos Olímpicos de Inverno.

### 3. Medalhas -- Total Geral

Tabela com o total de medalhas considerando **todas as edições** dos
Jogos Olímpicos.

As tabelas são ordenadas de forma **decrescente pelo total de
medalhas**.

------------------------------------------------------------------------

## 📈 Visualizações

O dashboard inclui três gráficos que apresentam os **50 países com maior
número de medalhas** em cada categoria:

-   Top 50 -- Jogos de Verão
-   Top 50 -- Jogos de Inverno
-   Top 50 -- Total Geral

Os gráficos utilizam **barras horizontais**, facilitando a comparação
entre países.

------------------------------------------------------------------------

## 🧹 Processamento dos Dados

Durante o processo de preparação dos dados foram realizadas as seguintes
etapas:

-   Integração de datasets de **Jogos de Verão e Inverno**
-   Consolidação das medalhas por **país (NOC)**
-   Tratamento de inconsistências nos nomes dos países
-   Cálculo do **total de medalhas (ouro, prata e bronze)**

O código **NOC (National Olympic Committee)** foi utilizado como
identificador único para garantir consistência na agregação dos países.

------------------------------------------------------------------------

## 🛠 Ferramentas Utilizadas

-   **Power BI**
-   **Power Query**
-   **Datasets históricos de medalhas olímpicas**

------------------------------------------------------------------------

## 📌 Resultado

O dashboard final permite visualizar rapidamente:

-   Quais países possuem mais medalhas olímpicas
-   A diferença de desempenho entre **Jogos de Verão e Jogos de
    Inverno**
-   O ranking geral de medalhas ao longo da história das Olimpíadas

------------------------------------------------------------------------

## 👩‍💻 Autoria

**Ana Beatriz Maciel Nunes**\
Curso: Sistemas de Informação -- UEA\
Disciplina: Ciência de Dados
