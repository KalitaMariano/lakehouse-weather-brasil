
# 🌦️ Lakehouse Weather Brasil

## 📌 Sobre o projeto

Projeto de Engenharia de Dados desenvolvido no Databricks para ingestão, processamento, armazenamento e análise de dados meteorológicos históricos de cidades brasileiras.

O projeto utiliza a arquitetura Medallion (Bronze, Silver e Gold), processamento distribuído com PySpark, armazenamento em Delta Lake, Data Quality, Data Contracts, processamento incremental e orquestração com Databricks Jobs.

A implantação do pipeline foi realizada utilizando Databricks Asset Bundles (Declarative Automation Bundles), permitindo o versionamento da configuração e a execução do pipeline através da Databricks CLI.

## 🎯 Objetivos

- Consumir dados meteorológicos de uma API REST.
- Implementar um pipeline de dados em arquitetura Lakehouse.
- Organizar os dados nas camadas Bronze, Silver e Gold.
- Implementar processamento incremental utilizando Delta MERGE.
- Garantir a idempotência na camada Silver.
- Implementar regras de Data Quality e Data Contracts.
- Criar indicadores meteorológicos.
- Orquestrar a execução dos notebooks.
- Parametrizar e versionar a configuração do pipeline.
- Realizar deploy utilizando Databricks Asset Bundles.

## 🛠️ Tecnologias utilizadas

- Python
- PySpark
- Apache Spark
- Databricks
- Delta Lake
- Unity Catalog
- Unity Catalog Volumes
- Databricks Jobs
- Databricks Asset Bundles
- Databricks CLI
- SQL
- YAML
- JSON
- API REST — Open-Meteo
- Git e GitHub
- VS Code
- WSL — Ubuntu

## 📊 Fonte de dados

Os dados foram obtidos através da API histórica Open-Meteo.

https://open-meteo.com/

### Cidades analisadas

- Cuiabá — MT
- Curitiba — PR
- São Paulo — SP

### Período analisado

01/01/2025 a 31/12/2025.

### Volume esperado

| Cidade | Registros diários |
|---|---:|
| Cuiabá | 365 |
| Curitiba | 365 |
| São Paulo | 365 |
| **Total** | **1095** |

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

### Landing

Responsável pelo armazenamento dos arquivos JSON extraídos da API, utilizando Unity Catalog Volumes.

Os arquivos recebem identificadores únicos para preservar o histórico das extrações.

### Bronze

Responsável pelo armazenamento dos dados brutos provenientes da API, preservando as informações de origem.

Principais processos:

- Leitura dos arquivos JSON.
- Preservação dos dados originais.
- Identificação dos arquivos de origem.
- Validação da estrutura dos dados.
- Validação de campos obrigatórios.
- Verificação de duplicidade por arquivo de origem.

Tabela:

`weather_brasil.bronze.weather_raw`

### Silver

Responsável pelo tratamento, padronização, validação e consolidação dos dados.

Principais processos:

- Conversão de tipos de dados.
- Padronização de colunas.
- Aplicação de regras de Data Quality.
- Validação de Data Contracts.
- Tratamento de duplicidades.
- Processamento incremental com Delta MERGE.
- Garantia de idempotência no reprocessamento.

Tabela:

`weather_brasil.silver.weather_daily`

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

Tabelas:

- `weather_brasil.gold.temperatura_mensal`
- `weather_brasil.gold.precipitacao_mensal`

## 📂 Estrutura do repositório

```text
lakehouse-weather-brasil/
│
├── notebooks/
│   ├── 00_setup.ipynb
│   ├── 01_ingestao_api.ipynb
│   ├── 02_bronze.ipynb
│   ├── 03_silver.ipynb
│   └── 04_gold.ipynb
│
├── images/
├── databricks.yml
├── .gitignore
├── LICENSE
└── README.md
```

## 📓 Notebooks

| Notebook | Responsabilidade |
|---|---|
| 00_setup | Configuração do catálogo, schemas e estruturas |
| 01_ingestao_api | Extração dos dados e armazenamento na Landing |
| 02_bronze | Ingestão dos dados brutos e validações estruturais |
| 03_silver | Transformações, Data Quality e Delta MERGE |
| 04_gold | Agregações, indicadores e validações finais |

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

### DAG do pipeline

![DAG do pipeline](images/pipeline_dag_success.png)

## 📦 Databricks Asset Bundles

O arquivo `databricks.yml` centraliza a configuração declarativa do pipeline.

Principais configurações:

- Definição dos cinco notebooks como tarefas.
- Dependências entre as tarefas.
- Parametrização do catálogo.
- Ambiente de desenvolvimento (dev).
- Limite de uma execução simultânea.
- Política de duas novas tentativas para a ingestão da API.
- Intervalo mínimo de 30 segundos entre tentativas.

A utilização de Bundles permite versionar a configuração da infraestrutura do pipeline juntamente com o código-fonte.

### Reprodução do projeto

Pré-requisitos:

- Workspace Databricks.
- Databricks CLI instalada.
- Autenticação configurada.
- Permissões para criação dos recursos necessários.

Clonar o repositório:

```bash
git clone https://github.com/KalitaMariano/lakehouse-weather-brasil.git

cd lakehouse-weather-brasil
```

Configurar a autenticação, substituindo a URL pelo endereço do workspace:

