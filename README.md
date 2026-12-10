<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/data-line.png">
  <img src="assets/data-line.gif" alt="A pixel-art train pulls out of Data Line station under a sunset skyline.">
</picture>

# Johnson Chang

**Data Engineer · USC M.S. in Applied Data Science**

I build data pipelines for questions people ask every day. In Taipei, it was how trading activity changed overnight. At USC, it was which AI models students used and what each interaction cost. I’m looking for full-time roles in data engineering, analytics engineering, and data platform engineering.

<p>
  <a href="https://linkedin.com/in/johnson-chang/"><img src="assets/link-linkedin.png" width="28" height="28" align="absmiddle" alt=""> LinkedIn</a> &nbsp;
  <a href="mailto:johnson.work1998@gmail.com"><img src="assets/link-email.png" width="28" height="28" align="absmiddle" alt=""> Email</a> &nbsp;
  <a href="https://github.com/johnson70630?tab=repositories"><img src="assets/link-repositories.png" width="28" height="28" align="absmiddle" alt=""> All repositories</a>
</p>

## Ride the Data Line

<table>
<tr>
<td width="36%" valign="top">
<a href="https://github.com/johnson70630/Real-Time-Blockchain-Analytics"><img src="assets/ingestion-station.png" alt="Explore Real-Time Blockchain Analytics"></a>
</td>
<td valign="top">

### Ingestion Station

I led the USC Blockchain Club project that processed **2M+ on-chain events**. A swap arrives over a WebSocket and becomes a record that researchers can query in Snowflake.

<details>
<summary>Follow a blockchain event</summary>

Kafka carries the event to Spark Structured Streaming. The stream writes partitioned Parquet files to S3 and keeps checkpoints so it can resume after an interruption.

</details>

