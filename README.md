
# 🌦️ Lakehouse Weather Brasil

## 📌 Sobre o projeto

Projeto de Engenharia de Dados desenvolvido no Databricks para ingestão, processamento, armazenamento e análise de dados meteorológicos históricos de cidades brasileiras.

O projeto utiliza a arquitetura Medallion (Bronze, Silver e Gold), com processamento em PySpark, armazenamento em Delta Lake, regras de qualidade de dados e orquestração utilizando Databricks Jobs.

## 🎯 Objetivos

- Consumir dados meteorológicos de uma API REST.
- Implementar um pipeline de dados em arquitetura Lakehouse.
- Organizar os dados nas camadas Bronze, Silver e Gold.
- Implementar processamento incremental utilizando Delta MERGE.
- Validar a qualidade e a consistência dos dados.
- Criar indicadores meteorológicos.
- Orquestrar a execução dos notebooks.

## 🛠️ Tecnologias utilizadas

- Python
- PySpark
- Apache Spark
- Databricks
- Delta Lake
- Unity Catalog
- Databricks Jobs
- API REST — Open-Meteo
- Git e GitHub

## 📊 Fonte de dados

Os dados foram obtidos através da API histórica Open-Meteo.

https://open-meteo.com/

### Cidades analisadas

- Cuiabá — MT
- Curitiba — PR
- São Paulo — SP

### Período analisado

Janeiro a dezembro de 2025.

### Variáveis meteorológicas

- Temperatura máxima
- Temperatura mínima
- Temperatura média
- Precipitação
- Latitude
- Longitude
- Altitude

## 🏗️ Arquitetura do projeto

```mermaid
flowchart TD
    A[API Open-Meteo] --> B[Landing - JSON]
    B --> C[Bronze - Dados brutos]
    C --> D[Silver - Dados tratados]
    D --> E[Gold - Indicadores]
    E --> F[Consumo analítico]
```

### Bronze

Responsável pelo armazenamento dos dados brutos provenientes da API, preservando as informações de origem.

### Silver

Responsável pelo tratamento, padronização, validação e consolidação dos dados.

Principais processos:

- Conversão de tipos de dados.
- Padronização de colunas.
- Aplicação de regras de qualidade.
- Processamento incremental com Delta MERGE.
- Validação da consistência dos registros.

### Gold

Responsável pela criação de indicadores meteorológicos agregados por cidade, ano e mês.

Indicadores de temperatura:

- Temperatura média mensal.
- Maior temperatura.
- Menor temperatura.
- Total de dias analisados.

Indicadores de precipitação:

- Precipitação total mensal.
- Precipitação média diária.
- Maior precipitação diária.
- Quantidade de dias chuvosos.
- Total de dias analisados.

## 📂 Estrutura do repositório

```text
lakehouse-weather-brasil/
│
├── notebooks/
│   ├── 00_setup
│   ├── 01_ingestao_api
│   ├── 02_bronze
│   ├── 03_silver
│   └── 04_gold
│
├── images/
├── .gitignore
├── LICENSE
└── README.md
```

## 🔄 Orquestração do pipeline

O pipeline foi orquestrado utilizando Databricks Jobs, respeitando as dependências entre as tarefas.

```mermaid
flowchart LR
    A[Setup] --> B[Ingestão API]
    B --> C[Bronze]
    C --> D[Silver]
    D --> E[Gold]
```

Todas as cinco tarefas foram executadas com sucesso.

![Execução do pipeline](images/pipeline_success.png)

## 🛡️ Qualidade dos dados

Foram implementadas cinco regras de Data Quality:

| Regra | Descrição | Resultado |
|---|---|---|
| DQ01 | Chave obrigatória | Aprovado |
| DQ02 | Temperaturas obrigatórias | Aprovado |
| DQ03 | Coerência das temperaturas | Aprovado |
| DQ04 | Precipitação válida | Aprovado |
| DQ05 | Coerência da temperatura média | Aprovado |

Todas as regras foram aprovadas, sem falhas identificadas.

![Data Quality](images/data_quality.png)

## 🔁 Processamento incremental e idempotência

Foi utilizado o Delta MERGE para consolidar os registros na camada Silver.

O teste de reprocessamento demonstrou que os mesmos dados não foram inseridos novamente.

| Operação | Inseridos | Atualizados | Excluídos |
|---|---:|---:|---:|
| Primeiro MERGE | 1095 | 0 | 0 |
| Segundo MERGE | 0 | 0 | 0 |

![Histórico do MERGE](images/merge_history.png)

## ✅ Validação dos dados

Foram realizadas validações entre as camadas Silver e Gold para verificar a consistência das agregações.

| Validação | Resultado |
|---|---:|
| Registros na Silver | 1095 |
| Dias contabilizados na Gold Temperatura | 1095 |
| Dias contabilizados na Gold Precipitação | 1095 |
| Divergências de temperatura | 0 |
| Divergências de precipitação | 0 |

![Validação das contagens](images/gold_validation.png)

### Validação de temperatura

![Validação de temperatura](images/temperature_validation.png)

### Validação de precipitação

![Validação de precipitação](images/precipitation_validation.png)

## 📈 Resultados analíticos

### Ranking de temperatura mensal

![Ranking de temperatura](images/temperature_ranking.png)

### Ranking de precipitação mensal

![Ranking de precipitação](images/precipitation_ranking.png)

### Principais resultados

- Cuiabá apresentou temperatura média mensal de 30,41 °C em setembro de 2025.
- São Paulo apresentou precipitação acumulada de 307,9 mm em janeiro de 2025.
- Foram processados 1.095 registros meteorológicos diários.
- As cinco regras de qualidade foram aprovadas.
- O teste de reprocessamento não apresentou novas inserções.
- Todas as etapas do pipeline foram executadas com sucesso.

## 🚀 Melhorias futuras

- Implementação de ingestão diária automatizada.
- Inclusão de novas cidades brasileiras.
- Monitoramento e alertas de falhas.
- Implementação de testes automatizados adicionais.
- Integração com ferramentas de visualização de dados.
- Implementação de CI/CD.

## 👩‍💻 Autora

**Kálita Ribeiro Mariano**

Projeto desenvolvido para aprofundamento prático em Engenharia de Dados, arquitetura Lakehouse, processamento distribuído, qualidade de dados e orquestração de pipelines.

GitHub: https://github.com/KalitaMariano