```bash
databricks auth login --host https://SEU-WORKSPACE.cloud.databricks.com --profile weather-brasil
```

Validar o Bundle:

```bash
databricks bundle validate -t dev --profile weather-brasil
```

Realizar o deploy:

```bash
databricks bundle deploy -t dev --profile weather-brasil
```

Executar o pipeline:

```bash
databricks bundle run -t dev --profile weather-brasil weather_brasil_pipeline
```

### Evidência de execução via CLI

O Bundle foi validado, implantado e executado com sucesso.

| Etapa | Resultado |
|---|---|
| Bundle Validate | Validation OK |
| Bundle Deploy | Job criado |
| Bundle Run | TERMINATED SUCCESS |
| Tarefas executadas | 5 de 5 |
| Tempo de execução | Aproximadamente 2 minutos |

![Execução do Bundle](images/bundle_run.png)

### Execução no Databricks Jobs

![Workflow executado com sucesso](images/workflow_success.png)

## 🛡️ Qualidade dos dados

Foram implementadas cinco regras de Data Quality:

| Regra | Descrição | Resultado |
|---|---|---|
| DQ01 | Chave obrigatória | Aprovado |
| DQ02 | Temperaturas obrigatórias | Aprovado |
| DQ03 | Coerência das temperaturas | Aprovado |
| DQ04 | Precipitação válida | Aprovado |
| DQ05 | Coerência da temperatura média | Aprovado |

Todas as cinco regras foram aprovadas.

![Data Quality](images/data_quality.png)

## 📋 Data Contracts

Foram implementadas validações para garantir que os dados atendam aos requisitos estruturais e de qualidade definidos pelo pipeline.

As validações incluem:

- Existência de colunas obrigatórias.
- Verificação de valores nulos em campos obrigatórios.
- Validação da estrutura dos registros.
- Verificação de duplicidades.
- Consistência dos dados processados.

As validações utilizam assertions para interromper a execução quando os requisitos definidos não são atendidos.

![Data Contract Silver](images/silver_data_contract.png)

## 🔁 Processamento incremental e idempotência

Foi utilizado o Delta MERGE para consolidar os registros na camada Silver.

O teste de reprocessamento demonstrou que os mesmos dados não foram inseridos novamente.

| Operação | Inseridos | Atualizados | Excluídos |
|---|---:|---:|---:|
| Primeiro MERGE | 1095 | 0 | 0 |
| Segundo MERGE | 0 | 0 | 0 |

![Histórico do MERGE](images/merge_history.png)

### Evidência de idempotência

![Idempotência Silver](images/silver_merge_idempotency.png)

A camada Bronze preserva o histórico das extrações, enquanto a camada Silver consolida os registros meteorológicos diários, evitando duplicidades no reprocessamento.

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

## 📊 Validação final das tabelas

Após a execução completa do pipeline através do Databricks Asset Bundle, foram realizadas consultas SQL para verificar as tabelas e suas respectivas contagens.

| Camada | Tabela | Registros |
|---|---|---:|
| Bronze | weather_raw | 21 |
| Silver | weather_daily | 1095 |
| Gold | precipitacao_mensal | 36 |
| Gold | temperatura_mensal | 36 |

Os 21 registros da Bronze representam os dados brutos acumulados nas extrações realizadas durante o desenvolvimento e os testes.

A Silver apresenta 1095 registros meteorológicos diários, correspondentes a 365 dias para cada uma das três cidades.

Cada tabela Gold apresenta 36 registros, correspondentes a 12 meses para cada cidade.

![Validação final das tabelas](images/validacao_final_tabelas.png)

## 📈 Resultados analíticos

### Indicadores de temperatura

![Indicadores de temperatura](images/gold_temperature.png)

### Indicadores de precipitação

![Indicadores de precipitação](images/gold_precipitatio.png)

### Ranking de temperatura mensal

![Ranking de temperatura](images/temperature_ranking.png)

### Ranking de precipitação mensal

![Ranking de precipitação](images/precipitation_ranking.png)

### Principais resultados

- Cuiabá apresentou temperatura média mensal de 30,41 °C em setembro de 2025.
- São Paulo apresentou precipitação acumulada de 307,9 mm em janeiro de 2025.
- Foram consolidados 1095 registros meteorológicos diários.
- Foram gerados 36 registros em cada tabela Gold.
- As cinco regras de Data Quality foram aprovadas.
- O teste de reprocessamento não apresentou novas inserções.
- O Databricks Asset Bundle foi validado e implantado com sucesso.
- Todas as cinco tarefas do pipeline foram executadas com sucesso.

## 🚀 Melhorias futuras

- Implementação de ingestão diária automatizada.
- Inclusão de novas cidades brasileiras.
- Monitoramento e alertas de falhas.
- Implementação de testes automatizados adicionais.
- Integração com ferramentas de visualização de dados.
- Implementação de CI/CD com GitHub Actions.
- Separação dos ambientes de desenvolvimento e produção.

## 👩‍💻 Autora

**Kálita Ribeiro Mariano**

Projeto desenvolvido para aprofundamento prático em Engenharia de Dados, arquitetura Lakehouse, processamento distribuído, qualidade de dados, orquestração e implantação de pipelines.

GitHub: https://github.com/KalitaMariano
