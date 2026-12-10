![A pixel-art train waits at Data Line station under a sunset skyline.](assets/data-line.png)

# Hi 👋, I’m Johnson Chang

**Data Engineer · USC M.S. in Applied Data Science**

I got into data engineering in Taipei, where I turned trading reports built in Excel into daily Python pipelines. At USC, I built a Databricks lakehouse that helped the AI course-assistant team understand what students used, how the models performed, and what each one cost. I’m looking for full-time roles in data engineering, analytics engineering, and data platform engineering.

[LinkedIn](https://linkedin.com/in/johnson-chang/) · [Email](mailto:johnson.work1998@gmail.com) · [All repositories](https://github.com/johnson70630?tab=repositories)

## Selected experience

- **USC Viterbi · Data Engineer Research Assistant.** The course assistant handled **50K+ interactions a week**. I changed the daily Delta Lake jobs to process only the relevant arrival-date partitions and merge updates safely on reruns. That cut daily pipeline runtime by **about 80%**.
- **AllSumJobs · Data Engineer Intern.** Some job-market interactions arrived after the daily extraction window. I switched ingestion from event dates to arrival-time watermarks so those records made it into the recommendation datasets. The AWS pipeline supported **2M+ historical interactions**.
- **Capital Futures · Analytics Engineer.** I replaced a manual CRM-to-Excel workflow with a MySQL reporting database and daily Python updates. That cut daily reporting time by **70%** across roughly **100K customer accounts**.

## Ride the Data Line

Pick a stop to see what happens to the data.

<details>
<summary>🟠 <strong>Ingestion Station</strong> · Follow a blockchain event</summary>

I led the **USC Blockchain Club** project that processed **2M+ on-chain events** for blockchain education and analytics. Follow a Uniswap swap or an Aave event from a WebSocket feed through Kafka and Spark Structured Streaming to partitioned files in S3. Checkpoints let the stream pick up where it left off.

**Along the line** · Alchemy APIs → Kafka → Spark Structured Streaming → Parquet on S3 → Snowflake

[Explore Real-Time Blockchain Analytics →](https://github.com/johnson70630/Real-Time-Blockchain-Analytics)

</details>

<details>
<summary>🟣 <strong>Warehouse Junction</strong> · Trace a swap into a dashboard</summary>

A Uniswap V3 swap starts as an event from The Graph. Airflow picks up new events, S3 holds the raw data, and dbt turns Snowflake tables into incremental marts for a Streamlit dashboard.

**Along the line** · The Graph → Airflow → S3 → Snowflake + dbt → Streamlit

[Explore the DeFi Data Pipeline →](https://github.com/johnson70630/Defi-Data-Pipeline)

</details>

<details>
<summary>🟢 <strong>Observability Depot</strong> · Investigate a healthy-looking run</summary>

This portfolio project uses simulated chatbot activity to explore a question I worked on at USC. When a user’s attributes change, how do you keep last month’s usage report accurate? The dbt user dimension keeps each version and the dates when it applied. [Read the user-history model →](https://github.com/johnson70630/AI-Analytics-Data-Platform/blob/main/dbt/models/silver/dim_user.sql)

In one validation run, all **9 tasks** passed and **4 of 48 monitoring checks** raised warnings. The DataOps Command Center lets you trace each warning back to the underlying check.

**Along the line** · Simulated chatbot activity → Delta tables → dbt marts → health checks

[Explore the AI Analytics Data Platform →](https://github.com/johnson70630/AI-Analytics-Data-Platform)

</details>

## More about me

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
