# Progresso da mentoria em Engenharia de Dados

| Senioridade | Sprint | Dataset escolhido | Task ativa | Última aprovação |
|---|---|---|---|---|
| Estagiária | 1 — exploração | Comex Stat | [Task #01 — exportações por destino](#task-01) · aguardando a primeira tentativa | Nenhuma |

**Ponto de partida:** Python básico, SQL em desenvolvimento e primeiro contato com modelagem. O foco inicial é conseguir explicar, em português, que pergunta uma consulta responde e o que representa uma linha, antes de pensar na sintaxe.

<a id="task-01"></a>
## Task #01 — Quanto o Brasil exportou para cada destino em janeiro de 2022?

**Contexto:** a equipe de inteligência comercial quer comparar destinos pelo valor exportado, não pelo número de registros. O indicador é o **valor FOB em dólares americanos**: o valor da mercadoria no embarque, sem o frete internacional nem o seguro internacional. Considere todos os produtos e use apenas a tabela [NCM Exportação — Base dos Dados](https://basedosdados.org/dataset/74827951-3f2c-4f9f-b3d0-56e3aa7aeb39?table=527fdf2c-b079-4af2-b98c-31d7d99ed57d). Não é necessário traduzir códigos de países para nomes.

**Tópico do [Data Engineer Roadmap](https://roadmap.sh/data-engineer):** *Learn SQL*, no bloco *Relational Databases*. Este é o primeiro exercício do item “Learn SQL — de uma tabela à resposta”; não encerra o item inteiro.

### Guia de Estudos

1. **Grão:** termine a frase “uma linha representa…”. Faça isso para a fonte e para o relatório desejado. Por que duas linhas do mesmo mês e país podem ser diferentes na fonte?
2. **Filtro e agrupamento:** filtrar escolhe quais registros entram; agrupar define quais registros passam a compartilhar um resultado. Em [GoogleSQL: consultas](https://cloud.google.com/bigquery/docs/reference/standard-sql/query-syntax?hl=pt-br), procure `WHERE` e `GROUP BY`. Leia pensando nessas duas decisões, não na ordem de escrever as palavras.
3. **Contagem ou soma?** Imagine três registros de doações de livros: em janeiro, a escola A recebeu lotes de 3 e 5 livros; em fevereiro, recebeu outro lote de 10. Para janeiro, a contagem dá **2 lotes**, mas a soma dá **8 livros**. O lote de fevereiro não entra em nenhum dos dois resultados. A unidade da pergunta indica qual operação faz sentido.
4. **Do exemplo à fonte:** na aba de colunas da tabela, localize os campos de período, destino e valor. Compare a descrição do valor FOB com a do peso líquido: que unidade teria cada resposta?

**Primeira tentativa (aqui no chat, sem SQL):** explique com suas palavras **quais linhas entram**, **o que uma linha do resultado representa** e **como calcular o número que vai nela**. Se não souber o nome de uma coluna, descreva o que procura.

**Entrega para Code Review, depois das pistas:** envie sua própria consulta para `basedosdados.br_me_comex_stat.ncm_exportacao` e uma conferência simples com duas linhas fictícias do mesmo destino. Não é preciso criar uma conta nem executar uma consulta paga para receber revisão da lógica.

**Critérios de aceite:** a consulta isola janeiro de 2022 (não todos os janeiros), retorna um total em US$ FOB por destino sem separar produtos, e a conferência manual explica por que o resultado não é uma contagem de linhas. O parecer de revisão deve verificar os três pontos. A abertura desta task não aprova a entrega nem altera a senioridade.

## Opções consideradas no onboarding

As opções abaixo usam tabelas reais do projeto público `basedosdados` no BigQuery. Os volumes são aproximações do número de **linhas da tabela inteira** informado no catálogo em 07/12/2026, não contagens de pessoas, transações ou votos. O primeiro recorte pode ser de 2022 nas três opções; não é necessário baixar o histórico nem depender da atualização mais recente.

### A — Comércio exterior: onde o valor exportado se concentra?

**Para quem:** uma equipe de inteligência comercial que precisa distinguir crescimento de vendas de dependência de poucos mercados. É a recomendação para começar: mês, país e valor em dólares permitem raciocinar sobre uma soma sem precisar juntar tabelas.

- **Fonte e escala:** [Comex Stat](https://basedosdados.org/dataset/74827951-3f2c-4f9f-b3d0-56e3aa7aeb39), dataset `br_me_comex_stat`. São cerca de **32,5 milhões** de linhas em [ncm_exportacao](https://basedosdados.org/dataset/74827951-3f2c-4f9f-b3d0-56e3aa7aeb39?table=527fdf2c-b079-4af2-b98c-31d7d99ed57d) e **47,5 milhões** em [ncm_importacao](https://basedosdados.org/dataset/74827951-3f2c-4f9f-b3d0-56e3aa7aeb39?table=04766df8-e6ba-4e06-a64b-406a61c5dd39). NCM é a classificação da mercadoria. Os registros mensais têm vários recortes, como país, UF e via de transporte; uma linha não é uma venda.
- **Do início à escala:** partir do valor exportado por destino em um mês; depois comparar importações e exportações no mesmo nível de detalhe, sem multiplicar valores. O histórico permite investigar mudanças na classificação dos produtos e reprocessar anos inteiros quando houver revisão.
- **Streaming e governança:** reproduzir a chegada das competências mensais, inclusive uma retificação. Registrar a origem e a versão das classificações; justificar por que o produto precisa só de agregados, sem identificar empresas ou pessoas.

### B — Emprego formal: onde uma rede de formação deve investigar demanda?

**Para quem:** uma rede de ensino profissional que precisa priorizar municípios e setores para estudo, sem confundir estoque de vínculos com vagas de emprego abertas.

- **Fonte e escala:** [RAIS](https://basedosdados.org/dataset/3e7c4d58-96ba-448e-b053-d385a829ef00), dataset `br_me_rais`. Cerca de **2,16 bilhões** de linhas em [microdados_vinculos](https://basedosdados.org/dataset/3e7c4d58-96ba-448e-b053-d385a829ef00?table=dabe5ea8-3bb5-4a3e-9d5a-3c7003cd4a60) e **245 milhões** em [microdados_estabelecimentos](https://basedosdados.org/dataset/3e7c4d58-96ba-448e-b053-d385a829ef00?table=86b69f96-0bfe-45da-833b-6edc9a0af213). Uma pessoa pode ter mais de um vínculo; o mesmo estabelecimento pode aparecer em vários anos.
- **Do início à escala:** começar com os vínculos ativos declarados pelos estabelecimentos de uma UF em um ano; depois comparar os indicadores das duas tabelas por ano, município e setor, sem presumir uma chave individual comum. O histórico nacional permite testar processamento distribuído e mudanças de classificação econômica.
- **Streaming e governança:** reproduzir a disponibilidade de lotes anuais por UF, não admissões em tempo real. Discutir minimização, risco de reidentificação em grupos pequenos e quais recortes de remuneração podem ser publicados.

### C — Eleições: como explicar o comparecimento sem duplicar eleitores?

**Para quem:** uma redação de jornalismo de dados que precisa publicar indicadores auditáveis de participação e reconciliá-los com os resultados oficiais.

- **Fonte e escala:** [Eleições Brasileiras — TSE](https://basedosdados.org/dataset/eef764df-bde8-4905-b115-6fc23b6ba9d6), dataset `br_tse_eleicoes`. Há [detalhes_votacao_municipio](https://basedosdados.org/dataset/eef764df-bde8-4905-b115-6fc23b6ba9d6?table=391047eb-b3ef-4141-a4d1-725b29018f25), cerca de **27 milhões** de linhas em [detalhes_votacao_secao](https://basedosdados.org/dataset/eef764df-bde8-4905-b115-6fc23b6ba9d6?table=7c639c28-b5ae-4b15-a0bd-8798d94c5929) e **578 milhões** em [resultados_candidato_secao](https://basedosdados.org/dataset/eef764df-bde8-4905-b115-6fc23b6ba9d6?table=451fc2d9-ffe7-4cd3-880b-3fe3784392e7).
- **Do início à escala:** ler o comparecimento de um município, para uma eleição, turno e cargo; mais adiante, reconciliar seções com o total municipal. O resultado por candidatura tem outro nível de detalhe: repetir o comparecimento para cada candidatura inflaria o indicador.
- **Streaming e governança:** simular entregas de resultados por seção com atrasos e duplicatas, sem alegar que a ordem reproduz a apuração real. Publicar agregados rastreáveis, sem expor identificadores pessoais nem inferir voto individual.

**Até onde vai cada opção?** Nas três, a progressão é a mesma: exploração com SQL (Estagiária) → modelagem dimensional em **Star Schema** e carga em lote (Júnior) → transformações testadas em **dbt**, orquestração em **Airflow**, processamento do histórico em **Spark** e replay com **Kafka** (Pleno) → decisões sobre custo, confiabilidade, acesso, retenção e **LGPD** (Sênior). A fonte permanece a Base dos Dados; o replay é uma simulação didática identificada como tal, não uma API de eventos ao vivo.

## Como estudar e como avançar

**Guia de Estudos de onboarding — sem entrega agora.** O *grão* é o significado de uma linha. Conhecê-lo ajuda a decidir entre contar linhas e somar uma medida. Por exemplo: se uma biblioteca publica uma linha por **dia e filial** e essa linha informa **12 empréstimos**, contar a linha dá um registro; somar a medida dá 12 empréstimos. Para conhecer uma opção acima, leia a descrição e o dicionário de uma tabela na BD e procure três coisas: o que uma linha representa, qual coluna identifica o período e qual medida responde à pergunta de negócio. Não há query, instalação ou exercício a entregar no onboarding.

1. **Escolha registrada:** Melissa escolheu Comex Stat (A). A Task #01 acima contém a pergunta de negócio, o tópico do roadmap e os critérios de aceite.
2. **Guia antes da implementação:** cada task começa com conceito, motivo, comparação com uma alternativa, exemplo mínimo análogo e roteiro de leitura. Em SQL, pensar primeiro em pergunta → grão → filtro → agrupamento → resultado esperado.
3. **Execução pela mentorada:** Melissa escreve as queries, o código e a configuração. A mentoria oferece perguntas e pistas graduais, não a solução da task.
4. **Code Review e aceite formal:** confrontar a entrega com cada critério; registrar evidências, correções e parecer. Se houver pendências, continuar na mesma task. Só marcar `[x]` e registrar aprovação quando houver aceite explícito. Só mudar de nível após validar todos os itens previstos nele.

## Checklist por senioridade

Fonte: [Data Engineer Roadmap](https://roadmap.sh/data-engineer), consultado em **07/12/2026**: 41 nós de tópico e 143 de subtópico. A divisão em níveis é da mentoria, não do site. Os nomes em inglês permitem localizar os tópicos no mapa. Os pré-requisitos indicados são **Python for Data Analysis** e **SQL Roadmap**; são pontos de apoio, não uma exigência de domínio prévio. As trilhas relacionadas (Python, SQL, Data Analyst, AI & Data Scientist e MLOps) são referências externas, não módulos adicionais.

Cada caixa agrupa um objetivo de revisão. Quando há alternativas, validar o uso da ferramenta principal e a comparação com **todas** as nomeadas; não é necessário implantar produtos concorrentes. A stack de prática é **GCP/BigQuery, PostgreSQL, Python, dbt, Airflow, Docker, Spark, Kafka e Terraform**, introduzidos conforme a necessidade. Itens como `Data Quality`, `HDFS`, `Kubernetes` e `Snowflake` reaparecem no mapa em contextos diferentes.

### Estagiária — explicar a pergunta e construir a primeira consulta

- [ ] **Introduction:** *What is Data Engineering?*, *Data Eng. vs Data Science* e *Skills & Responsibilities*. Explicar quem produz, prepara e consome um dado.
- [ ] **Data Engineering Lifecycle:** seguir um dado da geração à entrega — *Data Generation*, *Data Storage*, *Data Ingestion*, *Data Serving*. Distinguir a fonte original do tratamento feito pela BD.
- [ ] **Choosing the Right Technologies:** justificar, por exemplo, quando uma planilha basta e quando consultar o BigQuery.
- [ ] **Programming Skills:** praticar Python (listas, dicionários, funções, ambientes virtuais, `pandas` e `basedosdados`); situar Java, Scala e Go como alternativas.
- [ ] **Data Structures & Algorithms:** escolher estruturas para filtrar, agrupar e procurar duplicatas em uma coleção pequena.
- [ ] **Git and GitHub:** distinguir commit, branch, pull request e revisão.
- [ ] **Linux Basics:** navegar no terminal e explicar arquivos, permissões e variáveis de ambiente.
- [ ] **Networking Fundamentals:** acompanhar uma requisição; distinguir HTTP, DNS e portas.
- [ ] **Sources of Data / Data Collection Ideas:** comparar *Database*, *APIs*, *Logs*, *Mobile Apps* e *IoT* quanto ao que geram, com que frequência e com quais limites.
- [ ] **OLTP vs OLAP:** distinguir registrar uma operação de analisar um histórico.
- [ ] **Learn SQL — de uma tabela à resposta:** formular a pergunta e prever o resultado antes de usar `SELECT`, `WHERE`, `GROUP BY`, `HAVING` e `ORDER BY`; distinguir `COUNT` de `SUM` e reconhecer nulos.
- [ ] **Learn SQL — primeiro JOIN:** explicar a chave, prever se uma linha poderá virar várias e conferir a contagem resultante.
- [ ] **Data Analytics:** interpretar um indicador, com unidade, período, população e limitação.
- [ ] **Business Intelligence / BI Tools:** comunicar o indicador em uma visualização simples com Streamlit ou Microsoft Power BI; comparar também Tableau e Looker.

### Júnior — modelar, carregar e testar um produto analítico

- [ ] **Database Fundamentals:** em *Data Modelling Techniques*, partir do grão para reconhecer entidades, atributos, relações e chaves.
- [ ] **Data Normalization:** identificar redundância e explicar 1FN, 2FN e 3FN.
- [ ] **Relational Databases:** praticar em PostgreSQL; comparar MySQL, MariaDB, Aurora DB, Oracle e MS SQL quanto à operação e aos casos de uso.
- [ ] **Indexing / Transactions:** interpretar um plano simples; explicar índices, atomicidade e as demais propriedades ACID.
- [ ] **Learn SQL — aprofundamento:** formular e revisar subconsultas, CTEs, `CASE` e funções de janela; comparar o resultado com uma amostra compreensível.
- [ ] **What is Data Warehouse? / Data Warehouse:** distinguir banco transacional, armazém analítico e *Data Mart*; praticar Google BigQuery e comparar Snowflake e Amazon Redshift.
- [ ] **Data Warehouse Architectures:** separar dados recebidos, tratados e entregues; explicar camadas Bronze/Silver/Gold e o contrato de um mart.
- [ ] **Star vs Snowflake Schema:** distinguir fato e dimensão, desenhar os dois modelos e justificar o grão antes de criar tabelas.
- [ ] **Slowly Changing Dimension:** comparar SCD tipos 1, 2 e 3 e o efeito de cada um sobre o histórico.
- [ ] **NoSQL Databases — Document:** comparar MongoDB, CouchDB, CosmosDB e a busca em documentos com Elasticsearch.
- [ ] **NoSQL — Column:** comparar famílias de colunas em Cassandra, Bigtable e HBase com o modelo relacional.
- [ ] **NoSQL — Graph:** relacionar nós e arestas a casos de uso em Neo4j e Neptune.
- [ ] **NoSQL — Key-Value:** comparar Redis, Memcached e DynamoDB quanto a cache, persistência e padrões de acesso.
- [ ] **Escolha NoSQL:** aplicar um caso complementar, como cache ou documento semiestruturado, e explicar por que a tabela principal continua no warehouse.
- [ ] **Data Pipelines / ETL Process:** construir em Python um lote com *Extract Data*, *Transform Data* e *Load Data*; distinguir ETL de ELT e prever reexecução, erros e logs.
- [ ] **Testing — Unit Testing e Functional Testing:** testar uma transformação isolada e distinguir isso de verificar se o indicador satisfaz a regra de negócio.

### Pleno — operar pipelines, processar histórico e simular eventos

- [ ] **Distributed Systems Basics:** raciocinar sobre partições, comunicação entre nós e falhas parciais.
- [ ] **Types of Data Ingestion:** distinguir *Batch*, *Hybrid* e *Realtime*; relacionar periodicidade de publicação, latência necessária e custo.
- [ ] **Data Pipeline Tools — dbt:** versionar transformações, dependências, testes e documentação de modelos.
- [ ] **Data Pipeline Tools — Apache Airflow:** orquestrar dependências, retries e backfills; comparar Prefect e Luigi e distinguir orquestração de transformação.
- [ ] **Cloud Computing / Cloud Architectures:** comparar arquiteturas e provedores pelas funções de computação, armazenamento, banco e processamento.
- [ ] **Google Cloud:** relacionar Compute Engine (Compute), Google Cloud Storage, Cloud SQL (Database) e Dataflow às necessidades do pipeline.
- [ ] **AWS:** comparar Amazon EC2 (Compute), S3 (Storage), Amazon RDS (Database) e Glue (ETL) com os serviços da stack principal.
- [ ] **Azure:** fazer a mesma análise para Azure Virtual Machines, Azure Blob Storage, Azure SQL Database e Data Factory (ETL).
- [ ] **Cluster Computing Basics / What is Cluster Computing:** explicar quando distribuir o trabalho compensa a coordenação entre máquinas.
- [ ] **Distributed File Systems:** explicar blocos, replicação e localidade com HDFS.
- [ ] **Job Scheduling / Cluster Management Tools:** distinguir agendar tarefas de alocar recursos; comparar Apache Hadoop YARN e Kubernetes.
- [ ] **Big Data Tools — Hadoop Ecosystem:** distinguir os papéis de HDFS, YARN e MapReduce em um processamento distribuído.
- [ ] **Big Data Tools — Apache Spark:** usar PySpark no histórico e comparar com um recorte local; avaliar partições, movimentação de dados, planos de execução, clustering e custo de leitura.
- [ ] **Containers & Orchestration:** reproduzir um ambiente com Docker; distinguir contêiner de orquestrador (Kubernetes).
- [ ] **CI/CD:** automatizar lint e testes com GitHub Actions; comparar GitLab CI, Circle CI e ArgoCD, distinguindo integração de entrega.
- [ ] **Messaging Systems — What and why use them?:** comparar *Async vs Sync Communication* e *Messages vs Streams*; discutir *Best Practices* para ordem, duplicatas e reprocessamento.
- [ ] **Mensageria — ferramentas:** exercitar replay com Apache Kafka; comparar RabbitMQ, AWS SQS e AWS SNS segundo filas, tópicos, retenção e consumidores.
- [ ] **Testing de pipelines:** distinguir *Integration Testing*, *End-to-End Testing*, *Smoke Testing* e *Load Testing*; justificar o que cada teste detecta.

### Sênior — justificar arquitetura, proteger os dados e responder por falhas

- [ ] **CAP Theorem / Horizontal vs Vertical Scaling:** explicar escolhas durante uma partição de rede e avaliar crescimento de volume, custo e gargalos.
- [ ] **Data Lake:** comparar warehouse, lake e lakehouse; avaliar Databricks Delta Lake, Snowflake e Onehouse neste contexto.
- [ ] **Other Data Architectures:** comparar Data Mart, Data Mesh, Data Fabric e Data Hub segundo responsabilidade, integração e consumo.
- [ ] **Metadata-first Architecture / Serverless Options:** justificar quando metadados orientam a arquitetura e quais responsabilidades continuam sendo da equipe em serviços gerenciados.
- [ ] **Orquestração gerenciada:** avaliar Kubernetes em Google Cloud GKE e AWS EKS, incluindo custo e responsabilidade operacional.
- [ ] **Infrastructure as Code - IaC:** distinguir *Declarative vs Imperative*; demonstrar *Idempotency*, *Reusability* e separação de ambientes (*Environmental Management*).
- [ ] **IaC — ferramentas:** praticar Terraform e comparar OpenTofu, AWS CDK e Google Deployment Manager (opção legada do mapa).
- [ ] **Monitoring:** definir sinais, alertas e resposta a falhas de infraestrutura **e** de dados; comparar Prometheus, Datadog, Sentry e New Relic.
- [ ] **A/B Testing:** distinguir experimento com consumidores de teste de correção do pipeline; identificar métrica e possíveis vieses.
- [ ] **Reverse ETL:** explicar *ETL vs Reverse ETL* e *Reverse ETL Usecases*; desenhar a devolução de um indicador a um sistema operacional e comparar Hightouch, Census e Segment.
- [ ] **Security — Authentication, Authorization:** distinguir identidade de permissão e justificar quem pode acessar cada camada.
- [ ] **Encryption / Tokenization:** diferenciar criptografia em trânsito e em repouso de substituição por tokens.
- [ ] **Data Masking / Data Obfuscation:** distinguir ocultação, ofuscação e anonimização; avaliar risco residual.
- [ ] **Data Governance & Privacy — Data Quality:** definir regras e responsáveis; monitorar desvios, não apenas a execução do job.
- [ ] **Data Lineage / Metadata Management / Data Interoperability:** rastrear origem e transformação de uma métrica; documentar catálogo, semântica e contratos entre sistemas.
- [ ] **Data and AI Regulations:** aplicar a LGPD ao caso brasileiro e comparar escopo e aplicabilidade de GDPR, ECPA e EU AI Act, sem assumir que toda norma se aplica a todo produto.
- [ ] **Decisão técnica:** defender em ADR as alternativas, os custos, a privacidade e a confiabilidade do produto caso o volume cresça 100 vezes.

## Registros da mentoria

Consultar este arquivo no início de cada conversa. Atualizar o estado após a escolha do dataset e, depois, após cada aprovação formal. Onboarding não é task aprovada.

### Dataset escolhido

| Escolha e data | Pergunta de negócio e público | Link da BD e tabelas | Grão, período e recorte inicial | Limites de acesso, custo e privacidade |
|---|---|---|---|---|
| Comex Stat (opção A) — 07/12/2026 | Onde se concentra o valor das exportações brasileiras? Equipe de inteligência comercial. | [Comex Stat](https://basedosdados.org/dataset/74827951-3f2c-4f9f-b3d0-56e3aa7aeb39); começar por `ncm_exportacao`, reservando `ncm_importacao` para comparações futuras. | Dados mensais detalhados por mercadoria e destino, entre outros atributos. Primeiro recorte: janeiro de 2022, Brasil, todos os produtos. | Período aberto no catálogo; trabalhar com os agregados publicados, sem dados pessoais. Conferir os bytes estimados no BigQuery antes de executar a consulta. |

### Registro de decisões arquiteturais (ADRs)

Nenhuma decisão de arquitetura aprovada. Usar uma linha por decisão; registrar também a alternativa descartada e o motivo.

| ID / data / status | Contexto e restrições | Opções e trade-offs | Decisão e justificativa | Consequências e evidência |
|---|---|---|---|---|

### Histórico de tasks aprovadas

Vazio até o primeiro **Code Review com aceite formal**. Uma entrega em revisão não entra no histórico.

| Task / sprint / nível | Tópico do roadmap | Critérios e evidência da entrega | Code Review e parecer | Data e responsável pelo aceite |
|---|---|---|---|---|