[Real-Time Blockchain Analytics →](https://github.com/johnson70630/Real-Time-Blockchain-Analytics)

</td>
</tr>
<tr>
<td width="36%" valign="top">
<a href="https://github.com/johnson70630/Defi-Data-Pipeline"><img src="assets/warehouse-junction.png" alt="Explore the DeFi Data Pipeline"></a>
</td>
<td valign="top">

### Warehouse Junction

This project turns individual Uniswap V3 swaps into tables you can explore in a Streamlit dashboard. Each run picks up where the previous batch ended.

<details>
<summary>Trace a swap into the warehouse</summary>

Airflow extracts swap events from The Graph and writes them to S3. Snowflake loads those records, then dbt transforms them into the tables behind the dashboard.

</details>

[DeFi Data Pipeline →](https://github.com/johnson70630/Defi-Data-Pipeline)

</td>
</tr>
<tr>
<td width="36%" valign="top">
<a href="https://github.com/johnson70630/AI-Analytics-Data-Platform"><img src="assets/observability-depot.png" alt="Explore the AI Analytics Data Platform"></a>
</td>
<td valign="top">

### Observability Depot

My AI Analytics Data Platform tracks a simulated chatbot product. Its DataOps Command Center showed **9 of 9 Lakeflow tasks completed**. A separate health snapshot showed **4 warnings across 48 checks**. [View the captured results →](https://github.com/johnson70630/AI-Analytics-Data-Platform#daily-health-review)

[Try the freshness puzzle ↓](#freshness-puzzle)

[AI Analytics Data Platform →](https://github.com/johnson70630/AI-Analytics-Data-Platform) · [Explore the dbt user-history model →](https://github.com/johnson70630/AI-Analytics-Data-Platform/blob/main/dbt/models/silver/dim_user.sql)

</td>
</tr>
</table>

### Freshness puzzle

Suppose payment rows landed ten minutes ago, but even the newest payment event is 80 hours behind the newest activity anywhere in the project. The freshness threshold is 72 hours. Which comparison explains why payments show a warning?

<details>
<summary>Compare the payment’s arrival time with the clock</summary>

That gives you ten minutes. It tells you the pipeline received a row recently. A freshly ingested row can still describe an old payment. Try the comparison that uses event time.

</details>

<details>
<summary>Compare the newest payment event with the newest project event</summary>

Exactly. The model takes the latest event time for each entity, then finds the latest across all entities. Payments trail that reference by **80 hours**, crossing the **72-hour** warning threshold. Next I’d check whether the source had newer payments to send. [Inspect the freshness SQL →](https://github.com/johnson70630/AI-Analytics-Data-Platform/blob/main/dbt/models/observability/dq_entity_freshness.sql)

</details>

<details>
<summary>Compare the Lakeflow run’s start and finish times</summary>

That measures how long the job ran. Even a quick, successful run can process older events. Check the two timestamps the freshness model takes from the data.

</details>

## Experience and toolkit

- **USC Viterbi · Data Engineer Research Assistant.** The course assistant handled **50K+ interactions a week**. I changed the daily Delta Lake jobs to process only the relevant arrival-date partitions and merge updates safely on reruns. That cut daily pipeline runtime by **about 80%**.
- **AllSumJobs · Data Engineer Intern.** Some job-market interactions arrived after the daily extraction window. I switched ingestion from event dates to arrival-time watermarks so those records made it into the recommendation datasets. The AWS pipeline supported **2M+ historical interactions**.
- **Capital Futures · Analytics Engineer.** I replaced a manual CRM-to-Excel workflow with a MySQL reporting database and daily Python updates. That cut daily reporting time by **70%** across roughly **100K customer accounts**.

I studied economics at Fu Jen Catholic University before earning my master’s in Applied Data Science at USC. Ask me about late-arriving data, historical warehouse models, or debugging a streaming job. You can also find me on [LeetCode](https://www.leetcode.com/johnson70630) and [Twitter](https://twitter.com/johnsonchang0_0).

<details>
<summary>Open my toolbox</summary>

<p align="left">
  <a href="https://www.python.org" target="_blank" rel="noreferrer">
    <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python" />
  </a>

  <a href="https://www.postgresql.org/" target="_blank" rel="noreferrer">
    <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL" />
  </a>

  <a href="https://www.mysql.com/" target="_blank" rel="noreferrer">
    <img src="https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white" alt="MySQL" />
  </a>

  <a href="https://www.snowflake.com/" target="_blank" rel="noreferrer">
    <img src="https://img.shields.io/badge/Snowflake-29B5E8?style=for-the-badge&logo=snowflake&logoColor=white" alt="Snowflake" />
  </a>

  <a href="https://cloud.google.com/bigquery" target="_blank" rel="noreferrer">
    <img src="https://img.shields.io/badge/BigQuery-669DF6?style=for-the-badge&logo=googlebigquery&logoColor=white" alt="BigQuery" />
  </a>

  <a href="https://spark.apache.org/" target="_blank" rel="noreferrer">
    <img src="https://img.shields.io/badge/Apache%20Spark-E25A1C?style=for-the-badge&logo=apachespark&logoColor=white" alt="Apache Spark" />
  </a>

  <a href="https://airflow.apache.org/" target="_blank" rel="noreferrer">
    <img src="https://img.shields.io/badge/Apache%20Airflow-017CEE?style=for-the-badge&logo=apacheairflow&logoColor=white" alt="Apache Airflow" />
  </a>

  <a href="https://www.getdbt.com/" target="_blank" rel="noreferrer">
    <img src="https://img.shields.io/badge/dbt-FF694B?style=for-the-badge&logo=dbt&logoColor=white" alt="dbt" />
  </a>

  <a href="https://kafka.apache.org/" target="_blank" rel="noreferrer">
    <img src="https://img.shields.io/badge/Apache%20Kafka-231F20?style=for-the-badge&logo=apachekafka&logoColor=white" alt="Apache Kafka" />
  </a>

  <a href="https://www.docker.com/" target="_blank" rel="noreferrer">
    <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker" />
  </a>

  <a href="https://aws.amazon.com/" target="_blank" rel="noreferrer">
    <img src="https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazonwebservices&logoColor=white" alt="AWS" />
  </a>

  <a href="https://git-scm.com/" target="_blank" rel="noreferrer">
    <img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white" alt="Git" />
  </a>

  <a href="https://github.com/features/actions" target="_blank" rel="noreferrer">
    <img src="https://img.shields.io/badge/GitHub%20Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white" alt="GitHub Actions" />
  </a>

  <a href="https://pandas.pydata.org/" target="_blank" rel="noreferrer">
    <img src="https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white" alt="Pandas" />
  </a>

  <a href="https://fastapi.tiangolo.com/" target="_blank" rel="noreferrer">
    <img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white" alt="FastAPI" />
  </a>

  <a href="https://www.tableau.com/" target="_blank" rel="noreferrer">
    <img src="https://img.shields.io/badge/Tableau-E97627?style=for-the-badge&logo=tableau&logoColor=white" alt="Tableau" />
  </a>
</p>

</details>

<details>
<summary>View my GitHub activity</summary>

<p>
  <img align="center" src="https://github-readme-stats.vercel.app/api?username=johnson70630&show_icons=true&locale=en" alt="Johnson Chang GitHub Stats" />
</p>

<p>
  <img align="center" src="https://streak-stats.demolab.com/?user=johnson70630" alt="Johnson Chang GitHub Streak" />
</p>

</details>

<details>
<summary>🎟️ Check the back of your ticket</summary>

I enjoy turning messy datasets into reliable systems—and I can make fart sounds with my hands.

</details>
